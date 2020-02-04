# Receive Data

- [Receive Data](#receive-data)
	- [Goal](#goal)
	- [Satisfaction](#satisfaction)
	- [Pre-conditions](#pre-conditions)
	- [Basic Flow](#basic-flow)
	- [Sub Flows](#sub-flows)
	- [Post-conditions](#post-conditions)
	- [Exceptions](#exceptions)

## Goal

The Sentinel receives a HTTP from a node. The payload contains sensor data.

## Satisfaction

- [x] This satisfies the requirement of a node being able to register a Node to it's database.
- [x] This satisfies the requirement of a node being able to receive data from a Node.
- [x] This satisfies the requirement of a node being able to save sensor data persistently.

## Pre-conditions

- The Sentinel receives a valid request from a sentinel.
- The Database for the sentinel is configured.

## Basic Flow

1. The Sentinel receives a HTTP requst from a node.
2. The Sentinel validates the temperature & time. The time, temperature, and Node ID into the temperature database.
3. The Sentinel validates the pressure & time. The time, pressure, and Node ID into the pressure database.
4. The Sentinel validates the humidity & time. The Sentinel stores the time, humidity, and Node ID into the humidity database.
5. The Sentinel returns the success responce.

## Sub Flows

**N/A**

## Post-conditions

- Sensor data is successfuly saved into the database.

## Exceptions

**Alternate Flow:** Unknown Node
1. If at 2 in [Send Data](#basic-flow). The Node is unknown, and not registered into the database.
2. The Sentinel stores the Node ID into the local database.
3. The program continues at 2.

**Alternate Flow:** Invalid time
1. If at 2, 3 or 4 in [Send Data](#basic-flow). The time format was invalid.
2. The Sentinel logs the error
3. An error responce is returned.

**Alternate Flow:** Temperature error
1. If at 2 in [Send Data](#basic-flow). The temperature was invalid or could not be save to database.
2. The Sentinel logs the error.
3. An error responce is returned.

**Alternate Flow:** Pressure error
1. If at 3 in [Send Data](#basic-flow). The pressure was invalid or could notbe  save to database.
2. The Sentinel logs the error.
3. An error responce is returned.

**Alternate Flow:** Humidity error
1. If at 4 in [Send Data](#basic-flow). The humidity was invalid or could not be save to database.
2. The Sentinel logs the error.
3. An error responce is returned.
