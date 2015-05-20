In order to parse blast results there is a script called `parse_blast_xml.py`. This script takes two arguments:

1. the blast xml file
2. the contigs that generated the blast file.

The result of this script is a 5 column file with the following information:

    [contig name]    [blast result]    [e-value]    [length]    [contig sequence]

The file does not have a header. There is another script called `strict_summary.py` which further condenses the information with a very strict e-value cutoff (10E-20) and limits the hits to 3 per contig. 