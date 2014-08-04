**Prerequisites**

     mkdir /etc/grid-security/workdir
     cp /esg/config/tomcat/hostkey.pem /etc/grid-security/workdir

**CSR Creation (for esgf-node.ipsl.fr CA as an example)**

     cd /etc/grid-security/workdir
     openssl req -new -subj /O=Grid/OU=GlobusTest/OU=simpleCA-esgf-node.ipsl.fr/CN=my_node.my_institute.my_country -multivalue-rdn -key hostkey.pem -out my_node.my_institute.my_country.csr
