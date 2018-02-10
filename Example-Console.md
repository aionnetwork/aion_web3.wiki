Let's take a look at how to run commands through the Web3 console. This tutorial will cover the following commands:
* Viewing accounts
* Checking the balance of an account
* Unlocking an account
* Sending a transaction from one account to another

1. Open Terminal and navigate to the aion folder and run the kernel. 

```
cd aion
./aion.sh
```

2. Open another Terminal and navigate to the aion_web3 folder.

```
cd aion_web3
```
 
3. Run `console.js` using node in order to enter the Web3 console.

```
node console.js
```
[console](file:///home/apalissery/Pictures/Screenshot%20from%202018-02-02%2019-26-01.png)

The following commands will be run while in the Web3 console. 

> Note: Replace {acc} and {pw} with the necessary account address and password.

### Viewing accounts

First we will try to view the accounts that are stored locally. 

```
eth.accounts
```
This should list out all local accounts which can be used to perform the remaining commands.

### View Balance

In order to view the balance in an account, run:

```
eth.getBalance('{0xacc}')
``` 
![check balance](https://github.com/aionnetwork/aion_web3/blob/master/temp/console_check_balance.png)

### Unlock Account
In order to make a transaction, the account where the transfer is **being made from** needs to be unlocked. In order to unlock a specific account, run the command:

```
personal.unlockAccount('{0xacc}', '{0xpw}', {secondsToUnlock})
```
If successful, it will output `true`, otherwise `false`.

### Send a Transaction

Finally, let us send a transaction from one account to another with a specified value.

```
eth.sendTransaction({from: '{0xacc_from}', to: '{0xacc_to}', value: {amount_to_transfer}})
```

Replace {0xacc_from}, {0xacc_to}, {amount_to_transfer} with account just unlocked, account you want to transfer to, and amount to transfer.

![transfer and check](https://github.com/aionnetwork/aion_web3/blob/master/temp/transfer_and_check_balance.png)

As shown, the value has been transferred from the acc_from to acc_to. 

