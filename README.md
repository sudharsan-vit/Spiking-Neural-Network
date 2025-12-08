# On-Chip Spiking Neural Network for Sign Recognition
 
> A neuromorphic SNN designed using 180nm CMOS for low-power pattern recognition.

---

## Project Overview
This project implements an on-chip Spiking Neural Network (SNN) for recognizing directional arrow signs (↑ ↓ ← →) using Leaky Integrate-and-Fire (LIF) neurons and unsupervised STDP learning.
Designed using SCL 180nm CMOS technology, the system targets low-power ADAS-like applications, where real-time pattern recognition is essential.
The entire architecture is simulated in Cadence Virtuoso.

**Architecture**  

The SNN consists of three core blocks:
- Input Layer: 15 LIF neurons for a 3×5 pixel image  
-  Synapse Block: Memristive STDP-based synapse with potentiation & depression
-  Output Layer: 4 LIF neurons + Winner-Takes-All logic
-  Summing Amplifier: Verilog-A block to accumulate column outputs

**Key Features**  
- CMOS-based LIF neuron with reduced transistor count
- Memristive STDP synapse enabling unsupervised learning
- Winner-Takes-All decision block for single-class output
- Low-latency spike-based computation
- On-chip training without GPUs



