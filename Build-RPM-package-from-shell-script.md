# Build RPM package from shell script

### **Requirement**:- 

"We have one shell script called generate_kickstart.sh and it needs to be converted into rpm package.For that we have to perform following steps".

### Step-1:- Set up the RPM build environment as follow

        $mkdir -p --verbose $HOME/rpms/{BUILD,RPMS, SOURSES,SPECS,SRPM,tmp}

        $mkdir -p --verbose $HOME/rpms/RPMS/{Athlon,i386,i486,i586,i686,noarch}

### Step-2:- Create ".rpmmacros" file in root directory and edit it as below

        $ vi .rpmmacros
          
          %_topdir     /$HOME/rpms
          %_tmppath    %{_topdir}/tmp

Step-3:-Install RHEL packages for RPM

        $ yum install gcc rpm-build rpm-devel rpmlint make python bash coreutils diffutils patch rpmdevtools

### Step-4:-Create your first rpm package
 
* **Add the script file to the location (/usr/bin/)**

* **Create hello.spec file using following command**

        $ vi hello.spec

* **Following is a content of file.**

       Name:       script
       Version:    1
       Release:    1
       Summary:    Most simple RPM package
       License:    FIXME

       %description
       This is my first RPM package, which does nothing.

       %prep
       # we have no source, so nothing here

       %install
       mkdir -p %{buildroot}/usr/bin/
       install -m 755 generate_kickstart.sh %{buildroot}/usr/bin/generate_kickstart.sh

       %files
       /usr/bin/generate_kickstart.sh

       %changelog
       # let skip this for now


### Step-5:-Run following command to build RPM package

        $ rpmdev-setuptree

        $ rpmbuild -ba hello.spec

* **You will get following result**

<kbd>![4](https://github.com/N-CP/github/blob/master/4.JPG)</kbd>

* **You can check the installation by performing following operation**

        $rpm -ivh <package name>    (Installation of rpm package)

        $rpm -ql <package name>     (Check status)

        $rpm -e <package name>      (uninstall the package)

<kbd>![5](https://github.com/N-CP/github/blob/master/5.JPG)</kbd>


### Reference Link:

https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html-single/rpm_packaging_guide/index