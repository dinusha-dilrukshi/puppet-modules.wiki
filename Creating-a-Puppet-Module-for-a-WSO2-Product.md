This guide will help you to create a new puppet module for a WSO2 product.

Puppet module should have following sections:

- Puppet module template
- Sample hiera data files

### Puppet Module Structure

- Use the same structure used in other puppet modules. (eg: wso2am)

- Following are the directories in a puppet module

   - **files**: Contains patches and configs folders. Patches folder is used to copy any patches and configs is used to copy any files such as mysql connector. Use the relative file path from the Carbon home. Product zip file should be placed under files section.

   - **manifests**: Contains only init.pp file. Puppet module class should inherit from wso2base. Can follow the same structure in other modules. Additionally init.pp should have the product specific hiera lookups. If your template has product specific puppet variable, it should be mentioned in the init.pp.
 
   - **templates**: Contains the puppet template for the product. Template should have only the puppet variables and it should not have any hiera lookups within the template.

### Sample Hiera Configuration Data Files

   - Based on the product profiles, hiera data files should be created
   - Use wso2 as the namespace when defining keys in the hiera data files
   - Make sure you have following values in the hiera data files.

      - wso2::template_list : All the templates should be listed down here
      - wso2::service_name : Service name of the product
      - wso2::service_template : Service template which is used to create a service for the product
      - wso2::file_list : Any file that needs to be copied should be listed down here


