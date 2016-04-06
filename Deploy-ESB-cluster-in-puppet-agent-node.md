Deployment.conf and setup.sh has been modified to run multiple wso2 server instances in the same physical machine. You could keep 'n' number of deployment.conf files and pass it as input param to ./setup.sh.

eg: ./setup.sh deploymentworker1.conf

[1] deploymentworker1.conf

product_name=wso2esb
product_version=4.9.0
product_profile=worker
product_offset=1
vm_type=openstack


[2] setup.sh
`#!/bin/bash`
`echo "#####################################################"`
`echo "                   Starting cleanup "`
`echo "#####################################################"`
`ps aux | grep -i wso2 | awk {'print $2'} | xargs kill -9`
`#rm -rf /mnt/*`
`sed -i '/environment/d' /etc/puppet/puppet.conf`
`echo "#####################################################"`
`echo "               Setting up environment "`
`echo "#####################################################"`
`rm -f /etc/facter/facts.d/deployment_pattern.txt`
`mkdir -p /etc/facter/facts.d`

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