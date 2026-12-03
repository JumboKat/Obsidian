![[Pasted image 20261203140111.png]]
HLS is comprised of a series of steps:
- **C simulation**: runs the C++ on the PC, checks if the algorithm is correct (compares against a reference checksum)
- **C synthesis**: builds the hardware (schedule + binding). Tells you the latency, II per loop, DSP/BRAM/LUT/FF estimates.
- **C/RTL co-sim**: simulates the generated RTL with the same test bench. Checks if the hardware is correct, reports real cycle count and waveforms.
- **export .xo**: packages the block and its ports.
- **v++ -1**: links it into the platform, runs Vivado
