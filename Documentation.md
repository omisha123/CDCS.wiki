# CDCS: Consistent Distributed Cache System

## Introduction

CDCS is a distributed cache system written in Go. It is designed to provide consistency, fault tolerance, and reliable data storage even when some nodes fail.
The system uses Raft for consensus, which makes sure that the active nodes agree on the order of operations. This helps prevent different nodes from having different versions of the same data. It also uses Reed-Solomon encoding to divide data into multiple shards and create parity shards. This means that the data can still be recovered even if some of the shards are lost.
CDCS also handles a problem called cache stampede, where many requests for the same data reach the backend at the same time. This is handled using Singleflight, which allows only one request to fetch the data while the other requests wait for the same result.
For removing less useful data from memory, CDCS uses the 2Q eviction policy. PebbleDB is used for storing metadata and data on disk, while gRPC is used for communication between the different parts of the system.

## What It Does

CDCS supports Get, Put, and Delete operations. These operations can be performed through gRPC or through the browser dashboard.
For every write operation, Raft is used to make sure that the active nodes agree before the operation is committed. This keeps the data consistent across the system.
When data is stored, it is divided into 4 data shards and 2 parity shards using Reed-Solomon. Since there are 6 shards in total, the original data can be recovered using any 4 of them. This allows the system to continue working even when up to 2 shards are unavailable.
For a read operation, the system sends requests to all 6 shards at the same time. Once 4 shards respond, the data is reconstructed from those shards. The other requests can then be cancelled. This prevents one slow or unavailable node from significantly increasing the read time.
Singleflight is used during reads to handle multiple requests for the same key. Instead of sending all the requests to the storage layer, only one request is sent and its result is shared with the other requests.

## Architecture

CDCS is divided into two main parts:

### 1. Storage Node Plane

The storage nodes are responsible for storing the actual key-value data. They handle Get, Put, and Delete operations and use PebbleDB for storage. A 2Q eviction policy is used to manage the data kept in memory.

### 2. Backend Plane

The backend handles communication with the storage nodes using gRPC. It is responsible for splitting and rebuilding shards, handling Raft consensus, and managing the Singleflight layer for reads.
These two parts work together to store and retrieve data while maintaining consistency and fault tolerance.

## Write Path

Write Path
When a Put request is received, it first reaches the backend.
The data is divided into 4 data shards. Two additional parity shards are then created using Reed-Solomon. SHA-256 checksums are also generated to help verify the data.
The write operation is then proposed through Raft. The system has 5 active Raft nodes, and a majority of these nodes must agree before the operation is committed.
After the operation is committed, the shards are stored on the storage nodes.

## Read Path

Read Path
When a Get request is received, the backend sends requests to all 6 shards.
The system waits for the first 4 available shards. These shards are enough to reconstruct the original data. Requests to the remaining shards can then be cancelled.
Singleflight is used before the storage request. If multiple users request the same key at the same time, only one request is sent to the storage layer. The result is then returned to all the waiting requests.
The system also uses TTL jitter, negative caching, retry with backoff, and circuit breaking to reduce unnecessary load on the storage nodes.

## Leader Handling

Leader Handling
Clients do not have to keep track of which node is currently the Raft leader.
A client can send a request to any configured node. If that node is not the current leader, it returns a NOT_LEADER response along with information about the current leader.
The client can then retry the request with the correct node. Backoff is also used between retries.

## Guarantees

Guarantees
CDCS uses 5 active Raft nodes and 2 standby nodes. The active nodes use majority-based consensus, which helps maintain consistency even when some nodes fail.
The storage system uses 4 data shards and 2 parity shards. This allows the original data to be recovered even if up to 2 shards are unavailable.
Raft also provides automatic leader failover, so the system does not depend on one permanent leader.
The system currently tracks metrics such as:
P99 read latency
Sustained throughput
Leader election time
Cache hit ratio
These metrics have been added to the system, but full load testing and benchmarking are still pending.

## Tech Stack

- Go for the main implementation
- Hashicorp Raft for consensus
- Klauspost Reed-Solomon for data encoding and recovery
- PebbleDB for storage
- 2Q for cache eviction
- gRPC for communication between services
- SHA-256 for checksums
- Singleflight for handling duplicate concurrent requests
- The gRPC service contract is defined in cdcs.proto.

## How to run CDCS?

CDCS can be run using the compiled executable or using Docker. The following steps explain how to build the system, distribute it across multiple machines, start the Raft and storage nodes, and test the cluster.

### 1. Build CDCS

1. Build CDCS
Add the IP addresses of your 15 systems in cluster.json along with the port, also change the environment variables in .env according to your need.

Build the Go application and create the executable.
```powershell
go build -o cdcs-node.exe main.go
```

The executable can then be copied to all the machines that will be part of the CDCS cluster.

### 2. Build the Docker Image

