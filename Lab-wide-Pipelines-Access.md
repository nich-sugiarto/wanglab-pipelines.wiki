# Configure your Bash Profile:
In your `.bash_profile` file located in your home directory, replace the two lines associated with your `PATH` variable with the following block:
```
PATH=$PATH:$HOME/bin:/dartfs-hpc/rc/lab/W/WangX/homer/.//bin/:/dartfs-hpc/rc/lab/W/WangX/Nicholas/bbmap:/dartfs-hpc/rc/lab/W/WangX/Nicholas/BedOPS:/dartfs-hpc.dartmouth.edu/rc/lab/W/WangX/ChromHMM:/dartfs-hpc/rc/lab/W/WangX/cellranger-5.0.0:/dartfs-hpc/rc/lab/W/WangX/ROSE/bin
export PATH
```

Note that if you cannot find your `.bash_profile` in your home folder, you may not be viewing hidden files. `⌘ + shift + .` on Mac or [this tutorial for Windows](https://support.microsoft.com/en-us/windows/view-hidden-files-and-folders-in-windows-97fbc472-c603-9d90-91d0-1166d1d9f4b5#WindowsVersion=Windows_11) will enable you to view them.  

What this does is point your computer to the locations of important files (e.g. HOMER, BBMap, and BEDOPS) that are not used, but not available through conda. 

# Configure your `.bashrc`
## Reference the Lab's Installation of Conda
All setup was done using DartFS's [tutorial on shared Conda installations](https://services.dartmouth.edu/TDClient/1806/Portal/KB/ArticleDet?ID=73076).  
Under user the comment `# User specific aliases and functions` add the following line:
```
source /dartfs-hpc/rc/lab/W/WangX/sharedconda/miniconda/etc/profile.d/conda.sh
conda activate base
```
**Note:** If it is there and not yet already commented out, comment or delete out the line `source /optnfs/common/miniconda3/etc/profile.d/conda.sh`, as this points to the HPC-wide installation.  
**Note:** If you have previously installed Conda before, you will also need to comment out the following block at the end of your `.bashrc` file:
```
# >>> conda initialize >>>
# !! Contents within this block are managed by 'conda init' !!
__conda_setup="$('/dartfs-hpc/rc/lab/W/WangX/sharedconda/miniconda/bin/conda' 'shell.bash' 'hook' 2> /dev/null)"
if [ $? -eq 0 ]; then
    eval "$__conda_setup"
else
    if [ -f "/dartfs-hpc/rc/lab/W/WangX/sharedconda/miniconda/etc/profile.d/conda.sh" ]; then
        . "/dartfs-hpc/rc/lab/W/WangX/sharedconda/miniconda/etc/profile.d/conda.sh"
    else
        export PATH="/dartfs-hpc/rc/lab/W/WangX/sharedconda/miniconda/bin:$PATH"
    fi
fi
unset __conda_setup
# <<< conda initialize <<<
```

## Add `gpipe` functionality
Underneath `# User specific aliases and functions` add the following line:
```
# Grab pipelines from the master folder
function gpipe(){
  #  If a name is not provided
  if [ -z "$1" ]; then 
    PURP='\033[0;35m'
    echo -e "${PURP}The following pipelines are available:${NC}"
    ls /dartfs-hpc/rc/lab/W/WangX/Nicholas/pipes/
  else
    cp /dartfs-hpc/rc/lab/W/WangX/Nicholas/pipes/${1} ./
    sh ${1}
  fi
}
```
`gpipe` is short for "grab pipe[line]." In short, this function obtains the most recent version of a pipeline into the current target folder, and then runs it automatically.

# Using the `gpipe` command:
## Running if target script is known:
After restarting the terminal, the `gpipe` command can be used anywhere. All you have to do is navigate to the target folder, and enter `gpipe target_script.sh`. For example, running `gpipe atac_alignment.sh` will copy `atac_alignment` to the current folder and run it. With very few exceptions, all pipelines are configured to run out of the same folder contains the subfolder `fastq.`  
 
Note that some scripts will not run, and will return an error stating that they need an additional parameter. If this is the case, rerun the script (no need to use gpipe again) with the command `sh target_script.sh parameter(s)`. For example, `sh homerMotif.sh epic2`.

## Running if the target script is unknown:
If you are unfamiliar with what pipelines are available, or do not know what it is called, entering `gpipe` on its own without any additional parameters will provide a list of all available pipelines that can be called.