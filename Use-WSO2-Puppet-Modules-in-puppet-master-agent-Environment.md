##Table of Contents

- [Overview](#overview)
- [Instructions](#instructions)
    * [Task 1 - Setup two instances](#task-1---setup-two-instances)
    * [Task 2 - Setup puppet master and puppet agent](#task-2---setup-puppet-master-and-puppet-agent)
       - [2.1. Installing puppet](#21-installing-puppet)
          * [2.1.1. Puppet master](#211-puppet-master)
          * [2.1.2. Puppet agent](#212-puppet-agent)
       - [2.2. Configuring puppet](#22-configuring-puppet)
          * [2.2.1. Puppet master](#221-puppet-master)
          * [2.2.2. Puppet agent](#222-puppet-agent)
    * [Task 3 - Perform a catalog run to setup product instance](#task-3---set-facter-variables-and-perform-a-puppet-agent-run)

##Overview
This will provide a sequence for you to follow in testing your WSO2 product of interest for a standalone deployment setup in a given puppet agent instance.  
This can be considered as a guide in setting up your own puppet master/agent environment given that you manually setup the instances.  

##Instructions
For the ease of understanding we have divided the instructions in to 3 Tasks.  
- Task 1. Setup two instances  
- Task 2. Setup puppet master and puppet agent  
- Task 3. Perform a catalog run to setup product instance  
  
### Task 1 - Setup two instances  
This can be either two cloud instances, two physical computer instances or two local VM instances.  
You must be able to ssh to both the instances. One will be prepared as puppet master and the other as puppet agent.  
  
### Task 2 - Setup puppet master and puppet agent  
First we will install puppet master and puppet agent. Then we will configure both master and agent respectively.  
#### 2.1. Installing puppet  
##### 2.1.1. Puppet master  
1. Login to puppet master as the super user.  
2. Issue the following commands.  

   ```  
   > ntpdate pool.ntp.org ; apt-get update && sudo apt-get -y install ntp ; service ntp restart  
   > cd /tmp  
   > wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb  
   > dpkg -i puppetlabs-release-trusty.deb  
   > apt-get update  
   > apt-get install puppetmaster  
   ```  
3. Check the puppet version as: ```puppet -V```.  
   Puppet version Should be 3.8.3 or higher.  
4. Edit ```etc/hostname``` file and set property hostname.  

   ```
   puppetmaster
   ```  
5. Edit your puppet master hosts file ```/etc/hosts``` as follows and set puppet master hostname.  

   ```
   127.0.0.1 localhost  
   127.0.0.1 puppetmaster  
   ```  
  
##### 2.1.2. Puppet agent  
1. Login to puppet agent as the super user.  
2. Issue the following commands.  

   ```
   > apt-get update  
   > apt-get install puppet  
   ```  
3. Edit ```etc/hostname``` file and set property hostname.  

   ```
   qaa-node-1
   ```  
4. Edit ```/etc/hosts``` file of your puppet agent.  

   ```
   127.0.0.1 localhost  
   192.168.19.XXX puppet # puppet master's IP address  
   ```  
  
#### 2.2. Configuring puppet  
##### 2.2.1. Puppet master  
1. Login to puppet master as the super user.  
2. Create a directory ```/etc/puppet/environments/production/```.  
3. Modify ```/etc/puppet/puppet.conf``` file of puppet master appending the following to ```[main]``` and ```[master]``` sections accordingly.  

   ```
   [main]
   dns_alt_names=puppetmaster,puppet
   environmentpath = $confdir/environments
   [master]
   autosign=true
   ```  
4. Before restarting the puppet master, clean all certificates, including puppet master’s certificate which is having its old DNS alt names.  

   ```
   > puppet cert clean --all
   ```  
5. Restart the puppet master for new configuration changes to take effect and to regenerate the certificate with the new dns_alt_names.  

   ``` 
   > service puppetmaster restart
   ```  
  
6. *Download git repo files*  
   i. git clone wso2/puppet-modules [\[1\]](https://github.com/wso2/puppet-modules) to a temp folder  

7. *Prepare puppet modules*  
   i. Copy all modules in ```../puppet-modules/modules``` to ```/etc/puppet/environments/production/modules/```.  
   ii. Install java module from puppet forge [\[2\]](https://forge.puppetlabs.com/7terminals/java). 

       ``` 
       > puppet module install 7terminals-java  
       ```  
   iii. Install stdlib module from puppet forge [\[3\]](https://forge.puppetlabs.com/puppetlabs/stdlib).  

       ```
       > puppet module install puppetlabs-stdlib  
       ```  
8. *Prepare hieradata*  
   i. Copy ```../puppet-modules/hiera.yaml``` to ```/etc/puppet```  
   ii. Edit ```hiera.yaml``` file yaml data directory location as follows.

       ```
       :yaml:
           :datadir: "/etc/puppet/hieradata/%{::environment}"
       ```
   iii. Copy ```../puppet-modules/hieradata``` folder to ```/etc/puppet/```  
   iv. Rename ```/etc/puppet/hieradata/dev -> /etc/puppet/hieradata/production```  
  
9. *Prepare ```site.pp``` manifest*  
   i. Copy ```../puppet-modules/manifests/site.pp``` to ```/etc/puppet/environments/production/manifests/```  
  
10. *Prepare files/packs*  
    i. Copy the pack file (e.g.: ```wso2am-1.9.1.zip```) to ```../modules/wso2am/files/```  
    ii. Create folder ```../modules/wso2base/files```  
    iii. Copy jdk installation file (e.g.: ```jdk-7u79-linux-x64.gz```) to ```../modules/wso2base/files```  
    iv. Add jdk version (home) and filename information to ```/etc/puppet/hieradata/production/common.yaml```  
  
##### 2.2.2. Puppet agent  
1. Login to puppet agent as the super user  
2. Modify ```/etc/puppet/puppet.conf``` file of puppet agent appending the following to the ```[main]``` section.  

   ```
   [main]  
   server = puppet  
   ```
  
### Task 3 - Set Facter variables and perform a puppet agent run.  
  
Following sample files attached are for ```APIM 1.9.1``` [4], [5].   

1. Modify the ```deployment.conf``` file according to your product.  
2. Login to puppet agent as super user.  
3. Copy the modified file ```deployment.conf``` [4] -> ```/opt/deployment.conf```.  
4. Copy the file ```setup.sh``` [5] -> ```/opt/setup.sh``` and execute the following command.  

   ```
   > chmod 755 setup.sh  
   ```  
5. Run following command to setup WSO2 product instance.  

   ```
   > ./setup.sh  
   ```  

An instance of a standard WSO2 product given version of your choice will be installed.  
e.g.:   
CARBON_HOME ->  ```/mnt/10.0.2.89/wso2am-1.9.1```  
For ```APIM 1.9.1``` the complete deployment time (deployment + server startup) will be approximately 1 minute.  
  
[1] https://github.com/wso2/puppet-modules  
[2] https://forge.puppetlabs.com/7terminals/java  
[3] https://forge.puppetlabs.com/puppetlabs/stdlib  
[4] deployment.conf  
```
product_name=wso2am
product_version=1.9.1
product_profile=default
vm_type=openstack
```  
[5] setup.sh  
```
#!/bin/bash
echo "#####################################################"
echo "                   Starting cleanup "
echo "#####################################################"
ps aux | grep -i wso2 | awk {'print $2'} | xargs kill -9
#rm -rf /mnt/*
sed -i '/environment/d' /etc/puppet/puppet.conf
echo "#####################################################"
echo "               Setting up environment "
echo "#####################################################"
rm -f /etc/facter/facts.d/deployment_pattern.txt
mkdir -p /etc/facter/facts.d
  
while read -r line; do declare  $line; done < deployment.conf  
  
echo product_name=$product_name >> /etc/facter/facts.d/deployment_pattern.txt  
echo product_version=$product_version >> /etc/facter/facts.d/deployment_pattern.txt  
echo product_profile=$product_profile >> /etc/facter/facts.d/deployment_pattern.txt  
echo vm_type=$vm_type >> /etc/facter/facts.d/deployment_pattern.txt  
  
echo "#####################################################"  
echo "                    Installing "  
echo "#####################################################"  
  
puppet agent --enable  
puppet agent -vt  
puppet agent --disable  
```  