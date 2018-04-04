This page outlines the types of PDUs that DIS uses. More detailed information can be found in IEEE 1278.1 chapter 5.

## Entity Information/Interaction Family
### [Entity State PDU](https://github.com/open-dis/DISTutorial/wiki/Entity-State-PDU)

The ESPDU communicates the following information about the entity's state. It is often the most used PDU.

### [Collision PDU](https://github.com/open-dis/DISTutorial/wiki/Collision-PDU)
Collision PDUs are used to communicate collisions between two simulated entities or between an entity and an object in the simulated world. 

### [Collision-Elastic PDU](https://github.com/open-dis/DISTutorial/wiki/Collision-Elastic-PDU)
Collision-Elastic PDUs provide a mechanism for introducing high-fidelity interactions in DIS exercises. 

### [Entity State Update PDU](https://github.com/open-dis/DISTutorial/wiki/Entity-State-Update-PDU)
The ES Update PDU reduces network bandwidth by communicating only specific non-static information about an entity's state. This is a complement to, not replacement for, the ESPDU. Information contained mirrors the ESPDU.

### [Attribute PDU](https://github.com/open-dis/DISTutorial/wiki/Attribute-PDU)

The Attribute PDU serves two functions. It is a means to extending a PDU with additional information not defined in the PDU itself. It may also be used to communicate attributes that are not associated with a specific PDU type. The attribute PDU contains the following information:

## Warfare
### [Fire PDU](https://github.com/open-dis/DISTutorial/wiki/Fire-PDU)
The Fire PDU communicates information associated with the firing of a weapon or expendable. This information feeds visuals, sensors, and effects at the moment of firing and is used to identify the firing entity. 

### [Detonation PDU](https://github.com/open-dis/DISTutorial/wiki/Detonation-PDU)

The Detonation PDU communicates the impact or detonation of a munition, non-munition explosion, or the burst/ignition of an expendable. 

### Directed Energy Fire
### Entity Damage Status

## Logistics Family
### Service Request
### Resupply Offer
### Resupply Received
### Resupply Cancel
### Repair Complete
### Repair Response

## Simulation Management Family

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

## Distributed Emission Regeneration Family
### Electromagnetic Emission
### Designator
### Underwater Acoustic
### IFF
### Supplemental Emission/Entity State

## Radio Communications Family
### Transmission
### Signal
### Receiver
### Intercom Signal
### Intercom Control

## Entity Management Family
### Aggregate State
### IsGroupOf
### Transfer Ownership
### IsPartOf

## Minefield Family
### Minefield State
### Minefield Query
### Minefield Data
### Minefield Response Negative Acknowledgment

## Synthetic Environment Family
### Environmental Process
### Gridded Data
### Point Object State
### Linear Object State
### Areal Object State

## Simulation Management with Reliability Family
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

## Information Operations Family
### Information Operations Action
### Information Operations Report

## Live Entity Family
### Time Space Position Information
### Appearance
### Articulated Parts
### LE Fire
### LE Detonation

## Non-Real-Time Protocol Family
