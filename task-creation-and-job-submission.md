### !Before we get started!
This page details DAMPE-specific job creation & submission. Please proceed with caution if using these examples for your deployment. 

## Intro.
Please see the README.md in the repository and follow the instructions to setup your server/client. At this point we are discussing the use of the scripts / API

### Jargon.
In this document we refer to a "TASK" as an abstract object that defines the general characteristics of a specific computing setup which is repeated many times. A "TASK-INSTANCE" on the other hand holds the information about a specific "JOB" that is being deployed on an HPC cluster. 

### A simple task.
Currently, TASKS are expected to be described in XML markup, since it remains structured, but its <![CDATA[]]> blocks allow putting in the instructions as if you were writing a shell script. Each task contains MetaData, InputFiles, OutputFiles and the actual JobWrapper. Finally, a Comment may be provided. As example, consider the request of simulating Helium ions with DAMPE within an energy range of 10 to 100 TeV. This configuration is expected to run at CNAF which is one of the farms DAMPE has been granted computing resources. In the XML-configuration file, of this "TASK", we define the general procedure (here the 'pipelining' comes into play, as anything that is inside a JobWrapper is executed in sequence). The metadata of this task along with its procedure is stored inside a database (MongoDB), and kept there. A backup of all XML definitions that are associated with a task are also kept on the Geneva SVN server:
http://dpnc.unige.ch/SVNDAMPE/taskdef/

ADMIN NOTE: tasked is backed up via cron.daily on dampevm1.

!Do not use local - this is for testing only!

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

Let's dig into this example with some more details. In the database, this information is simply stored as 'Document', as detailed in DmpWorkflow/core/models.py. Everything in the MetaData block is exported as Environment Variable and accessible to the (HPC) job at runtime. InputFiles & OutputFiles provide a predictable way to monitor copying operations, a source of regular trouble. Before a TASK-INSTANCE is actually starting (i.e. the JobWrapper) is executed, the system makes sure to pull whatever is in InputFiles and in the end, before a TASK-INSTANCE is flagged as 'COMPLETE', output files are being transferred. The output location typically refers to a large persistent storage space, whereas TASK-INSTANCEs typically run inside a 'Working Directory', which only exists during the runtime of a JOB. 'DWF'-variables are interesting because these are dynamically created during runtime, and change from instance to instance, but to simplify things, we use local file names inside the wrapper.

The actual 'payload' being executed by the JOB starts under JobWrapper:
```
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
```

### TASK Creation.
simply use 
```dampe-cli-create-job -i <name of your xml file>``` 
This will create an empty TASK without any instances. Note that wherever you may have a valid client installation, this command can be issued. Likewise, TASK-INSTANCE creation can be done through the CLI as well: 
```dampe-cli-create-jobInstance``` 

For full details on either tool, simply execute the command followed by --help. 

### Bulk Creation.
I found that when submitting many instances at once, it may be more straightforward to directly talk to the server (avoiding the HTTP server in between). The downside is that when using the API directly, you can do a lot of damage (sic!). Assuming you can connect to one of the hosts that run a workflow-server version, you can use the API in the following script

```
from DmpWorkflow.core.models import Job, JobInstance
from datetime import datetime, timedelta
from copy import deepcopy
print 'use Job, JobInstance objects for query, update_dict as standard dict for reset and addInstancesBulk to add streams; use exportJobXml to extract Xml task definition of job\n use Job::resetBody(<filename>) to replace an existing job-xml file with a new one'

def assertJob(job):
    if not isinstance(job, Job):
        raise Exception("must be instace of DmpWorkflow.core.models.Job")

def addInstancesBulk(job,nInstances):
    """
       adds <nInstances> to job <job>
       this one is smarter & faster than job.addInstance(inst)
    """
    assertJob(job)
    if nInstances == 0:
        raise Exception("add more than 0 instances!")
    isPilot = True if job.type == "Pilot" else False
    site = job.execution_site
    dummy_dict = {"InputFiles": [], "OutputFiles": [], "MetaData": []}
    query = JobInstance.objects.filter(job=job).order_by("-instanceId")
    inst_id = 1
    if query.count():
        inst_id = query.first().instanceId
    print 'last ID: ',inst_id
    jInstance = JobInstance(body=str(dummy_dict), site = site, isPilot=isPilot)
    jInstance.job = job
    sH = {"status": jInstance.status, "update": jInstance.last_update, "minor_status": jInstance.minor_status}
    jInstance.status_history.append(sH)
    instances = []
    first = inst_id+1
    last  = inst_id+nInstances+1
    if last <= first: raise Exception("Must never happen")
    for i in xrange(first, last):
        jI = deepcopy(jInstance)
        jI.instanceId = i
        instances.append(jI)
    res = JobInstance.objects.insert(instances)
    print "added {added} instances to job {job}".format(job=job.title, added=len(instances))
    return

def exportJobXml(job):
    """
       returns Xml format of old job description
    """
    assertJob(job)
    body = job.body.read()
    job.body.seek(0)
    fo = open("{title}.xml".format(title=job.title),"w")
    fo.write(body)
    fo.close()
    print 'exported {title}.xml'.format(title=job.title)

update_dict = {
    "created_at"    : datetime.now(),
    "last_update"   : datetime.now(),
    "batchId"       : None,
    "Nevents"       : 0,
    "hostname"      : None,
    "status"        : "New",
    "minor_status"  : "AwaitingBatchSubmission",
    "status_history": [],
    "memory"        : [],
    "cpu"           : [],
    "log"           : ""
}
```

So to create say, 10k instances of a job <myJob>, you would type:

```
job = Job.objects.get(title="myJob")
if job is None: raise Exception("Job not found")
addInstancesBulk(job, 10000)
```

Likewise, it's really easy to roll-back, i.e. reset a TASK-INSTANCE (e.g. a faulty run, because of transient errors), which will cause another JOB being dispatched on the cluster (and tracked through the system), all you need to do is to remove the metadata and reset the job, which is what `update_dict` is used for. So let's say, we want to roll back all jobs that FAILED of our myJob

```
job = Job.objects.get(title="myJob")
if job is None: raise Exception("Job not found")
query1 = JobInstance.objects.filter(job=job, status="Failed")
if len(query1.count()): 
  query1.update(**update_dict)
```

which will, when executed, return you the number of changed TASK-INSTANCES. See [here](http://docs.mongoengine.org/guide/querying.html).

