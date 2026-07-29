# https://100xdevs.com/new-courses/24/video/4968?courseId=24&ytFlag=0&isFolderCourse=1&lcId=&lcApi=https://harkiratapi.classx.co.in/

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
I assume, you know, the, because we haven't covered much, it'll be a very simple contest
if you only cover the things that we've covered until now.
There are a bunch of extra things.
Someone asked Actix or Exum, doesn't matter.
They both look very similar.
They both have very similar, you know, ways to create a middleware, HTTP routes, so on
and so forth.
Pick either.
Superdates.
Be announced soon.
I haven't recorded the video yet.
## [01:30]
But it should probably happen tomorrow or day after.
Volume is low.
Can you guys hear me?
Hello, hello.
Is the volume low?
Can you guys hear me well?
Hello, hello.
Mic testing, mic testing.
Can you hear me well?
Hello, hello, hello, hello.
Yes.
All right.
Good to go.
We begin.
1v1 for, I mean, 1v1 say better would be like a contest platform would be nicer.
## [02:00]
There are various versions of contest platforms I've tried.
None of them are AI proof.
So if there's something you want to build, it'll probably be, you know, a contest platform
rather than a 1v1 battle.
With that, a slightly easier class.
I think last class was a little too overwhelming.
We dove directly into the token program.
So today, before diving into the token program, I'll talk about another program called the system
program.
In the end, there are like four or five of these programs, smart contracts that the Solana
folks originally wrote that are sort of important for you to know how they work and how you
## [02:30]
interact with them.
Eventually, we'll be writing our own programs like a DEX, an AMM, a DLMM, a CLMM, a PURP
DEX, which are all, you know, things that we cover later when we write our own programs
right now.
Other people have written programs.
We just want to interact with them and understand the architecture of how data is stored on those
programs.
That is what we're understanding right now.
System program is the simpler one.
Token program is, you know, slightly harder.
We tried it last week.
## [03:00]
So we'll do it again this week.
The goal of today's class is this.
Do you already know this?
Yes or no?
Do you already know this?
Yes or no?
Do you already know about the token program, the system program, and how to interact with
them using either JavaScript or the CLI?
We did a poll to understand if the classes are going fine.
The pace is fine.
The majority said it's fine.
Someone messaged me that it seems slow, but I think, you know, to cover, to take the majority
with us, we'll probably maintain the same pace.
If anything goes slower.
70% don't know what it is.
30% do know what this is.
## [03:30]
For the 30% open up a DEX contract, open up a drift.
I have made a video recently, right?
Around the text tags.
Solana, open the Solana section there.
There are two open source contracts that I've linked.
Try to go through those contracts.
Or if you want, go through the token program.
Just search for token program Solana.
And you should probably find this link.
Try going through this contract, by which I mean, go to program, source, and then, you
know, start to see how, what happens when someone initializes a new mint.
## [04:00]
This function right here.
What happens when someone transfers, which would be this one right here, process transfer.
What happens when someone freezes your tokens, so on and so forth.
So try going through this contract, if you want to, if you already know all of this, might
be a good thing to, you know, look at USDT and GPT, if you want to, to understand what's
happening.
These are contracts we have to write eventually in Rust.
Might as well, you know, get comfortable with them.
With that, we kick things off.
A quick recap of what are programs on Solana, or what are also known as smart contracts on
## [04:30]
Ethereum.
Ethereum brought this concept of programmable blockchain, which means you can deploy any use
case on the blockchain.
Tokens are the most common use case deployed on blockchains.
which is allowing people to create their own tokens on top of Ethereum, on top of Solana.
What is a good example of a token on Ethereum?
USDC, USDT, Floki coin, you know, Shiba Inu, the meme coins that people created on Ethereum.
These are all smart contracts deployed on Ethereum.
## [05:00]
And similarly, Solana also has the concept of smart contracts, even though on Solana, creating
a token is very different from creating a token on Ethereum.
On Ethereum, whenever you're creating a new token, you literally deploy a new smart contract on
chain.
On Solana, there is a token smart contract that already exists.
You just interact with the token smart contract and don't redeploy a new smart contract when
you're creating tokens on Solana.
There's a big difference how both these blockchains do things.
What we're understanding is how things are done on Solana.
## [05:30]
With that, a quick recap.
Programs on Solana are essentially smart contracts, which is, you know, smart contract equivalent
on Ethereum.
Executable code deployed on the Solana blockchain that processes instructions and manages state.
So the code that I was showing you guys a while back, this is some smart contract.
This is executable code.
And this code finally compressed into a format, a binary is actually deployed on the Solana
blockchain.
So even the token program is a smart contract.
We can write our own smart contracts.
Right now, we're understanding how this token program works and how the system program works.
## [06:00]
Programs are typically written in Rust, C or C++ and compiled into a specific format called
BPF that runs on the Solana runtime.
So eventually on validator machines, what runs is not exactly Rust code.
What's stored on chain is not exactly Rust code.
It's in a specific format called BPF bytecode.
There are frameworks that make, you know, writing smart contracts easier.
Anchor is a famous one that we probably, you know, spend some time on.
## [06:30]
But you can also write things without frameworks.
It's equivalent to you can write front end without React also.
But React is a framework that makes it easy to write front ends.
And similarly, you can write smart contracts directly in Rust.
C or C++.
Or you can use a framework like Anchor that makes things a little easier.
High level, there are three types of programs.
Native programs.
Programs that are built into the Solana runtime.
Which basically means if you are a validator today and you compile the Solana code and run
it, there are three, four programs that are in there by default.
## [07:00]
Jo hote hi hai, runtime ki saath bundled hi aate hai.
System program is one such program.
Stake program, you know, and vote program should also be such programs because stake program and vote program is what validators use when they're doing consensus.
So when you start a new Solana validator, you will get some native programs in there by default.
System program is one such program that we're going to dive into.
Similarly, there is something called the Solana programming library, which basically are contracts that were written originally by the Solana people got adopted.
## [07:30]
And now, you know, are the common contracts that people use slash interact with.
They are, it's a little debatable, you know, a slightly vague statement that Solana people wrote this.
They're of course written, you know, by foundation, by a lot of people talking to each other and agreeing on a few things.
But this token program is, it was sort of separately written by the Solana people.
Similarly, equivalent in Ethereum, ERC20, actually came after the Ethereum blockchain was initially released.
Initially the Ethereum blockchain was released and then ERC20 was actually implemented on top of, on Ethereum, the blockchain was released, let's say in 2016, let's say in 2017, there was a proposal, you know, EIP20 in Ethereum improvement proposal 20.
## [08:00]
Jiski upar, this ERC20 standard was created to actually let users deploy tokens.
And similarly, on Solana, the token program is sort of written separately, but you'll find it deployed on all validators on a specific address.
## [08:30]
That's one example, but there are many such, you know, created by Solana, commonly available programs that you might need.
You'll find all of them on, you know, the Solana programming library.
So if you go here to the Solana programming library, if you just search for Solana programming library, you'll find a bunch of programs, a collection of programs that were written by, you know, the foundation back in the day, but now by a bunch of people that, you know, are known as Solana programming library contracts.
## [09:00]
That's because they're not, they're like common things that a blockchain needs, so they'll put it in there.
The third is user deployed programs that you and I are going to deploy.
But the first two categories are what we're focusing on right now.
Native programs, jinkhi meina toh blockchain chalhi nahi sakti.
These are the programs that the blockchain needs.
These are programs that they don't necessarily need.
It will still be a blockchain if it doesn't have a token program, but it extends the use case of the blockchain.
## [09:30]
A token is a very common thing on every blockchain.
Every blockchain should allow users to create token on top of them.
And hence, there is a standard implementation written by the Solana people.
The code of it, which is here that we saw a while back, the token program code.
Jo meina yaha peh kolla tha, I pasted it in chat as well.
That code is known as the Solana programming library, a bunch of contracts maintained by them.
We're focusing on the first two today.
Before we focus on them, two more jargons to go through before we dive into the system program.
## [10:00]
These are the link to the slides.
If you don't already have them, you probably don't because I haven't pasted them.
Link to the slides.
What did we learn until now?
There is this concept of programs on Solana.
They're of three categories.
Native programs.
System program is the most important one here for us.
Solana programming library.
A bunch of auxiliary programs that are written by, you know, the foundation or, you know, other people initially and now deployed on every validator.
And then lastly, user deployed programs, programs that you and I are going to deploy.
## [10:30]
When I say clients, this is a, you know, weird term and used in very many ways in computer science.
But specifically when I say clients here, I mean either a Node.js library or a Python library or a Golang library or a Rust library that lets you interact with one of these smart contracts.
What did we discuss?
There are a lot of smart contracts deployed on the Solana blockchain.
Specifically, the two that we're learning today are system program and the token program.
## [11:00]
If you want to interact with them, if you have a private key, if you have a wallet where you have a private key or if in your machine you have a private key and you want to interact with them, you can interact with them with what are called clients.
They're basically libraries or command line interfaces that let you interact with these smart contracts.
The Solana CLI is the simplest example here.
It's the official command line tool for interacting with the blockchain.
You can install it from here.
We did this in the last class.
And then you can run commands like these Solana balance.
## [11:30]
Is this not interacting with the blockchain?
It is trying to fetch my balance.
So if I run Solana balance here, you will see it shows me I have 0.736 Sol in my public key.
After you install this, you know, whatever, the Solana CLI, you should ask Sol from a friend or if you remember from the last class, you can actually change the Solana URL or the cluster that you're interacting with to DevNet.
## [12:00]
What will this command do?
Solana config set dash dash dash URL DevNet will change this RPC URL to a DevNet URL.
So you are now not interacting with the main Solana blockchain, but a test version of it that you and I can use to test whatever we're doing today.
Whatever Solana I have over here has no meaning.
I cannot sell this Solana.
I cannot, you know, convert it to a hundred dollars or whatever.
## [12:30]
This Solana is sort of meaningless and you can actually airdrop yourself more Solana if you want.
If I run this command Solana airdrop one, I would have hoped that I would have gotten a airdrop of one Sol.
My balance would have gone up to 1.73.
I did not because usually these endpoints will be heavily reclimated.
So if you do want some Sol in your account, the first thing you have to do after you install the Solana CLI is first generate a new public private key pair.
## [13:00]
Solana keygen generate new Solana keygen new.
If you run this command, it will create a new public private key pair for you.
It will create a private key for you.
It will create a public key for you.
And you can actually see that public private key pair here.
What is the command to run?
This one.
Why did I not run it?
Because I already have one and it refused to overwrite it.
If I add dash dash force at the end, it will create a new public private key pair for me.
## [13:30]
I don't want that.
I don't want to create a fresh one.
I already have one.
This is the public key and the private key of it stored in the form of bytes.
These bytes represent my public private key pair.
It used to be a seed phrase of 14 letters.
No, that was a seed phrase.
Every wallet in the end had a public key and a private key.
Usually, these public keys and private keys you see in this format in base 58.
So, if I copy this, 8 to C to something something and then R to KM.
## [14:00]
Usually, you decode them in this base 58 format.
But in the end, it's just bytes, right?
It's just 32 bytes of a public key, 32 bytes of a private key.
And that is what this represents here.
The first 32 bytes are either the public key or the private key.
And the next 32 bytes are the public key or the private key.
I think the first is the public key and then it's the private key.
So, when I ran this command, it generated a new public private key pair for me.
Very similar to if I go to phantom and create a new wallet, create a new account,
## [14:30]
it will generate a new public key for me.
And there is a corresponding private key that also I can find over here.
I did this in the terminal.
Step 2 is, we need some soul to pay for gas fees for all the experiments we're doing today.
To do that, the first thing you have to do is Solana address.
Get what is the public key of this private key in base 58 format.
This is my public key.
I need to ask someone to send me DevNet soul.
## [15:00]
I need to ask someone, that I'll send Solana a little bit on DevNet.
The way to do that is either Solana airdrop 1, Solana by default.
It's going to find your private key here, your public key here and try to airdrop you some soul.
But unfortunately, this is a very rate limited endpoint.
And hence, you can go to a Solana faucet.
And then paste your wallet address here.
Select the amount here, let's say 5 soul.
Select DevNet over here and click on confirm airdrop.
## [15:30]
That is how I got one soul in this account as well.
To be able to do that, you have to connect your GitHub.
There are many reasons for this, why it's so hard to get DevNet soul.
The small reason is that some people just snipe on the DevNet soul whenever it comes,
which is why it's very heavily gated.
As soon as I did this, I was able to get another 5 soul in my Solana address.
So what did I have before?
0.73643412 soul.
## [16:00]
What will I have now?
I had this much already.
And I went to faucet.solana.com and asked it to send me 5 more soul.
So now I will have 5 point whatever, 73 soul.
Now I have enough soul to experiment, to talk to the system program, to talk to the token program and do a bunch of things on top.
So what is the first thing you have to do?
Solana dash key gen new.
This will generate a new public private key pair for you.
## [16:30]
Solana address.
To get the public private key that you have created,
what is the public key?
Copy the public key.
Paste it on faucet.solana.com.
Connect your github over here.
Airdrop yourself some soul.
So that by the end, when you run Solana balance, you see, you know, whatever.
5.7 soul.
This CLI can also be called a client to Solana.
There is a Solana blockchain.
There is a bunch of smart contracts there, programs there.
## [17:00]
When I run Solana balance, I request the blockchain that the address of the balance is the blockchain response.
When you're asking someone else for something, you're a client, right?
And hence, this CLI can be called one client that lets you interact with the Solana blockchain.
But you can also write JavaScript code that lets you do the same thing.
That would be the JavaScript client.
So if I, you know, create a index.js file here and I write some code that looks like this.
Let's say, you know, const, you know, get balance equal to require at Solana slash web3.js.
## [17:30]
A library that the Solana folks have written.
And if I try to call get balance with whatever my public key was, this one right here.
And let's say it just returns me the data.
Then this will also be called a client to Solana.
This is a JavaScript client where I've written some JavaScript code that returns me this.
Of course, this is not the right, you know, way to do it.
## [18:00]
And this is not the right code for it.
There is something else.
So there's slightly more code that you have to write to get your balance from the Solana blockchain.
But mota mota, there is a library that you import.
You import a class from it.
But in this case, I've just imported a function, assuming there is a function.
I called that function with these arguments.
It returned me.
So this is also known as a JavaScript client.
It also is talking to the blockchain to get my balance.
I can also simply run Solana balance using the Solana CLI, which is another client.
Similar clients exist in Rust, Golang, Python.
## [18:30]
Whatever language you want to write it in, you can actually talk to the blockchain and do things like, what is my balance?
Or you can talk to the blockchain and do things like, send five Sol from this account to a different address.
Even if I want to send Solana from my address to a different address, I can actually use the Solana CLI.
I think it's Solana transfer.
Who do I want to transfer one Sol to?
Let's say I want to transfer one Sol to this wallet of mine, and I want to set one Sol over there.
## [19:00]
So when I run Solana transfer, a public key, and then one, it should have ideally sent one Sol to this wallet, which the other wallet made me.
It did not because it said the recipient address is not funded.
I just created this, right?
There is no Sol in it.
Not on mainnet also, not on devnet also.
So if I send it some Sol, it is warning me.
Are you sure it is going to give it?
## [19:30]
If you are sure, then add this flag.
Allow unfunded recipient.
I know this is my wallet, and I am, you know, sending a transaction with this flag, so that Solana doesn't warn me.
I am okay, you know, sending this to a fresh wallet.
Now, how much Solana should I have?
I sent one Sol.
So I will, of course, have four point something Sol.
And the public key, which I transferred, how much Sol should they have?
They should have, you know, whatever, one Sol.
## [20:00]
So the public key that I sent it to now has one Sol.
I now have four point seven Sol.
This is also effectively a client.
It is able to talk to a smart contract on the blockchain.
Are you a smart contract?
Yes.
This command actually talks to the system program on the blockchain.
And the system program actually debits one Sol from my account, credits one Sol in this other account.
And that is how, you know, this client lets me talk to the blockchain.
So what are clients?
## [20:30]
They're basically libraries or CLIs that let you interact with the blockchain.
The Solana CLI is one of them.
There is also a Node.js library called at solana slash web3.js.
That lets you talk to the blockchain and do things like get your balance.
So if you look at this code over here, it imports connection, public key, and cluster API URL three, one function, one class, and another class from at solana slash web3.js.
It creates a new connection object.
Here, I want to connect to the DevNet cluster.
## [21:00]
If this is complicated, you can simply paste your DevNet RPC URL here, api.devnet.solana.com.
And lastly, calling connection.getbalance with new public key, the specific public key that you want, you know, the balance for, will return you the balance of this specific public key.
So this code does the same thing as solana balance public key.
You can do it via the CLI.
You can do it via JavaScript code.
Similarly, just like solana transfer to this address, one Sol, this flag, transfer Sol from my account to another.
## [21:30]
Similarly, you know, this is the code for it.
If you want, I can dive into it.
If not, that's fine.
We've not covered.
Well, we have covered most of these things in our web development cohort.
So I don't mind going through the code.
Import a few things from at solana slash web3.js.
Again, create a new connection to DevNet.
Cluster API URL, DevNet.
Ignored why I have added this.
## [22:00]
There is a reason for adding confirmed here.
Even if you don't add for now, it's fine.
Then there is a bunch of things, actually, that if you want, I can go through.
But let me not go through it right now.
We will dive through this code very soon.
Abhi Kile, what we understand is there are two clients that are commonly used, CLI and TypeScript.
There are more that you can create.
Do we understand everything?
Do we understand the concept of clients?
And, you know, how do you interact with the blockchain?
What you are interacting with is actually a program, which we will come to very soon.
But do we understand blockchain clients?
## [22:30]
You know, the two types of clients here.
90% is good.
At least I'm not great.
I look at Q&A for a bit.
Any specific question here?
I have airdropped tensile using the faucet and it shows zero balance.
What can be the reason behind it?
You might be on mainnet.
So if you have sent yourself tensile but you don't see it, do a Solana config get.
And most probably, your RPC URL is mainnet and not devnet.
## [23:00]
So you should do a Solana config set dash dash URL devnet so that you tell Solana that I don't want to connect to the mainnet cluster right now.
I want to connect to the devnet cluster.
Are they better for devnet?
Yes.
What do they get in return?
There are validators.
I think I answered this question in the last class.
The only thing they get is reputation, which means if you've been running a validator for 10 years on devnet, it's cheaper to run because devnet Sol is free.
So if you want to start a validator today and you don't have enough Solana, what you can do is start a devnet validator to show the world.
## [23:30]
Look, I'm coming here.
And then, you know, people might want to stake with you.
People might want to give you their Solana based on your expertise.
That's the only reason you might want to run a devnet cluster.
I've also run a devnet cluster for six months before.
Then eventually stopped it.
So in Solana, the system program is the bank which controls everything.
It's basically transfers the amount based on verified signatures from a private key.
Yes, that is almost exactly true.
But that is exactly true.
In Solana, that's a great statement.
The system program is sort of the bank, even though it does a bunch of other things.
But yes, no, actually, this is like perfect.
Perfect statement here.
## [24:00]
In Solana, system program is the bank which controls everything.
And it basically transfers the amount based on the verified signatures from my private key.
That is correct.
Explain the Node.js client one more time.
At solana slash web3.js is a library that the Solana folks have written.
There is another one.
At solana slash spl token.
That lets you interact with the token program.
This lets you interact with the system program.
Whoever has written this library exposes a bunch of functions to you to talk to the blockchain.
## [24:30]
If you have used Express in the past, it lets you create an HTTP server.
If you have used Mongoose in the past, it lets you talk to the MongoDB database.
If you have used Prisma in the past, it lets you talk to the Postgres database.
And similarly, at solana slash web3.js lets you talk to the Solana blockchain.
Let's quickly look at the JavaScript code.
Let me copy it.
Let me create a new file.
You know, let me just open index.ts and copy this and paste this here.
Let me open this in cursor and quickly take you through the JavaScript code as well.
## [25:00]
The JavaScript code that lets you transfer Solana from your account to a friend's account.
If you look at the code, it looks something like this.
So, simply import a connection object.
This connection class basically represents, you know, you connecting to an RPC URL.
So, basically, you can create a new instance of this connection class and give it your RPC URL.
Which server are you going to use to talk to the blockchain?
## [25:30]
If you remember in the last class, we saw Helios.
You can create your own RPC URLs or you can use the one that Solana provides by default.
API.DevNet.Solana.com.
Because I want to talk to the DevNet cluster right now, this is the URL that I am talking to.
const sender equal to key pair, which is another class, dot from secret key.
Keeper dot from secret key.
Kia ora, eek neya key pair banana hai, jiska secret will be the argument.
## [26:00]
And the argument will not be an, you know, a private key in the base 58 format.
The argument will be a private key in the uint 8 array format.
Now, uint 8 array kya hoata, it's basically an array, jispe aap byte store kar rahe ho.
uint 8 array.
uint 8 matlab, int 8 ka matlab hai, an integer with 8 bits, so that's one byte.
uint 8 array matlab, an array of bytes.
If you remember a while back, my private key was present over here.
## [26:30]
This was my private key.
If I copy these bytes and I paste them here,
then the sender wallet that I get, the key pair object that I get over here,
this key pair object actually is the, you know, the key pair on my machine.
Jo meri machine mein hee key pair mein hee bana ya tha,
## [27:00]
when I ran Solana, Kijen, Mew.
That specific private key, I have copied and pasted it to my code,
so that this sender variable now contains my wallet.
It has the private key of my wallet, and hence it can sign transactions on my behalf.
Cons recipient equal to new recipient, jiski public key kuch hooghi.
So let me just do, you know, the same public key, jis me mein pehle bheach raa tha.
This one right here.
Hargirat, why not simply this string hi toh hoti hai public key?
Again, that's a debitable statement, yes, but the Solana slash wethi.js library
## [27:30]
expects you to represent public keys like this, using the public key class.
Key pairs like this, using the key pair class.
This means, jis mei public private key duno hai.
This means, jiski mei paas sarif public key hai.
Then comes the most interesting part that we're eventually going to dive deeper into also.
But if you look at it, what does it say?
Build the transaction.
Cost transaction equal to new transaction.
Where does transaction come from?
## [28:00]
It also comes from at solana slash wethi.js.
New transaction dot add a few instructions.
If you remember in the last class we discussed, a transaction on the blockchain is a combination
of a bunch of instructions.
If I want, I can send a single transaction on the blockchain where I'm transferring, you
know, Solana from my public key to recipient one and to recipient two.
I can say this is a recipient one and you know, this is recipient two.
## [28:30]
In a single transaction, I can actually add two instructions if I want.
I can add three instructions.
Of course, there's a limit.
But I can add more than one instructions in the same transaction.
A transaction is effectively a bundle of instructions that you're sending to the blockchain.
If the transaction fails, all four instructions fail, if the transaction succeeds, all four of these instructions succeed.
Right now, we're just sending one instruction inside the transaction.
## [29:00]
But if we want, we can actually send two, three, four instructions in the same transaction as well.
After we build the transaction object, we are saying, which signature is equal to send and confirm transaction.
The function is pretty self-explanatory.
And the signer who's going to sign this transaction is going to be the sender, which is my private key.
So, my private key is going to sign this transaction.
On this connection, this is the transaction.
## [29:30]
Yeh transaction ko mein sign karo ga.
This is the connection that I'm going to send this transaction through.
This is the URL that I'm going to send this transaction through.
And this is the person who's going to sign the transaction.
This is the equivalent code in JavaScript or TypeScript.
For sending someone's soul, if I run oneindex.ts, what do you think happens?
Abhi, I had 4.7 soul.
Now, it will get deducted to 3.7 soul based on, you know, the amount.
Sorry, the amount that we're sending is 0.1 into lamports per soul, which is a constant variable, which is, you know, 10 raised to 9.
## [30:00]
Sending someone 0.1 soul is equivalent to sending them 10 raised to the power 8 lamports.
What it expects as an argument here is the number of lamports that you're sending and not the number of soul, which is why I've written 0.1 into lamports per soul.
Or you can simply write 0.1 into 10 raised to 9, whatever you prefer.
This is a constant that also comes from adslana.com.
It said, ho gya bhai.
## [30:30]
You ran this code and the transaction has succeeded on the blockchain.
This is the signature of the transaction.
So, I was getting the signature from here and then logging it.
If I go back to soulscan or explorer.solana.com and paste it, you will see, I can actually see this transaction on DevNet.
Not on mainnet, because I send this transaction on DevNet.
If I open this transaction, it tells me, is timestamp pe hui thi, it is a successful transaction.
## [31:00]
The confirmation status is finalized, meaning, it has maximum number of confirmations, this could be like 30%, 40%, 50%.
Right now, it's max, which means it's least everyone.
The slot it was in, there is something called decent block hash, we'll understand, so on and so forth.
So, how many compute units were consumed, very less, because this is a very simple transfer function, minus from one account, plus from another account.
And the actual instruction that was executed.
This transaction only executed one instruction.
If I want, I can actually execute two instructions.
## [31:30]
Transfer karna hai, isko bhi, and then, you know, to a different recipient tool also.
So, let me create a recipient tool and copy another, you know, wallet address from here.
Now, I am sending a single transaction that is doing two instructions and not one.
If I run this again, this may or may not cause a problem, because, you know, it might happen if this, again, this instruction expects the account to already be funded.
## [32:00]
We'll see if it works or not.
Most probably, it should just work.
And now, I will send one sold from my account to one address, one sold to another address, or whatever, 0.1 sold.
Seems to have succeeded.
If I now open this newly created transaction, this transaction may, notice there are,
two transfer instructions.
First, transfer happened from me to this other person.
Second, happened from me to this other person.
What is the amount?
0.1 sold.
What code I have written over here would have been very complicated if this library did not exist.
## [32:30]
This function, systemprogram.transfer, hides a lot of complexity from us.
How do you build the exact thing that systemprogram expects on the other side?
Those contract input, build a lot of complexity.
These client libraries make it easy for us to build that input.
But if you were writing this yourself, you know, instruction, transaction, instruction from some bytes.
If you had to write these bytes yourself, things would have been really hard.
## [33:00]
Thankfully, the sanana slash wafi.js exposes a transfer function.
If you look at what happens inside this transfer function, the actual implementation,
you will understand how hard it is to, you know, basically provide the inputs that the contract needs.
Abhi, we are not going there.
What did I do again?
A connection object, my key pair.
Why did I create the key pair?
Because it needs to finally sign this transaction.
If I don't put my key pair here, and if I don't, you know, whatever, sign this transaction,
of course, it will fail.
If I just put my public key here, and if it would have worked,
## [33:30]
then I could have just put your public key here and taken Solana from your wallet.
So, of course, whoever is sending the transaction,
whoever is the from public key here, from public key,
they actually need to sign the transaction.
Does the person who is receiving need to sign the transaction?
Of course not.
If I'm receiving money, I don't mind.
You can send it to me without my permission.
But if you want to debit Solana from my account,
then I actually need to sign the transaction, which is happening over here.
## [34:00]
Do we now understand, you know, clients and this specific code?
That lets us actually interact with the smart contract on chain,
which is the system program smart contract.
All right.
88% still closely there.
Okay.
This is why there's an important concept.
So, I'll look at Q&A for just another 30 seconds and then I'll move on.
Did I understand save and confirm transaction function?
## [34:30]
Automatically fetches the private key from sender variable.
If you look at this function, the third argument it accepts is an array of signers and it automatically knows that it will call the right functions to actually sign using your private key.
Does this mean wallets send their maximum transaction with less parity fees as all transactions send in one and we can charge the user the same amount they give for all?
So, you can do that, are you saying can wallets bundle transactions, you know, into various instructions, you could.
## [35:00]
But again, I'm doing five things together.
I only do one thing at a time.
If not, then sure you can optimize that transaction sends together or, you know, send bulk transactions to save some gas fee, but gas fee in sole is so small, you know, wallets or even people don't do that.
When making a new CLI, it's asking for a passphrase.
What do I have to enter?
Nothing, you have to press enter.
Whenever you are creating, you know, a public private key pair, generally it's a good idea to secure it locally on your laptop with a passphrase, which means like a random local password, but we don't have to do that.
## [35:30]
And hence, we would urge you to just press enter.
Does getting receiving signature verifies that transaction is successful?
Is there another code step?
There is another code step.
So basically, when you send, when you call the function send and confirm transaction, you'd expect, you know, whenever this end, that ends, that means the transaction is confirmed, but it actually depends on what commitment level you are using here.
## [36:00]
So when you're creating a new connection object, you can pass in a second argument, which is also known as the commitment config.
When do you want send and confirm transaction to return?
Is it when the transaction has just reached a single gossip?
Or is it when it is confirmed?
Is it when it is finalized?
So you can actually set the, you know, commitment level based on how important this transaction is for you to know, that if it is not, if it says, you know, if it's at confirmed, you are good to go.
## [36:30]
But, you know, confirm basically doesn't mean that you are good to know, so you can wait for finalized.
So you can wait for finalized, that transaction is finally finalized, after that, you know, this function should, you know, whatever, exit and the next line should run.
Depending on your commitment level, you can be sure that the transaction is done or not.
Send and confirm transaction as the name suggests is actually sending your transaction to the blockchain and confirming that it is done or not based on this commitment level.
## [37:00]
Why senders and IRA?
Can there be multiple senders?
Yes.
What if I was sending two transactions here, two instructions here, one from, you know, sender one and one from sender two?
If those senders are there, sender one and sender two, then both need to sign this transaction, right?
Because this single transaction has two instructions, the first one needs signature of the first sender, the second one needs signature of the second sender and hence both of them need to sign this transaction.
## [37:30]
Yes, you can have multiple signers in a same transaction.
This is a bad use case.
No one ever does communal sends, but you will find specific use cases where you have to do two.
Let's say I signed a transaction mistakenly to a different address.
Is the transaction reversible like in UPI?
Can we go back?
No, it is not reversible.
It is not reversible.
Your money is gone.
## [38:00]
Yeah, we're coming to them slowly.
The topics that I missed from the last slide.
First, let's do the token program.
Then we'll understand PDAs.
All right.
I think everyone understands.
Beautiful.
Now comes the next concept, which is a slightly important concept of owners on Solana.
Very important.
So just like pay attention.
Every account on Solana has an owner.
So every public key that you see, this public key, any of the public keys of my, you know, whatever, 50 wallets, has an owner, which is also a public key of a smart contract.
## [38:30]
Every address on Solana blockchain has an owner, which is a public key of a smart contract.
Ownership is a fundamental concept in the Solana's account model.
So basically, if you go through the white paper and you're not the white paper, but you generally understand the accounts model, you'll understand that every public key has an owner.
Every account on Solana has an owner field, which is a program's public key or a program's ID.
The owner program is the only program that can modify the account's data or debit lamp words from the account.
## [39:00]
Do we remember from the last class that accounts can also store data in them?
If you want to change data inside that, you know, a specific account of yours, you will have to go through a program that owns that specific account.
Her account ko ek program own karta hai.
And only the program that owns that account can either debit Solana from that account.
That means decrease Solana amount of that specific account.
## [39:30]
Only that specific program can change the data inside.
Think of it as program's own accounts and only a few have right access to those accounts.
If there is, let's say the blockchain is very lean right now.
It only has two public keys.
I am the first user of this blockchain.
I went to phantom.
I created two wallets.
I got, you know, one, one solid, both of them.
Then the blockchain would look something like, I can't open this, but something like this.
Here, the miner will know, here, address one has this much LAM ports, this much Sol.
## [40:00]
Address two has this much LAM ports.
Address one ka owner is this very weird looking public key.
One, one, one, one, one, one, one, one, one, one, one, one, one.
It's still a valid public key, but it looks very weird.
It's a very special sort of a public key.
And then if you, if there is some data in there, great.
If I have just created from phantom, then data will, of course, be empty.
The other thing that it will store, sorry, not the other thing.
The one thing that you can see it stores is not just your LAM ports, but who is the owner
of this address?
## [40:30]
The simplest hash map stored over here stores, not just how much sold that you have, but also
who is the owner of this account?
Now, for most accounts, the ones that we create, the owner is the system program.
The system program is the only one that can debit your Solana.
That is why when I was creating a transaction here, I was creating it to the system program.
I was talking to the system program because the system program is the only one that can debit
Solana from my account that can decrease the Solana from my wallet.
## [41:00]
Why, because my wallet, if you look at this wallet right here, the owner of this wallet is the system program.
How do I know this?
Again, from the JavaScript code or, you know, from the JavaScript code is fine.
I guess you can run connection, const account data equal to connection dot get account info.
And it will return.
## [41:30]
And it will return not just your Solana balance, but everything stored in this hash map on this validator.
In this hash map, every newly created account, which has some Sol, eventually on the miner looks something like this in a hash map.
The public key is the key and the value is not just the Sol that they have, but the owner, the data, everything.
If I log this account data, you will see what gets printed is a promise pending because this is a promise let me await it.
## [42:00]
What gets printed is, what is the data inside this account?
This field right here.
Now, this is like a random account that I have.
I have not put any data in it.
Hence, the data field is empty.
How much LAMPorts does it have?
Is this a program or is this not a program?
Executable true or executable false?
Who is the owner of this account?
## [42:30]
And who is the owner of this account?
Let me try to log it dot owner dot to base 58.
If I log it, you will see the owner is this weird looking 1111111 address.
If I copy this address and paste it on explorer dot Solana dot com, where I reach is the system program.
So, most wallets that you and I create are owned by the system program.
Every address, every account on the blockchain, only the owner can debit the Sol, that is reduce your amount of Sol or change the data inside.
## [43:00]
In this case, it's the system program.
That is why, when you transfer someone's Sol, what is actually happening is,
some code like this is running, where you are talking to the system program, signing the transaction, telling it,
system program has the power to debit your account.
No other program on the blockchain has the power to debit your Sol.
By default, every program on the blockchain is owned by the system program, the system program itself is owned by the native loader, and there is a weird loop over here, native loader is owned by the BPF loader, which is owned by, you know, again, native loader has the loop.
## [43:30]
But all addresses that you and I create are actually owned by the system program.
But for all practical purposes, for all practical purposes, for all practical purposes, all simpler things, like transferring Sol, system program, you can assume the blockchain looks like this.
## [44:00]
A system program and, you know, some validator specific programs, vote program, but other than that, you can assume blockchain as we dive into more complicated use cases, we will see how more programs are added here.
More programs are present here. And how do you interact with them? Do we understand the concept of an owner? Every account on the blockchain, let me open a random account, you know, this one right here, let me copy its public key.
## [44:30]
Let me paste it here. When I paste it, this account does not exist because it doesn't have any soul in it. But, you know, the one that does exist, we know, which is the one that I had created, Solana address.
This does have some soul on DevNet. If I do open this and change this from mainnet beta to, you know, DevNet, you will see the owner is again the system program, the assigned program ID is the system program, executable is false, because this is not a program, this is a normal data account.
## [45:00]
Specifically, when does the owner is not the system program is something we'll get to very small, which takes us to the more better part of today. What is the system program? The system program in Solana is the most fundamental built in program. Its address is this, it is hard coded. It's responsible for the core operations of the network.
When we say core operations, we just mean creating a new account, transferring someone's soul, you know, a bunch of other things, but the important ones are these putting data or, you know, allocating space in a specific account.
## [45:30]
And even if you want to change the owner of an account, if there is an account, you know, if this address is owned by system program, if you want to change its owner to a different program, that also is done through the system program.
And the system program obliges and changes the owner field of that specific account. So, system program lets you do four things high level, create a new account on the blockchain. If you want to create a new account in which you want to store some data, or you want to create a new account where you just want to store some soul, you will talk to the system program to do it. Here is the code for it and the transaction for it. We will see it very soon.
## [46:00]
Transferring soul, we saw the code very recently. Okay, you do have to interact with the system program to transfer soul from one account to the other.
## [46:30]
Assigning ownership, if you want to change the owner of an account from system program to a different program, you have to talk to the system program, it will be able to change the owner.
Once the owner is changed, system program can't do anything. The next program has the power of changing, you know, any data inside. So when the ownership is transferred.
Now the other program has the power of changing the data or debiting the soul in that account, not the system program. System program has power on top of most of these accounts because the owner of most of these accounts is the system program.
## [47:00]
Eventually, we will create accounts on the blockchain whose owner will not be the system program but be the token program. When that happens, the system program can no longer debit soul from its account or change the owner because the owner itself has changed.
Allocating space, if you want to allocate some space in an account, this account needs to show five bytes of data or 10 bytes of data that can also be done by the system program.
## [47:30]
So let's look at the code one by one. We already saw some codes. Hopefully, this shouldn't be too hard to read.
The create account function I've written like a bunch of code but if you try to read through it, the create account function will create a new key pair, a new pair from the byte array that I have my public private key pair.
Key pair dot generate generates a new randomly created public private key pair that I want to create. Let's say, is function ka kaam hai, kya this pair is already there and create a new account on the blockchain with a random public key.
## [48:00]
So it calls key pair dot generate to generate a new account. Us ki public key ye hai.
Then, have we seen this code before?
Cost transaction equal to new transaction dot add the first instruction which is not system program dot transfer.
I am not trying to transfer soul now. I am trying to create a new account from this public key which means this is the public key that's going to pay for gas, that's going to pay for creating the new account.
New account public key, konsa neya account banana hai, that is this randomly generated key pair ki public key.
## [48:30]
Lamp puts, how much soul needs to be stored in there? What is the space you want to reserve?
Zero is fine but if you want you can reserve more. This space is on top of what is already stored on the account.
Every account needs some space for storing all of this.
Is ke ooper data mein kya kya lla hai.
Data is extra space on top of everything you know present over here.
Program id, who is going to be the owner of this specific account which you know, again, can be system program ki program id, which is one one one one one one one one one one.
## [49:00]
Or you can assign whatever owner you want over here ki he account owned ho ga is other program id.
So you can decide which program id owns that specific account.
Send and confirm transaction and you know, you can see the newly created wallets public key.
I ran this code right before the class.
This is my wallet's public private key pair on my wallet's you know, private key.
And hence, you know, this code should run on my machine on your machine also because many have paste here.
## [49:30]
And we already saw this private key already has you know, three, four soul in it.
So if you also paste this code, you will see a transaction on the blockchain, which if you explore, you will see the instruction that is called is the create account instruction system program has many different instructions that you can call specifically the create account account instruction is the one that we called well, you know, whatever.
These are the specific details around which account was created, who created this new account, what was the sold transferred over there, what was allocated data size, and you know, who owns this newly created account, you create a new account by interacting with the system program, this is the code for it, this is the transaction.
## [50:00]
And similarly, we already saw the code for transferring sold.
This is a CLI code, Solana transfer, whatever is the public key that you want to transfer to, what is the amount that you want to transfer, allow unfunded recipient.
When you run this command, you'll be able to transfer from one wallet to another, assigning ownership, if you do want to change the ownership of an account, the code would look something like this, you create a fund transaction, which if you don't provide it an owner, then you know, the owner by default will be a system account.
## [50:30]
And then you create another transaction system program dot assign that changes this public key owner from the system program to a new owner, you can decide what this new owner is could be the token program could be something else.
In my case, the new owner is like some random key right now.
So this won't work.
But when I tried this locally, the new owner was the token program.
And you know, the final transaction that you saw that you will see, looks something like this.
## [51:00]
Assign account, this address, assigned program ID, I changed from 111111 to a different program called the token program.
What is the token program?
We'll come to very soon.
But if you want, you can change the owner of an account.
There are specific use cases where you have to do that.
We'll see that use case very soon.
You have to interact with the system program to be able to do it.
And lastly, allocating space.
If you do want to store some data in a specific account, usually we don't.
## [51:30]
We'll see that this account has no extra custom data.
This account of mine on the blockchain looks something like, you know, this.
Lamports, owner, executable, false.
Data is empty.
There is no extra data, custom data stored on top of it.
But if you do want to store some custom data, you can create a new account by calling systemprogram.transfer or systemprogram.create account.
## [52:00]
And then look at the second transaction, systemprogram.allocate.
This public key we need to allocate space.
Who do you think should sign the second transaction?
If on my wallet, I want to change the owner or if I want to add some space, of course, I have to sign it, right?
So, whatever account public key is, if you notice, that account is actually signing the second transaction.
The first transaction is signed by the pair.
My wallet, that was, you know, whatever, creating a new wallet.
## [52:30]
But once the new wallet is created on-chain,
that means the transfer has succeeded.
And the code, the wallet actually exists on the blockchain.
I wait for 30 seconds.
This I do because the confirmation level is finalized.
In DevNet, the transaction doesn't really reach all the way, whatever.
You basically don't see the transaction on-chain.
Unless you wait for like some 20-30 seconds.
So, I've added an artificial wait over here.
After waiting for 30 seconds,
I send the second transaction and the second transaction is signed by this account.
## [53:00]
Not by the original pair.
The account itself.
The new account was created.
He signed the second transaction.
Yes, brother.
I want my owner to change from the original owner.
I want my space to increase from 0 to a space of 100.
That means it is this account that will pay for that data on-chain.
Whenever you are storing data on-chain.
In this case, 100 bytes.
Then you also have to store.
Solana rent 100.
## [53:30]
You also have to store 0.001568 sold with it.
If you want to allocate this much space, you also have to store this much soul on-chain.
Whenever you want to get rid of the space, you will get back that soul.
But the account that is signing the transaction is the account who will pay for that soul.
So if you look at the transaction here, you will notice I paid a significant amount of soul in this transaction.
You know, my balance went down by, I would have hoped, more than one.
## [54:00]
Allogated data size 100 bytes.
Account inputs.
I would have hoped to see slightly lesser balance here.
Allogated.
Oh!
My bad.
My bad.
It's confusing.
I'll tell you one thing.
Whenever I create a new account on-chain.
And I say that I have to store 100 bytes.
That means I need to have at least 0.16 sold.
## [54:30]
I don't have to store it separately somewhere else.
I don't need to lock it.
If I want to allocate 100 bytes, it just means this much soul should be present in that account.
When I ran this code to allocate 100 bytes on this specific account.
When I saw that transaction, I was hoping that this account will be a little bit less.
## [55:00]
But no.
What allocate space does is, it just ensures that this account may at least 0.001586 sold.
In this case, it has 0099 sold.
Which is more than what is needed to store 100 bytes.
So, this account is good.
If you already have an account on-chain which has 100 sold in it, you can actually store,
you know, whatever.
One megabyte of data in there.
Because I have 100 sold already.
If an account has X number of sold, it can actually store Y number of bytes in it.
Based on whatever this, you know, conversion is.
## [55:30]
If you have this much sold in your account, you can actually store 100 bytes in it.
You and I don't, whenever we, you know, create an account on Phantom.
If we have some sold, if I open this random one, I do have 0.4 sold in it.
If I want this account, because I already have some sold in that account.
But I haven't stored anything in that account.
If I open this on sold scan, you will see this account doesn't have any data.
If I want, I can store some data in it.
But right now the data is 0.
## [56:00]
Because I already have 0.4 sold in it.
You know, I can actually store 1000 bytes.
10,000 bytes.
100,000 bytes, which is whatever, you know, some kilobytes.
I can store these many bytes in this account.
Because I have 0.5 sold in it.
If I had 0.4 sold in it, I can, you know, whatever.
Store as many bytes in that specific account.
Because it is already so sold.
So, you understand?
System program, 4 things support.
Whoever has written this contract has exposed 4 functions.
## [56:30]
Function number 1, create a new account.
Function number 2, transfer sold from your account to a different account.
Function number 3, change the ownership of a specific account.
Whichever account wants to change its ownership needs to sign that transaction.
And lastly, allocating space.
If a specific, you know, account wants 100 bytes to be available,
Where we can add some data eventually.
How do you put that data is a separate question.
This transaction does not put any data in it.
This transaction simply allocates 100 bytes.
## [57:00]
What data will be available?
That is not possible through system program if I'm not wrong.
Correct me if I'm wrong.
But I don't think that's possible through system program.
The way that is possible is, you allocate 100 bytes.
You change the ownership to a different program.
And the different program can then change the data inside.
I don't think the system program lets you actually change the data.
It lets you allocate 100 bytes.
But they remain empty.
If you actually want to store data in it,
You will have to change the owner of that account to a different program.
That program can actually put data inside these 100 bytes.
## [57:30]
That is what the system program does.
Do we understand the concept of system program?
I will answer some questions.
But before that, how are we doing?
The four functions that it exposes.
And you know, how do you interact with those four functionalities on chain?
Do we understand?
Okay.
77% is not great.
I'm going to look at Q&A.
Explain for allocating space.
## [58:00]
Yes.
System program.
I will in a bit.
Stupid question.
Is the system program for DevNet and Minet different or same?
Does every custom token that we get is owned by the SPL token program?
The answer to both of them is yes.
It is the same program.
I think they make them same.
Binary is exactly the same.
Looks the same.
On both DevNet and Minet.
And yes, every custom token that you create is owned by the token program.
Why does rent exempt minimum mean when I run $100?
## [58:30]
Rent exempt minimum.
Oh!
It means,
If you don't have this much soul in that account, you can't store this much data.
You can't allocate it.
You can't allocate it.
You can't allocate it.
You can't allocate it.
Was just reading the result from a transaction.
What is a CU profile?
## [59:00]
It's the compute unit profile.
This transaction has used many compute units.
For a very complicated transaction, you will use more compute units.
For an easier transaction, you will use less compute units.
Whenever you're sending a transaction, when you give some priority fee, that priority fee is, you know, per compute unit of sorts.
You have a max compute unit.
How much per compute unit?
You have extra gas fee.
For bigger transactions, the priority fee that you have to pay is more.
The base fee is always the same.
Pre is retail creating new accounts.
## [59:30]
Why we didn't use system account, create account directly?
Because transferring sole and allocating size will require two transactions.
We can do that.
I just wanted to show an example.
When you do create account, you can also just give the space that you want to provide.
Why do very large companies capture very large sole, suppose 50%?
So there is less supply and the price will increase and the rate applies in sole.
I don't know if any company does that specifically or any employee takes sole as fees.
So it might be a good question.
Also a little off topic.
When you store data on chain, so it's stored in every validator.
## [60:00]
Yes, it is stored in every validator.
How?
I will put some random gibberish in there.
Sure.
If you want to store 70,000 bytes, that's like 70 kilobytes of data.
You will need to have $50 worth of sole, whatever, 40, whatever this amounts to $30.
So yes, if you have 0.48 sole, you can store 70 bytes, kilobytes on chain.
The math works out.
It is enough money.
That's, you know, whatever stored in accounts.
The validators will never run out of space.
## [60:30]
That is the whole point of having rent exemption.
If you want to store X amount of data on chain, you need to have Y amount of sole.
The amount of sole is limited and hence the amount of data that you can store on chain is limited.
Can we be able to change owners of other people's account if you have their private key?
Yes, you can.
If the only thing the system program expects when you call, you know, system program.allocate,
## [61:00]
it expects, jo account change ho raha hai, that needs to sign the transaction.
If you have your friend's private key, yes, you can change the owner field of your friend's account.
Even though you probably don't want to do that.
You will just transfer their solana from their account and not change the owner.
That's, you know, a little weird of a use case.
Will the rent be taken or just exempt?
It's just exempt.
It's like pagadi.
If you've heard of pagadi in Indian, you know, states, in some states, you can just give 50 lakh to an owner and he will let you stay in your house rent free.
## [61:30]
That 50 lakh is called pagadi in some Rajasthani states.
You don't pay a monthly amount of 30,000 rupees a month as rent.
You just give them 10 lakh upfront and they let you stay in your house.
Whenever you want to leave the house, they return you the 10 lakh.
That's how, you know, a lot of times rent in Indian cities also works.
And the same is true here.
It is not going to reduce your solana amount.
Initially, I saw that when solana came, there was actually, you could actually store less soul, but it will start to reduce your soul.
## [62:00]
It will start to take rent from you.
But now that is removed.
So now you have to store a minimum amount of soul to be able to store 70,000, you know, bytes on sea.
Whatever the confidence drops, it will not.
If you try to send, solana will not delete it immediately or easily.
The transaction will fail.
You will have to reduce the space first and only then can you remove that solana from your account.
Anonymous attendee.
So data is also stored in system program.
## [62:30]
Not exactly.
System program only has the code.
Data is stored in this very big hash map that we saw on every validator on every validator.
There is a very big hash map of, you know, this public key.
It's stored in a very big hash map.
It's stored in a very big hash map.
It's not really stored inside a program.
What is the need of storing data?
Is there any specific need?
Yes.
If you open, if I open my phantom wallet, you will see I have 54 USDT is 54.
## [63:00]
This amount, this number is not supported by the normal fields here.
Lamports.
How much sol I have, I can be stored.
Who is the owner?
Is stored on this address.
Is it executable or not?
Stored in this address.
Everything else.
How much USDT I have?
How much YES token I have?
How much LAMA finance token I have?
The name of this token, the image sort of, of this token slightly, you know, wrong statement.
But, yeh sara data, kahiin kisi address nahi ho ga na.
That is, in the end, custom data.
## [63:30]
This custom data on some account is what dictates how much USDT I have.
This number, 54.800 or whatever, is actually stored in an account somewhere as custom data.
Because this Lamport fields only represents how much sol you have.
Every other token balance is stored in the, in this specific data field.
What happens if account balance drops below?
Okay, answer to that.
I sent some sol to make phantom wallet address on devnet.
## [64:00]
But I am getting something like, how much would you like to stake with phantom?
It's just an address.
It wants you to stake with them.
You know, you don't have to.
Is there a way to reduce the computer units?
No.
It depends on who has written the smart contract.
It depends on how much they have optimized their contract to spend the minimum amount of compute units.
You can't do anything.
You're just a client attracting with it.
Is account, is create account code, why did you send new account public key in sender's array?
## [64:30]
Then you, great question.
Unfortunately, when you are using create account and not transfer, then whoever you are creating, whatever new public key that you're creating needs to sign the transaction.
Unfortunately, when you're transferring, it's sort of permissionless.
That I'm using here and here and here and there.
But unfortunately, now whoever wrote the create account function, does expect that the new account is made, that account needs to sign the transaction.
## [65:00]
Okay, then I can just transfer, right?
I will simply call transfer.
Yes, if you do call transfer, you don't have to sign the transaction with the private key of who you're sending to.
Okay.
But when you call create account, create account checks that the new account has been made,
does it have signed the transaction or not?
There needs to be two signers.
The person who is paying for the transaction.
The person who is paying for the newly created address.
## [65:30]
And also the newly created address needs to sign this transaction.
If I do this, you know, space zero, if I.
From public key, new account, public key, Lamport, space.
From public key, new account, public key and program ID.
Who's the owner?
Which is going to be, let's say the system program itself.
## [66:00]
If I send this transaction, and if the new recipient one does not sign this transaction,
if I do a bun index.ts, you will see this transaction fails.
Unfortunately, whoever wrote the create account function in the system program,
does expect that the new account is made, that transaction will also sign correct.
But if you use transfer, then the person that you're sending to does not need.
Then why will I ever use create account?
You use create account when you actually want to store some space, when you actually want to change the owner.
## [66:30]
If you simply do transfer, you can't specify the new owner.
You can't specify the space that you want to allocate to this account on chain.
But when you call create account, you can specify how much space and who's going to be the owner of this newly created account.
And in this case, unfortunately, the recipient also needs to sign the transaction.
So if you look at this, it says missing signature for a specific public key.
And that specific public key is the public key of the recipient.
If the recipient does sign this transaction, then it will work.
But unfortunately, when the recipient was made, I only have their public key.
## [67:00]
I don't have their private key.
And hence, I can't call create account on them.
I can transfer them some sole if I want.
By just signing myself.
But then that means I can't change their owner.
I can't change the space that they have, which should be expected, right?
If I'm sending someone's sole, only I have to sign the transaction.
But if I'm creating a new account and, you know, changing the owner of that account or allocating space to that account,
whatever is the newly created account, they should also agree that I'm okay being created
## [67:30]
and I'm okay, you know, having my owner set to the token program and not the system program.
That is why both have to sign the transaction.
Dumb question.
I mean, if the writers add more storage by buying more and more RAM systems to be precise,
so there will never be a storage issue.
No, I mean, there's not infinite RAM, right?
But the math works out for the current amount of sole and the current amount of available RAM.
But yes, if we had infinite RAM, sure.
## [68:00]
But there's a limit to, you know, how much RAM a single CPU can support.
And the current limit sort of work.
And the math has been done over the years.
The RAM capabilities will go up and, you know, even if the amount goes up,
they will be able to store everything in the RAM.
All right, more questions.
Lately, we did a concept of slots on Solana.
I mean, slightly off topic here.
But slots are basically, as I need to suggest, slots that have been created.
## [68:30]
Is slot pay, this validator is the one who's going to validate the transaction.
And blocks are what fill those slots.
So every slot can have one block or zero blocks based on if a specific, you know,
validator validated in their slot or not.
But again, slightly off topic.
Who is the owner of the token account?
The account of the token in the wallet.
It is the token program.
We're coming to that very soon.
What do you mean by account?
Anything that has a public private key pair and is present on the Solana blockchain.
On the validators, you know, in this very big hash map.
## [69:00]
Is bade se hash map mein jitne bhi addresses present hai.
Be it user addresses of you and me or some data addresses or some, the system program or the token program or any other contract.
Whenever I say account, I mean any one of these accounts.
What is the use case of changing the owner of the account?
We're coming to that very soon.
Since we are not renting number of bytes, does that mean we have to free it up sometime?
Why is it called rent?
## [69:30]
It is called rent because originally it was real rent and some money would get debited from some soul would get debited from your, you know, account every epoch.
But that doesn't happen anymore.
So now it's not rent anymore.
It's, you know, whatever.
Soul that you have put so that you have so much space indefinitely forever.
Whenever you want that soul back, you'll just have to change the space back to zero.
Then you can reclaim that soul.
When I send soul in phantom, it always, is it always a system program instruction?
Yes.
## [70:00]
If I open my phantom and if I open the last wallet, just my internet may have put some soul and let me go to settings.
Let me go to, you know, developer settings.
Let me change this to test mode.
You will see, I have some devnet soul 1.2.
If I try to send this 1.2 devnet soul from phantom to a random address, let's say 0.1 soul.
Send.
I can view this transaction.
When I view this transaction, notice, let me open it on explorer.solana.com.
## [70:30]
When you view this transaction on devnet, you will see, I have actually interacted with a bunch of other, you know, compute budget program for setting the fees.
But other than that, it's a system program transfer instruction that I have caught.
Even if I am in phantom and sending someone's soul, I am still interacting with system program card transfer instruction.
These two are just, you know, you will see them from time to time based on what wallet you're using.
## [71:00]
It just sets compute units for what extra priority fees that you want to pay for the specific transaction to land.
These, the compute budget program specifically is for specifying how much priority fee you're willing to pay.
But if you ignore the first two, third instruction here is a transfer program.
It's an instruction for transfer.
More questions before we proceed to the more difficult part for today, token program.
Memo program is also an interesting one that we should discuss.
It's for storing, you know, logging some things on chain.
## [71:30]
Basically a lot of times you don't have need to store state on chain.
You can actually just log it and then it's there forever if you ever open that specific transaction.
So it's another way to, you know, not exactly stored it on chain.
It's just a way to store it on chain for free by logging, you know, a few things on chain.
We'll come to the memo program specifically and we do.
Is a sole transfer just by a subscription or does it involve state changes too?
It is effectively a state transition, right?
My account balance got decreased.
The other person's account balance got increased.
## [72:00]
It is this full state transfer of my, my balance decreasing, the other price balance increasing.
Can we convert a normal account to a data account or executable account or vice versa?
You can convert a normal account to a data account.
I am unsure if you can convert it to an executable account.
Uh, that I am not sure of, uh, what's the way to specify?
Is it, can you change a normal account to an executable account?
Maybe.
I'm not sure.
Can you add data in there?
## [72:30]
Yes.
Can you change the owner later?
Yes.
When I have even forehead sole in it, I increase the spaces and as bytes.
Then when I use the sole is my space going to decrease.
No, it won't let you decrease, uh, spend the sole.
I think I could be wrong on this as well, but I think it won't let you spend the sole.
You will first have to decrease the, you know, uh, the data in your account.
And then you can spend the extra.
So it will not let you spend the sole that you have.
When I go to system program on Swallow program slash system, GitHub, it only has ideal.json.
## [73:00]
Um, is the program folder where the, for the system program?
Uh, that's a good question.
I don't know if you'll find like rust code for a system program somewhere.
Um, because it's part of the validator, right?
Um, so you'll have to go to the validator code.
Um, ideas are something else, which, you know, yeah, slightly off topic here.
But, uh, to get the system program, I'm sure we can find it, but you'll probably have to find it in the, in the Solana core.
Validator, like the Agave client or some other validator code rather than, you know, some other contract.
## [73:30]
It's a library.
Okay.
Can we transfer sold to recipient?
If they're, if they're wallet, if they have a public and no count?
Yes, you can.
A lot of times you'll see warnings.
If you try to do that in phantom key account, Kali, are you sure?
Uh, but yes, you can transfer to any public key that you want permissionlessly.
Um, even if you don't have the private key, only the public key.
How does, and if, even if the account was empty initially, how does Lana borrowing model ensure memory safety when enabling parallel lampboard updates across threads?
Oh boy.
## [74:00]
That's quite a question.
Toh, the way it supports concurrency or memory safety, uh, while enabling parallel, you know, lampboard updates across multiple threads is, um, whenever multiple transactions come.
Both side transactions, I think it's trying, it tries to do them parallelly, but it makes sure, um, the transactions that are running parallelly, uh, don't have any unions of, you know, accounts that are being written on.
Okay, 10 transactions, I, it'll make sure these 10 transactions, if it is running parallelly, there is no similar data that they're trying to write to.
## [74:30]
So there are no concurrency or memory issues.
How it does that is a good question, which we will get to when we understand what are the inputs that we send.
One thing that I've hidden from use right now is what exactly does this send to the Swaga blockchain?
You know, how do you tell it, that this program ID, this instruction I want to run, what extra do you have to give there, which, you know, the answer is an account info array.
Um, and using this account info array before it even executes a transaction.
It knows how your transactions.
## [75:00]
Um, it is going to touch these accounts.
So it will make sure if it's starting 30 of these transactions badly, none of them that's the same account to ensure memory safety.
Accounts can't have multiple owners.
They only have one owner.
Why are we starting?
This is a beautiful question.
It's going over your head.
Yeah.
I mean, depends on a few reasons as to why.
I mean, this is the most common program to learn.
If you want to do it, if not, then there's probably no reason to do it.
Okay.
When I go to system program on strana program slash system.
GitHub.
It only has our cancer that cool.
## [75:30]
How comfortable are we with the system program before we go to the token program?
Let's do a poll.
Do we understand the system program?
Only if we do, we'll be perceived a token program next.
Still down there.
77, 78%.
Do you want to do the token program today?
Yes or no.
If the answer is no, we'll do it next week.
## [76:00]
Do you want to do the token program today?
Yes or no.
If the answer is no, we'll do it next week.
If the answer is yes, then we'll do it today.
We'll do it today.
Boy bang 50, 50, but slowly exactly 50, 50.
And now slowly leaning towards, but no, it's like 50 and 49, which is like hard, tough choice.
I'll answer a few more questions.
We'll call it.
And I'll either do a slow offline video on token program again, or we'll do it next week.
One of the two, but make sure you understand the system program before you go to the token program.
## [76:30]
Then we'll have to understand the memo program.
This is how the next few weeks are going to be understanding the various programs that exist on the blockchain.
I'll try to create assignments around these for the people who can actually code.
Let's do token program and everything from here to here next week or in an offline video.
Any other questions I can answer that might be confusing you a little bit.
Can you some code to understand?
Yes.
Let's do some code very soon.
After I answer a few questions after created normal account, can we allocate 100 bytes in the same account?
## [77:00]
Yes.
Let's code that first after I created a normal account.
So how do you create a normal account?
You import the connection object from @solana/webtree.js.
That's the first thing you do.
Const connection equal to new connection.
And then the devnet URL, which is going to be api.devnet.solana.com.
That's the first thing you do.
Now you have to create that account on chain.
## [77:30]
So what is that new account that I want to create?
Const new account equal to.
If you want to create a new account on chain,
in which you have to add some data,
then you have to make sure you have its public key and private key.
Using just its public key, you can't allocate space in an account.
So I will do a keeper.generate.
That's a random keeper.
Const my wallet is keeper.fromsecret key.
New uint rate array.
## [78:00]
And this array I will pass my wallet public-private key pair.
How much balance do I have now? Solana balance.
Let's see.
I have 0.0.
I don't have enough Solana.
I don't know where I spent all of it.
Let me send back some Solana here.
Solana address from, you know, this phantom wallet,
which had 1.2 or something sold in it.
Yeah.
Let me send it back to my terminal wallet.
Solana, one sold.
Now if I do a Solana balance, I should probably have 1.something sold.
## [78:30]
Beautiful.
And what is the private key?
cat.config.solanaid.json.
This contains the private key of my terminal wallet.
That wallet has 1.06 whatever Solana.
Then we paste that here.
Now this my wallet.
What was your question?
After we create a normal wallet, can we allocate 100 bytes to the same account?
## [79:00]
Yes.
So let's first create the normal wallet.
This is a new account.
How will we do that?
We have to create a new transaction.
You know, transaction one equal to new transaction.
In this transaction, I need to add a new instruction.
Ideally writing instructions is really hard.
But thankfully, system program exports a bunch of these, you know, whatever functions that we can use.
You can use create account.
You can use transfer.
If you just want to put some Sol in it, then simply use transfer.
Okay.
I want to transfer from public key, my public key.
## [79:30]
So my wallet, not public key.
To public key, which is the public key.
And then, you know, the lamp quotes.
Let's say I want to send, you know, 0.1 Sol.
So that's this much lamp quotes.
Await.
Send and confirm transaction.
Transaction one.
Tell you what I will do.
Does anyone need to sign this transaction?
## [80:00]
If I am sending 0.1 Sol, I definitely need to sign this transaction, right?
My wallet needs to sign this transaction.
What else is missing?
Three to four arguments.
The connection object.
That's going to be the first one.
There we go.
This should create an account on chain.
Let's also log the signature.
After this is done, you said, can we allocate 100 bytes to the same account?
## [80:30]
Now, does this account have enough Sol to allocate 100 bytes?
100 bytes, you at least need 0.0015 Sol.
I have sent it to 0.1 Sol.
So it should be fine.
Now, one weird quirk about DevNet is that you don't have a transaction.
So I would just wait for, let's say 30 seconds before I move on to the second part, which is your question was after you created a normal account.
I have done that.
## [81:00]
I have done that.
Can we allocate 100 bytes to it?
So let's do that next.
Now I want to, after 30 seconds, allocate a few bytes to it.
So cost transaction 2 equal to new transaction dot add system program dot allocate.
What argument does it expect?
What argument does it expect?
Account public key and space.
Account public key.
The new account that I am creating, that public key.
Space you said is 100 bytes.
Cons.
## [81:30]
Cons.
Signature.
2 equal to await.
Send and confirm transaction.
On this connection, transaction 2.
And who needs to sign this second transaction?
If I am making my account space, the new account is what needs to expand or have 100 bytes available.
The new account needs to sign the transaction.
Now, my wallet has nothing to do with the second transaction.
My wallet's job was to create the wallet.
## [82:00]
After the wallet has been created,
it wants to expand to, you know, whatever.
More than 0 bytes or 200 bytes.
Let me log signature 2 as well.
Let's run this.
The first thing is creating the account.
Its signature log.
Let's see.
Did that happen or not?
If I go to explorer dot Solana dot com,
I can see the first transaction called on devnet.
## [82:30]
The transfer instruction from here to here 0.1 Sol.
The second instruction which will happen after 30 seconds.
Let's wait for it.
Should ideally allocate 100 bytes of space in there.
Now, how much space is now?
How much space is now?
It has 0 bytes of space.
It has 0.1 Sol.
0 bytes allocated.
Now, after 30 seconds.
Hopefully, this goes up to 100 bytes.
Because I have asked to allocate this much space.
This wallet itself has signed the transaction that says,
here 100 bytes.
So, we are hoping this second transaction should change this to 100 bytes.
## [83:00]
Now, there are 100 bytes available in this account.
So, to answer your question.
Yes, after you create a normal account,
you can allocate space in the same account.
Implement web to use on blockchains end up being so expensive just because of compute usage.
Because of storage fees, right?
If you want to store 100 bytes on chain, you have to have this much sold with you.
If you want to store 70 kilobytes on chain, you have to have this much sold in it.
70 kilobytes is nothing, you know.
## [83:30]
My very simple website takes 33 MB of space.
If you want to store 33 MB of space.
You need to have 229 Sol.
That's $20,000 or something like that.
Is it?
That's $20,000.
To store 33 MB on chain, you need to have $20,000 worth of sold.
That is why the space is very expensive.
## [84:00]
That is also why, you know, the blockchain doesn't, you know, there's no infinite space available.
And, you know, it's not like it will run out of storage.
Because even to store 33 MB, you need to have $20,000.
That's like 19 lakh rupees worth of sold.
Just to store 33 MB on chain.
Hence, the amount that you, the things that you store on chain are very optimized.
Atelier Normal can answer that.
PDs are written deterministically.
Correct.
The SocialToken account is written using the seeds.
## [84:30]
Correct.
Program can write managed soul of the PDA which are derived using the program ID.
Okay.
Programs can write and write.
That is correct.
Yes.
Because you can sign on their behalf.
The SocialToken account is derived using the SocialToken program.
Correct.
Then how can we say token program manages the SocialToken account?
The AssociatedToken account creates the new wallet.
It is still not owned by the SocialToken account.
If you look at the code base of the AssociatedToken account, you will see whenever a new token is created,
## [85:00]
a new token account is created, its owner is set to the token program ID.
## [85:30]
There you go.
Transfer checked.
Trying to find the exact line of code.
Oh, this is the wrong instruction.
That's why.
Hold on.
Create account.
## [86:00]
Process.
Create.
Associate.
Token.
Account.
When this instruction is called, if you notice, Create.
PDA account gets called with SPL token program ID as the fourth argument.
And if you look at Create.
PDA account function, the fourth argument is probably going to be owner or something.
The fourth argument is the owner.
So the owner is not the AssociatedToken account.
## [86:30]
It only created it.
But when it created it, what was it?
When it created it, it sent the owner to be whatever the token program ID was.
Not the AssociatedToken program ID.
The SPL token program ID.
So to answer your question, the final AssociatedToken account is still owned by the token program.
That is what we are coming to very soon.
Or if you look at AccelerDraw here, notice my token account is owned by the token program.
## [87:00]
AssociatedToken account owns nothing.
This, notice there are no arrows coming out of it.
It is never the owner of any of these accounts.
It's always the token program.
The AssociatedToken account program just lets you create them.
How can we say ATA owner is the token program?
As you saw, when the AssociatedToken account program you call create AssociatedToken account,
the owner field when you are creating the PDA is actually set to SPL token program ID,
which is the token program ID that the user sends.
Not the AssociatedToken program ID.
## [87:30]
The reason the confusion is that the ATA is derived.
The ATA's job is to derive the right address and create it.
System program can create a new account.
But it's not necessary that the new account is being made.
It can create a new account.
But it can set the owner to be someone else, right?
Similarly, ATA is creating the account.
But whenever it creates the account,
it is basically going to CPI into the system program.
## [88:00]
And it can tell the system program,
that is what this CreatePD account will do, right?
It will CPI into the system program.
System instruction allocate.
It will call create account on system program.
It simply does the same thing we are doing here.
## [88:30]
We are doing it in JavaScript.
This is doing it in Rust.
But effectively, it is CPI into create account.
It is creating a new account where the owner, it can set to whatever it wants.
It's not necessary if the associated token account program is the one that is creating this ATA.
It's not necessary that the owner has to be that kind only.
It can send the owner to whatever it wants.
It's just CPI into the system program.
And you can send whatever owner you want over there.
You transferred funds to an un-initialized wallet.
## [89:00]
So you should have to pay an additional fee to create the account for them.
Correct.
I did.
I did not see it.
But there is some extra fee.
If I send an empty wallet one,
so actually no.
What was the question you transferred?
So you have to pay some extra additional fee to create the account for them, right?
No.
No.
I just have to pay the gas fee.
Every Solana account on chain will at least have how many Lamports this guy has.
That's a U64.
That's 64 bytes.
## [89:30]
We will always have who is the owner, which is a public key, which is 32 bytes, if you remember.
We will always have executable, which is a boolean.
Ideally, it should be one bit, but you know, the format that Solana uses, it gets fired to four or eight bytes, one of these two.
So every account on the Solana blockchain will effectively need to at least store this much data.
So when you're sending someone's soul, you have to send them a minimum amount, which is, you know, whatever.
64 plus 32 plus four.
I'm not sure.
## [90:00]
This is close to 100 bytes.
This number looks wrong.
I think you can send someone lesser soul.
Let me try.
Transfer.
Alana.
And I want to send them, you know, these many.
It's a little bit of Sol.
0.10.
And let me send it to some random address.
It did work.
But there is a minimum amount of Sol that you need to send them.
## [90:30]
Sorry, coming back to your question.
And as long as you've sent them enough Sol that covers the space fee for this much, you're fine.
If you send them a very less soul, which, you know, doesn't even cover the rent off.
This might not be bytes or bits.
I don't know.
Solana rent dash dash help.
Because.
Length of the field.
Yeah.
I'm not sure if this is exactly bytes or not.
## [91:00]
I could be wrong.
We should check if this is a hundred bytes or something else, because this seems like too much rent for a hundred bytes.
But I could be wrong.
It might just be bytes.
Anyways, coming back to your question.
You just have to make sure they have some minimum balance.
That one, Solana balance should be enough to store this information.
And that's it.
You will, of course, pay gas fee.
But other than that, there's no extra fee that you have to pay.
More questions.
But why do we have an array for signatures?
## [91:30]
Can multiple wallets in that array while transfer?
For transfer, the array doesn't make too much sense.
That's why we're only sending one wallet.
But there are transactions in which it makes sense for two wallets or three wallets or even five wallets to sign a transaction.
What are those transactions will come to very soon.
But a big layer for transfer?
No, you don't need more than one.
But for create account, this one right here or this one right here, you do need two wallets.
The from who is creating the new wallet and the new account that is being created.
Both need to sign the transaction.
## [92:00]
Biggest confusion.
You are converting your Base58 private key into Uint8 array or vice versa.
And then you're using it.
But using the same thing, I can easily reach your private key and debit money from your account.
Is it okay?
You are converting Uint8 private key into Uint8 array or vice versa.
And then you are using it.
But using this same.
Yeah, you can.
I mean, I have shown my private key to you guys.
You can always convert this to Base58 and take money from my account.
## [92:30]
But I don't have any sole in it.
This is all DevNet sole.
This is an empty wallet on Mainnet sole, which is why even if you get access to my wallet,
you will not be able to take some money from it because there is no sole in it on Mainnet.
Can you know how many and which value later my transaction has hit?
You can.
Let's see.
It would just depend on the slot.
So every transaction will have a slot in which that transaction, you know, was assigned.
If you look at the slot here, you should be able to figure out what validator actually ran the transaction from this page somewhere.
## [93:00]
So, parent slot.
Ah, there you go.
Parent slot leader.
I see parent slot leader.
I see.
Ah, slot leader.
There you go.
This is the validator that actually ran your transaction, you know, which has whatever.
This much sole in it.
Which is, you know, whatever.
Is that?
That's probably not enough sole for a validator.
Maybe this account for something else.
But anyways, this is the address for the validator that ran that specific transaction of yours.
## [93:30]
How did I reach there?
I figured out that the slot made transaction landed.
This slot right here.
And then I saw who is the slot leader.
That is the, you know, the person who, the specific validator that landed your transaction.
Is there a private key of standard system program?
No.
I mean, even if there is, it doesn't matter because it's an immutable program.
I'm sure.
I mean, no.
So you're saying the special key, right?
Most probably it lies off the curve.
Most probably there is no private key for that specific, you know, special public key.
## [94:00]
When Solana price increases, eventually storage will be expensive.
So why can't I rent huge amount of bytes right now?
Renting huge amounts of bytes is the same as buying Solana.
So you're just banking on the fact that Solana's price will increase.
So the, yeah, you don't have to rent huge amount of bytes right now.
You just have to buy a lot of Sol.
That amount of Sol will always give you the same amount of bytes on chain.
Right?
If you haven't bought a lot of bytes, you just want to buy that one, Sol.
## [94:30]
You don't necessarily have to allocate as many bytes on chain.
Whenever the price of Sol goes up, yes, people will want your Sol to store it on chain.
You just send them your Solana.
You don't necessarily have to allocate bytes.
You just have to buy it on Sol if you believe in this theory of yours.
I transferred some side of Sol from one address to my Phantom account.
I checked the address on Explorer.
Why is the transaction history empty?
The Explorer might be signing up or you might be on DevNet.
You might be checking on Mainnet.
That's the only thing I can think of.
## [95:00]
If you remember a while back, from this wallet, I sent it to DevNet.
I mean, a lot of times, you know, whatever, as you can see, Phantom is being weird right now.
I sent it to a transaction and I don't see them.
But when I go to Explore.Splorer.com, I do see them.
You should see them here at some point as long as you are connected to DevNet.
You might be on the wrong network or, you know, it might just be acting up for some reason.
There's no reason for you to not see your transaction on the Explorer.
Unless you have selected the wrong network here.
## [95:30]
Can create account function always need private key or the recipient? Yes.
Unfortunately, it does.
Whoever has written the create account function does check that whatever account is being created.
Has that signed the transaction or not?
So, yes, you always need to sign it.
What is my custom program owns a PDA account?
What if my custom program owns a PDA account and this PDA only has someone's role in it?
Can my custom program send this role to someone? If yes, how?
Yeah, it can, right?
You just have to dictate that in the logic of a smart contract.
## [96:00]
You know, if I sign this transaction, which is the admin, I should be able to pull all the funds from the PDAs that I own.
And as long as you return that function, sure, you can do that.
But any contract that you see on chain, you know, Jupiter contract,
they're very well audited to make sure that whoever has written that contract hasn't left a function in there,
hasn't left a banter in there that lets them, you know, just sweep,
sold from all the PDAs that that specific account has created.
So, yeah, if you can write the logic to do it, but then people will not trust your program as they read through your program,
## [96:30]
reverse engineer your program and see that lets the admin sweep all the PDAs.
So, they will not use your program.
And for creating a PDA account, who pays for the rent here?
Owner program or the user?
User.
A program can't pay.
It's the user who's creating from PubKey.
You mentioned this guy right here or account, you know, whatever.
Create account may be from PubKey.
Whatever from PubKey is, is the one who's paying for that transaction.
## [97:00]
How can we allocate 100 bytes space in the DevNet account?
How is it beneficial for Solana validators?
Since we are not spending the real soul in DevNet.
What's nothing right?
Yeah, it's what's beneficial for them is the transaction cost.
The transaction is the UC cost.
They don't care.
This is just a Solana model.
The sole can be used to store data on C.
Validators can't say getting managed to come off.
Validators, we to earn monies for every transaction, be it this allocate space transaction.
Someone has sent them some Sol.
## [97:30]
That's what they'll, you know, get.
They will not get any portion of that Sol rent.
That's just the architecture of the runtime.
To make it a sustainable blockchain, you need to allow people to store data on chain
without it reaching the validators.
And hence, you know, that's just an architectural decision.
It doesn't benefit the validators at all.
System program might have more, but I think these are the four.
I mean, you can just check, right?
Okay, dot, allocate, assign, create account, create account with seed, create non-seconds.
## [98:00]
They'll actually punch up the transfer, non-authorized, non-advanced, and so forth.
Like a lot of functions that the system program exports.
Okay, answer that.
Validators also run test and that is correct.
Here is a simple version.
Starting the way you asked.
I'm a bit off track.
I have a doubt.
If only system program can transfer Sol from one account to another,
and everything is validated on chain, then how flash token exists?
## [98:30]
What do you mean flash tokens?
You mean flash loans?
Also, it's not only the system program that can transfer the Sol.
The owner of an account can debit Sol from that account.
Now, most accounts are owned by the system program, but if there is an account on chain, let's say this, you know, eventually we'll understand this.
But let's say this Trump Mint account is not owned by the system program.
System program can't debit Sol from it.
## [99:00]
Token program can debit Sol from it.
So same is true for this, you know, this ADA that I've created here.
The token program can debit Sol from it.
This guy can't.
Only the owner of a program can debit Sol from it.
Most accounts are owned by the system program.
Is a real blockchain concept just a fake term on the internet?
What does that mean?
Is that a real?
I don't understand the question.
If PDA runs out of LAMP ports, does it get deleted like normal accounts?
Again, a PDA won't run out of LAMP ports.
## [99:30]
The transaction would fail.
That's trying to debit the LAMP ports.
If it's below, you know, whatever the space it's allocated.
The same is true for normal accounts.
If you try to transfer Sol while that Sol is being used for a specific space, I would assume.
I think it's most probably is correct.
And the same logic would apply to a PDA.
You can't really transfer Sol out of it if it is allocated some X amount of space.
The transaction that's trying to take out the Sol will fail.
How to get ATA with JS code?
You will have to use the...
## [100:00]
I mean, it's pretty simple.
It's very close to what we've written here.
But you just have to use the @solana/spltoken library.
There's also codes here if you want to see it.
If you go to the slides and then go to equivalent code in JavaScript,
you will find create an associate token account to mint some token to it.
So there's a create mint function that is exported by most of the Solana/spl token.
This one right here, which has, you know, basically the right instructions.
This will create the right instructions and send it on the blockchain for these inputs.
## [100:30]
Here for this Mint authority...
Oh, this is create mint.
My bad.
You wanted ATA, right?
Mint new tokens.
So this one right here.
The get or create associate account function will do what it says.
It will create a new associate account if it does not already exist.
Using this connection, using this pair for this mint, for this new public key.
Is public key ka is mint ka associate token account banjarega?
By using this get or create associate token account function.
What is the PDA?
## [101:00]
We'll come to it like very sidetrack sort of a question.
We'll discuss it when the right time comes.
Right now, we don't have to worry about that.
Right now, what we do have to worry about is the associated token program,
which is what we'll understand next.
Everything from here to here.
In the next class, hopefully this one was easy.
You had a bunch of questions, but you know, hopefully the questions are answered.
I'll ask Prash to create a bunch of, you know, assignments,
which can also be a base for what will be asked in the contest.
Probably go through those and do the assignments.
## [101:30]
It'll just be, you know, something around this direction.
Create a new account, fund a new account, change the space on and so forth.
So hopefully you attend that.
You do those assignments.
It might help you in the contest assignments that you will give.
That's all the hint I will give.
With that, I'll see you guys next week when we'll go through the token program.
Now, we're going a little slower, but not too slow.
Like we don't have to cover Ethereum this time.
So we're like, fine.
If we have six months worth of, you know, time, I think we'll be fine this month.
And the next month we'll still do some client side.
## [102:00]
So then we'll start contracts.
I'll end it here.
I'll see you guys next week.
Bye bye.
