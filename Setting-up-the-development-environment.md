### Here a little HowTo to get the breakout frontend dev environment running:

1. Installation
  - Install Git (https://git-scm.com/download/) 
    - (On Windows)Use the option: Use Git from windows command prompt (Needed for bower)
  - Install Node (https://nodejs.org/en/download/)
  - Install Ruby (http://rubyinstaller.org/downloads/) (Needed for Sass)
2. Clone the repository to your local machine
3. Run following commands on your root repository folder.
   - "gem install sass" (Installs the sass compiler)
   - "npm install" (installs all npm dependencies)   
   - "bower install" (installs all bower dependencies)
4. **Happy Coding!**
5. Run "grunt" before your commit/ use "grunt watch" during development for instant build after save

Starting the server:  
1. Run "node server/server.js"  
2. Navigate to http://localhost:3000

About package managers:  
npm is used for ther node server and the build process
bower is used for the website as it is a flat dependency package manager.