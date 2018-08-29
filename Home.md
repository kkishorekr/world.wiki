Getting started
After cloning run the below commands to get everything installed:

npm run globals
npm install
Basic commands
To build:

npm run build
To run service (it will start in debug mode):

npm run start
To test:

npm run test
To test and debug:

npm run testdebug
To generate code coverage (reports will be under the coverage folder):

npm run cover
To deploy:

npm run deploy [-- --stage <stage>]
VSCode Setup
for in-line linting help, install the plugin TSLint for Visual Studio Code

for debugging add the following lines to the .vscode/launch.json file:

"sourceMaps": true,
"outDir": "${workspaceRoot}/build",
Importing
When doing an import, make sure the file path capitalization matches the actual path.

Say you have a file src/shared/lib/responsehandler that you want to import.

Wrong:

import { ResponseHandler } from 'src/shared/lib/ResponseHandler';
Correct:

import { ResponseHandler } from 'src/shared/lib/responsehandler';
Env Variables
Local
When working locally, serverless will pull in deploy.env.yml file.

Deploying
Serverless will set environment variables (either globally or per lambda).

Put values in deploy.env.yml

IS_SERVERLESS: true
And reference in serverless.yml

environment:
    IS_SERVERLESS: ${file(deploy.env.yml):IS_SERVERLESS}