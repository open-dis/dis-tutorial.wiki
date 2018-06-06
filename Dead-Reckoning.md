Dead reckoning is a method for the estimation of the position and orientation of an entity, based on a previously known position and orientation and estimates of the passage of simulation time and motion. We know the entity position and orientation was previously reported by the sender, but sometimes can't send an dedicated PDU sending data updates quickly enough. The purpose of dead reckonings use in simulation is to limit the issue rate of ESPDUs.

See IEEE 1278.1 Annex E for specifics on the dead reckoning model and governing formulas.

Estimating the positions and orientations of other entities, it is not necessary to receive a report about every change in position and orientation more often than it can be sent. Perhaps we sent an ESPDU for a tank's position once every two seconds, and the tank is driving on a straight line. We'd like to update the position every 1/30th of a second that occurs in the entity's course, even though we receive an update ESPDU every 2 seconds.

This issuance of dead reckoning information that has crossed threshold values is managed both by issuing and receiving simulations. The receiving simulation might not care about getting a position update every two seconds, or it may care deeply about the matter, and as a result run an estimated position algorithms. On the other hand the PDU position and speed generation software knows something about what the entity plans on doing. If the tank is driving in an unaccelerated straight line it's the simulator generating that has the best information. This allows us to not sent a PDU very often. It also allows the generating simulation, by running it's own dead reckoning thread, to discover when receivers are likely to have bad simulation positions, and resend.

The sender knows it's own position, speed acceleration, and orientation, and includes this in the information sent with the entity state PDU. If it wants the receiving simulation to make use of dead reckoning (DR) it can fill out the expected fields. It can locally run its own speed estimate, and immediately send an ESPDU update when it expects to.

The IEEE-1278 Annex E says 

>A DRM notation shall consist of three elements. The first element shall indicate whether the model specifies rotation as either fixed (F) or rotating (R). The second element shall specify dead reckoning rates to be held constant as either rate of position (P) or rate of velocity (V). The third element shall specify the coordinate system to be used with the dead reckoning algorithm as either world coordinates (W) or body axis coordinates (B). The second element identifies the algorithm as being first (P) or second (V) order with respect to position. If the first element specifies rotation (R), the algorithm is first order with respect to orientation.
>
>This notation may be summarized as follows: 
>
>DRM (F or R, P or V, W or B)
>
>For example, a DRM that considers orientation fixed and a constant rate of position in world coordinates would be expressed as:
>
>DRM (FPW)

The fields to be kept updated here are in the ESPDU object. The fields below use the Java API--what's more, the API using open-dis. Other languages or implementations can use different method calls if the designer has made different decisions. 

>DeadReckoningParameters	getDeadReckoningParameters() 
>setDeadReckoningParameters(DeadReckoningParameters pDeadReckoningParameters)
>
>Vector3Double	getEntityLocation()
>setEntityLocation(Vector3Double pEntityLocation) 
> 
>Vector3Float	getEntityOrientation() 
>setEntityOrientation(EulerAngles pEntityOrientation)
>
>setEntityLinearVelocity(Vector3Float pEntityLinearVelocity) 
>Vector3Float	getEntityLinearVelocity()

The DeadReckoningParameters object holds several values, including 

>setEntityAngularVelocity(Vector3Float pEntityAngularVelocity) 
>setEntityLinearAcceleration(Vector3Float pEntityLinearAcceleration)

>setParameters(short[] pParameters)
>setDeadReckoningAlgorithm(short pDeadReckoningAlgorithm)
>
>setParameters(short[] pParameters)


The DeadReckoningParameter values are kept in a class:

~~~
public class DeadReckoningParameters extends Object implements Serializable
{
   /** Algorithm to use in computing dead reckoning. See EBV doc. */
   protected short  deadReckoningAlgorithm;

   /** Dead reckoning parameters. Contents depends on algorithm. */
   protected short[]  parameters = new short[15]; 

   /** Linear acceleration of the entity */
   protected Vector3Float  entityLinearAcceleration = new Vector3Float(); 

   /** Angular velocity of the entity */
   protected Vector3Float  entityAngularVelocity = new Vector3Float(); 
~~~
