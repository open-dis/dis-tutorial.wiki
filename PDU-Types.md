PDUs are grouped into certain different related tasks. Some PDUs are used for shooting, and some to move trucks or tanks, or reflect the collision of two entities. To make sure the PDUs are handled correctly the header has a field in which the PDU group is specified. The entity state PDU header message has its "type" set to "Entity Information/Interaction" represented by a single number, in this case 1 (in a binary form). A cannon fire or shell explosion PDU has header fields as well, but different groups. 

Here's some reasoning about PDU types, for example "Entity Information" and "Combat". After this lists of what PDUs belong to what family are listed. Remember that the PDU family and PDU type fields are in the header, and important to applications. Many DIS application programs don't use all DIS features. 

## No Family

Sometimes programmers overlook setting up default family values in the header values. Without having values for fields you could cause problems. (From your own programming standpoint, you should discard a PDU with a zero in the PDU Header field.) Perhaps one simulation will receive and decode DIS families for PDUs it can't handle, such as logistics or radio communication. Not handing off those PDUs to decode can save some cycles. 

More information about PDU types in the IEEE-1278.1 document, starting at page 26, from which I am quoting in part.

## Entity Information/Interaction Family

The unique ID of the family is 1.

"The PDUs that provide basic entity and entity collision information are listed under this functional area. An entity is a physical object in the synthetic environment that is created and controlled by a simulation that is affected by the exchange of DIS PDUs. An entity may be a live, virtual, or constructive entity. Examples of entities are as follows: tanks, submarines, ships, aircraft, missiles, buildings, bridges, spacecraft, and life forms such as humans and animals. Information on an entity is sent initially, upon change, and at heartbeat intervals. Such information is designed to support a mixed environment of lower and higher fidelity simulations and visual, aural, and sensor models. A variety of data records allows a specific entity to convey additional attributes needed to support higher fidelity simulations. PDUs can be extended using an attribute message.

Collision interactions that are currently supported include elastic and in-elastic collisions. If two entities collide, the simulations controlling the entities have to be informed of the collision. A message about the collision is sent by each simulation when it detects that its entity has collided with another entity. Each simulation determines the damage to its own entity based on information in the collision message."

## Warfare

"The PDUs that provide basic warfare information are contained in this functional area. These PDUs support the firing or launch of weapons, including directed energy weapons, the detonation of munitions, the simulation of non-munition explosions, the release of expendables, and the calculation and dissemination of damage effects. When an entity fires a weapon or releases an expendable, the simulation controlling the entity communicates information regarding the fire event that may be needed by other simulations. The detonation of munitions, non-munitions (e.g., fuel tanks), and expendables is also communicated by the simulation controlling the munition, explosion, or expendable. Using the information in the detonation message, all simulation applications controlling affected entities assess damage to their entities. Directed energy weapons are supported by conveying detailed characteristics of the energy deposition such as the type of weapon, duration, and beam shape. The effects of weapons fire, collisions, or other sources of damage are communicated in entity damage status messages."

## Logistics

"Repair and resupply logistic services are modeled in a simulation exercise by means of the logistics PDUs. Messages representing requests for services and the transfer of supplies are exchanged between simulations that are providers of the repair or resupply service and those simulated entities in need of such services."

## Simulation Management

PDUs used to manage an exercise and facilitate the operation of the exercise network are contained in the simulation management function. DIS management functions are divided into network management and simulation management. Basic network management functions such as load management, monitoring of nodes and gateways, and error reporting are covered by standard network protocols and tools and are not addressed by the Simulation Management function. Functions of simulation management covered by the Simulation Management function include starting, restarting, pausing, and stopping an exercise; exchanging initialization data; ordering the instantiation and removal of entities; and supporting data collection and dissemination.

## Distributed Emission Regeneration 

"This functional area supports the simulation of designator lasers; active electromagnetic emitters such as radars and electronic identification and surveillance systems; and active acoustic emissions such as from sonar systems. The messages representing these emission sources are designed to provide sufficient data to allow a receiving sensor simulation to properly detect and interact with the emitter source. The local receiving model recreates the interaction of the system being simulated by using operational parameters in the received PDU along with information from stored databases that describe the system’s capabilities."

