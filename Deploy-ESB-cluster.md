Deployment.conf and setup.sh has been modified to run multiple wso2 server instances in the same physical machine. You could keep 'n' number of deployment.conf files and pass it as input param to ./setup.sh.

eg: ./setup.sh deploymentworker1.conf

[1] deploymentworker1.conf

```
product_name=wso2esb
product_version=4.9.0
product_profile=worker
product_offset=1
vm_type=openstack
```


[2] setup.sh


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

while read -r line; do declare  $line; done < "$1"

echo product_name=$product_name >> /etc/facter/facts.d/deployment_pattern.txt
echo product_version=$product_version >> /etc/facter/facts.d/deployment_pattern.txt
echo product_profile=$product_profile >> /etc/facter/facts.d/deployment_pattern.txt
echo product_offset=$product_offset >> /etc/facter/facts.d/deployment_pattern.txt
echo vm_type=$vm_type >> /etc/facter/facts.d/deployment_pattern.txt

echo "#####################################################"  
echo "                    Installing "  
echo "#####################################################"  

puppet agent --enable
puppet agent -vt
puppet agent --disable
```

Puppet configurations

1. copy wso2esb-4.9.0.zip to modules/wso2esb/files/ directory.

2. copy mysql driver to modules/wso2esb/files/repository/components/lib directory.

3. /etc/hosts file get replaced with modules/wso2base/manifest/system.pp class. Need to be commented out to avoid replacing existing values in /etc/hosts file. Update it manually with puppet master/agent entries. 
```
  # if $vm_type != 'docker' {
  #   file { "/etc/hosts":
  #     ensure               => present,
  #     owner                => $wso2_user,
  #     group                => $wso2_group,
  #     mode                 => '0755',
  #     content              => template("${hosts_template}"),
  #   }
  # }
```
4. If the java is already installed in machine, we could skip configuring java through puppet. Commentout following in modules/wso2base/manifest/init.pp
```
#  ->
#  class { '::wso2base::java':
#    java_install_dir  => $java_install_dir,
#    java_source_file  => $java_source_file,
#    wso2_user         => $wso2_user,
#    java_home         => $java_home
#  }

  contain wso2base::system
#  contain wso2base::java
```