**Intergenomic similarity distance calculation that is used by VIRIDIC**
***

**Links:**

[http://ggdc.dsmz.de ](http://ggdc.dsmz.de )
We will be using GBDP to refer to Genome Blast Distance Phylogeny, which concludes genome-genome distances between genomes, which we can use as inference tool for how related genomes are. 

Link [#1](http://ggdc.dsmz.de ) refers to the link referred to by a link that Viridic referred to on their page. 
Link #1 makes use of these formulas. 
<img width="685" alt="Screen Shot 2022-04-11 at 7 32 45 AM" src="https://user-images.githubusercontent.com/98773783/162739990-c01c173e-b07e-4411-bf5b-8e084f186e36.png">

There are two steps we utilize to solve our problem. 
1. First, BLAST+ is utilized. _**Then, the algorithm to calculate intergenomic similarity distances. **_

   In BLAST+, one genome is BLASTed against another genome. 

2. Take the BLAST+ output, which are the matches between the input genomes, and are called HSPs (high-scoring segment pairs) and transform the matches to single distance value d(X,Y) by using one of the distance formula's seen here.
<img width="864" alt="Screen Shot 2022-04-11 at 7 50 25 AM" src="https://user-images.githubusercontent.com/98773783/162742892-555f3e12-33bf-44b0-88d6-9b5f738c9161.png">
* The major differences between the formulas is the specific consideration of intergenomic relationships. 

3. In order to implement the above formulas we will be using a web service. [#1](https://ggdc.dsmz.de/victor_background.php#) and utilize their VICTOR program.

***


CORRECTION 4/18/22 The formula we will be using to calculate intergenomic distances is below:
![image](https://user-images.githubusercontent.com/98773783/163895124-d0726464-2e1b-40f3-8ab3-1f97affa260f.png)

