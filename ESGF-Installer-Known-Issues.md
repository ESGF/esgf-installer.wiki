## Installer Known Issues

This is a list of know issues that might be encountered after an ESGF 1.7.0 installation or upgrade:

**LAS is not available**

https://my_compute_node.xxx.xxx/las is not available.
While the node is running, try to remove las webapp directory /usr/local/tomcat/webapps/las/ so /usr/local/tomcat/webapps/las.war gets redeployed.

**Wrong tds.properties**

Check that 'tds.content.root.path' variable in /usr/local/tomcat/webapps/thredds/WEB-INF/classes/thredds/server/tds.properties is equal to '/esg/content'

**Wrong tomcat server.xml**

Check that 'keyAlias' variable in /usr/local/tomcat/conf/server.xml is still accurate

**ESGF 1.7.2 can't find tomcat-7.0.55**

Version 1.7.2 of the esg-node install script looks to download tomcat-7.0.55 from http://www.us.apache.org. However, only the latest version is stored there (currently 7.0.56). Need to edit the install script to download from the archive server instead:

   sed -i 's/www.us.apache.org/archive.apache.org/' esg-node

---

Also, check out the FAQ:
https://github.com/ESGF/esgf.github.io/wiki/ESGFNode|FAQ