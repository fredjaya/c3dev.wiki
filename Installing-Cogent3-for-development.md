## With conda

If you use the conda approach we describe below, you can take advantage of tools we provide that will automate configuration of a  developer environment. This means, contributing to Cogent3 can be done without interfering any of your other work.

It is possible to contribute without installing miniconda. The major step that conda solves is installation of MPI for doing multi-CPU work. (This can, of course, be solved by other means.)

## Clone the `c3dev` developer repository to your machine

**NOTE:** You should [set up ssh keys access on GitHub](https://devconnected.com/how-to-setup-ssh-keys-on-github/). My advice is you create a new ssh key for this project and upload it. It makes communicating with the repo that much easier!

Having configured your ssh keys, clone the `c3dev` repo from the command line.

```
$ cd ~/repos  # for consistency, this is where I put all my development repositories
$ git clone git@github.com:cogent3/c3dev.git c3dev
```

## Fork Cogent3

On GitHub, fork the [Cogent3](https://github.com/cogent3/cogent3) repository. Then clone (via ssh) that forked repo to a directory called `Cogent3` on your machine (the conda environment file assumes this name).

```
$ cd ~/repos
$ git clone git@github.com:<Your GitHub User Name>/cogent3.git Cogent3
```

## Setup the conda environment

### Install miniconda

[Download the appropriate 64-bit version of miniconda](https://docs.conda.io/en/latest/miniconda.html) and follow the installation instructions for your system.

### Create some shell aliases

Assuming you are on Linux or macOS, edit your `~/.bashrc`/`.zshrc` file, adding the following aliases

```
alias sac='conda activate'
alias sde='conda deactivate'
```
Open a new terminal window for them to take effect.

### Create the conda environment

```
$ cd ~/repos/c3dev
$ conda env create -f c3dev_environment.yml
```

This installs, in developer mode, both `c3dev` and `Cogent3`. (Developer mode means `pip` creates a link to directory containing the repository, rather than doing an actual install. Hence any edits you make to Cogent3 files are environment wide.) 

Then, install `cogent3` and all optional dependencies  

```bash
$ cd ~/repos/cogent3
$ flit install --deps all -s --python `which python`
```  

Now activate the environment.

```
$ sac c310dev
```

Installed in this environment are several command line tools:

- `cleanup`, removes standard files left over from mercurial operation (do `$ cleanup --help` to see options)

- `jlab_start`, starts the jupyter lab server and opens a browser window

- `revert_c`, if C files have been modified (typically caused by a cython upgrade), reverts the files back to the original and cleans up discards

### Test Cogent3 installed correctly

Cogent3 utilises [`nox`](https://nox.thea.codes/en/stable/) and `pytest` for unit testing.  

Test that Cogent3 was installed correctly

```bash
$ cd ~/repos/cogent3
$ nox -s test-3.10
```  

The output should look like  
```bash
$ nox > Session test-3.10 was successful.
```  

### Configuring your repo with pre-commit hooks

I'm assuming you have already setup on username and editor for git. The following command modifies your git config, so back it up before running this!

```bash
$ c3dev_config <path to c3dev root dir> <path to Cogent3 root dir> --skip_jupyter
```

### Configuring jupyter lab

```bash
$ c3dev_config <path to c3dev root dir> <path to Cogent3 root dir> --skip_vc
```

## Deleting the conda environment

**Only if you need to do this!**

```
$ conda env remove -n c310dev
```

## Configuring automated black and isort linting on local commits

Create the following bash script in your .git/hooks folder and call it pre-commit.

```bash
#!/bin/sh

conda activate c310dev
black .
isort .

echo "Black and isort ran successfully"
exit 0
```

make it executable (on linux/MacOs. `chmod +x pre-commit.`)

Now the next time you check in code, it will be linted using the versions of black and isort that are configured in your environment.  

When you try to commit your next change, Git will trigger the pre-commit hook script.

The script will activate the specified Conda environment ("c310dev" in this case).
The "black" code formatter will analyse the modified files and automatically format the code according to the defined formatting rules. If any changes are needed, "black" will modify the files in place.
The "isort" import sorter will analyse the modified Python files and reorder import statements according to the specified import style rules. If any changes are needed, "isort" will modify the files in place.
If any changes are made to the code, the modified files will be updated in the commit with the formatted and sorted code.
Finally, the commit will proceed with the modified files.  

## Non-conda  

```bash
$ cd ~/repos/c3dev
$ pip install -e .
```
followed by

```bash
$ cd ~/repos/cogent3
$ flit install --deps all -s --python `which python`
```
