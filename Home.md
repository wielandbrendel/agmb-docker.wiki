Welcome to the agmb-docker wiki!

### Build Triggers

Currently we trigger a build of ldap-xserver on Docker Hub for each commit as well as on each Sunday and Wednesday at 12am (cronjob on Turing). The build of each image automatically triggers a build of all its children.