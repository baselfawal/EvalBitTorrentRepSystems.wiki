PeerSim is written in Java and can run on any java platform, I have run it on both Windows and Linux:
      In Linux:
1. Browse to PeerSim page http://peersim.sourceforge.net/ 
1. Download the BitTorrent implementation http://peersim.sourceforge.net/code/bittorrent.tar.gz
1. Install Java JDK
`Sudo apt-get install default-jre`
`sudo apt-get install default-jdk`
1. Run make all

In Windows environment: ([Source Code](https://github.com/baselfawal/EvalBitTorrentRepSystems/tree/main/BitPeerReputation))
1. Download the source as per above http://peersim.sourceforge.net/code/bittorrent.tar.gz
   You can use 7-Zip software to extract the tar files in Windows folder.
1. Open Eclipse and Create a new Java Project
1. In the project path click Browse and use the existing folder where extracted is located
1. Before compilation and run make sure to list the three libraries in the “Java Build Path” --> Libraries --> Add Library (as per the screen shot below)
![Libraries for building Simulator](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/LibrariesforbuildingSimulator.png)
Example for running PeerSim simulator from command line:

`java -cp "peersim-1.0.5.jar;jep-2.3.0.jar;djep-1.0.0.jar" peersim.Simulator example/config-example1.txt`
Running Simulator from within Eclipse IDE:
Right click on Project and choose run as Java application and select Simulator- peersim as shown in the screen shot below

![Running Simulator from the IDE](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/RunningSimulatorIDE.png)

You will need also to specify the configuration file argument
Click Run --> Run Configuration …--> Arguments and enter the name of the configuration file used e.g. `.\config-BitTorrent.cfg`
![Providing Runtime Argument for PeerSim](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/ProvidingRuntimeArgumentPeersim.png)
You can also go for a clean build by using Project --> Clean … to rebuild the project.
5.2.1	Adding a selfish peer
Modify class BitTorrent.java to add the selfish status property
Add selfish property and set and get methods
Modify class NodeInitializer.java to generate selfish peer to the distribution by adding the distribution parameters
Add the parameter to the configuration file
Modify the BTObserver.java to display the status of the selfish
	`Modify getProbability()` to generate a selfish distribution
And modify 
I have realized that there is a bug, the last piece of the last leecher takes too much time to complete
First modified the configuration file to add additional for the experiment to add a selfish peers, newer distr is leecher distribution, seeder distr is seeder distribution
`init.net peersim.bittorrent.NetworkInitializer`

`init.net.protocol bittorrent`

`init.net.transport urt`

`init.net.newer_distr 60`

`init.net.seeder_distr 15`

`init.net.selfish_distr 25`

In the NodeInitializer.java class I have added a code to initialize with selfish peers
The selfish peer will decline any REQUEST message for a uploading a piece to other peer.
