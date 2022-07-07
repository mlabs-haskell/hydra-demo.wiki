# Issue we faced

## Lack of Contract Monad

One of the first hurdles, for a Cardano L1 DApp developer, is to get used to the lack of Contract monad to handle the off-chain code.

Transactions can be built through Cardano-api, which is not too hard to do, but definitely something that might be unfamiliar at first. The [Tx](https://github.com/mlabs-haskell/hydra-demo/blob/master/src/HydraRPS/Tx.hs) module can serve as a reference on how to build these transactions, in there we have gathered some utility functions that we use to build our transactions.

However, while lack of familiarity with Cardano-api is somewhat of a secondary concern, a deeper issue arises when trying to write tests for a Contract that is meant to exist inside a head.
While there are tools that allow you to easily run tests inside the head, they are not yet well documented, and don't provide the same ease and flexibility of something like Emulator.Trace, this might lead to a situation where we still end up writing Off-chain code in the Contract monad, just to have an easy way of testing and debugging our contracts.

Another consideration to make here, is that we may want to implement our contracts differently if we only mean them to run in a head. A simple example of this has to do with accounting for fees. In the RPS game we implemented, our contract checks that the user that is trying to claim a pair of utxos representing a round, is paying the ada to the correct user. On L1 the contract might have to account for the fees being deducted from the total amount of ada that is being claimed, but inside a hydra head there would be no such fees.
In this example a contract that is only meant to run inside a hydra head could disregard fees completely, while a contract for L1 might want to account for them.

## Lack of tools to interact with the head

Another potential blocker is the lack of tools like chain-index or oura inside a head. Because of this DApp developers might have to re-implement some functionalities they have taken for granted before.
One example of this, deriving from the lack of chain-index, is the fact that a DApp should keep it's own DatumCache around, by maintaining a map of `DatumHash` to `Datum` around that it updates every time it sees a transaction appear in the head, and that transaction is then confirmed in snapshot.
This adds quite a bit of extra complexity, however this functionality could relatively easy be implemented in a separate module that is then shared between DApps.

## Validation errors inside the head are encoded

This is a minor pain point, as there is an available workaround, but errors thrown by a validator or minting policy inside the head, currently need to be manually decoded (this can be done by using `debugPlutus` from `Cardano.Ledger.Alonzo.TxInfo`).
Having the errors reported in human-readable form would greatly improve the experience of developing the contract inside the head.

