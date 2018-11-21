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