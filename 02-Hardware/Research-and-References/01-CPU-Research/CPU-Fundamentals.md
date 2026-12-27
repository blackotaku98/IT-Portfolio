# CPU Fundamentals



## 1\. Overview



* What is a CPU? A CPU (Central Processing Unit) is the main processor responsible for executing instructions and performing calculations in a computer.
* What is the purpose of a CPU? The CPU coordinates many computer operations and processes instructions from programs.
* Why is the CPU important? The CPU is often described as the brain of a computer.



## 2\. How a CPU Works



### 2.1 How Does a CPU Process Instructions?



A CPU processes instructions by retrieving instructions from memory, interpreting what they mean, and performing the required operations.



The CPU works with several important components:



* Control Unit (CU): Directs and coordinates CPU operations.
* Arithmetic Logic Unit (ALU): Performs arithmetic and logical operations.
* Registers: Small, fast storage locations inside the CPU.
* Cache: Stores frequently accessed data and instructions for faster access.



### 2.2 What Is the Fetch-Decode-Execute Cycle?



The fetch-decode-execute cycle describes the basic process a CPU uses to retrieve, interpret, and execute instructions.



**Step 1: Fetch**



* The CPU retrieves an instruction from memory.
* The instruction is loaded into the CPU for decoding.



**Step 2: Decode**



* The CPU interprets the instruction.
* It determines what operation needs to be performed.



**Step 3: Execute**



* The CPU performs the requested operation.
* This may involve calculations, comparisons, or moving data.



**Step 4: Repeat**



* The CPU continues processing instructions as programs run.



### 2.3 What Is an Instruction?



A CPU instruction is a command that tells the processor to perform a specific operation.



Examples include:



* ADD: Adds two values.
* SUB: Subtracts one value from another.
* LOAD: Loads data into a register.
* STORE: Stores data into memory.
* COMPARE: Compares two values.



### 2.4 What I Learned



* How does the CPU retrieve instructions? The CPU retrieves instructions using addresses that identify where they are stored. Instructions may be supplied from CPU cache or fetched from RAM.
* What happens during decoding? During decoding, the CPU interprets the instruction to determine what operation needs to be performed and what data is required.
* What happens during execution? During execution, the CPU performs the operation specified by the instruction. This could involve calculations, comparisons, or moving data.
* Why are registers important? Registers are small, extremely fast storage locations inside the CPU. They temporarily hold data, instructions, and addresses that the processor needs while performing operations.
* What is the difference between CPU cache and RAM? CPU cache is very fast memory located inside or closely integrated with the processor. It stores frequently accessed data and instructions. RAM is larger main memory that holds programs and data currently being used by the computer. Cache is generally faster but much smaller than RAM.
* The ALU performs arithmetic and logical operations.
* The CU coordinates CPU operations.
* Registers temporarily hold data and instructions inside the CPU.
* CPU cache stores frequently accessed data and instructions.
* The fetch-decode-execute cycle describes how instructions are processed.



### 2.5 Research Questions



1. What is the difference between CPU cores and logical processors? A physical CPU core is an actual hardware processing unit capable of independently executing instructions. A logical processor is an execution context presented to the operating system. Technologies such as Simultaneous Multithreading (SMT) allow one physical CPU core to support multiple logical processors.
2. How does CPU cache improve processing performance? CPU cache improves performance by storing frequently accessed instructions and data close to the processor cores. This allows the CPU to retrieve information faster instead of repeatedly accessing slower system RAM. Cache helps reduce processing delays.
3. What is the difference between CPU base clock speed and boost clock speed? Base clock speed is the processor's specified baseline operating frequency. Boost clock speed is a higher frequency the processor can reach under suitable conditions. Boost frequency depends on factors such as temperature, power limits, and workload.
4. How does CPU temperature affect performance? CPU temperature affects performance through clock-speed scaling and thermal throttling. The CPU can increase or decrease its clock speed depending on workload and operating conditions. When temperatures become too high, thermal throttling reduces CPU speed to control heat and protect the processor.
5. What happens when a CPU reaches 100% utilization? 100% CPU utilization means all available processing capacity is being used. Additional tasks may have to wait for CPU processing time. High utilization can cause applications to slow down or become unresponsive, although it can be normal during demanding workloads.
6. How do different CPU architectures affect performance? CPU architecture determines how the processor is internally designed. It affects instructions per clock cycle (IPC), data access efficiency, power consumption, heat generation, and software compatibility and optimization.
7. What is the difference between single-core and multi-core performance? Single-core performance measures how quickly one CPU core processes instructions. Multi-core performance measures the total processing throughput of multiple cores working in parallel. Programs designed for parallel processing can benefit from multiple cores, while some programs rely heavily on single-core performance.



