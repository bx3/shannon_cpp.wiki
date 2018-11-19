type ./Shannon_RNASeq_Cpp to see all commands

```
Usage: Shannon_D_RNA_seq <CMD> arguments

shannon             run entire Shannon procedures
partition           run component partitions algorithm
multi-graph         run multibridge or sparse-flow or both on all components
multi-bridge        run multibridge algorithm for one component
sparse-flow         run sparse-flow algorithm for one component
find-rep            Reduce redundant reconstructed transcripts after sparse-flow
custom              use json configuration file

Usage: Shannon_D_RNA_seq <CMD> --help to see options
```

### CMD\<shannon>
Shannon performs denovo transcriptome assembly by first partitioning reads into components, which can be individually run with CMD\<partition>. Shannon then builds a de-bruijn graph for each component and runs CMD\<multi-bridge> and CMD\<sparse-flow> on that graph. To process all components at the same time, CMD\<multi-graph> spawns multiple processes to facilitate parallel computing. At this step, Shannon has obtained reconstructed transcriptome and it uses CMD\<find-rep> to remove redundancy.

### CMD\<partition>
Given a large noisy fasta-reads, CMD\<partition> performs error correction, and partitions the reads into multiple components. Each component contains two files, a kmer file which holds all error-corrected kmer and read files which selectively include original input reads for that component depending on the partition algorithm.

```
./Shannon_RNASeq_Cpp partition -l read_length -s path_to_pair_ended_read_1 -o output_path
```
For all components, kmer files are stored together at **output_path/components_kmer**, read files are stored together at **output_path/components_reads**.

### CMD\<multi-bridge>
Given one component (for example component 2) with kmer-reads pair as its input, it builds a de-bruijn graph using the kmer file. CMD\<multi-bridge> then condenses and pre-processes the graph by removing bubbles and suspicuous low abundance leaf nodes. After that it runs multi-bridge algorithm with the graph and the read files, which effectively reduces the number of xnodes within the graph if not all of them.

```
./Shannon_RNASeq_Cpp multi-bridge -f path_to_kmer_file -l read_length -s path_to_read_file -o output_path
```

Shannon uses 'path_to_kmer_file' to build a de bruijn graph, uses 'path_to_read_file' for multi-bridging. After the step, there might be multi disconnected graph components, so Shannon generates files for each graph component for storing all outputs.

Shannon uses four types of file for storing a graph component:
```
node(i)   contains node in topological sorted order, where each node has a node ID
edge(i)   contains numerical ID pair to indicate a directed edge       
path(i)   contains a path made of a list of node ID (this list has length higher than 2) which covers some reads as indicated by read ID in the same line      
read(i)   contains a pair of node Id, and which covers some reads specified by the read IDs

where i is an index
read id is used in the file 'components_dump_reads'
```

```
output_path/comp_graph/Graph_edges_j/node(0,1,...,n)          
output_path/comp_graph/Graph_nodes_j/edge(0,1,...,n)                    
output_path/comp_graph/Graph_paths_j/path(0,1,...,n)          
output_path/comp_graph/Graph_reads2_j/path(0,1,...,n)          

where j is a component index
```

### CMD\<sparse-flow>
CMD\<sparse-flow> takes node,edge,path files as its inputs (for example node0,edge0,path0 ), then build a de-bruijn graph to run sparse flow algorithm. It generates reconstructed transcriptome.

```
./Shannon_RNASeq_Cpp sparse-flow --node_path path_to_node --edge_path path_to_edge --path_path path_to_path --output_path output_fasta_path
```

### CMD\<multi-graph>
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

### CMD\<find-rep>
CMD\<find-rep> reduces number of redundant outputs by checking for any two reconstructed contigs, if they has the similar length and both have the same starting r-mer and ending r-mer, where r is set to be 24.
```
./Shannon_RNASeq_Cpp find-rep --input path_to_input_fasta_file --output output_fasta_path
```

### CMD\<custom>
A developer interface, which takes a config file.

```
./Shannon_RNASeq_Cpp ref-align --input path_to_reconstructed_transcriptome --output_dir output_dir --ref path_to_reference_transcriptome
```

