The multisignature wallet is a more secure way of performing transactions, in this case using four accounts. We will walk through a basic test using the multisignature wallet: 

1. In order to interact with the multisignature wallet, you will need to create four local accounts, using the reference [here](https://github.com/aionnetwork/aion/wiki/Command-Line-Interface). 

```
cd aion
./aion.sh -a create
```

Repeat this three more times so you have created a total of four accounts. Make sure you keep track of the passwords you create associated to the respective accounts. 

2. Once these accounts are created, they need to be added to the genesis file in order to make sure there is sufficient balance in each account. 

```
cd aion/config
gedit genesis.json
```
Copy and replace four of the existing account addresses in the genesis file.

3. Open Terminal and run the Aion kernel.

```
cd aion
./aion.sh
```

4. While the kernel is running, open another Terminal and navigate to the aion_web3 folder.

```
cd aion_web3
```

5. Install any necessary dependencies that are required:

```
npm install
```

6. From the aion_web3 folder, run the multisignature wallet using four local account addresses (acc1, pw1, acc2, pw2, acc3, pw3, acc4, and pw4 should be replaced with your local addresses and passwords):

```
node example/wallet/wallet.js {acc1} {pw1} {acc2} {pw2} {acc3} {pw3} {acc4} {pw4}
```
> Note: Do not copy the account address and password arguments as strings, as JavaScript will by default take it in as a string. 
