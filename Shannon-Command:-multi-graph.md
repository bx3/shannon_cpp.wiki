CMD\<multi-graph> processes multiple components at the same time, use **-t** to specify the number of process where each process contains two threads, hence **-t 2** would allow 4 components running at the same time. Three modes are allowd
```
multi-bridge    run multi-bridge algorithm on multiple components
sparse-flow     run sparse-flow algorithm on all output graphs from multi-bridge
both            run multi-bridge and then sparse-flow on multiple components
```
The inputs to **multi-bridge** MODE are kmer-read inputs pair where kmer files for all components are stored together under **kmers_dir**, and all reads stored under **reads_dir**.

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

