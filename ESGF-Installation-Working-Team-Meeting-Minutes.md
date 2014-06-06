### 06/05/2014

Stephen, Luca, Matthew, Eric, Prashanth, Nicolas

- New Online storage system for artifacts and dist files in ESGF 1.7.1 (End of June):
  - It has been decided by the participants to install a new ESGF distrib  master repo hosting binaries as static files and as an RPM repo at IPSL. Have to send mail to the list for final GO.
  - IPSL is already an official mirror of most linux distribs
  - Repo will be started from what exist on rainbow
  - Repo will be cleaned using the list provided by Alan at last sprint in Hamburg
  - Mirrors at other sites will be set up in the future
  - STFC commits to be a mirror and will be working within the IWT to enable installation from closest mirror.
  - Rsync tools will be provided for mirroring
  - ESGF Installer will the be adapted to get binaries from the closest mirror

- Release Management Process has been clarified: Developers push and tag stable and releasable code into devel (https://github.com/ESGF/esgf-installer/wiki/ESGF-Release-Management-&-Installation-Process) 

- Prashanth will work on setting up tomcat behind apache
  -  1.8 to have Apache proxying connections to Tomcat. This is to allow for non java server side code as well as to enable transitioning to CoG
  - Prashanth to seek help from Luca's colleague in this regard

- LIU has a tool with fine-grained detail extraction and reporting capability for data download analysis, which also provides user details, for messaging purposes. This is currently LIU specific and is being made generic. Prashanth to work with Sandro to discuss integration with available GUI tools

- RPMization
  - Git will be the first component installed with a RPM in ESGF 1.8 (Nicolas) (https://github.com/ESGF/esgf-installer/issues/39)
  - Globus Installation will be done with a RPM in ESGF 1.9 (Eric)

- AccessLoggingFilter Issue
  - Downloads count are not always quite accurate - False Negatives; Some downloads are marked as failed because the file size is not equal to the transfer size
  - Some ESGF users perform partial downloads by specifying 'Range' in the header. This leads to HTTP response code 206 (success) but is marked failed by the AccessLoggingFilter because the file size is greater than the transfer size of this piece of file!
  - A better way for the AccessLoggingFilter to set success or failure would be to use the HTTP reponse code 
  - Volunteers are welcome to try to fix this issue (https://github.com/ESGF/esgf-node-manager/issues/7)

### 05/15/2014

- New Online storage system for artifacts and dist files:
  - Need to check if repos bigger than 1GB can be handled by github (Nicolas)

- RPMization
  - Git will be the first component installed with a RPM in ESGF 1.8 (Nicolas) (Issue #39)
  - Globus Installation will be done with a RPM in ESGF 1.9 (Eric)

### 05/07/2014

- Announcement of 1.7: Nicolas to send out email to devel list

- Globus RPMS: EPEL has globus RPMS which may contain divergent commits. Eric to communicate with the EPEL maintainer to decide course of action.
There also exists ESGF-specific globus code to be RPMed.  Since we intend to heavily RPMize the ESGF setup, we need to decide on how/where to host an ESGF specific RPM repository. Stephen's inputs sought.

- To enable transition to CoG and allow for other non-java server side code, it's been decided to create a new 'feature branch' for ESGF components and have tomcat behind httpd/apache. Prashanth to work on this with inputs from Luca.

- Test installations: On setting up a test machine, it is advised to peer it with itself, to have a self-contained setup which does not interfere with production environment. If testing federation features is desired, peering may be done with the test federation setup at IPSL.

- All developers encouraged to visit github tickets and tackle what they can.

- Prashanth to handle cutting of release 1.8. Will coordinate with Nicolas for binary-building particulars.

- Next meeting will be in a week, on Tuesday 13 May 2014 9 AM PDT, instead of after two weeks, as yesterday was a rescheduled meeting. 

### 04/17/2014

- ESGF1.7.0
    - UV-CDAT build failure fixed by Charles
    - Matthew and Jeff will test 1.7.0 installation at PCMDI
    - wget and curl calls  should use http and not https. Charles could not install from PCMDI.
    - Final version of 1.7.0 will be cut in master next week
    - Release Note and detailed installation procedure has to be written and given to admins
    - Post installation manual test procedure has to be translated from the IPSL wiki into english on github ESGF-installer wiki
    - Production nodes running ESGF 1.3 or 1.4 will try to upgrade, but they should be warned it might fail. (if yes -> again from scratch)
- ESGF1.7.1
    - Need to chose online storage system for dist files
    - Need to chose how many past versions of ESGF the installer can handle
    - Need to chose a release frequency: time based instead of feature based (proposed: every 3months is the minimum)
- ESGF 1.8.0
    - Upgrade slave solr to port 80
    - Need to add node OS version to node ESGF version. (Need to fix the node manager and then ask Sandro)
    - Globus RPM?
    - UV-CDAT RPM?
- ESGF TEST SUITE
    - Should implement a port testing function
    - Should implement federated search test, and server side tests (are files well deployed, publication test, ...)
    - Has to be moved to ESGF repo, has to use ticket system
- ESGF IWT
    - Will work with github Milestones (1.7.1 and 1.8.0 have been created)
    - Tickets will be assigned to milestones and people
