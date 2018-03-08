# Course work overview
The aim of this project is to develop a collaborative text editor enabled by Bluetooth. In brief, the system connects multiple machines via Bluetooth communication and enables writing and editing text files in collaboration between the machines.
End users can connect their machines using this application to create and edit text files in collaboration, e.g. for group projects. This makes it easier to share work, when group working locally but on multiple machines. Additionally, there is no need for third party systems nor for internet connection, as is the case with cloudbased text editors.
One end-user starts the system, essentially starting a Bluetooth server and working as the host. Other endusers connect to this host. To connect to the host, the clients need to verify themselves with a password, which is created by the host. Then, all the connected users can edit a text-file that is seemingly shared between the users.

## Network 
* One host
* 0-2 clients

## Messaging
* Inserts 
* Deletes
* Authentication (TODO) 
* Log (TODO)
** Joining
** Leaving

## Fault tolerance and recover (+1p)
Restarting the browser and web server is handled gracefully, e.g. state is recovered and other nodes notify their users about the disconnected node
* Host/Client leaves from network (Issue made link )

## Consistency and replication (+1p)
Automatic fail-over to another replica OR using replication as a scaling mechanism
* Clients keeps replicas, which releates to fault tolerance ( Issue made link )

## Naming(+1p)
No hard-coded node addresses: use a discovery mechanism
* Host broadcasts its service with uuid ( already implemented ) 

## Security(+1p)
Communication and data between nodes is encrypted OR the system implements an access control scheme
* Host defines 'password' for service - only authenticated users can join
* Bluetooth uses encryption

## Distributed(+1p) synchronization
Implement one of the synchronization algorithms for accessing shared resources OR for agreeing on the ordering of the events 
* ver1: host orders messages and sync clients

## Communication(+1p)
Use of pub/sub messaging mechanism for node to node communications
* <No ideas yet>


#Extra functionality
 
## Large messages
* Handle large messages <issue>

## Security 
* build encryption mechanism for messages, use passphrase generate encryption keypair ( 

## Saving
* User have menu to save current version to .txt file <save functionality>
## Loading (ver1)
* Before networking, host can load existing document, when clients join  file is shared with clients
## Handle all exceptions
* Known issues: <issue>

 

***
