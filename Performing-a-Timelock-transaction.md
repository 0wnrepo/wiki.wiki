The timelock contract is the first contract that has been implemented within Orisi. While it doesn't use any external inputs, it is a working example of how a transaction can be submitted to the oracles, and how oracles then sign the transaction and publish them to the blockchain.


## Install Orisi client within Vagrant

Go there: <a href="https://github.com/orisi/wiki/wiki/Installing-the-oracle-node">installing the oracle client</a>. Right now Orisi Client runs within a Vagrant virtual machine. This makes the installation process quite easy, and problem free.

* If you are one of those hackers who wants to do this outside of Vagrant, consult <a href="https://github.com/orisi/orisi/issues/43">this thread</a>. 
* If you have problems with installation, report them through Github: <a href="https://github.com/orisi/orisi/issues/new">orisi issues</a>

## Performing a timelock transaction

0. If you haven't already - <a href="https://github.com/orisi/wiki/wiki/Installing-the-oracle-node">install Vagrant and the node first</a>
1. You should be within the Vagrant box (`vagrant ssh` in Orisi folder), within `~/orisi/` folder
2. type `./runclient.sh main` - this will create a unique address that you can wire the funds into
3. send in the funds
4. run `./runclient.sh main2 <id> <locktime_minutes> <return_address>` - this will broadcast a timelock request to all the oracles
5. once the time is up, the oracles will begin signing the transaction
6. (optional) If you run `./runclient.sh wait`, the client will listen to the chatter, and display all the completly signed transactions to you.
7. The last oracle to sign the transaction will send it to the <a href="http://eligius.st">Eligius pool</a>. Eligius mining pool has around 5% of hashing power available, so it may take <a href="http://eligius.st/~wizkid057/newstats/blocks.php">up to 10 hours for a block to be mined.</a> For now, other pools treat our transactions as non-standard due to their size.
8. Once the block is mined, you'll see your transaction on the list.

## What's going on here?

Let's now go through all the steps, but with detailed explanation this time.

1. Vagrant box is a virtual machine running, in our case, Ubuntu. Our install process puts a bitcoind on that machine, and a bitmessage daemon. The bitcoind that runs within Vagrant doesn't connect to external network, doesn't download the blockchain, and is being only used as a tool for signing transactions, generating addresses, etc. Whenever you restart your computer, you want to launch Vagrant back again, by typing: `vagrant up` from the Orisi installation directory.

2. `./runclient.sh main` fetches a so-called "contract charter" - that is, a json file that contains a list of Orisi nodes supporting this contract. It then creates a multisig address that requires over a half of the nodes from the charter list to sign. So, with 3 oracles running, the address will require 2 signatures. (<a href="https://github.com/orisi/orisi/issues/65">it's a bit more complex than that actually</a>)

3. Send in the funds

4. `./runclient.sh main2` broadcasts the timelock request to all the oracles via BitMessage. Each oracle that receives the message, puts into it's database an information about the contract, and replies with an acknowledgement. The client will wait and display those acknowledgements.

5. The process of signing looks more or less like this: once the time is up, each oracle will wait for an extra semi-random amount of time. It will then sign the transaction and publish "sign" message via BitMessage. Once other oracles notice the "sign" message, they will try to add their own signatures, and again - broadcast the "sign" message. Once min_sigs are reached, a "final sign" message will be broadcasted, and the last oracle to sign, will try to push the tx to Eligius.

6. Currently, multisig transactions above 3 participants are too big to be considered standard. Therefore only Eligius pool will process them. We expect that in future more pools will begin accepting such txs.

## Tinkering

* The client code is hidden in `orisi/src/client/main.py`. 
This directory is shared between your Vagrant install, and your computer - so you can use a regular editor to play with it, and it will be immediately changed within the box as well.
* You can install an Orisi node on your computer/server as well. Just create a fresh directory, and proceed with exactly the same install procedure as for the client. **Don't start both client and server on the same box**, there will be conflicts. *After you set up a local node, you need to create a charter file ( like this one: http://oracles.li/timelock-charter.json ), and modify your client to use it instead.*
* If you want to create a persistent Orisi node, <a href="mailto:support@oracles.li">let us know</a>, and we'll add you to the timelock charter.
* If you want to modify the Timelock contract, go to `orisi/src/oracle/handlers/timelock_contract`, and play with it there.

## Caveats

1. This is an alpha-stage software. The funds protected by nodes will probably get either stolen or lost due to technological reasons.