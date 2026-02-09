# Code samples for Ludeon studio

Code samples are taken from the project where I worked on developing low-level local multiplayer using Unity Transport as a base for custom implementation.  
There are multiple scripts present in the repository because they serve as a dependency for Fragmentation. cs and would provide a bigger picture on the general framework of the network system.
The code pieces were chosen because they show that I can plan and implement bigger systems, making the game feature implementation an easy task and allowing the use of data transition of any size without restraints.

## Fragmentation.cs
The default fragmentation pipeline within the package did not provide the necessary functionality, so a custom one was implemented. It splits the payload into multiple batches of data and creates a header for the data with all the information about the batches' count.

## NetworkObject.cs
An abstract class that is aimed to be inherited by the other class containing actual data to be sent to the server/user.

## NetworkPacket.cs
Wrapper for the data to be sent. Functions as a serializer/deserializer for the data.
