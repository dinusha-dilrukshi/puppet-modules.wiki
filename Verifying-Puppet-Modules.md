Verifying the basic functionality of a Puppet Module involves three steps.

1. Setting up `PUPPET_HOME`
2. Setting up Dev environment
3. Running verification

## Setting up PUPPET_HOME
After the modifications to the Puppet modules and Hieradata are done, the resulting distribution from the build (`mvn clean install`) should be extracted to chosen folder(`PUPPET_HOME`). The necessary packs should then be copied in to `PUPPET_HOME`.
```bash
git clone https://github.com/wso2/puppet-modules.git
cd puppet-modules
# do any modifications to Puppet modules
mvn clean install
# PUPPET_HOME=/etc/puppet
unzip target/wso2-puppet-modules-1.1.0-SNAPSHOT.zip -o /etc/puppet 
# copy packs, ex: for WSO2 ESB
cd /etc/puppet
cp <PACKS_PATH>/wso2esb-4.9.0.zip modules/wso2esb/files
cp <PACKS_PATH>/jdk-7u80-linux-x64.tar.gz modules/wso2base/files/
# optional files like MySQL connector etc should also be copied
# cp <PACKS_PATH>/mysql-connector-java-5.1.38.jar modules/wso2esb/files/config/repository/components/lib/
```

## Setting up Dev environment
Go through the [wiki page](https://github.com/wso2/puppet-modules/wiki/Setting-up-the-Development-Environment) on how to setup a Vagrant dev verification environment (`VAGRANT_HOME`).

## Running verification
In `<VAGRANT_HOME>/config.yaml`, provide `PUPPET_HOME` location as the `puppet_home` value. Furthermore, add the details necessary in the `servers` section. For example, for WSO2 ESB `config.yaml` would look like something as follows.

```yaml
---
servers:
  -
    enabled: true
    hostname: esb.4.9.0.dev.wso2.org
    facters:
      product_name: wso2esb
      product_version: 4.9.0
      product_profile: default
      environment: dev
    box: ubuntu/trusty64
    ip: 192.168.100.2
    ram: 2048
    cpu: 1
puppet:
    puppet_home: /etc/puppet
```

After tweaking `config.yaml`, simply run `vagrant up` and observe the Puppet output when the VM starts. 