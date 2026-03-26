# Raft Consensus Algorithm using Docker

## Aim
To implement a distributed system using the Raft consensus algorithm in Docker containers and observe leader election, follower nodes, and fault tolerance.

## Learning Objectives
- Understand distributed systems  
- Understand leader election in Raft  
- Use Docker to simulate distributed machines  
- Observe fault tolerance when a leader fails  
- Understand container networking  

## Software Requirements
- Docker Desktop  
- Python (inside container)  
- Command Prompt / Terminal  

Check Docker installation:
docker --version

## Project Setup

1. Create a folder named:
raft_docker_lab

2. Open terminal and navigate:
cd %USERPROFILE%\OneDrive\Desktop\raft_docker_lab

3. Create required files:
node.py  
Dockerfile  
docker-compose.yml  
requirements.txt  

## Project Structure

raft_docker_lab/
node.py  
Dockerfile  
docker-compose.yml  
requirements.txt  

## requirements.txt
raftos

## Description

Each node runs inside a Docker container and communicates with other nodes using predefined IP addresses. The Raft algorithm is used to elect a leader among nodes. One node becomes leader and others act as followers.

## Build and Run

docker compose up --build

## Observing Leader Election

Run the following commands in separate terminals:

docker logs -f node1  
docker logs -f node2  
docker logs -f node3  

Observation:
- One node becomes leader  
- Other nodes become followers  

## Check Running Containers

docker ps

## Check Docker Network

docker network inspect raft_docker_lab_raftnet

## Leader Failure Simulation

Stop leader node:
docker stop node1  

Observation:
- A new leader is elected  
- Remaining nodes continue functioning  

Restart node:
docker start node1  

Observation:
- Node rejoins as follower  

## Stop Cluster

docker compose down

## 5-Node Cluster Experiment

Run:
docker compose up --build  

Observe logs:
docker logs -f node1  
docker logs -f node2  
docker logs -f node3  
docker logs -f node4  
docker logs -f node5  

Observation:
- One node becomes leader  
- Others act as followers  

## Majority (Quorum) Behavior

Stop two nodes:
docker stop node4  
docker stop node5  

Observation:
- Cluster still works with 3 nodes  

Stop one more node:
docker stop node3  

Observation:
- Only 2 nodes remain  
- Leader election stops  
- Nodes wait for leader election  

## Result
The Raft cluster was successfully implemented using Docker. Leader election and fault tolerance were observed. The system worked with majority nodes and stopped functioning when majority was lost.

## Conclusion
This experiment shows how Docker can simulate distributed systems and how the Raft algorithm maintains consistency using majority consensus.