## Publishing and Entities

Typically one host publishes information about an entity--perhaps a tank, a ship, or an aircraft. We want to make information about this entity made available to others, which may be a host across the lab or across the continent. How?

In DIS this is done in a simple way, though it may make an inefficient use of bandwidth. Remember, DIS is a peer-to-peer architecture--no central server server is assumed to exist. Hosts learn about entities but not by contacting a central server. 

Let's assume a weapon is being simulated in DIS. The tank is controlled by a person at a user control station that allows him to drive and to fire the cannon. How do other hosts, also performing the same simulation, learn about the tank driven by this host? 

There are some issues here. For example, what if we've had the full simulation up for an hour, and a new application has started? We can't just grab a list of all the other entities in the simulation; that changes over time. The application joining must also get a full list of the entities of the simulation. 

Using the Entity State PDU (ESPDU) makes this fairly straight forward. As you recall, or read about in the ESPDU session, the ESPDU contains information such as the [Entity ID](https://github.com/open-dis/DISTutorial/wiki/Entity-Identifiers).

