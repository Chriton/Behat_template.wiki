Welcome to the Behat_template wiki!

### Core methods 
- core methods are located in /bootstrap/core/VoyaCore.php.
- add your own or use the existing ones
 
## Gherkin feature files
- the feature files are located in /features/Voya/

## Step definitions 
- all the step definition methods should be added in this file /bootstrap/Voya/VoyaContext.php

## Behat config file
- the main config yml is located in /config/Voya.yml

## How to run Behat
- first start the selenium server (when inside the Behat_template folder):

   java -jar bin/selenium-server-standalone-2.53.1.jar -Dwebdriver.chrome.driver=bin/chromedriver-2.22-linux
- then run Behat with this command (when inside the Behat_template folder):

 bin/behat --config config/Voya.yml