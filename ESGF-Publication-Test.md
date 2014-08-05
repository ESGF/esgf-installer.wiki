**Prerequisites**

Define a test project in /esg/config/esgcet/esg.ini

     thredds_dataset_roots =
     esg_dataroot |  /esg/data
     test |  /esg/data/test 


Download test dataset

     mkdir /esg/data/test; cd /esg/data/test
     wget http://distrib-coffee.ipsl.jussieu.fr/pub/esgf/dist/externals/sftlf.nc