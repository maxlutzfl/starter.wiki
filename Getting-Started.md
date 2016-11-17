# Starting a new project... the quick way

## Terminal commands
- You will find 2 functions in the `.bashrc` file in this repo's root directory. Copy those over to your local `.bashrc` file. 
- Make sure you update the variables to work for your computer.
- Skip this step if you already have them.

## Clone this repo 
- Make sure your local version of this repo is up to date.

## Connect to BigMomma
- So the commands can have access to the CustomSiteRepos directory

## In terminal run `bcore-new-project`
- Type in the directory name like `ClientName`
- This is going to automatically generate a repo in CustomSiteRepos and clone it down to your local repos directory. Then it downloads the latest version of WordPress and will ask you to type in the name for the database.

## MAMP
- You will need to manually create the server in MAMP and connect it to the new project's local directory.

## In terminal run `bcore-setup`
- This is going to grab your local version of the starter theme, child theme and plugins and copy them over to the new project. 

## Almost done
- Rename the childtheme directory
- Update the style.css theme name
- Update the devUrl variable in gulpfile.js to the MAMP server name

# Starting a new project locally... the long way

## Version Control
- Connect to BigMomma and go to the CustomSiteRepos directory in BrandCo. Right click to create a new directory and call it anything like ClientName.git
- Open Terminal to that directory and run `git --bare init` 
- Now open tower and clone that repo to a directory on your computer where you will be storing all project repos.

## MAMP 
- Now that you have a blank project folder ready, open up MAMP and create a new server linked to that directory.
- Create an empty database.

## WordPress
- Download a fresh version of WordPress and extract the file into the project directory. 
- Make sure you grab the .gitignore file so we are only tracking the necessarily files for version control.
- Open up the server in your browser and follow the instructions to install WordPress. The MAMP database username and password are always `root` and `root`.

## Setup theme and plugins
- Download the starter theme and child theme and add them to WordPress. 
- Change the name of the child theme directory
- In the child theme, change the name of the theme in style.css and change the devUrl variable in gulpfile.js to the MAMP server name. 
- Open terminal to the child theme directory and run `gulp` to start BrowserSync. 

