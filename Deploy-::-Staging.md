## VPS

SSH

    $ ssh [user]@[SERVER_IP_ADDRESS]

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

Empty `public` directory

    $ find public -mindepth 1 -delete

Copy build to `public` directory for Passenger

    $ cp -a build/. public/

## Server

Set environments

    $ export NODE_ENV=staging

Update server credentials

    $ vim ecosystem.config.js
    
Start Server

    $ pm2 start ecosystem.config.js