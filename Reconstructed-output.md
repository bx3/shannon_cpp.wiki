## Reconstructed output
Shannon puts assembled transcriptome into 'reconstructed.fasta' under output directory.  Inside 'reconstructed.fasta', there are three types of transcripts: **s_xx_zz**, **comp_xx_graph_yy_zz**, **Contig_zz**:

* xx is a numeric number giving component index
* yy is a numeric number giving graph index
* zz is a numeric number giving transcript index 

**Contig_zz** transcripts come from a file "contig_filtered.fasta", which is a subset of all filtered contig. See sidebar **partition** for more information.

**s_xx_zz** transcripts come from a file "reconstructed_seq.fasta_single", which is a union of all singleton node from all multi-bridged de-bruijn graphs after multi-bridging. See sidebar **multi-bridge** and **multi-graph** for more information.

**comp_xx_graph_yy_zz** transcripts come from a file ""reconstructed_seq.fasta_sf", which is a union of all transcripts after sparse-flow. See sidebar **sparse-flow** and **multi-graph** for more information.


## Header meta information - Supportive read count (the current only meta information)

Only **s_xx_zz** and **comp_xx_graph_yy_zz** contain meta information in the header, and **Contig_zz** contains no extra information.

Supportive read count is a number of supportive reads for a transcript. For a read to support a transcript, all its bases need to have perfect matches to a sub-string of the transcript, so it will not allow any mismatches. For example,
```
>Transcript_1
GTCTAGCCGCTGGTAATCACTCGATGACCT
```
```
those reads supportive Transcript_1:
GTCTAGCCGCTGGTAA
TCTAGCCGCTGGTAAT
AATCACTCGATGACCT
```
```
those reads do not support Transcript_1:
GCCTAGCCGCTGGTAA
TCTAGGCGCTGGTAAT
```
### how to get supportive read count from header

* For type **s_xx_zz**, read count is included in the '()'

* For type **comp_xx_graph_yy_zz**, read count is in the field 'rc_sum'

for transcripts below,
```
>s_0_18 VD:1012382(12)
AAACAAAACAAACAAACGGAACCCAGAAAACAGTGTTGGGAAGAATGTGAAGAAATTGGAACATTGCTGATTGGAATGTATAATAGTGCAGCTGCTGTGGAATTTTATTTAGCTATTTAGCTTGGTAGTTCCTCAATAAGTTAAACATGGAATTACCATATAATTCAGAAATTCCACTGCTATGTGTATATCCCAAAGAACTGAAAATAGGTGTTGAAGCAAAAACGTGTACCTAAATGTCCACAGCAGTACTATTCACAACAGTCAAAAGGTAGAAACAACCCAAGTGTCCACCAACCGGCATCAACTGATGAATGGATAAACAA
```
it says s_0_18 is a transcript coming from 18-th isolated node from component 0. There are 12 reads support such transcript. (VD:1012382 represents the node has a vertex descriptive number 1012382)

```
>comp_0_graph_5_1   num_sf_node:1   sum_rc:172  rc_1_node:141   rc_2_node:17    rc_3_node:14    VD_path:315264(3)->313923(0)->65054(0)->314306(0)->236445(0)->313295(138)   Path2_id:0, Path3_id:1,
AAAAAAAATTAGCTAGGCGTAGTGGTTGGCACCTATAGTCCCAGCTACTCGGAAGGCTGGGGTGGCCCTTGAAGCCAGGAGGTTGAGGCTGCAGTGAACTGTGACTGAGCCACTATACTCCAGCCTGGGTGACAGAGACCCAGCTTTAAAACCAAACAAATGGATTTTCCCACTCTTGTGTCCAGTCCAGGCCCCTCAGCAGCCTGAGGTGGTGTCCTTCAAAGAGCAGAGCACTGCATCATCAGGTGGATGCAGCCATCATCTTCAACCCCTCCCCTTCATCCCTACAGTACTGATGGCCTCATCTTCCCCTTCAACCCCCAGGGACACACTCAGGACACCAACA
```
it says comp_0_graph_5_1 is the 1-st transcript from graph 5 within component 0. It has 172 supportive reads.

### Evaluation on Read count accuracy

97% Read count is accurate within 5% difference against ground truth when read sub-sampling is disabled (i.e. -g=0). When sampling is enabled (e.g. -g=50), many reads are missing due to sampling operation, so the number reported in the header is always smaller than the true value, for now there is no bound for count difference.

### Other content within header for transcript type **comp_xx_graph_yy_zz**
```
header_name
num_sf_node: number of sparse flowed node
sum_rc: number of read count
rc_1_node: number of reads which are contained inside a node
rc_2_node: number of reads which are supported by two noding, i.e. the read partially overlap two nodes
rc_3_node: number of reads which spans >=3 nodes
VD_path: it presents the detail on what nodes this transcript traverses, number inside() is the number of supportive read for that node. User can search for more information about the node using node id, by going to comp_graph to locate the right node/edge/path file.
Path2_id, Path3_id is used for measuring the read count.
```
