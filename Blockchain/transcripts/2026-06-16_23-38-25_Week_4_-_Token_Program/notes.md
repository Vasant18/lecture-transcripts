# Week 4 - Token Program

## [00:00]
files and what you can do is you can export them in something called the path environment
variable. So if you look at my path environment variable, you'll find, you know, a bunch of
these folders, whatever is present, for example, slash users slash here slash dot cargo slash bin
has all of my Rust binaries. So if I run the cargo command or, you know, Rust C command,
## [00:30]
all of their real binaries are present here. When I run the brew command, the actual binaries for
that are present over here. So the path variable in your terminal stores where your binaries are
present. So they are accessible to you here directly. And I don't have to go to this folder
first and then find, you know, whatever the Solana dash Kijen executable. I can simply call in any
## [01:00]
random folder Solana dash Kijen because the folder where actually Solana Kijen is present, that is in
my path. So a lot of times whenever a CLI installs, it by default tries to, you know, push its binary
path. If it can't, it asks you to do it, please put it in the path. So what, if you remember, there's a
command that I ran, export path equal to this path, which is where my Solana binary is present,
colon, which was the first path already. So what will this command do? This command will take the
## [01:30]
current path, which means the current path variable, which is, you know, basically everything from
here to here already. And what did this command do? It added the Solana CLI binary path to the
path variable. So I ran this command, which added the Solana CLI bin path here.
And now I can, you know, use it without actually going into the folder. So generally good practices,
whatever path variables you have, put them in your, in your proof of state. I mean, proof of history is
## [02:00]
like a more specific concept, but in general, if you look at it, Solana does use proof of stake only,
which means, you know, the more stake you have, the more you can do. The slides are over here. And I think
with that, I will move on to the next slide because we don't really need the CLI for a bit. We'll come to
the CLI very soon. But CLI, you know, creating a token. I'm hoping by then you can install it. But on
## [02:30]
Windows, you know, at my next section, I will proceed to the next slide of a very simple concept. Nothing
crazy. I think most people already know this or, you know, might understand this from the web to world.
There is this concept of clusters on Solana, which basically means there is one production cluster or what's called
the mainnet beta cluster, which basically means a bunch of machines, cluster means a bunch of validators. For
example, the green ones over here, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10. These 10 green machines, in actuality, you know,
## [03:00]
some 1000 machines, which are 1000 validators that are talking to each other. It's known as the mainnet cluster, is the
cluster in which your real Solana is stored, is the cluster in which, you know, if you lose your private
keys, bad things can happen, people can actually take your Solana and, you know, you're going to go
broke. But there are also devnet and testnet clusters. So this red thing over here, this validator, this
validator, and this validator might not be running the mainnet validator, might be running the devnet
## [03:30]
validator. What is devnet? It's like a test playground. If you want to deploy a smart contract, if you want to
interact with the smart contract, you can do that on these machines. If something goes wrong, the Solana
that you have on this devnet cluster doesn't mean anything. And you don't end up losing, you know,
any money, if things go bad, things go bad. And on the devnet and the testnet clusters, validators,
clusters, you can airdrop yourself free Solana. You can open, you know, Phantom, and you can actually see a
## [04:00]
hundred soul in here. In your devnet Solana account. If I go to settings over here, and you know,
preferences maybe. And let's see active networks, developer settings. Testnet mode on Solana, I can select
## [04:30]
Solana Devnet. What that means is, you can see how many Solana in my account on devnet. And I can have
hundred, hundred, hundred Solana on devnet validators. Devnet validators might think I'm very rich, because I can just
airdrop myself free Solana. What does airdrop mean? I got free Solana, that is what airdropping means. And you can
airdrop yourself free Solana on the devnet cluster, on the testnet cluster, because you might need it
for, you know, testing purposes, deploying a smart contract, interacting with smart contracts. On mainnet,
## [05:00]
of course, you can't do that. Your same public/private key pair sort of works across the three, you know,
validators or the three clusters. It's not like a set of public/private keys here.
The same private key will always put out the same public key if you're using ED25519, which is what Solana uses.
So whenever you're signing a transaction, the same public key is signing the transaction on devnet,
testnet or mainnet. If you want to actually land your transaction on mainnet, you will send it to the mainnet cluster.
If you or, you know, one machine like this, a green machine over here. But if you select devnet over here,
## [05:30]
and you know, then you go back to your wallet, it will actually show you how much Sol you have in testnet,
which I have zero Solana in this account on testnet. If I go back to settings and, you know,
go back to developer settings and select Solana, you know, whatever, testnet, which is another third cluster that you have.
Testnet is the least stable. Devnet is slightly more stable. Mainnet is, of course, the main one and the most stable.
Generally, when you do testing, you do it in devnet. I've never really used testnet or, you know,
## [06:00]
I've never seen people use testnet. Devnet is the one that you usually use. And you can always
airdrop yourself free Solana. How do you do that? I'll show it very soon. But right now, this wallet shows
my balance on Solana devnet. That doesn't mean my Solana on mainnet is lost. It just means that I'm
looking at my devnet balance, which, of course, is zero because I don't have any Solana on devnet.
That doesn't mean that if I turn back
to production mode and start to connect to the main end cluster, my money is still there. But
## [06:30]
basically, three different clusters of machines running the same code, one for devnet, one for
testnet, one for mainnet. The only difference is devnet where you can airdrop yourself free Solana.
That is not true for mainnet. How do you interact with various, you know,
environments? What is Phantom doing when I open this? And, you know, when I change the environment,
what URL does it change so that it doesn't go to mainnet, but to devnet? So there are some free,
you know, what are known as RPC URLs that Solana provides you. One of them is api.mainnetbeta.solana.com.
## [07:00]
If you send a post request here with a specific account, it will return you it's Solana balance.
We saw that a while back. If you send a post request to api.mainnetbeta.solana.com,
it will return you how much Solana you have on mainnet, which means these green machines,
this real production cluster. But if I change the URL to, from mainnet to devnet,
## [07:30]
it will return me how much sold I have on devnet. If I change it to testnet,
it will return me how much Solana I have on testnet. The good thing is,
I can airdrop myself Sol on devnet and on testnet. I can't airdrop myself Sol over here.
If I could, I would be very rich because I would have kept on selling it for whatever,
$80, $90. Do we understand the concept of clusters? These are the three clusters that you
usually use. Generally, you only use mainnet and devnet. Devnet is for, you know, public testing,
## [08:00]
whatever. And you can airdrop yourself Sol here. Here, you cannot. Solana RPC servers are your gateway
to talk to the Solana validators. Another thing I have used. RPC server. What is this api.mainnetbeta.solana.com
or api.devnet.solana.com? These are called RPC servers. You can rent your own also. You can go to
helios.dev. You can sign in. And you can rent an RPC server for them initially for free and eventually
## [08:30]
you have to pay them some more money. So if I sign in over here,
I can, you know, get a RPC URL for myself. And why would I want to use this? Because
you can't send too many requests here because that's a cost to Solana. The Solana Foundation
is maintaining this, but they will rate limit you very heavily, which is why eventually when you have
## [09:00]
too many users and, you know, you have to send too many transactions, you will rent an RPC server.
For example, I have a free one over here. And if I go to
this RPC section, I can copy the RPC URL that Helios maintains for me. I can also not send a request to
api.mainnetbeta.solana.com. I can send a request to a Helios RPC server.
## [09:30]
Eventually, they're both similar to validator machines, just like someone's running a validator,
someone can run an RPC machine. But RPCs are a little easier to start. They are not taking part in
consensus. They are not real validators. They are a gateway for you to talk to real validators. Eventually,
when you're sending a transaction, or if you want to get someone's balance, that balance is stored in a real validator.
But you can talk to the real validator through these, you know, lightweight RPC machines that you can
## [10:00]
either rent from Helios or if you want to pay them money, pay them money and, you know, get a premium
one where you can send a lot of requests or use the free one. Either way, all of them will return you the
same thing. All of them are behaving the same. But mainnet beta one that Solana provides you is free.
That will eventually rate limit you. So you will go to Helios and get yourself one. This will also
eventually rate limit you. And then you can actually, you know, upgrade your RPC plan here, so on and so
forth. There are many RPC providers. It's a fairly big business on Solana or, you know, other blockchains.
## [10:30]
Helios is one, QuickNode is one, Triteon is one, where someone from SuperDevs, last SuperDevs now
actually works, Prapti, so on and so forth. There are many RPC providers. It's like a good business
generally on Solana. Alchemy is another one where one of my seniors works. So what are RPC servers?
There are a gateway to talk to Solana validators. At a high level, validators secure the network,
which basically means take part in consensus, make sure no single person can, you know,
change the transaction history. RPC servers let you talk to the network. You can create your own by
## [11:00]
going over here, or you can use the default one that we saw. A much more jargon around, you know,
RPC servers, but hopefully high level you understand, along with the real set of, you know, this is
validator one that is running. And you know, if on the world map, there are so many validators that are
running, there is also a bunch of RPC servers. Sometimes these validators can also enable, you know,
traffic from the internet and become RPC servers, but generally they don't because they're spending a
lot of their energy on doing consensus. And hence, you know, you can deploy more, deploy more lightweight
## [11:30]
nodes, what are known as RPC nodes. That can be your gateway to talk to the validators, which is what
you want to do if you ever open your wallet. When I open my wallet, I'm actually asking the blockchain,
right? How much balance do I have? How much sold do I have? I'm sending a request that looks
something like this. That means I'm talking to an RPC server. That means I'm talking to one of these
servers, which is probably talking to a real validator and returning me, how much balance do
## [12:00]
they think I have? So do we understand the concept of clusters on Solana, RPCs and validators? What is
the difference between an RPC and a validator?
We don't. We'll take a pause before we proceed. I look at Q&A. Solana clusters. All right. Can we make our own
## [12:30]
RPC servers? You can run your own validator. You can run your own RPC servers. It's much harder to run
a validator. It's slightly easier to run an RPC server. But yes, go to Amazon, run some code,
give it some default, you know, Solana validator URLs, and you will become part of the network. You
will be able to run your own RPC servers. Why is balance check a post request and not to get request?
That's a beautiful question because this isn't REST. You might have heard of, you know, REST versus
GRPC versus GraphQL. And similarly, what this is, is what's known as JSON RPC. And when you're using
## [13:00]
JSON RPC, you always send post requests, irrespective of the fact that you're doing a GET. Even though I'm
trying to call the GET account info method, I have to send a post request because this follows a specific
format or, you know, standard called JSON RPC. This is not a REST API call. This is a JSON RPC API call,
which are always post. Just like if you're ever using GraphQL, even if you have to fetch something
## [13:30]
from a server, even if you want to do a query, you still send a post request. And the same is true
for JSON RPC. So if everything is free on DevNet, how does DevNet test writer make money? They don't,
but there are like some other benefits that you get. Like if you're running a DevNet validator for one
year, then if you want to run a mainnet validator, a lot of people will give you their Solana stake
because you've shown for a year that you can actually run, you know, validators in production.
## [14:00]
You can sell DevNet Solana if you want because it's really hard to procure. Some people just, you know,
whenever DevNet Solana comes, there is infinite DevNet Solana. They just keep on minting more and more.
But, you know, what happens is as soon as Solana mints more DevNet Solana, people just take it.
And hence, you know, you probably can build a business around it. There's no good reason to do
it other than, you know, for validator reputation. For your, when you're running a validator,
there's a public key that you have, right? For the same public, you're running a DevNet validator.
You just have reputation. I've been running a DevNet validator for a while. So now when I'm running my
## [14:30]
mainnet validator, please give me your stake because I know how to run a validator. That's,
you know, one reason to do it. Why don't you directly talk to the network? And why are
PC also, how do you change DevNet in Phantom? You don't directly talk to a validator because
most validators will never expose, you know, a port where you can ask them things. The validator
is anyways, very busy doing one thing, which is validating, which, you know, if you're ever,
if you ever run a validator on a, you know, 32 CPU machine, you'll see all CPUs are being fumed at
## [15:00]
100%, just trying to catch up with the network. So you can't really open, you know, one more door for them
to, you know, to do things, which is why most validators will not open up to the public world.
But RPCs can talk to them because in the end, the validators do want to take transactions and,
you know, whatever, win, create the blog or eventually, you know, get some new sold.
And hence they would want to take transactions. But then they generally, when you start a validator,
you don't expose that it's RPC port. If you do, you secure it only for yourself and you don't really
## [15:30]
give it public access, which is why there's a whole business around RPC servers, creating them,
deploying them. How did you change to DevNet in Phantom? I mean, I also guessed it. I clicked on
this, I opened the sidebar, I clicked on settings, I selected developer settings, and then I checked on
testnet mode. That will start, you know, for all the blockchains, you hitting the testnet RPC or the
devnet RPC and not the mainnet RPC. However, what did I do? Open the sidebar, click on settings,
developer settings, followed by testnet mode.
## [16:00]
Okay, RPC, I will start with what RPC generally means. RPC means remote procedural call. It's a more
broader term and not really Solana related. RPCs are used in many places, you might have heard of this
thing called GRPC, you might have heard of TRPC. And similarly, there is another standard called
JSON RPC or JSON remote procedure calls. What RPC generally means other than Solana is when you are
## [16:30]
creating, you know, let's say a back end, if you've written rest backends in the past, if you've written
express in the past, you basically expose like post endpoints, right, sign up, and then post to sign
in, and then get request to get the to do's of a user, so on and so forth. And whoever is talking to
your server, eventually sends you a get request, understands that this is a rest server and you
know, sends a get request to whatever to do api.todoapp.com/signup or whatever, slash to do's,
## [17:00]
or sends a post request to api.todoapp.com/signup, so on and so forth. This is what's known as the rest
standard. But there are other standards that also exist like GraphQL, like GRPC, like TRPC is a
little debatable what it is, but JSON RPC, which say, don't write your backends like this, write
simple functions in your backends, for example, get to do's. And then whoever is calling will simply
## [17:30]
send something like this. Here, the method to call is get to do's. This is what a general RPC or remote
procedure call looks like. Here on the browser, I'm doing a remote procedure call. I'm calling a method
from here on a backend. From here, that is what an RPC is. If I call get to do's over here,
that is a call or a PC, a procedural call. When I do this procedural call from here, that's what a remote
## [18:00]
procedure call is. And in the end, it's a simple post request which is written. So it's not fancy. It
still uses, you know, the standard HTTP spec. But on your client, it gets a little easier to simply call
a function somewhere else rather than, you know, writing a post request or a guest request. Some of
these standards are GRPC, JSON-RPC, GraphQL. The one that Solana uses is JSON-RPC. So Solana says that
we have to talk about the backend. So you have to simply tell what version of JSON-RPC are you sending
## [18:30]
a request in. Ignore what ID is. It's just a client-side ID that you send so that the response that you get,
the method that you want to call, the RPC that you're doing and what arguments do you want to pass to
that function. In the end, there is a getAccountInfo function that exists on these validators. And when
you write, you know, when you send a request to this RPC with a body that looks like this,
## [19:00]
then you're basically telling that RPC that getAccountInfo method and it takes two arguments, you know,
whatever. The first argument being the address and, you know, the second one being some parameters.
These are the two arguments that I want to pass when I'm calling this function. The function does
its thing and returns some response to me that I see in the body over here. That is what RPC
generally means. RPC servers are basically servers that you can talk to where you do these RPC calls. Servers
## [19:30]
that have exposed this functionality where you can send, you know, getAccountInfo RPC call or getBalance
RPC calls, how much the RPC is balanced. And eventually we'll see a bunch of other supported RPC methods. But all
Solana validators are running RPC servers. Some of them don't expose the RPC, some of them do expose the RPC.
The ones that do, you can talk to them and do a remote procedure call over there which will, you know, basically
## [20:00]
expose the functionalities that a user needs. For example, sending a transaction, getting my balance, getting my USDC
balance, so on and so forth, all happen through an RPC server. So what is RPC? It's generally a protocol
or a standard. What is an RPC server? A server that you can talk to or specifically call it a Solana
RPC server which just supports this RPC protocol and hence you can talk to it and it can return your response.
That is what a Solana RPC server is. It's different from a validator because you can run more lightweight
## [20:30]
RPCs that are not really participating in consensus, that don't really need to, you know, earn more Solana
as a validator that are just helping end users talk to the blockchain. Why would someone do this? So that,
you know, they can charge the end users for using their RPCs because it's really hard to start your
own RPC. Any big company that you look at, look at Phantom, look at Backpack, all rent RPCs from one of
these services. Helios, Alchemy, Quicknode, Triton or Triton or however you pronounce it. None of them
## [21:00]
are running their RPCs themselves. Do we now understand the concept of clusters and RPCs? Just
like there are mainnet RPCs, there are devnet RPCs, you know, you can again run them in devnet if you
want, but there is no good reason to do it. Mainnet validators or your mainnet RPCs, the reason you might
want to run them is because you'll earn from your end users. That's how Helios makes money, you know,
whatever revenue they have. They have a bunch of services now, but what they started off with was
just providing RPCs to the end users. 86% understood. I'll look at Q&A for another second
## [21:30]
before I proceed to the Web2 data model versus the Web3 data model, which is the more interesting
slide for today. I'll look at Q&A for five more minutes and then we will proceed.
How come they, how they overcome rate limit by mainnet validators?
Why can't we surpass those rate limits? And oh, okay, great question. So the thing is API dot main
## [22:00]
api.mainnetbeta.salana.com isn't really a single
RPC server. It's actually a load balancer, which has all the rate limiting logic that actually limits
## [22:30]
you to talk to a real validator or a real RPC server. That is why there are heavy rate limits set
over here. The mainnet beta.salana.com heavily rate limited RPCs, not really a single RPC server.
It's a load balancer that you talk to. And if you're sending too many requests at the load balancer
level, you are blocked. Now, why can't I directly reach the main validator then? Because all main
validators are secured by a token. For example, if you saw my RPC URL from Helios, notice I passed it a
## [23:00]
token and hence I was allowed to actually hit this RPC server. So Solana has those tokens,
whoever is running the Solana devnet or mainnet validator. Load balances the load or you know,
forwards your load to a real validator and the tokens are only known by the devnet,
the mainnet or the Solana team. And hence they can rate limit you at the load balancer level. You
never really talk directly to a, you know, a real validator. Since it acts like a load balancer,
## [23:30]
how it chooses validator based on the nearest one. Yes and no. When you are sending a transaction,
things are a little tricky. A lot of things happen when you're sending a transaction,
because when you're sending a transaction, you basically need to send it to the
leader of a specific slot card, slot tickets, and Solana. But basically,
what happens when you're sending a transaction, when you want to actually change some data on the
blockchain, then it's sent to specific Solana validators, the ones that might actually create a
block when your transaction lands. But for get requests, it can be any and you know,
## [24:00]
it's probably some algorithm you use closest or whatever, you know, talk to a nearest validator
or you know, whatever validator they might have a partnership with or you know, allows traffic
from them so on and so forth. Does devnet also have same number account types as mainnet? Same
account? Yes. There's no difference in architecture. It also has smart contract accounts, data accounts,
normal accounts. How to get sold on devnet is a beautiful question, which is something you should
do very soon. It is done through what's called a Solana faucet. So you can go to a bunch of these
## [24:30]
faucets, faucet.solana.com is one. But it's not very easy to get if I do paste my public key over here.
So this is my devnet Solana. Let me go here, settings, whatever, change the network to devnet.
And if I paste my key here and click on confirm a drop, it will send me one Sol or whatever amount
I select over here. So you can airdrop yourself some Sol by going to a faucet, which you know, as the name
## [25:00]
suggests, faucet is, you know, sending you or dropping you or airdropping you some Sol.
Why JSON RPC instead of gRPC? It's, you know, their call. Also, gRPC doesn't work well with browsers
versus JSON RPC does. That's one reason I can think of. And you might want to talk to RPC directly from
your browser. And, you know, just a decision that they took. Again, this isn't the protocol in which
validators are talking to each other. This is the protocol that end users talk to the validator
to, which is fine. And all the optimizations that they squeeze, they probably do at the validator level.
## [25:30]
But you know, there can be many reasons or no reason at all that they chose, you know, JSON RPC over
others. All right, let's see more questions. Can two providers provide different balances? Yes and
no. It might happen. I mean, there are a few things that can happen, right? The validator itself can be
hacked, and then it can return you whatever balance you want. That still doesn't necessarily mean,
you know, real validator, but the JSON RPC server can be hacked and can return you bad data, which is why
## [26:00]
usually they say you should talk to two different validators before you actually confirm a very,
you know, a very important transaction. If there's a very important transaction, don't talk to one RPC.
Talk to an RPC from Helios, talk to an RPC from Triton, and one from Quicknode. And if all three of
them say the same thing, then only confirm, because one of them might be hacked. But other than being
hacked, it might happen, you know, one validator has not yet reached a specific transaction.
And hence on one place, you see one balance on other place, you see other balance. This happens
fairly often on Ethereum and Bitcoin, where transactions are very slow, slightly low probability
## [26:30]
of this happening on Solana. You know, you sent a transaction and that has reached one validator
and not reached the other validator. So mostly the answer is no, you will almost always see the same
answers, but you could in some cases see different balances. Can I sell this for which I have
airdropped on DevNet? I mean, what do you think? That's such a dumb question. Of course you can't,
right? I mean, no, but like, this should be an obvious answer, right? You can't sell airdropped.
Why would I take this class then? Like, shouldn't I, wouldn't I be airdropping myself still and
selling it? Of course the answer is no. Can two providers get, okay, I answered that. If there are
## [27:00]
no load balances, okay, I answered that. If there are no load balances in the middle, possibly of the
validator missing a transaction raises, is that why rate limiting is heavy? Generally, rate limiting is
heavy because RPCs are very expensive to run. So someone has created an RPC, they probably want
to sell it or Solana wants to give it for free, but not very heavily because, you know, they give it
for free very heavily, then all companies will use it to talk to the blockchain and they don't want
## [27:30]
that. They want, for testing purposes, we have created an RPC for you, but generally rent one
yourself or create one yourself, which is why they rate limit you. What happens internally when two
transactions touch the same account? That's a great question. Basically what happens is, I mean,
this is like a longer discussion and slightly off topic, but high level. Whenever a transactions are
put in a block, be it the leader or the other people that are validating the request, eventually
once the block is created, they basically run a for loop and try to run parallel requests as much
## [28:00]
as possible. If there are, it's a 32 core machine, it'll try to run 32 requests together, but it will
only run the transactions where there is no account overlap, specifically on writable accounts. I mean,
it's as simple as that, right? You want, you are supposed to do a thousand tasks because this
specific block has a thousand transactions. You'll try to order them in a way such that you can run
them parallelly without any concurrency issues. Dumb question. Why we need to airdrop in the first
place? Because very soon we might want to create a token on DevNet. We might want to mint some of those
## [28:30]
tokens to ourselves, just to test it. Let's say you and I are the, you know, confidants of Trump, and Trump
wants to launch a token now. So what will we do? We will first try launching the Trump token on DevNet,
make sure everything works. And then we will launch it on mainnet, right? To launch it on DevNet,
I need some soul as gas, which is why I will airdrop myself some soul. Anything you want to do on the
blockchain, you need some soul for it, right? To pay for it as gas fees. What do you mean by talk to
RPC? This right here, right? I am sending a request to the RPC, it is responding back. So I'm just
## [29:00]
talking to a remote procedural call or an RPC server. When I say talk to it, I basically mean sending a
request and receiving a response from them. The request could be to read something. The request
could be to submit a transaction on chain. What do you mean by consensus? We discussed this in the
first class, right? Consensus is all of the machines agreeing that this specific block is correct.
All those transactions have the right signatures and we can move on to creating the next block.
If more than 60% agree, then you say, you know, okay, most probably the transaction is confirmed. If
## [29:30]
more than 90% complete agree, then you say consensus is completed. Consensus generally means
that we agreed on something. That is what consensus means in Hindi. And what would it mean in blockchains?
All of them have agreed on a specific block. A lot of sidetrack questions, but I still answer them.
You know, we should focus on the class. How did Solana solve the electricity problem?
Everyone's not solving, it doesn't have proof of work, right? We're not solving the same puzzle
to be the block leader. We become the block leader based on the stake that we provide,
## [30:00]
which begs the question, what is the stake? Which is again, you know,
something we can discuss eventually, not right now. Not at all related to the class.
How can I buy Solana in India via INR and how to sell it and also tell about tax? I mean,
are not relevant questions, I think.
For what are we using Solana in terminal? Because we have not learned coding yet in the
web dev cohort, even though I'll show some real code as well, but that's primarily the reason
## [30:30]
that we have not learned in JavaScript. Which is why, you know, we want to interact with the
blockchain. We want to create a token on the blockchain without writing any code. So we just
want to be language agnostic, which is why we're using the terminal. With that, I will move to the
next slide. I think 86% before it should be close to 90% right now. What we're learning is the token
program. I can answer all the auxiliary questions after that. How is data stored in the web2 world,
which is something only people who have done the web2 world or, you know, have created CRUD
## [31:00]
applications have done the merge stack will understand. But in the web2 world,
you store data in SQL databases, no SQL databases, MongoDB, Postgres, MySQL.
Here's an example of how you would store token balances.
Today we want to launch a token on Solana. That's our goal for today. We work with, you know,
Donald Trump and Trump wants to launch a token just like he did back in January 2025.
So he comes to us. So what are we doing? We're trying to understand
how does Solana blockchain launch in Solana blockchain? So what we're trying to understand
## [31:30]
first is, if something similar was supposed to happen in the web2 world, how would it happen?
Or how does, you know, HDFC bank store how much INR I have? They probably have a database,
a MySQL database, a Postgres database, where they store userid1
Harkirath has a hundred rupees in his bank. Userid2Raman has 300 rupees, so on and so forth.
If there was a concept of, you know, tokens, custom tokens, which, you know, some websites have,
you might go to, you know, unacademy.com and they give you points here. You have received 50 points
## [32:00]
for completing this course. You have completed 100 points and you can use these points to eventually
pay for courses. That basically means they're creating their own currency, right? If any website has
a points program, if you pay on Zara, they give you 50 points. Then they're also storing your points
somewhere. This user ID has this much points. And eventually you can use these points to redeem
as, you know, whatever, buy a coffee or whatever. So that's how that data will probably be stored
in the web2 world on a normal SQL, no SQL database. And how does CRUD happen in the web2 world? If I open
## [32:30]
my terminal or if I open, you know, a mobile app of Zara, I will ask the backend of Zara,
api.zara.com, how much token do I have? I will pass it my cookie or my user ID, let's say,
and it will check in the database, yes, Harkirat has 1000 points. It will show that to me on one of
many UIs, could be a website, could be a mobile app or could be a terminal. You can also talk to
Zara.com, you know, through your terminal, just like we're talking to the Solana blockchain through
## [33:00]
my terminal. That's how CRUD or, you know, create, repeat, really create, read, update, delete, or,
you know, opening a website, that's what happens under the hood. Database is what persists your data.
Backend is what gives you access to the data or, you know, the code that runs that actually gets your
data from the database or fetches your data from the database returns it to you. That's how any website
works in the Web2 world. We need to understand how something similar happens in the Web3 world.
## [33:30]
This is where things get tricky, because we have to understand the data model on Solana, which is,
you know, a topic in itself and a very tough topic to digest, the data model on Solana. Solana stores
the data of the same app or the same program in various accounts. Zara stores, you know,
all users' points in a single very big table in a database. If you understand database is MySQL
## [34:00]
Postgres, you probably understand how points would be stored for a Zara app. As soon as you pay, you know,
at a Zara store, you get back 100 points. This number in my database will increase to 200.
So it's like a single database inside which a single table just may grow is my current points balance.
In Solana, if you're building something similar or any use case for that matter, not just,
you know, a points system or a currency or a token. Data is stored across multiple accounts. Every account
## [34:30]
has a public key. Just like this account of mine has a public key. We discussed there are data accounts,
accounts that have a public key.
Thank you.
## [35:00]
Have some lamp ports and also store some data.
## [35:30]
Aise hi accounts mein, my USDC balance is stored.
So 371.3007, this number is actually stored in a different account on the blockchain that
## [36:00]
says Harkeerath has this much USDC, Harkeerath has this much USDT.
Every custom token that you see over here is actually a new account on the blockchain for
me also, for you also.
For your Solana public, if you have some USDC, this USDC is actually another account on
the blockchain.
Specifically for tokens, these accounts are called associated token accounts.
For the USDC token, for Harkeerath, this is the associated token account.
## [36:30]
Here is Harkeerath's USDC balance stored.
Harkeerath's USDC balance is 371.
It is stored as a number in a separate account and not in one very big account.
It is not that all USDC balances are stored in one very big account.
Every user's USDC balance is stored in one account.
Another token's balance is stored in another account.
A third token's balance account is stored in another account.
## [37:00]
All of these accounts have public keys also.
This account's big public key is also.
And if I go to, you know, the Solana mainnet validator and ask, if I ask what is stored in
this specific public key, it will not return me null like it was for a few accounts, right?
It was, if I do one of these requests for mainnet like we were doing before, if I open this specific
## [37:30]
wallet of mine, right?
And if I do a request to mainnet beta or whatever, the Helios mainnet RPC that I have.
Oh God.
## [38:00]
What does it return?
It returns that no custom data is stored here.
The data field is empty.
But if I do the same request for my associated token account of USDC, it will of course return
me some data where it has 371 USDC.
If I send the same request for another account for my USDT, you can actually find that account
## [38:30]
It's not very difficult to find.
So if I on Solscan open my account, this account shows Harqirat has total $433, $3 worth of Solana
and, you know, $371 worth of USDC.
So if I, let's see where I can find my associated token account.
This public key that you see is my associated token account for my USDT balance.
## [39:00]
So whenever you are, you know, fetching or getting a new token from your friend or buying the Trump token, you are actually creating a new account where your balance is stored.
If I send the same request for this associated token account, which actually stores, you know, how much, whatever, USDC I have, you will see.
## [39:30]
You will see the data that it stores, you know, looks something like this.
The request that I sent, I sent encoding as JSON parsed.
So it is actually returning me the parsed data that I have, whatever, 58 USDC, the decimals is set to 6, which means this much USDC I have.
## [40:00]
And, you know, the UI amount to show is 58.87, but that's because I asked it the data in a parsed format.
What is actually stored is a bunch of bytes, as you would expect that there are many bytes stored here that you can, you know, get in base 58, base, whatever, 64, or, you know, just as bytes.
In the end, it's zeros and ones that are stored on the blockchain.
## [40:30]
And, you know, you can fetch them in base 64 encoding, you can fetch them in hex, you can fetch them in base 58, or you can fetch them, you know, in a parsed format.
Because it is a special account, an associated token account, Salana understands.
So it's actually able to parse all of this data and actually show it to me in a more cleaner format like this.
That the data stored in the account, it shows something like this.
For this specific Mint, basically this means USDC or USDT, for USDT, Harqirat has these many tokens.
## [41:00]
This data is stored in another account, specifically for tokens, these are called associated token accounts.
Every user, every token is a different account.
If you today, if you and I today are going to create a new token, the Trump token, we are testing it on DevNet.
So what we will do is, number one, we will create a first account on the blockchain,
## [41:30]
that all the details are present here.
We will create a first account, which will have a public key, which is also known as the Mint account, the bank account.
Mint means, you know, if you have a machine that can mint INR, that's called the INR Mint, which is, you know, whatever RBI has.
The machine RBI has to actually mint new INR.
Similarly, when we say USDC Mint or Trump coin Mint, that means, this means the very first account that you have to create to launch a new token.
## [42:00]
Launching a new token is nothing but creating a Mint account on the blockchain.
For USDC, the Mint account, if you saw, is this one right here.
For USDT, this is the Mint account.
So whoever created the USDT token, the first thing that it was, as soon as I opened this one, you know, Solscan, the UI changed to show that this is a USDT token.
This is its market cap.
## [42:30]
This is its current supply.
This is the, you know, whatever.
There are social channels, which is the Tether social channels.
This is the number of decimals it has, so on and so forth.
So this is the USDT Mint.
Whoever created USDT, which is the Tether guys, the first thing they did was, they created an account on chain, which is also known as the USDT Mint.
And as more and more people got access to USDT, every person that has USDT has an associated token account where their USDT balance is stored.
For me, if I have five wallets that have USDT, we have five such accounts just for me where my USDT balance is stored.
## [43:00]
And then there is, of course, one single Mint account for every token that is out there.
For every token, there is one Mint account and thousands of associated token accounts based on how many people actually hold that token.
Do we understand the concept, you know, not the concept, but what's also known as the data model on Solana?
This is just for tokens, but look at any smart contract.
Any smart contract would want to create thousands of accounts, user-specific, data-specific accounts, which will actually be present in which data are actually present.
## [43:30]
A very good question that comes is, Harkirat, if on a random account this is stored, how does Phantom know that it is opened here, then Harkirat's USDT will be present here.
How does Phantom know?
Harkirat's USDT is present on this public key, so that it can read it and show the UI amount.
Harkirat's USDT is present over here.
We'll understand this once we reach PDAs, how deterministic, you know, accounts are derived.
## [44:00]
PDAs, program-derived addresses.
There is a way to derive Harkirat's public key, where is the USDC?
We'll come to that very soon.
Before that, do we understand that data, how data is stored specifically for the token program?
Launching a token is putting a new account on the Solana blockchain.
For every user that holds your token, if there are N number of users that hold your token, there are N number of accounts that are stored on-chain.
## [44:30]
A good question to ask is, Harkirat, what if I send all of my USDC to my friend?
If I send all of my friends to my friend, does this account still remain?
The answer is yes.
The account still remains.
It has the amount set to zero, of course.
So you can always close this account and reclaim back some Solana.
If today I send all of my USDC to you, then I have zero USDC, which is equivalent to me not having such an associated token account.
## [45:00]
For every account that is stored on-chain, you have to pay some rent.
Do we remember this?
If this account stores 32 bytes, then I want to store, you know, 0.001 soul in it.
If you look at this associated token account that we saw, which was this one right here, it does have some Sol in it, right?
It has, you'll find the Lamports field here somewhere, slot Lamports, it has 0.0002 soul.
If the amount over here goes down to zero, if I sent all of my USDT to a friend, if I go to this UI and send all of this USDT to a friend, this amount becomes zero.
## [45:30]
Which means if I send this request, it's simply storing her gear has zero USDT, which is something I don't need.
I can always get rid of this account and reclaim back 0.0002 soul, which is like a very small amount, but some free Solana that I get back for closing that account.
I don't want to close that account right now.
Then I will get rid of my, you know, 50 USDC.
But I have these scam tokens, PooCoin.
## [46:00]
I have 33,000 PooCoin.
Thank you.
