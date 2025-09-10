# Update package(s)
#Update Debian/Ubuntu: 

**sudo apt update** 

#Update RHEL/Fedora:

**sudo dnf update** 

##"yum" used for older versions

# Download package only (Debian/Ubuntu):

**sudo apt download (package-name)**

##downloads (.deb) file to current directory

# Download package only (RHEL/Fedora):

**sudo dnf download (package-name)**

##downloads (.rpm) file to current directory

##add "--resolve" to add dependencies

# Package Notes 
* "**dpkg**" (debian package) file - under the hood (low level) package managing tool > (.deb) files
* "**rpm**" (RPM Packet Manager or RedHat Packet Manager) file - under the hood (low level) package managing tool for RHEL/CentOS. > (.rpm) files
* "**pip**" (Python Package Index) - used to install python packages (.py) > syntax "python -m pip install (package)"

# APT Resource Repository File(s)
* /etc/apt/sources.list
* /etc/apt/sources.list.d

# DNF/YUM Resource Repository File(s)
* /etc/yum.repos.d/

