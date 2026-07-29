# Week 2 - Wallets

## [00:00]
I am going to pause the chat for a moment.
We will start in two minutes.
Until then we read a little bit in the chat.
Anything interesting here.
I mean, someone asked, you know, gave me an experience background and said if they want
to interview with me, I really want to create, you know, a platform where, I mean, either
## [00:30]
I can interview someone or maybe my AI can, but ideally me only.
And you know, you put some price tag on it.
But I'm just curious to meet people and understand, are they doing things wrong or what the standard
is for someone who's two years or five years or 10 years into the industry, when you're
asking them, you know, some certain questions, I would actually like to do that.
And maybe it can just be, you know, based on experience, if someone has certain experience,
let's say, you know, someone has been working as a principal in a startup, I would love to,
you know, sit with them and understand, you know, what level of understanding do they
## [01:00]
have in solving, you know, questions from first principles, things like these.
Remind me, Mikey, to, you know, think about this.
There's no way to do this right now.
But I think it would be nice to figure something like this out.
All right.
Let me see if there are more things here.
assignment course and test file.
Mikey, can you, Mikey's not here.
Let me just message him.
One second.
## [01:30]
Let me message Mikey to post the tests for yesterday's class.
Mikey.
Okay.
He's here.
Never mind.
He will post the tests in Discord.
You can compare yourself to those tests.
8.33.
We begin.
Today's class is going to be.
Sorry.
I started the recording.
So I'll, oh, there's too many buttons open here.
What I was saying was, welcome to today's class, everyone.
Today, we're discussing about private keys.
## [02:00]
And where do you store your private keys, specifically in Solana?
Maybe a little bit, you know, probably every blockchain.
But here are the high-level topics to discuss today.
There'll be very little coding because the unfortunate assumption is, you know, around,
I think, around the 20-30% of the people right now haven't coded at all before.
Based on, you know, the feedback in the web development classes.
So if you've not coded at all, it'll be a little hard for you to, you know, basically
## [02:30]
write any code or specifically, you know, code that we have to write to create this assignment.
So I've left this as an assignment for people who already know how to code.
But I'm hoping until next week, we should be able to, you know, write some more code.
Understand, maybe I'll give you, you know, a very basic high level of TypeScript before
we can start to write code in this, you know, Web3 cohort.
Today, there's some code I'll share, but primarily assume there's very little coding and very high
jargons to discuss.
## [03:00]
There are some bonus sections that I've added.
If we reach there early, then we might also learn about mixers, stable coins and bridges,
which are a little more different than private keys.
But other than that, we just have to understand how the Web3 application model is different
from the Web2 application model.
I repeat, in the Web2 world, we have many applications like Notion is one, Zoom is one, Facebook is
one, Instagram is one, TikTok is one.
Similarly, in the Web3 world, we have something called dApps or decentralized apps.
## [03:30]
They're primarily websites only like Jupyter, Radium, Drift, Pump.fun, Magic Eden, Tensor.
How are they different in, you know, how they store data?
How are they different as an application developer?
What is the difference in writing code when you're writing code as a Web2 engineer compared
to a Web3 engineer?
And what is the difference in interacting with that application when it comes to interacting
with something like Notion, paying $20 a month for something like Notion compared to,
## [04:00]
you know, paying in a Web3 application?
What are the differences that come up?
That's the high level.
So basically, a good overview-ish or, you know, basically jargon that you need to know
before we start to write some code.
I would love to see how many of you understand everything that's mentioned over here.
And then maybe, you know, you understand these as well.
How many of us already know some of this and, you know, most or all of this?
Can you give me a yes or a no?
Have you already read about, you know, hierarchical deterministic wallets?
## [04:30]
Do you understand what a ledger is?
Do you know what RPCs are, multi-sigs?
Okay, 80% say no, 20% say yes.
So that's beautiful.
I was thinking this class might be a little too beginner, but then it shouldn't be.
And I think the first slide and the bonus learnings are the only difficult bits here.
Everything else from first principles, you should be able to understand in less than an hour
and a half.
So it should be a simple, you know, not too long of a class.
And then we can do questions AMA after that.
With that, we'll kick things off.
## [05:00]
With the title, the title of today's video being, where do I keep my private keys?
Let's say you are an extremely rich Bitcoin person or, you know, back in 2012, you were
a Bitcoin OG or check that.
Let's say today you get a job in which someone is paying you a thousand dollars a month, but
they're paying you in stable coins.
They're saying, I will pay you in crypto or you go to a separate country and you want
## [05:30]
to buy something using your crypto or you get a grant from super team or the Solana Foundation
in which they're paying you a thousand dollars, two thousand dollars, five thousand dollars.
How do you accept that payment from them?
What are private keys?
You understood a little bit in the last class, public, private key pair, public key cryptography.
But in the real world, for you and I as humans, how do we actually, you know, create, store
private keys and how do the rich create, store private keys?
## [06:00]
How do applications, treasuries, you know, companies who take funding in crypto, how and
where do they store their private keys?
That's a high level of today's class.
With that, we'll kick things off with the first jargon for the day, HD wallets or hierarchical
deterministic wallets.
This concept did not exist when Bitcoin came into the picture back in 2009.
When Bitcoin came, there was no concept of HD wallets.
It came up in a few years after that through one of the Bitcoin improvement proposals.
## [06:30]
Someone asked in the last class, how does the Ethereum blockchain become better over time?
How and who decides, kya cheese ad hogi, kya cheese ad nahi hogi, what will get added,
what will not get added?
And if you remember in the last class, I said there are improvement proposals in Bitcoin,
Ethereum, Solana.
Anyone can propose a change and then based on the voting, the change is done or not.
Similarly, there was a Bitcoin improvement proposal, BIP32, that provided the solution to a very big problem.
## [07:00]
The problem was, it's very hard to create and transact in crypto.
Your parents probably, you know, the only way they know to buy crypto is using a centralized
exchange like Binance, maybe CoinDCX, but they've never really held real crypto or private
keys in their hand.
That is what we're trying to discuss today.
What's the very first solution to this?
And what are the better solutions, you know, if you have more and more funds, solutions like
## [07:30]
Ledger's or Multisig's, but before that, what's the simplest solution if you're getting
a thousand dollar grant from the Solana Foundation?
The answer is, you create or you use one of these wallets that you might have seen.
Phantom, some of you might have heard of.
Backpack, you might have heard of.
MetaMask, SoulFlare are all wallets that make it slightly easier for you and I to hold
crypto.
Now, holding INR, you need an HDFC bank.
You need to go to the bank.
You need to KYC.
They will hopefully give you an account.
## [08:00]
You need to be over 18 years of age, so on and so forth.
You do not need to be a terrorist or, you know, in corruption.
That's the whole point of, you know, doing your KYC.
Crypto, no limitations.
A two-year-old can hold crypto if they want, as long as they're storing their privacy.
So what is the first thing that we discussed in the last class?
The first thing, or you know, not the first thing, but an important thing we discussed
in the last class was, that the blockchain network is, you know, a network that looks something
like this.
There are a lot of machines all around the world.
## [08:30]
You know, ignore, but other than that, there are a lot of miners or machines all around
the world and a user can interact with it.
All that the user needs is a public private key pair or a public key, which could be, you
know, a 32 byte, 64 byte public key.
Usually it's 32 bytes.
And a private key, same thing, could be 32 byte bytes, could be 34 bytes based on the
algorithm that you're using.
## [09:00]
And that is all that they need to be able to interact with the blockchain, send someone
Bitcoin, receive someone, Bitcoin from someone.
To receive Bitcoin from someone, they just need the public key.
They need to share it with them.
The other party can send them Bitcoin.
To dispense Bitcoin from their account, to send someone else Bitcoin, they need their private
key.
That is all that you need.
So the simplest solution is, if you have a five-year-old today and you want to give them
crypto, you ask them to create a public private key pair.
Unko batao ke public private key pair banaate.
How can you create one?
You remember the various algorithms that we discussed?
## [09:30]
ED25519, EDDSA, EDCSA, EDDSA, EDCSA, EDDSA, ED one more.
There are many algorithms that you can use to generate a public private key pair.
The simplest one that was used in the pre-Bitcoin era as well was an algorithm called RSA.
And the command that you can run on your machine, and this will probably work on most of your
machines would be SSH keygen is one command that lets you create a ED25519 public private key pair.
## [10:00]
It asks you that where you can store the public private key pair.
You can give it a path.
For example, /users/sarkirath/.ssh/ this thing.
This is where you can create a public private key pair, share that public key with your brother-in-law
or whoever is paying you the money, they will send you the money.
You now hold crypto.
As long as you are the only one who has access to this file, you are the only one who holds
that crypto.
But what if your laptop dies?
What if you did this?
Okay, let me just press enter here.
## [10:30]
It says "Ban gai".
It says "Sarkirath, your private key was created over here".
Let me try to see my private key.
I can show it as well.
I am still a little anxious to show it, so I will not.
But there is a public key that I can definitely show.
This is my public key that was created.
A public key was created for me that I can share with my friend.
Now the way that public key is shown over here.
The encoding that is used to decode it is not what Solana uses, but it's basically a bunch
## [11:00]
of bytes.
You can encode it in Hex, Base58, Base64 if you remember these encodings from the last class.
Effectively, it's 32 bytes.
You can view them as literal bytes as in numbers or zeros and ones if you want.
You can view them in Hex, you can view them in other encoding algorithms.
This is my public key I can share with someone.
As long as this private key is with me, my funds are safe and I can send those funds to someone
## [11:30]
else to buy ice cream from the street and so on and so forth.
What is the problem in this?
As I said, if my laptop crashes today, this private key unfortunately is only in my laptop and my
private key is gone.
If the private key is gone, no one cares whose account that is.
Those funds are there forever.
No one can pull the funds out from there if the private key is lost.
Losing your private key is a very big challenge in crypto.
## [12:00]
You might have seen videos where someone says, I found a pen drive which has my private key
from 2012 in Bitcoin and they have 100 Bitcoin in there, they're a billionaire suddenly.
That's generally sort of how ad hoc people would store their private keys.
Why did you forget the private key in the pen drive?
Or it's in a phone, that phone doesn't work.
There's a person on YouTube who just does this for a living.
He finds Bitcoin OG people who don't have a phone.
He somehow goes to the hardware, unlocks their phone to get this private key for them.
## [12:30]
And you know, sometimes they have 5 Bitcoin, sometimes they have 50 Bitcoin.
And you know, he takes a cut, something like that.
The problem is really hard to store, really hard to remember.
You can't really remember this in your brain.
It's really hard to remember this in your brain.
What a lot of, you know, criminals would do is,
I will take all my funds in crypto and then go to jail.
10 years after when I come out of jail, my private key say, I will still be very rich.
But the problem is, it's really hard for a criminal to remember this.
This is just the public key.
## [13:00]
Private key will look very similar.
It will be 32 bytes, which most humans, unfortunately, can't remember.
So is there an easier way for you and I to create private keys such that we can sort of maybe remember it?
This is rememberable.
You can write it on a piece of paper and then it's fine.
But is there something more convenient, which was the problem that existed with Bitcoin?
And BIP32, Bitcoin Improvement Proposal 32 provided a solution to this problem in 2012.
What was the problem?
## [13:30]
You have to maintain, store multiple public private key pairs if you want to have multiple wallets.
You might have 100 wallets, 20 wallets, 30 wallets, you know, that you don't want to connect with each other.
One you want to use for business, the other one you want to use for personal.
The third one you want to make public so, you know, people can send it and it's, you know, whatever.
It's doxxed and people can, you know, relate that public key to your human identity.
So you might have multiple wallets.
And the problem is maintaining public private key pairs, hundreds of them is really hard.
The solution is BIP32, what did it say?
## [14:00]
It was proposed by someone to simplify the recovery process of crypto wallets.
The recovery process of crypto wallets.
If your private key is lost, if your laptop died, how can you recover your crypto wallet?
Which technically simply means recovering your public private key pair.
You might ask Sarkirat, I ran a command, it created public private key pair, run it again.
It will not create the same public private key pair the second time.
It will always generate a random public private key pair.
It's your responsibility to remember that public private key pair.
## [14:30]
BIP32 introduced a hierarchical tree-like structure for wallets that allowed you to manage multiple accounts
much more easily than it was previously possible.
If you had 100 wallets, you had 100 public private key pairs, you'd probably store them in a pen drive.
But what did BIP32 introduced?
It introduced an easier way.
For you to remember just one thing.
"Ek chiz yaad karlo" and then if you remember that one thing,
all public private key pairs of 100 wallets, 1000 wallets, 20,000 wallets,
can somehow be derived from that one very simply rememberable thing.
## [15:00]
"Ek asi chiz yaad karlo" as a criminal.
As long as you remember that simple thing for 20 years,
when you come out of prison, you have hundreds, thousands of wallets,
all derived from that one simple thing.
It's essentially a standardised way to derive public private key pairs from a master seed.
"Ek master secret ko yaad karlo"
Say you can derive hundreds and thousands of wallets.
## [15:30]
"Auraa, yus mein kaafi kuch tha.
Something is up with this. Oh, there you go.
High level, BIP32, a proposal that reduced HD wallets that make it easy to do this.
What are HD wallets? We will come to very soon.
Let's skip slide number two. Let's go to slide number three.
## [16:00]
Back in 2012, someone created a proposal made it easy to store public private key pairs.
By remembering a single thing, a single seed, what is that single thing called?
It's called mnemonics. Mnemonics are a very common term.
You might have in your Jai preparation days created mnemonics for the periodic table.
Andha khata hai, whatever, you know. If there is a row of periodic table, you have to remember.
You create a sentence out of it. That's, you know, those are called mnemonics generally,
or the mnemonics that you might know until now.
## [16:30]
Very similarly, a mnemonics phrase, or what's also called as a seed phrase,
is a human readable string of words used to generate a cryptographic seed.
A bunch of human readable words, maanlo. 30 human readable words. 30 is too much.
12, 12 human readable words. You can create a sentence out of 12 words.
Harkirat is my name, playing is my game, one, two. That's a very rememberable phrase.
## [17:00]
If I can remember this phrase in my head, then whatever 120, 30 wallets I have,
I can derive from that single phrase. You might think it's very unsafe.
QQR, just 10 words of a sentence, that is very easily guessable, but is it?
If you and I, today, think of 10 words ka ik sentence,
very low probability we'll land at the same sentence.
If I ask you today, okay, create a 10 word sentence, and I will also write a 10 word sentence.
Is there any probability if both of us write the same sentence? If you have never talked before,
## [17:30]
with random people on the internet. Of course not. There's very low probability.
Amongst the dictionary of thousands of words,
you and I derive not at the same word, but at the same sentence of 10 words.
Probability sehi calculate karlo, ki you and I, if there is a dictionary of a thousand words,
and if you want you and I, both to
land at the same one word, what's the probability? One by one thousand. But if you want you and I to both land at the same two words,
## [18:00]
then the probability is that the first word is the same word, the second word is the same word. So that's
this to the power of two. And then if it's 10 words, the probability becomes, you know,
minusculey low, ki you and I will land at the same two words. If you land, if you convert that to 20 words,
that the probability goes, you know, next to zero.
BIP-39
BIP-32 introduced the concept of HD wallets. We'll come to what those are.
BIP-39
Bitcoin Improvement Proposal 39
## [18:30]
defines how you can create these mnemonic phrases and how can you convert them into a single seed
through which you can have hundreds of wallets. I repeat, BIP-32
ne ek phele concept nikaala.
Bitcoin Improvement Proposal 32 introduced this concept of HD wallets.
What are HD wallets? We'll introduce very soon.
They were trying to solve the private key problem very hard to maintain private keys.
What it is, we will see very soon. BIP-39 introduced a list of
## [19:00]
words, which was in the dictionary. You and I decided a dictionary of a thousand words
and then let's try to land at, you know, 10 random words in a sequence, a sentence.
The probability will be really low. BIP-39 introduced this. BIP-39 said,
BIP-39 introduced a very nice concept of HD wallets.
Mota-mota, what are HD wallets?
Okay, if you have one seed phrase that you can remember, if you have one very long seed phrase,
## [19:30]
512 bytes, let's say. 512 bytes is a lot of bytes. 2 to the power 512 are the total possibilities of,
you know, variations that exist. Very low probability if you and I have to guess, you know,
512 bytes, we land at the same number. BIP-32 said, you can derive multiple wallets,
multiple public private key pairs. That is what BIP-32 said. BIP-39 said, there is still a small
problem with BIP-32, which is, I still have to remember this one seed, not seed phrase, one seed.
## [20:00]
This is a big list of bytes I need to remember. Sure, it solves a lot of problems after that. If
I want to create 1000 public private key pairs from it, I will derive it. When I say derive,
I simply mean, if you have this, you have this also, you have this also. You can get the first
private key of your first wallet from this. You can get the second private key of your second wallet
from this, so on and so forth. BIP-39 said,
## [20:30]
let's put another layer of human readable words on top of this. Let's put another layer of human readable
words on top of this. Let's create a dictionary of 1000 words, 2000 words, 3000 words. Like, you know,
very common words like purple, glass,
words, city, so on and so forth. It will be the standard dictionary from which you have to pick 12
## [21:00]
words. Pick any random 12 words from this dictionary. And then from these 12 words, you can generate a seed
phrase. Sorry, from this seed phrase or what is also called as a mnemonic. From this mnemonic,
you can generate a seed. This is called a seed. This is called seed phrase. This is called seed. From the
## [21:30]
seed, you can generate as many public private key pairs as you want. What is the benefit? A prisoner can
remember 12 words or it is at least easier for them to remember 12 words compared to remembering this
before they go to prison. For you and I, it's easier for us to write 12 words on a piece of paper
and put them somewhere than remembering a very big seed phrase and, you know, writing that on a piece of
## [22:00]
paper to store it somewhere. Why do I write it on a piece of paper? Because, you know, piece of paper
can probably stay for many years versus laptop probably might, you know, get corrupted in two years,
three years might die. Hence, I will write it on a piece of paper. This, easy to write. This, hard to
write. That is what BIP39 introduced. The concept of mnemonics here is a list that introduced as well. And
this list is the list that is used today across all blockchains, across all wallets. This specific
## [22:30]
standard is followed by all wallets and all blockchains today, even though it was introduced
for Bitcoin initially. But any blockchain you go to today, it will create a seed phrase for you. Any
wallet you create today, if you today create a new phantom wallet or a new soulflare wallet or a new
backpack wallet, it will generate 12 words from you from this list. So this is the dictionary that is
currently adopted across all blockchains. Let's try you and I creating a new wallet. Let's try to see what
## [23:00]
is this process of, you know, creating these 12 words from which we can derive multiple wallets. The
process looks something like this. Number one, install any wallet on your Chrome browser. Why is a wallet an
extension? What does it mean to install a wallet? Why is no wallet, not a website? My website
bitcoinwallet.com. Why are wallets extensions is something we will answer here. But before that,
## [23:30]
we need to just to see this in action. Let's install our very, very first wallet. You might have seen me
open phantom from time to time, you might have seen, you know, some dollars in there, some soul in there,
some USDC in there. What did I do to create this wallet? Let's try it for you as well. I have a
wallet that has $145. You can create one either like this, which is a, you know, more complicated way
## [24:00]
of running it in a terminal. But for most normies, what will they do? They will install a wallet. For
example, if I go to backpack.app, or if you go to phantom.app, these are one of many businesses whose
job is to, you know, allow users to create public private key pairs. But you know, show them in a
more, you know, readable fashion. You can see your balances, you can swap from one salon, one asset to
another. You can see the list of transactions that have happened that you've done. For example, I
## [24:30]
swapped something for something a few days ago, you see it over here, so on and so forth.
How can I install this wallet? Just click on Google Chrome over here, click on add to Chrome, even I
don't have backpack today. So when I click on add extension, the steps that I go through is going
to be the same as the steps that you go through. I clicked on add extension. It says backpack has been
added to Chrome if I click on it. What is the first thing it says? It says welcome to backpack.
## [25:00]
Create a new wallet. Are you and I creating a new wallet today? Is my cousin who's two years old,
is he creating a new wallet today? Yes. So what will he do? He will go to backpack, install,
click on create a new wallet, select the blockchains he wants to support. Today we only want to support
Solana. So I'll click on Solana. I'll click on setup wallet. It will ask me to create a password. Now,
this is where things get interesting. We said, there is no concept of username, password in blockchains.
Blockchains only has the concept of private keys. So what is this password it is asking me? It is a local
## [25:30]
password. It is if my laptop is open and someone opens my wallet, he first needs to put a local
password over here. This is not a password that exists on the blockchain or is ever checked on the
blockchain. This password exists only inside this extension locally. So that if a friend of mine
comes and my laptop is open, he can't simply have access to my funds. He will have to put a local
password first. That's the point of this thing over here. It says you're all good. It hid a lot of
## [26:00]
things from me. It created a wallet for me. And if I now click on backpack, notice it shows me a new
wallet. It says you have a new wallet that has been created. This is the public key of my wallet.
This wallet's private key I can find by going to, clicking here, clicking on settings, clicking on
wallets, clicking on private key, putting my password one more time. And then you and I can see the
## [26:30]
private key of this wallet. Harkiyat, why is the private key text like this? Again, both public and
private keys are basically a bunch of bytes. You can view those bytes in various encodings. The common
encoding that Solana uses is base 58, which is why you see it like this in a bunch of texts. You can
also see it as, you know, a bunch of bytes, a bunch of bits, zeros and ones, however you want to see it.
In the end, it's a bunch of bits or a bunch of bytes. But this is more human readable for you and I,
## [27:00]
which is why it is usually encoded using base 58. What is base 58? We discussed in the last class.
This is my private key, this is my public key. Where is the seed phrase? Where is the seed phrase process?
It's toh created a public-private key pair for me. If I today am a criminal, give someone drugs, they send
crypto over here and I go to prison, my laptop dies. After 10 years, I wouldn't remember this private key. Where is the
seed phrase? Now most wallets create a seed phrase for you, but you can see it later. For example,
## [27:30]
here, what does it say? Secure your wallet, back up your recovery phrase to avoid losing access to your
funds. Most wallets hide the process. End user ko batate hi nahi hai ki yaar ye seed phrase bhi ack hai,
it's ko samhal lo. They give you a small warning eventually. What does it say? Back it up now.
Write it down on a piece of paper, verify every word and store it somewhere. Save. If you don't, then you
## [28:00]
do not store it using screenshots, photos or digital notes. Why? Screenshots you will upload on, you know,
some random, let's say cloud, and then some engineer in that cloud will be able to get access to your
seed phrase. Ye jo seed phrase hai, which for me is this. Bench, primary,
undo, glue, bomb, apart, real, draft, stomach, dilemma, angry life. Not very easy to remember,
but not too hard to remember. If I really spend my time, I can actually memorize this in my brain,
or if I want, I can write it on a piece of paper, or I can write the first four on one piece of paper,
## [28:30]
bury it somewhere, the next four on some piece of paper, bury it somewhere. Even though that's not
the best approach, but let's say you do that. Somehow, if you go to prison today, you can recover
your wallet from here. Not just one wallet. Is seed phrase say, I can create this wallet one,
or if I want, I can add a new Solana wallet. Create a new wallet. Now I have two wallets. One for my shady
stuff, one for my, you know, personal stuff. I can create a third wallet. Every wallet has its own
## [29:00]
public key. Every wallet has its own private key. Seed phrase sabka same hai. All of them have the same
seed phrase. All of them are derived from the same seed phrase. It's a seed phrase say, I was able to
drive multiple wallets. If I remember that, everything else is simple. Here is a video where some cops found
a random person's car in which not a 12-word seed phrase, but a 24-word seed phrase was written.
These are the two sort of, you know, commonly used phrase lengths. Either 12-word or 24-word. 24-word
## [29:30]
is a little more secure, but 12-word seed phrase in itself is also very secure. You can guess that
based on probability. If the number of words that we select is 2, then the probability is 1/1000 to the
power 2. But if we select 24, it becomes, you know, much more lower probability for you and I
to, you know, arrive at a collision and for you and I to randomly generate seed phrases and arrive at
the same one. Hence, is Bandegi 24 hai? Here is a video you can look at where the police finds a car
## [30:00]
and, you know, find a seed phrase in it. I'm sure they were not able to pull any funds from it.
But whoever has access to this seed phrase can, you know, pull the crypto out for that specific
user. So you see the phrase is how 50, 60, 70, probably 80, 90% of people generate public
private keys. This seed phrase. Look at any word over here. Let's look at any word over here.
Bench, primary, undo. All of these words exist in this
## [30:30]
dictionary. Bench is over here. Primary is over here. Undo is also over here. All wallets today
used this as a standard. Why? Because if you want to move from one wallet to another, now let's say
backpack is a bad wallet. I don't want to use it. I can create a new, I can install a new wallet like
phantom or soulflare. I can simply import this seed phrase over there and I will see all three of these
## [31:00]
wallets over there. The wallets or your accounts are not wallet specific. As long as I have my public
private key pair for wallet three, I can import wallet three anywhere else. If I have it in my machine,
I can send transactions from my machine. If I have my seed phrase, then I can import all three of them
in phantom, in soulflare, wherever I want. That is the concept of mnemonics. Hopefully that was clear.
What does a mnemonic let you do? High level, the structure looks something like this. You remember
## [31:30]
mnemonics, 12 words or 24 words from the mnemonics. There is a very long seed that is created, which is,
you know, basically a bunch of bytes that you can view as B64, B58, whatever you want. And from this,
you can derive seed of a wallet one. Seed, when you say the number seed, it just means, you know,
a random number. But in this case, it's not really random. From here to here, you've created a
seemingly random number, but it's actually derived from this. So, you know, has some meaning or, you know,
can be derived from this to this. So, it's not really random, but it's technically called a seed.
## [32:00]
And from the seed, through something called derivation paths, I repeat, through something called
derivation paths, we'll see what these are very soon, you can get the seed of wallet number one,
from which you can get wallet one's public private key pair, get the seed of wallet number two,
you can get wallet two's public private key pair, so on and so forth. How this actually happens in a
wallet, we will see very soon through code. But before that, we understand high level,
you remember a mnemonic, mnemonic is seed banna, seed says sare wallets generate hoke.
## [32:30]
What is a seed? We understand the mnemonic. What is a seed? Seed is a 64 byte or a 512 bit binary value
derived from the mnemonic. Mnemonics are what you back up in a human friendly fashion,
what you write on a piece of paper. Seed is what actually derives,
what is actually used to derive all of your keys. Toh mnemonic se directly keys nahi manti hai.
Mnemonics se there is a seed that gets spit out. Mnemonic is just a way to, you know,
make it more human readable. Here is a code base that you can see. This is backpacker code base.
## [33:00]
Actually, let's go to a different code above. This one right here.
Thodi there pelle what happened? Backpack, as you saw, created a bunch of words for me from that very
long dictionary, these words. Where did that creation happen? Where was that code? It was over
here. There is a function called generate random, which uses a function called generate mnemonic,
## [33:30]
which comes from the BIP39 library. So someone has created a library called BIP39, which exposes
functions like generate mnemonic and validate mnemonic. Even backpack, a company that, you know,
500,000 people have now downloaded the extension, uses this library to generate mnemonic. It either
passes 120 or 256 bits as the input, which basically means is it a 12 word seed phrase or is it a 24 word
## [34:00]
seed phrase? It passes that to this function, which returns, you know, a string with spaces. So, you know,
undo, space, detail, space, harkirat, whatever the words are. And then you split those to create an
array. And you set that in a state variable here in react. But high level, you get the idea. This
is the reason why the BIP39 list, this list right here, is the list of words from which the backpack
seed phrase is created because the code itself uses this specific function. In fact, every wallet uses the
## [34:30]
same set of mnemonics. Code number two exists over here. This is the code. If you look at it,
which calls a function called mnemonic to seed sync, which means synchronously convert
this mnemonic to this seed. This is what it stores in a class called Solana HD keyring. Solana
is hierarchical derivable keyring. This seed is what is used to generate wallet number one,
## [35:00]
wallet number two, wallet number three, so on and so forth. This is how you can try to, you know,
dive deeper into this code base. I have done this, you know, in a few classes as well from the last
code. I can share more videos from there if you want. But if you notice, there is a package called
secure background, which contains all the private key management logic. And this is where, you know,
for Solana, the logic exists over here. For Ethereum or EVM, generally, logic exists over here. For ledger,
what ledger is, we'll come to very soon, logic is over here. And now I think backpack might also support
preview or username, password based private keys, which is probably what's stored over here. All right.
## [35:30]
Now comes the question of what is a derivation path. Now, mota mota derivation path should be
obvious. You take this seed phrase and add zero to it. The thing that comes out is the public
private key pair of the zeroth wallet. You take this seed phrase, add one to the end.
Not exactly that. Of course, there is some algorithm in which you stitch this and this
together, you pass both of these to a function, and the function spits out the public private
key pair of the second wallet. It technically spits out a seed, which is a very long random number,
## [36:00]
from which you can deterministically derive a public private key pair.
Question is, what does this look like? Ideally, zero, one, two, three, four, you know,
it should be the zeroth seed is created using the zeroth path. The one or the first seed is
creating use the first path. But it's a little more complicated if you look at it. It looks something
like this. M slash a number slash another number slash one. M slash a number slash another number
## [36:30]
slash zero, so on and so forth. So the derivation path is not as easy as
as to derive various keys from the master seed. It's a little more complicated but all of these numbers
of course have some meaning. Derivation paths specify a systematic way to derive various keys from the
master seed. It provides a systematic way to do it.
They allow users to recreate the same set of addresses, public keys and private keys from the seed across
## [37:00]
different wallets ensuring interportability and consistency. If you go from one wallet to another
with the same seed phrase, you should see the same set of public private key pairs because all wallets
should use these paths that look like this to derive private key number one, private key number two from
the seed phrase. The derivation path typically is expressed like this. M slash, M stands for master
## [37:30]
or the root of the ht node or just a text that remains constant throughout. Slash purpose, a constant
that defines the purpose of this wallet. If you're using BIP and what BIP44 is, but if we want to create
HD wallets, which is what we want to do in this case, it will be 44 which basically means for all wallets
it remains 44, this specific number. There might be other purposes that I'm totally unaware of. What
does one mean over here? What does two mean over here? You can Google. 44 is what you'll always see
because most of these wallets will have the logic to derive, you know, public private key pairs. For
## [38:00]
that, it will always start with M slash 44. Question is, what does this talk come?
The third thing is, what blockchain do you want to derive the seed for? The seed of Ethereum should ideally be
different from the one on Solana. The seed that is being used to create the first wallet of
Solana should be different than, you know, creating the first wallet of Ethereum.
From a single seed phrase, I can create multiple blockchains. For example, I can also add Ethereum over here and I can create a new wallet. Now I have three Solana wallets and one Ethereum wallet. For the Solana wallet, the derivation path was M slash 44 slash 60 slash 0. For the Ethereum wallet,
## [38:30]
the first wallet, the derivation path was M slash 44 slash 5, sorry, for Solana it's 501, for Ethereum it is 60. For Ethereum, the derivation path is M slash 44 slash 60 slash 0, M slash 44 slash 60 slash 1. For Solana, it's M slash 44 slash 501 slash 0 slash 1 slash 2, so on and so forth.
## [39:00]
This sort of tells you that Solana was very late in the game. Bitcoin was the very first derivation path that was supported. The very first coin type or blockchain that was supported. And over time, more and more blockchains came. Everyone registered themselves. You know, I am number 3, I am number 4, I am number 5. Ethereum was like, I am number 60. And then Solana was like, I am number 501.
## [39:30]
Then comes the account index, wallet 1, wallet 2, wallet 3, and these 4 are the important ones, at least in Solana and Ethereum. These 4 are all you need to create wallet number 1, wallet number 2, wallet number 3.
To derive wallet 1, public private key pair. For Ethereum, it will look like this. The derivation path for Solana, it will look like M445010, M44501, so on and so forth.
## [40:00]
There are two more things here, which are at least one thing, this thing over here is only specific to Bitcoin. So, it's not used at all in Ethereum and Solana or other blockchains.
Because Bitcoin has this concept of UTXOs, if you remember from the last class. So, this is not relevant to Solana.
And this is, up until this point is all that you need for, you know, Ethereum, Solana, EVM chains.
In fact, if you look at the code base of Backpack, you will see the derivation path options.
## [40:30]
This is pretty old now. Now, they probably used the most standardized derivation path.
Initially, you could select, are you importing from Ledger? Then it looks like this.
Solana initially had a, you know, path, a derivation path that looks like this.
Now, this is the, probably the one that, that is currently being used.
So, the derivation path that was used to derive my very first wallet here was M44501, 0, 0.
The derivation path to derive my second wallet here that was used was M44501, 1, 0, so on and so forth.
## [41:00]
That is how all of these wallets are being derived from me.
The seed phrase, St. Nikola, seed, where did that happen? We saw that a while back in the code base. It happened over.
This generated the mnemonic.
This converted the mnemonic to the seed.
These are the derivation paths that are used to derive the actual public-private key pairs.
## [41:30]
And I think there should be another code base that actually shows, derive Solana key pair.
Given this seed, what is the seed?
This thing right here.
And a derivation path, that is, this thing right here.
How do you derive this public-private key pair for Solana?
It is done by calling this function.
If you look at this function, it checks, does the derivation path start with 501?
And if it does, this is a weird derivation path that was used in the very first wallet that existed in Solana,
## [42:00]
which was a solid wallet, which was the foundation made, I think.
And if not, then, you know, this is the function that they use.
Derive path, derivation path, and seed 2 hex.
And where does derive path come from?
Let's see.
It comes from this ED25519 HD key library.
You want to see this code a little more digested?
This code, somewhere here, should do the same thing.
## [42:30]
This code you can use to generate a mnemonic.
I am hoping this is easy to read.
Import generate mnemonic from BIP32.
You can call this function.
You can pass, if you pass no arguments to it, it will generate a 12-word number.
If you pass 256, it will generate a 12-word number.
If you pass 512, it will generate a 24-word mnemonic.
And there should be another code base somewhere here.
Even though I don't see it.
But let me add it and also show you, because I was practicing that before the class.
## [43:00]
Let's look at this code base.
This code base has a few libraries.
Tweet salt or tweet NACL is the first library.
BIP39, we already know, has the second library.
This exports generate mnemonic to generate a mnemonic.
Mnemonic to seed to generate a seed.
## [43:30]
Derive path, the same one that Backpack was using.
That comes from ED25519HT key.
And then add swana slash wikthi.js, which is the standard library you use in Solana to, you know, create public-private key pairs, do transactions with them, so on and so forth.
The code isn't very long.
The first line of code will generate a random mnemonic.
The second line of code would convert this mnemonic into a seed.
And then there is a for loop that derives the same public-private key pairs that Backpack does.
So if I take the mnemonic from Backpack, and if I paste it over here, the public-private key pairs that I will see derived over here, what does this code do?
## [44:00]
It takes the path, it calls derived seed equal to the derived path function from this library, the same thing that Backpack was doing.
It generates the secret from this derived seed.
From the derived seed, you generate the public-private key pair.
And that secret you can pass to this key pair object or key pair class that comes in at swana slash wikthi.js to finally get access to this, in which there is this function called public key that you can convert to base 58 to actually, you know, see the human readable form of the public key.
## [44:30]
The same thing that you see over here.
The 8fm9 is what will get printed.
If you run this code as well, for a random mnemonic, if I paste my Backpack mnemonic here, I will see my Backpack public-private keys over here.
If I run this, notice, it generates 4 public keys for me.
I only print the public keys right now and not the private keys.
## [45:00]
The assignment for today is also this.
A web-based wallet like this.
Where someone can come, select Solana, I mean, assume Solana is the only blockchain, click on generate wallet to generate a random seed phrase, or they can paste their seed phrase over here.
So what was my seed phrase in Backpack?
My seed phrase was this.
## [45:30]
If I copy this, if I paste it over here, click on add wallet.
The first wallet public key over here, in this wallet, in this web-based wallet, is the same as the first wallet public key over here.
8fm9, 8fm9.
The first wallet private key, if I try to export it by going to settings, wallets, first account.
And then private key, jo private key here, is the same private key that appears over here.
## [46:00]
If I add another wallet, the second wallet's public key is the same as the public key that appears here for the second wallet.
So do you understand the assignment for today?
92wt.
These are different, which tells you the derivation path used by Backpack, is different from the derivation path used by this guy over here.
If you go to his code base, whatever derivation path he has used, is different from the derivation path that Backpack uses.
Where there is a 0 extra, a prefix suffix is missing.
## [46:30]
In this guy's code base, which is why for the same seed phrase, there are different public keys that come.
So you can go to this code, you know, and try to find where exactly the derivation path exists.
Let me try to search it.
And, you know, follow the code.
This is something that you should probably create.
After this class, if you know how to code already, if you don't, then it will be a little hard.
All right.
That should end the difficult part for today.
Let's see how many of us understood the concept of mnemonics, public-private key pairs.
## [47:00]
And seed phrases and derivation paths and how can you use, you know, seed phrases to derive multiple public-private key pairs.
And, you know, what benefit do they provide?
Not enough people understood this.
80%.
So small pause over here while we answer some questions in Q&A.
I'm going to open the Q&A and try to answer some questions.
I'm sure you have a lot of them.
Let me try to see what's up here.
If I create an account, public-private key pair on Solana slash Ethereum network from these Bip32 seed phrases, direct public key or only for Bitcoin, it will work for, of course, every blockchain.
## [47:30]
That's exactly what we saw when we were here.
The derivation path, this third thing over here is different for every blockchain.
For Ethereum, all wallets should use 60 for Solana.
All wallets should use 501 for Bitcoin.
All wallets should use 1.
Now, a lot of wallets don't know this.
For example, Ledger Live, if you can open an app, you put your seed phrase, it is not able to import your public keys correctly.
## [48:00]
If you open this guy's website, you saw only the first wallet it imported was correct.
The second wallet was incorrect.
So this is where, you know, you have to see what derivation path used.
It's nothing scary.
You can still derive your public-private key pairs, but one wallet might use one derivation path.
Other wallet might use another derivation path.
And hence, sometimes if you export from one wallet import to the other one, you don't see all of your public-private key pairs.
Slides link.
## [48:30]
I thought I had added them, but I think I did not.
So let me paste it in chat.
This is the link to the slides.
Question unrelated to the class.
Why 12 words?
You know, that's enough entropy.
That's enough randomness.
It could also be, you know, 6 words, but maybe the current computers will take 10 years to derive, you know, 6 words.
Like all 6 word combinations that exist.
## [49:00]
But 12 words with that number becomes so huge.
It will take you 2,000 years or 20,000 years or 200,000 years to actually, you know, find all set of combinations.
That is why, you know, that number was sort of chosen.
That's, you know, that's the high level of why you might want to choose, you know, 12 over 20 over 30 over 40.
There is some more math to this, you know, the level of entropy that comes from 12 words basically means the final set of, you know, seed phrase that is created can be X number of bytes.
For 24 words, for 24 words, it can be Y number of bytes.
## [49:30]
So, you know, from, if you do the math on, you know, whatever, there are, let's say, 3,000 words in the BIP32, this thing, wherever that was.
Let's say there are 3,000 words that you can choose from and there are 12 that you do choose.
Then, you know, whatever, 3,000 permutation or combination, which are one of the two that is.
Combination 12 might be a number that, you know, is able to fit 212 or 256 bytes.
If you remember, the code base said, if you want the seed phrase to be as big as, let me show you one second, I know that's a lot of code that I'm throwing at you, but you just have to focus on one line.
## [50:00]
What did it say?
If you want to generate a 128 bit number or, you know, bit output, then use 12 words.
If you want to generate a 256 bit output, then use 24 words.
And hence, the number 12 comes from, you know, final seed phrase said, do you want it to be 128 bits or do you want it to be 256 bits?
If you want it to be 256 bits, then you need a lot more permutations and combinations compared to if you want it to be 128 bits.
## [50:30]
What is the necessity or significance of creating multiple wallets inside the same blockchain?
I mean, there are a lot of necessities and, you know, I don't worry about the biggest is splitting funds.
For example, I have a total of, I mean, realistically, 35 or 36 wallets through which I have, you know, split my funds.
Why?
Sometimes you're interacting with a scary, you know, website.
For example, last month I paid my Digital Ocean bill using crypto.
They now allow it.
But they were somehow taking access to my complete crypto wallet.
## [51:00]
You can do that in Ethereum.
You can, you know, give someone access to all of your USDC and you can just hope that they don't do the wrong thing.
Hence, I moved, you know, if I had to pay $300, I moved $300 to another wallet.
And then I gave that wallet access to Digital Ocean.
If you're ever interacting with some malicious looking website, what you do is you move funds from your main wallet to a sub-wallet and you interact using that sub-wallet, you know, with that app.
That's, you know, one of many reasons you will have multiple, you know, wallets.
Most people, you know, have a certain amount of crypto or above a certain amount of crypto have multiple wallets.
## [51:30]
What is the derivation path changes in the future by all the wallets?
Then my wallet can be lost, right?
The thing is, it's not really lost.
Why?
Backpacker codebase up until sub-commit exists where it supported yours.
You have the ability to code.
You can always write that code that we were showing over here.
You can always write this code yourself to generate the public-private key pair.
Then you can import your public-private key pair in phantom.
Also, they will never do it.
If there is a standard that's going on since 2012, very low probability they change that.
## [52:00]
But even if they do, it's just code that you can write yourself.
You can write your own phantom, your own backpack, in which you use your derivation path that works.
If they do change it, mostly they won't.
There's a standard, everyone will follow it.
If all of them move together for some reason, I don't know.
But mostly that, that only, you know, never happens.
It's a very hypothetical scenario.
Is there any place where my private key are stored that there must be somewhere our inputs get authenticated?
Great question.
You say, blockchain is my private key stored?
## [52:30]
Because when I'm signing a transaction, it is checking, was this transaction signed by me?
Go back to the last class.
This isn't Web2 systems where, you know, in Web2, yes, your passwords are hashed and somehow stored somewhere in a database and compared over there.
But in the last class, what did we discuss?
Public, private, sorry, public key cryptography.
What did we discuss?
Asymmetric, not exactly encryption, but, you know, cryptography.
Which said, you can sign a transaction using your private key and other people can verify that transaction using your public key.
## [53:00]
So, whenever you're sending a transaction to the blockchain, you can send your public key along and the blockchain can check that, yes, just using your public key, they can check that, yes, this transaction was actually signed by Harkeerat using their private key.
So, Harkeerat owns their private key.
Your private key isn't stored on the blockchain anywhere.
Whenever you send a transaction, you sign using your private key and the validator can just use your public key to validate that, yes, this transaction actually Harkeerat has signed.
## [53:30]
Let's look at more questions before we proceed.
Why do two people have the same seed phrase?
Again, this is a very common question that last class came to mind.
It can't happen.
There's a very low probability that you and I randomly open phantom and we see the same seed phrase.
If that is the case, then yes, we own a communal wallet and one of us should just pull all the funds out.
It's like both of us have access to all the funds, but you can't really do that without looking at someone's seed phrase or, you know, stealing it from a friend.
There is a minuscule next to zero probability that you generate a random seed phrase and other person's random seed phrase is the same.
## [54:00]
Just do some math and you'll figure it out.
How can we trust wallet extensions?
Can they store your seed phrase?
What if someone stole your seed phrase?
That means they can get access to all your coins from your wallet.
I'll answer both the questions independently.
Question one is answer is no.
We'll dive deeper into this in some slide seven or slide eight.
Can you really trust wallet extensions?
The answer is no.
If they're open source, maybe, but it's not necessary that backpacks are open source codebase.
That same codebase exists over here.
## [54:30]
They might publish something else over here, right?
So you can't necessarily trust wallets, even if they're open source, which is where some other solutions come in that we're going to discuss.
Eventually, if someone sees your seed phrase, yes, all of your crypto is gone.
As in you both have access to it.
And now one of you should just pull it out.
What if we import backpacks from phantom?
Does seed change?
No, the seed phrase that I used here, if I copy that seed phrase, if I copy that seed phrase, if I go to phantom and if I say I want to add a new import using recovery phase.
## [55:00]
And if I paste the seed phrase here in phantom, if I click on import wallet, it will say I found a wallet.
The wallet that I had in backpack, I can now import in phantom.
Now my phantom also has that wallet number one.
## [55:30]
I can give it a name.
And now if I open this, you will see the same wallet, 8FM9, I have both in backpack, 8FM9 and phantom.
So both of them basically use the same derivation path.
I have a doubt.
Phantom wallet and backpack wallet show different private, public private keywords, the same ethereum phrase.
Now how it happens?
Does it use different mnemonic algorithms or different encoding of these wallets?
## [56:00]
I understand this because, I'm sorry.
Then how to recover money from another wallet if I have crypto in the first wallet?
That shouldn't be the case unless they have, they can totally have different derivation paths.
And in that case, if you derive a wallet from here in MetaMask or in phantom, you will not see the other wallet here.
That is exactly why backpack meh le, it used to show you something like this.
## [56:30]
Which one of these derivation paths do you want to use?
And you had to click on a specific derivation path.
I want to use the Ledger live derivation path because this is how Ledger's desktop application, they derive accounts.
So a lot of times you can be given this choice that these are the four popular derivation paths that you can use and you can click on the button.
But right now, almost everyone, all wallets have defaulted to a specific derivation path, which is what everyone uses.
You said, your question was, I have a doubt in phantom and backpack wallets show different private and public keys for Ethereum.
## [57:00]
If they do that, if public and private both are different, what does that tell you?
The derivation path that phantom uses for Ethereum is different from the one backpack uses for Ethereum.
What is good, what is bad?
I don't know.
You should probably use what MetaMask uses for Ethereum.
MetaMask is the older Ethereum wallet.
Whatever it uses is what you should use because most probably users will be importing their MetaMask wallet to backpack, to phantom.
One of them is not doing that.
## [57:30]
That is wrong or bad for them.
Alright, let's look at some more questions before we proceed to the next concept.
I'll also do a poll.
What is a seed exactly?
Seed is a more generic term.
It means a random number.
That's what a seed means.
It means a random number.
Seed means a random long-looking string.
In computer science, that's what a seed is.
Here, a seed phrase is a 12-word text.
Very simple to understand.
Seed phrase is what happens.
## [58:00]
Seed is basically either 128 or 256 bits or 512 bits that get derived from this.
When I say derived, I mean that if you have 12 words used, certain 12 words, they will always spit out the same set of bits.
That seemingly random-looking set of bits is called a seed.
Because it is a random thing.
But in actuality, it is derived from this.
## [58:30]
So, it's not really random.
This is a bunch of random words through which a seed, a seemingly random, very long bunch of bytes are created.
You can view those bytes as in base 58, in base 64.
But these bytes are called seed.
This is what BIP32 introduced.
Bitcoin Improvement Proposal 32 said,
that from a seed from 512 bits of a seed, you can derive wallet 1, wallet 2, wallet 3, wallet 4, wallet 5 using derivation paths.
## [59:00]
BIP39 said, from a bunch of numbers, you can derive a seed.
And seeds, you have a wallet.
Bunch of questions that are unrelated here, but I can try to answer them.
When I'm going to code?
Not today.
Probably in like 2 weeks or so.
What will you build?
You should look at the code, you know, syllabus.
And where can I use the private keys I generated?
I'm not understanding.
What are they actually trying to learn?
Oh.
One of the projects we're going to build is a web-based wallet that this guy created.
## [59:30]
This guy is from cohort 2.
This was the first project he built.
It was so good.
He was referred immediately to company number 1.
From company number 1, he did company number 2.
Now he's, you know, working in 2, 3.
He's doing really well.
Makes, you know, good money.
Was in college back then.
So, why are we learning this?
Because this is like a good project to generally showcase.
Maybe not as good today, but 2 years ago in the last quarter, it was a great project to showcase.
He had decent UI.
You could tell that he's made a wallet.
Now, why is this called a wallet?
## [60:00]
Technically, it doesn't have a lot of functionality of a wallet.
This is a very popular app.
Phantom makes, you know, a lot of money every month using swap fees.
What are we trying to understand?
How does Phantom actually create a seed phrase?
How does Phantom let users add more and more accounts using that seed phrase?
That is what we're trying to understand.
We're trying to understand the very first concept of, you know, whatever, any blockchain, which is how public-private keys are managed on blockchains, which is very different from the Web2 world where we use account number and password in HDFC, right?
## [60:30]
That's what we're trying to understand.
Can seed phase be a backpack?
So the answer is, you know, yes and no.
You don't really know.
Most wallets say that they all stay local, but, you know, you never know.
And I come to a good example here.
A lot of you are asking this, so I can tell you.
These wallet extensions, can Phantom read my private key?
That is the question.
Can backpack read my seed phase?
Yes and no.
You can't really trust a wallet extension completely.
It is totally possible that they might be logging it to the backend.
They might be storing it in a database.
## [61:00]
For example, there was a wallet called Slope back in 2022, which was logging users' private keys, seed phrases, mnemonics in Sentry, which is a monitoring application.
Here is a blog post by Sentry in which they explained what happened.
Sentry was not a mistake, but it was a mistake for developers.
The developers of the Slope wallet had a bug, intentional or unintentional, God knows, that was logging the user's private keys.
So, user used to open the Slope wallet, put some funds in it, but their private key was somewhere else.
## [61:30]
Or more technically, their seed phrase was logged in Sentry.
And one random day, a lot of Solana wallets began to become empty.
By the end, I think people lost $5 million or something like that.
And that was, you know, some guy who had access to Sentry and started to pull everyone's funds out.
Very random.
People were saying, don't interact with any wallet.
I don't know if you were active on Twitter back then, but I was.
And, you know, that's what I was doing.
I was not touching any wallets.
And then eventually, people realized, whoever was using the Slope wallet got hacked.
So, yes, Fantom can access your private key if they want to.
Most of them, at least, you know, publicly say they don't.
## [62:00]
And most probably they don't.
All right.
That's a beautiful question.
What is the significance of a tick in a derivation path?
I don't know the exact answer, actually.
You should Google it and let me know as well.
But I'm sure there's a good reason for, you know, why there's a tick in front of the number.
It's for hardened and non-hardened wallets.
What does that mean?
I have no idea.
I will have to Google, read, and then I can tell you as well.
What is change in derivation path?
Please explain again.
## [62:30]
Change has no significance in Ethereum or Solana.
Change.
So, what happens in Bitcoin, if you remember from the last classes, it, whenever you send someone funds, whenever you send someone funds, what really happens is if you have one BTC, you end up sending 0.1 BTC to your friend.
And 0.9 BTC becomes a UTXO or an unspent transaction output.
Unspent transaction output.
If you have one BTC, you send someone 0.1.
## [63:00]
You send the other to another address.
That is what change over here means.
Only specific to Bitcoin.
Is this a normal user-looking address or is this a UTXO address?
Jaha pe, you know, unspent transaction jaati hai.
That is what 0 or 1 means.
No significance to Ethereum or Solana because they don't have the concept of UTXOs to track user balances.
I explain the derivation path one more time.
The derivation path is a string that looks like this.
## [63:30]
Aap ke paas phantom mein ek seed phrase hai.
In backpack, you have a seed phrase which is a bunch of numbers.
Sorry, a bunch of text.
This is my seed phrase.
My mnemonic.
From this mnemonic, backpack internally has created a seed.
We saw the code of it.
Kahan pe hua tha.
From this seed, it generates wallet 1, wallet 2, wallet 3, all of their public keys and private keys through various derivation paths.
We saw exactly where the derivation paths existed in the code base.
## [64:00]
The derivation paths look something like this.
M slash 44 slash a bunch of numbers.
The numbers ka significance if we have to understand.
This 60 number over here means.
Kansi blockchain ke le mana rahe ho.
If it is Ethereum, you will select 60.
If it is Bitcoin, you will select 0 or 1, whatever that was.
For Solana, it is 501.
This is the account index.
Are you making the 0th wallet?
Are you getting the 1st wallet, the 2nd wallet, the 3rd wallet?
So on and so forth.
That is what these numbers after that.
That is the significance of individual numbers over here.
## [64:30]
There are more numbers that are not relevant to Solana or Ethereum, which is the change.
And account address indexes, if you have 3-4 addresses in one account, there is another index that you can create.
If you want to create, you know, I don't know.
Something like
A wallet 1, which has wallet 1A, 1B, 1C, 1D.
That's what address index is for.
But most wallets, the standard one that Phantom uses and Backpack uses for Solana,
## [65:00]
just use the M purpose coin type account.
And change is always hardcoded to 0 if hardcoded.
If it is hardcoded, it is hardcoded to 0 or you don't have to add it.
M purpose coin type account is all that these wallets sort of use.
More questions?
If I try to recover a wallet using a random detector, will I be able to get to a wallet that might belong to someone else?
Again, probability is very low, but yes.
Probability is, itana low ki if you generate a for loop that does this all day long,
## [65:30]
then it will take you 20,000 years to probably get the very first address.
This means someone already has, you know, some funds.
If someone has your seed phrase, they have access to everything.
The usage of BIP32 was, BIP32 simply solved, from one seed phrase you can create multiple public private key pairs.
From one seed, sorry, not seed phrase.
BIP32 said, from one seed you can create multiple public private key pairs so that you only have to remember that one seed.
## [66:00]
BIP39 said, from 12 words you can generate a seed, which BIP32 already says, from that one seed you can generate multiple wallets.
That's the significance of BIP32 and BIP39.
Oh boy.
If we delete our backpack wallet, then all the transactions will be gone.
What do you think?
I have, you know, this wallet over here in phantom.
You saw a while back it had, you know, $146, whatever.
Or this one, for example, has, you know, $6.
Do you think if I delete my phantom, will that money go away?
## [66:30]
No.
It exists on the blockchain somewhere else.
All that this contains is my public private key pair.
Zara zara ye ho ga my public private key pair gets lost.
But the blockchain still will always and forever contain
kya harkirat ke paas ji 5 USDC thay and harkirat had 0.014.
So it will always remain there forever.
If I lose, I will lose my private key.
But other than that, you know, nothing else.
The blockchain wouldn't be affected by me deleting anything or deleting a local wallet.
## [67:00]
If you close the HDFC Bank application, your account doesn't get deleted from HDFC Bank, right?
Similar.
All right.
I'll do a poll and then if you guys want, I will answer more questions.
There are a few more questions that are coming, but I would.
Okay, I'll answer two more questions and I'll do a poll.
How do you access my account like you showed in the project for your assignment?
What are the libraries that are available?
## [67:30]
How to have access to my accounts like you showed in the project?
So for this project that you see over here, what do you want to do?
You want to generate a bunch of words like this.
You don't need any library for it.
You have an array of words over here.
Create an array of these words.
Generate six random words from it or 12 random words for it, sorry.
And that's what you show over here.
So you don't really need any library for this.
If you want, you can use the BIP39 library.
## [68:00]
Use this function.
It will generate the mnemonic for you.
Mnemonic to seed sync, you can write yourself.
But ideally, you would want to use a library like this.
That will convert the mnemonic to a seed.
I mean, basically, this is all the libraries that you need to generate what this guy has created.
There are some extra things in the assignment for which you will need other libraries.
If you go to the assignment, there are a bunch of extra things here.
If you leave the bonus part for this, basically, this code is enough.
If you know React, then just add this code on top.
And that's enough for you to, you know, create what the project has.
## [68:30]
All right.
I will do a poll now.
Can I proceed to the next section?
Yes or no?
If you select yes, then we'll move on to the next section.
If you select no, I'll answer a few more questions.
Can we proceed to the next section, which is what are dApps?
How do you create dApps?
Can we move to the next question?
The next section?
All right.
No.
I cannot proceed to the next section.
We're still at 80% yes.
So I will answer a few more questions.
I mean, good, curious questions to ask.
I will answer them before we proceed.
What is the next set of questions?
Tell me.
Can we generate my own words other than choosing from the BIP-30N library?
## [69:00]
The answer is no.
As you saw in Backpack, it uses, you know, it has a code that looks, that uses this function.
Mnemonic to seed sync.
If you put your own mnemonic over here, this function would throw an error up.
And hence, unfortunately, you can't do that.
If you're using this specific library, BIP-39, then no.
If you want to create your own standard, you can do whatever you want.
You can choose the randomest number of, you know, set of words that you want, your own name.
But unfortunately, if you want to use the BIP-39 standard, which is the one that is adopted everywhere, you can't use your own 12 set of words.
## [69:30]
Can we generate our own?
Okay, answer that.
Where do I store the key pair in the application if I am creating one?
Local storage, right?
Browser has this concept of local storage where you can store the key pair.
Like the wallet, and if a person creates a key pair, do I store the client's local storage?
Yeah, something like local storage, right?
And that's the answer right there.
What do you think this guy is doing?
If you refresh, you know, it's still here.
So the answer was simply to, if you know what local storage is, right click, click on application, check the local storage for this.
## [70:00]
And you'll probably see, you know, wallets over here, their public keys and their private keys.
The derivation path that was used, the private key, the public keys.
So everything, you know, hopefully should have been very obvious if you just open the website, sir.
So you should spend some time, but clicking some buttons.
Will Solana be the next Bitcoin?
Oh boy, I will not answer that question.
Will, okay, answer that.
I created a wallet using MetaMask.
Take the private key and I use the private key to import another browser, another wallet, you mean.
## [70:30]
Can I see the seed phrase from the second browser?
Beautiful question.
What's that, right?
What if I create a private key from one of these wallets, not a seed phrase.
Create a seed phrase from the seed phrase, I created a private key.
If I take this private key, now in wallets, you can also import just the private key of one wallet.
For example, I can just go to the third wallet.
I can go to settings.
I can go to wallets.
## [71:00]
Select the third wallet.
Open the private key.
Just the third wallet, I can copy its private key from here.
Sirif third wallet key, private key.
And I can import it independently in Phantom.
Plus, I don't want to import using recovery phase.
I want to import using private key.
If I paste the private key here, it is able to import the same wallet over here.
The answer is, of course, no.
## [71:30]
The private key, you can't go from here back to here.
You can go from top to bottom.
You can't go from bottom to top.
If you have one private key, you can't derive the original mnemonic from it.
If you have a mnemonic, you can derive, you know, one, two hundred thousand private keys from it.
I still can't understand the functionality of change.
Oh, this statement.
The good thing is, you don't need to unless you want to do Bitcoin development.
But I think the longer answer here is, you first read about what UTXOs are and how balances are tracked in Bitcoin.
## [72:00]
One common interview question is, how does Solana, Ethereum and Bitcoin store user's balance?
Where does it store?
In their validator.
If you read about that and what are UTXOs, you'll probably have a little more sense of what change means over here and what are the two addresses that are created when you send someone Bitcoin.
When you send someone 0.1 Bitcoin, there's actually two sort of places you send your Bitcoin.
0.1 Bitcoin to them, 0.9 Bitcoin to a different UTXO.
## [72:30]
This represents, is this a user address or is this a UTXO address?
What are test nets and dev nets?
We will have to understand that when we reach the RPCs section.
So we'll understand that soon enough.
Correct me if I'm wrong, but does each wallet have their own separate seed to create private and public key, which is being derived from one master seed?
You can say that.
You can say that.
Master seed plus some text with 0 at the end creates seed number 1, from which the public-private key pair comes.
## [73:00]
Wallet 2 has a seed that gets derived from here, from which the public-private...
It's not like every public-private key pair has a seed.
It's more like this seed from the public-private key is derived.
It's not like there is some...
You know, XYZ public-private key on the blockchain and, you know,
It's more like there are infinitely available, you know,
infinitely or whatever, 2 to the power 512, whatever, you know, that byte limit is.
32 bytes ka public key hota, 32 bytes ka private key hota.
There are 2 to the power 32 possibly available public keys.
## [73:30]
Amongst that very big set, I was able to derive one using this seed.
How does Backpack know how many indexes are attached to a seed phrase?
Meaning, how many wallets a person might have.
This is what we have in our question.
How does Backpack know, do I have 100 wallets or one wallet?
When you saw I imported from Backpack to Phantom, did you see it only imported one of mine?
There is a very long process that runs when you import a seed phrase where all the public keys are derived and then your balance is checked from the blockchain and whatever is the last index which there is balance, all those wallets you see on that import screen.
## [74:00]
So, there is some extra logic that you write when you are creating a wallet, if someone imports a seed phrase, you start, you know, a process that checks the top 100 public-private key pairs, you know, this path with 0 at the end, this path with 1 at the end, you hit the blockchain, you check, is there any balance in this person ever used this wallet?
## [74:30]
If that is the case, you show them that, if not, then you don't show them that specific public key.
Let's assume Satoshi Nakamura tries to log back into his wallet or account.
Who will authenticate him there?
For Satoshi, you, me, anyone else, Trump, Obama, the process is the same.
Satoshi has a private key, which is nothing but 32 bytes, let's say, I don't know what that number is for Bitcoin, but for Solana, that's 32 bytes.
He has them, probably written them on a piece of paper.
## [75:00]
He doesn't have a mnemonic because mnemonics were a lot later in BIP32, BIP39.
When he started blockchains, there was no concept of, when he started Bitcoin, when the first block came, there was no concept of, you know, seed phrases.
And hence, that probably was a piece of paper.
On a piece of paper, he has a bunch of bytes.
He can import those bytes if he wants to phantom backpack a Bitcoin wallet.
And, you know, if he wants, pull whatever funds he wants.
No one needs to authenticate him.
I don't know if it's like one person's authentication process.
## [75:30]
Anyone on the blockchain today, if they want to move their funds, burn their funds, send their funds to North Korea, they have to just sign a transaction using their private key.
Satoshi, hopefully, has those funds, you know, in a wallet, which his private key he has and hopefully is alive.
We don't know if he is.
How do you make sure waltz are not storing a private key?
Is there a way for this?
There is no way, which is where other approaches come, which is either using a ledger or using a multisig.
We will come to these very soon after we go through this last round of Q&A.
## [76:00]
If you use fingerprint details plus the private key to generate a simpler seed phrase, would that require both seed phrase plus the given fingerprint to recover?
You can say that, but this is a whole different discussion of how, you know, MPCs work or how privy works or, you know, how you can create or how multisigs work.
How you can create various, you know, recovery mechanisms of SMS ho gaya, Gmail ho gaya, plus phone number ho gaya, plus fingerprint ho gaya, plus facial scan ho gaya.
## [76:30]
And, you know, if the user has three out of those five available, then he gets access to the private key.
Whole different discussion of how that is done.
But yes, people do try it.
Although fingerprint is a little weird.
Fingerprints are easy to store and then later verify.
There is no single signature that comes out of my fingerprint.
There is some proximity that if I store my private key on my finger on my Mac, if I come back, it's not like it's always 100% match.
It might be 99% match.
But unfortunately, in these seed phrases, you need the exact set of bytes.
## [77:00]
So fingerprint or, you know, tongue print or eye, probably not.
But, you know, login with Google is one very deterministic thing.
Did he login with Google or not?
Does he have OTP or not?
There are ways to, you know, generate public-private key pairs from them.
But there are a little more centralized.
We can discuss them and we understand things like how Privy works under the hood.
How do we make sure that...
Okay, I'm sorry.
## [77:30]
What is 44?
44 will always remain 44 for all blockchain HD purposes.
For all the purposes that we need that number for, it is going to remain 44.
But this derivation path can probably be used for other use cases also and not just HD wallets, which is where it might change.
For us, it will always remain 44 and, you know, won't change.
In backpack, all your wallets are derived from a unique seed phrase, correct?
Not that you have added the wallet in Phantom.
Now that you have added the wallet in Phantom, does Phantom has two seed phrases for one old wallet?
## [78:00]
Yes, it does have two seed phrases.
That logic is very complicated to write if you're ever writing, you know, a wallet from scratch.
But yes, now Phantom sort of remembers two of my seed phrases.
If I say it probably just remembers the original one and it just took all my public-private key pairs and threw it in one shot over here and doesn't remember the second seed phrase.
Most probably just remembers the first one.
If I create a wallet using MetaMask, take the private key and I use the private key to import it to another browser, can I still see the seed phrase?
## [78:30]
Okay, I answered that one.
You can't see the seed phrase.
You can't go from bottom to up.
Given a public-private key pair, you can't get the seed phrase from it.
Given a seed phrase, you can get a public-private key pair from it.
And who made this derivation like this?
Is there a company?
No.
It's a Bitcoin improvement proposal that was introduced many years ago that you can read.
There was a Bitcoin improvement proposal that someone submitted on GitHub or wherever where he explained the implementation of what he's trying to do.
## [79:00]
Motivation.
Pneumonic quotes or sentences are superior for human interaction compared to raw, binary, or hexadecimal representation of wallet seeds.
What are you saying?
Wallet seed is very difficult to remember a wallet seed.
Let's create a more human-readable thing.
So, this guy, some guy proposed this.
A lot of Bitcoin people approved this.
And hence, this became a standard eventually.
## [79:30]
Did you get the idea?
The word list, you know, the derivation paths might have been introduced later.
Yeah, I don't see any mention of a derivation path here.
From mnemonic to seed, I think here, a user might decide to break the mnemonic with a passphrase.
That is fine.
To create a binary seed using the mnemonic, we use this function with a mnemonic sentence.
Used as a password and a string, mnemonic plus passphrase as a salt.
There was no mention of a mnemonic in BIP39 at some point.
## [80:00]
Sorry, of a derivation path in BIP39.
Eventually, when people realize there are going to be multiple blockchains and, you know, everyone will need their public-private case derived from the same seed is when, you know, someone might have proposed derivation paths.
You know, that became a standard eventually everywhere.
Okay, I answered that.
Let's look at more questions.
If both keys are mathematically located and can't the private key be derived from the public key?
## [80:30]
No, you always have one-way functions, right?
What is a hash?
A hash is you go from a number or, you know, a text to a hash.
You can't reverse it.
You can always write mathematical functions that are one-way that cannot be reversed.
Common example of this is MD5, SHA2, and, you know, same over here.
Given this, it doesn't have enough bytes or information to derive this.
This is 512 bytes.
This is 32 bytes.
So, of course, you know, you can't go from here to here.
This doesn't have enough information.
This doesn't retain enough information about the seed.
## [81:00]
If wallet is storing private key, then it must be definitely storing somewhere, like a database or something.
If yes, then if database gets hacked, then private key will get lost.
Does that mean it's not secure?
Yes and no.
Wallets store this in your local machine.
At least that's what they propose or that's what they advertise.
If you look at the code base of, you know, backpack or any other wallet, you will see they are storing your public private key here
and not in a MySQL database somewhere.
And hence, that shouldn't happen.
## [81:30]
But if they are, then yes, you know, they can actually hack or whatever.
Take your funds.
If someone has access to your seed phase, similar to the example that I showed,
why and how are they still not able to access their funds from the wallets?
No, I'm pretty sure it's, you know, this money is gone.
Either as soon as the hacker realized that it is in a car and the police has, you know, taken the car,
they immediately pulled the funds out.
If not them, then the police might have immediately, you know, imported this to Phantom or whatever
and pulled the funds out, whatever.
You get the idea.
Now it's a public video.
## [82:00]
Someone has, try these words if you can read them.
And, you know, you'll see there's no funds left anywhere because everyone pulled them out.
How do I do the assignment?
I'm trying to learn yes.
You can't.
That's why it's for people who can already code.
All right.
I think that's enough.
I will do one last poll.
I think either way I will proceed.
There's a lot to cover and we only have, you know, half an hour left.
You spend a decent bunch only on one slide.
So how are we doing, folks?
Can we proceed?
Yes or no?
Can we proceed?
Yes or no?
If you're at 85, I'll go.
We're at 95.
That's beautiful.
## [82:30]
Great.
We proceed to the next section.
We've understood the most difficult part of today.
Let's get into something completely different from what we were learning today, which is
Ethereum and its innovation.
The concept of smart contracts.
Nothing to do with private key, wallets, seed phrases.
We're learning something new and fresh.
Ethereum and its innovations.
What did we learn in the last class?
Bitcoin.
Bitcoin was the first decentralized currency, inflation hedge, digital gold.
But it only did one thing and did it really well.
## [83:00]
What did Bitcoin do?
Multiple people can bring up miners.
You can transfer each other Bitcoin in a decentralized way.
This will be verified.
There is the concept of public and private keys.
There is proof of work to ensure.
There is no hack that can happen unless 51% of the compute is owned by a single person for
which, you know, the probability is very low.
But Bitcoin had one limitation.
It has many limitations.
It's slow.
It uses a bunch of energy, so on and so forth.
## [83:30]
But one is, it only solves for one use case, which is one coin, which is Bitcoin that you
can transfer amongst each other.
It does not support use cases like buying stocks on chain, which is, you know, one very
new use case that is coming.
You can, a hacker from North Korea can buy US stocks like Nvidia on chain.
He doesn't have to do a KYC with, you know, Robinhood.
He can just buy it on chain.
Stable coins.
USDC, USDT exists today.
Bitcoin, there is no concept of stable coins.
People have tried variations, but generally there is no stable coin that you can hold on
## [84:00]
the Bitcoin blockchain.
What does it mean to hold a stable coin on a blockchain?
It basically means, again, you're from North Korea or, you know, a hacker, a criminal,
whatever, and you have access to a stable coin.
For example, in this wallet, I have, for a picker and a wallet, I have, let's say, 54 USDT
in it, which is a stable coin, which basically means, iski value hamesha 54 hai.
I can always convert this to $54 in my bank whenever I want.
So, this is a stable coin I'm holding on chain and not in a bank right now.
## [84:30]
If I want, I can send it to someone, he will give me $54 cash, or I can send it somewhere
and, you know, I'll get $54 in my bank.
How that happens is a whole different discussions on stable coins, which we'll get to later.
But yes, our use cases, it did not solve.
Custom tokens, if Bitcoin was the only blockchain that existed, and Trump wanted to release a
new coin, he would have to fork Bitcoin, start 100 miners himself, or, you know, ask people
## [85:00]
to start new set of miners for the Trump coin, and, you know, would have been a very tedious
process to start a new blockchain, to introduce a new Trump coin, versus, it becomes, it became
very easy for him, he did it in one click on Solana.
Why?
Through the innovation that came from Ethereum, from 2011 to 2014, a bunch of use case specific
blockchains emerged.
For example, someone created a stable coin blockchain, someone created a lending blockchain,
but then came Ethereum.
Ethereum said, Bitcoin is basically a straight, decentralized state transition function, which
## [85:30]
basically means it tracks your balances, one after the other, one after the other, so on
and so forth.
It does not do anything else.
For the Ethereum proposed, the intent, this is the Ethereum white paper, this is from the
Ethereum white paper, what does it say?
The intent of Ethereum is to create an alternate protocol for building decentralized applications,
agar apko decentralized applications banani hai, these are applications, buying stocks on
## [86:00]
chain, stable coins, custom tokens, lending and borrowing.
The intent of Ethereum is to create a new protocol for building decentralized applications and
providing different set of trade-offs that we believe will be useful for large case of
decentralized applications, with particular emphasis on situations where rapid development
time is needed.
Trump coin, rapid development time.
Ad socha, kald he had to release it.
So, you need to very quickly launch the Trump coin tomorrow.
It's very hard for you to start a new blockchain that does that.
## [86:30]
Hence, this specific thing was foreseen by the founder of Ethereum back in the day.
Trump ko kal ko coin nikaal na ho ga baat muskir ho jayegi.
Tho already say, he deduced the concept of smart contracts.
Where rapid development time is needed, security for a small and rarely used applications.
Trump coin, no one uses today.
But, if you want Trump coin to be secure, and if it was its own blockchain, you would
still need 2000 validators today.
If the number of validators dropped to 2, then someone could hack the, you know, the
## [87:00]
Trump coin blockchain.
So, it's very hard to bootstrap a new blockchain.
And hence, most use cases should be solved on existing blockchains that are very secure,
that are very decentralized.
Ethereum now is very decentralized.
20,000, whatever, 2,000, 3,000, 5,000 validators running.
Solana, 800, 900 validators running.
Bitcoin, 3,000, 4,000 validators running.
Very low probability ko yusko haktar zhaayga po.
Ethereum does this by building what is essentially the ultimate abstraction foundation layer.
## [87:30]
A blockchain with a built-in Turing complete programming language.
A blockchain with a built-in Turing complete new language.
So, jab Ethereum aya tha, it also introduced a new language.
It introduced a virtual machine for it that can understand that language.
Allowing anyone to write smart contracts and decentralized applications where they can create
their own arbitrary rules for ownership, transactions, formats, and so forth.
A lot of text over here.
But what the text says is, Ethereum ki pitch was, it wasn't it is going to be faster, it wasn't it's going to lose less electricity.
## [88:00]
The pitch was, I am going to introduce this concept of smart contracts.
Along with Ethereum nodes storing your Ethereum balance.
Ethereum node meh aapka Ethereum balance to ho ga hii.
It will also store smart contracts.
What are smart contracts?
Smart contracts are executable code that is stored on chain and can execute on chain.
It is code, joh bhi bitcoin miner machines pe chala jata hai.
## [88:30]
In this case, Ethereum mining machines pe chala jata hai.
You and I can write code just like we write our uber application, our portfolio application, our e-commerce application.
We can write some code and deploy it on the Ethereum blockchain.
Not on our own servers, not on AWS, on Ethereum blockchain.
Which means, every node will contain your code and anyone around the world can execute that code on all of those virtual machines.
Bitcoin ka ek code hai.
That specific code runs to, you know, govern something.
## [89:00]
Solana and Ethereum allow you to deploy your own code over there.
Of course, there are rules to ensure ki you can't put something malicious there.
You can't have, you know, whatever, a TLE.
You can't run code that will eventually, you know, run out or use a lot of memory on the machine.
So, there are limits kiya aapka code job execute ho ga, how long it can run for and how much memory it can take.
But other than that, you can put any code on Ethereum blockchain, on the Solana blockchain.
So, effectively, the Ethereum and the Solana blockchain look something like this, a little different from Bitcoin.
## [89:30]
The Ethereum and Solana blockchain have the validator ka code to hai hai.
They have the Solana validator code, the Ethereum validator code.
But they also have users ke smart contracts stored on these mining machines.
These mining machines also store end users ke smart contracts.
You might have a hundred questions here.
Kihar Kirat, storing my code, main Ethereum blockchain pe dal saktan ho?
## [90:00]
I can write some code of mine.
Yes, you can.
In case of Ethereum, you have to write it in Solidity.
In case of Solana, you have to write it in Rust or C.
But yes, you can write code and you can deploy it on the blockchain, which basically means your code is present in all of those data and machines.
How it is, is it stored over there?
What format is used is a different question.
But yes, you can write code and people can interact with your code.
Your code might be a lending protocol, which means people can send some Solana over here and borrow some USDC and pay some interest and eventually return the Solana and get back the USDC.
## [90:30]
It can be a swap protocol where you can, someone can send some Solana and return USDC in return.
Someone can send some USDC, get some Solana in return.
Someone wants to buy Trump coin, he can interact with your code and buy some Trump coin.
Someone wants to launch a new coin of their own, they can interact with your code and launch their own token.
If I want to launch Kirat token today, there is someone who has written some smart contract on the Solana blockchain, on the Ethereum blockchain that I can interact with.
## [91:00]
In Ethereum, it's a little different.
You don't interact with the smart contract, you create a new smart contract.
But mota, mota, anyone or all around the world can deploy their own code on these mining machines.
Users can interact with that specific code.
This code is not inherently written by the underlying blockchain.
Blockchain doesn't support use case number one and not support use case number two.
Blockchain is very independent.
Blockchain says, I track Ethereum balances.
## [91:30]
Whatever use case you need, deploy on your own.
Multiple people deploy those use cases and then these companies compete.
For example, Uniswap is a popular, what's called DAP on Ethereum.
It lets you convert Ethereum to whatever, let's say USDC.
It tells you, you can convert your one Ethereum into 2800 USDC and you click on get started and do 5-10 different things.
## [92:00]
This, these guys have deployed this as a smart contract on the Ethereum blockchain.
Their smart contract that is written in Solidity is converted into some binary and then finally stored over here on all Ethereum mining machines.
If I do continue in this process of clicking on get started, connecting my phantom wallet or my Metamask wallet.
You know, I had a wallet open that only supported Solana, but if I open a random wallet that supports, you know, Ethereum as well.
## [92:30]
If I connect this wallet and then, you know, it says I don't have enough Ethereum right now because this wallet has zero Ethereum.
If I had two Ethereum in it, I could actually click on swap and it would basically be my browser sending a signed transaction again to the blockchain and interacting with this code over here of the Uniswap guys.
## [93:00]
Uniswap guys have written some code that exists on the Ethereum blockchain and it is me interacting with it.
You might ask the question again, how can I trust the Uniswap people that they have written the right code?
How do I know that they are saying I will get 2800 USDC, but will I really get it?
The answer is again, you can read their contracts.
Their contract is deployed, you know, wherever.
Let's see, Etherscan, Uniswap, contract, you can open their contract.
## [93:30]
This is the token contract, but if I look at this, this is also the token contract, I think.
But basically, wherever their contract is deployed, you can sort of open that, click on the contract section and actually read it.
You'll only see a tick over here if this code actually matches the final binary that is stored on-chain.
## [94:00]
So, the on-chain binary, its actual code is confirmed by this tick.
Now, in this case, you are trusting the Etherscan guys.
What if the Etherscan guys write something wrong?
So, of course, you can always never trust.
You have to independently verify these things yourself.
You should take this code.
You should actually, you know, compile this code.
You should take that binary.
You should compare that binary with the binary that is present over here that you can read.
And then you can actually confirm.
Ke haan bhai, jo code yahan likha hai, this code is indeed the code that will run when I interact with this blockchain.
## [94:30]
And then you can read the code and see, ke haan bhai.
It does say, ke if I give it X, you know, whatever, USDC.
The thing that it returns me is Y, Ethereum.
That's not, you know, as simple as that.
But high level, you get the idea.
You can read through this to ensure, ke haan, jo ye keha rahe hai, they are saying they will swap my X for Y.
The code looks right.
They are indeed writing that, you know, they have indeed written that code over here.
And if I click on swap, I will indeed get, you know, this much USDC for my one Ethereum.
## [95:00]
That is what a smart contract is.
What is the highly paying job in, you know, most ecosystems?
It's smart contract engineer.
Very less such jobs.
But blockchain researcher and smart contract engineer are the more higher paying jobs.
No good reason for it.
It's just, you know, a lot of audit that you have to do to ensure ke haan koi kami nahi hai.
You have written everything right.
And hence, they are more a little more high paid.
So, to recap this slide.
Ethereum brought one innovation to the whole blockchain space, which was anyone all around the world could create and deploy their smart contracts on the Ethereum blockchain.
## [95:30]
That basically meant, all the miners are going to contain that code and all users can now do, not just send Ethereum from me to you.
That was the only use case that Bitcoin supported.
I can send Bitcoin from me to you.
You can send it from yourself to some third person.
Ethereum said, ke wotho mai support karunga natively.
That to hai support natively.
Ke if someone wants to send Ethereum from one to another, allowed.
## [96:00]
I will keep track of that.
Any other use case you want to build on top of this.
For example, converting Ethereum to USDC, USDC to Ethereum.
You can build yourself.
Anyone can build.
And then these guys came, created a company around it.
That's worth, you know, many billion dollars now.
By creating this one functionality on top of Ethereum.
Iska dikha jai to koi revenue, ethereum ke founder ko nahi jata hai.
You know, there is like nuance to the statement.
But generally, they make profits out of this.
And that is fine.
People can build thousands of applications on top of your blockchain.
And they will make money.
## [96:30]
You know, based on the specific use case that they saw.
For example, you might have heard of pump.fun.
Which is again a smart contract on chain and a front end for it.
That made, you know, whatever.
Used to make 100 million dollars every month.
You might have heard of jupiter.
That currently probably makes, you know, 30-40 million dollars every month.
Which is effectively, if you look at it, just a smart contract deployed on the Solana blockchain.
Do we understand the innovation that Ethereum brought?
And what is a smart contract?
A DAP is another term for it.
DAPs or decentralized apps on Solana or Ethereum are applications built on Solana or Ethereum blockchains.
## [97:00]
That run on a distributed network than centralized servers.
The specific smart contract or the code that you have written doesn't run on one machine of mine.
I have not deployed my Uniswap code to my AWS machine.
I have deployed it to the Ethereum blockchain.
Which basically means it will run in a decentralized way.
If some user of mine interacts with it, that execution will happen on all of these machines.
## [97:30]
All of these machines will verify the outputs and do the same state transition.
If this one function converts my one Ethereum to $3,000, then the same code will run everywhere else.
And all of them will do the same thing and convert one ETH to $3,000.
This smart contract along with the front end is usually called a DAP.
So what is Uniswap?
It's a DAP.
What is Jupyter?
It's a DAP.
A decentralized DAP.
How they work on Solana?
## [98:00]
Solana DAPs consist of two main components.
An on-chain program, also known as a smart contract.
Return typically in Rust for Solana.
Solidity for Ethereum.
And a front end that lets users interact with those programs.
A front end that lets users interact with those programs.
In dono ko milado.
It's what's called a DAP.
The blockchain will handle the backend logic.
Storing data, processing transactions, enforcing rules.
If I take a loan of $3,000 and give someone to Ethereum, if I default on my loan, then you know that to Ethereum should be liquidated or whatever a bank does in case of, you know, a loan defaulting.
## [98:30]
All of those rules should be clearly written in the smart contract and executed when, you know, things like these happen.
While users interact with those DAPs using familiar interfaces like mobile or web.
You can interact with Uniswap from a terminal as well.
Only thing you need is your private key to sign this transaction.
Only thing you need is to sign the transaction that clearly says that on this smart contract, I want to call the swap function.
## [99:00]
I want to convert one Ethereum to hopefully 2800 USDC.
I sign that transaction and send.
Now, this website makes it easy for me to do it.
But as long as I have the private key, I can do it from this phone if I write the right code in it.
I can do it from my terminal if I write the right code.
As long as I have my private key and I can sign the transaction using that private key.
I don't need a website, but it's the most convenient way for people to interact with a DAP.
## [99:30]
What makes Solana different?
I mean, it's a very jargon statement, but you get the idea.
It's faster, it has low cost, it uses proof of stake, and, you know, it allows parallel processing.
The one thing about Ethereum is, you know, every transaction happens one after the other.
It happens serially versus on Solana.
It can do, you know, 32 transactions parallelly if you have a 32 core machine.
This allows Solana to handle thousands of transactions per second and, you know, for less money.
Because if there are so many transactions that are happening, not enough people are competing for block space.
## [100:00]
When I say block space, I mean, you know, putting their transaction in the block and hence the fees is, you know, lower.
Common categories of DAPs that exist are, there is Radium, which is again a DEX, similar to Uniswap, but on Solana.
I can convert one Solana into one USDC.
I can connect my phantom wallet.
Let's say I open a random phantom wallet that has some funds in it.
## [100:30]
It has very less funds, but you get the idea.
I can connect this wallet.
And then, you know, I can do whatever I want.
I can, it says insufficient balance right now.
But if I had 10, 20, 30, you know, Solana, I could have swapped one USDC for, one Sol for 122.5 USDC.
All right.
There are more DAPs here, but let's not get into what those do.
But high level, these are, this is a DEX, this is a DEX aggregator.
This is an NFT marketplace, which is like, no one uses these anymore.
## [101:00]
This is a PURP DEX.
And this is an LST platform, which again, these are terms that you can ignore for now.
So what happens in the end, you deploy a smart contract, your user, usually using a website like this, interacts with your smart contract and, you know, does whatever your smart contract proposes.
Why would you want to be a smart contract engineer?
Because of course, every time they do a transaction, you do, you take a cut.
If I click on swap over here, there is some 0.001 Solana that goes to, you know, these guys, to the drift guys.
## [101:30]
It's a very big red candle here.
As soon as we started the class, I don't know what happened.
Hopefully, you understand what are DAPs and what are smart contracts.
We will see them in actions very soon.
When we actually interact with the DAP and understand, you know, a bit more about how wallet extensions actually work.
Basically, the next thing we need to understand is this flow.
What exactly happens when you click on the swap button?
What is the purpose of a wallet?
Things like these.
But before that, do we understand the concept of programs, smart contracts and front ends?
## [102:00]
If you today want to create a use case, you will write a smart contract for it.
You will write a front end for it.
You will deploy the front end on Netlify, Vercel, wherever.
You will deploy the back end on the blockchain.
There are a few more questions.
We are still at 80%.
And hence, I will take those questions before I proceed.
What is a red candle?
## [102:30]
Oh, I just meant this.
That means the price of Solana dropped very quickly as soon as the class started.
As you can see, it was very stable.
But then suddenly, there's a very big red candle, which means the price dropped.
That's what I meant.
Is it necessary for every DAP to be open source?
I mean, no, it's not necessary.
You don't have to open source your DAP.
The only thing that everyone can see is the final binary.
But it's very hard to reverse engineer the original code and make sure it is doing what it's supposed to do.
So, it's not necessary to open source it.
In fact, there's some stat that in Solana, amongst the top thousand most used DAPs, only 20% or only 10% are actually open source.
## [103:00]
How to add a 13th or a 15th word seatface backpack?
Okay.
So, the thing is, again, all of these wallets follow a specific standard.
The standard was introduced back in 2012.
The standard said that 12 words are enough words to generate 256 bytes or 128 bytes, whatever that number is.
24 words are enough to generate 512 bytes.
## [103:30]
So, those are the standards that they created.
If you don't follow those standards, you are creating a standard of your own that, unfortunately, not all wallets will adopt.
And hence, you can start your own standard.
You can say, I will use 25 words and this is my word list.
But that, unfortunately, will only work on your wallet.
It will not be interportable.
If someone today is on MetaMask, if they try to import, they only have 24 words.
So, they will not be able to import.
Or you might be like, I'm 24, we submit to 25, we submit to 25, which is fine.
## [104:00]
But, again, there's a standard.
I mean, the question, it's the same as asking, you know, I don't know.
HTTP protocol has a header.
You know, why can't I change the header?
And the answer, again, is then you're creating your own protocol.
And it's very hard for everyone to, you know, the browsers and the backends and every company that's out there to move from, you know, HTTP to whatever protocol you created.
My bad.
If blockchain uses the previous block hash, how can you do parallel processing?
## [104:30]
Beautiful question.
A single block has 100 transactions, 1,000 transactions.
Those transactions are done parallel, not the blocks.
Blocks are sequential.
One block after another block after another block.
Blocks are sequential.
Inside the block, there might be 1,000 transactions.
Those 1,000 transactions happen serially in Ethereum.
They happen parallel on Solana.
Is pi the same thing?
I don't know what that means.
## [105:00]
Why would anyone on the earth deploy their code on a smart contract?
Well, so, you know, these guys did.
And how much money do they make?
Let's see.
Jupiter, revenue.
DeFi, Lama.
So, these guys, you know, why would anyone create a smart contract and deploy them on Solana?
Great question.
Unfortunately, there are people all around the world, or fortunately, I don't know,
who really want to buy Trump coin.
Okay, bhai, Trump ne coin nikaal diya, khariido.
## [105:30]
Or, you know, really want to buy Solana, or really want to sell Solana.
They use Jupiter to be able to do that.
When they do that, Jupiter makes as much money.
For example, they made 276,000 dollars on 10th channel, 1 day.
They made 1.58 million dollars in 1 day on 22nd Feb.
And, you know, I would really like to see Trump coin nikaal diya, you know, in, where do I change the, I'm trying to see how much they made, you know, during the Trump coin, because most probably their fees were really high during that time.
## [106:00]
So, I think, how do I change the year?
I don't need the TV, TLV.
I don't need the events.
I only need the fees.
And, I need it to be, it was around this time.
No, it's actually Jan or something.
You get the idea.
I think it's Jan of 24.
I don't know.
This looks either wrong or I'm wrong.
But, you get the idea.
They made 128 million dollars in Feb of 2025.
## [106:30]
And, you know, they made 73 million dollars on 30th, in November.
That's why you might want to create a DAP and deploy it, because that's the only way for people like me who have, you know, some funds on Solana, let's say.
It's like very less funds, but still funds.
If I want to swap, if I want to convert Solana to USDC, I will have to find someone who's willing to sell USDC for Solana.
I can only do that to these centralized people, right?
Why does Zerudha make money?
Why would anyone create Zerudha?
Because people want to buy and sell stocks every day.
Similarly, people who already have money here want to convert from one to another, right?
## [107:00]
That is why to do that, Solana doesn't support that out of the box.
Someone came and created a protocol, Jupiter, you know, radium, whatever.
We use that radium protocol, and we pay them fees on every transaction.
That is why you might want to create a smart contract.
Have you ever used your personal laptop system to run a Solana validator?
No.
It's not very easy to create an Ethereum and a Solana validator.
## [107:30]
The reason for that is they use proof of stake, and they require you to already have some Ethereum or Solana before you can actually start.
So for Ethereum, that number is 32 ETH, which is, you know, whatever, $65,000.
For Solana, to be profitable, you need at least $20 million worth of Solana, which, you know, if you had, you probably wouldn't be in this cohort.
And hence, you know, there are other challenges other than being able to run it.
To be able to run it in your Mac, you won't be able to.
You need a public key.
Hence, you will have to do it in, you know, either some cloud provider or go to a data center and, you know, get a static IP as well as a machine.
## [108:00]
Machine Spectre also, you know, not crazy.
For $1,000 a month on Latitude, you can get a machine and a validator.
How does swap platform connect with wallets?
It's a beautiful question I'm coming to answer very soon, as soon as I reach the next section, which is, what are wallet extensions and how do they work with a DAB?
Next important thing is, what are wallet extensions?
Why are wallet extensions?
And how do they work with a DAB?
I'll come to that very soon.
## [108:30]
A few more questions.
Let's say person A sends 10 ETH to person B.
Does this transaction have fees?
Because converting, there is some fees.
What about the same ones?
Yes.
In converting, there is a fees.
When you send someone 10 ETH, there is no direct fee in the sense that they still get 10 ETH.
But the whole premise of blockchains or, you know, why one question people ask is,
And there is a very good answer to this, which is, if people actually start to use blockchains very heavily, if people start to use Ethereum very heavily, which, you know, they did during times for Solana, when the Trump coin came, people were crazy buying and selling.
## [109:00]
When there are so many transactions that happen, unfortunately or fortunately, on every transaction, you pay some level of fees to the validator.
You burn some Solana as well.
That amount is really small.
But if I, you know, if I show you, if I send some Solana, like a really small amount, 0.004 Solana to a random address and click on next.
## [109:30]
Notice the network fee is this, this is not in dollars, this is actually some ex Solana that I have to pay, some of this gets burned, some of this goes to the validator.
So yes, you do, that's how validators make money, by of course, you know, the new Solana that they get on every block that they make, but also using this, you know, fees and also some part of this fees is burned.
That is why a lot of times Ethereum and Solana become deflationary, even though new Solana is being created and given to the validators, so many transactions are happening on Solana, a lot of Solana is being burned and overall supply is going down.
## [110:00]
That can also happen.
Why?
Because every time you do a transaction, you do pay some fees, you do burn some Solana.
Let's say I wrote a smart contract to swap coins over Ethereum blockchain, let's say for lead to sole conversion, does we only allow coins that are made up on Ethereum?
Yeah, great question.
The answer is you can only swap coins on a specific blockchain if you do want to do a cross-chain swap, which is what you're asking, which is where bridges come into the picture, good question.
## [110:30]
But there is no easy way to do a cross-chain swap from, you know, Ethereum to Solana without, you know, going through a bridge.
Now, what a bridge is, is a whole different discussion that we'll do eventually.
How does an app run on the blockchain?
How does an application run on the blockchain?
How does, when I click on swap, press enter, what happens from there?
## [111:00]
We're going to discuss this very soon, but long story short.
The code that the smart contract developer had deployed over there, this transaction, when it goes to the blockchain, that specific code is put in memory and actually executed.
In case of Ethereum, it happens on the Ethereum virtual machine.
In case of Solana, it happens on SVM, on the Solana virtual machine.
But both Ethereum and Solana have this concept of virtual machines, just like, you know, what, EC2 is a virtual machine, just like you might have heard of the Java, you know, virtual machine, JVM.
## [111:30]
There is an EVM or an Ethereum virtual machine, but the transaction goes, that code gets picked and gets executed inside that Ethereum virtual machine.
But we'll see this whole flow very soon, when we get to the next section of what are wallet extensions.
That is exactly what gas fees is.
If you're sending someone some soul, the small amount that you saw in my phantom is what?
Gas fees is the fee that you have to pay to be able to do anything on chain.
## [112:00]
Since all of our data is stored on all the machines, by some one, machine is out of storage then?
Good question.
If you're putting so much code on chain and so much, you know, code on chain, so much data on chain, does that mean the machines will eventually fill up?
The answer, thankfully, is no, because every time you put code on chain or any data on chain, you have to pay some soul.
If I want to store 5 MB on chain, I have to pay, you know, or not pay exactly, I have to give or store some Solana in that specific, right next to that code.
## [112:30]
If I want to store 5 MB, I have to put one soul over there.
So there is limited amount of soul and hence there is limited amount of data that can be stored on the Solana blockchain.
If the application, we will run out of space basically, but you know, there's a long time before that happens because every time you put anything on chain, any code on chain, you have to store some Solana with it.
And there is limited Solana.
So there is limited amount of storage available.
## [113:00]
And that number is, you know, not nothing crazy, nothing that, you know, most machines can't store.
That is true for the current code that exists, current data that exists on the blockchain.
The actual full blockchain and history of transactions is really big.
Very hard to store that on a single machine.
But the current state, the current dApps that exist, the current data that exists on the chain is not as big, it can't be stored.
And there is, you know, some disincentivization to store data here.
As any of you have to store some Solana with the code, what that amount of soul is that you have to store if you want to store X MB of data is, you know, through some formula for 5 MB, you need 0.1 soul.
## [113:30]
For 10 MB, you need 0.2 soul, so on and so forth.
But, you know, that is why people don't just dump infinite data on chain because there's a price to pay that's really expensive.
If you store some data on Google Drive, 5 MB will charge you nothing.
On Solana, it might be, you know, for one smart contract, that's, you know, another complaint that people have.
If I want to deploy one smart contract, I have to spend 5 Sol, because my smart contract is, you know, let's say, 10 MB.
And to store 10 MB on chain, you have to spend 5 Sol.
## [114:00]
5 Sol is, whatever, today, $600.
So, if you want to deploy one application, you have to give $600.
That is why, even though you might think that data bhajaiaga, nahi bhajaiaga, because, you know, not everyone is just dumping data in there.
All right.
One last question, which is a little bit of a detour, so I'll probably not take it, which was around proof of work, proof of stake.
I'm happy to discuss that probably in the next class.
I should have added that here.
Proof of work versus proof of stake.
I'll probably add it.
## [114:30]
What decides how many transactions will be included in a block?
There is a block size, of course, so there is a limit of how many transactions you can put.
You try to pack as many transactions as you can, that, you know, and filter them based on the highest fees that are, sort them by the highest fees that you're getting.
I am a BTC valter, then I'm guaranteed to make money, not necessarily.
I mean, yes and no, you will make money for sure, but you have to see your electricity bills, if you're profitable, great.
All right, I will do one last poll.
Do we understand what are dApps?
## [115:00]
Can we move on to, probably, you know, the most important and last sort of important slide?
After all, some topics that are, it's basically just ledgers and multisigs, which, you know, if you don't know right now, it's fine.
This we need to know.
So, can we move on to the next topic of the full end-to-end flow of what happens when you interact with a dApp?
Eventually, we are supposed to create a lot of dApps.
Once you create a dApp, a website for it, a smart contract for it, what's the end-to-end flow of, you know, the users interacting with your dApp?
## [115:30]
90% is good.
I will proceed and take more questions at the end.
Good question to have at this point.
Sir, why are all wallets extensions like this?
Why are these Chrome extensions?
Why are they not websites like, you know, backpack.com, where I can go and, you know, get my public-private key from there, just like this guy did.
This guy created a website, which is Mota Mota Wallet, a Kaush wallet, version 1.3, where I have my seed phrase, my public key, my private key.
But why is it, that most of the wallets, all wallets, in fact, are extensions and not websites?
## [116:00]
The answer is, that wallet extensions are browser add-ons that let you interact with the blockchain.
This is, I haven't read it yet.
Wallet extensions, like Backpack, Phantom, SoulFlare, are browser extensions or add-ons that let you interact with the blockchain, that let you interact with the blockchain.
Storing your private keys, we discussed this a while back, this stores my seed phrase, this stores my private key.
## [116:30]
Signing transactions, we haven't seen this yet, we'll see this very soon.
And connecting to dApps, interesting.
So we understood the concept of dApps.
We understood the, we sort of saw wallets over here, we went through an end-to-end flow, we created a wallet,
we got a public key, we saw the private key.
These two work very closely with each other.
DApps were introduced, let's say, you know, 2018, 2017, 2016.
Wallets came right after.
## [117:00]
Because these wallet extensions let you connect a dApp to the user.
If you don't have wallet extensions, you can't do anything on Radium, you can't do anything on Uniswap.
As soon as you come to most of these websites, the first button you see over here is Connect Wallet.
And these wallets are extensions and not websites.
Why?
Because you don't, see, there are only two ways I can interact with a dApp like Uniswap from a browser.
## [117:30]
Yeah, toh mein Uniswap ko hi apni private key day do.
I somewhere, you know, it asks, it has a text box over here that says, paste your private key.
I paste my private key here.
I click on swap.
Toh it, you know, right, it signs the transaction using my private key, sends it to a backend.
That is one way.
Okay?
It's not a backend like the Ethereum blockchain.
One way is, I select how much Ethereum I want to sell, how much UGC I might get back, and I paste my private key here.
## [118:00]
When I click on swap, that transaction is built, Hargiyad wants to convert from this to this.
Hargiyad wants to call the swap function on the Uniswap smart contract.
And it is signed by my private key that I pasted over here.
That is one way.
And then that transaction is forwarded to the blockchain.
The other way is, but what is the downside in the first approach?
Downside is, as soon as I paste my private key here,
What do you know?
Uniswap, you know, sends that private key to themselves on a backend.
## [118:30]
And Uniswap is still a trustable dap.
What if I go to some random website, and I want to interact with the website,
but the website says,
I will of course never paste my private key there.
This is why wallets were introduced as extensions.
One thing you might not know about these extensions is,
these extensions can interact with every tab of yours.
These extensions can interact with every tab of yours.
## [119:00]
You might have installed an extension that makes white, you know, background dark,
introduces dark mode to any website.
Google Docs, YouTube, if there is a website that doesn't have dark mode,
you can install an extension that automatically converts it to dark mode.
What does that mean?
That extension is able to change the contents of any website.
Extensions have this much power,
that they can interact with any website.
Daps are websites.
There are thousands of daps, thousands of websites.
## [119:30]
Radium, Pump.fun, Uniswap.
I don't want to give my private key to these individual daps.
I am trusting just backpack in this case.
Backpack, you keep my private key.
And whenever someone comes over here and wants to do something,
they will first connect to you.
So, abhi, I am connected.
## [120:00]
Let's say this is the random wallet that I have open,
which has, you know, $3,000.
As my private key is here in Phantom.
My private key is here in Phantom.
Phantom is showing me how much use this ee I have,
how much, you know, some other coin I have.
If I come to a dap,
I don't need to tell my private key to my private key.
Private key is here.
The dap can connect to Phantom.
What does connecting mean?
## [120:30]
Does it mean Phantom ne apni private keys ko dhe di?
The answer is no.
When I click on connect,
it doesn't mean Phantom took my private key
and gave it to this guy.
No, no, no.
It just told this guy,
you are connected to me.
If you want Harkirath to do a transaction,
ask me, I will sign on Harkirath's behalf.
Phantom kya kehra hai dap ko?
Phantom, because extensions can interact with any website.
Phantom interacted with this Radium website.
And if I want to convert 0.1 Solana to USDC,
## [121:00]
I want to interact with the Radium smart contract.
What can I do?
I can,
using this front end,
construct a transaction,
jho forward hogi blockchain ko.
But before the transaction is forwarded,
I will get it signed by Phantom.
So, if I click on swap,
Phantom tells me,
kyaar,
aap ek dap pe ho bhi Radium.
Confirm gar do.
## [121:30]
You are on a dap called Radium.
They have sent me a transaction.
Transaction looks something like this.
The good thing about wallets is,
they can do transaction simulation.
It is simulating this smart contract se,
jab aap interact karo ge,
to finally kuch aisa ho jae ga.
Are you sure?
Do you want to do it?
What is Phantom telling me?
Phantom is telling me,
kyaar,
you are on a website called Radium.
You probably clicked the button,
and that button requested,
requested Phantom,
## [122:00]
kyaar,
ye transaction ko sign kar do.
Phantom deserialized that transaction,
and simulated it,
kya transaction jab ho gi,
toh kya ho ga exactly.
And Phantom realized,
kyaar,
ye transaction toh aisa kya rahi hai.
Is this what you expect?
And I know,
haa bhai,
sahih kya rahi hai,
this is what I expect.
Radium ko menei bola tha,
1 sold 2 o,
it is saying,
0.1 sold kam ho jae ga,
done hai.
I will confirm.
When I click on confirm,
something weird happened right now,
but generally what happens is,
when you click on confirm,
Backpack signs the transaction,
## [122:30]
sorry,
Phantom signs the transaction,
and returns it to Radium.
So Radium only gets a signed transaction,
that too after approval from the user,
that too after the user was able to see the simulation.
That way no DAP can take your funds.
I never gave the DAP my private key.
And whenever the DAP wanted to do something,
it had to ask Phantom,
which I trust,
and Phantom simulated the transaction for me,
and then I clicked on confirm.
This is why,
wallets are extensions,
## [123:00]
because extensions can connect to any app.
You and I,
can marte marte chalo,
trust Phantom,
trust Backpack,
trust Soulflare.
I can trust one wallet,
but I can't trust all the DAPs that exist.
Her DAP ko me aani private key nahi de sakta.
So what's the best UX that crypto people came up with?
The best UX was make DAPs,
sorry,
make wallets extensions,
make DAPs websites.
Websites will never get access to the user's funds.
When you write DAP frontend,
when you write the DAP frontend,
## [123:30]
you don't expect the user to give you their private key.
You write something like phantom.open.
When you click on swap,
tomorrow you and I are going to create a DAP.
We'll write a smart contract,
deploy it.
We'll write the frontend for it in React.
When we write the frontend in React,
we will make sure that when the user clicks on the swap button,
I do a phantom.popup,
you know,
radium.swap Solana to USDC,
these amounts.
I create a transaction
and I call phantom.popup with that
or something else,
but that eventually pops up phantom.
## [124:00]
Then phantom will show it to the user.
User will approve.
If the user approves,
then phantom will send that transaction back to a variable here.
And then this transaction,
I forward it to the blockchain.
Then the blockchain will actually execute the swap.
Then all the machines will execute the swap.
That transaction will become an on-chain transaction.
My USDC balance will go up.
My Solana balance will go down.
That is how you,
that's how most users,
desktop users at least,
interact with DAPs.
And that is why
most wallets that you see are,
## [124:30]
you know,
extensions.
Why are the extensions and not websites?
The core reason is security and trust.
A browser extension runs locally on your device
and can securely store your private keys
in a way that websites fundamentally can't.
these can store your private keys.
You know,
extensions have this concept of secure storage.
Where you have a lot of secure private keys.
Mobile apps also have,
you know,
a way to do this.
And your private keys securely stored in here.
## [125:00]
Your DAP never gets access to it.
Here's the problem with the website approach.
If you entered your private key into a website,
you would be trusting that site server
with complete control over your funds.
This site could be compromised.
The operators could be malicious.
Or your connection could be intercepted.
Your keys would leave your device.
This way,
my,
at least Phantom says,
my keys never leave my device.
Yehi be raiti hai.
Phantom has no access to it.
And of course,
Uniswap has no access to it
because Uniswap ko kabhi private key milti hi nahi.
Uniswap never gets the private key.
An extension solves this by keeping your,
## [125:30]
keeping a keys local.
And when you visit a DAP
and it needs you to sign a transaction,
the DAP does not get your private key.
The DAP does not get your private key.
When I,
when I need this to sign a transaction,
when I click on swap,
isko private key nahi milti hai.
It just pops Phantom up.
And then,
you know,
in Phantom,
I can decide to approve or reject.
Instead,
it,
it sends a signing request to the extension.
The extension shows you what's happening.
You confirm it.
And then the extension signs the transaction locally
before sending it to the DAP.
Your key never leaves your machine.
## [126:00]
It never leaves your extension.
Only thing that leaves the extension is
a signed transaction.
That too,
only if you approve.
Extensions also have persistent access to inject code
to a web page,
which lets them provide a standardized interface
that any DAP can use to request connections.
It would have been tricky,
but basically long story short,
whenever you install
extensions like these,
they inject a global variable
to every website.
So on this Notion website,
there is a global variable called
## [126:30]
window.solana.
And there is a global variable called
window.ethereum.
And
when I go over here and click on swap,
the function that actually gets called is
window.solana.requestpermission
and then the transaction goes,
something like that.
window.solana.x
with the actual transaction
that actually pops up this
extension with an approval message.
Do you want to approve this message or not?
## [127:00]
Extensions can inject code
so that there's a standard interface.
This guy can simply call window.solana.x
irrespective of
user
you might ask
window.solana
kis ka hai?
Does window.solana belong to
backpack or phantom or solfer?
And the answer is
it belongs to whatever you connected
to the website.
So they keep overriding each other.
Window.solana gets overridden.
Based on if you have connected this,
this or this,
there is a lot of controversy
that happens with this
when phantom
introduced the concept of
Ethereum.
When they started to
support Ethereum,
## [127:30]
they started to override
the window.ethereum variable
over metamask.
a bunch of controversy
happened back then.
This is not fair
and not allowed,
whatever.
But generally what happens,
whatever you connect over here
is what overrides
the window.solana variable
and then this guy simply calls
window.solana.x
that actually pops up
the pop-up.
Alright.
Can phantom read my private key?
A question you all asked a lot.
Answer is
I mean yes and no.
They could
but most probably they won't.
And here is an example of
a wallet that I shared
that did indeed do this
and it did eventually get hacked.
## [128:00]
The question that you might ask
then why do people use wallets?
I mean you know
people use wallets
because they want to
interact with dApps
and those dApps
need to request transactions
from you.
Now if you are super smart
you can always have a private
key in a terminal
and you know
call smart contracts
programmatically
but most people aren't
so they only understand
the concept of these
and sort of trust factor.
Typically for looks like this
you visit a dApp
you click on connect wallet
your extension pops up
asking if you want to connect
once it is connected
## [128:30]
you do whatever you want
swap the tokens
the dApp constructs
the transaction
shows you
asks you to sign it
you review and approve
in the extension
the pop-up came
I clicked on confirm
it signs the transaction
locally
which means
it can be signed
and broadcasts
that transaction
to the blockchain.
So most of the times
it just returns
the transaction
to the application
which is you know
radium
and then radium
broadcasts that transaction
to the blockchain.
Without an extension
it becomes you know
## [129:00]
really hard to do this.
extensions have access
to every website
can inject code
in every website
so that whenever
on any website
you click on submit
the code will make
the extension pop.
So what is the flow?
The flow looks
something like this.
If you are on a website
like this
that lets you swap
0.2 sold to USCC
first you connect
your wallet
to the website
then when you click
on swap
there is a transaction
that is created
that is sent
to this
phantom wallet.
This phantom wallet
is where
private keys
stored
## [129:30]
it is never
stored on the DAP.
The wallet
shows you
this approval message
asks you
are you sure
you wanted to do it?
I wanted to do it.
This looks right to me.
I click on confirm
after I click on confirm
it actually signs
the transaction
using my private key
because it is
private key
it signs the transaction
using my private key
sends the signed
message here
that then gets
broadcasted to the
blockchain
and you know
hopefully gets in a
block
and your transaction
goes through.
That's the high level
of wallet extensions.
## [130:00]
And one more slide
I will cover
before I do the poll
which is a better
way to store
if you don't want
to trust phantom
or backpack
or you know
any such extensions
there is a concept
of hardware wallets.
Ledger is one
hardware wallet
but there are many.
Ledger is a physical
wallet whose job
is to store your
private key.
It is a physical
wallet that you can
buy.
The device looks
something like this
and when you buy
it the first
onboarding screen
that you see
is it creates
a random seed
## [130:30]
phrase for you.
It creates a
12 word or
24 word seed
phrase for you.
You can do
everything.
You can put
all of your
Solana
Ethereum
addresses over
here and your
private key is
always over
here.
You still need
phantom
because unfortunately
you need
on-chain
programs
and track
through dApps
even if you
buy a hardware
wallet.
Why would you
buy a hardware
wallet?
Because you
don't want to
trust phantom.
You are like
phantom
private key
so what will
you do?
You will
buy a ledger.
## [131:00]
Now you are
trusting ledger.
The problem
just shifted
one layer
below.
You now
trust the
creators
of ledger
and the
shop that
you bought
ledger
from
hopefully
did not
scam you.
This is
where your
private key
is stored.
Whenever a
transaction
comes,
you will
still see
this approval
message
but as
soon as
you click
on confirm
it will
ask you
to connect
your ledger
and then
ledger
will re-show
you the
actual
transaction
simulation.
Ledger
will re-show
you
the same
thing
you will
see over
here.
If you
confirm
over here
ledger
## [131:30]
will sign
the transaction
give the
signed
transaction
to
phantom
phantom
will forward
the signed
transaction
to this
guy.
This
way
you
move
the
private
key
from
phantom
to
ledger
but
now
you
trust
ledger
and
you
know
not
phantom.
So do we
get the
appeal of
hardware
wallets?
If you
want to
keep your
private key
just in a
hardware
wallet,
you will
create a
seed phrase
in the
hardware
wallet,
you will
write it
down on
a piece
of paper
in case
this
hardware
wallet
dies,
in case
you throw
it in
the water
the very
first
screen over
here will
generate
12 random
words for
## [132:00]
you,
write it
down on
a piece
of paper,
of course,
keep it
somewhere,
it might
happen this
also dies
for some
reason,
you know,
crashes,
gets thrown
in the
water,
you can
buy a
new one,
you can
import
the seed
phrase,
I can
import
my
phantom
seed
phrase
here also
if I
want,
I'll
see the
same
wallets,
but I
shouldn't,
if a
seed
phrase
ever
reaches
phantom,
you can
assume it's
not
trustable
anymore,
right?
If you
don't
trust
phantom,
that's
the
concept
of
hardware
wallets
that
move
the
problem
one step
ahead,
but now
you're
trusting
ledger
as a
company,
you're
not
trusting
phantom,
you're
trusting
ledger,
## [132:30]
so is
there
something
better?
There
isn't,
most of
the richest
people
around the
world
either
store
their
crypto
over
here
or
they
use
something
else
called
multi
six
or
NPCs
that
will
probably
get
into
the
next
class
if
needed,
that's
a
very
separate
topic
and
not
something
individuals
do,
Vitalik
who's
founder
of
ethereum
does
that
with
his
primary
funds
on
ethereum
but
most
people
ledger
is
as
safe
as
it
gets
phantom
is
pretty
safe
as
well
but
if
your
amounts
are
above
a
certain
number
you know
whatever
$100,000
$200,000
this gets
## [133:00]
a little
scary
because if
your
machine
gets
hacked
phantom
might not
have a
problem
but your
machine
might
have
some
malicious
bug
in the
end
the
private
key
is
stored
somewhere
the
virus
will
have
to
reach
the
ledger
which
is
really
hard
because
ledger
only
does
two
things
transaction
that's
it
the
problem
isn't
just
you
can't
trust
phantom
it's
that
phantom
stores
your
private
key
on
your
machine
## [133:30]
locally
and
if
you
have
a
malicious
virus
that
virus
will
be
able
to
read
the
private
key
you
can
create
your
private
keys
on
your
machine
if
you
want
you
you
won't
be
able
to
go
to
this
website
## [134:00]
and
swap
you
will
have
to
find
the
actual
transaction
write
the
transaction
yourself
and
forward
the
transaction
yourself
whatever
functionality
this
website
provides
it's
like
creating
talking
to
Facebook
using
a
terminal
creating
posts
or
reading
posts
using
a
terminal
that
is
something
we
don't
do
that
websites
make
it
easy
for us
to
scroll
through
posts
similarly
this
website
made
it
easy
for us
to
click
on
swap
but
again
if
you
don't
want
to
trust
anyone
then
one
thing
you
can
do
is
create
your
own
private
key
in
the
terminal
but
then
you
trusting
Apple
terminal
again
## [134:30]
if
do
we
understand
the
flow
of
private
keys
how
do
you
create
private
keys
where
the
private
keys
stored
why
are
wallets
extensions
and
you
know
why
are
they
not
normal
websites
because
if
a
dap
can't
open
another
website
ask it
to do
something
and send
## [135:00]
the
transaction
back
actually
you
can
sort
of
do
it
this
is
the
exact
problem
that
tip
link
wanted
to
solve
extensions
are
such
a
bad
ux
94%
is
good
extensions
are
such
a
bad
ux
is
difficult
to
website
but
crypto
people
are
so
used
to
extensions
that
now
someone
is
trying
to
solve
extensions
by
creating
a
website
but
no
one
is
using
it
which
was
a
good
example
of
this
in
the
end
most
rich
people
sold
it
here
they
don't
really
care
phantom
backpack
whatever
in
## [135:30]
the
end
the
transaction
simulation
happens
over
here
you
can
read
the
final
transaction
that
is
happening
over
here
you
can
verify
it
is
correct
sign
over
here
and
then
respond
doesn't
matter
what
you're
using
because
this
guy
will
never
have
access
to
the
private
key
it
will
always
be
stored
over
here
that's
why
you
should
know
94%
have
understood
so
I'll
tell you
the name
is
giving
it
away
multi
six
or
multiple
signatures
we'll
cover
multi
six
if
needed
in
## [136:00]
the
next
class
we
might
cover
more
such
concepts
like
these
in
the
next
class
as
well
overview
before
we
start
to
code
so
very
high
probability
in
the
next
class
also
you
understand
these
concepts
really
well
for
example
bridges
are
very
complicated
and
mixers
or
not
but
stable
coins
you
will
have
thousands
of
questions
just
like
you
had
here
so
you
know
that
way
we'll
understand
that
this
is
solved
and
coding
we can
do
when the
time
comes
and
94%
was
great
if
## [136:30]
you
do
know
how
to
code
websites
you
have
the
right
code
snippet
to
do
at
least
this
much
if
you
can
create
a
website
doing
this
is
very
easy
doing
this
is
a
little
hard
requires
some
things
like
RPCs
we'll
discuss
those
in
the
next
class
I
will
do
one
more
set
of
Q&A
I'll
just
look
at
Q&A
it's
easier
to
read
if
you
have
more
questions
and
then
we
call
it
any
questions
can
you
do
like
this
DAP
will
send
notification
to
phantom
## [137:00]
website
and
then
we
open
the
phantom
site
latest
notification
approve
object
yes
you
can
do
that
as
I
said
tip
link
was
trying
to
solve
exactly
that
it's
actually
not
the
worst
UX
did
not
get
adopted
but
yes
that
is
also
another
detour
that
we
can
take
or
another
standard
that
comes
up
the
extension
pop-up
standard
is
the
most
common
one
what
do
ledger
get
stolen
there
is
a
local
password
you
know
that
you
can
keep
a
very
strong
## [137:30]
local
password
so
if
you
get
stolen
as
soon as
someone
connects
they
first
have
to
put
that
local
password
and
only
if
that
local
password
is
put
do
they
have
access
to
your
funds
so
just
make
if
that's
what
your
question
is
for
example
if
I
open
you
know
this
one
right
here
notice
my
ethereum
address
is
same
as
my
monet
address
is
same
as
my
base
address
is
same
as
my
polygon
address
## [138:00]
same
as
my
hyper
evm
address
all
evm
chains
sort
of
derive
public
private
key pairs
the same
way
that is
not
true
for
Solana
because
you
know
different
public
private
key pair
curves
if
you
remember
EDC
ECDSA
for
ethereum
ED25519
for
Solana
Solana chose
consciously
to use a
different
algorithm
for generating
public
private
key pairs
and
hence
for
them
you
will
never
see
an
overlap
and
for
Solana
the
final
encoding
is
in
base
58
for
ethereum
it's
in
hex
which
is
why
you
know
you
## [138:30]
always
see
they
look
different
the
public
private
keys
and
the
public
key
at least
in
this
case
and
hence
you
know
they
can
we
answer
that
one
they're
saying
they're
storing
their
private
key
locally
but
recently
all
browsers
have
AI
integrated
to
them
in
the
end
browser
level
100
things
can
happen
totally
possible
that
chrome
has
some
backdoor
in
there
that
reads
all
secure
data
but
## [139:00]
mostly
it
wouldn't
happen
if
chrome
is
hacked
if
the
next
series
of
chrome
has
some
bug
in
it
that
reads
no
one
can
do
anything
so
yes
that
is
always
a
problem
but
you
sort
of
trust
chrome
that
way
what
if
a
company
actually
validates
the
dApps
and
wallets
that
are
not
fissure
problematic
insecure
and
then
hardcore
structure
with
smart
contracts
or
relating
I mean
that
does
happen
a lot
of
times
if
you
go
to
a
website
and
click
on
connect
wallet
and
do
a
transaction
phantom
gives you
a very
big
red
pop-up
key
this
## [139:30]
looks
like
really
shady
website
please
don't
do
it
so
you
know
there
is
a
white
list
in fact
there's
a product
called
soulfish
blowfish
there's
a product
called
blowfish
that I
think
maintains
this
white
list
of
you
know
or
black
list
of
bad
companies
on
Solana
that
phantom
uses
to
see
which
is
a
good
company
which
is
a
bad
company
protective
defense
for
web3
wallets
so
this
is
a
company
that
solves
exactly
## [140:00]
this
a lot
of
wallets
use
blowfish
and
phantom
uses
blowfish
if you
do
connect
to
a
bad
URL
a
bad
website
you
see
a
very
big
pop-up
because
blowfish
maintains
a
whitelist
and
backlist
of
good
and
bad
addresses
what
happens
when
a
transaction
receiver
rejects
the
transaction
I
mean
the
transaction
gets
rejected
on
this
UI
you
see
a
pop-up
that
says
user
rejected
transaction
please
## [140:30]
try
again
something
like
that
so
if
I
click
on
connect
wallet
if I
connect
my
phantom
and
phantom
are disconnected
because
it's not
a
wallet
but
if
I
select
a
random
wallet
and
connect
it
and
try
to
swap
accept
and
if
I
reject
cancel
what
so
the
wallet
also
tells
the
dap
user
reject
so
the
dap
## [141:00]
can
show
a
message
that
looks
like
this
instead
of
private
keys
why not
paste
my
signature
I
mean
it's
just
yeah
sure
you could
do that
but
I hope
you can
see
how
bad
of a
UX
that
is
right
this
will
give
me
a
transaction
I
will
copy
I
will
go
to
my
whatever
my
wallet
is
you
know
extension
native
app
I
will
paste
it
there
I
will
click
on
a
button
that
says
sign
it
will
return
something
I
will
copy
the
signature
I
will
paste
it
here
you
can
do
that
but
this
is
much
better
UX
compared
to
that
right
## [141:30]
what is
a
preferred
going
through
an
open
source
codebase
breadth
first
search
or
depth
first
search
good
question
how
to
create
on
terminals
how
to
create
what
on
terminals
public
private
key pairs
there's
one way
that we
showed
over
here
this
code
does
exactly
that
this
key pair
object
that you
get
finally
has
a
public
key
has
a
private
key
that
you
can
log
if
you
mean
transactions
you
know
## [142:00]
for
that
you
have
to
understand
what
transactions
are
next
class
what
exactly
does
a
transaction
look
like
what
is
an
RPC
but
then
in
the
end
every
transaction
is
a
signed
message
going
to
whatever
code
these
guys
have
written
you
can
find
a
CLI
for
that
that
does
it
that
you
can
use
so
Solana
CLI
is
one
small
example
of
this
that
you
can
use
to
send
any
sign
any
transaction
and
send
it
to
the
blockchain
safe
again
## [142:30]
blockchains
don't
have
their
own
wallets
they
don't
have
their
own
apps
their
point
is
for
other
people
to
build
on
top
of
them
hence
no
blockchain
ideally
would
own
wallets
DEXs
or most
popular
dApps
on top
they
will
mostly
invest
in
them
and
they
want
other
people
to
build
them
it's
a
little
bit
of
an
anti
signal
if
the
blockchain
is
owning
everything
including
you
know
that's
it
becomes
a
little
less
decentralized
## [143:00]
what
is
gas
it'll
be
a
full
topic
it'll
be
covered
long
story
short
it's
a
transaction
for
every
transaction
that
you
do
but
you
know
more
nuance
to
the
statement
that
we'll
discuss
when
we
reach
gas
can I
give
my
sweet face
to
my
chat
what
you
probably
could
tell
you
and
mostly
nothing
would
happen
but
again
that
the
problem
would
happen
if
you
give
it
to
chat
GPT
it's
getting
stored
in
some
database
of
chat
GPT
and
if
some
engineer
looks
at
it
## [143:30]
they
might
pull
out
funds
AI
wouldn't
do
that
AI
maybe
in a few
years
it might
just take
your funds
out to
protect
you
let me
do
a
tool
call
to
actually
move
it
to
a
new
one
something
like
that
your
private
key
proves
ownership
but
the
ledger
decides
balances
what
exactly
does
owning
crypto
really
mean
it
means
that
private
key
has
100
BTC
so
today
it
doesn't
matter
if
I
stay
in
## [144:00]
India
or
if
I
fly
to
the
US
or
go
to
the
Bahamas
or
I'm
in
the
Caribbean
as long
as
that
private
key
is
with
me
I
truly
own
that
100
Bitcoin
on
shame
that
number
on
100
or
1000
machines
all
around
the
world
says
public
key
colon
200
it
that
means
I
own
200
BTC
whichever
country
I
go to
I
can
send
someone
to
1
BTC
and
they
will
give
me
1
CR
cash
I
will
be
able
to
live
in
that
country
that
that's
what
it
means
I
truly
own
it
versus
if
## [144:30]
dollars
or
local
currency
I
will
be
able
to
live
off
of
it
that's
what
it
means
to
truly
own
it
what
are
the
coins
used
for
is
a
beautiful
question
little bit
of
detour
mostly
speculation
USDC is
the only
one
that
has
## [145:00]
some
use
case
to
it
now
there
are
coins
that
you
do
predictions
now
there
are
coins
that
you
buy
Nvidia
stocks
on
chain
but
USDC
is
the only
popular
everything
else
is
tokens
that
you
believe
in
company
speculation
it's
like
buying
stocks
alright
a coin
token
is
like
they're
both
used
interchangeably
although
token
generally
means
like
a
custom
token
that's
basically
not
the
native
token
of
the
blockchain
so
not
Solana
on
Sol
not
Ethereum
or
not
ETH
on
Ethereum
## [145:30]
but
any
other
token
that's
created
on
top
of
the
blockchain
using
some
smart
contract
these
smart
contracts
are
not
popularly
known
as
they're
just
called
ERC20
contracts
on
Ethereum
because
they were
introduced
in
Ethereum
improvement
proposal
20
on
Solana
they're
done
through
something
called
the
token
program
but
both
of
these
are
smart
contracts
token
program
is
a
smart
contract
on
Solana
or
a
program
on
Solana
ERC20
is
a
standard
specification
of
how
do
you
write
a
smart
contract
on
Ethereum
when
## [146:00]
you
create
such
tokens
using
these
contracts
they're
usually
called
custom
tokens
or
tokens
although
you can
also
call
Solana
token
but
the
bigger
difference
is
native
tokens
versus
custom
tokens
on
Solana
is
Solana
Ethereum
is
ETH
on
BTC
is
BTC
custom
tokens
on
Solana
there
is
the
Trump
coin
there
is
USDC
there
is
USDT
on
Ethereum
there
is
again
USDC
USDT
what was
that
Shiba
Inu
coins
so on
and so
forth
so
these
are
called
custom
tokens
basically
a
token
which
is
nothing
but
a
smart
contract
on
an
existing
blockchain
longer
class
I do
apologize
for
Sunday
## [146:30]
evening
again
so
one
message
last
time
don't
extend
them
I
will
try
my
best
or
I'll
move
the
Sunday
glass
a
little
so
that
if
you
have
office
on
Monday
you
don't
have
to
stay
up
for
later
next
week
we're
going to
understand
a little
more
jargon
a little
more
we'll
take
two
parts
