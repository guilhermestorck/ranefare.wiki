Follow the steps below to make sure your dev environment is configured

- Check if a JDK 1.8 or greater is installed with JAVA_HOME configured appropriately
- Install the following IntelliJ plugins
  - **Kotlin**  
     Go to Editor > Code style > Kotlin > Imports:
     - Change the option "Top level Symbols" to "Use single name import" 
  - **Cucumber for Kotlin**
  - **SaveActions**  
     Enable the following options:  
     - Activate Save Actions on save
     - Optimize imports
     - Reformat file
  - **Spek Framework**
- Enable pre processors![preprocessor-setup](https://guides.micronaut.io/micronaut-data-access-jpa-hibernate/img/annotationprocessorsintellij.png)


**Configuration for project FrontEnd**
- **Check if a Node version is 8.11.2 or higher**
- **Execute command **npm install** to install project dependencies**
- **Execute command **ng version** to verify Angular version installed in your machine. Check if a Angular version is 7.1.4**
- **Check if a Node version is 6.1.0 or higher**