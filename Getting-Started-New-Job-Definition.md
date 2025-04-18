
cd /scratch/project/k10082

mkdir \<name\>_test

cd \<name\>_test  i.e. cd fisherh_test

cp -r /scratch/project/k10082/ncm_ops/GMODJOBS .

mv GMODJOBS \<name of your job id\>

cd \<name of your job id\>

**Change the job name and the directory your job id lives in**

replace GSJOBID in scripts/env_vars.csh  with \<name of your job id\>

replace BASE_DIR in scripts/env_vars.csh with \<name\>_test

Create cycles directory

mkdir /scratch/project/k10082/\<login name\>/cycles

cd scripts

./submitCycleMM.csh -c \<YYYYMMDDHH\> i.e. ./submitCycleMM.csh -c 2025033106

squeue -o "%.6a %.8A %.18E %25j %.5M %t %u %.4C" | grep k10082

Add the following lines to the crontab

vim crontab.now 

SHELL = "/bin/bash"

MAILTO=""

40 3,9,15,21 * * * /bin/csh -c "/scratch/project/k10082/\<name\>_test/\<job id\>/scripts/submitCycleMM.csh -f /scratch/project/k10082/\<name\>_test/\<job id\>/scripts/env_vars.csh >& /scratch/project/k10082/\<name\>_test/\<job id\>/logs/\<job id\>.cronlog

End editing

**crontab crontab.now**





