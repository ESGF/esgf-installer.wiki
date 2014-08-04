**Execute**

     /usr/local/globus/setup/globus/setup-simple-ca

**Define a unique subject (ex: x: CN=Globus Simple CA, OU=simpleCA-esgf-node.ipsl.fr, OU=GlobusTest, O=Grid)**

     The unique subject name for this CA is:
     cn=Globus Simple CA, ou=impleCA-esgf-node.ipsl.fr, ou=GlobusTest, o=Grid

     Do you want to keep this as the CA subject (y/n) [y]:

**Define email address**

      Enter the email of the CA (this is the email where certificate requests will be sent to be
      signed by the CA): admin@my_org.my_domain.

**Define CA expiration**

     The CA certificate has an expiration date. Keep in mind that once the CA certificate has expired,
     all the certificates signed by that CA become invalid.  A CA should regenerate the CA certificate
     and start re-issuing ca-setup packages before the actual CA certificate expires.  This can be
     done by re-running this setup script.  Enter the number of DAYS the CA certificate should last
     before it expires.[default: 5 years (1825 days)]:
