## VPS

SSH

    $ ssh [USER]@[SERVER_IP_ADDRESS]

Stop PM2

    $ pm2 kill

## Update

Verify `develop` branch

    $ git branch

Fetch changes

    $ git pull

Install project dependencies

    $ rm -rf package-lock.json && rm -rf node_modules && npm install

## Build

Remove old build and build new app for deployment

    $ rm -rf build/ && npm run build:staging

## Server

Update server credentials

    $ vim ecosystem.staging.config.js
    
Start server

    $ pm2 start ecosystem.staging.config.js