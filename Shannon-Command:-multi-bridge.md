## CMD\<multi-bridge>
For single ended reads
```
./Shannon_RNASeq_Cpp multi-bridge -f path_to_kmer_file -l read_length -s path_to_read_file -o output_dir
```
For pair ended reads
```
./Shannon_RNASeq_Cpp multi-bridge -f path_to_kmer_file -i read_length_p1 read_length_p2 -p path_to_read_p1_file path_to_read_p2_file -o output_dir
```

CMD\<multi-bridge> takes two types of files as its input: one kmer file, one/a pair of read files. 

Check more options
```
./Shannon_RNASeq_Cpp multi-bridge --help
```
***
### Algorithm description and Output
After partition, components are generated. Each component has one kmer file and a list of read files. First, Shannon builds a de-bruijn graph using the kmer file with each node being a (k-1)mer and each edge being a kmer. Then the graph is trimmed by removing bubbles and suspicious low abundance leaf nodes. After that the graph is condensed, and Shannon runs multi-bridge algorithm on all xnodes using reads from the read files. Multibriding xnodes can break a connected graph into multiple graphs. So for one input graph, there will be multiple smaller graph induced by the algorithm after this step. Shannon then condense the smaller graphs and breaks cycle paths in all graphs by removing arbitrary nodes in the loop for each cycle. The outputs of CMD\<multi-graph> are individual smaller graphs, and isolated singleton nodes.

See **Graph representation** Sidebar on the right to see how Shannon uses four files to represent one graph.

Since for a component **{i}**, there are multiple graphs at the output of multi-bridge, four directories are created under dir **output_dir/comp_graph** to represent these graphs.
```
node{i}   contains node file of each graph for component i
edge{i}   contains directed edges files among nodes of each graph for component i
path{i}   contains pathes files made of a list of nodes (num nodes > 2) which are covers some reads, of each graph for component i
read2{i}  contains pairs of node Id, and which are covered some reads, of each graph for component i
```

when CMD\<multi-bridge> is separated run from the pipeline, by default i=-1. But if it is used within the pipeline with command like CMD\<shannon>, CMD\<multi-graph>, i is set to be a proper component index (i>=0), as assigned by CMD\<partition>


***

### singleton nodes
Sometimes, multi-bridge is so powerful or the graph is very simple, all kmer nodes on graph condense into a single node with very long sequence. This type of singleton node does not need further processing, and it is directly treated as a final output transcript. All singleton nodes go to a file under directory **comp_graph/node{i}/single_node_{i}**, where i is the component index.

***

### components_dump_reads
Shannon dump all its reads and read counts to the file **components_dump_reads/comp{i}**. Each read is associated with a read_id which is used for fetching the supportive reads, discussed in Analysis section
