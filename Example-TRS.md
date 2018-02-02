There are four main operations that can currently be done, namely: 

DEPLOY

MINT

BALANCE

TRANSFER

We will walk through an example on how perform these operations on top of the AION kernel with token-on-aion under aion_web3/example/token-on-aion. 

For the last three operations, we will need to specify the userAddress field in the config file. Navigate into the keystore folder which is found in the aion directory. The keystore folder will contain the same list of account addresses as you would find if you went through Web3. Pick an arbitrary address and copy the last portion of the address after the last '--'. 

e.g. If you choose the address 

"UTC--2017-12-19T16:14:24.041Z--8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036"

You should copy "8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036"

In the config file, add the address you chose, prefixing the address with '0x'. 

In the password field, add the value 'PLAT4life'. The contractAddress field will be added in later on.

Begin by opening Terminal, navigating to the aion folder, and running the kernel.  

```
cd aion
./aion.sh
```

Now that the kernel is running, open up a new terminal and under aion_web3, navigate to the token-on-aion folder:

```
cd example/token-on-aion/
```

Now in order to install all necessary dependencies, run npm install. This should install all necessary dependencies. 

Navigate to the aion folder and start the kernel.

```
cd aion
./aion.sh
```

Now open up a new terminal and navigate to the aion_web3 folder, and we can try performing the functionalities listed at the top.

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


