# **VERSIONING**  

## **v3.0.1**  
August 25, 2023   
Removed the deprecated SmartConnectNoSSL

More details can be found in Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/8

Action required from existing users:
1. Update the pyvmomi package
> pip install pyvmomi -U

2. Update the code
> git pull origin main

## **v3.0.0**  
November 23, 2022   
VMN certificate and CSR management process enhancements

Summary:   
* Feature to create CSR requests for multiple Video Mesh Nodes.
* SAN field support for more than 1000 characters.
* Feature to upload and install/re-install CA signed server certificates on multiple Video Mesh Nodes in a single go.

More details can be found in Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/7

Action required from existing users:
> git pull origin main


<br /> 
<br />

## **v2.0.0**  
July 27, 2022   
Day 2 support

Summary:   
* Network configuration changes/ update feature
* Maintenance mode feature

Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/6

Action required from existing users:
> git pull origin main

> pip install -r requirements.txt

<br /> 
<br />

## **v1.3.0**  
July 18, 2022   
Introduced the following features:

Summary:   
* vCenter support
* Node FQDN support for external IP configuration script input.

Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/5

Action required from existing users:
> git pull origin main

> pip install -r requirements.txt

<br /> 
<br />

## **v1.2.1**  
July 13, 2022   

Introduced feature to use either video mesh node IP or FQDN in the input file (input_password.csv) for changing the admin account password.

Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/4

Action required from existing users:
> git pull origin main

> pip install -r requirements.txt

<br /> 
<br />

## **v1.2.0**  
July 07, 2022   
Introduced the following features:

Summary:   
* Multi DNS/NTP support
* FQDN support for hostname.
* External Network (dual IP) Configuration.
* Password masking for all the password fields in the input files.
* Masking the passwords in the log file.

Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/3

Action required from existing users:
> git pull origin main

> pip install -r requirements.txt

<br /> 
<br />

## **v1.1.0**  
June 30, 2022   
Introduced the Admin Password Change Script

Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/2

Action required from existing users:
> git pull origin main

> pip install -r requirements.txt

<br /> 
<br />

## **v1.0.2**  
June 3, 2022   
Added validation for host credentials

Pull Request :- https://github.com/CiscoDevNet/webex-video-mesh-node-provisioning/pull/1

Action required from existing users:
> git pull origin main

> pip install -r requirements.txt

<br /> 
<br />

## **v1.0.1**  
May 30, 2022   
Added few enhancements

Summary:   
* Added validation to handle wrong internal/external network name
* Added feature to accept FQDN for NTP
* Changes to readme

Action required from existing users:
> git pull origin main

<br /> 
<br />

## **v1.0.0**  
May 26, 2022   
Initial code push

Summary:   
* Provisions multiple VMNs on multiple ESXi hosts, parallely
* Validates the input file for invalid input  

Summary:   
* Provisions multiple VMNs on multiple ESXi hosts, parallely
* Validates the input file for invalid input  
