## CMD\<sparse-flow>
Sparse-flow takes output from CMD\<multi-bridge>, which contains four files - 'node', 'edge', 'path', 'read2'. 'node' and 'edge' files are used to reconstruct the graph, and there is only one connected component in the graph. 'path' and 'read2' files contains similar meta information on the graph, which indicates if a list of nodes is supported by some reads

CMD\<sparse-flow> takes node,edge,path files as its inputs (for example node0,edge0,path0 ), then build a de-bruijn graph to run sparse flow algorithm. It generates reconstructed transcriptome.


***

```
./Shannon_RNASeq_Cpp sparse-flow --node_path path_to_node --edge_path path_to_edge --path_path path_to_path --output_path output_fasta_path
```