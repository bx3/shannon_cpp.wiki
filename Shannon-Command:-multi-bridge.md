## CMD\<multi-bridge>
For single ended reads
```
./Shannon_RNASeq_Cpp multi-bridge -f path_to_kmer_file -l read_length -s path_to_read_file -o output_path
```
For pair ended reads
```
./Shannon_RNASeq_Cpp multi-bridge -f path_to_kmer_file -i read_length_p1 read_length_p2 -p path_to_read_p1_file path_to_read_p2_file -o output_path
```

CMD\<multi-bridge> takes two types of files as its input: one kmer file, one/a pair of read files. 

Check more options
```
./Shannon_RNASeq_Cpp multi-bridge --help
```
***
### Algorithm description and Output
First, Shannon builds a de-bruijn graph using the kmer file with each node being a (k-1)mer and each edge being a kmer. Then the graph is trimmed by removing bubbles and suspicious low abundance leaf nodes. After that, it runs multi-bridge algorithm on all xnodes using reads from the read files. It is often the case that, a connected graph is broke into multiple components after multibriding the xnode. So for one component, there will be multiple smaller graph induced by the algorithm after this step. The smaller graphs are then condensed; Shannon detects all cycle path in all graphs and th cycles are broken by removing arbitrary nodes in the loop. The outputs of CMD\<multi-graph> are individual smaller isolated graphs, and isolated singleton nodes.

Four directories are create to represent the multiple graphs for component i.
```
node{i}   contains nodes in topological sorted order, where each node has a node ID
edge{i}   contains numerical ID pair to indicate a directed edge       
path{i}   contains a path made of a list of node ID (this list has length higher than 2) which covers some reads as indicated by read ID in the same line      
read2{i}   contains a pair of node Id, and which covers some reads specified by the read IDs

where i is an component index, in CMD\<multi-bridge> by default i=-1. But if it is used inside other commands, like CMD\<shannon>, CMD\<multi-graph>, i is set to be the proper component index
```

Each directory contains multiple files indexed by 0,1,2..., m{i}-1, where m{i} is the total number of smaller graphs. 

Checkout Sidebar **Graph representation** to see how four files are used to represent the graph.

***

### singleton nodes
Sometimes, multi-bridge is so powerful or the graph is very simple, all kmer nodes on graph condense into a single node with very long sequence. This type of singleton node does not need further processing, and it is regarded as a final transcription. All singleton nodes to file **node{i}/single_node_{i}**, where i is the component index.

***

### components_dump_reads
Shannon dump all its reads and read counts to the file **components_dump_reads/comp{i}**. Each read is associated with a read_id which is used for fetching the supportive reads, discussed in Analysis section
