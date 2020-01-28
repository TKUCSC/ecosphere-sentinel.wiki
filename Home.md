# Ecosphere Sentinel

Welcome to the ecosphere-sentinel wiki!

- [Ecosphere Sentinel](#ecosphere-sentinel)
	- [Outline](#outline)
	- [Getting Started](#getting-started)

## Outline

Ecosphere Sentinel is a modularised environment monitoring system. The Ecosphere Sentinel is a connection of nodes (biome nodes). Each node is modulated by two pieces of software the "Biome Eye" and the "Biome Link".

- The **Biome Eye** is software that should read data continuosly from various sensors attached to the system. The data will be cleaned up and streamed constantly without any sort of persistence.
- The **Biome Link** is the connection between the *eye* and the *sentinel*. The sentinel catches the streamed data from the *eye* and sends the data with a request to the *sentinel* on a specified interval.
- **Ecosphere Sentinel** is the main server & controller for the software suite. The sentinel recives data from *biome nodes*. The data is packaged in an organized manner & stored into a database. In addition to providing a organized stoarge manner the *sentinel* is an open api service. The Sentinel should be able to grab datasets and output them in an organized manner.

## Getting Started
__**Documents of intrest**\_\_
- [Specifications](Specifications)
- Design
  - [API](API)
  - [Design](Design)