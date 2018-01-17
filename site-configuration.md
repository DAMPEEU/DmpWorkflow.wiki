# Change of Externals
Example here points to Bari configuration. Goal: change e.g. Geant4 version in externals script.

* connect to ui03
* change to /lustre/dampe/workflow/config
* change value of ExternalsScript in bari-client.cfg
* source /lustrehome/dampeuser/workflow/scripts/setup.sh
* run dampe-cli-configure -f bari-client.cfg and copy if needed by hand
  "cp /lustre/dampe/workflow/config/bari-client.cfg /lustre/dampe/workflow/virtualEnvs/DAMPE/lib/python2.7/site-packages/DmpWorkflow/config/settings.cfg"