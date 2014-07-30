## Obtaining the Current Version of RedDog:

The latest version of the pipeline is available from https://github.com/katholt/RedDog

Make sure that you obtain the ‘Master’ version, which is always the latest, tested version of the pipeline, and not one of the development branches. 

To download the latest version from github onto barcoo:/s/s
Change directory (cd) to your directory on the shared drive where you will keep the new version of the pipeline (e.g. cd /vlsci/VR0082/shared/davide)

Then:

module load git
git clone https://github.com/katholt/RedDog RedDog_v049

You will be asked for your Github account name and password. This command will then create a new folder named 'RedDog_v049' with the latest version of the pipeline.

## Reporting a Problem with RedDog:

If you want to report a problem with RedDog, or to suggest a change or improvement, please use the RedDog issues page on Github.

When reporting a bug, be sure to include any relevant error messages, the version of the pipeline being used, and the location of the pipeline and the log files (if not within the pipeline folder).

## RedDog Dependencies:

Python v2.7.5          ([https://www.python.org/](https://www.python.org/))
Ruffus v2+             ([http://www.ruffus.org.uk/](http://www.ruffus.org.uk/))
Rubra                  ([https://github.com/bjpop/rubra](https://github.com/bjpop/rubra))
Biopython v1.6+        ([http://biopython.org/wiki/Main_Page](http://biopython.org/wiki/Main_Page))
Bowtie2 v2.2.3         ([http://bowtie-bio.sourceforge.net/bowtie2/index.shtml](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml))
BWA v0.6.2             ([http://bio-bwa.sourceforge.net/](http://bio-bwa.sourceforge.net/))
SamTools v0.1.19       ([http://samtools.sourceforge.net/](http://samtools.sourceforge.net/))
ea-utils v1.1.2        ([https://code.google.com/p/ea-utils/](https://code.google.com/p/ea-utils/))
FastTree v2.1.7        ([http://www.microbesonline.org/fasttree/](http://www.microbesonline.org/fasttree/))

The list above does not include any further dependencies required by any of the above packages to run correctly – make sure you carefully follow the instructions for each when installing.
