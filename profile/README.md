<img width="2560" height="800" alt="EngD-BAnner" src="https://github.com/user-attachments/assets/cd32ce3c-c88d-4021-ac92-6c8f7f6751ff" />


Research software from my Engineering Doctorate (EngD) at the University of Edinburgh, on the Sensing, Processing, and AI for Defence and Security programme.

## About the research

My EngD looks at how modern GPUs can run real-time radar signal processing, and where their limits are.

Published work tends to show that GPUs are fast. It says less about why, or about what holds a processing chain back when it handles many receive channels at once. My research measures this on current hardware, looking at:

- **Workload:** which resource limits each stage of the processing chain
- **Data movement:** how getting data onto the GPU affects the time available for processing
- **Execution:** how scheduling work on the GPU changes latency and throughput

Later stages of the EngD look at configurable software architectures for signal processing, and at how such systems could be verified for safety-critical use.

## Projects

| Project | Purpose |
| --- | --- |
| **SIGMA** | Generates synthetic radar data for testing and benchmarking |
| **FINGAL** | A configurable, GPU-accelerated radar processing chain with built-in benchmarking |

The repositories are private while the research is in progress. Code and results will be released alongside publications where possible.

## Contact

For questions about the research, please get in touch through GitHub.
