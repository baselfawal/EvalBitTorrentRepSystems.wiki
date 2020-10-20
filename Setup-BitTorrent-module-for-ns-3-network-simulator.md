## Compilation of Net-Sim3
Below are the steps to prepare for and compile Net-Sim version 3.18.2 (since it is compatible with the BitTorrent simulator we have used).
The steps are taken with help from YouTube video series (Choudhary, 2014):
1. After setting up your Linux server (Ubuntu), you need to update your OS
 `sudo apt-get update`
1. ns-3 requires many prerequisite libraries the following command installs all the prerequisite libraries credit to (Choudhary, 2014).

`sudo apt-get install gcc g++ python python-dev mercurial bzr gdb valgrind gsl-bin libgsl0-dev libgsl0ldbl flex bison tcpdump sqlite sqlite3 libsqlite3-dev libxml2 libxml2-dev libgtk2.0-0 libgtk2.0-dev uncrustify doxygen graphviz imagemagick texlive texlive-latex-extra texlive-generic-extra texlive-generic-recommended texinfo dia texlive texlive-latex-extra texlive-extra-utils texlive-generic-recommended texi2html python-pygraphviz python-kiwi python-pygoocanvas libgoocanvas-dev python-pygccxml`

1. Extract the source code of ns3 to a folder location in your computer (source code can be downloaded from https://www.nsnam.org/

`tar –xvf ns-allinone-3.20.tar.bz2`
1. Compile everything:

`./build.py --enable-examples --enable-tests`
1. To test ns3, copy an example file `first.cc` from “examples” folder to the “scratch” folder and run it using waf.
`./waf --run scratch/first`
![VODSIMTest Run](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/VODSIMTest_Run.png)
Optional to test if ns-3 is fine:
`./test.py`
`./test.py – core (to test core libraries)`

1. Optional Debug examples Debug mode will allow you to see the output

`./waf -d debug --enable-examples --enable-tests –configure`

## Compiling BitTorrent Simulator Library (VODSim):
VODSim is an additional library to the existing ns-3.18+ installation developed by (Weingartner, et al., 2012) below is the steps to extract and compile the BitTorrent simulator VODSim:
1. After compiling your ns3 compilation as per 11.1 download the VODSIM files from https://code.comsys.rwth-aachen.de/redmine/projects/vodsim
1. Move VODSim into your ns-3 folder and extract it. 

`tar –xvf VODSim-0.3.4.tar.bz2`
1. To enable MPI support, add  `--enable-mpi. using . /waf build`.
1. Test run , below extract showing the 
![VODSIM Run](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/VODSIM_Run.png)

## Installing NetAnim
NetAnim is used for network visualization,
Before compiling NetAnim you need to install the Pre-requisite software packages 
First install Synaptic tool to help download packages: `sudo apt-get install synaptic`
Then install the below software packages.
`Qt4-qmake`
`Libqt4-dev`
`Libxml2-dev`

Compilation: 
`make clean`
`qmake NetAnim.Pro`
`make`

Run: `/NetAnim`  you might need to change directory to netanim-3.103 before you run.

To use NetAnim library in your code add the following line:
	`#include "ns3/netanim-module.h"`
Before the simulator run add the following line, which indicates the output file name e.g. anim2.xml
`AnimaitonInterface anim (“anim2.xml”)`
 
