```
mkdir 1_Raw_Data
cd 1_Raw_Data

ln -s /lustre/isaac/proj/UTK0208/test4/raw_data/*fastq .
```

Here I made links to the data sets being used for the exam

```
mkdir 2_Fastqc
cd 2_Fastqc

ln -s ../1_Raw_Data/*fastq .

FastQC v0.11.9
nano fastqc.sh

                #!/bin/bash
                #SBATCH -J fastqc
                #SBATCH --nodes=1
                #SBATCH --ntasks=1
                #SBATCH -A ISAAC-UTK0208
                #SBATCH -p condo-epp622
                #SBATCH -q condo
                #SBATCH -t 00:45:00
                #SBATCH --mail-type=BEGIN,END,FAIL
                #SBATCH --mail-user=dmccall7@vols.utk.edu               

                module load fastqc

                fastqc *gz
```
Above I ran Fastqc (v0.11.9) on my data files to make sure the quality of each of the fastq files was acceptable before proceeding to the analysis.


```
for file in *fastq
do
  	echo $(cat $file|wc -l)/4|bc
done
```
Here, I used a simple command line command to determine the number of reads per sample. I used `wc -l` to count the number of lines before dividing that number by 4. `bc` told the command line to calculate this product.

```
mkdir 3_Star
cd 3_Star

ln -s ../1_Raw_Data/*fastq .

ls *fastq > filenames.txt
cat filenames.txt
```

Here, I linked my raw data files and then took the name of each of these files and put it into a .txt file. I used cat to confirm that this function worked.

```
STAR version=2.7.6a
nano Star.sh
                #!/bin/bash
                #SBATCH -J Star-mapTA
                #SBATCH --nodes=1
                #SBATCH --ntasks=8
                #SBATCH -A ISAAC-UTK0208
                #SBATCH -p condo-epp622
                #SBATCH -q condo
                #SBATCH -t 02:00:00
                #SBATCH --mem-per-cpu=8G
                #SBATCH --array=1-12
                #SBATCH --mail-type=BEGIN,END,FAIL
                #SBATCH --mail-user=dmccall7@vols.utk.edu

                module load star

                readfile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
                echo "readfile is $readfile"

                outprefix=$(echo $readfile | sed 's/fastq//')
                echo "outprefix is $outprefix"

                time \
                STAR \
                --genomeDir /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx \
                --runThreadN 8 \
                --readFilesIn $readfile \
                --outFileNamePrefix $outprefix \
                --outSAMtype BAM SortedByCoordinate \
                --quantMode TranscriptomeSAM GeneCounts


sbatch Star.sh
```
Above I set up a task array to have STAR (v2.7.6a) determine gene counts and mapping statistics for my data set. All SBATCH settings were specified to make sure the script had the right amount of resources and time to complete the tasks. For the first part of this script, I set the variable `readfile` to a specific line of `filenames.txt` using the `sed` command. I used the Task Array number to dictate which line the `readfile` was set to. I then used sed again to produce my `outprefix` variable which will be important when setting my output name. I decided to determine how long this analysis took to run by using the `time` function. Next, I set the STAR settings as follows:
* `--genomeDir` = the absolute path to my indexed genome
* `--runThreadN` = Was set to 8 for number of threads needed per sample
* `--readFilesIn` = this is where I used my readfile variable as specified above, which specifies what data file to use
* `--outFileNamePrefix` = set to the outprefix variable I specified above
* `--outSAMtype BAM SortedByCoordinate` = set so the alignment data ouputs in a BAM file and is sorted by coordinate
* `--quantMode TranscriptomeSAM Genecounts` = TranscriptomeSAM outputs alignments translated into transcript coordinates. Genecounts count the number of reads per gene while mapping.
   

```
grep -i 'Uniquely mapped reads %' *.Log.final.out
grep -i '% of reads mapped to multiple loci' *.Log.final.out
grep -i '% of reads mapped to too many loci' *.Log.final.out
grep -i '% of reads unmapped: too many mismatches' *.Log.final.out
grep -i '% of reads unmapped: too short' *.Log.final.out
grep -i '% of reads unmapped: other' *.Log.final.out
grep -i '% of chimeric reads' *.Log.final.out
```
Here, I used `grep` to find critical mapping statistics such as Uniquely mapped reads %, % of reads mapped to multiple loci, % of reads mapped to too many loci, % of reads unmapped: too many mismatches, % of reads unmapped: too short, % of reads unmapped: other, % of chimeric reads.

```
grep -i 'Prupe.6G364900' *.ReadsPerGene.out.tab
grep -i 'Prupe.1G531100' *.ReadsPerGene.out.tab
grep -i 'Prupe.1G531400' *.ReadsPerGene.out.tab
grep -i 'Prupe.1G549600' *.ReadsPerGene.out.tab
```
In this block of code, I used `grep` to determine the number of reads mapped to the following genes Prupe.6G364900, Prupe.1G531100, Prupe.1G531400, and Prupe.1G549600.

