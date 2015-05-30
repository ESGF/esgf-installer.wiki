#### ESGF Full Uninstall

Remove the following:

/esg  
/etc/bash_completion.d/esg-node  
/etc/esg.env  
/etc/grid-security  
/etc/logrotate.d/esgf_tomcat  
/root/.esgcet  
/root/.globus  
/usr/local/ant  
/usr/local/apache-ant-*  
/usr/local/apache-tomcat*  
/usr/local/bin/add_checksums_to_map.sh  
/usr/local/bin/esg-access-logging-filter  
/usr/local/bin/esg-bootstrap  
/usr/local/bin/esg-cog  
/usr/local/bin/esg-dashboard  
/usr/local/bin/esg-desktop  
/usr/local/bin/esgf-crawl  
/usr/local/bin/esgf-optimize-index  
/usr/local/bin/esgf-policy-check  
/usr/local/bin/esgf-sh  
/usr/local/bin/esgf-spotcheck  
/usr/local/bin/esg-functions  
/usr/local/bin/esgf-user-migrate  
/usr/local/bin/esg-globus  
/usr/local/bin/esg-idp  
/usr/local/bin/esg-init  
/usr/local/bin/esg-installarg  
/usr/local/bin/esg-node  
/usr/local/bin/esg-node-manager  
/usr/local/bin/esg-orp  
/usr/local/bin/esg-product-server  
/usr/local/bin/esg-search  
/usr/local/bin/esg-security  
/usr/local/bin/esg-security-las-ip-filter  
/usr/local/bin/esg-security-token-filters  
/usr/local/bin/esg-security-tokenless-filters  
/usr/local/bin/esg-web-fe  
/usr/local/cdat  
/usr/local/cmake  
/usr/local/cog  
/usr/local/curl  
/usr/local/esgf-dashboard-ip  
/usr/local/esgf-solr-*  
/usr/local/ferret  
/usr/local/ferret_data  
/usr/local/geoip  
/usr/local/git  
/usr/local/globus  
/usr/local/gsoap  
/usr/local/java  
/usr/local/jdk*  
/usr/local/las-esg*  
/usr/local/openssl  
/usr/local/pgsql  
/usr/local/src/esgf  
/usr/local/tomcat  
/usr/local/uvcdat  
/tmp/esg-saml-test-file.xml  

If you did not set these up, prior to or post-install, you may want to remove the following:  
/root/.gitconfig  
/root/.python-eggs/  

Also, consider removing the following accounts: postgress, tomcat, globus  
from /etc/[passwd|shadow|group]  

Check out the uninstaller script (esg-purge.sh), which is part of the esgf-installer [here](https://github.com/ESGF/esgf-installer).  