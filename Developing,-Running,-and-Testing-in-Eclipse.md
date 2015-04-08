## Overview
To add features, diagnose bugs, or work with the code, it's important to have the proper environment. This page will help you set up your coding environment for the most efficient testing and development.

## Environment - Eclipse and MySQL
We recommend using the latest [Eclipse IDE](http://eclipse.org/downloads/) for Java development. Additionally, you will need the Food Pantry Manager database setup for testing. Install [MySQL Server](http://dev.mysql.com/downloads/mysql/) if you don't have it already. The MySQL Workbench is a helpful tool for running the install script (MySQL/CreateDatabaseSQL.sql) and setting up users.

## Fork and Pull Request Model
The Food Pantry Manager follows the principles of the [Fork and Pull Request model](https://help.github.com/articles/using-pull-requests/) for contributions. The general procedure is:
* Fork this repository to your own Github.
* Clone down your forked repository.
* Make and test your changes.
* Commit and push to your forked repository.
* Create a pull request from your repository to this repository.
* Your changes are reviewed and contingently merged into this repository.

## Documentation and Javadoc
Please document your code well with comments and properly formatted Javadoc. Check out the current published [Javadoc](http://kepler.covenant.edu/~shoelsema/javadoc/). Feel free to help complete and improve this as well!

## Some Notes about Eclipse Setup
* The first time you open the Eclipse project, you may not see the projects. To resolve this choose "Import..." from the "File" menu. Under "General", choose "Existing Projects into Workspace". Choose the root directory
* Make sure the database settings in configuration.cfg are correct. The defaults might not be applicable to your MySQL setup.
* To run the project from Eclipse, select the FoodPantryManager class from the gui package. This is the launching point for the project.
* To build the project into a runnable jar, right-click BuildJar.xml, choose "Run As..." and run it as an Ant Build. By default, the build will export to the same folder as the build script. You can change this for your convenience, but be careful not to proliferate this change as part of your pull request.
* Additionally, if you do not use the default directories for error logs and backups listed in configuration.cfg, make sure these are not part of your pull request. Git is set to ignore the default backup and error directories that may be generated in the project space as a result of development. If you change it from the defaults, you may commit backup and error files as well, unless you tell git to ignore them (modify the gitignore file).

## Other Notes
* If developing in Linux, note that I've had the most success with Sun's JDK over OpenJDK. Also in running the jar on Linux on a Unity Desktop in Ubuntu, I can only get the icon to appear in the launcher if I start it from the command line. I'm not sure why.

## Thank You!
Thank you for using and contributing to the project!