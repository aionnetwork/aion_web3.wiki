#### Steps

1. Open one terminal and run the aion kernel with at least one account.

2. Open another terminal and navigate to the aion_web3 folder.
 
3. ```node console.js```
 
#### Try Transaction

1. ```eth.accounts```

![accounts](https://github.com/aionnetwork/aion_web3/blob/master/temp/console_accounts.png)

2. ```eth.getBalance('{acc}')``` 

![check balance](https://github.com/aionnetwork/aion_web3/blob/master/temp/console_check_balance.png)

3. ```personal.unlockAccount('{acc}', '{pw}', {secondsToUnlock})```

Replace {acc}, {pw} with account and password you select for transfer from

4. ```eth.sendTransaction({from: '{acc}', to: '{to_acc}', value: {amount_to_transfer}})```

Replace {acc},{to_acc},{amount_to_transfer} with account just unlocked, account you wanna transfer to and amount

![transfer and check](https://github.com/aionnetwork/aion_web3/blob/master/temp/transfer_and_check_balance.png)


