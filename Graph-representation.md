## Intermediate Graph representation

This section explains how Shannon represents a graph using files on disk. After multi-bridge step, one de-bruijn graph is broken into smaller graphs due to multibriding and cycle breaking. Four files are generated for each graph in the filesystem: node, edge, path, reads2.

***

### Node File
Within a node file, every row stores information for one node. Below is an truncated example
```
ID  Bases   Count   Read_count  Read_id0
1427980 AAAAAAAAAAAAAAAAATCATTTTACAGATTTTATCTGTATAAGTGGATATAGTTAGAAATATAAGGTTATAAAACAGTGTGTATTACAGAGACAAAATTTGTAGCTGTGACGAAAGGATGGACCATCTAGTGATTGCCATATGCAGGGATCCATCCCATAATCAGCTTCCAAACGCTGACACCATTGCATACACTAGCAAGATTTTATCGAAAGGACCCAGATGTAGCTGTCTCTTGTGAGACTATGCCG 199 18  9377(1) 11600(1)    44736(1)    172466(1)   218388(1)   231951(1)   238107(1)   246116(1)   264120(1)   334640(1)   402402(1)   439779(1)   464125(1)   484578(1)   494302(1)   508883(1)   566409(1)   577238(1)
1421284 CTGTCTCTTGTGAGACTATGCCGGGGCCTAGCA   10  0
1420929 TGAGACTATGCCGGGGCCTAGCAAACACAGAAGTGGAT  15  0
1417180 CCTGCACCTCGTATACAACCTTACCTGGACGATTACCCAGGGGCTCACAGCTGTGATCACAGCATTTGAAGGGTTAGGACAGAAGGATTGTTGCCACTTCCAGATGGCCTGGGTTATACAGGGAGGCTCTACTTCAAAATGACTTTTAAAAAATAAATGAGACTATGCCGGGGCCTAG  155 4   78589(1)    124290(1)   229528(1)   328955(1)
```
1. ID: Every node has a unique id 
2. Bases: Nucleotides 
3. Count: Not Used
4. Read_count: number of exactly aligned reads for its bases
5. Read_id0, Read_id1 ... : it is a list of read id which support (exactly match) the bases, read associated with read_id can be looked up within the file **components_dump_reads/comp{i}**. A number inside '()', following each read_id, is the frequency of the reads within the input read file to the CMD\<multi-bridge>.

***

### Edge File
Within an edge file, every row represents an directed edge from VD1 to VD2, (VD stands for vertex descriptor which is a boost graph type). Below is an truncated example ()
```
VD  VD  weight  count
1427980 1421284 23  1.346154
1421284 1420929 23  1.326923
1417180 1420594 23  0.019231
```
1. left VD: source vertex descriptor, this fields records the node id which can be looked up in the node file
2. right VD: target vertex descriptor
3. weight: number of the overlapping bases between two nodes
4. count: normalized abundance information, which is used for sparse flow

***

### Path File
Every row of path file is a unique path containing more than 2 nodes on the graph. Every path needs to be at least supported by one read. For a read to support a path, it needs to  . Below is a truncated example,
```
num_node    VD1 VD2 ... read_counts read_id0    read_id1 ...
3   1427980 1421284 1420929 17  335394(1)   379812(3)   392481(2)   400743(3)   404527(1)   423693(1)   461460(4)   509290(1)   542499(1)
4   1427980 1421284 1420929 37569   1   380373(1)
5   1427980 1421284 1420929 37569   251128  3   423309(3)
6   1427980 1421284 1420929 37569   251128  1421305 37  45187(2)    89648(1)    172424(1)   306737(1)   374018(4)   388995(1)   401188(1)   419239(8)   420043(2)   454265(3)   490999(1)   499961(4)   510865(1)   562606(2)   583576(2)   596636(2)   714507(1)
```
1. num_node: number of nodes on the path, must be > 2
2. VD1, VD2 ... : node_id along the path

