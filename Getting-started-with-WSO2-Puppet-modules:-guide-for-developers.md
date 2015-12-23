This guide will help you to create a new puppet module for a product.

- Use the same structure used in other puppet modules. (eg: wso2am)

- Following are the directories in a puppet module

   - files : Contains patches and configs folders. Patches folder is used to copy any patches and configs is used to copy any files such as mysql connector. Use the relative file path from the Carbon home. Product zip file should be placed under files section.

   - manifests : Contains only init.pp file. Puppet module class should inherit from wso2base. Can follow the same structure in other modules. 




