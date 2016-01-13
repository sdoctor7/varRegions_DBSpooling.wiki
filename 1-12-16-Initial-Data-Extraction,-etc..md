This is sequencing data for two projects, run on Illumina MiSeq 2x300 and library prepped using an NEBNext kit.
a) Looking for variable non-microsatellites regions in Pf that can be used for population genetics analysis. In each library, there are 6 windows (2 from var2csa) to test. The libraries are 3D7 (Adaptor 1), FCR3 (2), Dd2 (3), V1S (5), and an equal mixture of these (6).
b) Testing possible pooling of DBS before chelex extraction using samples from Tanzania. Jolly extracted and pooled DNA from the same samples three ways - individually, then pool equal amounts of each sample (Adaptor 7); extract in pools of 3, then pool equal amounts of each pool (Adaptor 8); extract in pools of 10, then pool equal amounts of each pool (Adaptor 9). Each of these three libraries includes products for dhps and dhfr (which are what we ultimately want to look at) as well as AMA1, which is more variable and therefore can give us a better idea of whether the variability is preserved across different pooling extraction methods.

**Steps for analysis, adapted from my previous microsatellite work (see Repo DeepSequencingMicrosatellites):**

1. Download one file and run it in FastQC

2. The data is already on Kure (/proj/meshnick/HTSF/160108_UNC22_0218_000000000-AL3Y2) but we need to move it out of the HTSF folder and into /proj/meshnick/sequence_reads/. That way it's backed up and we can unzip the files (only necessary because we are using Pear).

3. Align with Pear! The first code was `pear -f DRC-GEN-1_XXXXX_L001_R1_001.fastq -r DRC-GEN-1_XXXXX_L001_R2_001.fastq -o PearOutputs/DRC-GEN-1 -b 64` and after that I used `for i in $(seq 2 5); do pear -f *$i*R1*.fastq -r *$i*R2*.fastq -o PearOutputs/DRC-GEN-$i -b 64; done`
The -b 64 I found online when I initially got a "segmentation error" - I think it has to do with how the quality scores are encoded.





4. Rezip pear outputs and put them on the bib6 server.

we don't need to do that but we do need to put it on the bib6 server (/julianoCollaboration/rawSequenceData/plasmodium/falciparum/2016_01_12_Steph_varRegions_DBSpooling)

3. Run the extractor program of SeekDeep to pull out the different PCR products from each sequencing file.

Create new ID files, one for each library (so 8 total). Each ID file contains the gene name (with MID#), the forward primer, and the reverse primer (so, for example, one line is 'PfAMA1_MID9     CCATCAGGGAAATGTCCAGT    TTTCCTGCATGTCTTGAACA' Since I'm working under Jaymin's account these are located in /home/patelj2/2016_01_12_Steph_varRegions_DBSpooling. Also important to note is that the ID files correspond to what's in the libraries, i.e. MIDs 1/2/3/5/6 have the var regions and MIDs 7-9 have the dhfr, dhps, and AMA1.


3. Use PEAR to align the forward and reverse sequences