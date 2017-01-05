This wiki page documents the Liquium Mobile Library, its functions and attributes.

# Account

```
liquiumMobileLib.account
```

This attribute contains the hash of the Ethereum account of the user which will be the used for interacting with the contract.

# Private Key

```
liquiumMobileLib.privKey
```

This attribute contains the private key of the Ethereum account of the user which will be used for interacting with the contract.

# Set Delegates

```
liquiumMobileLib.setDelegates(organizationAddr, categoryIds, delegates, cb)
```

This function sets the delegation of votes for the address of the user.

## Parameters

`organizationAddr` - The Ethereum address of the Organization Smart Contract.

`categoryIds` - Array of integers which represent the ids of every one of the categories in which we want to delegate our vote.

`delegates` - Array of Ethereum addresses of the Delegates Smart Contracts which represent the delegate chosen for every category id.

`cb` - Callback function.

## Return

`txID` - The transaction hash of the Ethereum transaction invoked.

# Vote

```
liquiumMobileLib.vote(organizationAddr, idPoll, ballots, amounts, cb)
```

This function allows the user vote.

## Parameters

`organizationAddr` - The Ethereum address of the Organization Smart Contract.

`idPoll`- The id of the poll in which we want to vote.

`ballots` - Array of option ids which represent every one of the options in which we want to vote (for range voting purposes). If range voting is not needed `ballots` can be an array with only one option id.

`amounts` - Array of amounts of vote that we want to apply in every one of the selected options. If range voting is not needed amounts should be: `[web3.toWei(1)]`.

`cb` - Callback function.

## Return

`txID` - The transaction hash of the Ethereum transaction invoked.

# Add delegate

```
liquiumMobileLib.addDelegate(organizationAddr, idPoll, ballots, amounts, cb)
```

This function adds the user as a delegate.

## Parameters

`organizationAddr` - The Ethereum address of the Organization Smart Contract.

`name` - The name that the user wants as delegate.

`cb` - Callback function.

## Return

`txID` - The transaction hash of the Ethereum transaction invoked.

# Set delegates as delegate

```
liquiumMobileLib.dSetDelegates(organizationAddr, idDelegate, categoryIds, delegates, cb)
```

This function sets the delegation of votes for the address of the user when he's a delegate.

## Parameters

`organizationAddr` - The Ethereum address of the Organization Smart Contract.

`idDelegate` - The id of the delegate in this Organization.

`categoryIds` - Array of integers which represent the ids of every one of the categories in which we want to delegate our vote.

`delegates` - Array of Ethereum addresses of the Delegates Smart Contracts which represent the delegate chosen for every category id.

`cb` - Callback function.

## Return

`txID` - The transaction hash of the Ethereum transaction invoked.

# Vote as delegate

```
liquiumMobileLib.vote(organizationAddr, idDelegate, idPoll, ballots, amounts, cb)
```

This function allows the user vote when he's a delegate.

## Parameters

`organizationAddr` - The Ethereum address of the Organization Smart Contract.

`idDelegate` - The id of the delegate in this Organization.

`idPoll`- The id of the poll in which we want to vote.

`ballots` - Array of option ids which represent every one of the options in which we want to vote (for range voting purposes). If range voting is not needed `ballots` can be an array with only one option id.

`amounts` - Array of amounts of vote that we want to apply in every one of the selected options. If range voting is not needed amounts should be: `[web3.toWei(1)]`.

`cb` - Callback function.

## Return

`txID` - The transaction hash of the Ethereum transaction invoked.


