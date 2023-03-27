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
mkdir -p raw-reads fastqc-outputs assembly annotations filtered-reads checkm2-output
```

**Copying over the starting reads**

```bash
cp /opt/reference-dbs/our-data/${GENOME_ID}_R?.fastq.gz raw-reads/
ls raw-reads/
```

## Read quality assessment and filtering

**Running fastqc**

```bash
# activating the conda environment
conda activate qc
fastqc -o fastqc-outputs/ raw-reads/*.gz
```

