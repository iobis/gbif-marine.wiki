#OBIS to GBIF

There is agreement on the [7 steps](How to serve your datasets from your OBIS node to GBIF).

However, it is not clear in what capacity OBIS nodes should register at GBIF. 

**ACTION**: OBIS nodes to describe their preferred registration with GBIF in [issue 5](https://github.com/iobis/gbif-marine/issues/5) as follows:

The OBIS node prefers to register as a new GBIF Publisher in the following way:
1. * 1. as its institution name
2. * 2. as its institution name (OBIS Node Acronym)
3. * 3. as OBIS node name (OBIS Node Acronym)

The OBIS node prefers to register its IPT Installation in the following way:
* 1. as OBIS node IPT
* 2. as institution IPT
* 3. Other (e.g. programme)

IPT hosted by:
* 1. iOBIS Project Office
* 2. own institution
* 3. OBIS node

Look at those 2 examples:

- [Canadensys](http://www.gbif.org/installation/7c519b4c-1100-4f39-a95a-9b679b4542e4): the data set providers are the GBIF publishers and the IPT installation is Canadensys hosted by the University of Montreal. 
- [OBIS Canada](http://www.gbif.org/installation/5ff1c992-5c84-40aa-bd9a-c1743a870c32):  Canadian OBIS is the publisher and the IPT installation is OBIS Canada hosted by Canadian OBIS.


#GBIF to OBIS

**ACTION**
* ask write access to the following spreadsheet with marine datasets in GBIF: https://docs.google.com/spreadsheets/d/1Bp0rqGKtwyOV-fbGvMia0ufjQwPdnt7O0L-rjfzHfn4/edit?usp=sharing
* identify which datasets are already on OBIS (add the resource_ID to column B)
* check the datasets that belong to your country/region
* add comments : e.g. indicate priority (high, medium or low) to column C. Priority can be given to datasets on DiGIR, high number of marine records and high fraction of marine records
* Pieter to develop a QC tool for OBIS nodes to inspect the quality of a GBIF marine dataset.
* do not change the metadata when datasets are copied to your IPT
* datasets taken from GBIF providers should not be registered again with GBIF (to avoid duplication at GBIF). 
* make sure the data providers are aware that data are also served to OBIS
* It is suggested that if GBIF publishers have IPT and hold marine datasets, that, provided they have the documentation, could apply the OBIS standards and best practices, and become an OBIS node (examples are Canadensys, Australian Antarctic Data Centre…) and be harvested directly by iOBIS. It would _not_ make sense to transfer high quality datasets from IPTs to OBIS node IPTs, especially when those datasets are regularly updated.

**ACTION**
Ward will enquire again with GBIF how they will deal with potential duplicate datasets. See [issue 9](https://github.com/iobis/gbif-marine/issues/9)