# System Configuration: Macintosh
These configuration steps need only be done once per development system.  Once done, follow the [Build and Package steps](https://github.com/PropGit/BlocklyPropClient/wiki/Build-and-Package:-Macintosh).

## Macintosh Configuration

* Open Terminal (Mac command-line)
  * Install _Git_ if necessary
  * Install _Homebrew_
    * _$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"_
  * Install _Python_ (_v2.7.13_ at the time of this writing; v2.7.12 and v2.7.13 are known to work for BlocklyPropClient)
    * _$ brew install python_
  * Install _VirtualEnv_ package
    * _$ pip install virtualenv_
  * Create _PythonProjects_ folder
    * _$ cd ~/_
    * _$ mkdir PythonProjects_
    * _$ cd PythonProjects_
  * Check out the needed branch from the _BlocklyPropClient_ repository
    * _$ git clone https://github.com/parallaxinc/BlocklyPropClient.git_
    * _$ cd BlocklyPropClient_
    * _$ git checkout {branch}_
  * Create a _Virtual Python_ environment inside the repository's work folder
    * _$ virtualenv VPython --distribute_
  * Activate the _Virtual Python_ environment for BlocklyPropClient
    * _$ source VPython/bin/activate_
  * Install all required packages for BlocklyPropClient
    * Install _ws4py v0.3.5+_
      * _(VPython)$ pip install ws4py==0.3.5_
    * Install _CherryPy v8.1.0_
      * _(VPython)$ pip install CherryPy==8.1.0_
    * Install _pyserial v3.1.1_
      * _(VPython)$ pip install pyserial==3.1.1_
    * Install _PyInstaller v3.1.1_ (Do not use v3.2 as it creates an msc..100 dependency)
      * _(VPython)$ pip install PyInstaller==3.1.1_
  * Deactivate the _Virtual Environment..._
    * _(VPython)$ deactivate_
      * The "(VPython)" prefix will now disappear from your command-line

## Build and Package
After configuration (above), follow the [Build and Package steps](https://github.com/PropGit/BlocklyPropClient/wiki/Build-and-Package:-Macintosh).