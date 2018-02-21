The JobFetcher ensures the communication between a production site and the database. 

The program is located under `DmpWorkflow/scripts/client/fetcher.py` and known to the $PATH variable as `dampe-cli-fetch-new-jobs`. A single run will look like:  
`dampe-cli-fetch-new-jobs -c chunkSize -m maxJobs`  
where _chunkSize_ and _maxJobs_ are user-specified, for the number of jobs to process per cycle and the number of jobs in the system, respectively. Run `dampe-cli-fetch-new-jobs --help` for list of options and details

### Run in agent mode

There are several options to run in agent mode: `nohup`, `cron` or `screen` to name a few. You can for example run the following loop inside a screen session:  
`while true; do dampe-cli-fetch-new-jobs -c 150 -m 2000 ; sleep 600 ; done`  
which will run the fetcher every 10 minutes until the screen session is terminated

Note that to run the fetcher, you will usually use the DAMPE-specific virtual environment.

### Bari specific

1. Open a screen session: `screen -R workflow`
2. Move to directory _~/workflow/scripts/_
3. Start the loop inside the screen: `while true; do bash fetcher.sh ; sleep 300; done`
4. Detach the screen with the keyboard shortcut: `Ctrl`+`A`+`D`

If need be, the screen session can be restarted with `screen -x workflow`