This package implements the majority of the functional elements of the Upstream DAQ's readout subsystem.

## Data-flow Diagram (DFD)
The functional elements are seen on the following DFD. Color codes indicate the ownership (or responsibility) of the DAQ subsystems: <span style="color:blue">Dataflow (=blue)</span> and <span style="color:red">Upstream DAQ (=red)</span>.
![functional-elements](https://cernbox.cern.ch/index.php/s/YmXmHC7LpsCjGjT/download)

## Domains
Individual domains represent a substantially different path of the raw data, including some sort of data interpretation, transformation, formatting, or buffering. Functional elements marked with __italicized__ text.

1. **Trigger Primitive (TP) handling domain**: The readout is responsible for __generating trigger primitives__ from raw data, and __format__ these TPs to the agreed data-format. After this, the TPs can be __buffered__ and __streamed__ for other subsystems (most importantly, to Dataselection).