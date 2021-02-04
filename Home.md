**Tips for a good working environment on savio and beyond (from the basics)**

**Disclaimer**: These are good practices, not the best. These work for me and I got into rhythm using these, you are welcome to add better alternatives.


----------


***i) Ask for help/suggestions/answers***

This could have been the punchline - but I know some of us are impatient so let me start with this. We are a group and work together. A group is effective when you share knowledge, this can be very simple tips too (data-management/ sharing/ coding/ writing).
We are all here to research. There is no research without communication, helping labmates is everyone’s responsibility. Doesn’t matter if you are new to the lab, old or ancient - ask for help

Here is a guide on savio - https://docs-research-it.berkeley.edu/services/high-performance-computing/user-guide/

We will start with the basics of how to keep your environment workable - the environment for your savio home, not your living home - *I ain’t Marie Kondo*

If you don’t want these basics then get back to work after reading *(ii) Using savio*


----------


**ii) Using savio**

Most of this is covered on the lab wiki (https://osf.io/mdfzt/wiki/Getting%20Started%20on%20Savio/) and savio guide, but I will repeat it for personal satisfaction. Savio cluster is divided into three things :

 1. Login nodes - ln001,ln002,ln003 : for logging in and submitting jobs and viewing files
 2. Transfer node - dtn : transferring files remotely
    (see 3)
 3. Running jobs - savio,savio2,savio3 : these are for running jobs. Submit them or use an interactive session

The best practise for running jobs is using low priority **(--qos=savio_lowprio)** for simple jobs like installation, listing, querying, short sessions or jobs. **DO NOT** run things on the loginnode (ln00*) - this is to submit jobs, so if you run things you are literally slowing down things for everyone using the cluster at Berkeley and Lawrence labs. 

**USE** loginnodes **ONLY** to submit jobs or to enter job nodes interactively.

Check which nodes you can use and their priorities with `sacctmgr -p show associations user=username` : helps to guage your situation on which nodes you can use

You can check your usage with `check_usage.sh -u username` : this is helpful to estimate quotas and efficient SHUs usage

You can check for available nodes with `sinfo` : this summarises all nodes available, and if they are free to use (`sinfo | grep -w idle`) - Very useful while submitting jobs

You can check job status with `squeue -u username` : you can check the job submitted, usage of the nodes and status

Please note that if you use a node, you are using all the cores without restriction and we will be charged for it. If you want to run a single node or thread job, go for **savio2_htc** - this is for single core jobs and charges us the same way

Check the efficiency of your jobs with `wwall -j jobid1,jobid2` : if you are not using the node at high efficiency, please switch to a smaller node

**Q1:** How do you run an interactive session? 

**A1:** `srun --pty -A co_genomicdata -p savio -t 3-00:00:00 /bin/bash`

**Q2:** What are account partitions? 

**A2:** We have two ***co_genomicdata*** and ***fc_genomicdata***

**Q3:** fc_genomicdata quota is exhausted, what to do?

**A3:** Wait for eternity. These have high priority so use them with caution. Use **savio2_htc** whenever possible. co_genomicdata exists with lower priority, you can use any other node with this partition adding `--qos=savio_lowprio` 

**Q4:** Don’t we have priority nodes otherwise?

**A4:** We have priority nodes on co_genomicdata - these are all high memory ones - four savio3_bigmem (360Gb) and one savio3_xlmem (1.6Tb). With great power comes greater responsibility - use them wisely


**Summary:** Quit your yapping and summarise best practices on savio

 - Use --qos=savio_lowprio 
 - For small jobs savio2_htc 
 - Check the nodes statuses before submitting jobs 
 - Use interactive sessions whenever possible 
 - Use wwall -j to check your efficiency


----------


**iii) Connecting to your data without transfer**

Use **scp** or **rsync** for data transfers. The dtn node on savio is exclusively for data transfer alone, you cannot do it with login nodes

There is a sudmantlab wiki on mounting savio for access from your personal notebook.

----------


**iv) Keep the source files simple**

Add your paths (`export TRINITY_HOME=/global/home/users/username/trinityv2.1` or `export TRINOTATE_HOME=/global/scratch//username/trinotate`).

I source ~/.bash_profile  whenever I am using an interactive mode on the nodes. I prefer to keep sourcing manual (personal choice).

**AVOID** sourcing paths or programs outside home in these. I had an issue where I was sourcing my conda (will get to conda later) but the scratch partitions were down hence my login wasn’t working. If you use conda, source it separately (`source /global/scratch/user/miniconda3/etc/profile.d/conda.sh`)

**Q:** What is the difference between .bash_profile or .bashrc?

