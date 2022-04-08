### Project aim 
What is the aim of your project? What question(s) do you want to answer with your research?

The aim of this project is to identify which genes contribute to E. faecium sustaining life in human serum. This will be obtained by utilizing the data from the paper _RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum_ (Zhang _et. al_, 2017).  The importance of each gene identified through this analysis regarding this ability will also be looked at. 

### Analyses 
What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?

The analyses performed in this project are presented below in the order they will be performed, with a flow-chart visualizing the process. 


1. **Quality check (Illumina):** Before performing read trimming, read-quality will be assessed where _FASTQC_ will be utilized. This will also be measured after read trimming to see if the read-quality has improved. In each step, _FASTQC_ is assumed to have a run-time of 15 minutes.

2. **Read Trimming:** here we trim the adaptors from the Illumina reads. This will be performed using _Trimmomatic_, and the run-time for this analysis is 50 minutes per file.  

3. **Quality check (PacBio):** consists of a quality check in the case of PacBio reads. Quality check will be performed within _Canu_, which is the software which will later be utilized for genome assembly.

4. **Genome assembly:** the software utilized is _Canu_ and the estimated running time for the analysis is 4,5 hours. To clarify, this time will signify the total run-time for both quality checking of the raw data and the genome assembly. As this step is among the larger steps within this project, this is considered one of the bottlenecks. 

5. **Assembly evaluation and structural and functional annotation:** the assembly evaluation be performed using the software _Quast_ and is estimated to take 15 minutes, and the following annotation will be performed using _Prokka_, estimated to take five minutes. 

6. **RNA mapping:** the RNA-seq reads from the study will then be aligned against the assembled genome. Depending on the data used in this analysis step, the estimated time for the analysis varies – 30 minutes for paired-end reads, around 10 minutes for single reads. However, both data utilize the same software, _BWA_. In this project, paired-end reads are intended to be used.   

7. **Differential expression analysis:** this will be performed comparing the expression between rich medium and heat-inactivated serum conditions. As in the previous step, the analysis time varies depending on data type – 2-7 hours for paired-end reads, around 10 minutes for single reads. For both data types, _Htseq_ is used, which counts the mapped RNA reads to the assembled genome at different sites. In this project, paired-end reads are intended to be used and therefore this will be considered an additional bottleneck due to the vast amount of time possibly needed in this step.  

8. **Differential expression plotting:** this step is followed by plotting the information given in the previous step, this is performed using _Deseq2_. _Deseq2_ takes the count files generated through _Htseq_ and give up- and down-regulation information of the genes in the different conditions given. The run-time for this step is variable, but due to the need of writing code in this step, it is presumed to be an additional bottleneck in this project

9. **Synteny comparison:** this will be performed by comparing the assembled genome with a closely related genome and will be performed using _Nucleotide BLAST_. These results are later visualized using ACT. The run-time here is also variable. 

The flow-chart of the project:

<img width="1068" alt="Skärmavbild 2022-03-29 kl  11 02 32" src="https://user-images.githubusercontent.com/98013827/160575367-59b3472c-dba5-4dd6-896f-969610fe7faa.png">


To clarify, the following analysis steps are considered bottlenecks:
* Genome assembly 
* Differential expression analysis
* Differential expression plotting scripting

If time allows, the following extra analyses will also be performed:
* Genome assembly with Illumina and Nanopore reads, utilizing the software _Spades_ with the run-time of 2 hours
* Assembly evaluation using additional methods using the softwares _MUMmerplot_ (run-time < 5 minutes) and _BCFtools_ (run-time: 90 minutes)

### Time frame
What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?

The project spans from March 29th to May 11th and is comprised of the following deadlines:

<img width="469" alt="Skärmavbild 2022-03-29 kl  11 29 02" src="https://user-images.githubusercontent.com/98013827/160580642-ddf700d9-8c20-454d-8fd4-ff0216875e94.png">

i.e. by May 11th, I should have finished running all the softwares to compile all data procured and perform the final analysis of the project as a whole. 

### Data types 
What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance but pay attention to this as you work and manage your available space!)

DNA and RNA sequence data will be used as raw data, and where each of these data types are used is clarified. The data types from each analysis, both input and output, is found in the table below:

<img width="468" alt="Skärmavbild 2022-04-08 kl  13 24 06" src="https://user-images.githubusercontent.com/98013827/162426385-47eda419-6506-405b-9eb1-f38b78dc05ce.png">

### Data organization 
How will you organize your data?
The data will be organized loosely based on the system proposed in _A Quick Guide to Organizing Computational Biology Projects_ (Nobel WS, 2009) and will be stored on GitHub. The repository will contain four folders: Code, Data, Intermediate & Scratch. The contents of each folder are described in the table below:

<img width="467" alt="Skärmavbild 2022-03-28 kl  19 54 10" src="https://user-images.githubusercontent.com/98013827/160457853-12d9285c-7f59-4cef-9955-83f014113289.png">


All other documentation procured through this project will be found on pages in this wiki. These are named according to the information that is found in them, and each entry will be named according to date and appropriately named to understand the analyses/workflows used. 

