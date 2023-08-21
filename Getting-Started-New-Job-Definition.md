
1. cd /lustre/project/k1206/

2. mkdir \<name\>_test

cd \<name\>_test  i.e. cd fisherh_test

cp -r /lustre/project/k1206/x_fisherh/GMODJOBS/TEMPLATE .

mv TEMPLATE \<name of your job id\>

**The reason we do this next section is that /scratch gets scrubbed and we don't want to lose our configuration files so we need to keep them in /lustre/project. However the compute nodes can only write to /scratch which is where the log files need to go**

mkdir /scratch/project/k1206/\<name\>_test   **same name from step 2**

mkdir /scratch/project/k1206/\<name\>_test/logs

mkdir /scratch/project/k1206/\<name\>_test/tmp

ln -s /scratch/project/k1206/\<name\>_test/logs .

ln -s /scratch/project/k1206/\<name\>_test/tmp .

**Change the job name and the directory your job id lives in**

replace YOURJOBID in scripts/env_vars.csh  with <name of your job id>

repalce YOURNEWDIRECTORY in scripts/env_vars.csh with \<name\>_test

replace YOURJOBID in postprocinput.pl with <name of your job id>

cd scripts

./submitCycleMM.csh -c \<YYYYMMDDHH\> i.e. ./submitCycleMM.csh -c 2023082100






