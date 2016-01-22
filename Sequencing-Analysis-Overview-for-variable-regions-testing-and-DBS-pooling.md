This is sequencing data for two projects, run on Illumina MiSeq 2x300 and library prepped using an NEBNext kit.
a) Looking for variable non-microsatellites regions in Pf that can be used for population genetics analysis. In each library, there are 6 windows (2 from var2csa) to test. The libraries are 3D7 (Adapter 1), FCR3 (2), Dd2 (3), V1S (5), and an equal mixture of these (6).
b) Testing possible pooling of DBS before chelex extraction using samples from Tanzania. Jolly extracted and pooled DNA from the same samples three ways - individually, then pool equal amounts of each sample (Adapter 7); extract in pools of 3, then pool equal amounts of each pool (Adapter 8); extract in pools of 10, then pool equal amounts of each pool (Adapter 9). Each of these three libraries includes products for dhps and dhfr (which are what we ultimately want to look at) as well as AMA1, which is more variable and therefore can give us a better idea of whether the variability is preserved across different pooling extraction methods.

**Steps for analysis, adapted from my previous microsatellite work (see Repo DeepSequencingMicrosatellites):**

1. Download one file and run it in FastQC

2. The data is already on Kure (/proj/meshnick/HTSF/160108_UNC22_0218_000000000-AL3Y2) but we need to move it out of the HTSF folder and into /proj/meshnick/sequence_reads/. That way it's backed up.

3. This step is the result of many moons of hair pulling but I think I've finally figured it out. We want to use PEAR to align the sequences but the version that WAS on Kure is outdated and the newest version doesn't work (old kernel - I think this means the version of Linux is too old). So...

4. Move to BIB6. I got my own username! Moved the sequences over and unzipped them (PEAR doesn't like zipped files).
(Notes - I had to install PEAR on BIB6. To do this, I created a "bin" folder and put the file in there and unzipped it. Then I added pear to my path).

5. Align with Pear! The first code was `pear -f DRC-GEN-1_XXXXX_L001_R1_001.fastq -r DRC-GEN-1_XXXXX_L001_R2_001.fastq -o PearOutputs/DRC-GEN-1 -c 40` and after that I used `for i in $(seq 2 5); do pear -f *$i*R1*.fastq -r *$i*R2*.fastq -o PearOutputs/DRC-GEN-$i -c 40; done`
Or you could just do the whole thing in the loop.
the `-c 40` flag caps the PHRED scores at 40 (because otherwise you get PHRED scores up to the 70s in the overlapping part, which messes up SeekDeep later.

6. Rezip everything... for space's sake.

7. Run the extractor program of SeekDeep on the PEAR-assembled files to pull out the different PCR products. `sequenceTools extractor -fastq DRC-GEN-1.assembled.fastq.gz -checkComplement -minLen 50 -maxLen 600 -qualCheck 25 -qualCheckCutOff 0.75 -id varRegions1.id`
I created new ID files, one for each library (so 8 total). Each ID file contains the gene name (with MID#), the forward primer, and the reverse primer (so, for example, one line is 'PfAMA1_MID9     CCATCAGGGAAATGTCCAGT    TTTCCTGCATGTCTTGAACA' Also important to note is that the ID files correspond to what's in the libraries, i.e. MIDs 1/2/3/5/6 have the var regions and MIDs 7-9 have the dhfr, dhps, and AMA1.

8. I had to reorganize things a little bit so that the folder hierarchies would be right. Here's a summary of what it looks like in the main project folder:
> -**PearTests** (folder with extra PEAR assemblies and stuff I'm not using)
> -**Sequences** {original sequences (DRC...fastq); PearOutputs (folder with... you guessed it... PEAR Outputs)}
> -**extractor folders**
> -**ID files**

9. Make some directories. `mkdir var2csa_210 var2csa_543 win_28 win_51 win_55 win_5`

10. `mv *_extractor*/var2csa_210*.fastq var2csa_210` (may need to alter based on where the directories are; do this for each amplicon)

11. Create some new files in the main project folder called (for example) var2csa_210.tab.txt which looks like this:
var2csa_210   var2csa_210_MID1   MID1
var2csa_210   var2csa_210_MID2   MID2
var2csa_210   var2csa_210_MID3   MID3
var2csa_210   var2csa_210_MID4   MID4
var2csa_210   var2csa_210_MID5   MID5

12. Make sample directories: `sequenceTools makesampledirectories -file var2csa_210.tab.txt -dout var2csa_210_clustering` (do this for each amplicon)
NOTE!!!!!
Two of my amplicons, var2csa_210 and PfAMA1, had a ton of reads (like hundreds of thousands) which would make the next step take forever. SO... based on some modelling by Nick(???), I decided to subset 15000 reads randomly and test those. But I can't just do head because that might introduce bias and it's complicated to do it randomly since the fastq format is 4 lines/sequence. Here's the code I used...
`awk '{printf("%s",); n++; if(n%4==0) {printf("\n");} else {printf("\t\t");}}' | shuf | head -n 15000 | sed 's/\t\t/\n/g' | awk '{print  > "var2csa_210_MID1_subset.fastq"}'`
I also had to make a new directory for it (var2csa_210_subset) and a new .tab.txt file as above.

13. Batch. 
`cd var2csa_543`
`sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/../parobekc/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ../var2csa_543_clustering/locationByIndex/var2csa_543.tab.txt`

14. Process Clusters: 
`sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -markChimeras`
NOTE: last time I used two additional flags: population and condensedCollapse. This time it said they weren't recognized...

15. Make configs within a new config folder under my home directory:
`sequenceTools genProjectConfig -mainDir /home/doctors/2016_01_varRegions_DBSpooling/var2csa_210_subset_clustering/clusters[timestamp] -shortName var2csa_210_subset -projectName var2csa_210_subset > /home/doctors/configs/var2csa_210_subset.config`