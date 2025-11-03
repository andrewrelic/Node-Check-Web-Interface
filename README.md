Node Check Web Interface

A modern web interface for the node checking script.
Setup Instructions
  Install Node.js (if not already installed):
      Download from nodejs.org/
      Choose the LTS version

  Setup the project:

  bash

#Create project directory
mkdir node-check-web
cd node-check-web

#Copy your node_check.sh script to this directoy
cp /path/to/your/node_check.sh

#Make it executable
chmod +x node_check.sh

Install dependencies:

bash

npm install

Start the server:

bash

  npm start

  Access the web interface:
      Open your browser and go to: http:localhost:3000


  File Structure


  node-check-web/
  ---server.js
  ---package.json
  ---node_check.sh
  public/
    --index.html
  ---README.md

  Usage
    Enter ID
    Select a cluster (movement, appserver, cassandra, wps, or ALL)
    