## 3\. CPU Specifications



* Manufacturer: AMD
* Model: Ryzen 5 7520U
* Cores: 4
* Threads: 8
* Base Clock Speed: 2.8 GHz
* Maximum Clock Speed: Up to 4.3 GHz
* Architecture: Zen 2



## 4\. My Computer's CPU



* Manufacturer: AMD
* Model: Ryzen 5 7520U
* Physical Cores: 4
* Logical Processors: 8
* Reported Maximum Clock Speed: 2801 MHz
* Architecture: Zen 2



## 5\. Important CPU Concepts



### 5.1 CPU cores



CPU cores are physical processing units inside a processor. Each core can independently execute instructions.



### 5.2 CPU threads



A software thread is a sequence of instructions that a program's execution follows. A hardware thread is an execution context supported by a CPU core. Simultaneous Multithreading (SMT) allows one physical CPU core to support multiple hardware threads, which the operating system sees as separate logical processors.



### 5.3 Clock speed



Clock speed measures how many clock cycles a CPU performs per second. It is measured in Hertz (Hz), commonly gigahertz (GHz).



### 5.4 Cache memory



CPU cache is small, high-speed memory that stores frequently accessed instructions and data so the processor can retrieve them quickly.



### 5.5 CPU architecture



CPU architecture describes the internal design and organization of a processor. It influences processing efficiency, power consumption, and performance.



### 5.6 Thermal throttling



Thermal throttling occurs when a CPU reduces its operating frequency to control excessive heat and protect itself.



### 5.7 CPU instructions



A CPU executes instructions that tell it what operations to perform, such as calculations, comparisons, and moving data.



### 5.8 Arithmetic and logic operations



The Arithmetic Logic Unit (ALU) performs mathematical calculations and logical operations inside the CPU.



### 5.9 CPU control unit



The Control Unit (CU) coordinates CPU operations and directs the execution of instructions.



### 5.10 CPU performance



CPU performance depends on multiple factors, including core count, clock speed, architecture, cache, power limits, and cooling.



## 6\. What I Learned



Through this research, I learned that a CPU is responsible for executing instructions and processing data. I also learned that there is more to a CPU than just processing information. It contains different components, such as cores, threads, registers, cache memory, the Arithmetic Logic Unit (ALU), and the Control Unit (CU).



I learned how clock speed affects processing performance, how CPU cache helps the processor access frequently used data faster, and how thermal throttling protects the processor from excessive heat.



I also learned more about my laptop's CPU, including its manufacturer, model, number of physical cores, logical processors, clock speeds, and architecture. My laptop uses an AMD Ryzen 5 7520U processor with 4 physical cores and 8 logical processors.



## 7\. Further Research Questions



1\. What are L1, L2, and L3 CPU cache, and how are they different?

2\. What is Instructions Per Clock (IPC), and how does it affect CPU performance?

3\. How does Windows distribute tasks across CPU cores?

4\. What is the difference between x86-64 and ARM processor architectures?

5\. What is Thermal Design Power (TDP)?

6\. How can you identify whether a CPU is a performance bottleneck?

7\. What tools can be used to monitor CPU temperature, utilization, and clock speed in Windows?



## 8\. References



|Source|URL|
|-|-|
|AMD - Ryzen 5 7520U Processor Specifications|https://www.amd.com/en/products/apu/amd-ryzen-5-7520u|
|Microsoft - Windows Processor Groups and Logical Processors|https://learn.microsoft.com/en-us/windows/win32/procthread/processor-groups|
|Intel - Processor Guidebook: The Basics from CPUs to ASICs|https://www.intel.com/content/www/us/en/newsroom/tech101/client-computing/processor-guidebook-the-basics-from-cpus-to-asics.html|



## 9\. Research Date



* Date Started: December 24, 2026
* Date Completed: December 25, 2026
* Research Status: Completed

