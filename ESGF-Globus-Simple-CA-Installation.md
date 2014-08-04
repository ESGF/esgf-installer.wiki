**Execute**

     /usr/local/globus/setup/globus/setup-simple-ca

**CSR Creation (for esgf-node.ipsl.fr CA as an example)**

     cd /etc/grid-security/workdir
     openssl req -new -subj /O=Grid/OU=GlobusTest/OU=simpleCA-esgf-node.ipsl.fr/CN=my_node.my_institute.my_country -multivalue-rdn -key hostkey.pem -out my_node.my_institute.my_country.csr
