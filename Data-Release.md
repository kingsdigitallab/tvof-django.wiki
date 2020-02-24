# Introduction

The Data Release web page on staging site allows the project team members to upload lemmatised keyword in context (kwic) from Lemming and deploy the various converted TEI files to the public site (also called live site).

https://tvof2-stg.kdl.kcl.ac.uk/data_release

![Data Release web page](https://github.com/kingsdigitallab/tvof-django/raw/develop/doc/img/data_release.png)

The page shows the status of the files on the staging site (left hand side) and the live web site (right hand side).

# Data workflow overview

The TVOF editorial team regularly edits the following TEI documents using Oxygen on their personal computers:
1. TEI files of the BNF, fr 20125
2. TEI files of the BL, Royal 20 D I
3. Select Bibliography
4. Alignment files that matched paragraph numbers among various manuscripts

Those documents are continuously synchronised on Dropbox. Most of the dynamic content of the websites derive directly from those files.

An automated **Conversion** program (also called task or job) runs every two hours on the staging site to download the files from Dropbox then aggregate and convert to HTML so they can be rendered in the [Text Viewer](https://tvof2-stg.kdl.kcl.ac.uk/textviewer/?p1=Fr20125/semi-diplomatic/section/1), the [Alignment visualisations](https://tvof2-stg.kdl.kcl.ac.uk/histoire-ancienne/alignment) and the [Bibliography page](https://tvof2-stg.kdl.kcl.ac.uk/k/bibliography/).