```
mkdir 4_Salmon
cd 4_Salmon

ln -s ../1_Raw_Data/*fastq .

cp ../3_Star/filenames.txt .
```
Here, I linked my raw data files and copied over the filenames.txt file to my new Salmon directory.

```
salmon-1.9.0
nano Salmon.sh
                #!/bin/bash
                #SBATCH -J salmonTA
                #SBATCH --nodes=1
                #SBATCH --ntasks=4
                #SBATCH -A ISAAC-UTK0208
                #SBATCH -p condo-epp622
                #SBATCH -q condo
                #SBATCH -t 00:20:00
                #SBATCH --mem-per-cpu=4G
                #SBATCH --array=1-12
                #SBATCH --mail-type=BEGIN,END,FAIL
                #SBATCH --mail-user=dmccall7@vols.utk.edu

                readfile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
                echo "readonefile is $readonefile"

                quantdir=$(echo $readfile | sed 's/.fastq/_quant/')
                echo "quantdir is $quantdir"

                time \
                /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
                quant \
                -i ../../../../rnaseq/raw_data/salmon_transcripts_index \
                -l U \
                -r $readfile \
                --validateMappings \
                -o $quantdir \
                --threads 4
```
Above is a task array script for using salmon (v1.9.0). All SBATCH settings were specified to make sure the script had the right amount of resources and time to complete the tasks. I again set up my readfile and quantdir variables the same way as my readfile and outprefix variables from my STAR script, respectively. Also, I decided to use the funtion `time` again so that I can get a better understanding of how many computing resources are needed to run jobs like these. Next, I set the Salmon settings as follows:
* The path to the software and what software setting to use (`quant`)
* `-i` = the relative path to the indexed genome
* `-l` = LIBTYPE which was set to unstranded since the data was single-end reads with no strandedness.
* `-r` = my input data file (readfile variable)
* `--validateMappings` = Turned on to use the selective alignment function of salmon.
* `-o` = output file name (quantdir variable)
* `--threads` = number of threads to dedicate to each sample data set. I set to 4 to speed up the mapping and alignment.


```
grep -i 'Number of mappings discarded because of alignment score' slurm-297166*
grep -i 'Number of fragments entirely discarded because of alignment score' slurm-297166*
grep -i 'Number of fragments discarded because they are best-mapped to decoys' slurm-297166*
grep -i 'dovetail' slurm-297166*
grep -i 'mapping rate' slurm-297166*
```
Above, I used grep to search for mapping statistics such as Number of mappings discarded because of alignment score, Number of fragments entirely discarded because of alignment score, Number of fragments discarded because they are best-mapped to decoys, Number of fragments discarded because they have only dovetail (discordant) mappings to valid targets, and mapping rate. These statistics were in the slurm file generated for each sample.


```
mkdir quant_files
cd quant_files

cp ../Badami_LB_400CH_Clone15_quant/quant.sf ./Badami_LB_400CH_Clone15_quant.sf
cp ../Badami_LB_400CH_Clone16_quant/quant.sf ./Badami_LB_400CH_Clone16_quant.sf
cp ../Badami_LB_800CH_Clone16_quant/quant.sf ./Badami_LB_800CH_Clone16_quant.sf
cp ../Badami_LB_800CH_Clone15_quant/quant.sf ./Badami_LB_800CH_Clone15_quant.sf
cp ../Badami_LB_800CH_Clone14_quant/quant.sf ./Badami_LB_800CH_Clone14_quant.sf
cp ../Bergeron_LB_800CH_Clone8_quant/quant.sf ./Bergeron_LB_800CH_Clone8_quant.sf
cp ../Bergeron_LB_800CH_Clone9_quant/quant.sf ./Bergeron_LB_800CH_Clone9_quant.sf
cp ../Bergeron_LB_800CH_Clone10_quant/quant.sf ./Bergeron_LB_800CH_Clone10_quant.sf
cp ../Bergeron_LB_400CH_Clone10_quant/quant.sf ./Bergeron_LB_400CH_Clone10_quant.sf
cp ../Bergeron_LB_400CH_Clone9_quant/quant.sf ./Bergeron_LB_400CH_Clone9_quant.sf
cp ../Bergeron_LB_400CH_Clone8_quant/quant.sf ./Bergeron_LB_400CH_Clone8_quant.sf
```
Here I copied all of my quant.sf files from each sample into a new directory called quant_files. While, copying the data over I also renamed each of the quant.sf files to reflect what sample they came from.

```
grep 'Prupe.6G364900.1' *quant.sf
grep 'Prupe.1G531100.1' *quant.sf
grep 'Prupe.1G531100.2' *quant.sf
grep 'Prupe.1G531400.1' *quant.sf
grep 'Prupe.1G549600.1' *quant.sf
grep 'Prupe.1G549600.2' *quant.sf
grep 'Prupe.1G549600.3' *quant.sf
```
Lastly, I used grep to find the # of reads assigned to each transcript by salmon for each of the following genes Prupe.6G364900.1, Prupe.1G531100.1, Prupe.1G531100.2, Prupe.1G531400.1, Prupe.1G549600.1, Prupe.1G549600.2, Prupe.1G549600.3