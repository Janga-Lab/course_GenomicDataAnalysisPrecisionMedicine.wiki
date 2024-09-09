# Creating a New Conda Environment & Installing Packages

[Conda](https://docs.conda.io/en/latest/) is a package installer & manager that we can use to create controlled and reproducible software environments for bioinformatics tools. 

[Miniconda](https://docs.anaconda.com/miniconda/) is a minimal distribution of Conda accessible as a module on the Indiana University [Big Red 200](https://kb.iu.edu/d/brcc) and [Quartz](https://kb.iu.edu/d/qrtz) High Performance Computing clusters. 

The following is a summary of creating a Miniconda environment and installing three packages you will need for Assignment 1: 

* [sra-tools](https://anaconda.org/bioconda/sra-tools)
* [velvet](https://anaconda.org/bioconda/velvet)
* [oases](https://anaconda.org/bioconda/oases)


***

## Creating an Environment

Once logged onto Big Red 200 or Quartz, **load the miniconda module**

`module load miniconda`



We can now create a new miniconda environment with the miniconda **create** command. 

The [-n | -- name] argument is the name of your new environment. In this case, we can call it assignment1:

`conda create --name assignment1`

![Conda Create Env](https://github.com/Janga-Lab/course_GenomicDataAnalysisPrecisionMedicine/blob/main/media/Assignment1/conda%20create%20basic.gif)


We can show all existing environments with the **search** command

`conda search --envs`

To work in a specific environment, use the ** activate ** command

`conda activate assignment1`

## Adding Packages

Packages can be specified (1) when a new environment is created or (2) afterwards. 

### 1. Adding Packages with New Environment

`conda create -n assignment1 sra-tools velvet oases`

![Adding Packages with New Env](https://github.com/Janga-Lab/course_GenomicDataAnalysisPrecisionMedicine/blob/main/media/Assignment1/adding%20packages%20inplace.gif)

### 2. Adding Packages with an Existing Environment
Be sure to activate the target environment before adding packages

`conda activate assignment1`

`conda install bioconda::sra-tools velvet oases`

![Adding Packages After Env](https://github.com/Janga-Lab/course_GenomicDataAnalysisPrecisionMedicine/blob/main/media/Assignment1/adding%20packages%20after%20env.gif)

## Testing Installed Packages

We installed sra-tools as a package inside of our assignment1 environment. 

Let's use it to download the SRA experiment for assignment 1

![sra-tools fasterq-dump](https://github.com/Janga-Lab/course_GenomicDataAnalysisPrecisionMedicine/blob/main/media/Assignment1/sra%20tools%20test.gif)

