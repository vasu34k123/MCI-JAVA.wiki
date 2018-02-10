Jenkins uses a Master-Slave architecture to manage distributed builds. In this architecture, Master and Slave communicate through TCP/IP protocol.

In master-slave architecture of Jenkins, master represents basic installation of Jenkins and it handles all tasks for build system.

Jenkins master is used to handle following things:

Scheduling build jobs.
Dispatching builds to the slaves for the actual execution.
Monitor the slaves (possibly taking them online and offline as required).
Recording and presenting the build results.
A Master instance of Jenkins can also execute build jobs directly.
A slave is a computer that is set up to offload build projects from the master and once connection is established between master and slave , tasks distribution is done automatic. Each slave runs a separate program called a “slave agent” . There is no need to install the full Jenkins on a slave. There are various ways to start slave agents, but in the end the “slave agent” and “Jenkins master” needs to establish a bi-directional communication link (for example a TCP/IP socket.) in order to operate.

Following are the characteristics of Jenkins Slaves:

It hears requests from the Jenkins Master instance.
Slaves can run on a variety of operating systems.
The job of a Slave is to do as they are told to, which involves executing build jobs dispatched by the Master.

