**NOTE:** Since our launch, for the 1.0.0 release and later, please see our [[1.0-user-guide]].

# DeepWebCash Beta Guide (for rc4)

Welcome! This guide is intended to get you running on the DeepWebCash rc4 testnet, including build, test, and RPC instructions for sending/receiving testnet currency, a.k.a. "TAZ".

If you run into snags, please let us know. There's plenty of work needed to make this usable and your input will help us prioritize the worst sharpest edges earlier. For user help, we recommend using our forum:

https://forum.dw.cash/

## A quick note on terminology

**Currency:** DeepWebCash testnet currency is called _TAZ_. It has no value. The testnet is frequently reset, so you'll lose any TAZ each time.

**Addresses:** DeepWebCash has two kinds of address: a _z-addr_ is a fully private address that uses the zero-knowledge proving system to shield a transaction and balance privacy. A _t-addr_ (aka "transparent address") is similar to a Bitcoin address.

## Requirements

DeepWebCash currently only works on Linux. It is also recommended that your hardware has at least 4GB of memory (or up to 8GB for the test suite) and a few GB of free storage space.

The interfaces are a commandline client, `dwcash-cli` and a Remote Procedure Call (RPC) interface, which is documented here:

https://github.com/deepwebcash/deepwebcash/blob/v1.0.0-rc4/doc/payment-api.md


## Security

Before installing, upgrading, or running dwcash, ensure you have checked
for any security issues. Please See our Security page:

https://dw.cash/support/security.html


## Get Started

First install the dependencies. On Debian/Ubuntu-based systems:

```bash
$ sudo apt-get install \
      build-essential pkg-config libc6-dev m4 g++-multilib \
      autoconf libtool ncurses-dev unzip git python \
      zlib1g-dev wget bsdmainutils automake
```

On Fedora-based systems:

```bash
$ sudo dnf install \
      git pkgconfig automake autoconf ncurses-devel python wget \
      gtest-devel gcc gcc-c++ libtool patch
```

Fetch our repository with git and run `fetch-params.sh` like so:

```bash
$ git clone https://github.com/deepwebcash/deepwebcash.git
$ cd dwcash/
$ git checkout v1.0.0-rc4
$ ./zcutil/fetch-params.sh
```

This will fetch our Sprout proving and verifying keys (the final ones created in the [Parameter Generation Ceremony](https://github.com/dwcash/mpc)), and place them into `~/.dwcash-params/`. These keys are just under 911MB in size, so it may take some time to download them.

The message printed by ``git checkout`` about a "detached head" is normal and does not indicate a problem.

### Upgrading?

If you're upgrading from a previous release, try these commands instead:

```bash
$ cd dwcash/
$ make clean
$ git fetch origin
$ git checkout v1.0.0-rc4
$ ./zcutil/fetch-params.sh
```

The rc4 release resets the testnet block chain, so you will also need to recursively delete your testnet3 directory, like this:
```bash
$ rm -rf ~/.dwcash/testnet3
```

## Compiling

Ensure you have successfully installed all system package dependencies as described above. Then run the build, e.g.:

```bash
$ ./zcutil/build.sh -j$(nproc)
```

This should compile our dependencies and build ``dwcashd``. (Note: if you don't have ``nproc``, then substitute the number of your processors.)

## Testing

The tests take a while to run and may require up to 8GB of RAM. If you would rather get started right away, you can skip to the next section. If you want to run the tests to make sure DeepWebCash is working, run:

```bash
$ ./qa/dwcash/full-test-suite.sh
```

You can also run the RPC tests, which take much longer:

```bash
$ ./qa/pull-tester/rpc-tests.sh
```

The tests need a lot of memory to run successfully. An out-of-memory error will usually cause a FAIL or ERROR outcome with "``std::bad_alloc``" somewhere in the output.

## Running

Create the ``~/.dwcash`` directory using ``mkdir -p ~/.dwcash``. Then place a configuration file at `~/.dwcash/dwcash.conf` with the following contents (you don't need to modify anything):

```ini
testnet=1
addnode=testnet.dw.cash
rpcuser=username
rpcpassword=password
```

Now, run dwcashd!

```bash
$ ./src/dwcashd
```

To run it in the background (without the node metrics screen that is normally displayed) use ``./src/dwcashd --daemon``.

You should be able to use the RPC after it finishes loading. Here's a quick way to test:

```bash
$ ./src/dwcash-cli getinfo
```

**NOTE**: If you are familiar with bitcoind's RPC interface, you can use many of those calls to send TAZ testcoins between `t-addr` addresses. We do not support the 'Accounts' feature (which has also been deprecated in ``bitcoind``) — only the empty string ``""`` can be used as an account name.

**NOTE**: The main test network node at betatestnet.dw.cash is also accessible via Tor hidden service at zctestseie6wxgio.onion.

## Getting Testcoins

You need some TAZ! You can mine it, but you'd probably be better off just asking us for some or getting it from the faucet (see below). TAZ testcoins don't have any value. Be prepared for the testnet to be reset which will cause you to lose your TAZ.

Generate a new t-addr like so:

```bash
$ ./src/dwcash-cli getnewaddress
tmHvgB85KTpQ9xBkG85PuM7WoNFYgAA9s42
```

The printable form of a t-addr always begins with "t". Let's save that address to a shell variable for readability later:

```bash
$ TADDR='tmHvgB85KTpQ9xBkG85PuM7WoNFYgAA9s42'
```

Then visit http://faucet.zeropond.com to get some TAZ, then come back here for the remaining instructions.


## Shielding your Testcoins

Your TAZ are currently stored in a t-addr, so let's make them private by sending them to a z-addr!

First, generate a z-addr:

```bash
$ ./src/dwcash-cli z_getnewaddress
ztbqWB8VDjVER7uLKb4oHp2v54v2a1jKd9o4FY7mdgQ3gDfG8MiZLvdQga8JK3t58yjXGjQHzMzkGUxSguSs6ZzqpgTNiZG
```

This is a z-addr that you can give to others in order to receive TAZ privately. The printable form of a z-addr always begins with "z" ("zt" for the testnet).

Your `dwcashd` wallet stores this address its corresponding secret `z-key`, that is used to spend value sent to the z-addr. It's also used to detect new incoming amounts on the blockchain. A z-addr is pretty large, so it's easy to make mistakes with them. Let's put it in an environment variable to avoid mistakes:

```bash
$ ZADDR='ztbqWB8VDjVER7uLKb4oHp2v54v2a1jKd9o4FY7mdgQ3gDfG8MiZLvdQga8JK3t58yjXGjQHzMzkGUxSguSs6ZzqpgTNiZG'
```

To get a list of all addresses in your wallet for which you have a spending key, run this command:

```bash
$ ./src/dwcash-cli z_listaddresses
```

You should see something like:
```json
[
    "zta6qngiR3U7HxYopyTWkaDLwYBd83D5MT7Jb9gpgTzPLMZytzRbtdPP1Syv4RvRgHeoZrJWSask3DyfwXG9DGPMWMvX7aC",
    "ztbqWB8VDjVER7uLKb4oHp2v54v2a1jKd9o4FY7mdgQ3gDfG8MiZLvdQga8JK3t58yjXGjQHzMzkGUxSguSs6ZzqpgTNiZG"
]
```

**NOTE:** *There is currently a known issue with the wallet in which value from newly imported keys may not display.* If you are encountering problems with the wallet, try stopping and restarting your node with the ``-reindex`` flag, as in the following command:
```bash
$ ./src/dwcashd -reindex
```

In order to send your TAZ from your t-addr to your z-addr, a process we sometimes call "shielding", we'll use the ``z_sendmany`` command.

First run this command to see your unspent testcoins:

```bash
$ ./src/dwcash-cli listunspent
```

You should see something like:

```json
[
    {
        "txid" : "2f977b5d7c85e38b280acdfbdd294bf535d581e9847467148bd8320702448efa",
        "vout" : 0,
        "address" : "tmHvgB85KTpQ9xBkG85PuM7WoNFYgAA9s42",
        "account" : "",
        "scriptPubKey" : "2102e4d695cb3426d1251f6d0c885c6fd49bf7c6e37204287b954ba8af8622f6b638ac",
        "amount" : 10.00000000,
        "confirmations" : 113,
        "spendable" : true
    }
]
```

Notice that this particular "UTXO" has a value of 10 TAZ -- yours may be different.  You can see the transparent address which you received (or mined) TAZ at.  In this example, it is ``tmHvgB85KTpQ9xBkG85PuM7WoNFYgAA9s42`` which we created and saved in ``$TADDR``.

Let's send this testcoin to your DeepWebCash address.

```bash
$ ./src/dwcash-cli z_sendmany "$TADDR" "[{\"address\": \"$ZADDR\", \"memo\": \"48656c6c6f20ceb221\", \"amount\": 1.23}]"
```

In this case, I'm sending 1.23 TAZ from my UTXO, to my z-addr.  I'm also sending a memo, which currently has to be specified as a hex string -- in this case it represents the string "Hello β!" in UTF-8, but can be any kind of message or raw data you want to include as part of the transaction (see our protocol spec). There is also an extra fee of 0.0001 TAZ for the transaction.

When creating a transaction involving private DeepWebCash addresses, the operation involves complex calculations (called a **JoinSplit**) which might take a minute or two depending on your hardware. It is producing a zero-knowledge proof.

When you submit the command, you'll see an operation id:
```
opid-ee858277-870b-4168-bcca-1efe2ceab248
```

To check if the operation has finished, enter this:
```bash
$ ./src/dwcash-cli z_getoperationstatus
```
```json
[
    {
        "id" : "opid-ee858277-870b-4168-bcca-1efe2ceab248",
        "status" : "executing",
        "creation_time" : 1473438276
    }
]
```

When the operation has finished, you'll see something like this:

```bash
$ ./src/dwcash-cli z_getoperationstatus
```
```json
[
    {
        "id" : "opid-ee858277-870b-4168-bcca-1efe2ceab248",
        "status" : "success",
        "creation_time" : 1473438276,
        "result" : {
            "txid" : "d91a6e9c0b7a7aebd22dd07f09a5f3009bd654169a7d771115933d1b06799ad4"
        },
        "execution_secs" : 51.94780444
    }
]
```

If you run many operations, you can use the command `z_listoperationids` to get a list of ids, and you can run `z_getoperationresult` which will return the status of completed operations just like above, and remove them from the result of future calls.

Congratulations!  The `txid` is the identifier for the transaction you just created and which has been signed and sent to the network.

Once the network has included the transaction in a block (at least one confirmation) you can check your balances and address to check that the value has been transferred.

To see the transaction which your DeepWebCash address just received:
```bash
$ ./src/dwcash-cli z_listreceivedbyaddress "$ZADDR"
```
```json
[
    {
        "txid" : "af1665b317abe538148114a45322f28151925501c081949cc7a5207ef21cb750",
        "amount" : 1.23,
        "memo" : "48656c6c6f20ceb2210000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000"
    }
]
```

To check the balance of the DeepWebCash address:
```bash
$ ./src/dwcash-cli z_getbalance "$ZADDR"
1.23000000
```

To check the balance of the transparent address, which started out with 100 TAZ.
```bash
$ ./src/dwcash-cli z_getbalance "$TADDR"
98.76990000
```

If you are a miner and all your mined testcoins reside at address ``$TADDR`` you would have a different balance result for the transparent address.  Currently, when sending TAZ involving coinbase transactions, you can only send to a single z-addr and any change is also sent to that address.  If the `z_sendmany` command  picked the UTXO shown above with 10 TAZ, it would consume the entire UTXO sending both the amount 1.23 and change of 8.77 to the z-addr.  So if the t-addr had started with a balance of 100 TAZ, it would be reduced by 10 TAZ and then a further 0.0001 TAZ for the transaction fee.
```bash
$ ./src/dwcash-cli z_getbalance "$ZADDR"
10.00000000
$ ./src/dwcash-cli z_getbalance "$TADDR"
89.99990000
```



# Sending Shielded Value

Once you've "shielded" your testcoins -- you have a `note` representing value stored at your z-addr.

Let's say you want to spend these notes and it just so happens you owe your friend for pizza.

Your friend's DeepWebCash address is: `ztcDe8krwEt1ozWmGZhBDWrcUfmK3Ue5D5z1f6u2EZLLCjQq7mBRkaAPb45FUH4Tca91rF4R1vf983ukR71kHyXeED4quGV`. Let's save that address to a shell variable for readability:

```bash
$ FRIEND='ztcDe8krwEt1ozWmGZhBDWrcUfmK3Ue5D5z1f6u2EZLLCjQq7mBRkaAPb45FUH4Tca91rF4R1vf983ukR71kHyXeED4quGV'
```

Let's send 1 TAZ to your friend:

```bash
$ ./src/dwcash-cli z_sendmany "$ZADDR" "[{\"amount\": 1, \"address\": \"$FRIEND\"}]"
opid-4eafcaf3-b028-40e0-9c29-137da5612f63
```

Tip: To enable logging of the z_sendmany command so you can better understand what it's doing, launch dwcash with this command `./src/dwcashd -debug="asyncrpc"` and check `~/.dwcash/testnet3/debug.log` for output beginning with the operation id

After waiting about a minute, you can check to see if the operation has finished and produced a result:
```bash
$ ./src/dwcash-cli z_getoperationresult
```
```json
[
    {
        "id" : "opid-4eafcaf3-b028-40e0-9c29-137da5612f63",
        "status" : "success",
        "creation_time" : 1473439760,
        "result" : {
            "txid" : "3b85cab48629713cc0caae99a49557d7b906c52a4ade97b944f57b81d9b0852d"
        },
        "execution_secs" : 51.64785629
    }
]
```

Congratulations, you've sent your friend 1 TAZ.  If your friend checks their balance, they should see the testcoins:
```bash
$ ./src/dwcash-cli z_getbalance $FRIEND
1.00000000
```

# Sending to multiple recipients

What if you want to send shielded funds to several people at the same?  You can use `z_sendmany` to do this, and if the recipient has a transparent address, they will receive their funds unshielded.

For example, let's say you want to send 1 TAZ to your friend at this address:
```bash
$ FRIEND1='ztcDe8krwEt1ozWmGZhBDWrcUfmK3Ue5D5z1f6u2EZLLCjQq7mBRkaAPb45FUH4Tca91rF4R1vf983ukR71kHyXeED4quGV'
```

You have another friend who is owed 0.5 TAZ at this address:
```bash
$ FRIEND2='ztrcaLUbaygyq3GAgFpwJWWi1VL8iouBE7skhSKbMk8XMK13RgWLbv8yqgFP76Q11uVN4e9oPjTGPnLnhAFu2opoUk8WtZZ'
```

Finally, you want to tip 0.02 TAZ to the baristas at your local coffee shop, who use this transparent address:
```bash
$ COFFEE='tmJSs4APR2S2SufAQJFTowLTocPaMDA3eu4'
```

You would run this command:
```bash
$ ./src/dwcash-cli z_sendmany "$ZADDR" "[{\"amount\": 1, \"address\": \"$FRIEND1\"}, {\"amount\": 0.5, \"memo\": \"48656c6c6f20ceb221\", \"address\": \"$FRIEND2\"}, {\"amount\": 0.02, \"address\": \"$COFFEE\"}]"
```


# Security Issues

Each release contains a `./doc/security-warnings.md` document describing
security issues known to affect that release. You can find the most
recent version of this document here:

https://github.com/deepwebcash/deepwebcash/blob/master/doc/security-warnings.md

Please also see our security page for recent notifications and other
resources:

https://dw.cash/support/security.html