2. Build the Docker Image
If CDCS is being run using Docker, build the Docker image from the project directory.
```powershell
docker build -t cdcs:latest .
```

To transfer the image to machines without using a Docker registry, save it as a tar file.
```powershell
docker save cdcs:latest -o cdcs.tar
```

The cdcs.tar file can then be copied to the required machines and loaded using:
```powershell
docker load -i cdcs.tar
```

### 3. Set Up the Cluster

3. Set Up the Cluster
The CDCS deployment consists of two types of nodes:
Raft nodes handle consensus and metadata.
Storage nodes store the actual data shards.
Our cluster uses 5 active Raft nodes, along with 2 additional Raft nodes that can be used as standby nodes. The remaining machines run as storage nodes.
Each machine needs its own node ID and network address.
- The main environment variables used to configure a Raft node are:
- ROLE - specifies whether the process is a Raft or storage node.
- NODE_ID - unique ID of the node.
- BIND_IP - address on which the node listens.
- ADVERTISE_ADDR - address that other nodes use to communicate with it.
- RAFT_PEERS - list of the active Raft nodes.
- RAFT_SEED - used when adding a node to an existing Raft cluster.

### 4. Start the Raft Nodes

4. Start the Raft Nodes
The active Raft nodes are started first. For example, the following command starts Raft-04:
```powershell
$env:ROLE="raft"
$env:NODE_ID="Raft-04"
$env:BIND_IP="0.0.0.0:8081"
$env:ADVERTISE_ADDR="xxx.xx.xx.xx:8081"
$env:RAFT_PEERS="Raft-01=xxx.xx.xx.xx:8081,Raft-02=xxx.xx.xx.xx:8081,Raft-03=xxx.xx.xx.xx:8081,Raft-04=xxx.xx.xx.xx:8081,Raft-05=xxx.xx.xx.xx:8081"
cd $env:USERPROFILE\Downloads .\cdcs-node.exe
```

The IP addresses in this example are specific to one deployment. They should be replaced with the actual addresses of the machines being used.
The same process is followed for Raft-01 through Raft-05, with the appropriate node ID and address for each machine.

### 5. Start the Standby Raft Nodes

5. Start the Standby Raft Nodes
The additional Raft nodes can be started as standby nodes. For example:
```powershell
$env:ROLE="raft"
$env:NODE_ID="Raft-06"
$env:BIND_IP="0.0.0.0:8081"
$env:ADVERTISE_ADDR="xxx.xx.xx.xx:8081"
$env:RAFT_SEED="xxx.xx.xx.xx:8081"
cd $env:USERPROFILE\Downloads .\cdcs-node.exe
```

The standby nodes are not part of the main 5-node quorum. They can be used when an active Raft node needs to be replaced or when the cluster is expanded.

### 6. Start the Storage Nodes

6. Start the Storage Nodes
After the Raft nodes are running, the storage nodes can be started.
For example, the following starts Node-01:
```powershell
$env:ROLE="storage"
$env:NODE_ID="Node-01"
$env:BIND_IP="0.0.0.0:9090"
$env:ADVERTISE_ADDR="xxx.xx.xx.xx:9090"
.\cdcs-node.exe
```

Each storage node is started with its own unique NODE_ID and ADVERTISE_ADDR.
For example, Node-02 would use its own IP address while keeping the same storage port:
```powershell
NODE_ID = Node-02
BIND_IP = 0.0.0.0:9090
ADVERTISE_ADDR = <Node-02-IP>:9090
```

The same setup is used for the remaining storage nodes, including backup nodes.

### 7. Running CDCS with Docker

7. Running CDCS with Docker
Instead of running the executable directly, CDCS can also be run inside Docker.
After loading the image on a machine, a node can be started using:
```powershell
docker run -d \
```
  --name cdcs \
  -p 8080:8080 \
  -p 9090:9090 \
  -v /opt/cdcs/data:/app/data \
  cdcs:latest

The required environment variables and node configuration can be passed to the container when starting it.
Docker allows the same CDCS image to be used across all the machines without requiring Go or the project's dependencies to be installed separately on each machine.

### 8. Verify the Cluster

8. Verify the Cluster
Once the Raft and storage nodes have been started, the cluster can be tested using gRPC.
Open the frontend at localhost:8080. Upload files from the dashboard, view and download. You’ll see the node->shard routing, cache hit ratio changing, and updates in the 3 A1, Am and Ghost Queue. 

### 9. Basic Deployment Order

9. Basic Deployment Order
For a new deployment, the recommended order is:
- Add IP addresses and change env variables
- Build cdcs-node.exe.
- Build the Docker image if Docker is being used.
- Copy the executable and/or Docker image to the required machines.
- Start the 5 active Raft nodes.
- Start the standby Raft nodes.
- Start the storage nodes.
- Check that all nodes are running and communicating.
Once the cluster is running, the browser dashboard can be used to monitor the nodes and interact with the system.
