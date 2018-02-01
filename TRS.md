There are four main operations that can currently be done, namely: 

DEPLOY

MINT

BALANCE

TRANSFER

We will walk through an example on how perform these operations on top of the AION kernel with token-on-aion under aion_web3/example/token-on-aion. 

We first need to edit our configuration with our account address and information. Navigate to the aion directory. 
```
cd aion/keystore
```
Open the keystore folder to see all available account addresses. You may choose any of the addresses. Copy the last string of characters after the last '--'.

e.g. From 

"UTC--2017-12-19T16:14:24.041Z--8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036", 

you will only copy "8f30ce8eb81c57388bc25820b0f8d0612451c9f90091224028b9c562fc9c7036"

Now navigate to the aion_web3 directory.
```
cd example/token-on-aion
gedit config.js
```
Paste the copied address under the userAddress field, appending '0x' to the front of the address. 

In the password field, the value should be "PLAT4life"

Next navigating to the aion folder, and run the kernel.  

```
cd aion
./aion.sh
```
Now that the kernel is running, open up a new terminal and under aion_web3, navigate to the token-on-aion folder:
```
cd token-on-aion/example/token-on-aion
```

In order to install all necessary dependencies, run npm install. This should install all necessary dependencies. 

## 

Now you can try running the application and try performing the following functonalities.

### Deploy
In order to deploy under the aion_web3 folder run:
```
node ./example/token-on-aion/app.js DEPLOY
```
If you run app.js without at least one parameter (in this case DEPLOY), it will output a warning and expect a parameter. 
With the output provided, you will see the address at which your token has been deployed. The next line tells you to set the contractAddress field in your config file to this address. To do this, copy the address provided to you, navigate to your config file:

```
gedit config.js
```

Paste in the address as the value of the contractAddress field. Make sure the address is in the form "0x<contractAddress>"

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

As an example, let's try running the tests in types.js in web3: 
1) [If you have not done so already] clone the aion_web3 repository from [here](https://github.com/aionnetwork/aion_web3)
2) With the kernel running, in a new terminal navigate to the aion_web3 folder and run 
```
node test/types.js
```

Now let's try running the multisignature wallet: 
1) With the kernel running, in a new terminal navigate to the aion_web3 folder and run 
```
node example/wallet/wallet.js <acc1> PLAT4life <acc2> PLAT4life <acc3> PLAT4life <acc4> PLAT4life 
```



