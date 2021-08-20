# `acheron predict`

## `acheron predict -m abx --path "data/genomes/"`
## `acheron predict -m abx --path "data/SRR12345.fasta"`

The Previous commands will predict antibiotic resistance to either a directory of fasta files or an individual fasta file. The results will be printed to stdout (i.e. to the terminal).

## `acheron predict -m abx --path "data/genomes/" -o "abx_predictions.csv"`

This command will save the results to a .csv file. 

Also supported is .xlsx, .tsv, and .df (pandas pickle). Simply name the file and Acheron will save it in that format. 
