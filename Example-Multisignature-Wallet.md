The multisignature wallet is a more secure way of performing transactions, in this case using four accounts. We will walk through a basic test using the multisignature wallet: 

1. In order to interact with the multisignature wallet, you will need to create four local accounts, using the reference [here](https://github.com/aionnetwork/aion/wiki/Command-Line-Interface). 

```
cd aion
./aion.sh -a create
```

Repeat this three more times so you have created a total of four accounts. Make sure you keep track of the passwords you create associated to the respective accounts. 

2. Next you need to edit the genesis file with the accounts you have created so that they are stored locally. 

```
cd aion/config
gedit genesis.json
```

3. Replace the pre-existing account addresses with the four new ones you just created.

4. Open Terminal and run the Aion kernel.

```
cd aion
./aion.sh
```

5. While the kernel is running, open another Terminal and navigate to the aion_web3 folder.

```
cd aion_web3
```

6. Install any necessary dependencies that are required:

```
npm install
```

7. From the aion_web3 folder, run the multisignature wallet using four local account addresses (acc1, pw1, acc2, pw2, acc3, pw3, acc4, and pw4 should be replaced with your local addresses and passwords):

```
node example/wallet/wallet.js {acc1} {pw1} {acc2} {pw2} {acc3} {pw3} {acc4} {pw4}
```
