# Pilot Mechanism in DmpWorkflow
*Summary*: Description of Pilot Mechanism implemented in v2r2 and later

## Introduction:
Batch farms don't like short jobs, so when submitting to HPC resources, one should always aim for long jobs with high efficiency. For MC simulations, the solution is relatively simple: just make sure you simulate a longer time interval / a larger number of events. However, in certain situations, it is unfeasible to make *long jobs*. One example for this are reconstruction jobs which typically last a few minutes at most. Grouping jobs together is however challenging in the current implementation of JobInstances & Jobs. One solution to the problem is offered by introducing what DIRAC calls the pilot mechanism. Instead of submitting ordinary jobs, one submits pilots (which in turn, request new jobs from the system that run inside the pilot). In this scheme, a pilot which may run for 24 hours (or longer) will request new JobInstances to run locally (e.g. 1000 jobs) that are processed sequentially. This way the number of web-server requests is limited to the number of running pilots & client requests and short jobs can be accommodated in bulk.

## Implementation:
