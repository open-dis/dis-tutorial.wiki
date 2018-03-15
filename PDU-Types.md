This page outlines the types of PDUs that DIS uses. More detailed information can be found in IEEE 1278.1 chapter 5.

## Entity Information/Interaction
### Entity State

The ESPDU communicates the following information about the entity's state:

1. Identification of the entity that issued the PDU
2. Identification of the force to which the entity belongs
3. Issuing entity's specific entity type
4. Issuing entity's alternate entity type for use with the Guise Function
5. Information about the location of the entity in the simulated world and its orientation, including location with respect to the world, velocity, orientation, and dead reckoning parameters used for extrapolating this entity's position.
6. Information required for representation of the entity's appearance including the appearance of the entity (e.g., normal, smoking, on fire, producing a dust cloud, etc.), markings, presence of variable parameter records (e.g. articulated/attached parts)
7. Capabilities of the entity, including resupply and repair.
8. Other information to support the management and interaction of this entity with the synthetic environment.

### Collision
Collision PDUs are used to communicate collisions between two simulated entities or between an entity and an object in the simulated world. The collision PDU communicates the following information:
1. Identification of the entity that issued the PDU
2. Identification of the entity that the issuing entity collided with
3. Event identification of the specific event marked by the collision of the entities.
4. Information for damage determination. This information is used by each entity to determine the extend of collision damage, including velocity vectors, masses, location of collided object.
5. Information identifying whether the collision was elastic or inelastic.

### Collision-Elastic
Collision-Elastic PDUs provide a mechanism for introducing high-fidelity interactions in DIS exercises. It is a specific type of Collision PDU that accounts for linear and rotational momentum transfer, variable elasticity, and surface orientation-dependent momentum transfer. Elastic collisions are handled with an algorithm defined in IEEE 1278.1 section 5.3.4.

### Entity State Update
The ES Update PDU reduces network bandwidth by communicating only specific non-static information about an entity's state. This is a complement to, not replacement for, the ESPDU. Information contained mirrors the ESPDU.

### Attribute
The Attribute PDU serves two functions. It is a means to extending a PDU with additional information not defined in the PDU itself. It may also be used to communicate attributes that are not associated with a specific PDU type. The attribute PDU contains the following information:
1. Identification of the originating simulation
2. Identification of the PDU type to which the Attribute records apply
3. Identification of the Protocol Version of the PDU type
4. Identification of the Master Attribute Record Type, if only one record type appears in all Attribute records
5. An indication of the action that this Attribute PDU represents
6. One or more Attribute Record Sets, one Entity or Object ID per set
(Attribute Record Sets contain the entity or object ID to which all Attribute records in the set apply and one or more Attribute records)

## Warfare
### Fire
### Detonation
### Directed Energy Fire
### Entity Damage Status

## Logistics
### Service Request
### Resupply Offer
### Resupply Received
### Resupply Cancel
### Repair Complete
### Repair Response

## Simulation Management
### Create Entity
### Remove Entity
### Start/Resume
### Stop/Freeze
### Acknowledge
### Action Request
### Action Response
### Data Query
### Set Data
### Data
### Event Report
### Comment

## Distributed Emission Regeneration
### Electromagnetic Emission
### Designator
### Underwater Acoustic
### IFF
### Supplemental Emission/Entity State

## Radio Communications
### Transmission
### Signal
### Receiver
### Intercom Signal
### Intercom Control

## Entity Management
### Aggregate State
### IsGroupOf
### Transfer Ownership
### IsPartOf

## Minefield
### Minefield State
### Minefield Query
### Minefield Data
### Minefield Response Negative Acknowledgment

## Synthetic Environment
### Environmental Process
### Gridded Data
### Point Object State
### Linear Object State
### Areal Object State

## Simulation Management with Reliability
### Create Entity-R
### Remove Entity-R
### Start/Resume-R
### Stop/Freeze-R
### Acknowledge-R
### Action Request-R
### Action Response-R
### Data Query-R
### Set Data-R
### Data-R
### Event Report-R
### Comment-R Message
### Record Query-R
### Set Record-R
### Record-R

## Information Operations
### Information Operations Action
### Information Operations Report

## Live Entity
### Time Space Position Information
### Appearance
### Articulated Parts
### LE Fire
### LE Detonation

## Non-Real-Time Protocol
