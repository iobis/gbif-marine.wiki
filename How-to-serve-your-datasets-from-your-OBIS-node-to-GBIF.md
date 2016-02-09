## How to serve your datasets from your OBIS node to GBIF

Follow these steps:

1. make a backup of all files
2. reinstall your IPT from test-mode to production mode (see http://lists.gbif.org/pipermail/ipt/2013-February/000514.html)
3. Register your OBIS node at GBIF. You need to register the node organization as a "Publisher" and your IPT as an "Installation". The publisher name can be either the full OBIS node name, or your institution name (including the OBIS node acronym). Indicate OBIS as endorsing institution. The IPT installation is preferably named after the OBIS node. Go to this link http://www.gbif.org/publishing-data/how-to-publish#/intro.
4. GBIF will only harvest datasets from your IPT when those datasetss are linked to a registered organization (Publisher) and when the dataset is registered with GBIF. The publisher can be either your OBIS node, or the data providing organization (e.g. http://data.canadensys.net/ipt/). In the latter case those organizations need to be registered (step 3) (see [issue 7](https://github.com/iobis/gbif-marine/issues/7) with list of OBIS data providers that are registered publishers in GBIF)
5. add your node datasets that are not yet on your IPT (see list at: http://dev.iobis.org/license/) from iOBIS to your IPT by connecting to the OBIS PostgreSQL db. Go [here](Moving-datasets-from-iOBIS-to-node-IPT) for instructions. 
6. When you have transferred a dataset from iOBIS to your IPT, please inform the OBIS project office.
7. make sure the dataset licenses are up-to-date (check http://dev.iobis.org/license/)
8. make sure the data providers are aware and agree that their datasets are also harvested and served by GBIF.