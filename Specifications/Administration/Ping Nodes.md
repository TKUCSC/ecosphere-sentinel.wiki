# Ping Nodes

- [Ping Nodes](#ping-nodes)
	- [Goal](#goal)
	- [Satisfaction](#satisfaction)
	- [Pre-conditions](#pre-conditions)
	- [Basic Flow](#basic-flow)
	- [Sub Flows](#sub-flows)
	- [Post-conditions](#post-conditions)
	- [Exceptions](#exceptions)

## Goal

The system pings all registered nodes and returns their status.

## Satisfaction

- [x] This satisfies the requirement of a Sentinel being able to ping the status of a Node.

## Pre-conditions

- There are Nodes registerd to the Sentinel.

## Basic Flow

1. The Sentinel receives a requst for the status of Nodes.
2. The Sentinel pings all registerd Nodes.
3. The Sentinel returns a responce message to with the status of all Nodes.

## Sub Flows

**N/A**

## Post-conditions

- An error w/ a time and type is logged into the local database.

## Exceptions

**N/A**