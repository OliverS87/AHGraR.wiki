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
* [neo4j-driver](https://pypi.python.org/pypi/neo4j-driver) >= 1.0.2
* [socketserver](https://docs.python.org/3.5/library/socketserver.html)
* [gffutils](https://pythonhosted.org/gffutils/installation.html)


Ensure that Python is installed on all computers hosting a module of AHGraR.
Additionally, AHGraR requires MCL, Neo4j and Blast+ to be installed on the computer that hosts the server module.
The MCL sources can be downloaded [https://micans.org/mcl/src/mcl-latest.tar.gz here]. Follow the compile instructions. The install target prefix can be changed.  Blast+ can be downloaded [ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ here]. Unpack the file. The Neo4j community edition can be downloaded [https://neo4j.com/download/community-edition/ here]. Unpack the file.

## AHGraR modules
Download all five AHGraR_* folders. The AHGraR-Web module is currently split into two folders: AHGraR_Gateway and AHGraR_knet_web. AHGraR_Docs contains a configuration file which needs to be edited first.

## AHGraR config
Paths to executables, IPs, ports etc. are set here. After editing, this file needs to be copied into the three folders AHGraR_admin, AHGraR_Gateway and AHGraR_Server. mcxload_path and mcl_path are the paths to the mcl binaries mcxload and mcl found in the bin folder. neo4j_path points to the folder created after extracting the compressed neo4j download. blast+_path points to the bin folder in the extracted blast+ download. The IP address of the computer hosting the server and the web module is set as server_ip and client_ip, respectively. The IP can be localhost if the module is hosted on the local computer. The server has two open ports, one for administrative tasks and one for querying the hosted data. These are set as server_admin_port and server_query_port, respectively. Connections to those ports can be restricted to localhost if desired. The server module requires two local ports for internal communications (main_db_http_port, main_db_bolt_port). By default, these ports cannot be accessed from remote. Data is hosted in projects and each server can host multiple projects. Each project requires one additional local port. A range of available ports is set as project_ports. The web service requires one port for internal communications (client_query_port).

Please ensure that local ports are not blocked by other processes. If AHGraR is run on remote computers, ensure that the firewall(s) allow access to and from the query and admin port. 

The final value, cpu_cores, sets the number of cpu cures that can be used on the server PC. 

Once you are finished editing the config file, locate a copy in each of the three folders AHGraR_admin, AHGraR_Gateway and AHGraR_Server. 

## Webserver configuration
http-port. By default, the webservice is hosted on port 80. If you want to change this, replace the 80 in AHGraR_knet_web/start_server.sh. Then, edit AHGraR_knet_web/javascript/ws-connection.js. In line 7, enter the information stored in AHGraR_config.txt as client_ip and client_query_port in this format:
`ws_conn = new WebSocket("ws://[client_ip]:[client_query_port]/");`

# Start-Up
Both the admin and the web module require the server module to be up and running. The server is started with this command:
`python3 AHGraR_Server.py`. The web module has a front- and a back-end. The back-end is started with this command: `python3 AHGraR_WebSocket.py` inside the AHGraR_Gateway folder. To start the front-end, switch into the AHGraR_knet_web folder. On Linux systems, the Bash script start_server.sh can be used to start hosting the web page. The universal command for this is `python3 -m http.server 80`. 

# Create the first project
## Preparation
Download genome data. For example, start with some E.coli data. Download the genome file and the GFF file for [IAI39](https://www.ncbi.nlm.nih.gov/genome/167?genome_assembly_id=299447), [K12](https://www.ncbi.nlm.nih.gov/genome/167?genome_assembly_id=161521) and [857C](https://www.ncbi.nlm.nih.gov/genome/167?genome_assembly_id=161524) from the NCBI ftp server. Unzip all files. Next, create a csv file listing the paths to all data files. The column format is:   `Species-name, subspecies-name,genome|annotation,full path to fasta or GFF file`. Example:

E.coli,IAI39,genome,/full/path/to/GCF_000026345.1_ASM2634v1_genomic.fna  
E.coli,IAI39,annotation,/full/path/to/GCF_000026345.1_ASM2634v1_genomic.gff  
E.coli,K12,genome,/full/path/to/GCF_000005845.2_ASM584v2_genomic.fna  
E.coli,K12,annotation,/full/path/to/GCF_000005845.2_ASM584v2_genomic.gff  
E.coli,857C,genome,/full/path/to/GCF_000183345.1_ASM18334v1_genomic.fna  
E.coli,857C,annotation,/full/path/to/GCF_000183345.1_ASM18334v1_genomic.gff  

Save the file and remember its path.

## Start AHGraR admin
Ensure that the server module is running. Then start the admin tool:  
`python 3 AHGraR_admin.py`.

![AHGraR Admin main menu](https://github.com/OliverS87/AHGraR/blob/master/Figures/admin_main.png)

First, press two to create a new project. Then, back in the main menu press three to get into the file menu. Select your project and then select batch import. Enter the full path to the CSV file created above. Next, the data needs to be parsed and homology relationships be calculated. In the main menu, press (4) to enter the build menu. Select your project by entering the numeric ID. Next, the annotation data stored in the GFF file needs to be parsed. A GFF file contains multiple layer of annotation data. Often, the GFF file annotates the genome, each chromosome, each contig, each gene and each coding region of a gene (plus other gene elements like 5' or 3' UTR). The GFF format allows for custom-defined properties so that automatic parsing can be tricky. The automatic mode offered by AHGraR works good for genome data retrieved from the NCBI server. There will be a preview of the parsing results printed onto the screen. If the results do not match your expectations you are free to enter a manual mode as many times as required. Once all parsing parameters are set, homology prediction starts. This process runs entirely on the server module. AHGraR admin (and web service) are not required to run during this time and may be exited. The progress of this task can be queried  from the main menu, entry (7). Depending on the size of the input data set and the number of CPU cores, this process can take multiple hours or even days.

# Web visualization
Enter the IP address of the computer hosting the web service. If the website is located on your local computer, enter localhost. If you changed the standard port 80, enter localhost:[port] instead. The top of the page looks like this:  
![AHGraR searchbar](https://github.com/OliverS87/AHGraR/blob/master/Figures/Searchbar.png)  
The first drop down menu lists all projects hosted on the server. Only one project can be selected at a time. The project data can then be searched for keywords. The names will be matched against gene and protein names and gene descriptions. The database can also be searched by entering a gene or protein sequence, returning all genes or proteins matching the query with an E-value above the cutoff. Search can be restricted onto  one genome assembly by selection in the middle drop down menu. Search can be further narrowed by selecting only one contig of that assembly.   
The search results will be displayed in a separate panel below the search bar:  
![AHGraR graph panel](https://github.com/OliverS87/AHGraR/blob/master/Figures/Vis%20and%20Legend.png)
Each oval represents one gene, each rhombus is a protein. The border of both are color-coded, with each color representing one assembly (legend at the bottom of the panel). Edges between the nodes are either: 
* Representing gene neighborhood (5' and 3' neighbor)
* Homology between genes or proteins (a color gradient green->red indicates sequence identity)
* A coding relation, each protein is coded by a gene


A short tooltip is shown when hovering above a gene or protein node. A group of homolog genes or proteins can be broken down into smaller groups. Vice versa, two groups of homolog proteins can be combined into a super-group. The "sensitivity" of homolog group formation can be switched via the dropdown menu. Depending on the setting, AHGraR tends to create larger or smaller groups of homologs.  
Nodes can be moved around freely on the visualization panel. It is also possible to hide all nodes and edges belonging to a specific assembly by toggling the legend buttons at the bottom. Each node offers upon right-click a context menu:
![Context menu for gene and protein nodes](https://github.com/OliverS87/AHGraR/blob/master/Figures/ctxt_gene_protein.png)


Show homologs will add all homologeous genes or proteins for this node to the representation. Show 5'/3' will add the two gene neighbors to the panel (if available). For each coding gene the protein can be shown and vice versa. Deleting a node will only remove it from the current visualization. It will not be removed from the database. In general, changes to the database are not possible via the web interface. After removing a node from the panel, it can be brought back via connected nodes.

Homology edges between genes have a small colored circle in their center. The color of this circle indicates the degree of gene order conservation between the two connected genes:
![Synteny score between homologous genes](https://github.com/OliverS87/AHGraR/blob/master/Figures/Vis_Graph3.png)


 A green circle represents full conservation. The color gradually changes towards yellow and red for homologous genes with less or non-conserved gene orders. This feature can be used to distinguish gene orthologs and paralogs.

# Shutdown
The admin application can be exited by pressing '0' in the main menu. The server module is shutdown by typing 'exit'. Shutdown may take a moment. The two services running on the web-service need to be stopped manually, i.e. pressing ctrl+c for Linux operating systems.
