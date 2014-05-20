### ESGF components build procedure: (esgf-node-manager as an example)

     git clone https://github.com/ESGF/esgf-node-manager.git
     cd esgf-node-manager
     git branch --set-upstream devel origin/devel
     git checkout (devel|master|...)
     ant pull
     ant make_dist
     ls dist/

Remember the build order:

 * esgf-node-manager
 * esgf-security
 * esg-orp
 * esgf-idp
 * esg-search
 * esgf-web-fe
 * esgf-dashboard
 * esgf-desktop 
