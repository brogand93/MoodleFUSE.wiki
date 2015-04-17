Abstract
========

This document is the Software Manual for MoodleFUSE. The Software user manual instructs how to install and use the MoodleFUSE from a user's and developer's perspective.

1 Introduction
==============

1.1 Intended readership
------------------------

This document covers the use for the following users of MoodleFUSE:

- User
- Developer

1.2 Applicability
-----------------

This software user manual applies to MoodleFUSE, version 0.1

1.3 Purpose
-----------

The purpose of the software user manual is to assist:

- Users installing, configuring and using MoodleFUSE

1.4 How to use this document
----------------------------

Section 2 includes an overview of MoodleFUSE from a user perspective. This
covers installation of MoodleFUSE, its configuration and starting it.

Section 3 includes information for a developer. This covers installation
for development purposes, git repository location and test execution

2 User Information
==================

2.1 Overview
------------

MoodleFUSE aims to provide a simple way to map Moodle resources to a local filesystem. MoodleFUSE syncs a Moodle filesystem to a local FUSE filesystem. It then watches the new filesystem waiting for changes or modifications. When a change is detected in the FUSE filesystem MoodleFUSE performs the same operation to the remote Moodle file.

2.2 Required dependencies
-------------------------

In order to run MoodleFUSE your machine will need Python 2.7 installed. Due to the dependency on FUSE MoodleFUSE will only run on a Linux or BSD based operating system.

2.3 Installing the software
---------------------------

MoodleFUSE is available on the python package index (pip). If your machine
has pip installed you can install MoodleFUSE by executing:

```
$ pip install moodlefuse
```

2.4 Configuration
-----------------

Before you can start MoodleFUSE it must be configured. To so do run:

```
$ moodlefuse-configure
```

You can configure a profile of your choice with the optional -p or --profile flag

```
$ moodlefuse-configure -p exampleprofile
```

If you don't specify a profile, moodlefuse-configure will default to the 'initial' profile.


Launching moodlefuse-configure will prompt you for various configuration options described below.

```
Moodle server address [http://www.moodle.com]:
```

The server address for the Moodle implementation that you wish to use.

```
Moodle index address [http://www.moodle.com]:
```

The index address for the Moodle implementation that you wish to use. This is the URL for the page that shows up after you correctly enter your login details into Moodle.

```
Local Moodle folder name [moodle]:
```

The local folder where you wish to mount the virtual Moodle filesystem. This will be created inside the user's home folder. 

```
Moodle Username []:
```

The username you wish to use to log into the Moodle site you specified earlier in the configuration process. 

```
Moodle Password []:
```

The password you wish to use to log into the Moodle site you specified earlier in the configuration process. 

2.4 Editing the Configuration
-----------------------------

Rerunning the configurer module with the same profile will use the previously read in config values as the default values and allow you to change whichever one you wish to update without changing all the values.

```
Moodle server address [http://192.168.56.103/moodle]: 
Moodle index address [http://192.168.56.103/moodle]: 
Local Moodle folder name [moodle]: new_mount_point
Moodle Username [admin]: 
Moodle Password [****************]:
```

2.5 Running
-----------

To run MoodleFUSE execute the following command:

```
$ moodlefuse
```

You can launch moodlefuse using a configuration profile created earlier using the optional -p or --profile flag

```
$ moodlefuse -p exampleprofile
```

2.5 Using MoodleFUSE
--------------------

Now that MoodleFUSE is running we can begin to navigate through the mounted Moodle filesystem and view / modify Moodle resources locally. The FUSE filesystem will mount to the folder you selected earlier in the configuration process, the default folder would be `~/moodle`

Using a terminal for testing we can enter the mounted filesystem with `cd` and perform regular filesystem operations on the filesystem such as `ls`, `ls -al`, `cat`, `mv`, `cd` and tab to auto-complete commands.

An example session is outlined below:

![moodlefuse session](http://blogs.computing.dcu.ie/wordpress/brogand2/wp-content/uploads/sites/183/2015/03/moodle_mirror.png)


3 Developer Information
=======================

3.1 Purpose
-----------

The purpose of the software user manual is to assist:

- Developers on extending or modifying MoodleFUSE.

3.2 The code base
-----------------

The latest version of the MoodleFUSE code base can be found on github at
http://github.com/brogand1993/moodlefuse

To clone the repository execute the following command:

```
$ git clone https://github.com/BroganD1993/MoodleFUSE.git
```

2.2 Installation for development purposes
-----------------------------------------

For developing MoodleFUSE it is recommended to run it in development mode.
To do so install it using the following command:

```
$ python setup.py develop
```

MoodleFUSE will still need to be configured, this can be done so by
executing moodlefuse-configure as outlined in section 2 of this document.

You can start MoodleFUSE in debug mode using the optional -d or --debug flag

$ moodlefuse -d True

3.3 Test Execution
------------------

To run the included tests the following software is required:

-   pep8
-   pylint
-   nose
-   coverage

These can be installed via the Python Package Index:

```
$ pip install pep8 pylint nose coverage
```

Tests can be executed from the root of the code base as follows:

### 3.3.1 Style Check

```
$ pep8 --ignore=E501 *.py moodlefuse
```

### 3.3.2 Lint

```
$ pylint --rcfile=pylint.rc *.py moodlefuse
```

### 3.3.3 Unit Tests

```
$ nosetests --with-coverage --cover-erase --cover-package=moodlefuse
```

A HTML base coverage report will be placed in ./cover
