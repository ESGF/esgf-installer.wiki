### ESGF 1.8 - Scheduled - Planned September 2014

#### esgf-node-manager

- Tomcat Behind Apache to enable transition to Cog
- Installation of git using a RPM

### ESGF 1.7.1 - Scheduled - Planned end of May 2014

#### esgf-installer

- New static files master storage system at IPSL and BADC
Installer now fecthes the distrib binaries from distrib-coffee.ipsl.jussieu.fr/pub/esgf/ (master) or dist.ceda.ac.uk/esgf (mirror)

#### esg-search

- Improving the ability to read static metadata from property files.
- Inserting new PublishingServiceClient.
- Working on HDF parsing.
- Adding "dataSize" attribute parsed from files.
- Avoidiong double entries for 'size'.

#### esgf-publisher-resources

- Allowing for more then one 'experiment_family' value.

#### esgf-web-fe

- Adding data.meteo.unican.es to the list of nodes

### ESGF 1.7.0 - Released May 7th 2014

#### esgf-installer

- Bugfixes
  - Tomcat pwd set to /esg/config/.esgf_pass if file exists
  - Ferret FTP urls updated
  - Complete lmxl setup during esgcet setup itself
  - Tomcat default webapps are useless and now well deleted after installation

- New Features
  - Installer scripts will be fetched from github

#### esgf-node-manager

- Bugfixes
  - MountedPathResolver sort fix. ESGF could not mount several thredds_dataset_roots

#### esgf-web-fe

- Bugfixes
  - Datsets published without tracking id or checksum can now be displayed
  - White spaces in user registration allowed
  - .-_ in user registration fields allowed
  - All wiki links updated
  - access types (WGET, Globus Online) are now well displayed on datacart when using "Add All Displayed to Datacart"


#### esg-search

- Bugfixes
  - Fixing bug in wget controller that prevents downloads when more than one endpoint is availbale

- New Features
  - Exorcise wget template of rainbow

#### esgf-artifacts

- New features
  - This is a new repository hosting ESGF artifacts used at build time

#### All components

- New Features
  - New ant targets for ESGF build and artifacts publication processes