**Overview:** 
* Ansor explores a large optimization search space. It samples high-performing programs from a "hierarchal representation"[A] of the search space. 
* It further fine-tunes the sampled programs using the evolutionary search and gradient-based cost model (e.g., xgboost), resulting in the best-performing tensor programs.  
* Provides/Explores comprehensive coverage of optimizations 
* Ansor dynamically prioritizes sub-graphs of the DNNs that are more likely to improve the overall performance.

Ansor is evaluated on three classes of hardware: Intel CPU, ARM CPU, and NVIDIA GPU. 


**[A] Hierarchical representation:** high-level structures generation and low-level details; sketch and annotation


**Design Approach:**  
Ansor uses the operator fusion algorithm from Relay to convert DNNs from input model formats to partitioned subgraphs.

1. Program Sampler:  
   > * constructs large search space with two levels: _sketch_ and _annotation_
   > * samples diverse programs from it
   > * expands the search space by recursively applying the derivation rules
   > * randomly samples _complete programs_ 
2. Performance Tuner:
   > * fine-tunes the performance of the sampled program from above (1).
   > * It uses re-sampled _new_ programs and _good_ programs from the previous iterations to start the evolutionary search (ES)  
   > * ES fine-tunes the programs by mutation and crossover (_Questionable to me!_)
3. Task Scheduler:
   > * allocates time and resources for optimizing multiple subgraphs in the DNNs.
   > * Uses a scheduling algorithm based on gradient descent to the most likely candidates (subgraphs).


