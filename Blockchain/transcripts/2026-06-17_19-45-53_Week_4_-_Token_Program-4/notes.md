# Week 4 - Token Program-4

## [00:00]
So you are interacting with system program, but the last field over here program ID, which
is the token program ID, the token contract program ID is the last field that is sent
over here, which is the owner of this account, this program ID is basically means the owner
of the account public key of the program to assign as the owner of the created account
the new account is made, the mint account, when you call system program dot create account,
## [00:30]
the newly created accounts, where did it go?
The newly created accounts owner is actually the token program and not the system program.
So when I create mint from token program for that account, does ownership shift?
No.
So as I answered, ownership from the get go is the token program and not any other program.
So can we have different ATA for different tokens?
Yes, you do have different ATAs for different tokens.
I have one ATA for my USDT, I have one ATA for my USDC, I have one ATA for my Trump coin,
so on and so forth.
## [01:00]
How phantom and others make money since they have to pay fee to RPC server?
Like a sidetrack question, but they make money on swap fee is your standard answer.
If you click on swap and try to convert one token to another, let's say convert, you know,
one sold to some 85 USDC, when I click on swap, they take some money in the middle.
This is basically one, this is sort of basic only, honestly, we haven't yet even looked at the contracts or any code, right?
I'm going to explain it.
## [01:30]
The architecture is very weird.
The data model on Solana is very weird.
If I would show you the same thing on Ethereum, you would feel a little less, you know, overwhelmed.
But Solana data is stored very weird, which is why you know, if my address is very similar to some important address, funds, then can I use that to somehow to my benefit?
Yes, there is this specific attack vector, I forgot its name, but basically people will send you random transactions on your wallet, you know, something like this, random, you know, simple, simple transactions, where the first three letters and the last three letters of their public key are very similar to your friend's public key.
## [02:00]
So what might happen is your friend might tell you that you might go here, you might say, ah, this looks like my friend's public key, copy it, paste it and send it some money, there is this is a specific attack vector, I forgot its name, I have my Ethereum wallets where people have, you know, sent me random transactions, where the starting four and the last four public key accounts, you know, whatever digits look very close to mine.
## [02:30]
Um, and you have basically almost very close to being attacked by something like this.
Uh, so yeah, that's the only way you can use, you know, um, this as an attack vector, um, please experience our class.
All right.
Um, can I proceed to the next set of slides guys, I think it's, it's already two hours, what the hell?
Can I proceed to the next set of slides?
Yes or no?
I mean, are you selecting no?
## [03:00]
No, because you want the class to end, I mean, it's gotten lesser now, it's at 63%.
Um, so I will do another poll, do you want, should we end the class?
Yes or no?
Um, should we end the class?
Yes or no?
I think that's why you're selecting no, okay, 50 yes 50 no.
Um, math is not mathing 50% are saying no.
Um, so I guess then the majority wants to do Q&A.
Um, and 50% 50% want to leave and I'm assuming some 20, 30% wants to do Q&A, that's fine.
## [03:30]
Um, there are a lot of slides to go through.
I will try my best, I don't commit to this, but I will try my best to create a, an offline video where I try to explain this, you know, in a slightly simpler fashion.
Um, just like I did with Express, you know, back in cohort two, um, and hopefully complete the slides.
If I don't, then we will complete everything from here to here in the next class.
Um, this was a simpler class in cohort two, um, slides are repeated.
## [04:00]
Um, so you know, uh, I'm unsure why cohort two people were able to do it or the last cohort, whatever were able to do it and not you guys, probably because they did Ethereum first, maybe.
Um, and then we reached here, I think I could be wrong, but I think in the last cohort first we did Ethereum and then we reached here.
Um, either way, I will try my best to create an offline video this week for it.
Um, if not, then next week we'll start from here and go to the end.
I will open it up for Q and A now.
Um, and you know, officially the classes sort of over, um, um, um, key class early on Sunday.
## [04:30]
So you have stuff to on Monday.
Okay.
I can do a poll and decide on mine.
Honestly, I'm very free.
So I'm happy doing it earlier.
Um, will there be different private key for each account?
Also, please explain the public key for, okay.
To answer your first question.
Um, yes, for every mint account, this one right here, there will be a different private key.
Associated token accounts are PDAs, and PDAs don't have a private key.
So this, this, this, and this will not have a private key.
## [05:00]
This guy will have a public key, will have a private key.
By the way, I probably have a few videos on, on YouTube on, you know, um, like the Slana
Peles where I cover, uh, not the token program, but PDAs that might help you guys if you felt
a little overwhelmed today.
Um, what was your second question?
Also, please explain all the public keys for account creation, et cetera.
And the respective private keys we discussed for creating the token.
Also, please explain all the public keys for account creation, et cetera, and the respective
private keys we discussed for creating the token.
## [05:30]
Okay, when you are creating a new token, um, the first thing, let's just go through that
one more time.
The first thing you do is you create a new account on chain, which has 82 bytes reserved.
You put the exact amount you need to on the Slana blockchain for having 82 bytes reserved, which is,
you know, 0.00146, whatever that number is, Lamport's.
And that is initialized to a bunch of empty values.
## [06:00]
That's it, you have become an account.
Then the next thing you do is you interact with the token program and tell it that this is a token,
whose mint authority is this, decimal is this, is now initialized to true, free authority is this, so on and so forth.
So if you remember the code that I showed you a while back, there's this function called create mint,
which notice calls two instructions in the first transaction.
It talks to the system program to create the new account.
It also calls this create initialize mint to instruction, which basically means this specific
## [06:30]
instruction would create, um, you know, would, would basically create an instruction for minting the
token, basically this second thing over here.
So I showed you two calls. The Solana web3js library actually does both of these calls together
in the same transaction. You'll understand this a little bit more when we reach the slides on
instructions versus transactions. But if you look at this, just to create the mint on chain,
you have to do two things, initialize an account on chain, which has some data,
## [07:00]
and talk to the token program to, you know, do certain things in which case, in this case, you know,
send it, okay, this is going to be the mint authority. These are going to be the decimals.
This is going to be the fee authority. This is the person who's going to pay for creating the mint
account. This is going to be the number of decimals. This is going to be the mint authority is going to
be the fees authority. And the program ID or the owner is just the token program.
Once you do both of these things. So the first thing that I did, which was, you know, creating a mint
## [07:30]
account, I do have its private key, its private key becomes useless. As soon as this transaction goes
on chain, because this specific newly created accounts owner is not the system program, but the
token program ID, the token program, this program right here is the owner of this mint account. And
only the owner of an account can debit Solana from it, can change data. Most of our accounts that we
## [08:00]
have, this is the Trump wallet, its owner is the system program. The system program owns most of the
accounts that you and I have. But when you start to create new data accounts, a lot of times they are
not owned by the system program, but owned by in this case, the token program. So now its private key
is useless because the token program doesn't care about the private key or, you know, doesn't really
check in the future. Are you signing this transaction using this private key? The only way to change
data in here is if the mint authority actually updates this data, you know, signs the transaction of,
## [08:30]
you know, talk while talking to the token program to update any data in here. So now the Trump token
account has become a mint account, the data inside and the lamp ports inside can only be
decreased or the data can be changed. If the mint authority signs the transaction,
it will have no value for the signing. So even though I did have the key pair,
the private key of this newly created mint, it is useless as soon as I change the owner of that
## [09:00]
newly created, you know, account to be the token program. And it's no longer, you know,
the system program, only the system program can actually update, decrease the lamp ports or update
the data in an account. The system program can only do that if that account is owned by the system
program. Our accounts are owned by the system program. Mint accounts are owned by the token program.
After you do this, you officially have a token in the market, which has zero supply.
## [09:30]
No one has that token even though it exists. It's like INR has been introduced as a currency,
but no one holds INR. To actually hold INR, what you can do is whoever is the mint authority of that
token, which in this case for Trump, we set it to the Trump wallet, which is, you know, this wallet over
here, which is the same thing as this wallet over here. What he can do is he can create an associated
token account for himself. Now this newly created associated token account does not have a private key.
## [10:00]
Why? Because it's a PDA. What are PDAs will come to later. But this private key became useless
after the token was created. This doesn't even have a private key. This person can call a mint to
instruction on the associated token program to actually mint new tokens over here. So Trump will
get 1000 more tokens. Trump will get 1000 more tokens. The supply field over here will go up by 1000.
And then he can decide how to distribute them amongst his followers, so on and so forth. So he will first
call create associated token account to actually create this account. And then he will talk to the token
## [10:30]
program to actually call the mint to instruction on the token program to mint new tokens over here. So
ATA program, as you saw a while back, this one right here has an instruction called create associated token
account. Token program, we can open it very soon, has this instruction called mint to that lets you mint
this token to a specific associated token account. So these are the two steps you have to follow to
## [11:00]
provide yourself the initial supply. So the accounts that were created are mint account,
associated token account for myself. This is the normal Trump wallet. And these are three programs that
we're interacting with. There are many programs on the Solana blockchain. We are interacting with just
three right now. It's the same as the diagram over here, every mint can have multiple associated
token accounts based on which user is stored on the supply of the user.
So when phantom requests USDC in exchange for Sol, we're essentially doing a trade, sort of, and yes,
## [11:30]
you are, you know, paying phantom some fee. Are there any jobs in Solana crypto anymore? There are, I mean,
a few days ago, Chaitanya got placed, last super devs, four, five people are placed. There are, it's a very niche
field though, like it's not as you know, the number inbound is still enough for us, but probably not for, you know,
most recruiters, because we are in this network. I'm very involved with Solana, but I don't know if that's
a, you know, true for most recruiters or most colleges, for example. Suppose I'm a validator,
## [12:00]
I'm running a validator on mainnet, and I also run it on devnet. Okay, I answered this one, right?
The benefit of running it on devnet are, one, devnet validator is not very, does not, is not as CPU
intensive as a mainnet validator. Two, as I said, you get reputation, that's it. You know, if you've been
running a devnet validator for a really long time, you can show the world that I'm running this on
devnet, and you know, I want to do it on mainnet, give me some of your stake. For that, you have to
understand what stake is. But reputation is the only reason. If you run a devnet validator for five
## [12:30]
years, you can tell people that I can stably run a devnet validator. Hence, I can stably run a
mainnet validator. Give me your Solana as stake. That's the only reason to do it. The example happened on
15th of Feb, somewhere around that. I don't know if I'll express, I just can't proceed further. Sort of,
a little bit of challenges, but you know, go to the web dev code quickly. But yes,
it'll be a little challenging, as we now slightly, you know, start to read some code.
## [13:00]
Building 2.3 projects will help remember and clear the confusion. Probably that is why I really
wanted to jump to these steps of, you know, creating a token and then its equivalent code in JavaScript.
If we go through these two slides, then yes, we should be able to sort of, you know,
basically interact with the Solana blockchain and actually for what is happening over here.
Create yourself a new wallet. Set the, you know, the network that you're talking to as devnet.
## [13:30]
Airdrop yourself some Solana. Some of you will face issues here. So if you can go to the faucet and
airdrop yourself some Solana. Check your balance. Do you have one soul? Yes, I do.
Create a new token mint. SPL token create token is a single command that you have to run that will
create a new token mint account on chain. Again, this is one way to do it through the terminal. You
can do it in JavaScript, Python, many languages. Once you run this command, it will give you a response
like this. It will tell you that it's a new mint with these many decimals. So it basically got
interacted with the system program, interacted with the token program, created a new mint for you on
## [14:00]
chain. This is the public key of that mint. You can actually open that mint on explorer.solana.com,
this public key over here and see that it's a new token. It doesn't have a name, doesn't have an image,
doesn't say herkira token, but there is a token with the supply set to zero that has been created on chain.
Then what was the next step?
Check the supply of the token. You can also run this command. You can also see it on this explorer.
The supply, of course, initially will be zero. Then you create an associated token account for yourself.
## [14:30]
SPL token create account will create a new associated token account, give it the mint of this, you know,
newly created token, and it will create your ATA over here. Of course, the ATA will have the supply
as zero initially. But what you can do after that is mint yourself some tokens by again calling SPL
token mint. Now, when you're running these CLI commands, what is happening is you're interacting
with the right programs, you know, and signing the, you know, every transaction with your private key,
## [15:00]
where your private key is created by the first command. When you call sonakojijanio, it creates a new
public-private key. It stores the private key somewhere, you know, in your machine. And that is
why every transaction that you're doing here is being signed and broadcasted to the blockchain. And
hence, you know, if you follow these steps, you can mint yourself some tokens and you can actually see
that now I actually hold 100 tokens. And even if you open that specific wallet in Phantom on DevNet,
you will see that, you know, I have this much sold because I spent some sold to create the token.
## [15:30]
So my sole amount went down. And this unknown token, which is the token that we've just created,
I have 100 of those. Now, how do I change unknown token to Harkirat token? How do I change the image
over here? Something that will come in the upcoming slides. But basically, the steps that are mentioned
over here are the same steps that we followed in the slides a while back. And you can do the same
thing. The only place where you will find some issues is airdropping yourself some Solana. And then in
terms of other projects, there's like token launch, but it's a very common project. It's like the
## [16:00]
assignment at the end of this. So that will probably help you as well.
What if I will usually see my friend instead of Publiki, I use ATA Publiki, what happens?
This guy will probably warn you, they probably check is this right wallet or not. But if you send it
to a random wallet, you click on send, unfortunately, you know, what this is Ethereum, but you get the
idea if I have a Solana wallet, and if I send someone's soul, you know, this one right here, if I click on
## [16:30]
send, select Sol, and you know, select an address, and if the address is incorrect, I'm screwed.
Of course, Phantom does a bunch of checks to ensure it looks like a legitimate address.
I don't know if they do the same checks on PDAs, maybe they don't. And then most
probably if you send it to a PDA, it'll just reach the PDA and you're screwed. That money sort of
logged in the PDA. Now, whatever program owns that PDA, might write logic to be able to pull out
that funds, or those funds are lost forever. Oh, yeah, yeah. I mean, that I know. I mean,
## [17:00]
you can on CMS, even after expiry, see the course. Even if you get a refund, you can actually see the
course on app.exe.com. But you know, from time to time, I run a script to remove these entries from
the database. And that's how it's cleaned up. It doesn't happen immediately. It's a manual step that
I have to do that I haven't done in like a year. So that's why you have access to the course,
even after you have, it has expired. Why ATA doesn't have private key? Because it's a PDA,
## [17:30]
and what are PDAs, why they are used is something we'll get to when we reach the PDA section.
But any PDA does not have a private key. Why is an ATA a PDA? And why do PDAs don't have a private
key is a discussion for later. If Trump decides to mint billions of tokens, we'll make a lot of money
out of it. I mean, yes and no. Number one, Trump tokens mint authority has been set to null. So now,
even if he wants to, he can't. So if you look at the Trump tokens, you know, whatever. Contract
address, if you look at the mint authority, create a authority. Let's see, let's go back here. Seems
## [18:00]
like they still have a mint authority. Seems like he could actually print billions of tokens. Let's run
the curl command again on minnet for Trump's token. And let's see what the mint authority is set to.
passed. So for the Trump token, freeze authority, null, mint authority, null. So the mint authority has
## [18:30]
been set to null. So you can be sure what he wants to print. If it does, then there's a whole different
discussion on liquidity and, you know, how he can sell so many tokens. And the answer is yes,
he can make some money, but not a lot of money because, I mean, the market would realize that
he has printed a gazillion Trump tokens and, you know, people would pull the liquidity out from
AMMs. And, you know, even if he wants to sell, no one will be able to, willing to buy.
## [19:00]
He would want to sell, but no one will be able to, willing to buy the Trump token. And hence, you know,
he won't be able to sell, you know, all of them at the current price. If the current price is $3,
it's not like he can get infinite money. It's not like he can, if he prints a billion Trump tokens,
he can get $3 billion. Then he would just print 20 billion Trump tokens and, you know, get 20 billion
into $3 from the market. He, of course, can't do that because when you're selling a token,
you're actually buying it from someone and no one will be available to buy, to buy your token.
If everyone knows, you know, okay, the Trump token is being printed so much,
## [19:30]
whom it is, token program codes, how does it update it? Not as often the Solana, you know,
not the foundation, it's actually like everyone, basically everyone can vote, but generally, you
know, the foundation sort of created the first set of codes. And if there's any update that needs to
happen, which happens from time to time, like token program was updated. There's a new token 22
program, but that happens with a lot of discussions. And, you know, now there are many clients of Solana.
So like Agave is one, but Fire Dancer is another one. And the third one,
Bison in Golang. Right now, these two are being used. But basically,
## [20:00]
now Solana is becoming too decentralized, by which I mean, there are also different Solana code that
you can run. There is one normal Solana validator code you can run. There is another Solana validator
code in C. There's another Solana validator code in Golang that you can run as a validator. And then,
only if all three of them implement the new system program, will it actually reach, you know,
everyone or whatever become the adopted one. And hence, there's like a lot of processes to change
something like that. What is the size of an ATA? So the size of an ATA is 102 bytes. So if you look at
## [20:30]
the last slide here, it's 100. Sorry, the second last slide here. If you add these are 165 bytes. Why?
It has to store who is the mint? That's 32 bytes. Who is the owner? That's 32 bytes. The amount of,
you know, that specific token that the user has, that's eight bytes.
Delegate, which is, you know, as I said, something which basically stores, if you want to delegate
## [21:00]
your tokens to someone else, which means allow someone else to spend your tokens,
they're publicly stored over here. It's not 32, it's 36, because it's optional. And if you ever want,
if there's something that can either be null or something, it takes four extra bytes for it.
That is why it's 36 and not 34. State, this is interesting. This, when it's initialized,
it means you can have that token when it's frozen. It means USDC has frozen your account.
So basically, if there is a North Korean hacker who hacked Jupiter and pulled their USDC,
## [21:30]
Jupiter can talk to the Circle company and tell them that this public key has hacked USDC. The
Circle people can actually freeze this specific USDC. That depends on whether or not that token has
a freeze authority. So the Trump token has freeze authority set to null. So no one can freeze
your Trump token. If you have X Trump token, you will always have it. But USDC
has a freeze authority. If I do the same thing for USDC, I think it might not have a freeze authority.
## [22:00]
But USDC definitely does. I think USDC does as well. But USDT does as well. Let's try it for USDT.
For the Trump token, freeze authority was set to null. For USDC, do you think there's a freeze authority?
Do you think there's a mint authority for USDC and USDT? What do you think? We learnt about stablecoins last week.
Do you think there is a mint authority for USDC and USDT? There is a mint authority. There is a freeze authority.
## [22:30]
So USDC and USDT can actually be printed as many as they want. This is by design.
Because more people might want to send 2 million dollars to Tether and Tether will then mint new USDT for them.
And they might want to burn it and then they might want to return them the USDT.
So the supply of USDC and USDT changes over time based on how much people are sending circle in their bank account and minting new USDT or USDC from it.
So yes, they have a freeze authority and a mint authority. Although, you know, that's the size basically. Sorry. To answer your question, the size is 165 bytes.
## [23:00]
What is mint authority and freeze authority? Okay, I hope I answered that. Mint authority is someone who can mint the token in case of Tether. That's this public key.
So this public key can actually create more of the USDT token if they want and send it to themselves, to someone else.
The freeze authority is someone who can actually freeze your tokens if they want, which some tokens are slightly centralized that way. USDC and USDT are good examples because they work with the government.
## [23:30]
And from time to time, the government will tell them that this account will freeze the USDT because he's a hacker or he's a tax evader. And hence, they have to comply because, you know, USDC and USDT both work very closely with the government because they have bank accounts. If they don't work with the government, the government will, you know, freeze their bank accounts.
How to outgrow a younger blockchain, if you prepare a longer chain, you can focus on a younger blockchain.
Yeah, I mean, I think we've discussed this before, you can outgrow a younger blockchain, but you need to have 51% of the network, then you can.
## [24:00]
Very hard to get 51% of the network, which is why no one was able to do it. But you can if you have, you know, infinite compute, then sure, you can do whatever you want.
I'm not part of Super30 online, but I want to join the latest bootcamp. I'm going to join this.
You are in the latest bootcamp. I think you meant Super30. That's the whole process. Interview, then everything will happen.
All right, more questions.
Which RBC allows get devnet sole method?
## [24:30]
I think you're calling the wrong method. It's request airdrop. So if I call, you know, method request airdrop with no parameters, I think that's the right method.
So request airdrop with, I think the public key has, of course, has to be there.
In my parameters, I sent the wrong parameters. It expected a U64 key. Request airdrop for this public key and how much airdrop you want.
## [25:00]
That needs to be the second parameter. That's the right RPC method and not get a devnet sole.
Where to store metadata when creating a launchpad? On IPFS? On S3? It doesn't matter. S3 works. I know it's centralized, but you know, everyone does it.
So I would just look at the biggest tokens or NFT collections. They're all on S3. So S3 works.
I don't have any detailed videos because it's very ad hoc, but we might announce this one on YouTube. So when that happens, you just look out for that video.
## [25:30]
So visibility will come whenever I release the video. It's supposed to happen tomorrow, but I haven't yet
recorded it. So whenever I record, I'll let you know. Super devs is like probably not for most people here based on the polls.
So you can probably try for the next one. You can try for the other Mountie that we have, which is on 15th.
But super devs might be a little, it's like very competitive. I already myself know 25 really
## [26:00]
good slant developers who probably are going to apply. So it'll be a little hard, probably no name
for that. But you can give the quiz. Yeah, I'll do this video again. Hopefully, you know, I'll give you the
cohort 2 video where we've covered the same thing. But a little less ideal the ratio today. I don't know if I'm
teaching bad or, you know, we got to this a little too quickly or because we're not coding at all.
So, you know, it's like a lot of theory. Let's change that. I'll do a bunch of polls and we can
decide. But if we do understand this and the journey from here becomes easy. So happy to cover the token
## [26:30]
program like two, three more times. Probably rather difficult programs to digest. And then once we,
I think this, yeah, it's probably a fairly big checkpoint. If you can understand the token program,
actually, like when you understand terms like PDAs, then, you know, any other program is like as
complex as this. Maybe that's not true. But like a little bit of math and, you know,
DeFi contracts. But other than that, they're like pretty similar. So let's aim to understand the token
program well before we proceed any further. And you know, there'll be a bunch of front end that we'll
## [27:00]
do wallet adapter, things like these. They'll be fairly simple to understand. Only thing is React will be a
prerequisite, which hopefully you guys already know. But you can end it here. It's log monologue.
Let's try to spend more time on the token program before we proceed any further. With that, we'll
end it. I'll see you guys next week. Have a good night, guys. Bye bye. Sorry for the late class.
