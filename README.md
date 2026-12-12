# Crypto Support Reply Samples
Sample replies to common wallet and exchange issues, written by Chandrakiran. Drafted by me and refined with AI feedback.

## 1. Stuck transaction
> *"I tried to speed up my transaction yesterday and now I have two pending transactions. The first one is still stuck and I can't send anything else. What did I do wrong?"*

**Reply:**
You haven't done anything wrong, and your funds are safe. Transactions are processed in order, so when the first one is stuck, everything after it waits behind it. To clear it:
1. Open your wallet's activity and find the oldest pending transaction.
2. Use "Speed up" with a higher fee, or "Cancel", on that one. Both resend it with the same nonce, which replaces the stuck one.
3. Once it confirms, your second transaction will go through.

If it's still stuck, send me the network and both transaction hashes and I'll look into it. I can't promise an exact time, but it usually clears within minutes once the fee is high enough.

## 2. Phishing DM, wallet connected but nothing signed
> *"Someone DMed me saying they're from your support team and asked me to 'verify my wallet' on a website. I connected my wallet but didn't sign anything. Am I safe?"*

**Reply:**
Connecting a wallet without signing anything can't move your funds, so nothing has been taken. That message did not come from our team, and we never ask you to verify a wallet. The site does know your address now and may target you with more scams, so please:
1. Disconnect the wallet from that site in your wallet's connected-sites settings.
2. Check your token approvals and revoke any you don't recognise.
3. Reject any signature request you didn't start.

Please send me the sender's username and the site address so I can report them. From now on, don't open links from anyone who messages you first.

## 3. Seed phrase shared with a scammer
> *"Your agent on Telegram said he could check my wallet if I send my 12 words. Here they are: [12 words]. Please fix my balance."*

**Reply:**
Thank you for telling us right away. That person is not from our team, and no one on our team will ever ask for your seed phrase. Because you've shared it, anyone who has those words can empty that wallet, so please treat it as compromised and never use it again. Right now:
1. Create a new wallet on a clean device and write the new seed phrase on paper.
2. Move your most valuable assets to the new wallet first, then the rest.
3. Never share the new seed phrase with anyone, including us.
4. Send me the scammer's Telegram username so we can report them. I'm also escalating this to our security team.

If anything has already been taken, I'm sorry to say stolen funds usually can't be recovered, so be wary of anyone who offers to get them back for a fee.