## Radio and Intercom Communications. 

"Audio and digital message communications play an important role in DIS exercises. The sending (transmitting) entity sends a message defining the details of the communicating device and then the communicated message (voice or digital data). Entities receiving the message can determine their capability to receive the transmitted data and subsequently how to process the received data. Audio communication includes both radio and intercom communications. Tactical data link messages may be conveyed using PDUs in this functional area regardless of which medium is used to send the messages (i.e., a radio, satellite link, a land-based cable, wide area networks, or any other form of communications)."

## Entity Management

"This functional area supports larger DIS exercises by providing mechanisms to allow the aggregation or grouping of entities during an exercise and for the reporting of the state of the group or aggregate in place of the states of the individual entities. Specific protocols are contained in this standard that support these capabilities and the capability to transfer the ownership of an entity from one simulation to another."

## Minefields

"The simulation of minefields and individual mines is supported by the PDUs that belong to this functional area. The exchange of information about mines and minefields can be executed in either a heartbeat or a query response mode."

## Synthetic Environment 

"PDUs within this functional area support the simulation of nonentity synthetic environment objects such as weather, diurnal effects, natural and human-made disturbances (e.g., volcano explosions, earthquakes, and dust and smoke clouds from vehicles or explosions), and terrain-, space-, and water-related environments. This information may include changes to the synthetic environment objects, for instance, the dispersion of chemical clouds over time or changes in terrain by either engineering effects, such as the construction of a bridge or a berm or the destruction of buildings, or by natural effects such as flooding."

## Simulation Management with Reliability. 

"PDUs within this functional area perform the same tasks as the Simulation Management family [see item d)]. In addition, this family specifies mechanisms for reliable communication so that critical management tasks are completed even if individual PDUs are dropped."

## Information Operations 

"Information Operations (IO) supports the interoperability of simulated electronic warfare, computer network operations, military deception, and similar operations used to influence or disrupt enemy decision making. DIS conveys the details of IO attacks in IO action messages. IO Action messages can also contain the predicted effects of an attack. The actual effects of an attack are communicated in IO report messages."

## Non-Real-Time Protocol 

"Most DIS exercises operate with a human in the loop or have other real- time requirements; therefore, simulation time has to advance at the same rate as real-world time. However, this standard supports other time methods to allow simulation time to advance at a rate other than real-world time. This is accomplished by describing how existing DIS messages can be used to support non-real-time exercises and experiments."

## Live Entity Information/Interaction 

"PDUs have been developed with a smaller footprint to support live participants using instrumented ranges where there is limited bandwidth. Live entities include life forms such as soldiers, vehicles, aircraft, and ships. DIS is one of several protocols used on instrumented ranges. In some cases, a gateway may convert live participants represented by DIS or other protocols used on a range into regular simulation entities. In this case, DIS supports the identification of a simulated entity as representing a live participant."

# PDU Type Table


