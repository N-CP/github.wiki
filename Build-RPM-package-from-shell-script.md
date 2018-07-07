# Build RPM package from shell script

### Step-1:- Set up the RPM build environment as follow

        $mkdir -p --verbose $HOME/rpms/{BUILD,RPMS, SOURSES,SPECS,SRPM,tmp}

        $mkdir -p --verbose $HOME/rpms/RPMS/{Athlon,i386,i486,i586,i686,noarch}

### Step-2:- Create ".rpmmacros" file in root directory and edit it as below

        $ vi .rpmmacros
          
          %_topdir     /$HOME/rpms
          %_tmppath    %{_topdir}/tmp

### Step-3:-Create the following directory and copy the script file in this location

        $ mkdir -p rpms/BUILDROOT/script-1.0-1.i386/usr/bin/

### Step-4:-) Create script.spec file in home location as follow

        $ vi script.spec

* **Following is a content of file.**

        Summary:   None
        Name:      script
        Version:   1.0
        Release:   1
        License:   GPL                             
        Group:     None          
        Packager:  Jerry Donut <jerry@donut.com>
        BuildArchitectures: i386
        BuildRoot: /root/rpms/BUILDROOT/script-1.0-1.i386
       
        %description  
        No description

        %files
        /usr/bin/script.sh

### Step-5:-Run following command to build RPM package

        $ rpmbuild –bb scrip.spec

* **You might get below error**
        
<kbd>![1](https://github.com/N-CP/github/blob/master/1.jpg)</kbd>

* **To resolve this run below command**

       $setarch i686 rpmbuild –ba script.spec

* **You will get following result**

<kbd>![2](https://github.com/N-CP/github/blob/master/2.jpg)</kbd>

* **Following rpm file get created**

<kbd>![3](https://github.com/N-CP/github/blob/master/3.jpg)</kbd>
