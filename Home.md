# Welcome to the Anura3D_Workshop wiki!

## About
### General Information
This short course is an introduction to the Material Point Method (MPM) through the use of Anura3D Software, geared towards new users of MPM software. The course instructors are from the Anura3D Research Community: Abdel Alsardi and Jonathan Moore.

You can [register here](http://mpmworkshop2024.eventbrite.com/) or using the same link as the MPM workshop registration (https://www.mpmworkshop.com/home). The short course is limited to a maximum of 20 participants, on a first-come first-served basis. Registering for the MPM worskshop does NOT automatically register you for the Anura3D Short Course.

### When & Where
The short course will be held after the conclusion of the MPM conference, on September 6th 2024 from 1:00pm to 5:00pm (PT).

#### When 
September 6th 2024 Following the MPM Workshop from 1pm to 5PM (PT)

#### Location
The Anura3D workshop will be held in Room #539 Davis Hall at UC Berkeley, CA, the main building for the Dept. of Civil and Environmental Engineering. It takes about a 20-minute walk from the workshop venue. 

### Requirements
Participants must provide their own laptop with Windows 10 (or newer) and have the ability to install software on the laptop. Detailed installation requirements will be sent to the registered participants before the short course. Additional information about the installation requirements can be found in the tutorial manual in the documents section of the Anura3D Github page: http://www.anura3d.com/

See more information and register for the workshop here: https://www.mpmworkshop.com/

## Workshop Links
This section of the page is still in progress. Check back later for more updates. Below are works in progress...

### Powerpoint link
[Link](https://virginiatech-my.sharepoint.com/:p:/g/personal/jonathanm_vt_edu/EYtJRZVHWM9KpyNOFHKiIwMBxrKeIPFQH1nzo_43KCEl_w?e=Ho0Sh6)

### Colab notebook link
We will be using "Colab" to run and plot an oedometer problem vs. Terzaghi's analytical solution <br>
[Colab link](<https://colab.research.google.com/github/Anura3D/Anura3D_Workshop/blob/main/1)_Running_Oedometer.ipynb#scrollTo=DhcH2_snBX6y>)

### Requirements for following along with the examples
GiD and Paraview will be required for the workshop. The instructions to download and set up both can be found in the Anura3D tutorial manual. The 
The tutorial manual is available [here](https://github.com/Anura3D/Anura3D_OpenSource/blob/main/manuals/TutorialManual_2024.pdf) for download.
The instructions for GiD can be found in the first part of chapter 2. The instructions for downloading paraview can be found in chapter 2.5.

#### GiD

GiD will be used to generate the structure of the models and to generate the input files for Anura3D.

For convience some of the links that are needed to get started with GiD are duplicated from the tutorial manual here:

GiD Simulation Download page: [link](https://www.gidsimulation.com/gid-for-science/downloads/)

GiD Simulation Temp. license: [link](https://www.gidsimulation.com/pricing/password/)

#### Paraview
Paraview will be used to view some of the output of the Anura3D simulation.

Paraview Download page: [link](http://www.paraview.org/download)

### Requirements for compiling Anura3D 
To participate in compiling Anura3D on your own computer the following are required:
* [Intel Fortran compiler](https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html#inpage-nav-6-2)
* [Visual Studio (2022 or 2019 version preferred - 2024 version not tested)](https://visualstudio.microsoft.com/vs/community/)

 More detailed instructions for installing the software is detailed in the [tutorial manual](https://github.com/Anura3D/Anura3D_OpenSource/blob/main/manuals/TutorialManual_2024.pdf). 

**NOTE**: The tutorial manual suggests to install the entire Intel OneApi toolbox this isn't necessary. The Intel Fortran Compiler alone is sufficient.
