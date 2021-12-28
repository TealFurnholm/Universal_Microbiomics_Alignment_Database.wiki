# Welcome to U.M.R.A.D - the Universal Multi-omics Reference and Alignment Database
#### This pipeline compiles all Taxonomy, all Enzymes, all Biological Compounds and all Proteins, integrating them as a comprehensive reference for linking and analyzing the various meta-'omics. UMRAD, in unifying as much publicly available scientific knowledge, was designed to apply to both host-associated and environmental samples without caveat.

Be sure to complete these first 3 steps before proceeding:
    <br>1. Universal Taxonomy Database: [found here](https://github.com/TealFurnholm/Universal-Taxonomy-Database)
    <br>2. Universal Compounds Database: [found here](https://github.com/TealFurnholm/Universal_Biological_Compounds_Database)
    <br>3. Universal Reactions Database: [found here](https://github.com/TealFurnholm/Universal_Biological_Reactions_Database)

Once you finish this last UMRAD step - Step 4: Universal Multi-omics Reference and Alignment Database, you can align your proteomics, metatranscriptomics, or (meta-)genes/proteins using [Diamond](https://github.com/bbuchfink/diamond).

# STEP 1. Download UniProt
The UniProt-UniRef databases are quite nice as a base. Unfortunately they do not directly link to reactions, compounds, and pathways in a helpful way. All proteins can be linked with both their compounds and reactions using their Kegg genes, Rhea IDs, and BioCyc monomer IDs. They also fail to distribute functional ids, which we will do using their UniRef90 protein clusters.
```
wget -O uniprot-all.tab.gz 'https://www.uniprot.org/uniprot/?query=*&format=tab&force=true&columns=id,protein%20names,length,lineage-id,lineage(GENUS),lineage(SPECIES),organism,feature(SIGNAL),feature(TRANSMEMBRANE),database(TCDB),database(eggNOG),database(Pfam),database(TIGRFAMs),go-id,database(InterPro),ec,database(BioCyc),feature(DNA%20BINDING),feature(METAL%20BINDING),comment(SUBCELLULAR%20LOCATION),database(KEGG),rhea-id&compress=yes'
```
### If for some reason the above link has problems:
Go to UniProt, do an empty search, select edit columns, search/select the following IN THIS ORDER!:
 -  Entry
 -  Protein names
 -  Length    
 -  Taxonomic lineage IDs
 -  Taxonomic lineage (GENUS)    
 -  Taxonomic lineage (SPECIES)
 -  Organism
 -  Signal peptide
 -  Transmembrane
 -  TCDB
 -  eggNOG
 -  Pfam
 -  TIGRFAMs
 -  Gene ontology IDs
 -  InterPro
 -  EC number
 -  BioCyc
 -  DNA binding
 -  Metal binding
 -  Subcellular location [CC]
 -  KEGG
 -  Rhea ID
<p></p>
Now save, check box to select all proteins, hit download, change to tab delimited, compressed, and download (be patient!). Move the file to the folder with the rest of your Universal Reference database files.

# STEP 2. GET SLOW DOWNLOADS
As said, these are sloooooow, so probably want to open several shells and download them separately.
 - Download UniRef proteins
 - Download UniProt ID mapping
 - Extract UniProt-UniRef ID mapping 
 - Get TCDB substrates
```
wget -N https://ftp.uniprot.org/pub/databases/uniprot/uniref/uniref100/uniref100.fasta.gz;
wget -N https://ftp.uniprot.org/pub/databases/uniprot/current_release/uniparc/uniparc_all.xml.gz
wget -N https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/idmapping.dat.gz;
zcat idmapping.dat.gz | grep -P "(UniRef100|UniRef90)" | gzip > uniprot_to_uniref.txt.gz;
wget -N https://www.tcdb.org/cgi-bin/substrates/getSubstrates.py;
```

# STEP 3. Annotate TCDB proteins.
Currently there are only 475,311 annotated TCDB out of 275M+ proteins in the UR100. This process aligns the UNIREF100 proteins to the TCDB proteins (Oct-2021: 46,779,923 aligned transporters = much better!). I did a bunch of spot testing, and it seems that a %ID of >60% and coverage of >50% will get you near the correct transporter classification, though technically even a single residue change could change the function of a protein ... so ::shrugs:: use/specify as you will. Since we are using TCDB for more than just identification of the protein, I'm going to be a bit more strict. If you find this is too low, just change the the % in the script under the section "input the matches".<br>
```
wget -N https://ftp.uniprot.org/pub/databases/uniprot/uniref/uniref100/uniref100.fasta.gz
wget -O tcdb.faa http://www.tcdb.org/public/tcdb
~/diamond makedb --in tcdb.faa -d tcdb
~/diamond blastp -d tcdb.dmnd -q uniref100.fasta.gz -o UR100vsTCDB.m8 --query-cover 50 --top 0.5 --threads 20 --strand both -f 6 qseqid qlen sseqid slen qstart qend sstart send evalue pident mismatch qcovhsp scovhsp;
```

# STEP 4. START CURATING UNIPROT ENTRIES
Download the script from [here](https://github.com/TealFurnholm/Universal_Microbiomics_Alignment_Database/blob/main/CurateUniProt.pl)
```
perl CurateUniProt.pl
```
1. Check all files downloaded
2. Load UniRef, UniProt, and TCDB protein data
3. Load UMRAD Taxonomy, Compounds, and Enzymes
4. Loop through the uniprot-all.tab.gz proteins
    * retrieves protein length, uniref100 and uniref90 IDs 
    * fixes all common function annotations, filling in the TCDB
    * gets/fixes all the kegg, rhea, and biocyc reactions and left/right compounds
    * fix/compress names and add any spurious %AA annotation
    * creates 4 function combos for filling in missing annotations later

### Output
The script outputs a gzipped file: UNIPROT_INFO_[Month]_[Year].txt.gz.
* UniProtID
* Protein_Name
* Length
* UniRef100
* UniRef90
* TaxonId
* Lineage
* Signal_Peptide
* TMS
* DNA
* Metal
* TCDB_transporter
* Location
* COG
* Pfam
* Tigr
* Gene_Ontology
* InterPro
* ECs
* Kegg_reaction
* Rhea_reaction
* Biocyc_reaction
* Reactant_Compounds
* Product_Compounds
* Transported_Compounds


# STEP 5. Annotate UniRef
Download the script from [here](https://github.com/TealFurnholm/Universal_Microbiomics_Alignment_Database/blob/main/CurateUniRef.pl)
```
perl CurateUniRef.pl
```
1. Check input files
2. Load inputs
* load tcdb substrates
* load uniref tcdb alignments
* load function combos
* load taxonomy
* load function names
* load prot-len uniref ids
3. load curated uniprot
- get upid, ur100, ur90, and prot domains for centroid prots
- separate tcdb aligned vs uniprot derived, fetch any tcdb cpds
- get function combos
- add missing funcs using combos
- clean up func annotations - dedup and nsort
- print out final uniprot
4. load uniparc
- get uniref100 and uniref90 from PID
- get tids, pids, tigr, pfam, interpro, prot name
- assign to ur100
5. loop through ur90-ur100
- sum func/cpd info for ur90 using ur100
- get best ur100 info from uniprot annots
- or fill in missing info from ur90 annots
- compile annotations, dedup and sort
- fill in missing names with function names
- deref ur90
6. loop through remaining un100 prots
- get pids tids ..etc
- compile best function annnotations
- get good name
- add any aligned tcdb
- sort and dedup annotations


