When calling external programs, for example:

- EMBOSS needle (global pairwise alignments)
- EMBOSS pepstats (amino acid sequence statistics)
- DSSP
- MSMS
- PROCHECK, PSQS
- etc.

The standard behavior is to:

1. Provide a Python wrapper for the program to run on either:

    1. The original file for input (ie. .pdb file, .fasta file)
    2. Raw input of the data (ie. sequence string)

Separate functions will be provided for different input types to reduce confusion (ie. "run_alignment_on_files", "run_alignment_on_str").

2. Provide options to:

    1. Write to an output file with a customized name (outfile). If not specified, write to a default file name.
    2. Write to a specified output directory (outdir). If not specified, write to the current directory.
    3. Force rerun of the program if outfile exists. Default should always be False.