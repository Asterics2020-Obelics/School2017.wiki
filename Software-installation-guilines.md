## Local copy of this repository

Clone this repository on your personal computer.

      git clone https://github.com/Asterics2020-Obelics/School2017.git

You will need it before the school to install the different tools, and
during the school while attending the hands-on.

## Recommendation for Python install

You must install Python 3.6 and a few python libraries. The
recommended way to do so is to use
[Anaconda](https://www.continuum.io/downloads). The procedures
described bellow will help you install what is needed for the school.

### Linux

- [Download](https://repo.continuum.io/archive/Anaconda3-4.3.1-Linux-x86_64.sh)
the linux `Anaconda` installer for Python 3.6 (see install instruction
[here](https://www.continuum.io/downloads#linux)).

- Run the following command line:

	bash Anaconda3-4.3.1-Linux-x86_64.sh

- Answer `no` to the following question if you do not want to mess up your previous installs of python.
	
	Do you wish the installer to prepend the Anaconda3 install location
	to PATH in your /home/chotard/.bashrc ? [yes|no]
	[no] >>> no

- If you haven't cloned this repository, first get the `anaconda_setup.sh` script:

     	wget https://raw.githubusercontent.com/Asterics2020-Obelics/School2017/master/anaconda_setup.sh

- Run the `anaconda_setup.sh` script to set up the correct PATH and
PYTHONPATH enabling the use of your `Anaconda` install.

	source anaconda_setup.sh


You can either run this command each time you need to use `Anaconda`,
or add these lines to your `.bashrc` (or equivalent) to set it up at
the opening of a new terminal.

- Install the extra python libraries (see next section).

### Mac

Instruction for Mac can be found
[here](https://www.continuum.io/downloads#macos). To set up the PATH
and PYTHON, you can do as explained in the previous section for Linux
install. (Not tested yet).

### Windows

Instruction for Windows can be found
[here](https://www.continuum.io/downloads#windows). (Not tested yet).

## Python library requirements

All the required libraries come with the `Anaconda` install described
above. If you have followed the previous steps to install python, you
can skip this section.

If you choose an other way to install Python 3.6 than the one
recommended above, you must install manually the Python libraries
listed in the [requirements.txt](requirements.txt) file. To do so, we
recommand using `pip`.

	  pip install -r requirements.txt

## Other requirements

Some other Python related tools that you might consider installing:

- pycharm (Free Community Edition: [Download PyCharm](https://www.jetbrains.com/pycharm/download) or opt for a free copy of the Professional Edition under [Student License](https://www.jetbrains.com/student/))