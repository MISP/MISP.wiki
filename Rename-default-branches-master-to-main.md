Ref: https://www.hanselman.com/blog/EasilyRenameYourGitDefaultBranchFromMasterToMain.aspx

The following repositories are done:
* [x] https://github.com/MISP/PyMISPObjectTemplates
* [x] https://github.com/MISP/PyMISPWarningLists
* [x] https://github.com/MISP/PyTaxonomies
* [x] https://github.com/MISP/PyMISPGalaxies
* [x] https://github.com/MISP/misp-opendata
* [x] https://github.com/MISP/cti-python-stix2
* [x] https://github.com/MISP/misp-decaying-models
* [x] https://github.com/MISP/misp-noticelist
* [x] https://github.com/MISP/misp-vagrant
* [x] https://github.com/MISP/misp-objects
* [x] https://github.com/MISP/misp-warninglists
* [x] https://github.com/MISP/misp-taxonomies
* [x] https://github.com/MISP/PyMISP
* [x] https://github.com/MISP/misp-galaxy
* [x] https://github.com/MISP/mail_to_misp
* [x] https://github.com/MISP/misp-training
* [x] https://github.com/MISP/threat-actor-intelligence-server

The procedure is following:

```bash 
git pull
git branch -m master main
git push -u origin main
```

And then change the default branch on github: Settings > branches > main

And if you want to delete the remote master branch:
```bash 
git push --delete origin master
```
