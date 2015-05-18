Data should be downloaded into the `/group/fps/data` repository and should be placed into the appropriate organism directory (i.e. `grape` or `pistachio`). Data stored in these directories should be unmodified raw data. Temporary data files should not be stored here. In order to download data, we will use the program `wget`. This is a simple program that can automatically download all files in a directory. It can be used in the following way:

First, go to the directory you want to download the data to:

`$ cd /group/fps/data/grape`

Then, use wget to download your data:

`$ wget ftp://ftp.adrive.com/sequencing_data/Maher_Al_Rwahnih_20141028/* --user=<insert username/email address> --password=<insert password>`

This will download all files in the `Maher_Al_Rwahnih_20141028` folder on adrive to the current directory. 

---

Another option is to use WinSCP. In order to do this, we need to convert the private key into Windows format and tell WinSCP to use it. 

First you need to find your key (located in `./ssh/<key>` usually) and send it to the Windows computer. 

Then, open puttygen (download if you don't have it) and load your key. Puttygen will convert it and you can save the private key. Now, open WinSCP and log in with your farm username and private key file. 

Once it connects, you will see two panes. On the left is your local computer and on the right is farm. Navigate to `/group/mahergrp/data` and you can drag and drop your data into the folders you want. You can also use this to transfer files from farm onto your local computer. This is useful for transferring results.