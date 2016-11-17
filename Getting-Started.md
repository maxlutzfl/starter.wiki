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