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
Every row of the path file is a unique path containing more than 2 nodes on the graph, and also every path in the file needs to be at least supported by one read. A read supports a path, which is a series of nodes, if it traverses all nodes and have exact matches on the spanning region. Below is a truncated example,
```
num_node    VD1 VD2 ... read_counts read_id0    read_id1 ...
3   1427980 1421284 1420929 17  335394(1)   379812(3)   392481(2)   400743(3)   404527(1)   423693(1)   461460(4)   509290(1)   542499(1)
4   1427980 1421284 1420929 37569   1   380373(1)
5   1427980 1421284 1420929 37569   251128  3   423309(3)
6   1427980 1421284 1420929 37569   251128  1421305 37  45187(2)    89648(1)    172424(1)   306737(1)   374018(4)   388995(1)   401188(1)   419239(8)   420043(2)   454265(3)   490999(1)   499961(4)   510865(1)   562606(2)   583576(2)   596636(2)   714507(1)
```
1. num_node: number of nodes on the path, must be > 2
2. VD1, VD2 ... : node_id along the path
3. read_counts: total number of supportive read
4. read_id0, read_id0 ... : read_ids of reads which span the path, a number inside '()' represents the read frequency

Path information is used for counting supportive reads, and assist the sparse flow algorithm

***


### Reads2 File
Reads2 file is similar to path file, except that it only accepts path whose length is 2, which is an edge. Then every row of the file represents an edge which are supported by a read. Below is an example,
```
VD1 VD2 read_count  read_id0, read_id1 ...
195146  195386  34  40993(2)    41011(6)    41110(1)    41198(1)    41551(3)    41610(8)    41721(1)    41753(10)   41796(2)
195146  195029  107 41004(7)    41021(1)    41022(5)    41044(1)    41045(1)    41046(2)    41047(1)    41079(3)    41080(3)    41101(1)    41102(2)    41103(1)    41104(1)    41158(1)    41159(1)    41161(2)    41162(5)    41229(2)    41286(1)    41288(7)    41356(2)    41357(2)    41358(1)    41364(2)    41365(1)    41366(3)    41435(2)    41436(10)   41553(8)    41611(8)    41725(1)    41726(12)   41778(1)    41779(3)    41797(2)    41798(1)
195633  195635  89  39776(25)   39802(2)    39910(1)    39940(28)   40045(3)    40486(1)    40488(2)    40580(1)    40581(2)    40583(3)    40585(2)    40669(6)    40782(1)    40853(1)    40854(5)    40937(5)    40939(1)
```
1. VD1: source node
2. VD2: target node
3. read count: number of reads spanning the edge
4. read_id0, read_id1 ... : read ids, a number inside '()' represents frequency of the read

Reads2 file is used only for counting supportive reads