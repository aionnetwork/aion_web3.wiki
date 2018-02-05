There are four main operations that can currently be done, namely: 

* DEPLOY
* MINT
* BALANCE
* TRANSFER

We will walk through an example on how perform these operations on top of the AION kernel with token-on-aion under aion_web3/example/token-on-aion. 

Open up a new terminal and under aion_web3, navigate to the token-on-aion folder:

```
cd example/token-on-aion/
npm install
```
Running `npm install` should install all necessary dependencies. 

Next we need to edit the configuration file in order to add the account address and password. [Here](https://github.com/aionnetwork/aion/wiki/Command-Line-Interface) is currently where you can reference how to create a new account. A more detailed resource will be provided later on.

Navigate to the configuration file under aion_web3:

```
cd aion_web3/example/token-on-aion
gedit config.js
```
Add the values in the userAddress and password fields based on the new account that was generated.

Open the Terminal, navigating to the aion folder, delete the database folder for a fresh run, and run the kernel.  

```
cd aion
rm -rf database
./aion.sh
```
Next we need to add the account that was created to the genesis file in order to that make sure there is money in the account that will be deployed. 

```
cd aion/config
gedit genesis.json
```
Replace one of the accounts already listed there with the new account that you have just created. Now you are ready to start deploying! 

Before deploying any tokens, start the kernel in a Terminal:

```
cd aion
./aion.sh
```

In another terminal, navigate to the aion_web3 folder, and we can try performing the functionalities listed at the top.

```
cd aion_web3
```

## 

### Deploy

In order to deploy the in the folder aion_web3, run:
```
node ./example/token-on-aion/app.js DEPLOY 
```
If you run app.js without at least one parameter (in this case DEPLOY), it will output a warning and expect a parameter. 
With the output provided, you will see the address at which your token has been deployed. The next line tells you to set the contractAddress field in your config file to this address. To do this, copy the address provided to you, navigate to your config file:

```
gedit config.js
```

Paste in the address as the value of the contractAddress field.

### Mint
In the folder token-on-aion, run:
```
node ./example/token-on-aion/app.js MINT <0xSomeAddress> <value>
```

Minting will require two parameters: the address you are minting tokens to, and the number of tokens you want to mint. 

### Balance
In the folder token-on-aion, run:
```
node ./example/token-on-aion/app.js BALANCE <0xSomeAddress>
```

This will allow you to find the balance of the specified account. 

### Transfer
In the folder token-on-aion, run:
```
node ./example/token-on-aion/app.js TRANSFER <0xSomeAddress> <value>
```

This will allow you to transfer a specified number of tokens from your account to another. The address that is receiving the transfer value is specified as the second parameter. The third parameter is the value of tokens to be transferred.


