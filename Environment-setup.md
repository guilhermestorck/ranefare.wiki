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