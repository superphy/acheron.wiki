# `acheron download` 

## Antibiogram downloader:

Example:

```
acheron download antibiogram -db NCBI -db PATRIC --pathogen Salmonella --email "rylanj.steinkey@gmail.com" --path "data/PATRIC_and_NCBI_merged_abx.csv"
```

The above command will download the most recent Salmonella antibiogram data from the NCBI and PATRIC databases and return an appropriately merged DataFrame. 

If you would like to check when the antibiogram was last pulled (to know if you need to redownload it), you can use '--check_date'.

INPUT:

```
acheron download antibiogram -db NCBI -db PATRIC --pathogen Salmonella --email "rylanj.steinkey@gmail.com" --path "data/PATRIC_and_NCBI_merged_abx.csv" --check_date
```

OUT:

```
PATRIC AMR data last pulled on Tue Aug 18 11:46:16 2020

NCBI AMR data last pulled on Wed Aug 19 21:52:51 2020
```

If for example the NCBI database has been updated but the PATRIC database hasn't, and you would like to merge the local copy of the PATRIC AMR data with a new copy of the NCBI AMR data, you can pass use_local, for example:

```
acheron download antibiogram -db NCBI -db PATRIC --use_local PATRIC --pathogen Salmonella --email "rylanj.steinkey@gmail.com" --path "data/PATRIC_and_NCBI_merged_abx.csv"
```

## Genome Downloader:

Once you have downloaded antibiogram data, you can use that as a list of genomes that need to be downloaded.
Keep in mind that sequences need to be put into the `data/{given_name}/wgs/raw` directory.

Example:

```
acheron download genomes --pathogen Salmonella -db NCBI -db PATRIC --output data/rylans_genomes/wgs/raw
```

Whichever -db is passes first is which database sequences available through both will be downloaded from. In this example, 5488 sequences are downloaded from the NCBI and 908 are from the PATRIC database. If -db PATRIC were passed before -db NCBI, 5578 would have been downloaded from the PATRIC and 818 from the NCBI.