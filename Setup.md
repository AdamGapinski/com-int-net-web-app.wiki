1. Get dependencies using npm install
2. Copy config-template.json to config.json which is ignored by gitignore
3. In your config.json you need to change below values to match server's application-local.properties:

serverUrl= (server's host f.e. http://localhost:8080)

id = (some unique random id M123fa4gGj5jaFG4g)

secret= (some unique random secret K4y436gadfgSGDFGadf)

4. Then in order to start client > npm run start