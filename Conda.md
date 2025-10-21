# What is Conda?

Conda is a package and environment manager. It can install bioinformatic tools and solve their soft dependencies. You can create isolated environments to use different specific software which otherwise have a version conflict with other tools you have installed. It solves one of the main issues of using open source tools; [Dependency HELL](https://en.wikipedia.org/wiki/Dependency_hell). While anaconda has an user interface, I encourage you to use miniconda; it is lightweight and easy to use on terminal.
***

## How to install miniconda?

In this part, i will only talk about miniconda in Linux system. To install [miniconda](https://www.anaconda.com/docs/getting-started/miniconda/install#linux-2), open the terminal and paste:

~~~
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm ~/miniconda3/miniconda.sh
~~~

Then activate conda by using:

~~~
source ~/miniconda3/bin/activate
~~~

This prompt can also used to activate different environments later if you were unable to edit your bash profile especially on HPC. I will talk about this in the environment part. After that run this command to initialize miniconda:

~~~
conda init --all
~~~

Right now, you should be seeing (base) at the terminal which means you are now in miniconda. 

## Environments?




~~~
source ./miniconda3/bin/activate your_env
~~~

Things to add:
- what is conda



- setting up conda on linux
- basic comands
  - creating/removing environments
  - downloading packages
  - mamba
- what to avoid (enviorment inside the enviorment and modifying base)
