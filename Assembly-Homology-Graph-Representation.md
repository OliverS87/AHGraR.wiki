# Background
For a given species (e.g.Escherichia coli or Brassica napus) multiple genome assemblies may be present in your favourite database. This may be, for example, because of the presence of multiple subspecies (NCBI has 11393 different E.coli subspecies in its genome database). Different assembly approaches an also lead to multiple entries into a genome database (albeit usually with differing qualities). Multiple tools exist to perform and visualize a comparison between two genome assemblies. For larger numbers, a visual comparison becomes increasingly complex. AHGraR uses graphs to visualize assembly comparisons. It is focused on gene or protein homology and conservation of gene order (synteny). The latter allows the quick distinction between orthologs and paralogs. The software supports (and requires) genome sequences in FASTA format and GFF3 formatted annotation files.

# Software modules
AHGraR was designed in a server/client structure but can also be run as a standalone tool on a local PC. AHGraR is composed of three modules: 
* The server module (AHGraR-Server): Reads assembly data and calculates homology and synteny
* The admin module (AHGraR-Admin): Create and manage tasks on the server
* The web visualization (AHGraR-Web): Graph representation of homology data, contig structures and gene synteny
The modules communicate via ports, either on the same PC or in a network:


![AHGraR modules and communication ports](https://github.com/OliverS87/AHGraR/blob/master/Figures/AHGraR_modules.jpg)


# Installation
AHGraR was developed and tested on a Linux environment but should also run on other systems.
## Third-party software
AHGraR requires Python >= 3.5.1 and the following Python modules:
* [https://pypi.python.org/pypi/neo4j-driver neo4j-driver] >= 1.0.2
* [https://docs.python.org/3.5/library/socketserver.html socketserver]
* [https://pythonhosted.org/gffutils/installation.html gffutils]
Ensure that Python is installed on all computers hosting a module of AhGraR.
Additionally, AHGraR requires MCL, Neo4j and Blast+ to be installed on the computer that hosts the server module.
The MCL sources can be downloaded [https://micans.org/mcl/src/mcl-latest.tar.gz here]. Follow the compile instructions. The install target prefix can be changed.  Blast+ can be downloaded [ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ here]. Unpack the file. The Neo4j community edition can be downloaded [https://neo4j.com/download/community-edition/ here]. Unpack the file.

## AHGraR modules
Download all five AHGraR_* folders. The AHGraR-Web module is currently split into two folders: AHGraR_Gateway and AHGraR_knet_web. AHGraR_Docs contains a configuration file which needs to be edited first.

## AHGraR config
Paths to executables, IPs, ports etc. are set here. After editing, this file needs to be copied into the three folders AHGraR_admin, AHGraR_Gateway and AHGraR_Server. mcxload_path and mcl_path are the paths to the mcl binaries mcxload and mcl found in the bin folder. neo4j_path points to the folder created after extracting the compressed neo4j download. blast+_path points to the bin folder in the extracted blast+ download.
