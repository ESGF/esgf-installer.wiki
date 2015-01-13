### Jenkins Server

A jenkins server dedicated to ESGF build is available at

http://esgf-build.ipsl.upmc.fr/jenkins

### Binaries

Built binairies are available at 

http://esgf-build.ipsl.upmc.fr/builds

### Pipelines

esgf-build.ipsl.upmc.fr jenkins server defines 2 pipelines:

##### Devel Pipeline

Builds ESGF projects from github devel branches automatically twice a day as well as every time someone pushes a new commit or tag to any ESGF github repository using github webhooks.

http://esgf-build.ipsl.upmc.fr/jenkins/view/ESGF_devel/

##### Master Pipeline

Builds ESGF projects from github master branches only on demand.

http://esgf-build.ipsl.upmc.fr/jenkins/view/ESGF_master/