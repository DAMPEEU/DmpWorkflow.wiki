release tar-balls of DmpWorkflow reside in the DAMPE XrootD space. Send an email if you don't know how to access this. Building is done automatically at midnight, based on Git tags. So once a version has been tagged, it will show up in the release dir within 24 hours. The script below is used for building the releases

```bash
#!/bin/bash
## the new code: build all releases that are tagged: so once you have a tag, this will build a release! ##
source /cvmfs/dampe.cern.ch/rhel6-64/etc/setup.sh
source /home/dampe_prod/workflow/virtualEnvs/DAMPE/bin/activate
## now we have the build
export build_path=/home/dampe_prod/workflow/builds
dampe_export=/beegfs/dampe/prod/UserSpace/dampe_prod/workflow_tarballs
wd=$(pwd)

build(){
  cd ${build_path}/DmpWorkflow
  mtag=tags/${rel}
  if [ ${rel} == 'master' ];
  then
    mtag=master
  else
    export PBR_VERSION=${rel}
  fi
  echo "building ${mtag} ..."
  git checkout ${mtag} 2>&1 >> ${build_path}/git.log
  python setup.py sdist 2>&1 >> ${build_path}/sdist.log
}

cd ${build_path}
rm -f ${build_path}/sdist.log ${build_path}/git.log
if [ ! -d "DmpWorkflow" ]; then
   echo "DmpWorkflow git repository apparently missing, re-cloning"
   git clone https://github.com/DAMPEEU/DmpWorkflow.git
fi

cd ${build_path}/DmpWorkflow
for tag in $(git tag -l);
do
   export rel=${tag}
   build
done
export rel=master
build

echo "copy tar-balls to ${dampe_export}"
find ${build_path}/DmpWorkflow/dist -name "*.tar.gz" | xargs -I @ cp -vf @ ${dampe_export}/.
echo "all done."
cd ${wd}
```

Consequently, tar-balls will be found under:

/UserSpace/dampe_prod/workflow_tarballs/

proceed to install new version in client/servers using the update.sh script in each machine.

ADMIN NOTE: the above script is executed inside a crontab under the dampe_prod user on gridvm7 at UNIGE.