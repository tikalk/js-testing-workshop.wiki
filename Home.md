## Environment Requirements  
1. node.js platform - http://nodejs.org
1. make sure *npm* exists ```npm -v```
1. Git on terminal / command line (can use github desktop for windows - [see tips](#instructions-for-windows-for-karma-if-doesnt-work)  
1. Make sure 'git' is available and exists in window's path ```git``` in cmd  
1. install Bower & Gulp with nodejs: ```npm i -g gulp bower```
1. Code Editor (Any)
1. Browser (Modern A/A+ grade - Preferably Chrome)

### Tips For Windows
* windows: use github desktop for git
* make sure to [add git to the path](http://blog.countableset.ch/2012/06/07/adding-git-to-windows-7-path/)
* to fetch all branches run - “git fetch --all” or use desktop app
* Code @Github - https://github.com/tikalk/js-testing-workshop

## Instructions for Windows for karma if doesn't work
Install karma-cli globally:  
```npm install -g karma-cli```  

Run karma from the root of the project with:  
```karma start karma.conf.js```