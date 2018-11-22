## CMD\<sparse-flow>
Sparse-flow takes output from CMD\<multi-bridge>, which contains four files - 'node', 'edge', 'path', 'read2'. Shannon uses both 'node' and 'edge' files to reconstruct the graph. This graph has property that there is only one connected component. Both 'path' and 'read2' files contain meta information for the graph. See **Graph Representation** on the sidebar to learn the four files.

Shannon removes ambiguous xnodes on the graph using sparse flow algorithm. Each graph generates its output by traversing all possible paths from starting node to ending node. A single file is used to store all output transcript from one graph. 

***


```
./Shannon_RNASeq_Cpp sparse-flow --node_path path_to_node --edge_path path_to_edge --path_path path_to_path --read_path path_to_reads2 --output_path output_fasta_path
```

when running CMD\<sparse-flow>, **--output_path output_fasta_path** specifies where the single file path.

 But when sparse-flow is run inside the pipeline. All output transcript are stored under directory **comp_graph_output**.
