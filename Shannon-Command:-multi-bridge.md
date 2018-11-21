## CMD\<multi-bridge>

First, Shannon builds a de-bruijn graph using the kmer file with each node being a (k-1)mer and each edge being a kmer. Then the graph is trimmed by removing bubbles and suspicious low abundance leaf nodes. After that, it runs multi-bridge algorithm on all xnodes using reads from the read files. It is often the case that, a connected graph is broke into multiple components by removing the xnode. So for one component, there will be multiple smaller graph induced by the algorithm after this step. The smaller graphs are then condensed, and any cycle path is broken by removing arbitrary nodes in the loop. The outputs of multi-graph are the smaller graphs. Every smaller graph has four files associated to it.

```
node(i)   contains node in topological sorted order, where each node has a node ID
edge(i)   contains numerical ID pair to indicate a directed edge       
path(i)   contains a path made of a list of node ID (this list has length higher than 2) which covers some reads as indicated by read ID in the same line      
read(i)   contains a pair of node Id, and which covers some reads specified by the read IDs

where i is an index
read id is used in the file 'components_dump_reads'
```
### components_dump_reads
Shannon gives each read a read_id which is used for fetching the supportive reads, discussed in Analysis section

***
Run command
```
./Shannon_RNASeq_Cpp multi-bridge -f path_to_kmer_file -l read_length -s path_to_read_file -o output_path
```
