### Answers to Questions
* What is the structure of a FASTQ file?

FASTQ format is a text-based format, where both sequence letter and quality score are each encoded with a single ASCII character. The file format uses 4 lines per sequence:

**Line 1:** begins with a '@' character and is followed by a sequence identifier and an optional description

**Line 2:** raw sequence letters

**Line 3:** begins with a '+' character and may be followed by the same sequence identifier and description as in line 1

**Line 4:** encodes the quality values for the sequence, with the same number of characters as bases in the sequence

* How is the quality of the data stored in the FASTQ files? How are paired reads identified?

The quality of the data is stored in line 4 of the file, encoded through ASCII characters. Information about if the sequence is paired or single can be found in line 1. If the line ends with /1 it is single, and if it ends with /2 it is paired. 

* How is the quality of your data?

XXX

* What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

XXX

### Pre-trimming FASTQC results for forward read
<img width="678" alt="Skärmavbild 2022-03-31 kl  08 29 05" src="https://user-images.githubusercontent.com/98013827/160990579-b63ef28f-4352-4826-8973-6396055feb8b.png">

<img width="863" alt="Skärmavbild 2022-03-31 kl  08 29 22" src="https://user-images.githubusercontent.com/98013827/160990609-eecd3d74-ee60-45b6-b9ef-34056c3c83d1.png">

<img width="869" alt="Skärmavbild 2022-03-31 kl  08 29 40" src="https://user-images.githubusercontent.com/98013827/160990662-daaec2ad-5f69-400b-9f15-7c4760adcd16.png">

<img width="865" alt="Skärmavbild 2022-03-31 kl  08 29 59" src="https://user-images.githubusercontent.com/98013827/160990702-e2d1f23d-e99c-458d-9a6c-33785c2e7cdb.png">

<img width="870" alt="Skärmavbild 2022-03-31 kl  08 30 15" src="https://user-images.githubusercontent.com/98013827/160990733-933da5b0-81b5-482f-98dc-f350cfd983c1.png">

<img width="866" alt="Skärmavbild 2022-03-31 kl  08 30 29" src="https://user-images.githubusercontent.com/98013827/160990775-4febab8e-d938-44b6-a0ce-c9247eb0cf4c.png">

<img width="864" alt="Skärmavbild 2022-03-31 kl  08 30 50" src="https://user-images.githubusercontent.com/98013827/160990835-7d875503-c7d6-45db-a1a9-13e2043c7954.png">

<img width="897" alt="Skärmavbild 2022-03-31 kl  08 31 06" src="https://user-images.githubusercontent.com/98013827/160990875-1f1805cb-75db-463e-9988-ecc50934e7e4.png">

<img width="863" alt="Skärmavbild 2022-03-31 kl  08 31 22" src="https://user-images.githubusercontent.com/98013827/160990911-0174fb1d-cf1d-4962-83ee-08f828eb20a4.png">

<img width="397" alt="Skärmavbild 2022-03-31 kl  08 31 35" src="https://user-images.githubusercontent.com/98013827/160990941-2a4b1c5a-4e73-4bdb-8cc4-e9af178cf1ac.png">

<img width="868" alt="Skärmavbild 2022-03-31 kl  08 31 51" src="https://user-images.githubusercontent.com/98013827/160990980-c51de164-ca8d-400e-bcfe-f0968c31b3ba.png">

### Pre-trimming FASTQC results for reverse read

<img width="679" alt="Skärmavbild 2022-03-31 kl  08 32 49" src="https://user-images.githubusercontent.com/98013827/160991119-f53a6797-1595-4b8e-9272-a127db0ab586.png">

<img width="861" alt="Skärmavbild 2022-03-31 kl  08 33 04" src="https://user-images.githubusercontent.com/98013827/160991146-b55b1877-6b90-4977-9bd9-d902667adae0.png">

<img width="866" alt="Skärmavbild 2022-03-31 kl  08 33 19" src="https://user-images.githubusercontent.com/98013827/160991183-dc5b3564-7d3a-4d74-b205-cf60007f39f6.png">

<img width="857" alt="Skärmavbild 2022-03-31 kl  08 33 32" src="https://user-images.githubusercontent.com/98013827/160991214-67f29567-7fc3-4010-8583-fbd5efce2984.png">

<img width="874" alt="Skärmavbild 2022-03-31 kl  08 33 47" src="https://user-images.githubusercontent.com/98013827/160991237-dc88b2da-06c3-4ad1-8a6a-c1c73f4f72a1.png">

<img width="869" alt="Skärmavbild 2022-03-31 kl  08 34 02" src="https://user-images.githubusercontent.com/98013827/160991270-b35a5f51-aa8d-47d5-a37b-d5ee02df6d54.png">

<img width="859" alt="Skärmavbild 2022-03-31 kl  08 34 18" src="https://user-images.githubusercontent.com/98013827/160991313-f2ffe58b-82c1-4ee8-b20c-3d4c719e0a5d.png">

<img width="920" alt="Skärmavbild 2022-03-31 kl  08 34 33" src="https://user-images.githubusercontent.com/98013827/160991347-79c26ac3-69d0-456a-aa23-c0a2f391ccd7.png">

<img width="869" alt="Skärmavbild 2022-03-31 kl  08 34 49" src="https://user-images.githubusercontent.com/98013827/160991393-ad1d9227-cf2e-4faa-8170-1e5c10ec2645.png">

<img width="382" alt="Skärmavbild 2022-03-31 kl  08 35 01" src="https://user-images.githubusercontent.com/98013827/160991421-8c3f8516-907b-4bfe-818f-97926a04ed41.png">

<img width="861" alt="Skärmavbild 2022-03-31 kl  08 35 16" src="https://user-images.githubusercontent.com/98013827/160991454-b4bbebda-05e4-451c-983d-79e5b544c698.png">









