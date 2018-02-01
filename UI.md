![Wire Frame](https://github.com/MockCode/MockCode/wiki/images/wireframe.png)

# UML

React native is a non object oriented language so classes and methods do not translate perfectly. The UML shows the relationship between screens

![UML](https://github.com/MockCode/MockCode/wiki/images/uml.png)

MonitorInterface, MasterInterface, PatientInterface, and loginInterface are components implemented in react that are user interfaces. They all share common functions as described by inheriting from app.
The interfaces operate separately from the network controller which handles all data in the app.

Network controller established a mesh network between devices and uses mutli-cast to pass messages between devices. 
This will be separate from the ui an will run at all times connecting devices. Callbacks will be used to pass messages from the interface component to the network controller which forwards messages between all other devices in the network.

There is no concept of master-slave and all messages can be sent and recieved by all devices. Message filters are used in network controller to handle only the messages required by the current user interface (monitor interface, patient interface ...)


# Story Board

View the [interactive](https://pr.to/8CT7VS/) story board for our app. 
