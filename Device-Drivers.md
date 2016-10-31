Controlling a device from poseiden works with Driver packages, A Driver Package contains the 'Connector', the 'driver' and the 'interface'

### The Connector 
A Connector is a simple class used to connect and control external devices.  It is also responsible for the initial installation of a driver package, it has the possibility to safe id's and data. if required it can span Devices 

### The Driver
This static class gets called from the functions defined in the interface yaml and will use the Connector to send signals to a device. 

### The Interface
The interface is a yaml containing a description of a device, poseiden uses this file to generate a device in memory. it contains the names of list and value's that are responsible for changing or updating a device
 