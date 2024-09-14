Make sure you have Node installed, verify your install with: node -v npm -v

1.) create a new file job-tracker/.env with contents: PORT=8000 
^^ make sure this is IN the job-tracker file

2.) install all required modules from root dir with: npm install, 
and the required modules for job-tracker with: npm install


3.) in the main directory run node server.js

4.) inside of /job-tracker run npm start

NOTICE: If you get an error about not having module react-scripts on step 3/4, go to main dir and do npm install react-scripts --save We ran into this error lots unfortunately while getting started