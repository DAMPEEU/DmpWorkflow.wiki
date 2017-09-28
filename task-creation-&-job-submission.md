### !Before we get started!
This page details DAMPE-specific job creation & submission. Please proceed with caution if using these examples for your deployment. 

## Intro.
Please see the README.md in the repository and follow the instructions to setup your server/client. At this point we are discussing the use of the scripts / API

### Jargon
In this document we refer to a "TASK" as an abstract object that defines the general characteristics of a specific computing setup which is repeated many times. A "TASK-INSTANCE" on the other hand holds the information about a specific "JOB" that is being deployed on an HPC cluster. As example, consider the request of simulating Helium ions with DAMPE within an energy range of 10 to 100 TeV. This configuration is expected to run at CNAF which is one of the farms DAMPE has been granted computing resources. In the XML-configuration file, of this task, we define the general procedure (here the 'pipelining' comes into play, as anything that is inside a JobWrapper is executed in sequence). 
