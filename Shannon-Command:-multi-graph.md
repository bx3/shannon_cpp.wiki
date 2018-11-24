CMD\<multi-graph> processes multiple components at the same time, use **-t** to specify the number of process. Each process contains one thread. Three options are supported.
```
multi-bridge    run multi-bridge algorithm on multiple components
sparse-flow     run sparse-flow algorithm on all output graphs from multi-bridge
both            run multi-bridge and then sparse-flow on multiple components
```

***
### multi-graph multi-bridge
The inputs takes two directories. **kmers_dir** stores all kmer file for all components, and **reads_dir** for all reads. Each component has a component index.

For single-ended reads
```
./Shannon_RNASeq_Cpp multi-graph multi-bridge -l single_read_length -c kmers_dir -r reads_dir -o output_dir -t 1 -m 100G
```

For pair-ended reads
```
./Shannon_RNASeq_Cpp multi-graph multi-bridge -i paired_read_1_length paired_read_2_length -c kmers_dir -r reads_dir -o output_dir -t 1 -m 100G
```


* -t specifies number of process
* -m specifies maximal total memory allowed for all processes. Actual running processes might be less than -t due to insufficient memory
* -o will create an output directory, and the all graphs are stored under **{output_dir}/comp_graph**. 

#### about comp_graph
Directory **comp_graph** contains graphs associated with each component after multi-bridging. For component i, four directories are created for storing all its graphs: they are **Graph_nodes_{i}, Graph_edges_{i}, Graph_paths_{i}, Graph_reads2_{i}**, because every graph has four files for representation, please follow sidebar **Graph Representation** for more information. Then the corresponding files for graph j (0<=j<num graphs for component i) are stored under the directory respectively.

 
***
### multi-graph sparse-flow
Input takes **comp_graph** directory we discussed above. Shannon reconstructs the graphs, run sparse-flow on them and then dump the output under **{output_dir}/comp_graph_output.
```
./Shannon_RNASeq_Cpp multi-graph sparse-flow -h graph_dirs -o output_dir -t 1
```
* -t specifies number of process
* -h specifies comp_graph dir generated from multi-graph multi-bridge.
* -o specifies the output path. It can be a new non-existent directory, or we can reuse old directory which contains inputs **graph_dirs**.

***

### multi-graph both

Shannon runs **multi-graph multi-bridge** and then run **multi-graph sparse-flow**

```
./Shannon_RNASeq_Cpp multi-graph both -l single_read_length -c kmers_dir -r reads_dir -o output_path -t 1 -m 100G
```

