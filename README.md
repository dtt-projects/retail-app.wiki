Here is the link to the [README](https://github.com/dtt-projects/retail-app/blob/master/README.md).
Below is another form of our README:

What is this repository?

The GitHub repository that my team has been working in through the course of this semester is a Node.js template repository that IBM created for this project. The repository is made up of a mix of handwritten code and a suite of open-source tools and libraries that my team has been utilizing over the course of this semester to re-create the Sprout Creek Farm retail page and redesign a few other sections of the website. The main language that my team has been using per the request of IBM is javascript that runs node.js due to the fact that it is actively maintained and developed by several other organizations. IBM gave my team permission to actively change and clone the repository as we saw fit. 

What does the README cover?

Project Methodology
Installing and running this project logically
Repository Structure
Included Node.js scripts, Commands and Tooling
General Code Contribution Best Practices

Project Methodology

This repository was created to allow developers to use bootstrap to build a small, but scalable node.js server from existing code. The developers will be building a node.js server from a node.js server codebase to save time. The reason there is existing code is to eliminate tedious work so that the developers can jump right into the project. There are tools such as “express-generator”, which can quickly create an application skeleton, however, tools like this one do not necessarily encapsulate up-to-date best practices for small-scale projects such as this one. 

Installing and running this project logically

Note: For this project, it is important to have access to a bash-based shell that has the ability to use Git. If using windows, you can install a Linux subsystem for Windows that will allow you to have access to a true Linux-based Bash shell. The other option is to install Git Bash which will allow you to simulate a Bash shell on Windows.


To begin this project, you will need to install two of the following applications:
Node.js and Node Package Manager (NPM). When installing these applications, make sure to install the LTS version, NOT the latest version.
If running Linux, make sure to install the Linux Binary. If you would prefer not to install node.js this way and you know and prefer to install it with the tar.gz bundle, then that is okay as well.
Git SCM (Note: If you are a Mac user, you may have to install Xcode prior to installing Git SCM)

To check and make sure whether or not you installed the proper version of Node.js, either in your terminal on your Mac device or in your command line on your Windows device, type in the command node -v. 

V10.15.3 (This is the version you should see)

To check and make sure whether or not you installed the proper version of NPM in your command line or terminal, type in the command npm -v. 

6.4.1 

To check and make sure whether or not you installed the proper version of Git in your command line or terminal, type in the command git --version.

git version 2.17.2 (Apple Git-113) 

Once you have determined that you have the correct versions of each application, then go into your terminal or command line and type in the command npm install. This will install of the required packages.

Starting a Server

If you would like to get your server up and running and to see it running, you will need to type in the command npm run start. When you use this command, it will allow the server to run in development mode rather than production mode. If you would like to start up the server with a different command in development mode, you can use the command npm run dev. Both npm run start and npm run dev do the same exact thing, so either will work. After using either one of these commands, you should see the information below or information similar to what is displayed below.



Once you see this information, you are going to copy and paste http://localhost:3000 or the link that is next to “Website active on” into your web browser. When you are running in development mode, the port number is going to always be 3000.
When you want to run the server in production mode, you will type the command npm run prod into either your terminal or command line. All of your console.log statements will automatically be piped into a directory that was created called logs.
When running in production mode on the server, the port that will automatically be used by default it 9520. If you would like to see the selected port, you can either look in the console logs file under logs/ or in the Jenkins pipeline run console. If you choose to override the default server launch script and allow the server to select a port number at random between the range of 9500-9524, you can unset the environment variable that was exported by using the command NODE_STATIC_PORT on the prod script that can be found within the package.json file.
Note:
If the server is run in production mode, it is going to spawn a Node.js process in the background. In order to prevent this from happening, you will use the command npm run killserver in your terminal.
The deployment behavior will change significantly if you use Jenkins, however, this all depends on how you choose to configure the pipeline.
If you want to kill a development server, you will press CTRL+c on your keyboard in the terminal that is running the node process. By pressing these keys, you will kill the server immediately. If you do not want to kill your development server, but instead restart it, you will type the command rs into the terminal that you are running the node process in
Repository Structure
Project root directory files
The project root directory files can be defined as files that you can see in this project that are not in any subdirectories. Examples of these root directory files include:
config
views
tests
As you continue reading, you will see that each one of these examples will be covered briefly.
.eslintrc.js
This is a configuration for a tool called ESLint.This tool will be utilized by performing checks on your code. The default rules for this tool have been pulled and adapted from the Airbnb JavaScript Style Guide. This guide can be classified as the most-strict and well-mainted style guide in the JavaScript community. If you would like to make any changes to this configuration, you can reference the ESLint documentation and follow the steps that are provided. Type in ESLint to run the tool.
.gitignore
If a file should not be either tracked or pushed, this configuration determines which file that is.
package.json and package-lock.json
Package.json can be described as a project-level configuration file that a program called Node Packet Manager (NPM) uses to manage things such as package installations, identifying your project, etc. Node uses this configuration to determine what scripts it needs to run. Click here to check out the specific components of package.json.
The package-lock.json is an autogenerated file that was installed from packages that represents the package dependency tree. Another function that it can perform is that it makes sure that no package corruption occurs by taking a hash of the installed package and then comparing its hash to a remote hash for any related install or update. See more here.
app.js
This is the main server file for the project. A script called bin/www imports app.js in order to start a development or production server depending on whether you run the command npm run start or npm run prod.
.editorconfig:
This is a config file that will “maintain consistent coding styles for multiple developers working on the same project across various editors and IDEs.” If you would like to look at more information visit their homepage. Download the editorconfig package in order to enable the editorconfig setting if you are on Atom. Download the package here if you are on Visual Studio Code.
README: This file.
Project Folders
views/
In this project, you will be using Handlebars as a template and a view engine. In order to learn how to write hbs files, you should go and look at handlebars documentation. Learning how to write hbs files is very easy and it only requires a basic knowledge of HTML. You can find the link to the handlebars documentation under the Get Started section or click here. 
tests/
Tests were written using a framework called Mocha with a plugin called Chai.
scripts/
These are basic Bash scripts that are available for you to use. If you use the command npm run history in  your terminal at the root directory of the project, you will be able to access and see all of the history of Git commits.
routes/
These are the core routing modules that are used to determine the business logic for your server. The modules or files that are in routes/ function and act as routers for your business logic, which is defined in the subdirectory called controllers/. The files in the base routes/ directory determine how the server should route or direct things. There is a file that is in charge of determining the action that should be taken based on the URL path that was requested. This file is called routes/root.router.js. In app.js, you will see that each router module has been registered. Click here for the source code starting from line 68. While looking at these lines, you may see that we are telling the server that “whenever the root path, /, is requested, make the root.router router handle the request.”
Say that a browser requested localhost:9520/, which in this case is the root path. Since this is the root path we should be able to send them the home page. Click here for the source code starting from line 32. The corresponding logic is defined in a controller. The purpose of the controller is it controls the logic, but only based on what you define it to do. When you look at the source code for root.controller.js, there will be a corresponding function called sendHomePage, which is the function that is called whenever the root path is requested by a browser.
Below you will see an illustration of how this process works:





resources/
These are the resources or images that are needed for the README, however, this is nothing that is actually important.
public/
The assets that are contained in images, javascripts/, and stylesheets/ will be sent to the client. These can be found in the Handlebars files within the views/ directory. Within this directory, the Node.js server will automatically resolve the request to a file when you include a resource in the Handlebars template.
Jenkins/
Jenkins (click here to view the unofficial docs) can be defined as a Devops tool that enables continuous integration (CI) and continuous development (CD).
A more simplified explanation of what this tool is and what it does is it automatically will perform some steps or stages, such as testing your code or deploying your server whenever you push changes to a remote repository. These steps are defined in a special Groovy-Language script called Jenkinsfile. There is a sample one that works that has been provided for you. You or your team has the ability to edit and change this file as you and your team see fit. A recommendation is for you and your team is to hook up the project to a remote Jenkins server and then configure that server to receive and use the Jenkinsfile as the “source of truth” for the steps that the pipeline should take.
bin/
This directory holds executable scripts that are written in either node or bash that should not be run directly. These scripts are only used to either start, deploy, or tear down your development or production server. If you do not know how to properly edit these scripts, do not edit or change them in any way!
.vscode/
This contains the default VSCode IDE configurations for this project. You and your team can change it as you see fit.

.atom/ 
This contains a sample default Atom IDE configuration. You are going to have to manually configure Atom with the provided options that can be found in your editors settings.cson file because Atom’s configurations are IDE-wide. 
In order to make a contribution, you are going to need to mark it as an issue, even if it’s not a fix. If you have an issue with existing code, click here. If it is a feature request or general development/release, just tag it as either of those selections. You will need to make sure to mark your own branch with its own tag as well and if you need guidance on how to do that click here. This issue needs to correspond with an epic/milestone to guarantee that we are making progress in order to achieve our end goal. You should create a pull request once you have completed your issue. Whoever receives the code will either have to accept or reject it. If the code is accepted, it will need to be merged into the development branch. Make sure to close the issue if the code is accepted. If the code is rejected, the reason as to why it was rejected should be included upon the return of the code.

Included Node.js Scripts, Commands and Tooling

For this project, you and your team have been provided numerous default tools for your use. A majority of these tools do not have to be used directly. You will be able to use them in package.json under the scripts section because there are scripts and commands that allow for you to use them.

Important Scripts/Commands

Below are the scripts that have been provided to you as defaults. If you would like to view them directly, you can look under the package.json file.

npm run test: This will allow you run your test modules with the Mocha and Chai plugins. These test modules can be located in the tests/ directory.
npm run makedocs: This will automatically update your code with the JSDoc tool, which will create a code-docs directory. If you would like to look at the documentation for this, you can open the index.html file online.
npm run history: This will pull the history of the code commits for this project.
npm run lint: This lints your code or otherwise makes sure that your coding style matches a specific standard with the ESLint tool.
npm run dev: This will allow you to start up a development server.
npm run start: This is another command that you can use to start up a development server.
npm run prod: This will start a production server as a background process.
npm run killserver: This will kill any existing server that is running in the background.
npm run profile: This would usually be unnecessary for a small scale or basic server but it will start a development server that will profile node.js performance.

Important Tooling

Node Package Manager

This is the default package manager that comes with node when it is installed.

Nodemon

You are using Nodemon when you use the commands npm run start or npm run dev to boot up a development server. Nodemon automatically will start and restart your server when you make changes to your code. You can use the command rs in your terminal to manually restart your server.

ESLint

This will ensure that your code conforms to a specific code style.

JSDoc

This is a tool that will automatically generate docs from your code. If you add specific annotations to your code, this will become possible.

Mocha

This is going to test your code with this Node.js framework. The Chai plugin is used for assertion statements in this project.

Handlebars

In this project, you will be using Handlebars as the templating and view engine. A recommendation would be to look at the Handlebars documentation to help you and your team figure out how to write hbs files which are very simple and easy to learn. They only require basic knowledge of html.

Helmet

The Helmet framework provides basic security that is built into it. It secures some basic security vulnerabilities and there are quite a few tools that you will be able to utilize in addition to Helmet that will be able to secure your codebase too, such as npm audit.

Debug

There is a built in debugger that will log/debug your code. This debug module is not necessarily required if your server is running in production mode because all console.log statements get piped to a log file anyways. 

General Code Contribution Best Practices

These code contributions best practices a suggestions rather than strict standards or requirements. While looking at these best practices, you and your team may find different contribution standards that may be more fitting to you or your team's needs for the project. 

Debugging, testing, and and contributing Overview

Make sure that you are familiar with Git and Git branching before start contributing, testing, and debugging. 

When working in a team on codebabses like this one, will typically require a source code management (SCM) like Git and good collaboration practices. The information below will address more information about this topic.

Typically, the primary master branch is not master, but instead it is development. When looking at industry standards, the main branch that we should be working off of is development. Click here to find information regarding why we want to branch this way. When using this strategy, you will be able to work together without interfering with each other’s work a majority of the time. 

Git/GitHub Best Practices Summary:

Click Stack Overflow accepted answer to go and see the answer provided below on Stack Overflow:


See the image below for the branching reference:


Debugging 

Since this repository contains server code, the best way to go about debugging the code would be to set the NODE_ENV equal to development and then to run the command npm run start. If there are any errors, they will be displayed in the terminal.

Testing

You should write unit tests for all of the code that you contribute. A unit test can be defined as a test that takes small pieces of your code and tests it to ensure that the logic operates as expected. Make sure to test your code before you push it to the remote repository!
