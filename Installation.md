## Install Dependencies

**Install Globally**

Adipisici requires [Node.js](https://nodejs.org/), and [MongoDB](https://www.mongodb.com/download-center#community).

MongoDB can be installed from it's download center, or using [homebrew](https://brew.sh) on OSX with 

    >> brew install mongodb

**Install Inside Project Directory (will be automated when adipisici goes live on npm)**

Until Adipisici goes live on npm, some dependencies will have to be installed manually. Current dependencies are on the NodeJS Drivers for MongoDB, and ExpressJS:

    >> npm install mongodb --save
    >> npm install express --save

## Install Adipisici

### Current method:
Just download the latest code from Github into a folder called 'adipisici'. This can be done manually, or by using the following command from the inside your project directory.

     >> git clone https://github.com/rpbeltran/Adipisici-CMS.git adipisici


### Long term plan: 
When 1.0 is nearly complete, Adipisici will be uploaded to npm.
Installation through npm will use the command:

    >> npm install adipisici --save


## Useful Tools

These tools are in no way required by Adipisici, but may come in handy during development.

[MongoChef (or whatever they are calling it now)](https://studio3t.com/download/ ) Useful for manually accessing the database to verify that things are working properly.

[Postman](https://www.getpostman.com) Extremely useful for testing out endpoints. Just make sure to set your headers right for JSON data.