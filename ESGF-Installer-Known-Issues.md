## Installer Known Issues

This is a list of know issues that might be encountered after an ESGF 1.7.0 installation or upgrade:

**LAS is not available**

https://my_compute_node.xxx.xxx/las is not available.
While the node is running, try to remove las webapp directory /usr/local/tomcat/webapps/las/ so /usr/local/tomcat/webapps/las.war gets redeployed.

**Wrong tds.content.root.path value in tds.properties**

Check that 'tds.content.root.path' variable in /usr/local/tomcat/webapps/thredds/WEB-INF/classes/thredds/server/tds.properties is equal to '/esg/content'

**Wrong tomcat server.xml **

Check that 'keyAlias' variable in /usr/local/tomcat/conf/server.xml is still accurate