| PDU Family Names and Number| PDU Names and Numbers |  
| ---------- | --------- |
| **Entity Information/Interaction (1)** | Entity State PDU  (1), Collision PDU (4), Collision-Elastic (66), Entity State Update (67), Attribute (72)|
| **Warfare (2)** | Fire PDU (2), Detonation PDU (3), Directed Energy Fire (68), Entity Damage Status (69) |
| **Logistics (3)** | Service Request PDU (5), Resupply Offer PDU (6), Resupply Received PDU (7), Resupply Cancel PDU (8), Repair Complete PDU (9), Repair Response PDU (10) |
| **Radio Communications (4)** | Transmitter (25), Signal (26), Receiver (27), Intercom Signal (31), Intercom Control (32)|
| **Simulation Management (5)** |Create Entity PDU (11), Remove Entity (12), Start/Resume (13),  Stop/Freeze (14), Acknowledge (15), Action Request (16) Action Response (17), Data Query (18), Set Data (19), Data (20), EventReport (21), Comment (22) |
| **Distributed Emission Regeneration (6)** |  Electromagnetic Emission(23), Designator PDU (24), Underwater Acoustic (UA) (29), IFF (28),Supplemental Emission/Entity State (SEES) (30) |
| **Entity Management (7)** | Aggregate State (33), IsGroupOf (34), Transfer Ownership (35), IsPartOf (36) |
| **Minefield (8)**| IsPartOf (36),  Minefield State (37), Minefield Query (38), Minefield Data (39), Minefield Response Negative Acknowledgment (NACK) (40) |
|**Synthetic Environment (9)** | Environmental Process (41), Gridded Data (42), Point Object State (43), Linear Object State (44), Areal Object State (45) |
|**Simulation Management with Reliability (10)**| Create Entity-R (51), Remove Entity-R (52), Start/Resume-R (53), Stop/Freeze-R (54), Acknowledge-R (55), Action Request-R (56), Action Response-R (57), Data Query-R (58), Set Data-R (59), Data-R(60), EventReport-R(61), Comment-RMessage(62), RecordQuery-R(65), SetRecord-R(64), Record-R(63) |
|**Information Operations (13)**| Information Operations Action (70), Information Operations Report (71) |
|**Live Entity (LE) (11) (defined in Clause 9)**| Time Space Position Information (TSPI) (46), Appearance (47), Articulated Parts (48), LE Fire (49), LE Detonation (50) |
|**Non-Real-Time Protocol (12)**| Defined in IEEE-1268.1 Clause 8 |


### [Entity State PDU](https://github.com/open-dis/DISTutorial/wiki/Entity-State-PDU)

The ESPDU communicates the following information about the entity's state. It is often the most used PDU. The value of ESPDU PDU type field in the header is 1. A link to a Javadoc documentation is available.

### [Collision PDU](https://github.com/open-dis/DISTutorial/wiki/Collision-PDU)

Collisions are PDU ID 4.

The Collision PDUs are used to communicate collisions between two simulated entities or between an entity and an object in the simulated world. 

### [Collision-Elastic PDU](https://github.com/open-dis/DISTutorial/wiki/Collision-Elastic-PDU)

Collision-Elastic PDUs have ID 66

Collision-Elastic PDUs provide a mechanism for introducing high-fidelity interactions in DIS exercises. 

### [Entity State Update PDU](https://github.com/open-dis/DISTutorial/wiki/Entity-State-Update-PDU)

The Entity State Update PDU has an ID of 67.

The ES Update PDU reduces network bandwidth by communicating only specific non-static information about an entity's state. This is a complement to, not replacement for, the ESPDU. Information contained mirrors the ESPDU.

### [Attribute PDU](https://github.com/open-dis/DISTutorial/wiki/Attribute-PDU)

The Attribute PDU has an ID of 72

The Attribute PDU serves two functions. It is a means to extending a PDU with additional information not defined in the PDU itself. It may also be used to communicate attributes that are not associated with a specific PDU type.

## Warfare Family

The Warfare Family has a value of 2.

### [Fire PDU](https://github.com/open-dis/DISTutorial/wiki/Fire-PDU)

The PDU type is 2.

The Fire PDU communicates information associated with the firing of a weapon or expendable. This information feeds visuals, sensors, and effects at the moment of firing and is used to identify the firing entity. 

### [Detonation PDU](https://github.com/open-dis/DISTutorial/wiki/Detonation-PDU)

The PDU type is 3.

The Detonation PDU communicates the impact or detonation of a munition, non-munition explosion, or the burst/ignition of an expendable. 

### [Directed Energy PDU](https://github.com/open-dis/DISTutorial/wiki/Directed-Energy-PDU)

The PDU type is 68.

The Directed Energy PDU relates to lasers.

### [Entity Damage Status PDU](https://github.com/open-dis/DISTutorial/wiki/Entity-Damage-Status-PDU) 


Type PDU type is 69.

Energy damage also relates to lasers.

## Logistics Family

