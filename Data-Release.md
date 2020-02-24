# Introduction

The Data Release web page on staging site allows the project team members to upload lemmatised keyword in context (kwic) from Lemming and deploy the various converted TEI files to the public site (also called live site).

https://tvof2-stg.kdl.kcl.ac.uk/data_release

![Data Release web page](https://github.com/kingsdigitallab/tvof-django/raw/develop/doc/img/data_release.png)

The page shows the status of the files on the staging site (left hand side) and the live web site (right hand side).

# Data workflow overview

## TEI files

The TVOF editorial team regularly edits the following TEI documents using Oxygen on their personal computers:
1. TEI files of the BNF, fr 20125
2. TEI files of the BL, Royal 20 D I
3. Select Bibliography
4. Alignment files that matched paragraph numbers among various manuscripts

Those documents are continuously synchronised to Dropbox. Most of the dynamic content of the websites derive directly from those files.

An automated **Conversion** program (also called task or job) runs every two hours on the staging site to download the files from Dropbox then aggregate and convert to HTML so they can be rendered in the [Text Viewer](https://tvof2-stg.kdl.kcl.ac.uk/textviewer/?p1=Fr20125/semi-diplomatic/section/1), the [Alignment visualisations](https://tvof2-stg.kdl.kcl.ac.uk/histoire-ancienne/alignment) and the [Bibliography page](https://tvof2-stg.kdl.kcl.ac.uk/k/bibliography/).

The 'TEI files' section in the left column shows information about the Conversion task and all the converted files. For each file it gives you the date at which the originals were fetched from Dropbox and then converted. 

The Conversion task takes less than 10 minutes to complete. When it is running it will be highlighted on screen. If you move your mouse over 'Conversion', the date and time it last run appears in a tooltip. If you click the status message next to Conversion it will open a new page showing the log of the internal processing steps carried out by the task. This is particularly useful in case of error.

## Search Index

We now look at the bottom section on the left column.

The [Search page](https://tvof2-stg.kdl.kcl.ac.uk/search/?) is based on three files that you have to manually upload to the staging site as a ZIP document in order to refresh its content. 

The three files are listed in that section:
* kwic-out.xml: this is the XML file exported from lemmatiser software (Lemming);
* fr-tokenised.xml: a file that you have manually generated using the tokenisation scripts from the TEI files of your Fr edition;
* royal-tokenised.xml: a file that you have manually generated using the tokenisation scripts from the TEI files of your Royal edition;

To prepare the zip file: copy the three files in an empty folder on your computer. Select the three files and zip them together. Make sure you don't zip the folder itself, just the three files.

Once you have uploaded the zip file, the **Indexing** task/job will automatically begin. It also takes less than 10 minutes. At the end you should be able to check the results immediately on the search page. 

### Where do fr-tokenised.xml and royal-tokenised.xml come from?

You can generate them from the TEI files of the edition using the conversion and tokenisation scripts KDL has shared with you in Dropbox. You need python 2 on your computer to run them. Please let us know if you need help. 

The [scripts are also available on github](https://github.com/kingsdigitallab/tvof-kiln/tree/develop/preprocess/prepare). The one that creates everything for you is called doall.py.

**It is important** that the two tokenised files were generated at the same time as you've created the kwic-in file that you imported into Lemming. Otherwise the tokenised files may contain para, seg and word numbers that don't match those found on the kwic-out file exported from XML and the information on the search page will be either incomplete or point to the wrong place.

