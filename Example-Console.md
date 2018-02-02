#### Setup
Before starting this tutorial make sure you have installed the API and are running the Aion kernel.
* The API **installation guide** is available in the project [README.md](https://github.com/aionnetwork/aion_web3) file.
* The latest release of the **Aion kernel** will be available in the [Aion project](https://github.com/aionnetwork/aion/releases).

#### Steps

1. open one terminal and run aion kernel with at lease one account

2. open another terminal and navigate to the aion web3 download folder
 
3. ```node console.js```
 
#### Try Transaction

1. ```eth.accounts```

![accounts](https://github.com/aionnetwork/aion_web3/blob/master/temp/console_accounts.png)

2. ```eth.getBalance('{acc}')``` 

![check balance](https://github.com/aionnetwork/aion_web3/blob/master/temp/console_check_balance.png)

3. ```personal.unlockAccount('{acc}', '{pw}')```

replace {acc}, {pw} with account and password you select for transfer from

4. ```eth.sendTransaction({from: '{acc}', to: '{to_acc}', value: {amount_to_transfer}})```

replace {acc},{to_acc},{amount_to_transfer} with account just unlocked, account you wanna transfer to and amount

![transfer and check](https://github.com/aionnetwork/aion_web3/blob/master/temp/transfer_and_check_balance.png)