**A:** .bash_profile is executed for login shells, while .bashrc is executed for interactive non-login shells. When you login (type username and password) via console, either sitting at the machine, or remotely via ssh: .bash_profile is executed to configure your shell before the initial command prompt.
But, if you’ve already logged into your machine and open a new terminal window (xterm) then .bashrc is executed before the window command prompt. .bashrc is also run when you start a new bash instance by typing /bin/bash in a terminal.


----------


**v) Create and use aliases**

Aliases help to avoid redundancy

    alias ls="ls --color=always"

Be careful with some commands (rm is evil and non-recoverable)

    alias rm='rm -i'

Here is an example of backing up my readmes (always create readme in every folder)

    operationreadme="find /global/scratch2/username/Rockfish/ -name \"README*\" -type f -exec cp {} ~/BACKUP/Readmes \;"


Tip: Colored ls helps a lot to understand file permissions. Also, when writing scripts which list the files practise using `\ls` instead of the plain `ls` - the differences comes when you are listing file names to a new file. A plain ls creates some unicode characters, \ls doesn’t so is easy to parse


----------


**vi) Avoid dumping things on your home**

Your **savio home directory** has an **8Gb limit**. Many programs or workflow managers use the default home to store things in cache or as temporary files. Create a temporary directory outside your home.
`export TMPDIR=/global/scratch2/username/TMP` (in bashrc)

    export HOMEBREW_CACHE=/global/scratch2/username/.cache

The same goes for your pip, conda and R installations


----------


**vi) Preparing your R and python**

If you regularly use R or intend on using it (I will get to python later), create a personal library on scratch (not clusterfs, that shit is slow). The home directory has a space limit, and installing packages tends to create loads of data dumps.

    export R_LIBS=/global/scratch2/username/R

You can also create a personal library from inside your R session, I prefer the above :p

**Tip:** If you like using Rstudio on your notebook, for every analysis remove the existing data and restart your session (*I bit a bullet once - embarrassing story, buy me a drink*)

For people more comfortable with python, install your conda in **scratch** (/global/scratch/username/miniconda3) - source it for each analysis (`source global/scratch/username/conda.sh`). Please refer to the sudmantlab wiki to check what conda.sh contains.


----------


**vii) Developing workflows**

**Conda:** This is something of an intro to conda usage. So skip it if you are already familiar.

I create workflows with conda environment. After installing conda in your scratch, you can get many useful software with the click of a button, without any compilation problems or issues. Search the anaconda tool for any tool before you plan on manually compiling things (https://anaconda.org/anaconda/)

**Tip:** Look at the tool versions too, some of them might be old. It’s common in bioinformatics (or in general) that tool version changes come with option changes (most of us hate GATK!!!)

`conda install samtools` : installs samtools software. 

Conda installs things in your **default path** (/global/scratch/username/anaconda3/bin) - but this causes version conflict. Hence try to use environments :

`conda create -n blahblah` : creates environment named blahblah

`conda create -n blahblah sheep` : creates environment named blahblah with tool sheep installed (if existing in conda on your channels)

`conda env create -n blahagain -f environment.yml` : Here you are using an environment blahagain using a yaml file. This helps when you want to reproduce your envs on different machines

`conda env list` : listing all the environments present in your conda

`conda list -n blahagain` : listing all software in the blahagain environment

`conda activate blahblah` : activating the environment blahblah. Now if you use conda install then the installation is into the environment bin rather than default bin.

`conda deactivate` : deactivating your current environment. Moves you to default conda configuration. Use this if you want to switch between environments.

**Conda channels :** you can add or pririotise channels, such as in my case forge and bioconda are higher priority (refer to anaconda documentation online)

Environments also help if you need different versions of the tool, just activate the one needed - *one step closer to push button bioinformatics*

**Pro-Tip :** Create an online document on your drive with the softwares/tools and environments installed. Helps you to move organise things and avoid redundancy

**Pro’er-Tip :** Create an environment to use R on the cluster. Sometimes `install.packages()` or `biocManager::install()` doesnt work due to conflict. Then you can just install things with conda in your R specific environment with `conda install bioconductor-aweirdpackagename` : search for it on conda

**Tip:** If you use Rstudio on your local machine, then use R notebooks. Similarly Jupyter notebooks are very useful - ***Notebooks help reproducibility***


----------


**viii) Read this wiki with focus**

These good practices are based on my experience and as I said, you can add more or just look at existing wikies (from our lab or online), savio pages or just google for better handling. *You are the master of your environment (not Marie Kondo)*

If you decided to read this completely, I would advise you to focus. If you didn’t notice that I wrote two sixth points then start over.
Good luck - live long and prosper, like 🤟🏾🐟!!!
If you didn’t read the end of previous line as rockfish then focus again!!!





