The multisignature wallet is a more secure way of performing transactions, in this case using four accounts. We will walk through a basic test using the multisignature wallet: 

1. Open Terminal and run the Aion kernel.

```
cd aion
./aion.sh
```

2. While the kernel is running, open another Terminal and navigate to the aion_web3 folder.

```
cd aion_web3
```

3. Install any necessary dependencies that are required:

```
npm install
```

4. From the aion_web3 folder, run the multisignature wallet using four local account addresses (acc1, pw1, acc2, pw2, acc3, pw3, acc4, and pw4 should be replaced with your local addresses and passwords):

```
node example/wallet/wallet.js {acc1} {pw1} {acc2} {pw2} {acc3} {pw3} {acc4} {pw4}
```
