[http://ggdc.dsmz.de ](http://ggdc.dsmz.de )
We will be using GBDP to refer to Genome Blast Distance Phylogeny, which concludes genome-genome distances between genomes, which we can use as inference tool for how related genomes are. 

1. Link [#1](http://ggdc.dsmz.de ) refers to the link referred to by a link that Viridic referred to on their page. 
Link #1 makes use of these formulas. 
<img width="685" alt="Screen Shot 2022-04-11 at 7 32 45 AM" src="https://user-images.githubusercontent.com/98773783/162739990-c01c173e-b07e-4411-bf5b-8e084f186e36.png">

There are two steps we utilize to solve our problem. 
First, BLAST+ is utilized. Then, the algorithm to calculate intergenomic similarity distances. 
In BLAST+, one genome is BLASTed against another genome. 


The resulting matches between both genomes are called high-scoring segment pairs (HSPs) and represent local alignments that are considered statistically significant if the associated expect value (e-value) is sufficiently low [27] (reliable thresholds are usually equal or less than 10−2, but GBDP conducts the filtering itself, and its effect is explicitly addressed below).

In the second phase, these matches are transformed to a single distance value d(X,Y) by applying one out of ten available distance formulae d0 to d9. To describe these, the following definitions are required:

