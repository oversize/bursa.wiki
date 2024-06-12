
# Bursa CLI Interface ideas

Just collecting from existing cli tooling and trying to come up with an
interface for bursa.

[cardano-wallet](https://github.com/cardano-foundation/cardano-wallet)

The cardano-wallet command talks to its own server. Bursa wont do that. But
provide common functionality as a go pkg to be used in other projects. The
CLI and the Api provide alternative endpoints to the core functionality of
being a pkg/lib for a "programmable cardano wallet".


* [Mnemonic](#mnemonic)
    + [Create](#create)
* [Wallet](#wallet)
    + [Create](#create)
* [Api](#api)


## Mnemonic (recovery-phrase)

Handling Mnemonics. Is there actually more to it then creating one? In
cardano-wallet its called `cardano-wallet recovery-phrase generate`.
Go with "recovery-phrase" or "mnemonic"?


### mnemonic create

* Creates a new mnemonic.
* Provides a flag to specify size (or type?) of it;
    That flag expects the number of words (e.g. 9, 12, 15, 18, 21, 24)


```bash
bursa mnemonic create
    --size LENGTH
```

## wallet

* Wallet commands (create, list, delete, update?).
* Get addresses from existing wallet

### wallet create

Creates a new wallet

```bash
bursa wallet create             # Creates a default wallet
    --from-mnemonic MNEMONIC    # Creates wallet from mnemonic
    --byron                     # Creates byron wallet
    --shared                    # Creates shared wallet
```

Are byron and shared wallets actually a thing to imeplement for bursa?

### wallet show/get/info (?)

Info about a given wallet.

```bash
bursa wallet get WALLET_ID  # Print info of given wallet
    --json FILE             # Flag to write info out as a File
    --addresses             # Flag to print out addresses of wallet as well
```

### wallet utxo

Get utxos for a given wallet.

```bash

bursa wallet utxo WALLET_ID # Print utxo of given wallet
    --snapshot FILE         # Write UTxOs to a json file
```

### wallet delete

Delete a wallet

```bash
bursa wallet delete WALLET_ID
```


## Bursa transaction

Transaction commands; estimate, create, list, get, submit(?), forget(?)

### bursa transaction estimate

? Same as create but only outputs the possible fees?

### bursa transaction create

* Creates a transaction
* submits it directly? If connected to a node?
* Writes transaction file to --outfile (that would need a way to submit)


```bash
bursa transaction create    # Create transaction
    --outfile   FILE        # Write Transaction to json file
```


### bursa transaction list

* list all transactions of given wallet
* WALLET_ID is required
* --outfile writes to json?


```bash
bursa transaction list WALLET_ID
    --outfile FILE
```

## bursa transaction get

* Show details about a given transaction
* Also write to json file?
* Maybe allow to only write the metadata?

```bash
bursa transaction get WALLET_ID TX_ID
    --outfile FILE
```

## Api

Runs the api server.

```bash

bursa api
    --listen-address HOST (defaults to 127.0.0.1)
    --listen-port PORT (defaults to 3001) # --listen-port or just --port?
    --node-socket FILE (Path to node.socket file)
    --node-address HOST:PORT (Remote Host to talk to?)
    --mainnet # If present assume mainnet
    --testnet-magic MAGIC # use magic instead
```