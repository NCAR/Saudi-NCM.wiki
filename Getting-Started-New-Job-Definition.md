
1. cd /scratch/project/k1206/

2. mkdir \<name\>_test

cd \<name\>_test  i.e. cd fisherh_test

cp -r /lustre/project/k1206/x_fisherh/GMODJOBS/TEMPLATE .

mv TEMPLATE \<name of your job id\>

cd \<name of your job id\>

**Change the job name and the directory your job id lives in**

replace YOURJOBID in scripts/env_vars.csh  with <name of your job id>

repalce YOURNEWDIRECTORY in scripts/env_vars.csh with \<name\>_test

replace YOURJOBID in postprocinput.pl with \<name of your job id\>

Create cycles directory

mkdir /scratch/project/k1206/\<login name\>/cycles

cd scripts

./submitCycleMM.csh -c \<YYYYMMDDHH\> i.e. ./submitCycleMM.csh -c 2023082100

squeue -o "%.6a %.8A %.18E %25j %.5M %t %u %.4C" | grep k1206

Add the following lines to the crontab

vim crontab.now 

SHELL = "/bin/bash"

MAILTO=""

40 3,9,15,21 * * * /bin/csh -c "/scratch/project/k1206/\<name\>_test/\<job id\>/scripts/submitCycleMM.csh -f /scratch/project/k1206/\<name\>_test/\<job id\>/scripts/env_vars.csh >& /scratch/project/k1206/\<name\>_test/\<job id\>/logs/\<job id\>.cronlog

End editing

**crontab crontab.now**