### [Service Request PDU](https://github.com/open-dis/DISTutorial/wiki/Service-Replace-PDU)
### [Resupply Offer PDU](https://github.com/open-dis/DISTutorial/wiki/Resupply-Offer-PDU)
### [Resupply Received PDU](https://github.com/open-dis/DISTutorial/wiki/Resupply-Received-PDU)
### [Resupply Cancel PDU](https://github.com/open-dis/DISTutorial/wiki/Resupply-Cancel-PDU)
### [Repair Complete PDU](https://github.com/open-dis/DISTutorial/wiki/Repair-Complete-PDU)
### [Repair Response PDU](https://github.com/open-dis/DISTutorial/wiki/Repair-Response-PDU)

## Simulation Management Family

### [Create Entity PDU](https://github.com/open-dis/DISTutorial/wiki/Create-Entity-PDU)
### [Remove Entity PDU](https://github.com/open-dis/DISTutorial/wiki/Remove-Entity-PDU])
### [Start-Resume PDU](https://github.com/open-dis/DISTutorial/wiki/Start-Resume-PDU)
### [Stop-Freeze PDU](https://github.com/open-dis/DISTutorial/wiki/Stop-Freeze-PDU)
### [Acknowledge PDU](https://github.com/open-dis/DISTutorial/wiki/Acknowledge-PDU)
### [Action Request PDU](https://github.com/open-dis/DISTutorial/wiki/Action-Request-PDU)
### [Action Response PDU](https://github.com/open-dis/DISTutorial/wiki/Action-Response-PDU)
### [Data Query PDU](https://github.com/open-dis/DISTutorial/wiki/Data-Query-PDU)
### [Set Data PDU](https://github.com/open-dis/DISTutorial/wiki/Set-Data-PDU)
### [Data PDU](https://github.com/open-dis/DISTutorial/wiki/Data-PDU)
### [Event Report PDU](https://github.com/open-dis/DISTutorial/wiki/Event-Report-PDU)
### [Comment PDU](https://github.com/open-dis/DISTutorial/wiki/Comment-PDU)

## Distributed Emission Regeneration Family

### [Electromagnetic Emission PDU](https://github.com/open-dis/DISTutorial/wiki/Electromagnetic-Emission-PDU)
### [Designator PDU](https://github.com/open-dis/DISTutorial/wiki/Designator-PDU)
### [Underwater Acoustic PDU](https://github.com/open-dis/DISTutorial/wiki/Underwater-Acoustic-PDU)
### [IFF PDU](https://github.com/open-dis/DISTutorial/wiki/IFF-PDU)
### [Supplemental Emission-Entity State PDU](https://github.com/open-dis/DISTutorial/wiki/Supplemental-Emission-Entity-State-PDU)

## Radio Communications Family

### [Transmission PDU](https://github.com/open-dis/DISTutorial/wiki/Transmission-PDU)
### [Signal PDU](https://github.com/open-dis/DISTutorial/wiki/Signal-PDU)
### [Receiver PDU](https://github.com/open-dis/DISTutorial/wiki/Receiver-PDU)
### [Intercom Signal PDU](https://github.com/open-dis/DISTutorial/wiki/Intercom-Signal-PDU)
### [Intercom Control PDU](https://github.com/open-dis/DISTutorial/wiki/Intercom-Control-PDU)


## Entity Management Family

### [Aggregate State PDU](https://github.com/open-dis/DISTutorial/wiki/Aggregate-State-PDU)
### [IsGroupOf PDU](https://github.com/open-dis/DISTutorial/wiki/IsGroupOf-PDU)
### [Transfer Ownership PDU](https://github.com/open-dis/DISTutorial/wiki/Transfer-Ownership-PDU)
### [IsPartOf PDU](https://github.com/open-dis/DISTutorial/wiki/IsPartOf-PDU)

## Minefield Family

### [Minefield State PDU](https://github.com/open-dis/DISTutorial/wiki/Minefield-State-PDU)
### [Minefield Query PDU](https://github.com/open-dis/DISTutorial/wiki/Minefield-Query-PDU)
### [Minefield Data PDU](https://github.com/open-dis/DISTutorial/wiki/Minefield-Data-PDU)
### [Minefield Response Negative Acknowledgment PDU](https://github.com/open-dis/DISTutorial/wiki/Minefield-Response-Negative-Acknowledgment-PDU)

