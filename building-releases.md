Once a github release has been published, it should be pushed to the release repo server. In terminal do:

```bash
ssh workflow@dampevm3.unige.ch "bash ~/makeRelease.sh v2r1p8"
```

and check here for the release to pop up: https://dampevm3.unige.ch/dmpworkflow/releases/

this version is always build from trunk: https://dampevm3.unige.ch/dmpworkflow/releases/DmpWorkflow.devel.tar.gz

proceed to install new version in client/servers using the update.sh script in each machine.