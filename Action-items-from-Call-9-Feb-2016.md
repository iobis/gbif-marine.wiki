**Present**: EurOBIS, OBIS-USA, OBIS-Canada, OBIS-OTN, OBIS-Australia, Antarctic OBIS, Arctic OBIS, Caribbean OBIS, SEAOBIS, S-W Pacific-OBIS, MedOBIS, FishBase-OBIS.
**Absent**: OPI-OBIS, ArCOD, MicrOBIS, ArOBIS, ESP-OBIS, BrOBIS, AfrOBIS, OBIS Senegal, BlackSea OBIS, OBIS China, OBIS Japan, OBIS Korea, PEGO-OBIS  


# OBIS to GBIF

There is agreement on the [8 steps](https://github.com/iobis/gbif-marine/wiki/How-to-serve-your-datasets-from-your-OBIS-node-to-GBIF).

However, it is not clear in what capacity OBIS nodes should register at GBIF. 

**ACTION**: 

1. OBIS nodes to describe their preferred registration with GBIF in [issue 5](https://github.com/iobis/gbif-marine/issues/5) as follows:

The OBIS node prefers to register as a new GBIF Publisher in the following way:

1. as its institution name (please include your OBIS node role in the description)
1. as its institution name (OBIS Node Acronym) (please include your OBIS node role in the description)
1. as OBIS node name (OBIS Node Acronym)

The OBIS node prefers to register its IPT Installation in the following way:

1. as OBIS node IPT
1. as institution IPT
1. Other (e.g. programme)

IPT hosted by:

1. iOBIS Project Office
1. own institution
1. OBIS node

Look at those 2 examples:

- [Canadensys](http://www.gbif.org/installation/7c519b4c-1100-4f39-a95a-9b679b4542e4): the data set providers are the GBIF publishers and the IPT installation is Canadensys hosted by the University of Montreal. 
- [OBIS Canada](http://www.gbif.org/installation/5ff1c992-5c84-40aa-bd9a-c1743a870c32):  Canadian OBIS is the publisher and the IPT installation is OBIS Canada hosted by Canadian OBIS.


# GBIF to OBIS

**ACTION**

1. ask write access to the following spreadsheet listing marine datasets in GBIF: https://docs.google.com/spreadsheets/d/1Bp0rqGKtwyOV-fbGvMia0ufjQwPdnt7O0L-rjfzHfn4/edit?usp=sharing
1. identify which datasets are already on OBIS (add the resource_ID to column B)
1. check the datasets that belong to your country/region
1. add comments : e.g. indicate priority (high, medium or low) to column C. Priority can be given to datasets on DiGIR, high number of marine records and high fraction of marine records
1. Pieter to develop a QC tool for OBIS nodes to inspect the quality of a GBIF marine dataset.
1. do not change the metadata when datasets are copied to your IPT
1. datasets taken from GBIF providers should not be registered again with GBIF (to avoid duplication at GBIF). 
1. make sure the data providers are aware that data are also served to OBIS
1. It is suggested that if GBIF publishers have IPT and hold marine datasets, that, provided they have the documentation, could apply the OBIS standards and best practices, and become an OBIS node (examples are Canadensys, Australian Antarctic Data Centre…) and be harvested directly by iOBIS. It would _not_ make sense to transfer high quality datasets from IPTs to OBIS node IPTs, especially when those datasets are regularly updated.

**ACTION**

1. Ward will enquire again with GBIF how they will deal with potential duplicate datasets. See [issue 9](https://github.com/iobis/gbif-marine/issues/9)