## CMD\<sparse-flow>
Sparse-flow takes output graphs from CMD\<multi-bridge>, and each of graphs is represented by four files - 'node', 'edge', 'path', 'read2'. Shannon uses both 'node' and 'edge' files to reconstruct the graph. This graph has property that there is only one connected component. Both 'path' and 'read2' files contain meta information for the graph. See **Graph Representation** on the sidebar to learn the four files.

Shannon untangle ambiguous xnodes on the graph using sparse flow algorithm. Each directed graph generates its output by traversing all possible paths from starting nodes to ending nodes. A single file is used to store all output transcript from one graph. 

***


```
./Shannon_RNASeq_Cpp sparse-flow --node_path path_to_node --edge_path path_to_edge --path_path path_to_path --read_path path_to_reads2 --output_path output_fasta_path
```

when running CMD\<sparse-flow> separately from pipeline , **--output_path output_fasta_path** specifies the output path.

But If sparse-flow is run inside the pipeline, like CMD\<shannon> CMD\<multi-graph>, all output transcripts are stored under a directory called **comp_graph_output**. See sidebar **multi-graph** for more information.
