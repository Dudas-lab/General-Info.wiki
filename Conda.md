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

Bioinformatics filed is filled with new and out-dated tools that is still in being use. Most of the time, dependencies of these tools will create a version conflict. To avoid this issue, you can create specific environments for different tools and use these environments when you run this tools. It is not advised to use base as for your project if you care for your insanity. To create an environment: 

~~~
#You dont have specify package or version but it is needed sometimes. However, it is advised to install packages during environment creation. 
conda create --name env_name package OR package=version
~~~

To install packages:
~~~
conda install package_name -c channel_if_you_want
~~~

To list available environments: 
~~~
conda env list
~~~

Sometimes, your environment needs to be activated with a script. If you were able to modify .bashrc profile for conda initialization at the start you dont have, but if you couldn't, activate your environment at the start of your script by:
~~~
source ./miniconda3/bin/activate your_env
~~~
You can also create .yml file from your environment to share while the environment is active:
~~~
conda env export > environment.yml
~~~
For further information [LINK](https://www.anaconda.com/docs/getting-started/working-with-conda/environments#activating-an-environment)

## [Channels](https://www.anaconda.com/docs/getting-started/working-with-conda/channels)

Miniconda uses channels which are URLs of package databases to install packages. You can see your available channels by:
~~~
conda config --show channels
~~~
Miniconda prioritize first entry in channels page when installing packages. To add more channels:
~~~
conda config --add channels channel_tag(bioconda or etc.)
~~~

