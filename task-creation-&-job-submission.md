### !Before we get started!
This page details DAMPE-specific job creation & submission. Please proceed with caution if using these examples for your deployment. 

## Intro.
Please see the README.md in the repository and follow the instructions to setup your server/client. At this point we are discussing the use of the scripts / API

### Jargon
In this document we refer to a "TASK" as an abstract object that defines the general characteristics of a specific computing setup which is repeated many times. A "TASK-INSTANCE" on the other hand holds the information about a specific "JOB" that is being deployed on an HPC cluster. 

### A simple task
Currently, TASKS are expected to be described in XML markup, since it remains structured, but its <![CDATA[]]> blocks allow putting in the instructions as if you were writing a shell script. Each task contains MetaData, InputFiles, OutputFiles and the actual JobWrapper. Finally, a Comment may be provided. As example, consider the request of simulating Helium ions with DAMPE within an energy range of 10 to 100 TeV. This configuration is expected to run at CNAF which is one of the farms DAMPE has been granted computing resources. In the XML-configuration file, of this "TASK", we define the general procedure (here the 'pipelining' comes into play, as anything that is inside a JobWrapper is executed in sequence). The metadata of this task along with its procedure is stored inside a database (MongoDB), and kept there

```
<Jobs>
  <Job release="5-4-0" type="Simulation" name="allHe-v5r4p0_10TeV_100TeV" site="CNAF">
    <MetaData>
      <Var name="DAMPE_COMMON" value="/storage/gpfs_data/dampe/users/dampe_prod" var_type="string"/>
      <Var name="DAMPE_XROOTD" value="/storage/gpfs_data/dampe/data/" var_type="string"/>
      <Var name="NEVENTS" value="200" var_type="int"/>
      <Var name="DAMPE_LOGLEVEL" value="ERROR" var_type="str"/>
      <Var name="BATCH_OVERRIDE_CPUTIME" value="30:00" var_type="str"/>
      <Var name="BATCH_OVERRIDE_MEMORY" value="3145728" var_type="str"/>
    </MetaData>
    <InputFiles>
      <File source="${DAMPE_COMMON}/config/source_lib/type11/ions/allHe_10TeV_100TeV.mac" target="G4macro.mac"/>
    </InputFiles>
    <OutputFiles>
      <File source="mc.root"   target="${DAMPE_XROOTD}/simu/${DWF_TASKNAME}/${DWF_TASKNAME}.noOrb.${DWF_SIXDIGIT}.mc.root" file_type="root" />
    </OutputFiles>
    <Comment>10 TeV - 100 TeV He run w/ 1.0m vertex radius, final target: 20M </Comment>
    <JobWrapper executable="/bin/bash"><![CDATA[
#!/bin/bash
trap gotEXIT EXIT
gotEXIT(){
 echo "done with everything, here we would do cleanups."
}

input_file=G4macro.mac
simu_file=mc.root

echo "DAMPE LOGLEVEL: ${DAMPE_LOGLEVEL}"

dampe-cli-update-job-status --t_id=${DWF_JOB_ID} --inst_id=${DWF_INSTANCE_ID} --major_status=Running --minor_status="Started Simulation"
python $DMPSWSYS/share/TestRelease/JobOption_Simulation_Prod.py ${input_file} ${simu_file} ${NEVENTS}
RC=$?
echo "$(date): completed simulation stage with RC=${RC}"

echo "total exit code: ${RC}"

exit ${RC}

]]>
    </JobWrapper>
    </Job>
</Jobs>
```


