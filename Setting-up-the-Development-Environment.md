Follow below steps to setup the development environment for implementing new Puppet modules:

- Install VirtualBox
- Install Vagrant
- Clone [wso2/puppet-modules](https://github.com/wso2/puppet-modules)

### Puppet Dev Vagrant Setup
`wso2/puppet-modules` includes a testing environment based on Vagrant. When the VM starts, it copies the specified Puppet folder to a location inside the VM, and runs a `puppet apply` based the given information. This information is specified in the `config.yaml` file and mainly includes,
- Product name
- Product version
- Product profile

The Vagrant testing environment can be found in the `puppet-vagrant` folder.

#### `config.yaml`
- `config.yaml` contains all the required information for the Dev environment.
 - servers section list down the puppet module that needs to be tested.
 - you can add more servers with the same structure
 - make it to false in **enabled** section if you do not want to spin a VM for that particular server.

- Provide the file paths for the following based on your environment.

 - `puppet_home` : the working Puppet directory in the host machine (ex: `/etc/puppet`)

- You can use the following commands to spin VMs.

 - `vagrant up` : Will spin all the servers mentioned in the `config.yaml` (enabled flag should be true or not present)
 - `vagrant up hostname` : Will spin a server which has the mentioned hostname (eg : `vagrant up dev-sandbox-apim.local.dev.wso2.org`)

### Note

1. If you are running `wso2am` puppet module, `wso2am-1.9.1.zip` product zip file should be placed under `files` directory in `wso2am` puppet module.
2. Jdk tar file should be placed under `files` directory in `wso2base` puppet module.
