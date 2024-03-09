# Local development environment

WPEngine provides a [local env](https://wpengine.com/local/) to develop a website. 

## Installation
Install the application called Local using the link.

## Create local website

First start up Local. It will ask you to create a free account for Local. Then you can create a new website.

## Create a theme
Follow this link to [create a theme](https://wpengine.com/resources/create-wordpress-theme-with-local/).

Note that all the files already created or to be created are all stored locally. They can be found from the Local app window->"Go to site folder". 

### Local wp folder
Find the folder using "Go to site folder", then go to app->public. This is a folder similar to the one if you ftp to a "real" WordPress website. Go into wp-content->themes. All the themes installed by wp can be found there.

### Create a local theme (optional)
Create an empty folder there using the new theme name. 

### Pick a theme
First access WP from the Local app. Click "WP Admin" for the new site. WP is opened in a new browser window. 
Theme is under Appearance:
![image](https://github.com/encgoo/wordpress/assets/6731270/3713bc94-44a3-4fcf-8c44-0e0b46184c49)
The installed themes shown in the local wp folder are shown here as well. Pick a theme or "Add New Theme". Or even "customize" an existing theme.

### Home page
The new website needs a home page.
#### pick a home page
Details are in this [link](https://wordpress.com/support/templates/edit-the-default-homepage-template/) to setup the home page. **NOTE** since a theme was picked in the above step, here we can select to use the default home page from the theme as the home page. To do so, go to Settings->Reading. P
ick the home page there.
#### edit home page
From dashboard, Appearance->Editor.
Use the "+" button to add "blocks" to the page.

## Save
The Save button can be found at the top right corner.

## View 
Back to the Local App, click on the "..." next to your website, and select "Open site". The website home page will be opened in a new browser window with the above changes.
![image](https://github.com/encgoo/wordpress/assets/6731270/1f7c9c45-3277-4785-b719-5142391e2d10)

# [Connect](https://wpengine.com/support/local/) between Local and WPEngine
We can pull/push from/to WPEngine. 

# Trouble shooting
## Choose PHP/Database
To run a pull down in Local, pay attention to things like PHP/Database version. If the site has trouble to start, change the PHP version to match the one running in WPEngine. For example, the current website uses PHP 7.3, so need to change this
![image](https://github.com/encgoo/wordpress/assets/6731270/d350a37d-fd06-44ce-b84b-a30ba41c2e7f)

## Failed to login WP Admin
Use site shell to change the password for the user.
```bash
wp user list
wp user update user_email --user_pass="NEW_PASSWORD"
```
Note, the wp command above might encounter critical error. See below to fix

## Critical error
Most likely it is caused by plugin. Disable all the plugin by "Go to site folder"->app->public->wp-content. Rename "plugins" into "bck-plugins", and restart the site. 
