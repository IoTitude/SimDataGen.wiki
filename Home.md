Welcome to the SimDataGen wiki!

##Release plan

###Release plan for SimDataGen v0.1
| Feature | Status | 
|:----:|:----:|:-----:|
|Inserting data continuously into Cassandra database| Done |
|Adjustable speed of updating the data in the database| Done |
|Basic Logging System| Done |

###Release plan for SimDataGen v0.2
| Feature | Status | 
|:----:|:----:|:-----:|
|Measuring locations having their own python class| Done |
|Migration to an updated database schema| Done |
|Adding multiple measuring locations| Done |
|Adding measurement calculations| Done |
|Basic incoming/outgoing flow system in the measuring wells| Done |

###Release plan for SimDataGen v0.3
| Feature | Status | 
|:----:|:----:|:-----:|
|Visualization for the data in the database| Done |
|Changing the parameters of an existing well| Done |
|Adding a new well with custom parameters| Done |
|Displaying existing wells and their information| Done |
|Removing extra wells| Done |
|Adding an error scenario| Done |

##Software structure

###Class diagram (OOD)
[[https://github.com/IoTitude/SimDataGen/wiki/images/SimDataGen_class_diagram_relation.png]]

###Database configuration
Installation begins when the user runs the installation_sdg.sh shell script, this script runs a python file (sdg_install.py) which asks the user information required to connect to a Cassandra database,
after that the script creates a file from which the database_connect file requests information.

###Program startup
The program is started by running start_sdg.sh shell script, which, in turn starts SDG_main.py file.
SDG_main serves as the programs UI and asks the user to input a number corresponding to the desired functionality.   
SDG_main rejects all other inputs until the 10 well simulation is started, this simulation starts 10 predefined wells in a separate thread
and starts updating their information to the Cassandra database.

###Other functionality
Once the user has started the simulation, it becomes possible to alter the simulation in a number of ways.

#####Changing delay time
By using this feature the user can alter the gap in time between each update cycle in the database (default: 5 seconds). The program asks the user to input a value in full seconds and alters the delay time accordingly.

#####Simulator animation
Starts a Matplotlib figure that shows the water surface level in every active well

#####Changing a well's parameters
The program asks the user which parameter and the value they wish to change and then changes it

#####Adding a new well
Utilizes user input to create a new well with defined parameters

#####Clearing extra wells
Removes all extra wells added, returning the amount of wells to 10

#####Display well data
Displays general information regarding each well, the user can then request more specific information from a single well

#####Error mode
Enables error mode, where the user can can cause malfunctions in the wells. Currently only an overflow malfunction is supported, this causes the water's surface level to rise beyond it's intended amount.