## Synthetic Environment Family

### [Environmental Process PDU](https://github.com/open-dis/DISTutorial/wiki/Environmental-Process-PDU)
### [Gridded Data PDU](https://github.com/open-dis/DISTutorial/wiki/Gridded-Data-PDU)
### [Point Object State PDU](https://github.com/open-dis/DISTutorial/wiki/Point-Object-State-PDU)
### [Linear Object State PDU](https://github.com/open-dis/DISTutorial/wiki/Linear-Object-State-PDU)
### [Areal Object State PDU](https://github.com/open-dis/DISTutorial/wiki/Areal-Object-State-PDU)

## Simulation Management with Reliability Family

### [Create Entity-R PDU](https://github.com/open-dis/DISTutorial/wiki/Create-Entity-R-PDU)
### [Remove Entity-R PDU](https://github.com/open-dis/DISTutorial/wiki/Remove-Entity-R-PDU)
### [Start-Resume-R PDU](https://github.com/open-dis/DISTutorial/wiki/Start-Resume-R-PDU)
### [Stop/Freeze-R PDU](https://github.com/open-dis/DISTutorial/wiki/Stop-Freeze-R-PDU)
### [Acknowledge-R PDU](https://github.com/open-dis/DISTutorial/wiki/Acknowledge-R-PDU)
### [Action Request-R PDU](https://github.com/open-dis/DISTutorial/wiki/Action-Request-R-PDU)
### [Action Response-R PDU](https://github.com/open-dis/DISTutorial/wiki/Action-Response-R-PDU)
### [Data Query-R PDU](https://github.com/open-dis/DISTutorial/wiki/Data-Query-R-PDU)
### [Set Data-R PDU](https://github.com/open-dis/DISTutorial/wiki/Set-Data-R-PDU)
### [Data-R PDU](https://github.com/open-dis/DISTutorial/wiki/Data-R-PDU)
### [Event Report-R PDU](https://github.com/open-dis/DISTutorial/wiki/Event-Report-R-PDU)
### [Comment-R Message PDU](https://github.com/open-dis/DISTutorial/wiki/Comment-R-Message-PD)
### [Record Query-R PDU](https://github.com/open-dis/DISTutorial/wiki/Record-Query-R-PDU)
### [Set Record-R PDU](https://github.com/open-dis/DISTutorial/wiki/Set-Record-R-PDU)
### [Record-R PDU](https://github.com/open-dis/DISTutorial/wiki/Record-R-PDU)

## Information Operations Family

### [Information Operations Action PDU](https://github.com/open-dis/DISTutorial/wiki/Information-Operations-Action-PDU)
### [Information Operations Report PDU](https://github.com/open-dis/DISTutorial/wiki/Information-Operations-Report-PDU)

## Live Entity Family

### [Time Space Position Information PDU](https://github.com/open-dis/DISTutorial/wiki/Time-Space-Position-Information-PDU)
### [Appearance PDU](https://github.com/open-dis/DISTutorial/wiki/Appearance-PDU)
### [Articulated Parts PDU](https://github.com/open-dis/DISTutorial/wiki/Articulated-Parts-PDU)
### [LE Fire PDU](https://github.com/open-dis/DISTutorial/wiki/LE-Fire-PDU)
### [LE Detonation PDU](https://github.com/open-dis/DISTutorial/wiki/LE-Fire-PDU)

## Non-Real-Time Protocol Family

This page outlines the types of PDUs that DIS programs use. To achieve More detailed information can be found in IEEE 1278.1 chapter 7. The description numbers have not changed since version 5; it is now at release 7. The PDUs sometimes slightly changed names.

To add framework yourself, you can edit a PDU to go with. There are some inherent problems with the programming language you use, and it will be a bit difficult to use a JavaScript language implementation "class structure" with a Java class structure that does exist. Your computer programming language may differ. You can create something similar to this with a language-specific wiki in github. Or you can add new segments to this wiki.
 
~~~
[Some Name PDU](https://github.com/open-dis/DISTutorial/wiki/Some-Name-PDU)
~~~

And then add a page as "Some Name PDU" as a link. 