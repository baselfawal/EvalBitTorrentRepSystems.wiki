## Setup P2P Trust Simulator
1. Browse to https://rtg.cis.upenn.edu/qtm/p2psim.php3
1. Download code package from https://rtg.cis.upenn.edu/qtm/doc/p2p_sim_2009_10_25.zip
1. Extract the zip file, there are two versions one for java and one for C

[Source Code](https://github.com/baselfawal/EvalBitTorrentRepSystems/tree/main/TMSimPeerTrust)

## Generate Trace files and Simulator commands
If you just run the code it will produce a trace file based on default values, I have used MS Excel to generate commands
with different parameters to experiment different scenarios. The below command will generate a trace file for 100 users,
5000 files, with no malicious peers and no pre trusted peers.
![Composing Command line Parameters Using Excel Sheet](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/ComposingCMDLineParametersUsingExcelSheet.png)
`java TraceGenerator -users 100 -files 5000 -trans 10000 -zipf 0.4 -output trace_0.trace -usr:pre_trusted 0 -usr:purely 0 -usr:feedback 0 -usr:provider 0 -usr:disguise 0 -usr:sybil 0 -band:max_conn 2 -band:period 1 -mode:smartgen TRUE -mode:warmup 0`
![P2P Trust Simulator - Trace Generator](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/P2PTrustSimulator_TraceGenerator.png)
After generating the trace file you will need to run the simulator against the trace file and pick one of the trust algorithms
to use.

* None: `java TraceSimulator -input trace_0.trace -tm none -strategy naive`
* Eigen: `java TraceSimulator -input trace_0.trace -tm eigen -strategy naive`
* Tna-SL: `java TraceSimulator -input trace_0.trace -tm tnasl -strategy naive`
* PeerTrust: `java TraceSimulator -input trace_0.trace -tm peertrust -strategy naive`

![Running P2P Trust Simulator](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/RunningP2PTrustSimulator.png)
### Compile and Run
Introducing changes to the code will require compiling `javac TraceSimulator.java` You can run from the TraceGenerator
from the IDE in this case the trace generator will pick the default values for the parameters.

![Running Simulator from IDE](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/RunningP2PSimulatorIDE.png)

**Note:** The C version is faster than the Java and I have use it specifically to run TNA-SL Algorithm as it was
computational intensive

### Introducing new trust to the simulator
[Source Code](https://github.com/baselfawal/EvalBitTorrentRepSystems/tree/main/TMSimPeerTrust)
TraceSimulator Class
1. Add new identifier to TSYS enumerator
1. Initialize the network with the new trust class
![Initialize the network with the new trust class](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/CodeSnippetIntializeNewTrustClass.png)
1. Modify argument parser to parse command line for the new algorithm and create a new class for the new algorithm extended from the TMAlg interface.
![new algorithm extended from the TMAlg interface](https://github.com/baselfawal/EvalBitTorrentRepSystems/blob/main/images/CodeSnippetTrustClass.png)
[Source Code](https://github.com/baselfawal/EvalBitTorrentRepSystems/tree/main/TMSimPeerTrust)