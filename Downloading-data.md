Data should be downloaded into the `/group/fps/data` repository and should be placed into the appropriate organism directory (i.e. `grape` or `pistachio`). Data stored in these directories should be unmodified raw data. Temporary data files should not be stored here. In order to download data, we will use the program `wget`. This is a simple program that can automatically download all files in a directory. It can be used in the following way:

First, go to the directory you want to download the data to:

`$ cd /group/fps/data/grape`

Then, use wget to download your data:

`$ wget ftp://ftp.adrive.com/sequencing_data/Maher_Al_Rwahnih_20141028/* --user=<insert username/email address> --password=<insert password>`

This will download all files in the `Maher_Al_Rwahnih_20141028` folder on adrive to the current directory. 