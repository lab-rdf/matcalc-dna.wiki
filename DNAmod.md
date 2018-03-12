DNAmod is a tool for retrieving DNA sequences for genomic coordinates.

# Graphical User Interface
DNAmod has a graphical user interface to make retrieving DNA sequences straightforward and quick.

![](images/dnamod.png)

1. Start the application by running either **`dna.bat`** on Windows, **`dna.command`** on a Mac, or **`dna.sh`** on Linux.
2. To create random DNA sequences, chose the Random DNA button and specify the length and quantity of sequences desired.
3. To create DNA sequences for a known list of coordinates, load an appropriate BED file and use the **Sequences** button to obtain sequences.

## Encoding a genome

1. Assemble gzipped FASTA files for each chromosome in your genome in a common directory.
2. Click **DNA** -> **Encode DNA**.
3. Choose a name for your genome, e.g. **grch38**.
4. Select the directory containing all of your gzipped FASTA files.
5. Choose **OK**.
6. Encoding the genome can take several minutes. Once complete the genome files will be located in the `res/genomes/<genome name>` directory where the application is running. 

The output will consist of:

* `<genome name>.chrs.gz` - contains the chromosome sizes.
* `<genome name>.dna.zip` - contains the encoded DNA for every chromosome.


# Command line

## Encoding a genome
DNAmod uses genomes encoded in a 2bit/1bit format. You can download pre-encoded, ready to use use, genomes from this site for **hg19/grch37**, **grch38**, and **mm10/grcm38**. To encode your own genome, you can DNAmod in the command line mode with the following options:

```
java -Xmx1G -jar edu.columbia.rdf.matcalc.toolbox.dna.app.jar \
encode \
--genome=hg19 \
--genome-dir=/path/to/fasta/files/
```
1. **`encode`** tells the application to run the encoding tool.
2. **`--genome`** specifies the name of the genome.
3. **`--genome-dir`** specifies a directory that must contain gzipped fasta files (e.g. **`chr1.fa.gz`**), such as those obtainable from the **UCSC** where each file contains one chromosome. The chromosomes will be named by their fasta heading.
4. Once run, **`<genome>.zip`** will be created containing all of the chromosomes found in the **`genome-dir`**.

## Generating DNA sequences for an existing set of locations

```
java -Xmx1G -jar edu.columbia.rdf.matcalc.toolbox.dna.app.jar \
seq \
--genome=hg19 \
--file=Peaks_CB4_BCL6_RK040_vs_Input_RK063_p12.bed \
--genome-dir=/path/to/genome/zip/files/ \
--zip-dir=/path/to/encoded/zip/ \
--length=10000 \
--n=10000 \
> seq.fasta
```
1. **`seq`** tells the application to run the sequence tool.
2. **`--genome`** specifies the name of the genome.
2. **`--file`** - a BED file listing locations of interest.
3. **`--genome-dir`** - a directory that must contain gzipped tables listing chromosome sizes.
4. **`--zip-dir`** - a directory that must contain the encoded genome in a zip file (the output of **`encode`**).
4. **`--length`** - the length of the sequence to be created.
4. **`--n`** - the number of sequences to generate.
5. Once run, **`seq.fasta`** will be created containing **`n`** random sequences each of length **`length`**.

## Generating random DNA sequences

```
java -Xmx1G -jar edu.columbia.rdf.matcalc.toolbox.dna.app.jar \
random \
--genome=hg19 \
--genome-dir=/path/to/genome/zip/files/ \
--zip-dir=/path/to/encoded/zip/ \
--length=10000 \
--n=10000 \
> seq.fasta
```
1. **`random`** tells the application to run the random tool.
2. **`--genome`** - the name of the genome.
3. **`--genome-dir`** - a directory that must contain gzipped tables listing chromosome sizes.
4. **`--zip-dir`** - a directory that must contain the encoded genome in a zip file (the output of **`encode`**).
4. **`--length`** - the length of the sequence to be created.
4. **`--n`** - the number of sequences to generate.
5. Once run, **`seq.fasta`** will be created containing **`n`** random sequences each of length **`length`**.
