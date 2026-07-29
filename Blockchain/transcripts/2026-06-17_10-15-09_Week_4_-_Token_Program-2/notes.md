# Week 4 - Token Program-2

## [00:00]
Then I will get rid of my, you know, 50 USDC.
But I have these scam tokens.
Pooh coin.
I have 33,000 Pooh coin.
Which is like, you know, I don't want Pooh coin.
It makes no meaning.
So I can always delete this account.
Reclaim back some soul.
Specifically, you know, whatever is the amount of soul that is needed to store an ATA on chain.
That would depend on ATA and the store which we'll come to eventually.
But that's the high level of how data is stored on chain.
Only 76% understood.
I will complete this slide.
## [00:30]
And then we'll do a bunch of, you know, Q&A.
To understand how a token is created on chain, let's go through it step by step.
Let's say this is the Solana validator on the Solana blockchain.
It has many smart contracts, many programs that people have written over the years.
One such program is called the system program.
One such program is called the system program.
It comes inbuilt with the Solana validator.
## [01:00]
It is not something that was deployed later.
It comes inbuilt with the Solana validator.
One smart contract that is, you know, inbuilt in the validator code itself.
Specifically for tokens, there are two programs.
Two smart contracts.
Who has written this?
The foundation wrote this back in the day.
## [01:30]
They follow a specific guideline.
It is very well audited.
Everyone accepts this to be the token program on Solana.
If you want, you can launch a new token program.
But no wallet will adopt it.
And hence, you know, no one would use your token program.
This is the token program that the Solana Foundation, whoever wrote back in the day and is adopted by all wallets.
It is considered that this is how you own one USDT on the Solana blockchain.
Whatever this token program logic says.
## [02:00]
There's a third one.
Associated token account or associated token program will come to what this is.
But let's say Trump wants to launch a token today.
Trump wants to launch a new token today.
What Trump will do is,
First of all, Trump needs to create this mint account.
What did we say?
Launching a token is the same as creating a mint account on the blockchain.
Creating a new mint on the blockchain.
Meaning, a new token is made.
This mint, who can print this, will be stored in this account.
## [02:30]
This account has the authority for minting new tokens.
For creating new tokens in supply.
So the only thing you have to do,
if you're launching a token on the Solana blockchain,
Is create a new account.
A new account to create a new account.
Har kirat, can I go here on phantom?
Click on plus and create a new account.
I'm also creating a new account.
Yes, but the new account that you're making needs to have some space in it.
You want to store things like,
What's the name of this is USDC?
## [03:00]
Who's owner of this is Trump?
Who actually has the authority of creating new USDCs?
Or new Trump coins.
The Trump wallet, right?
So, when you call the...
When you want to create a new wallet on the blockchain,
If I go over here and create a new wallet,
That is the same, that is pretty simple.
Now, where you go and make a new wallet,
If you remember from the first class or the second class,
It just derived a new seed, you know,
## [03:30]
Derivation path that derives the specific public.
Blockchain, I don't say anything about it.
I am not yet interacting with the blockchain.
I am not telling the blockchain,
I am just creating a new public key or a new public-private key pair locally over here.
It's the same as me creating a new public-private key pair in the terminal.
I am creating a new public-private key pair.
I am not talking to the blockchain yet.
I am just talking to the blockchain to see how many Solana is.
Of course, zero Solana is.
As soon as I want to store some Sol in it,
## [04:00]
Or if I want to create a wallet, an account, a public key,
That can store some data,
I have to interact with what's called the system program.
The first time someone sends me some Solana over here,
If today you want to buy Solana, what will you do?
You will go to Phantom, you will create a new public-private key pair,
And you will tell your friend,
Or you will go to an exchange like backpack, withdraw Sol from there.
What actually happens,
The first time you send Sol to an account is,
## [04:30]
You call the create account instruction or method,
And what was the smart contract?
It was a program.
In that program, you call the create account method,
You will create a new account in which you will get a new Solana.
Whenever a new wallet is not created from here,
But when someone sends some Solana to it,
You are not talking to the blockchain.
You are not telling the blockchain,
It's just a new public-private key pair that you have.
## [05:00]
And of course, Solana does not have any
Intimation about what is this account.
If I go to explorer.solana.com
And search for this newly created wallet,
What is this wallet?
It says,
Account does not exist.
Does it have any of this account?
It doesn't have any of this account.
Sure, in Phantom, I went and created a new wallet.
But that's just a new public-private key pair that I created locally.
Solana doesn't know anything about it.
And hence, I see zero Sol.
Hence, if I go over here,
## [05:30]
It says,
If you want this account to exist,
Which means if you ask your friend for some Sol or USDC,
What happens is,
You actually interact with a smart contract on Solana called the system program.
On this account, someone will call a create account function or a send Solana function that will actually send some Solana to your account.
So, sending Solana or creating a new account is you interacting with the system program.
## [06:00]
This is the main program through new accounts.
What do we want?
We want to create this Trump Mint account, right?
We want to create a new token.
We want to create a new public-private key pair with some data in it.
If Trump, who might already have, you know, 100,000 Sol, he might be very rich.
His phantom wallet shows 100,000.
But for him to create a new Mint,
He will have to interact with the system program.
## [06:30]
He will have to tell the system program,
To create a new account in which I want to store 82 bytes worth of information.
The first thing that Trump will do is talk to the system program and tell,
To create a new account,
In that, I will put 0.00146 Sol,
Which is just enough Sol to store 82 bytes of data.
Why?
Because the Mint account actually needs to store,
Who is the Mint authority?
Who is this token?
## [07:00]
This token belongs to Trump.
Trump is the one who can mint more tokens over here.
So, whenever you are creating a Mint account,
What you are really creating is an account,
Where you are storing,
Who can mint these tokens?
How much supply is now?
Of course, supply will be 0 initially.
How much decimals does this token have?
Does it have 2 decimals like INR or USD?
Does it have 6 decimals like USDC?
Does it have 9 decimals like Solana?
So, you can decide that how many decimals will be in your token.
I hope you understand what decimals are.
## [07:30]
It is,
Someone has,
10s per 9 lamports,
That means they have 1 Solana.
So, the decimal field on Solana is 9.
On your token,
Can be 9,
Can be 6,
Can be 3,
Can be 2,
Can be 1,
Can also be 0,
But that's a whole different discussion.
So, you can decide
How many decimals are there?
That data on the blockchain on the blockchain is stored in a variable.
That is why,
To store all of this data,
Is this account already initialized?
Is it mint?
Initially, that is false.
Eventually, you talk to the token program and turn this to true.
And who is the freeze authority?
## [08:00]
Is there someone who can actually freeze these tokens?
For USDC,
There is a freeze authority.
There is someone who can actually freeze your USDC.
USDC is a slightly more centralized token.
But for most other tokens,
For the Trump token,
The freeze authority would be null.
The C option thing that you see over here,
Means it's an optional public key.
It could be someone who can freeze authority.
It could be someone who couldn't.
For Trump token,
The freeze authority should be none or null.
And mint authority should be this guy.
## [08:30]
When Trump feels like,
I have removed 1 million Trump tokens,
He can always update the mint authority to be null.
And then,
The supply of that token is capped.
So, do we understand the need of a mint account?
This mint account dictates,
Is this token still mintable?
Can it be made new tokens?
If the mint authority is set to a public key,
That means yes.
This public key can actually create more of these tokens.
But if you set this to null,
Then everyone can be sure,
No one else can now mint more of these tokens.
## [09:00]
Is that supply fixed?
Is this token,
How much supply does it have?
How much decimals does it support?
Is this token initialized already?
Who is the freeze authority of this token?
If there is a freeze authority.
So,
If Trump has to launch a new token,
He has to provide all of this information,
To be stored on an account on chain.
So, the first thing he has to do is,
Interact with the system program,
To tell the system program,
To create a new account.
To create a new account.
To create a new account,
To create a new account.
It stores,
## [09:30]
When I say open,
I mean,
It can store 82 bytes,
But,
Now it stores 0, 0, 0, 0, 0.
It stores nothing.
When I talk to the token program,
I will update this account.
With the mint authority set to me,
With the freeze authority set to me,
With the decimal set to 6.
But when I am creating this account initially on chain,
I am simply saying,
Here,
I am going to create this account.
Please make this account.
Now the bytes are 0, 0, 0, 0, 0.
I am storing,
I want 82 bytes reserved,
But I am not storing anything in it.
Yet.
## [10:00]
That is the first thing you do.
You tell the system program,
To create an empty account,
I am going to put my token information here.
Create an empty account.
I am going to put my token information over here.
The next thing you do is,
Before we go to the next thing,
This is how the accounts now look.
After the first step.
Solana,
Trump talked to the system program to create a new token.
And this is a new account on the Solana blockchain,
That has this much soul.
## [10:30]
That has 82 bytes reserved,
Which are all set to 0 right now.
And Trump's wallet,
Now has 39.9999 Sol,
Because some Sol he sent to this account.
Now,
Trump will talk to the token program,
To create,
The actual data structure he wants to store here.
He will tell,
Here I am the freeze authority,
And I am the mint authority,
And decimals for my token is 6,
Or 5,
Or 4,
Or whatever he wants to set.
This step will actually initialize,
## [11:00]
This account.
Which basically means,
This step will,
Set,
Decimals to whatever he wants to set it to.
Is initialized to,
True.
Freeze authority to,
If he send the freeze authority,
To that number,
To that public key.
Supply to,
You know,
Whatever is the supply initially,
Which is 0.
Mint authority to,
The Trump's public key,
Because Trump is the person who can mint new tokens.
All of this information,
Will be stored,
When he talks to the token program,
And actually,
Sends the,
Create token instruction.
## [11:30]
The create mint instruction,
On the token program,
What is a smart contract?
What is a program?
A bunch of functions that you can call.
He will call the,
Create mint function,
Create a new token,
Please.
The Trump token,
I have already created an account on chain,
It already has 82 bytes reserved,
In 82 bytes,
Please store this thing,
And then the token program,
Stores the 82 bytes over here.
Now,
A good question to ask at this point is,
## [12:00]
Harkirat,
He did not,
If you look at this data structure,
There is nowhere any variable that says,
Is token ga naam kya hoga?
So when Trump created the token,
He did not put the name Trump in there.
How does he put the Trump name in there?
This is the Trump token,
This is the USDC token,
Here is the USDT token.
How do you,
Store that information,
Over here?
We will come to that very soon.
That is also known as,
Metadata for the token.
Token ka meta data,
## [12:30]
Kaisi dalte hai?
Is a different discussion,
We will come to eventually.
Abhi kile assume,
He created a token,
And you know,
He put on his website,
That is why when you go to,
You know,
Trump token dot com,
Whatever was the official Trump token,
His website.
I forgot.
But if you,
If you were live,
You know,
On the day when he launched the token,
The only thing he had on the website was,
A CA,
Or a contract address,
This is also not there.
Trying to find the exact website.
## [13:00]
Was it this?
Basically on the website,
There was a very big public key that was stored.
Yeah,
This is the one.
And you know,
If you scroll down,
It said,
Solana contract address,
Kair,
Yahaan pe,
The Trump token is launched.
So you know,
Kis,
Trump token ka,
Official mint is,
This public key.
So Trump ka,
Developers,
First created an account on the Solana blockchain with that public key.
Then put,
## [13:30]
You know,
Whatever,
Interacted with the,
Token program,
To put the right set of,
You know,
Mint authority,
Fees authority,
Etc.
Over there.
And then they released this website and said,
Kair,
Yahaan pe,
This is the official contract address or the official mint account for the Trump token.
So if I go to,
Solscan.io,
And,
Search for this contract address,
You will see it will lead me to the,
Trump token.
Just like when I put the USDC thing over there,
## [14:00]
It led me to the USDC token.
If I put the Trump token contract address or mint account over here,
It leads me to the Trump token account.
So what did,
Trump do?
Or you know,
His team,
What would you do?
First interact with the system program to create an account.
Then interact with the token program to put the right set of things over here.
How do you do this?
We will see very soon.
Next,
You probably want to send yourself all the initial Trump tokens.
Let's say,
Kyarmeko,
I want to mint one million Trump tokens.
## [14:30]
I want to send it all to myself.
And eventually I will distribute it with various people.
To do that,
You first have to create,
Along with your Solana account,
An associated token account for yourself.
You have to create an associated token account.
Kyar,
Mera
Trump token balance is going to be stored over here.
My
Sol balance is stored over here.
My Trump token balance will be stored over here.
To do that,
You interact with another program called associated token account program.
## [15:00]
There is a third program that you have to interact with which is called the associated token program or associated token account program where you call the create associated token account instruction or the method.
You tell that this Trump coin, that's an ATA for me.
For the Trump coin, which initially has a supply of zero, please create an associate token account for me.
So that I will mint all of the Trump tokens to myself for now.
## [15:30]
If I wanted to mint it to five different people, I will call create associate token account for all five of my friends who want to send me.
But let's say the Trump token that I had created, I want just to send all of it to myself.
So what will I do? Interact with another contract, another program, another smart contract called the associate token account program.
Tell it that I will make an ATA.
And lastly, now this ATA has zero as the supply.
That Trump has an associate token address, but the supply is set to zero.
## [16:00]
The last thing he has to do is mint themselves new tokens, which means again talk to the Trump token program.
And now tell it that I am the mint authority of this Trump token.
When the Trump token was made, the mint authority was set to Donald Trump's public key, which is this public key right here.
So whenever that public key signs a transaction and calls the mint to instruction on the token program, mint these new tokens to my associate token account.
## [16:30]
This is my normal wallet. This is my associate token account that I just created by calling, you know, an instruction on the associate token account program.
Now, increase the amount. If you look at the associate token account, it looks a little bigger. It stores a lot of things.
One such thing that it stores is an amount that I can mint whatever I want to myself, a million, a billion, ten billion, a hundred trillion, whatever.
## [17:00]
I will mint all of them to myself. And now when I open my wallet, I will see that I have, you know, XYZ Trump token, I have whatever amount I have minted, it has Trump token.
So you have to follow these six, seven steps to be able to create a new token on chain, create a mint account, create an associate token account, mint yourself, you know, the initial supply.
And from there, you can decide how the initial supply goes to your end users.
Good question to ask is, how does that happen? Did Trump mint all of the tokens to himself and then slowly gave it to other people?
## [17:30]
And, you know, or you could buy it from Trump. And the answer is, there are launch pads that exist for this, that, you know, follow a specific mathematical curve, that slowly increases the prices based on demand.
So if you are launching a new token, you'll probably launch it on some sort of a token launch pad, where there is a clear way how the initial supply is minted, people give you some sold, they take your token, the people who buy early, are able to get more tokens for the same amount, people who buy late are able to get less tokens.
So when the Trump token was released, initially, you could buy it for $0.001. Eventually, it went up to $90. So people made a lot of money based on when they bought, though, there are full, you know, launch pads that exist that optimize this well for, you know, for the creator of the token, how can you pull out the maximum amount, if you're releasing a new token.
## [18:00]
And sometimes, you know, you have to give it some to VCs, sometimes you have to give some to investors, early developers, so on and so forth. So there are various ways how you can spend the initial airdrop.
I can decide who to give the initial supply to before it opens up in the market and you know, before people actually start to buy and sell it. The associated token account has a bunch of things. Notice, it has things like,
## [18:30]
which token is the associated token account for? Which token is this, you know, associated token account for? It's for the Trump token. So the public key of this account is what will be stored over here. Who is the owner of this associated token account? It is Trump. So Trump's public key will be stored in the second field.
## [19:00]
The amount, how much Trump token does this user have? Whatever that amount is, will be stored over here. It takes eight bytes. Owner is a public key takes 32 bytes. Mint is a public key takes 32 bytes. Delegate is a, you know, more slightly advanced concept. Basically means you can sometimes delegate your tokens to someone else.
That is what the delegate field means over here. If you have delegated your tokens to someone else, they can spend it. And you know, delegate amount is how much amount you feel you are allowing them to spend from your account. You can just say, for example, when I pay my digital ocean bills using crypto,
## [19:30]
the first thing I do is I delegate some USDC from my account to DigitalOcean, let's say $300. And then they're able to take the $300 from my account. It's not used very often in Solana, used fairly often in Ethereum. But Solana still supports delegation, which basically means delegating your token to someone else. If I have delegate set to your public key, and you know, the amount set to 100,000 USDC, let's say this is my USDC associated token account, then you can actually pull 100,000 USDC from my account or spend 100,000 USDC from my account. It's just a functionality that is needed from time to time.
## [20:00]
delegation of delegation of your tokens, but generally in Solana, you don't use it, so on and so forth. So this data is stored in your associated token account. So to be able to create or receive USDC from your friend, you have to store so many things on chain other than the amount, how much USDC I hold. All of this information is stored in your associated token account. That is how data is distributed. One Mint account and hundreds and thousands of associated token accounts for
## [20:30]
every token that is on every token that is on the Solana blockchain. So if you look at any random token over here, or you know, any of my accounts that have some money, let's say the, this is Ethereum, I think, let's say this is Ethereum, but let's say this account, I have whatever, yes token, which is something I have 5000 yes tokens, they have no value, but that basically means the creator of the yes token, first created this Mint account on chain. Then I created an associated token account for
## [21:00]
for myself. Over there, the amount field is set to 5000. That is why 5000 is, you know, what is what I see in my wallet. When you open phantom, it effectively is going to these all of these associated token accounts of mine, and fetching how much yes token I have, how much Trump token I have, how much USDC I have, so on and so forth. These are the steps to follow. To create your own token, if you're receiving tokens from a friend, USDC from your friend, what ends up happening is,
## [21:30]
if I go to phantom today, and you know, click on yes token, click on send and send the yes token to your public key, all of the yes tokens that I have. Next and send, what will happen is, phantom will first check, do you already have an associated token account for the yes token? If not, it will take some extra soul from my account, and create the associated token account for you. And then call the you know, transfer instruction over here.
## [22:00]
here to actually transfer the yes token from my account to your account. So what will phantom do? Phantom will first create an associated token account for you. That means interact with this program. Then it will interact with the token program to actually, you know, call the send instruction over there. That will actually decrease my yes token balance increase your yes token balance. So what is happening in the token program? It will basically receive your address here. I want
## [22:30]
I want to send the yes token to this account, your associated token account address, my associated token account address, my account address and the amount. The token program will go to my associated token address, decrease the amount to zero, go to your associated token address, increase the amount to 5000. That is how a token is sent from me to you. The balance is changed in our associated token accounts. And these are the accounts where how much XYZ token I have is stored. Do we understand the data model on Solana specifically for the
## [23:00]
We understand the token program? Eventually, what we should do is spend a lot of various type of contracts and you know, understand how they are storing data. This is how the token program stores data on the blockchain on the Solana blockchain specifically?
We'll take a pause here slowly, it's all good. I'll look Q&A for a bit. Then maybe we will try creating a token using the Solana CLI and maybe that makes it clearer. But I will try to answer a few questions in Q&A. Maybe there's some standard questions that I'm missing. Since the
## [23:30]
Since creating the ATA costs some Sol, yes. What if my wallet has zero Sol or less Sol for rent exemption? You will not be able to send. If you try to send Sol, Phantom will tell you you don't have enough Sol. Even if Phantom doesn't tell you that and tries to forward your transaction, the transaction will fail because you don't have enough Sol. Can someone still send me tokens? Or will the transfer fail because the ATA can't be created? Because ATA can't be created, the transfer will fail. Considering the condition that my wallet has Sol before, so it was initialized earlier, but now it has no Sol.
## [24:00]
No, so if you have an account that had some Sol. No, so if you have an account that had some Sol, but it's very minimal Sol that you have. 0.0001 Sol. If you try to send someone USDC, we will want to create their ATA. If we don't have enough Sol for creating their ATA, the transaction would fail.
## [24:30]
What if I have an ATA for a token? Then when you click Send on Phantom, then only one instruction gets called on the token program, which is the transfer instruction. You do not have to talk to the associated token program account.
If the other person already has an ATA, you only have to send one instruction. If they don't have an ATA, then you send two instructions, one to create the ATA, one to actually do the transfer. So you don't have to interact with the ATA program anymore.
## [25:00]
Can we set the Mint authority to null? Yes. So no one can mint the new token? Yes. Just want to reserve 10,000 token over, no more printing. Exactly. That is exactly why if you look at Mint authority Kajo's struct here, if you know a little bit of Rust, its type is C option pub key, which basically means it's optional.
It can be a public key or it can be null. If you set it to null, no one can print more of these tokens, so its supply is limited.
## [25:30]
Then in this way, there would be a huge load on the blockchain, storing data for so many accounts, and every node also storing own copy of the account data.
In Web2, when data increases, we just scale the database. But how is it handled on the blockchain? Great question.
The data would still be the same if you store all the data in one account or multiple accounts.
The size of data doesn't necessarily change based on if you're storing it in 100,000 accounts, or if you're storing all the data in a single account.
## [26:00]
It's not like this approach made the data storage worse. You still have to store who owns how much USDC, which is the number.
Sure, rather than storing 8 bytes, we are storing 10 different things here, the amount and the owner and the mint, but maybe you can save some money by storing all the data in a single account.
Thank you.
