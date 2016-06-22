## Installer Known Issues

This is a list of know issues that might be encountered after an ESGF 2.X installation or upgrade:

- For compute nodes: Issue with LAS in 2.3.8. LAS is broken after installation due to tomcat upgrade. The fix is the following:

{{{
     rm -Rf /usr/local/tomcat/content/las
     ln -s /esg/content/las /usr/local/tomcat/content/las
     esg-node restart
}}}
---

Also, check out the FAQ:
https://github.com/ESGF/esgf.github.io/wiki/ESGFNode|FAQ