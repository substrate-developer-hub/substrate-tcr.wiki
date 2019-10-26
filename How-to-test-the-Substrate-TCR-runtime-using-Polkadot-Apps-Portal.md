The Substrate TCR runtime can be tested and used with the [Polkadot Apps Portal](https://polkadot.js.org/apps). This wiki walks through the steps needed to do that.

## Step 0: Load the custom type definitions into the Apps portal

Paste the following JSON in a file and load that file in the `additional type definitions` input in the `developer` tab of `settings` page of the apps portal. Click `Save`. 

This is essential for querying the state of the runtime as the types used are custom and the portal needs to know their details.

```json
{
    "Listing": {
        "id": "u32",
        "data": "Vec<u8>",
        "deposit": "Balance",
        "owner": "AccountId",
        "application_expiry": "Moment",
        "whitelisted": "bool",
        "challenge_id": "u32"
    },
    "Challenge": {
        "listing_hash": "Hash",
        "deposit": "Balance",
        "owner": "AccountId",
        "voting_ends": "Moment",
        "resolved": "bool",
        "reward_pool": "Balance",
        "total_tokens": "Balance"
    },
    "Poll": {
        "listing_hash": "Hash",
        "votes_for": "Balance",
        "votes_against": "Balance",
        "passed": "bool"
    },
    "Vote": {
        "value": "bool",
        "deposit": "Balance",
        "claimed": "bool"
    },
    "TokenBalance": "u128"
}
```

## Step 1: Initialize the TCR

The TCR runtime needs a one-time initialization so that the token and admin role can be assigned to an account. Once this is done, the token becomes usable and the TCR config can be set (again) using this account.

To initialize the TCR, call the `init()` function under the `tcr` extrinsic section in the `Extrinsics` page of the Apps portal. See the following screenshot for reference.

![Initialize TCR runtime](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/init.png)

Once the TCR is initialized, transfer some tokens to another account from the account used to initialize the TCR. We need the token with at least 2 accounts so that they can be proposers and challengers (as the same account cannot be used to `propose` and `challenge` the same listing item).

![token transfer](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/token-transfer.png)

Also, transfer some of the native token using the built-in `Balances` module to the other account (`Bob` in this case) so that it can submit transactions.

At this point, we have the initial configuration of the TCR set. We also have 2 accounts (`Alice` and `Bob` in this case) with enough of both the TCR token and native token in their wallets. We are good to go with the curation game.

## Step 2: Propose a listing

Under the `tcr` extrinsic section, select the `propose` function. Enter the listing data as hex encoded byte array of a string and the deposit for this listing. You can use the [online hex converter tool](https://codebeautify.org/string-hex-converter) for getting the hex value of a string. Make sure to prepend `0x` to the hex value before you add it as the input to propose function. Click submit.

![propose](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/propose.png)

Once the transaction is finalized, the `Proposed` event will be emitted and it will show up as a toast notification on the top right corner of the portal.

## Step 3: Challenge a listing

Once a listing is proposed, it can be challenged. Select a different account (as the same account cannot challenge its own listing) and call the `challenge` function. The `listing_id` input is the 0 based index of the listing map stored in the runtime storage.

![challenge](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/challenge.png)

Once the transaction is finalized, the `Challenged` event will be emitted.

## Step 4: Vote

Once a listing is challenged, it can be voted on. Call the `vote` function with the `challenge_id` of the listing and some deposit as stake for the vote. You can see the `challenge_id` by querying the listing details in the chain state page of the portal.

![query-listing](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/query-listing.png)

The Yes/No drop down is for selecting whether you support the listing's addition to the registry or not. This is the vote value.

![vote](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/vote.png)

The vote function will also emit a `Voted` event when finalized.

## Step 5: Resolve

After the commit period for the listing has passed (4 mins for this runtime, can be changed), the listing can be resolved. Use the `resolve` function with the `listing_id` as the input.

![resolve](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/resolve.png)

The resolve function calculates the for votes and against votes and marks the listing accepted/rejected based on that.

The resolve function will emit two events - `Resolved` for the challenge and `Accepted` or `Rejected` for the listing.

## Step 6: Claim reward

Once a challenge has been resolved, the voters can claim their reward using the `claimReward` function. It takes the `challenge_id` as the input.

![claim](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/claim.png)

This will emit the `Claimed` event when finalized.

That's it. This completes the curation flow for a listing.

## Queries

You can use the `Chain state` page of the portal to query other items too. See the following screenshots for reference.

### Challenge

![query-challenge](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/query-challenge.png)

### Vote

![query-vote](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/query-vote.png)

### Poll

![query-poll](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/query-poll.png)

### Token Balance

![token balance](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/query-token%20balance.png)

### Listing Hash

![query-listing hash](https://raw.githubusercontent.com/gautamdhameja/substrate-tcr/master/assets/query-listing%20hash.png)