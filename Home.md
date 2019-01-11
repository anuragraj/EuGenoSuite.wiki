# **Welcome to the EuGenoSuite wiki!**

## Quick Start to data analysis using EuGenoSuite
***

EuGenoSuite is an automated pipeline for proteogenomic analysis from mass spectrometry proteomics data using open source peptide identification algorithms. By applying proteomic search by multiple algorithms, EuGenoSuite provides better coverage of proteome at fixed FDR. Proteomic analysis features relevant to eukaryotic gene models like protein inference (important to analyse transcriptomic data where isoforms will have shared peptides) are added on top of the peptide searches and result integration. Features like protein level FDR calculation and result filtering is key feature of this application.
This command line application can be used as an independent proteomic data search tool for peptide and protein identification using OMSSA and X!Tandem algorithms. It can also be integrated to Eukaryotic proteogenomic pipelines to enable peptide identifications from extra-large genomic and transcriptomic databases.

Executables will be provided for windows and linux platforms and requires OMSSA and X!Tandem to be already installed.

A README file provides information about setup and usage.


## Download and Setup EuGenoSuite
***

To use EuGenoSuite you need OMSSA and X!Tandem to be installed, A protein fasta to search against, MGF spectra files in a directory, a config file to define path for input files and a parameter file to define parameters for the search.

No separate installation step is required for the EuGenoSuite itself. Simple unarchiving the .zip should enable the executables to be used. In linux you might need to provide permissions and probably dos2unix of fasta and MGF files.

For Quick Setup, two zip folders for Windows and Linux containing search tools are made available with this document. Just unarchive the folder. 

## Convert raw data to the mgf format
***

The proprietary raw data needs to be converted to open data format. For this, MSconvert tool can be used which is a part of ProteoWizard tool and can be downloaded from this link: http://proteowizard.sourceforge.net/index.html 

EuGenoSuite can read mgf file format. The tutorial for the tool is available on the website. The parameters required to select is shown in the screenshot.

