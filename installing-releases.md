to install a release (as client), follow the instructions on the github main page. On all currently enabled sites, we provide a 'update.sh' script which a) pulls the relevant release and b) pip-installs it. This may fail, see below
```python
ConfigParser.NoOptionError: No option 'hpcname' in section: 'site'
WARNING:root:Log service client was not initialized properly: No option 'hpcname' in section: 'site'
Traceback (most recent call last):
  File "/atlas/software/dampe/externals/virtualEnvs/DAMPE/bin/dampe-cli-configure", line 6, in <module>
    from DmpWorkflow.scripts.dampe_cli_configure import main
  File "/atlas/software/dampe/externals/virtualEnvs/DAMPE/lib/python2.7/site-packages/DmpWorkflow/scripts/dampe_cli_configure.py", line 10, in <module>
    from DmpWorkflow.utils.tools import safe_copy
  File "/atlas/software/dampe/externals/virtualEnvs/DAMPE/lib/python2.7/site-packages/DmpWorkflow/utils/tools.py", line 6, in <module>
    from DmpWorkflow.config.defaults import DAMPE_WORKFLOW_URL
  File "/atlas/software/dampe/externals/virtualEnvs/DAMPE/lib/python2.7/site-packages/DmpWorkflow/config/defaults.py", line 68, in <module>
    environ["BATCH_NAME"]  = cfg.get("site", "HPCname")
  File "/atlas/software/dampe/externals/python2.7/latest/build/lib/python2.7/ConfigParser.py", line 618, in get
    raise NoOptionError(option, section)
ConfigParser.NoOptionError: No option 'hpcname' in section: 'site'
```
This is due to dampe-cli-configure -f failing. Solution: copy the configuration file manually to the config directory, in this case to "/atlas/software/dampe/externals/virtualEnvs/DAMPE/lib/python2.7/site-packages/DmpWorkflow/config/settings.cfg"