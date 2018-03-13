For this project, you are going to install the following things:

* Node.js and npm
* web3.js
* Solidity
* testrpc (Used for testing project locally if you want to make any progress)
* MetaMask (Used for getting a virtual environment called Ropsten Test Net)

### 1. Install Node.js

As we decided to use web3.js, we are going to use **npm** to install web3.js, which need **Node.js**. Here we give you guys three installation guides on _**Ubuntu**_, _**Mac**_ and _**Windows**_.

* **Install on Ubuntu**

Install Node.js

```
sudo apt-get install nodejs
```

Install npm

```
sudo apt-get install npm
```

* **Install on Mac**

Install Node.js

```
brew install node
```

Install npm

```
brew install npm
```

* **Install on Windows**

you can find npm and Node.js download instructions from [here](http://blog.teamtreehouse.com/install-node-js-npm-windows).

* **Check installations**

After finish the previous steps, you can check the version of node.js and npm by

```
$ node --version
v9.8.0
$ sudo npm --version
5.6.0
```

Here is just a sample version, you may have an upgraded one depends on which version you installed.

### 2. Install web3.js

Go to your project directory, and initialise a .json file first using

```
npm init
```

then, you can install web3.js using

```
npm install web3
```

or

```
npm install ethereum/web3.js --save
```

if the previous one does not work.

### 3. Solidity

If you want to edit solidity, you can use [Remix Solidity IDE](https://remix.ethereum.org/) to edit and compile online.

Or you can check [Installing the Solidity Compiler](http://solidity.readthedocs.io/en/develop/installing-solidity.html) for more information.

### 4. Install testrpc

```
npm install -g ethereumjs-testrpc
```

### 5. Install MataMask to use Ropsten Test Net

