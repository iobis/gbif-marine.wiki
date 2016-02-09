Welcome to the gbif-marine wiki!


## How to serve your datasets from your OBIS node to GBIF
Follow these steps:

1. make a backup of all files
2. reinstall your IPT from test-mode to production mode (see http://lists.gbif.org/pipermail/ipt/2013-February/000514.html)
3. Register your OBIS node at GBIF. This can be either the full OBIS node name, or your institution name and the OBIS node acronym. Indicate OBIS as endorsing institution. Go to this link http://www.gbif.org/publishing-data/how-to-publish#/intro.
4. GBIF will only harvest datasets that are linked to a registered organization (Publisher) on your IPT. This can be either your OBIS node, or the data providing organization (e.g. http://data.canadensys.net/ipt/). In the latter case those organizations need to be registered (step 3).
5. add your node datasets that are not yet on your IPT (see list at: http://dev.iobis.org/license/) from iOBIS to your IPT by connecting to the OBIS PostgreSQL db. (@Pieter, video demo to add)
6. make sure the dataset licenses are up-to-date (check http://dev.iobis.org/license/)
7. make sure the data providers are aware and agree that their datasets are also harvested and served by GBIF.