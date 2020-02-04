# Ecosphere Sentinel

- [Ecosphere Sentinel](#ecosphere-sentinel)
	- [Outline](#outline)
	- [Getting Started](#getting-started)

## Outline

Ecosphere Sentinel is a clustered environment monitoring software suite. The software suite consists of two modules. The node cluster (set of Ecosphere Nodes) & the mothership (The ecosphere sentinel). Each Node in the cluster should send data to the *Sentinel* on a specified interval. The Sentinel packages the recived data to provide a simple API service.

- **Ecosphere Sentinel** is the main server for the node cluster. The Sentinel is a controller & provides an API service for public applications to interface. An overview of Sentinel's requirements are as followed:
  - Administration
    - [x] The Sentinel should be able to register a Node to it's database.
    - [ ] The Sentinel should be able to access error logs from Nodes.
    - [ ] The Sentinel should be able to configure a Node.
    - [x] The Sentinel should be able to ping the status of Nodes.
  - Sensory
    - [x] The Sentinel should be able to receive sesnsor data from a Node.
    - [x] Sensor data should be saved persistently.
- **Ecosphere Node** is a continuous monitoring and uplinking service. Nodes poll enviroment data (pressure, temperature, and humidity) then uploades it to the main server. An overview of Node's requirements are as followed:
  - Administration
    - [ ] The Node should be able to send an authorization key to a node.
    - [ ] The Node should be able to be configured by a Sentinel holding a valid authorization key.
    - [x] The Node should log sensor errors.
    - [x] The Node should log network errors.
    - [x] The Node should be able to send error logs.
  - Sensory
    - [x] The Node should be able to upload data from sensors.
    - [x] The Node should be able to read data from sensors.

## Getting Started
For getting started with development checkout the [requirements & specifications overview](Overview)