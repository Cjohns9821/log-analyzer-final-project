Log Analyzer Final Project

Project Description:

This project compares a baseline log analyzer implementation with an optimized version designed to improve performance when processing large log files.

The baseline implementation stores IP address counts using a linked list and performs linear searches to locate existing entries. As the number of unique IP addresses grows, lookup operations become increasingly expensive because the entire list may need to be traversed for each record.

The optimized implementation replaces the linked list search strategy with a hash table using separate chaining. This significantly reduces lookup time by allowing IP addresses to be located through hashing rather than repeated linear searches. As a result, the optimized version processes log files more efficiently while producing identical output.

The goal of this project is to demonstrate how selecting a more appropriate data structure can improve program performance and scalability while maintaining correctness.

Project Files
baseline.c – Original implementation using a linked list and linear search
optimized.c – Optimized implementation using a hash table with separate chaining
sample.log – Sample test dataset
large.log – Large benchmark dataset
README.md – Project documentation
Compilation Instructions
Compile the Baseline Implementation
gcc -Wall baseline.c -o baseline
Compile the Optimized Implementation
gcc -Wall optimized.c -o optimized
Compile With Different Optimization Levels
-O0
gcc -O0 optimized.c -o optimized_O0
-O2
gcc -O2 optimized.c -o optimized_O2
-O3
gcc -O3 optimized.c -o optimized_O3
Running the Programs
Run the Baseline Version
./baseline large.log
Run the Optimized Version
./optimized large.log
Running Benchmarks
Measure Baseline Performance
time ./baseline large.log
Measure Optimized Performance
time ./optimized large.log
Measure Compiler Optimization Levels
time ./optimized_O0 large.log
time ./optimized_O2 large.log
time ./optimized_O3 large.log
Speedup Calculation
Speedup = Baseline Time / Optimized Time
Example Output
Execution Time: 0.005633 seconds

IP Address Counts:
192.168.1.0  -> 400
192.168.1.1  -> 400
192.168.1.2  -> 400
...
The optimized implementation produces the same IP address counts as the baseline implementation while completing execution more quickly.

Performance Results
Baseline vs Optimized
Metric	Baseline	Optimized
Execution Time	0.008 seconds	0.003 seconds
Speedup	—	2.67× Faster
Compiler Optimization Comparison
Optimization Level	Execution Time
-O0	0.006 seconds
-O2	0.004 seconds
-O3	0.003 seconds
Compiler optimization improved execution speed, with the largest gains occurring between -O0 and -O2. The relatively small improvement from -O2 to -O3 indicates that most performance benefits came from the algorithmic improvements and data structure changes implemented in the optimized version.

Optimization Summary
The baseline implementation relies on a linked list and linear search, resulting in an average lookup complexity of O(n).

The optimized implementation uses a hash table with separate chaining, reducing average lookup complexity to approximately O(1).

Benchmark testing demonstrated an overall performance improvement of approximately 2.67× while preserving correctness and producing identical output.

Key Concepts Demonstrated
Algorithmic optimization
Hash tables and separate chaining
Performance benchmarking
Compiler optimization levels (-O0, -O2, -O3)
Assembly-level analysis
Cache behavior and memory hierarchy
Dynamic memory management in C
Systems-level performance evaluation
