# Brief Introduction
type **./Shannon_RNASeq_Cpp** on command line to see all options (prompts pasted below)

```
Usage: Shannon_D_RNA_seq <CMD> arguments

shannon             run entire Shannon procedures
partition           run component partitions algorithm
multi-bridge        run multibridge algorithm for one component
sparse-flow         run sparse-flow algorithm for one component
multi-graph         run multibridge or sparse-flow or both on all components
find-rep            Reduce redundant reconstructed transcripts after sparse-flow
custom              use json configuration file

Usage: Shannon_D_RNA_seq <CMD> --help to see options available for each subcommand
```

Shannon performs denovo transcriptome assembly by first partitioning reads into components, which you can run with CMD\<partition>. For each component, Shannon builds a de-bruijn graph and runs CMD\<multi-bridge> on the graph to get a list of smaller graphs; for every smaller graph with more than one node, Shannon runs CMD\<sparse-flow> and traverse all paths to reconstruct transcripts. To process multiple components at the same time, Shannon uses CMD\<multi-graph> to spawn multiple processes with each process running CMD\<multi-bridge> followed by CMD\<sparse-flow>. At this step, Shannon has obtained reconstructed transcriptome and it uses CMD\<find-rep> to remove redundancy. 

Checkout side bar on the right to know details for each command
