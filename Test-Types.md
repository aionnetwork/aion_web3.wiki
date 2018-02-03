The following test will go through different types including a basic dataword, addresses, fixed types, and dynamic types. 

1. Open one terminal and run the aion kernel. 

```
cd aion
./aion.sh
```

2. Open another terminal and navigate to the aion_web3 download folder.

```
cd aion_web3
```
 
3. Install any necessary dependencies. 

```
npm install
```
 
4. Run the test (where acc1 is a local account and pwd1 is its respective password):

```
node test/types.js {0xacc1} {pwd1}
```
 
