To deploy "How safe is your job?" you will need a web server and a few other things:

### Requirements

1. [A web server (no PHP needed)](https://httpd.apache.org/)
2. [NPM](https://www.npmjs.com/)
3. [grunt-cli](https://www.npmjs.com/package/grunt-cli)
4. [Quandl](https://www.quandl.com/) API key

####How to install NPM and grunt-cli on a unix system:

##### Install npm:
`sudo apt-get update`
 
`sudo apt-get install nodejs`

`sudo apt-get install npm`

##### Install grunt-cli globally:
`sudo npm install -g grunt-cli`

####Configure the Quandl API key:

Before you can connect to the [Quandl API](https://www.quandl.com/docs/api#api-keys) you need to insert your API key here: [config.json](https://github.com/fashionforhome/how-safe-is-your-job/blob/master/frontend/dist/config.json)
### Build the frontend:

To build the frontend you need to install the NPM dependencies and run Grunt afterwards. See our configured [Grunt tasks](https://github.com/fashionforhome/how-safe-is-your-job/wiki/Grunt-tasks).

`cd /<how-safe-is-your-job>/frontend`

`npm install`

`grunt `