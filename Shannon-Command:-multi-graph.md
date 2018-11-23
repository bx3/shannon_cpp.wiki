CMD\<multi-graph> processes multiple components at the same time, use **-t** to specify the number of process. Each process contains one thread. Three options are supported.
```
multi-bridge    run multi-bridge algorithm on multiple components
sparse-flow     run sparse-flow algorithm on all output graphs from multi-bridge
both            run multi-bridge and then sparse-flow on multiple components
```

***
### multi-graph multi-bridge
The inputs takes two directories. **kmers_dir** stores all kmer file for all components, and all reads stored under **reads_dir**.

```
./Shannon_RNASeq_Cpp multi-graph multi-bridge -l single_read_length -c kmers_dir -r reads_dir -o output_path -t 1 -m 100G
```
The **sparse-flow** MODE, where **graph_dirs** holds all graphs
```
./Shannon_RNASeq_Cpp multi-graph sparse-flow -h graph_dirs -o output_path -t 1
```
The input to **both** mode is the same as **multi-bridge** MODE
```
./Shannon_RNASeq_Cpp multi-graph both -l single_read_length -c kmers_dir -r reads_dir -o output_path -t 1 -m 100G
```

