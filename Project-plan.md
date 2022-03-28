# RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum (Zhang et. al, 2017)

### What is the aim of your project? What question(s) do you want to answer with your research?

The aim of this project is to identify which genes contribute to E. faecium sustaining life in human serum. This will be obtained by utilizing the data from the paper RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum (Zhang et. al, 2017).  The importance of each gene identified through this analysis regarding this ability will also be looked at. 

### What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so,can you identify any analyses that will require longer times?

Initially, one must perform preprocessing of the reads which entail a quality check for PacBio reads. Quality check will be performed using Inside Canu, which is the software which will later be utilized for genome assembly. Following this step, is genome assembly in which the software utilized Canu and the estimated running time for the analysis is 4,5 hours. This is followed by assembly evaluation and structural and functional annotation. The assembly evaluation be performed using the software Quast and is estimated to take 15 minutes, and the following annotation will be performed using Prokka, estimated to take five minutes. The RNA-seq reads from the study will then be aligned against the assembled genome. Depending on the data used in this analysis step, the estimated time for the analysis varies – 30 minutes for paired-end reads, around 10 minutes for single reads. However, both data utilize the same software, BWA.  Lastly, differential expression analysis between rich medium and heat-inactivated serum conditions will be evaluated. As in the previous step, the analysis time varies depending on data type – 2-7 hours for paired-end reads, around 10 minutes for single reads. For both data types, Htseq is used. In this analysis however, paired-end reads will be utilized. This step is followed by plotting the information given in the previous step, this is performed using Deseq2. The run-time for this step is variable. Once the genome is assembled, it is also possible to perform a synteny comparison with a closely related genome, which will be performed using BLAST. The run-time here is also variable. A quicker overview of this plan, with according inputs and outputs and run-times is found below:


<img width="876" alt="Skärmavbild 2022-03-28 kl  16 26 27" src="https://user-images.githubusercontent.com/98013827/160420149-ec2d3cdc-9bda-4e97-b5bd-8f65d53eca54.png">

If time allows, the following extra analyses will also be performed:
* Genome assembly with Illumina and Nanopore reads, utilizing the software Spades with the run-time of 
* Assembly evaluation using additional methods using the softwares MUMmerplot (run-time < 5 minutes) and BCFtools (run-time: 90 minutes)

