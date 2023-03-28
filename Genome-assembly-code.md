---

This page holds our code for when we assemble our genome on Day 2. A general overview of the process is described on [this page](genome-assembly-overview). To begin doing the work on this page, we first need to open up our terminal window in our specific cloud environment as detailed [on this page](accessing-our-cloud-computers). 

Before we start with this page, it is essential that we copy and paste the line next to our name in the table on [that page](accessing-our-cloud-computers) so we set an environmental variable (like we learned about in Day 1) that specifies our genome. If we don't do that, we will get errors from the code below reminding us 🙂

After copying and pasting the line setting the variable for our name from [this page](accessing-our-cloud-computers), we can check it is set properly like so:

```bash
echo ${GENOME_ID}
```

Be sure to double-check it is the ID you are supposed to have, which is also listed in that same table on [this page](accessing-our-cloud-computers). If that prints out the genome ID associated with your name, you are all set. If it prints out nothing, or the wrong genome ID, try copying and pasting the line again from the table, and let us know if the problem continues. It is important this is set up properly with **your** correct genome ID 👍


---

## Setting up our starting environment

**Creating and entering a new working directory**

```bash
mkdir -p ~/genome-assembly
cd ~/genome-assembly
```

**Making all the directories we are going to use to keep our files organized**

```bash
mkdir -p raw-reads fastqc-outputs assembly annotations filtered-reads spades-output checkm2-output gtdb-output
```

**Copying over the starting reads**

```bash
cp /opt/reference-dbs/our-data/${GENOME_ID}_R?.fastq.gz raw-reads/
ls raw-reads/
```

---

## Read quality assessment and filtering

Activating our conda environment for doing the quality control:

```bash
conda activate qc
```

**Running fastqc on starting reads**

```bash
fastqc -t 2 -o fastqc-outputs/ raw-reads/*.gz
```

> **CODE BREAKDOWN**
> - `fastqc` - the base command we are using
>   - `-t` - where we specify how many to run in parallel (saying 2 here to run both input files at the same time)
>   - `-o` - where we specify the output directory
>   - `raw-reads/*.gz` - a positional argument where we specify the input reads, here using the `*` wildcard to grab everything that ends with ".gz"

This produces an HTML page that we can open by clicking the Folder icon on the left bar to open the File Browser in the side window:

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228316085-766ad746-443a-433c-9956-2b6b25f4c8ac.png">
</p>
<br>
<br>

Then if we navigate to the `fastqc-outputs` directory, we can double-click on the files with the HTML5 icon to open them:

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228319068-79b95aa5-01ef-45c9-802a-bb90947a2621.png">
</p>
<br>
<br>

<p align="center">
<img src="https://user-images.githubusercontent.com/13923308/228319533-3d830232-94e0-4278-bc7f-28eaae9f5d86.png">
</p>
<br>
<br>

There are many modules included in the fastqc program, with the documentation for each linked on [this page](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/). **It is important to note that although these modules are summarized in a pass/fail fashion, those indicators are considering a specific library type where the data are completely random and diverse, which is not always the can depending on what type of sequencing we are doing.** You can imagine if we were sequencing many copies of one gene type, this would not be random and diverse and a lot of these modules may fail. So it's not necessarily a problem if something isn't green, this just provides an overview of our data from many angles. If something comes up that we do think is a problem, we can let that guide us in our quality filtering/trimming efforts.

Start with looking at the Basic Statistics box at the top for both the forward and reverse reads. Are there the same number of reads in each? Should that be expected?

Next look at the [Per base sequence quality module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/2%20Per%20Base%20Sequence%20Quality.html) for each set of reads. For these, the x-axis represents the position in the read (left being the start and right being the end), and the y-axis represents the quality score (with higher values meaning greater confidence the base is correct). From the documentation page, find out what in these figures represents the median. Then see what the mean quality score is at the start and end of the reads. Does it change? It is not unusual for the reverse reads to have lower quality scores at their ends than the forward reads have, is there any difference between the forward and reverse reads in your case?

Many library types that use random primers (like those used in whole-genome sequencing which we've done here) will still introduce a slight bias at the start of the reads. So it is expected for this type of data that we should see a warning or even a failure for the [Per base
sequence content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/4%20Per%20Base%20Sequence%20Content.html).

It's also not uncommon to see a warning or error on the [Per sequence GC content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/5%20Per%20Sequence%20GC%20Content.html) for this data. Generally, if our curve is smooth and there aren't multiple peaks, we likely don't need to worry about this module.

A warning or error for [Sequence duplication levels](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/8%20Duplicate%20Sequences.html) is also expected with many types of data, including our data here. This by itself would not necessarily be a cause for concern, unless maybe it were accompanied by a failure in the [Adapter content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/10%20Adapter%20Content.html) for example. 

The [Adapter content module](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/10%20Adapter%20Content.html) searches for the presence of commonly used adapter sequences (which are entirely technical and not biologically meaningful). If we do have an adapter content problems right now, it is likely they will be trimmed automatically by the quality filtering program we are going to use.

We'll look at the fastqc outputs of our quality-filtered reads after we run that program to see if/how they changed.

> To note again, these fastqc modules are summarized in a pass/fail fashion, but whether or not a given module is a concern for us really depends on the type of data we are working with, and often can need to be considered with other module results too. It helps to look at each of the [fastqc module documentation pages here](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/), of which many have notes about what might be expected to trigger a warning or failure when it isn't really a problem for our data.


**Running fastp**

> **NOTE**
> The `\` characters in codeblocks like below just tell the command-line to ignore the following return character. This is done so we can see all the code without it becoming really long on one line. The entire codeblock can be copied and pasted and it will still work properly with these included 👍

```bash
fastp -i raw-reads/${GENOME_ID}_R1.fastq.gz \
      -I raw-reads/${GENOME_ID}_R2.fastq.gz \
      -o filtered-reads/${GENOME_ID}_R1_filtered.fastq.gz \
      -O filtered-reads/${GENOME_ID}_R2_filtered.fastq.gz \
      --low_complexity_filter
```

> **CODE BREAKDOWN**
> - `fastp` - the base command we are using
>   - `-i` - where we specify the forward input reads
>   - `-I` - where we specify the reverse input reads
>   - `-o` - where we specify the output forward reads
>   - `-O` - where we specify the output reverse reads
>   - `--low_complexity_filter` - this filters out reads that have highly repetitive sequences that are likely not biological (described [here](https://github.com/OpenGene/fastp#low-complexity-filter)

We can see this produced new filtered read files located in the output directory we specified:

```bash
ls filtered-reads/
```

**Running fastqc on filtered reads**

```bash
fastqc -t 2 -o fastqc-outputs/ filtered-reads/*.gz
```

Just as described above, use the file-browser on the left to open up the R1 and R2 filtered html files and take a look at them. Are there fewer reads overall now? If your data had adapters before, were they removed by the `fastp` program we used?

We are now done with the `qc` environment, so here we are going to deactivate it.

```bash
conda deactivate
```

---

## Running the assembly
First we are activating our environment that holds the programs we need:

```bash
conda activate assembly
```

And here is how we will start our assembly with the `spades` program (this will take about 10-15 minutes):

```bash
spades.py -1 filtered-reads/${GENOME_ID}_R1_filtered.fastq.gz \
          -2 filtered-reads/${GENOME_ID}_R2_filtered.fastq.gz \
          --isolate -o spades-output/ -t 16
```



---