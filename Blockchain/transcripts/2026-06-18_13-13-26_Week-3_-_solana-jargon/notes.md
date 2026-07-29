# Week-3 - solana-jargon

## [00:00]
hard to hire for is really hard to do the other one might be writing smart contracts but you know
hiring is much lesser i think indexing almost every company does writing smart contracts not
every company is doing a lot of times companies index using external providers a lot of times
they do it in-house that's like one niche skill through which hiring has been easier
in both of the not in both of these cases in one of these cases you know the referral happened
through a network to a friend through a referral in the other case you know it's an both of these
are india solana companies that you know the other guy sort of applied to and got it i think the other
## [00:30]
one is an internship right now but it does pay $5,800 a month but motamota both of them had indexes
written in on solana which i think is basically a very small specific use case that's like very
impressive to see all right mostly that question repeated 100 times cool we begin one second there
we go today's class is uh again no coding today uh next class is when we will start to code uh this is
## [01:00]
hopefully in web dev um and when we do then you can sort of say you guys understand how to write
programs how to import modules and packages um which is one thing that you need to know um if you're
writing any any solana code or any typescript code um so i think still in the web dev code we've only
we'll only cover javascript by the end of this week um but that's sort of enough syntax to be able to
write some solana code as well uh today's class is also going to be highly you know call it abstract
## [01:30]
call it uh more theoretical less uh writing code uh i'll start off with the poll how many of us already
know everything that's mentioned on the screen um that includes things like what is gas fees um what
are native tokens how are they different from custom tokens i'm not doing very well today my throat
has sort of choked up so it's a little hard to breathe uh what are lamp ports in solana what are
accounts the various types of accounts on solana um
## [02:00]
how exactly is the solana runtime slightly faster like significantly faster compared to the athenian
runtime um maybe one more thing i should have added here would have been you know proof of stake and
how solana does consensus um and uh various use cases of solana that includes things like you know
what are custom tokens not just solana we talked a bit about smart contracts in the last class in this
class we want to talk about some of the use cases that smart contracts um unlock and the more popular
## [02:30]
use cases on the on most blockchains um primarily you know related to decentralized finance or defy
but you know the the very base use case of custom tokens and stable coins how many of us already know
the things that are mentioned on the screen do you already know um what are lamp ports um what are
instructions what are transactions um all right 80 percent don't which is great um then i think this
should be a useful class um a lot of times these things people know um especially in super 30 which
## [03:00]
is why it makes sense for me to do a poll and i'm always happy to see 80 percent don't know so you
know it'll be a useful class for everyone shouldn't take more than with a quick recap of class one and
class two we're on class three right now class four is going to be a slight deep dive into custom tokens
and how can you create them on solana class three is a bit more around some more high level overview
topics that are good to know never really covered in classes before only covered in amas i've formalized
## [03:30]
them in classes this time for example gas we were sort of an assumption that i made people knew in the
last cohort um the same was true for stable coins um and bridges which is something we'll talk a bit
about here but in this course i wanted to formalize and completely explain what these things are
starting off with the very first class we understood what was bitcoin what it solved btc
solved one thing and one thing only which was a decentralized digital currency that is protected
## [04:00]
protected by proof of work um it was a new currency btc it's a fairly popular you know currency today or
coin today or token today it's today worth 80 000 per bitcoin back in 2012 it was available for
one dollar or a few cents um so we sort of got lucky bitcoin became you know uh very popular
and people understood its value people adopted it as a store of value and you know considered it to be
digital gold so on and so forth um the other benefit of bitcoin is or the bigger benefit the reason
## [04:30]
it became uh you know what it did it did get adopted as digital gold is because its supply
how much bitcoin is currently in supply right now it's inflation how the amount of bitcoin is increasing
over time are all public and in the code so everyone can track the creation of new btc everyone can see how
how many btc currently exist how new btc are being created if old btc are being burned who owns how much
## [05:00]
btc is all public data and the genesis of blockchains or btc was any other currency if you look at that's
controlled by the government be it usd or inr it's really hard to track these things okay what is the
supply who holds what and you know how money is moving from one place to another that's very easy
to do in most blockchains and bitcoin was the very first one that solved it what was the problem
bitcoin is really slow bitcoin has extremely high gas fee it takes up to 30 minutes for you to actually
## [05:30]
confirm your btc has gone from wallet one to wallet two um and it's not great for the environment
because it uses something called proof of work which we already saw which is basically a puzzle
that a lot of machines a lot of bitcoin miners all around the world are trying to solve um and as
they're solving that puzzle um a lot of you know machine compute and electricity is being used for
things that aren't very useful it's just being used to solve a puzzle and become the block leader and you
## [06:00]
know get the block reward for that specific block that you're proposing um which is not great which is
what led to a bunch of backlash uh and led to the creation of ethereum um ethereum wasn't like very
optimal either ethereum also used proof of work back in the day it now uses something else called proof
of stake uh but when ethereum was introduced it did not do anything uh to improve bitcoin's electricity
problem um it also used proof of work it also expected users uh to you know solve a puzzle uh that was sort of
## [06:30]
utile to solve and you know waste a lot of electricity um but now it uses something else proof of stake we
can discuss a bit about what proof of stake is solana also uses a variation of proof of stake
but the bigger thing it unlocked was um that bitcoin only solved one problem for one currency that is btc
it did not let you solve any custom use case of your own it's like the internet is built but you can
## [07:00]
only build uber like apps on it you cannot build a zomato you cannot build a ptm you cannot build a
urban company it's like if the internet was built and you could only solve one thing on it that's what
btc was ethereum taking inspiration from the internet okay internet you can build any type of application
wanted people to build any kind of application on chain wanted people to get the security of ethereum
there are already 2000 validators all around the world that are validating ethereum transactions that
## [07:30]
are validating ethereum went from me to some other person
why not use the same network to validate whatever you want which could be you know a decentralized uber
a decentralized urban company or more specific you know use cases
looks like my camera died but anyways the other cameras here or other more specific use cases that
are actually used today including trading or decentralized finance now what is decentralized
## [08:00]
finance we will dive into later but a very small example is if you go to jup.ag and if you try to
convert 100 usdc into soul i can you know convert 100 of my us dollar equivalent into one solana when i
click on connect i can connect my phantom wallet to it once i have connected my phantom wallet
i can click on the swap button and you know whatever it's not connecting for some reason so let me try
## [08:30]
connecting the other one if i connect my backpack wallet um and you know i don't have enough usdc right
now but if i did i could convert my usdc into solana this specific use case is only supported on
solana ethereum is not supported on btc there are some variations of you know stable coins that
people tried on btc but generally the bitcoin blockchain doesn't support stable coins that's usdc
any custom token for example solana there also exists another token called the trump token
## [09:00]
that literally you know the u.s kajou president donald trump is the one who released this specific token
but solana has the concept of custom tokens that you can deploy on solana for example if i open my
phantom wallet you can see i have
if i open a random wallet i have
## [09:30]
wait for it
i have you know 51 of some random token called zito stick
sold i have 0.6
normal solana i have some nammas aritras
token that's worth five dollars i have some bolt token that's worth 1.2 dollars i actually
bought this for i think a thousand dollars it's down 99 percent i remember buying this for a thousand
dollars a hundred or something like that uh so on and so forth i have you know a lot of custom
## [10:00]
tokens in my solana wallet i do have solana the native token i also have a bunch of custom tokens
btc wallet when you open you only see your btc holdings you do not see your any other custom token
holdings solana wallet this solana public key not just holds solana also holds a different token
one more token one more token so on and so forth i can also swap from one token to another
all of this is facilitated because of the concept of smart contracts on ethereum or what are called
## [10:30]
programs on solana any d5 that you are doing any decentralized finance that you're doing
any custom token that you're buying selling swapping is happening via programs or smart
contracts that random people have deployed on the ethereum or the solana blockchain there is a little
nuance or in this statement when i say random people have deployed some contracts sometimes these
## [11:00]
are random people sometimes this is the solana foundation but generally all of these tokens that
you see over here are programs or smart contracts that people have deployed on chain
lending is another use case stable coins usdc is another use case rw is or
real world assets let's say i have a token that is daily party two zero zero so that token can
represent a real world asset a house a plot of land here on
## [11:30]
ahead it's not really happening right now you know there's a lot of regulation that doesn't allow
that but i think a lot of people would like a lot of land in delhi for example to be brought on chain
as the real world assets that people can you know quickly trade on jupiter wouldn't it be nice if i
already have you know a hundred thousand dollars in here i only have six thousand dollars but let's say
i had two hundred thousand dollars in here wouldn't it be nice if i can select a noida sector three
## [12:00]
house number 33 over here okay i want to buy this for hundred thousand dollars click on swap and that
property now i own that's what real world assets are a little hard to you know do that because of
government regulation in india but stocks are another good example of this case there might be someone
for example i have sixty six hundred dollars it's like let's say six lakh rupees i might want to buy
nvidia stock that's a little hard to do traditionally i have to create a u.s bank account i have to go
through a u.s broker i have to move my inr over there there are capital restrictions on you know i can
## [12:30]
only move 125 000 a year outside india for trading purposes um versus you know if you have a wallet like
this and if a real world asset a real world stock like nvidia was brought on chain over here
which is actually the case i think nvidia is now on chain on solana so i can actually convert you know
one soul of mine into 0.55 stocks of nvidia which sort of tracks the price of nvidia how this happens
is a whole different question is this stock that i see over here a real stock of nvidia
## [13:00]
if there are voting rights that happen on the nvidia if you know the shareholders actually vote do i get to
vote based on this token are questions to ask um but this is a real world asset that i can
buy on the solana blockchain these are all use cases that are solved because of the concept of smart
contracts if smart contracts were not introduced none of these use cases would have been possible the
only use case that would have been possible would be us buying solana us selling solana us buying
## [13:30]
btc as selling btc there is no real other you know on chain use case that is unlocked if the concept of
smart contracts doesn't exist that is what ethereum added solana just made ethereum faster
in terms of use cases it didn't do anything novel or introduce anything novel just like ethereum did
over bitcoin it actually introduced something very novel concept of smart contracts solana just used a
different architecture um to try to create something similar which is faster so hopefully you guys
## [14:00]
understand the concept of uh smart contracts programs and you know what ethereum did moving on um to our
very first jargon for the day um and the jargon that you guys should know how many of us again
already know this just to get an idea of you know how many have already done a little bit of solana
how many of us already know what lamp ports are on solana or you know what are ways or guays on
ethereum um what's the way unit or guay unit or ethereum or what's lamp ports on solana so 25 percent
## [14:30]
know this 75 percent don't that is again great that gives me you know hope around the pace of the
cohort is good and you know it's a good thing we're learning all of these things because a lot of this
was jargon that was just assumed to be known in the last cohort lamp ports is the smallest unit of
sol that you can have in your wallet or you can send on solana inr today what is the smallest unit of inr
## [15:00]
you can hold you can hold one pese even though none of us have probably seen or you guys probably
haven't seen a one pese or a 50 pese coin but i have back in the day that's the smallest unit of inr
currency that exists uh there is no concept of 0.5 uh you know whatever uh cent in india 0.5 pese
one pese is the smallest unit 100 pese is one rupee 100 rupees is 100 rupees thousand rupees is
thousand rupees um but the smallest unit is one pese if you have 100 coins of one pese that's equivalent
## [15:30]
to one rupee and then you know from there on journey becomes easier um for the us dollar what's the
smallest unit it's cents 100 cents is one dollar and when you're in the us some a lot of times when
you're paying you pay you know you go to the 99 dollar store uh or the 99 cents or the dollar store
everything over there is available for 99 cents that means you give them a dollar they return you one
cent that one cent is the smallest unit of us dollars up there is no smaller unit that you can use
## [16:00]
uh what if there is something that is available for very cheap for 0.0001 cents well you can't buy it
uh the smallest unit of us dollar that exists is one cent every transaction that happens one cent is the
smallest unit that it needs to be in the same is true for solana um when we say one solana um that is
today equivalent to around 100 us dollars or 100 usdc or 100 us dollars of course if you and i want to you know
## [16:30]
swap something cheap like a water bottle i wouldn't want to pay you one sol i probably would like to
pay you 0.01 sol or 0.001 sol that's like you know 0.1 dollars so that's like eight rupees
fairish price for a chocolate up if i want to buy a chocolate from you today i don't want to give you
one sol i want to give you 0.001 sol the question is what is this smallest amount of
sol that i can give you what is the smallest penny equivalent in solana and that smallest penny
## [17:00]
equivalent in solana is what is known as a lamport on solana and in the ethereum world it's known as
a way or a way that's w-e-i or g-w-e-i in solana it's known as a lamport a lamport is the smallest
unit of sol you can have or send on solana one solana is 10 is for nine lamport so just like
one us dollar is 10 raised to the power two cents similarly one sol is 10 is for nine lamport so the
## [17:30]
smallest unit of sol that you can send someone is like much smaller than the us dollar alternatives
one us dollar can be broken down into 100 parts one sol can be broken down into 10 raised to the
power nine parts which is the smallest unit of sol that you can transact with when you say i've sent
someone 0.1 sol what you are really doing is sending someone 10 to the power 8 lamports just like when you
give someone a dollar what you're really doing is giving them 100 you know cents what's stored on the
## [18:00]
blockchain and this part is important what's stored on the blockchain are always lamports and not the
sole value so if there is a very big blockchain network of solana let's say this is the world map
and there is a validator that i am running here and there is another validator that the helios guys
are running if you remember we saw last time helios is one of the biggest validators on solana
and then there's another validator that jupiter guys are running so on and so forth there's another
validator that 100x is running whatever in this validator in the simplest form if you store
## [18:30]
you know harkirat's public key has 0.1 sol you do not store 0.1 here what you store is 10 to the power
8 harkirat's public key has 10 to the power 8 lamports if i have you know 3.111 solana what is stored
over here is a number that looks like this and not 3.111 decimal numbers are generally not stored on
## [19:00]
chain or even in databases when it comes to financial transactions if there is a bank like
htfc bank and if they have a database where they are storing how much money everyone has
and so in that database you know harkirat's bank account will never have 100.22 rupees it will
always have 100.22 as an amount and it will always be known okay you know you need to divide this number
## [19:30]
by 100 to get the actual balance of harkirat if there is a transactions table
harkirat has in the past done a net banking transfer somewhere else then you know there
will be a from field here harkirat send the money there will be a to field here send it to this person
the amount if let's say i send someone 200 rupees the amount that will be stored over here will be 200
zero zero there are two extra zeros over here why because the smallest unit of money that i can send
## [20:00]
to someone in a bank is one paisa that's 0.01 rupees but you should never store decimal values in a database
especially when it comes to financial transactions
if i am sending someone and the amount that i am sending is 0.01 rupees
ideally there should be some multiplier which in case of INR 100 as a multiplier makes sense
## [20:30]
because then the smallest money that i can send someone is an integer and not a decimal
the smallest money that i can send someone now is one i can send them 0.01 rupees or one paisa or the thing
that i will store over here would be one if i'm sending someone 100 rupees what will i store over
here will i store 100 no i will store 100 plus two zeros if i'm sending someone 230 rupees then the amount
## [21:00]
that is stored is 230 0.01 rupees in that case storing this in the database is a bad idea storing this in the database is a good idea why why do you not store decimals in a database because of something called precision errors
computers generally generally don't deal well with decimals if i try to store decimals if i try to store decimals if i try to store decimals like where x is equal to 0.00 something like this and if i try to log x
## [21:30]
but from time to time when it comes to decimal numbers there can be precision errors which basically means that last number can get rounded up or you know last three numbers can get rounded up or rounded down
which is a very bad thing in a financial transaction because even though to us it doesn't matter that 230.01 or 230 but you know it can cause if i'm sending someone 230.01
## [22:00]
my account got deducted from 230.01 but they only got increased by 230 or 230.02 then it's a very big problem even if the amount is small
if in a bank transaction even if a little bit this amount moves because of precision errors it can be a problem in terms of you know how you are sending money from point to point to point
if i've sent someone 230.01 what should reach their final bank account should be exactly 230.01
## [22:30]
but if this is the number you are storing in a database it gets tricky because of precision errors which is why you always store integral values even in the web2 world
if you are doing a financial transaction if you have ever used razor pay if you have ever used razor pay and you know you want to create an e-commerce website where you want to charge
let's say 330.303.33 rupees you might have seen the amount that you send to razor pay through the api is not 303.33 but 3033
## [23:00]
that means you multiply it by 100 or the amount that you send to razor pay is the amount in paise and not in rupees okay i want to charge the user this much paise
why because this is an integral value this integral value is what razor pay stores in the database is it it is what it returns you you know in the api and eventually to on the front end you can always divide it by 100 and show it to the end user on the front end you can always divide it by 100 and show it to the end user on the front end here even though i'm writing 0.1 sold
## [23:30]
when i finally click on swap what reaches the blockchain is not 0.1 but 10 raised to the power
8 because the smallest unit is 10s per 9 the smallest unit is called a lamport it's the equivalent of paise in
ianar or cents in us dollars in case of solana the smallest unit is called a lamport in case of ethereum
it's called a gwe gwe i or way one of them is 10s per 9 one of them 10s per 18 but i think gwe i is the smallest
## [24:00]
one gwe in eth no that's way in eth i think one of these two and similarly in bitcoin you know the decimal number
is something i'm sure you guys have a bunch of questions here so i will first do a poll to see
how many of us understand the concept of lamports why they are important not just the fact that they
exist and there is a term for it but why they are important you know in financial transactions which you
## [24:30]
know this is a financial transaction me sending someone some solana um how many of us understand
why that is used and you know what lamports are up you know what this term lamports means
92 i think that's decent i look at q a for a bit
all right i'm going to look at q a for just a second and then i will proceed
if i create my own custom token and i set the price to 100k so why people buy my custom token oh boy
## [25:00]
that's a great question we can get to once we reach d5 um but you can't set the price
of a token as such or you can and people will not buy um the price of anything be it the plot of land
over here um or oil or gold or silver or nvidia stock is always decided based on supply and demand
and not based on what you set the price to be um which is if you do create a function with you know
## [25:30]
one token of yours is worth 100k uh no one would buy it uh unless you know they find value in it
um bitcoin also has a smallest unit i think it's again 10s per 9 or 10s per 18 btc smallest unit is
a hundred million satoshis and in case of btc it's called a satoshi the smallest unit is called a
satoshi in um btc um what is polkadot that's a beautiful question it's a little bit of a sidetrack
it is another sort of a blockchain that lets you create other blockchains uh both polkadot and
## [26:00]
cosmos sort of came up as comparators they're also known as l zero protocols uh that means layer zero
protocols btc ethereum and solana are layer one protocols there's another concept of layer two
protocols but polkadot specifically or cosmos are what are called layer zero protocols or you might
have heard of hyperledger all three of them if i had to create sort of a graph polkadot and hyperledger
## [26:30]
and cosmos are at what's called layer zero and then layer one protocols include things like btc eth soul
you know soie aptos and there is another concept of layer two protocols that includes things like base
or monad or uh what's the other one uh you know polygon arbitrum what's the difference there's a very
## [27:00]
key you know very obvious and subtle difference between or not very not a subtle difference very
big difference in all three of these um specifically we are focused here so we are focused on the solana
blockchain which is a layer one protocol but there is a concept of layer zero protocols which basically is
protocols that let you create layer one protocols and layer two protocols are you know basically
blockchains that from time to time write the state to a layer one protocol which is why they're called
layer two protocols uh specifically to answer your question um especially to answer your question
## [27:30]
polkadot is a layer zero protocol that lets you create other blockchains um uses government
registered or why doesn't have two decimals white has six decimals wouldn't make the exchange
easy exact as there will be no decimal in converting tokens to your real usd uh good question the
question is uh oh why does usdc have six decimals um because again um the people who created usdc might
have felt care um we will allow users to swap even smaller units even though that doesn't technically
## [28:00]
make sense because you know there's no point of 0.01 cent um but you know the creators of usdc chose that as a
unit and hence it is um just a small overview of how lending protocol works i mean that depends on you
know are they under collateralized or over collateralized but the simplest version would
be an over collateralized uh lending protocol in which it's as simple as you take something as
collateral and the price of collateral fly falls below a specific price for example the collateral
could be an nft if the price is nft of the nft is going down you auction the nft so other people can you
## [28:30]
know um sort of liquidate the nft uh for a specific usdc price you return the user their funds um and
sorry uh you don't return the user you had lend the bonds or funds so you take out the amount that
you needed and you give to the person who liquidated that specific nfp uh that's a high level of you know
how i mean it's how any lending protocol would work in the real world you someone gives you some piece of
paper uh you know to their land and you give them 10 lakh rupees now if they don't return you 10 lakh rupees
## [29:00]
what will you do you will take that piece of paper and auction it right up a lot of people will bid for
that house and you know someone will give you 20 lakhs for the house so a lot of times you will keep
10 lakhs and return the user the 10 lakhs a lot of times in case of lending protocols you don't return
the user their collateral and you know um if the person's margin person gets margin called which means
they have not returned the collateral and their collateral is becoming equivalent to the amount
that they had borrowed from you um you liquidate five to ten percent above that and joby difference
## [29:30]
basta you give to whoever liquidated that specific uh position um what if we fetch account balance and
got hundred and point three five in normal bank accounts uh so international format um and in hotel
booking platform i use the field in the dv is that wrong um a few questions that lalit has what if we
fetch account balance and we got 100.35 um i mean there's a very high probability you do um and it
might have happened okay back end level pay they're dividing the number by 100 and returning it to you
## [30:00]
on the front end but at the database level this is never stored as decimal ideally even at the back
end level and sending to the front end it should not be you know stored as decimals why because of
precision errors now precision errors don't really happen if you have two decimal points they happen if
you have you know eight ten twenty decimal points which is why it may not be a problem but at the very
persistent layer of the database it should always almost always never be a decimal but an integer
## [30:30]
can't we just convert to a string it's a good question um you could but again what is the
problem with the string um strings take up more space versus integers have you know fixed 32 byte or
64 byte uh values uh we've discussed this before uh i don't know if it is in this code or in the school
but basically yeah you could just store everything as a string right but what is the problem um the
strings key length is unlimited versus integers key length you know it's 32 bits or 64 bits uh based on you
## [31:00]
you know uh in case of uh c plus plus if you're using int or long long in case of javascript um if
you're using big big integer or a normal variable uh though you could always store things in a string
where you will not see precision errors but the space that they will take will be you know much more
which is why you tend to always stick to an integer um and multiply it by a hundred or a thousand um
it can totally seem like a very weird anti-practice but unfortunately you know this is the practice that is
followed across industry in financial transactions okay there is always a decimal field okay how many
## [31:30]
decimals does it have in case of solana it is nine in case of us dollar it is two um and the actual
value that is stored is stored you know as the value into tennis per nine or tennis per two is what's you
know stored in the database um why why lamp boards um what do you mean why lamp boards it's the smallest
unit of solana that exists just like why paise why do paise exist when you know you and i only use
one rupee or ten rupee to give each other none of us use the concept of paise anymore nothing is available
## [32:00]
for 50 paise or you know 10 paise anymore um but it is the smallest unit that existed because
20 years ago 50 paise did have some value you know toffee was worth 50 paise as inflation came
you know 50 paise kuchy bhi nahi hai there's nothing that is available for 50 paise but 20 years ago
that was like a pretty legitimate currency to you know buy things in which is why it's the smallest unit
that you can transact in um the same is true for lamp boards not everything is worth one soul
because one soul is a very expensive you know um quantity which is why a lot of things can need to
## [32:30]
be bought at 0.1 so 0.001 soul and as you make that unit smaller and smaller what you're really
giving the other party is not 0.01 soul but tennis per seven lamp boards um all right i think we have
we were at 92 percent so i think we're good i'm going to proceed we will come to the difference of us
dollars and usdc very soon as we reach the slide of stable coins but before that
## [33:00]
once we understand lamp ports let's do a quick overview of accounts on solana we will do this
again next week this slide will be repeated next week but some things that we're covering
today require it and hence i'm going to give you a very brief of the types of accounts on solana even
though eventually we'll go through some slides where we'll actually cover the various types of accounts
that exist on solana this you don't need to understand right now this we will understand in a
more like week 15 or something when we reach there what are the various types of accounts on solana
## [33:30]
but we'll understand a simpler version of you know what are the various types of accounts
that exist on solana if you had to guess what are the various types of accounts that exist on solana
if this is the solana blockchain and this is you know validator one and then this is validator
## [34:00]
two we know for a fact okay you know currently if there are a hundred thousand people who have
phantom wallets like these for example i have this phantom wallet if i open it i have 66 hundred dollars
net i have a public key there is definitely you know whatever that public key is let's say you know
this is the smaller version of that public key we know validator one definitely has this account
which is storing something this account stores 0.65735 sold or how much is that that's like 65735
## [34:30]
six five zero zero zero zero zero lamp ports definitely this is something that is stored in
validator one okay this account has this much lamp ports and then there might be you know another
account too that has this much lamp ports then there is another account three which has this much lamp
ports so on and so forth there is definitely a bunch of these accounts jinn mein kitne lamp
that's the first type of account that exists on the solana blockchain which is you know call it a user
## [35:00]
account a uni account a uni account the kind of account that we create when we open phantom it's like
## [35:30]
a normal user account in which the only thing we store is i have this much lamp ports stored over
here and that value is present on every validator you might say you should have this much of this custom
token harkirath has this much of this custom token all of this information harkirath should be present in this
hash map object right
## [36:00]
harkirath address that has all of these tokens should be stored over here the
hash map that harkirath has should look something like this harkirath has solana
solana these money lamp ports and then usdc this much and then you know the third coin that we saw over
here jito soul this much so on and so forth shouldn't the validator be storing all of this under harkirath's
so on and so on and so on and so on and so on and so on and so on and so forth
## [36:30]
shouldn't all this information be present under harkirath's wallet address yes and no we'll come
to this very soon but if you really look at what information is stored on my address on chain
it is simply harkirath's wallet has it has a few things one of the things it has is i have
these many lamp ports six three five zero zero whatever that number is
## [37:00]
it has something else is this an executable account or not but is this a smart contract account or not
this is not a smart contract account and hence false a few more things that are stored over here
but generally the only important thing that's stored here here is lamp ports
how can i confirm this i can confirm this by sending a post request to
## [37:30]
api.mainnet.solana.com api.mainnetmeta.solana.com now i don't know how many of you are able to read
curl commands but this is a simple http request that you can send via postman also if you want if you
understand the concept of postman or you can send via your terminal using a curl command what does this
curl command say can you ask solana can you give me the account information on this specific
## [38:00]
public key what is on chain let's try to copy let's try to paste this in a terminal and let's try to see
the public key that we just saw which was you know the one that had six thousand dollars in it
the public key that we just saw how much solana is present or what exactly is stored in that specific
you know account on chain which is specific account what exactly does the validator store about this
## [38:30]
specific account how do i do that i ask api.mainnet.solana.com can you give me the account info of this
account what is stored in this account and what does it return me it says result context api version slot
ignore value data empty executable false lamp ports this much owner something rent epoch something space
## [39:00]
zero this is the important set of objects that it gives me they are all related to what json rpc is and how it
works but the exact thing is give it gives me is care there is no custom data stored on this account
this account me kuch custom data story what is custom data we're getting to very soon
this executable account this is not an executable account which means this is not a smart contract
this is not a program on chain this is a normal user account on chain this account has these many lamp
## [39:30]
ports there is a concept of an owner that we'll understand not today but at some point kuch toh owner
has account and then rent epoch is something that's not relevant anymore so we can ignore space zero two
things to focus on here are data which is empty and space which is zero
meri lamp ports toh stored hai hai on chain notice it does not store
ke harkeerat has this much jetos take sold this much of bolt coin this or this coin all of this
## [40:00]
information is not stored on my public key it's stored somewhere else how we'll come to that
ke har yeh data kahaan stored hai later we'll come to that my account simply stores ke i have this much
lamp ports and i am not an executable account and no other data that is why space here is zero so what
is the first type of account we see on chain on the solana blockchain an account is a fundamental data
## [40:30]
structure that allows you to store various types of information it lets you store data which this account
has zero data stored in it but you can create an account which means custom data you can put a bunch
of bytes in there you can put your name on there so on and so forth this account doesn't have any data
but there might be accounts that do have data the accounts that you create from phantom where you ask
someone to send money generally don't have any data you simply store the number of lamp ports but you can
## [41:00]
also store data on chain accounts on solana used to store data required by programs to maintain state
jab ek real world application hoti hai if you create uber on chain on off chain if you create uber in the real
world or urban company in the real world or amazon in the real world there is an amazon back-end server
right written in let's say java in spring boot if you have heard of it but there is also a database
## [41:30]
database jaha pe actually data stored something like mongodb or mysql this we understand a little bit
in web2 world web2 world there is always a back-end and a database the database is where the final data
persists in the web3 world we understood and learned about smart contract there is this thing called smart
contract that lets you create uber on chain or amazon on chain or something like jupiter
## [42:00]
but we never discussed
that data where does data get stored on chain and the answer is it gets stored in various such accounts
not in this account mere is account mein toh koji data nahi hai but there might be other accounts
where actual you know data is stored things like how much jito staked sold do i own how much numbers
## [42:30]
whatever this token is i own yeh sara data kahi pe on chain kahi aur ek account mein hi present hai it's
present in an account on chain somewhere so what do accounts let you do it lets you store not just the
lamp ports that you have but also any custom data on chain what is that data we'll see very soon
for example if i open any random address on chain if i go to explorer.solana.com and paste the same
## [43:00]
public key over here it shows me i have this much lamp ports or these many solana this is my public key
i have no data or custom data stored over here assigned program id or owner ekcheeze hoti
i will come to this later what this is and executable is false these are the same things that we saw over
here data is kali space is zero executable is false number of lamp ports is this much owner is this much
## [43:30]
what is owner over here is the same thing as assigned program id over here itna he store hota hai in the
hash map that is stored on chain on chain jo hash map stored hai mera it looks something like this number of
lamp ports that i have whether or not this is an executable account and then the data which in this case was
empty which for most accounts jo ham phantom te bana te hai these accounts the custom data field is always empty
## [44:00]
the third thing you can store on chain in you know accounts like these so ek tohi account hoge jo ham
bana te hai the accounts that we have these green accounts are user accounts they have lamp ports don't have
custom data then there can be accounts that have lamp ports
have custom data what is a good example of this we will see very soon
## [44:30]
ki kaun sa aisa account hota hai jis mein aap lamp ports store karte ho custom data by store karte ho
these accounts you never open in phantom these are not accounts opened in phantom
but they are the accounts that are actually storing your smart contract data on chain this is just a
program that executes just like this is the amazon backend that just has the logic of execution the
data is persisted in the database in the web2 world the data is persisted in such data accounts in the solana
## [45:00]
blockchain these accounts are very similar to these accounts they have a public key they have some lamp ports
they have
all of these things but
their allocated data size is not zero bytes but you know hundred bytes thousand bytes
whatever are the bytes that they have stored and
the data field over here for them is some actual number of bytes you know
## [45:30]
which you can decode in base 64 hex whatever you want
but there is actual data that is stored in those accounts on chain
the third type of accounts are program accounts which are basically accounts which
actually store your you know smart contract on chain yes smart contracts are also stored
on an account on chain which means they also have a public key
and you know i'm calling them you know program accounts or smart contract accounts so high-level
## [46:00]
there are more types of accounts which i said we're going to discuss eventually like
program data accounts program accounts pdas
user accounts and data accounts um
so mota mota we've only learned three of these right now we have merged both of them
program accounts and program data accounts into this blue account over here called program accounts
we have just like there is a data account over here we have a data account over here
## [46:30]
and just like there is a user account over here there is a user account over here we have not yet
learned about this complicated thing called pdas or program derived addresses
we have learned accounts on the solana blockchain is a fundamental data structure used to store various
types of information it may or may not store data for normal user accounts it doesn't store any custom
data for some other accounts it might store data what are these use cases we'll come to soon
## [47:00]
and then there are program accounts on which you can actually store programs on chain on solana programs
are special accounts that contain executable code so the smart contract that we're going to write
will actually be stored in you know these blue accounts matlab if the blue accounts public key is
something like this what it will store as data will be actual binary code of a smart contract whatever rust
code that you have written we will eventually write it's compiled to binary and literally stored in the data
## [47:30]
field here for these accounts which is the executable code for these smart contracts so these are the three
types of accounts that exist on the solana blockchain here is an account which has both data and lamports let
me try a different account this one right here es9vmf whatever if I request for this account
what response do I get back I get back space is 82 bytes and data is actually some custom data that is stored on chain what could this data be depends on what smart
## [48:00]
contract it is serving some smart contract might be an uber smart contract so in that case
it might be storing ride one key details ride one happened from you know this geolocation to this
geolocation or you know it might be storing a history of rights you know ramesh did a ride from
point a to point b point b point b to point c so on and so forth this custom data is literally the
data that your application can dictate care hamaari application my data is stored but any smart contract
## [48:30]
that you see on chain will have to store data on chain in case of the web to world it is done in databases
like mysql and mongodb in case of solana it's done done in literally accounts which have a public key
which look very similar to the accounts that we had created here but are actually very different
are called data accounts and how do you create these data accounts where do you use these data accounts
## [49:00]
how are these data accounts different from a fourth type of account that I was saying which was
a program derived address is something we will come to later when we understand pdas and you know when
we reach the slide which has this complicated looking you know slide but for now what we need to
understand is three three accounts here are some examples this was an account that we saw with data
## [49:30]
and lamp ports here is an account with lamp ports but no data anything that you open on phantom will have
lamp ports and not have any data because these are user accounts that you and i use we don't want to
store any custom data on chain we just want to store how much we have to store we also might want to
store how much we have to store but this is not stored in our account like this it is stored in a different
public key somewhere in a different data account how do you reach the data account we'll come to next week
when we reach you know the custom token key slides but i can show you a little bit of how that happens if
## [50:00]
if notion opens for me here and lastly program accounts this account that you see over here
token k something something something this is a very long public key even though it starts with token
it's just like any other public key and this is a data account if i open this sorry this is a program
account if i open this the account that you see over here has executable set to yes if i do a curl for
## [50:30]
this account i will see can i get back executable
set to yes which basically means this account is oh boy there's a lot of data in there which is basically
all the code of the token program the rust code converted in a specific format that's all the data
other than the data if you see the executable field over here
## [51:00]
this thing right here it is set to true because this is a smart contract account this is a program
account this is an account that stores a literal rust code that will eventually be executed somewhere so
these are the three types of accounts that exist tomorrow when we write our own smart contracts
a liquidity smart contract dlmms amms we will also deploy them on chain when we deploy them on chain
we will get you know an address that looks like this and when we send this curl command we will literally
## [51:30]
see the rust code converted in a format being returned we will literally see executable set to
true because this is a smart contract that we have deployed on chain so do we understand
the three types of accounts there are four types of accounts the fourth type is a program derived
address we will come to that later but the three types of accounts that exist what end customers
usually see the most naive people who have not done coding sees a normal account they ask their friend to
## [52:00]
send to send some solana they give their friend two lakh rupees inr and you know they on ramp solana on
chain and you know that's what they see over here these accounts don't store any data other than how
many lamp ports are there executable is false and so on and so forth three four fields store
the other type of accounts are accounts that have lamp ports and store custom data
aisei kisi account me in one such account only somewhere it is stored that this address has
## [52:30]
this much jeto state sold this address has this much of this custom token somewhere in some pda
where somewhere not here but in some red account like this or more technically an orange account
like this is stored all of these this information is not stored here but stored in a program derived
## [53:00]
address what they are how they are used will come to later and lastly program accounts any smart contract
that you deploy on chain or that the solana foundation has deployed on chain or some random
person has deployed on chain our accounts jinkibhi public key hoti hai that also have a public key just
like this you know account that we saw over here it does have a public key it's a funny looking public
key is ke shuru me token likha hai but you can always brute force public private keys to find a public
key that you know starts with harkirat or starts with token it will take some time but you can always brute
## [53:30]
force all public private key pairs to reach a you know a public key which starts with harkirat which
starts with token so it's not like something magical they have something special you know
or they were they were reserved this token public key it's just whoever deployed the smart contract
granted a bunch of public private keys wrote a for loop to find a public key that starts with token
then deployed the smart contract over there do we understand the types of accounts that exist on solana this is
## [54:00]
something we will cover again next week when we cover various the custom the custom token program or the
token program but when we do reach there we will see you know a graph that looks like this this is also
various types of accounts and this is where we'll understand a little more about
program derived addresses today is not that heavy today we're not learning too much about custom tokens
## [54:30]
so we just need to know okay this is not the only type of account that exists on the solana blockchain
there are various types of accounts some storing data some sorting other things data storage and program
accounts are same no they are different that is why they're in different colors over here this is a data account
this is a program account this also stores some data specifically or smart contract code this also stores
some data specifically you know some application level data so amazon car backend if you deploy on a server
## [55:00]
that java code is what's stored on the blue account over here and anything that was in the database is
what's stored in the red account or the orange account over here why so many accounts why can't they keep a
single type that contains multiple objects for different reasons why what is the logic when Sony accounts
that's a beautiful question and the answer is if you ever want to store data on chain
do you think it is free if i want to store my name on chain here in this data account harkeerath
## [55:30]
do you think it is free no if i want to store some data i have to have minimum x number of soul in there
soul in there i might have to put 0.002 soul in there there's a minimum amount of soul that i need to
have in an account only then can i store some custom data in it if i want to store a lot of data
then the minimum amount of soul that i have to store is much more the reason behind or one of the reasons
## [56:00]
behind so many types of accounts is because if i want to hold a jito token then harkeerath will pay for the account
over here which says that 54 jito staked token harkeerath has or i have 51 jito staked token
so this account which stores that harkeerath has 51 jito staked token
this rent is the minimum amount of soul that i need to store can be paid by harkeerath
## [56:30]
if everything was stored in one very big object it would be really hard to track
who oh sorry this is the camera it would be really hard to track
kis ko kitni space ka pay karna hai versus if every smallest thing
ke harkeerath ke paas kitna jito sech stole is stored in one account harkeerath ke paas kitna
yewala token is stored in another account then harkeerath can individually pay for these accounts and
when i say pay i mean whenever you're storing data on chain you have to store some minimum solana in
## [57:00]
there and whatever user is storing that data on chain can just pay for that account so if i
if in uber or in amazon if i own these five rows in the database my orders are present over here
wouldn't it be nice if i can just pay for the data storage of these five accounts something like that
so similarly here every account over here is actually equivalent to a row in a database here
## [57:30]
but we'll come to this later when we reach pdas but yes there are various types of accounts yes this is
very complicated and yes this it is not as complicated in ethereum it is only in solana you know there is
this concept of so many accounts for every application if we put on chain then code upgrade will be
nightmare don't we need to change all corresponding blocks uh if we put code on chain yes code upgrade will be a
## [58:00]
nightmare why i put some code over here in this account i can upgrade by simply updating this account
why would updating the code be a nightmare i think what you're trying to say is okay if the old code
stored data in a specific format here and the new code stores data in a new format the migration might be
a challenge but that's like always a challenge and you have to make sure your changes are backward compatible
with the data uh that's not a challenge just here that's a challenge here also in the web2 world
## [58:30]
if you're making a code change you have and you know you have to make sure it still works with the
old data or if you're making a database change you need to make sure the old code still works with it
and your changes are backward compatible so if you are making a change at the smart contract level
make sure that the old data stored that also is you know backward compatible with the new code
if that's what you meant um the account which holds our data what if it gets deleted or corrupted
if a user any xyz amount will that also get managed i mean yes but that's equivalent to saying
## [59:00]
what if uh i have hdfc bank may 500 rupees or you know 5 lakh rupees and hdfc bank database gets
corrupted if that gets corrupted i lose that 5 000 rupees but the probability of that happening is very low
and if the corruption does happen in fact it can happen in hdfc bank because they might be storing my
balance only in one database versus in case of solana it's stored in a thousand machines the full state is
stored in the thousand machines of thousand validators uh so there's a very low probability
## [59:30]
that all thousand of them have that specific field corrupted but if they do the logic remains
the same in the web 2 world and the web 3 world yes you will you know lose your money
isn't the data stored on solana blockchain immutable no it isn't um you can make it immutable
specifically when it comes to you know smart contracts uh by you know specifying
uh a field called upgradable set to false for example if you open the token program here
## [60:00]
um
if i open this in souls can i'll probably see it but there is this concept of upgrade authority which
if you don't see here it basically means it's set to null um
uh domains
basically in in this data there is a field called upgrade authority uh maybe this is the program data
account that's why we don't see it and not the program account um but if that program authority
## [60:30]
is set to null there is a way to make it immutable by default it is not immutable is you know the best
answer here okay specifically when it comes to accounts like uh where did it go accounts like these
it is not immutable but there is a way to make it immutable when it comes to accounts like these it's
generally not immutable which means you can change it uh but a lot of times these accounts are stored
by are owned by a smart contract you know that's what a program derived account is up and hence you
## [61:00]
know there is no easy way to change the data over here but we'll come to that when we understand owners
and the concept of pds um can be able to change any deployed program yes you can unless it's deployed
contract upgrade authority set to null so you can set it to null and then it's completely immutable
but by default it is not immutable which is again very different from ethereum uh where on ethereum you
know um smart contracts are immutable and they cannot change in solana they are not immutable by default
## [61:30]
unbreakable promise i i don't know what that is is program account for custom token
and how it stores users custom token info um that's a beautiful question that is exactly what we will be
covering in the next class class number four when we deep dive into the token program on solana is not
## [62:00]
something we're covering today but a short answer is yes there is a token program that you know stores
all of the custom token creation updation minting logic um how the data is finally stored is something
we'll be covering in the next class i will start with a poll do we understand that there are various
types of accounts that exist on the solar blockchain and you know um by default this account only stores
my native solana balance and a few other fields everything else that you see over here is stored
in various different types of accounts different addresses um that you know we can see on chain i can see
## [62:30]
literally here you know on explorer.solana.com i can reach the account that actually stores how much
jito soul i have so if i go to tokens here
and it as it fetches my notice it takes a lot of time for it to fetch you may pick
consequence custom tokens why because my public key only stores how much balance i have how much who is
## [63:00]
the owner of me and executable is set to know no the things that we saw in this curl request
these things right here it does not store anything around my custom tokens that is stored in various
other addresses for example my you know usdt balance is stored in a different address
not this one but let me see if i can quickly find it
## [63:30]
i can probably take it out from this uh transaction signature
but basically there is another account which is also known as the associated token account which is
you know this account right here actually stored user one has 20 dodgy and user one has 20 usdc and user
## [64:00]
two has 30 usdc it's very easy to reach this account um but my date personal user account is separate
how much dodgy coin i have is a separate account how much usdc i have a separate account how much usdt a different
user has a separate account how you reach these accounts is something we'll discuss in the next class
but all of this information is you know um spread across various accounts and not stored in my you know
## [64:30]
top level account ethereum it is stored in my that's also not true ethereum also some data is stored in my
account some data is stored you know in various places up but in solana all of the data of me
i have this one madland nft all of this information is stored in various accounts which all have their
own public key and all of them there is a data field where this data is stored
## [65:00]
where this data is stored where the madland is doing this madland
harkirathons 51 jito state sold so on and so forth
longer discussion that didn't need to be this long but do we understand that there are various types of
accounts that exist data accounts normal accounts smart contract accounts and you know
uh their uses use cases and why they're needed 87 after a long time after a long discussion uh we
will discuss the same slide next week um this accounts on solana is a slide that exists next week as well
## [65:30]
so we'll recap this next week moving on to the next slide for now the concept of the native token solana
ka sol ethereum ka eth and bitcoin ka btc what is the native token what is the concept of gas and why
should you buy ethereum why should you buy solana right now people say it's all speculation and you know
there is no use case of buying ethereum or solana but let's discuss uh is there a real use case um
## [66:00]
let's kick things off with the definition what is the native token i i think it's an obvious definition
a native token is the blockchain's built-in currency hard-coded into the protocol itself on solana
it's sol on ethereum it's eth it exists at the base layer you don't need to write a program to create or
transfer it every validator every node every piece of the network infrastructure understands the native
token that is exactly why when i asked it data for this account it literally returned to me these are
## [66:30]
the lamp ports that it accounts this account had this is the native token that this account has it did
not return me how much jito sol i had it did not return me how much you know cat coin i had but it did
return me how much lamp ports i had how much the native token i had the native token is the built-in
currency when it when we say built-in it basically means you don't need any smart contracts deployed
on chain the you don't need any data accounts deployed on chain siraf there's this field called
## [67:00]
lamp ports which represents how much soul i have so native token is treated very differently from you know
all the other custom tokens that you might have so i have native soul that is hard coded in the
protocol in the validator itself everything else that you see over here all the other tokens that
you see are not native tokens but custom tokens someone through the history of solana back in 2020
## [67:30]
created the bold token back in 2021 created the cheetos soul token in 2022 created the nimbus token but
soul token is present from the beginning and there is no need to for someone to deploy a smart contract
for you to see the soul token in here soul the solana native token exists at the blockchain level
every other token that you see is nothing but a smart contract or a data account that exists over here
## [68:00]
how it differs from a custom token custom tokens like usdc
are created by deploying a program or a smart contract on top of the network now this definition is true for
ethereum okay whenever you want to create a new token you deploy a new smart contract on ethereum it's a
little different in solana they only exist because the program defines their rules the supply decimal
transfer logic etc the key difference between a custom token and native token is the network itself
## [68:30]
doesn't inherently know about any custom tokens the way it knows about soul the network the code of the solana
validator understands soul understands lamp ports understands this is my native currency and you know
this the transfer of the native currency is done a certain way if i go to phantom and click on send
and select solana and you know send someone else 0.01 soul when i click on next and send the way the solana
## [69:00]
is sent to someone else is very different compared to how you know this jeto six soul or this nimbus
whatever or this bolt token is sent to someone else transferring soul is a system level operation
which basically means it interacts with a native contract on solana called the system program
versus while transferring a custom token involves interacting with a different smart contract or
## [69:30]
a contract called the token program we'll come to this program next week custom tokens can't also be
used to pay transaction fees you always need soul for that which brings us to a very important concept of
gas fees or you know priority fees or transaction fee on solana exists on solana exists on ethereum exists on btc
every blockchain is essentially a shared computer when you submit a transaction what does that mean
submit a transaction when i click on send when i select solana when i select an address and when i
## [70:00]
select i want to send them you know this month solana when i click on next and click on send
when i click on send when you submit a transaction you're asking every validator to execute the same
computation you're asking every validator verify the signature of this transaction ensure it was
signed by the private key of you know her kirat's wallet update account states update her kirat's balance
to be minus 0.01 sol update the other person's balance to be plus 0.01 sol run program logic the logic that
## [70:30]
you know my subtracts the soul from my account adds the soul to the other account without a cost mechanism
anyone could spam the network with infinite transaction and grind it to a halt if for every transaction that
you are doing be it sending your friend this weird token nimbus whatever if i send you know to a random
network a random address a hundred of these tokens when i click on send if there is no network fee then people
## [71:00]
will just spam the network right they'll start to send thousands of transactions if there is no fees
that you have to pay for every transaction in the web 2 world do you have to pay a fees for every
transaction no if you're in a to-do app and creating a to-do you don't have to pay every time you create
a to-do but on the solana blockchain if there is a decentralized to-do app every time you're creating
a to-do you do have to pay a transaction fee every time you're sending someone some soul you have to pay
## [71:30]
to pay a transaction fee every time you're sending someone usdc usdt every time you're swapping one token for
another if i go to jupiter and swap one token for another i have to send 0.1 soul i will receive 10.1 usdc
but i also have to give some extra soul to execute this transaction that soul is known as the gas
without a cost mechanism anyone could spam the network and hence gas is the pricing mechanism
that prevents this it makes every computation cost something every time you do anything over here you
## [72:00]
have to pay some small amount in soul which basically means if my account has zero soul or you know very
less amount of soul and some usdc in it i will not be able to send that usdc to someone else without having
some more soul in my account i will always need some soul in my account to pay as transaction fees
## [72:30]
whenever i'm doing anything with my wallet whenever i'm updating the blockchain state whenever i'm sending
someone this token or this token or this token i need to have some soul in my wallet if i don't have any
sold in my wallet i can't pay for the transaction fees i can't pay for the gas and my wallet is
effectively useless which is why you will find in my youtube videos a lot of times people paste their
private key a lot of times people paste their private key and they say yeah i don't have access
## [73:00]
to my wallet please help me it's a scammer they give you their private key you import their private
key here in in phantom and you find that this person in his account indeed there is you know let's say
a hundred a thousand usdc present you get very anxious you're like on youtube someone commented
their private key you imported that private key in phantom and you saw they have a hundred usdc
## [73:30]
so you're like let me take this out to my wallet because this is a private key is public
someone has publicly posted this private key on youtube so a lot of people can access this a
thousand dollars let me pull this out to my own wallet but as you try to do that it tells you that
there is no ethereum or there is no solana to pay for gas fees so you can't pull the thousand dollars
there is no solana in this wallet and hence when you click on send it will not let you send because
## [74:00]
it says there is no solana to pay for the gas fees so what do you do you first send some solana in
here yeah let me put 0.1 solana in here so that there is enough solana here for gas fee
and then may a thousand dollar then i will pull out this thousand usdc but what ends up happening is
as soon as you put 0.1 sol they snipe the 0.1 sol out and you know you lose that 0.1 so the thousand
dollars still remain over here i repeat how does this scam work there is a gas related scam that exists
## [74:30]
on youtube on a lot of my youtube videos you will see people have pasted their private keys or their
pass phrases you as a naive person might copy their pass phrase import it in phantom and you will see
that person has a thousand usdc but they have zero sol but they have very less sol so as soon as you try
to take this thousand usdc to your own wallet you will not be able to because it will say gas fee
pay karnikale enough paisa nahi hain so you will put some sol in here so i will put some usdc as soon
as you put some sol in here they snipe that sol out because they also have a constant bot running
## [75:00]
that's you know listening to every transaction happening over here as soon as 0.1 sol comes they pull it out
the thousand usdc stays over here that's how they scam sol from you or you know scalp a lot of
sol from you why because every transaction needs some solana to be paid as gas fees there are various
types of fees the simplest fees is the base fee which is like the simplest one which is what you usually
pay which is every signature on a transaction costs a flat 5000 lamports that's 0.0005 sol most
## [75:30]
transactions have one signature so the base cost is 5000 lamports most of the times this is what you're
paying for transactions if i go here and you know do a simple transaction of sending a different address
0.01 sol this network fee that you see most of the times will simply be 5000 lamports or 0.00005 sol
## [76:00]
but from time to time it makes sense to tip the validator to give the validators a little bit
extra soul to take your transaction and put it in the front on you know include your transactions
especially when the network is very busy when the network is very busy there are a lot of transactions
coming in you want the validator to choose you to take your you know transaction and hence
if you want you can actually introduce a prior priority fee on top of the base fee
## [76:30]
that base fee is usually 5000 lamports per signature what is a signature basically if you
send money from you know here to here you have to sign the transaction there is one signature but a lot
of times there might be two three four signatures based on you know how complicated of a thing you are
doing or how many signatures you need how many people need to sign the transaction for every
signature there's 5000 lamport flat fee but a lot of times there is a compute fee that you have to pay
## [77:00]
a lot of times this is not enough incentive for the validator to include your transaction it's not
enough soul for them half of the soul gets burned half of the soul goes to the validator
the validator will not pick your transaction if you're just paying them this much a lot of time if you
know there's a lot of transactions coming in and hence it makes sense for you to give them a priority
fee which basically is care i am willing to give you some one lamport per compute unit basically you
## [77:30]
have to understand the concept of compute units it's not a fixed fee priority fee that you give to the
the validator validator you have to say this is the 0.805 is the base fee i will give you another 0.1
soul please include my transaction no what you tell the validator is this is my compute limit which
## [78:00]
basically means this is the maximum amount of compute that i will use for my transaction for a simple
transaction like this sending soul the compute limit needs to be really low because this doesn't involve a lot
of compute in one place you have to minus on the other place you have to plus not a lot of lines of code that
you have to run to you know execute this transaction sending someone solana is simply minus my account
so when you click on send here when you click on send here the compute units that you need which means
## [78:30]
the amount of computation that you need to do at the smart contract level is not a lot and hence you can have a
smaller compute limit compute limit compute limit that if my transaction takes less than these many
compute units let it pass or let it fail many things i said so let me recap everything whenever you are
sending a transaction on chain you have to pay a fee for example i am on this specific you know i am trying to send
## [79:00]
0.1 soul to a specific address whenever i am on this page and i click on send whenever i am doing this
there is a network fee that i have to pay which in this case is you know it's showing you the fees in
dollars but it's actually the fees is in solana the base fees is 5000 lamports or you know whatever that is
## [79:30]
0.00005 so if you want you can specify priority fee i am allowing you to take more money from me
but the way you specify priority fee is not as simple as you know one soul is my priority fee one
soul is too much priority fee to pay but you know whatever 0.01 soul is extra priority fee that you can
take that's not how you specify that's not how you specify priority fee the way you specify parity fee
is this transaction that i am sending this transaction i am putting a compute limit of
## [80:00]
two lakh compute units on it what is a compute unit every time a plus happens a minus happens linux level
pay whatever computations happened in the smart contract will give you the net amount of compute
that you ended up using if there is a for loop jaha pe boh zata jse hori hai the number of computes
unit units your transaction will take will be more if there is no for loop that is happening the number
## [80:30]
of compute units will be less but sorry why am i looking at that camera this is the camera
but you can give it a compute limit the transaction that i am doing is a very simple transaction so it
will actually take much lesser you know to 2 000 compute units but you know let's say you set the limit
to be more than this to fail the transaction but if it is less than this then i will pay this much
priority fee per compute limit or per compute unit 100 lampouts or you know let's say one lampout i will pay
## [81:00]
one lampout per compute unit and this is the compute limit that i have which means
itne se zada agar compute units use hoongi me transaction to transaction ko fail karte na
that's how you specify that this is the priority fee that i am willing to give in this transaction
## [81:30]
what will the priority fee become in this case compute limit into fee per compute unit so that's
whatever yeah 200 000 lampouts okay on top of the base fee i am willing to give this much priority fee
now when the validator looks at your transactions they'll be like okay i got a base fee plus this
person has a compute limit of this much and per compute limit he's giving me this much so i will get
these many lampouts i repeat i will get these many lampouts aisa nahi hai if this takes only 300 compute
## [82:00]
units i will only get paid 300 into one i will get paid compute limit into fee per compute limit which
is 200 000 lampouts now that is enough incentive for me to include this transaction and hence the validator
might include your transaction if they feel like the priority fee makes it worth it so there are a few
examples that i have in the next slide uh
## [82:30]
this one right here
there are two transactions that i am showing both of these are my transactions in one transaction
i simply sent you know solana 3.4 solana from one address to another very simple transaction sending
3.4 solana from this my address to a different you know let's say my address here notice how many compute
units did i consume only 450 meko 450 he compute units use carnipari because it's a very simple transaction
## [83:00]
what is a compute unit whatever happened at the smart contract level which was you know my account balance
got minused by some number someone else's account balance got added by some number and you know
then the program returned that took only 450 compute units but the priority fee that i paid was 0.0049
sol on top of the base fee of 0.00005 sol if you add 0.000049 sol with the base fee which was 0.00005 sol
## [83:30]
the sum is equivalent to 0.00005 for sol which is the total fee that i paid the total fee that i paid
was the base fee 0.00005 if you add that with the priority fee that i paid 0.0049 the total fee that i
paid for this transaction is this much however for a similar transaction here where i sent you know
## [84:00]
where i did something more complicated here basically i sent usdt from this account to this account not sol
but usdt the compute units that i ended up consuming were 29 000 the fee that i paid was still this much
because i did not include any priority fee i did not think that there is priority fee also
so i did not pay priority fee because this was at a time when you know the blockchain network wasn't as
active but when i did this transaction the blockchain network was very active and i ended up paying this much
## [84:30]
in priority fee how was the priority fee calculated it was calculated based on what was the compute limit i
set to this transaction into the amount i was willing to pay per compute unit you can track both of these
things you can track both of these things you know uh maybe not on this explorer but on the other explorer which is
explorer dot com if i go here
## [85:00]
compute
uh transaction
one second i set now how what is this ui will come to eventually but
## [85:30]
this is what i set as the compute unit key limit maximum isada compute mira program my transfer my
transaction shouldn't take this is what i set as the uh amount i'm willing to pay per compute unit if you
multiply both of these the amount that you get is
0.0049 soul that was the priority fee that i will i was willing to pay on top of that i paid 0.0005
## [86:00]
which is why the total fee that i ended up paying was 0.004.54 for a different transaction
we saw i did not pay any transact uh transaction fee uh any priority fee i simply paid the base fee of
0.0005 so some cases you just pay this some cases when you feel like the network is active you can set
whatever compute limit you want i mean compute limit limit 1.4 million that's the maximum amount of
compute limits any transaction can consume but you can put whatever number you want here if you're willing
## [86:30]
to pay two solana per computer that's your way if you really want your transaction to go in there
you can pay a hundred soul in fees also sometimes people pay 12 soul as priority fee of one transaction
if you talk to validators they will tell you okay they got tipped a thousand soul to get a transaction in
there are various reasons why someone would want to would want to tip that much for a transaction but
people do from time to time people do tip two soul five soul ten soul thousand soul
## [87:00]
as just a tip for a transaction just to make the validator or give the validator enough incentive to
include the transaction and how do you do that it's not as easy as specifying a single number you specify
two things the compute limit for this transaction which means how much compute does this transaction is
is this transaction allowed to uh you know uh execute or consume uh if the number of compute units
it took is more than this the transaction fails if it's less than it's then it succeeds
## [87:30]
and how much am i willing to pay per compute unit when you multiply these two numbers you
get the priority that the user is willing to pay do we understand the concept of gas
priority fee is something that's you know relatively recent um but the base fee is something that's been
out there for years the base fee is something that you've we've always sort of paid and priority is
relatively newer in which you can you know specify how much extra you're willing to pay to the
validator to get your transaction in the validator most probably will you know sort the transactions
## [88:00]
based on priority fee and the more the priority fee uh the the higher the probability that they're
going to include your transaction 88 percent anything specific in q a before we
we proceed to uh we'll see which slide to proceed to but i look at q a explain compute units
how do backpack recent doing recently about gas fee okay a few questions compute unit specifically has
## [88:30]
nothing to do with gas fees compute unit has nothing to do with gas fees any transaction that you send on the
the solana blockchain if i go over here click on send and you know send someone 0.01 soul for every such
transaction and i click on next and send the compute limit by default is no luck two lakh is the compute
limit which means okay this transaction when it is executed on chain when on the blockchain there is a smart
## [89:00]
contract that executes and runs this not more than two lakh compute units should be used
how is the compute unit that is used calculated it's based on the lines of code that ran how computationally
expensive that line of code is if the smart contract is just doing arithmetic then it's you know probably
30 30 40 uh compute units per line and if there is a hundred lines that have run that's three thousand
four thousand um compute units that were used every time you send a transaction you can specify
## [89:30]
this is this is my compute limit this is a very simple transaction it will not take two lakh compute units but
you can specify phantom doesn't give you away but generally there is a way that you saw you know over
here as well you can specify what is my compute unit for this transaction the maximum amount is 1.4 million the
## [90:00]
minimum you know or the default value is two lakh compute units when you specify this you tell the solana
validator that is running your transaction that if it has compute units then only succeed
this transaction otherwise fail this transaction how is a compute limit calculated i think this is more of a
linux concept that it's calculated the way you know linux calculates how much plus minus multiplication
for loop whatever you're doing you know uh how much compute does it uh take which means you know how
## [90:30]
much time does it take on your memory to run on your cpu turn how do wallets fetch all coins i have how
do i know which coins i own is there a particular rpc call yes and no that's a great question um the answer
is there is an rpc call get token account by owner um but it is a very expensive rpc call which is why it is
blocked by a lot of rpcs um and you know you have to get on their better plan to be able to actually get
that uh to be be able to execute that uh you know uh transaction um or whatever rpc call um but there is
## [91:00]
a way around it uh which is uh you know you can send uh you can also send a transaction that actually checks
and compares that in this specific field and you know that is like 32 bytes from the beginning if
at 32 bytes from the beginning you have that specific users publicly in an account that most
probably means that's a token account that is owned by them and you know that's how you get it
but this is a very difficult thing to generally find out and most wallets either index the blockchain to
## [91:30]
be able to see how many tokens you have or you know use that that expensive rpc call which is you know
get token accounts by owner which mostly will work but some rpcs sort of block that transaction
why the microsoft normal account whose owner is the token program why is it a pda that's a beautiful
question again uh there's a very good answer to this that is now skipping my head but yes the mint
account is a normal data account and not a pda i have had the same question in the last cohort
## [92:00]
thought of the question before the class and then found an answer to it now i've forgotten
what could be the reason k the initial account is
i think
no that is not a good reason the reason i was thinking was k the same question can be applied
to via smart contracts when you deploy a smart contract why is that not a pda to some other
program or you know the bpf program and the answer there is you want to upgrade it from time to time and
## [92:30]
hence you know you need the private key for it i was thinking is that true for mint accounts as well
but i think the mint account private key becomes useless once you deploy the contract um i could be
wrong but i think that is true i'll find you know the exact better answer for this if you google you
will find it i've that's what i did before the last quote as well but there is a good reason for it
if i tried with a transaction exceed the compute limit then transaction fails the basic it will not be
refunded uh you still have to pay the fees even if your transaction fails because you use the compute
right um you're still supposed to pay the fee um why the number is so weird uh okay you asked the
## [93:00]
last one also i did not answer and i don't know i'm sure there's a good reason for it we can google
and find out why are you focusing on the cohort uh this is the simplest one the most active one right
now not the simplest one the most active one right now which is why you know that's what we're
focusing on the in the cohort what is rent epoch in data um it is something that was used before
and is useless now um it represented um you can either put x soul um and you know uh if you're
storing three mb of data on chain you have to store three soul um but if you store less than three soul
## [93:30]
let's say you store only 1.5 soul then at every rent epoch that's like every few epochs or every few
seconds um it would take some from you as rent um that whole mechanism is useless now and is is not
used anymore which is why rent epoch is like a depreciated field but when swana was introduced
if you wanted to store data on chain you could either store x number of soul and then that data
will be on chain forever or you could store less than x number of soul and then every rent epoch
it would take some soul from your account that is what the rent epoch field meant back in the day
## [94:00]
and now it's a useless field um the hdb request that you send for the second account it has custom data
but why is x is executable set to false it's not necessary if you have custom data it's a smart
contract all right um that's exactly what i was showing here um okay you might you have the smart
contract code in an account that is executable is set to true but every smart contract needs to also
## [94:30]
store some extra data on scene that is normal data accounts or you know normal account data where is
executable is executable is set to false that is why um is executable set to true for the first account
and false for the second account because the second account does not store any code but actually stores
some real data uh you know on chain all right uh two more questions then i'll proceed um if i only
have usgc but not sold can i pay gas and usgc for usgc transaction the answer is no um there are some
people that have tried some variation of this of gasless transactions or you know pay you without
## [95:00]
soul uh using usgc but generally the answer is no uh you cannot pay in usgc you can only pay in soul
you will need the soul token to be able to transact on the stana blockchain who receives this gas fee uh
half of the gas fee gets burned but level literally supplies and half of them goes to the validator um
why does half of the slana fee get burned to you know make sure okay over time the amount of solana
goes down um so there is incentive for people to buy more and more solana if today the only way to
## [95:30]
buy a house in noida becomes you have to go on chain and bite on solana people will have to buy soul
that is what provides utility to soul if there's a lot of economic activity on soul the blockchain um
there are a lot of people will buy solana because they have to pay their transaction fee
in soul right and if every time they're paying a transaction fee some of that fee is getting
burnt um then you know the upper the supply of solana can go down over time um and if that happens you
## [96:00]
know the the value of the token will go up and up more people will be wanting to buy but the supply
of soul will keep on going down because half of the soul will get burnt and half of it goes to the
validator the validator could just you know do whatever they want with it um but the one that
is burnt is sort of gone forever and you know that soul can never be used again it's it's like burning
you know a real note of uh inr can you give extremely hard to build the press okay i think i answered
## [96:30]
this which is like a uh uh an indexer on solana uh uh in priority fee how the writer can put the
transaction forward there are very less possibilities in that same block i mean the same writer will help
the transaction other transaction as well or whatever help forwarding transaction or will this split the tip
no so if there are not enough transactions to fill a block then it you should did not need to pay the
## [97:00]
priority fee if you have paid the validator will keep it um but if there aren't enough transactions
and a lot of activity on the slana blockchain you don't have to pay priority fee even if you pay just
the base fee the validator will include your transaction every transaction will go to just one
validator to just one block um it might be broadcasted to two three validators uh you know
the way blocks are created on solana is very different from how they're created on btc uh btc may you have
## [97:30]
to solve a puzzle solana there's a leader schedule which validator will be the leader at what slot
um and hence it is very predictable who is going to land your transaction um so your transaction is only
forwarded to them and then maybe one or two validators that come after that if the first validator is
able to include your transactions the next one won't if the first one is not able to include your
transaction then the next one would if that is not included in the next one would um and if that one
is not also able to your transaction is dropped um so there will no be there will never be a competition
## [98:00]
amongst two validators to include your transactions and there will never be a case where they have to
split the gas fee amongst them um transaction version legacy um and v0 and you know there's a new one i
think i don't know if v1 is a v0 and v1 here i think um is basically uh in the end every transaction
is a bunch of bytes right um the format of these bytes has changed over times there was only one type
of transaction up until 2021 in 2021 they realized that we might need various variations of transactions
## [98:30]
you know version one version two version three and hence came this concept of transaction version it
basically means how the transaction is serialized is it serialized using the format uh the legacy
format how it used to be done up until 2021 or is it serialized using you know the v0 which is the
the better uh way to serialize transactions more compressed so on and so forth uh so when they
say transaction version they basically mean which one of these transaction versions which there might
## [99:00]
be a v2 a v3 a v4 over time but right now there's this legacy transaction v0 transactions which are the
two types of ways you can serialize your transaction to bytes of the legacy way how it used to be done in
2021 and a new way that was introduced after 2021 and you know you can decide if you want to
serialize your transactions in the legacy way or in the new way that's what legacy over there means
one on one one solar eth account can have only one account of each token uh
## [99:30]
yes i can only have 500 of this token i cannot have 300 and 200 of these tokens
this account may i can only have one you know type of these tokens that is correct uh
how to check out the chain is busy there are a bunch of ways um simplest is there are a bunch
of rpc providers that give you you know get current gas fees card cake function that you can call
and they'll give you the best you know priority fee that you should include right now they'll handle
## [100:00]
a lot of this for you uh which is basically done based on the other priority fee so they constantly
calculate what is the priority fee that other people are paying and they let you know okay you know
if you want to land a transaction right now this is probably the priority fee you want to put
all right uh a bunch of other questions that i'm happy to answer as soon as
we finish a few more slides we're already close to two hours um okay there are a few more slides here
i would like to focus on custom tokens is something we'll do soon in the next slide in the next class
## [100:30]
with this is exactly what we're going to discuss um i'm going to discuss there are a few slides that i've
skipped and you know i'll come to them at some point um gas fees we understand this we can understand the
next class is sort of important uh but you know a little more technical and i think we've done a lot of
deep technical new things today um let's try to understand a little more uh slightly uh obvious thing
## [101:00]
which is stable coins on solana we understand a little bit there is this concept of custom tokens
i will teach in the next class okay you know other than the native token there is also custom tokens
that you can create on every blockchain on solana in my solana wallet i have the native token i also
have a bunch of custom tokens stable coins are custom tokens that are pegged to a currency which means
their value is almost always equivalent to a currency like us dollar inr or even gold i mean you can think
## [101:30]
of you know a gold stable coin as well whose value is pegged to the gold to one ounce of gold or whatever
how they remain pegged is super interesting and what we'll understand next but if i have a wallet in
which i have you know um in this wallet i have 58 usdt and 371 usdc um that means this amount this 371 usdc will
almost always always be equivalent to the dollar value of 371 close to that the 58 usdt
## [102:00]
irrespective of where the price of solana goes the price of sunana could you know fluctuate a lot
and hence this dollar value fluctuates a lot if i have 0.0393 37 solana uh i might have four dollars today
the us dollar value of it might be four dollars today might be six dollars tomorrow might be one
dollar after that but the us dollar value of this much usdt almost always remains very close to
## [102:30]
the amount of tokens that i have if i have 371.37 usdc its dollar value is very close to 371.7
how that happens is a good question um how these were created is a good question and why are these
some of the biggest
coins in terms of market cap bitcoin is the biggest ethereum is the second biggest third one is usdt
## [103:00]
bnb is the fourth biggest xrb the fifth biggest usdc is the sixth biggest stable coin or you know
not even stable coin sixth biggest coin on coin market cap
so there is some specific cool use case they're solving k the market cap of usdc is even bigger
than that of solana even bigger than that of you know tron or whatever other dogecoin these blockchains
that exist what is that use case what exactly do stable coins we understand what they solve it's
very obvious what they solve if you want to get paid a salary in you know by a crypto company you
## [103:30]
would want them to pay you in solana in usdc or usdt not in you know the sole token or whatever
or the btc token because the price of btc and sole goes down and up versus the price of stable coins
remains the same question is how do they work and you know stable coins and you know how are
they always pegged to the dollar and the answer is initially right now there are like 185 billion
dollars worth of usdt that exists in wallets like these for example i have 58 usdt but in totality
## [104:00]
there is 158 billion usdt that exists on chain some exist on solana blockchain some exist on ethereum
blockchain some exist on polygons or and so forth but total
the question is how did it get created in the first place i might have gotten it from a friend i might
have swapped from solana to usdt where i came from but how did the first usdt on chain come on
## [104:30]
the answer lies in how usdc is created anyone can send greater than equal to 100k usd to the bank
account of usdc people the parent company of usdc circle you can send them 100k and they will create
new usdt dc and send it to your son address so from your bank account let's say your hdfc bank account
you give 100k to circle you know chase bank account or jp morgan bank account and you also give them
## [105:00]
your solana address they will create new usdc and send it to your wallet address that is how over a
time 185 billion dollars of tether or usdt has been minted 70 dollars worth of usdc has been minted over
a time usd and usdc as a bada high on chain by people actually giving them their us dollar usd and
minting usdc in return this way the new usd that is minted is always backed by real us dollars
## [105:30]
if they have created a 100k usdc and put it on chain given it to me in my wallet and from my
wallet i can send it to a different friend of mine i can swap it for solana which basically means i'm
taking solana from someone giving them usdc it might spread across the blockchain it might spread
across 100 a thousand ten thousand wallets but the 100k usdc irrespective of how many people it's
spread amongst is always backed by the original 100k us dollars that's present in a circle bank account
## [106:00]
that is why its amount sort of remains very close to one dollar over here the reason is if someone
starts to sell it at 0.99 0.99 0.99 0.97 someone quickly buys it from them for 0.97 and immediately
you know arbiteurs it with circle back to one dollar circle is always willing to take 100k usd
usd dollars give you 100k usd c you can always give 100 circle 100k usd c they will return you 100k usd
## [106:30]
dollars so circle is always backing it one to one if you give them x number of usd c they will return
you x usd dollars if you give them x usd they will give you x usd c so because there is someone who's
always willing to back this one to one if on chain ever the price goes up or down arbiters come and
they you know they take advantage of this arbitrage they buy it for cheap over here sell it to circle
or they buy it off for one dollar over here and sell it for 1.01 dollars so if there is ever that
## [107:00]
the price is moving up or down which it does like if i click over here notice you know you have to
it looks like one over here but if i go to coin market cap and open usdt it's not necessary that
price is one it is close to one it remains very close to one but it does fluctuate open nature a
little bit because as soon as it starts to go up someone comes and buys usd c from circle for one
dollars and sells it over somewhere at 0 1.01 dollars and the price goes down so as the price goes up and
## [107:30]
down people or arbiteurs come and you know bring it back to one dollars because there is always
someone who's ready to buy and sell at exactly one dollar so hence if the price goes up or down even
by a little bit someone comes and you know closes that arbitrage on one side from circle on the other
side where the price arbitrage exists if you ever want to get by the dollar for usd c you can transfer
## [108:00]
usdc to circle bank account and they will you can transfer the usdc to circle to their salana address
they will burn those tokens so they will remove those tokens from the supply over here they will
return you the us dollars they will create a new usdc send it to your address if you return them the usdc
they will burn that usdc that means this amount will go down over here and they will return you the
original usd in your account that is how stable coins work currently 185 billion dollars of usdt
## [108:30]
70 billion dollars of usdc is mounted across multiple chains this is what you can see over here
a good question to ask at this point is sir kirath if they are putting their money in a bank what if
this bank goes down what if you know hdfc bank goes down today uh or in this case you know wherever
they keep their money goes down and the answer is if the money if that does happen yes usdc starts to
dpeg um and it price starts to go down this is exactly what happened in 2022 when silicon valley
## [109:00]
bank or svb went down and you know i think this was here only notice the price reached 0.99 or
probably even lesser you don't see it but it reached 0.7 and the reason it happened was because
silicon valley valley bank collapsed temporarily
two days ago there were speculations everyone's money in svb will go to zero in fact my friend also
had his funding of his company in svb all yc companies have their funding in svb it's the
popular bank that yc you know promotes to keep your funding in so all yc companies were panicking
## [109:30]
and even usdc circle had like 30 of their funds over here so usdc started to depeg but then eventually
the government bailed out uh silicon valley bank and then you know it went back up to you to to one
dollar but the point is they are just backing this in real world bank accounts and if the bank accounts
fail then of course the price of usdc will also go down or you know it will not be able to hold the
peg that it is holding right now when i go to jupiter and convert usdc to usdt is new usdt being minted
## [110:00]
and old usdc being burnt when i go to jupiter and i want to swap you know 100 usdc for 100 usdt let's
say what happens the supply of usdc will you know go down and the supply of usdt will go up or something
else will happen so the answer of course is uh it's not like it's getting burnt or it's getting
## [110:30]
minted uh it's just going from one person to another when you go over here and you click on swap
what happens is someone else on the other side was wants to convert his usd to usdc
and you cannot want to convert usdc to usdt so you give them the usdc you take from them the usdt so
there's a transfer that happens between two parties it's not like this usdc got burnt and this usdt got
minted um are stable coins multi-chain the answer is yes you can also give a 100k usd to circle and
## [111:00]
ask them to give you 100k usdc on ethereum or on base or on monad for example if you open phantom
ever this is one wallet of mine that shows i have 2600 usdt on the sonana blockchain this is another
wallet of mine that shows me i have 245 usdc on the base blockchain so usdc and usdt are multi-chained
and you can ask when you're giving them 100k usd you can ask them to you know dispense usdc on solana
on ethereum on monad on base on polygon whatever blockchain you want the usdc on can i move assets
## [111:30]
from one blockchain to another if i have 100k usdc here in solana can i send that over to my ethereum
wallet um the answer is yes if that happens to bridges which is a very complicated sort of a
discussion we can get into we are very late uh we won't have enough time to dive deeper into bridges
today um but yes there are like very common bridges uh cc tp cctp uh circle has a fairly common bridge
## [112:00]
that lets you you know basically burn 371 usdc from sol and mint 371 new usdc on ethereum um
this only works for usdc but there are like other you know uh bridges like mine finance or wormhole that
let you burn solana on one blockchain or you know send solana on one blockchain and redeem ethereum on
the other blockchain how it happens is a whole different you know technical discussion um but uh
## [112:30]
there are you know bridges that let you swap from one blockchain to another for example i can go over
here and you know convert 100 soul to 4.47 eth on the base blockchain 100 soul on the swana blockchain
to this much eth on the base blockchain how it happens is not as easy as you might think
it's like a whole different
## [113:00]
locking and locking mechanism that happens that we can get into uh but that's a high level of you know
bridges and hopefully stable coins are clear okay you know they're just custom tokens that are
somehow backed by us dollars because anytime a new token is minted there's actually us dollar real
us dollar that actually reaches a bank account before that token is minted and hence if there is
currently 178 billion dollars of usdt in circulation across various blockchains there is literally 185
## [113:30]
billion dollars sitting somewhere in fact there's probably more because when circle or usdt receive
this money they're earning three four percent yield on it every year that they don't really pass
down to you and hence you know they're the best business in the world people have given them 185
billion dollars to do a very simple thing mint a token on chain and in lieu of that 185 billion dollars
but just by keeping this in their bank account they're earning you know four or five percent yield
which is like a great business without any uh without any risk because if you have this much
## [114:00]
use dollar in a bank account of course you'll be able to you know risk free earn four or five percent every
year cool that is what bridges are a few things i wanted to cover i couldn't uh include uh i mean this
we should anyways cover next time transactions and instructions um by small you know technical thing
and yeah this we anyways weren't going to cover today um so anything we didn't cover is transaction and
instructions um we will cover that in the next class the very subtle difference in what those are
we sort of understand what our transactions if i go over here and click on send or swap i'm sending a
## [114:30]
transaction to the solana blockchain um an instruction is something else uh we'll understand that in the
next class did we understand the concept of stable coins do we understand everything else that we've covered
today primarily what we covered was the various types of accounts on solana we'll dive deeper into
into this as as time goes by and mostly this will get very clear when by the time we reach this slide
which is you know uh a canva presentation that we'll come to eventually um where we'll dive
## [115:00]
deeper into the various types of accounts obviously what we need to understand is
three types of accounts there are four types of accounts or more technically five types of accounts
but obviously just three data accounts user accounts and program accounts obviously we'll
understand three or you know we'll just assume there are three types of accounts eventually
we'll think we'll see there are more types of accounts that exist on the solana blockchain
that's probably the most difficult slide for today other than that it was like gas fees which you know
i think some of you already knew um then stable coins which probably was an interesting discussion
for a few um 91 percent is good 88 is not great i'm going to open q a if you have any questions
## [115:30]
related to today's class happy to answer them um but other than that the class is done if you
want to feel free to drop off if what if hdfc bank mint usdc without any physical money transfer how to
verify for each minted usdc physical transfer the money is done there is no way for you to verify
especially for usdt um usdc does share proof of reserves from time to time um usd is a little more
## [116:00]
shady that way um the proof of results aren't the best a lot of discussions on it um but uh yeah you can't
really yeah some of them some stable coins share proof of reserves 30 is in this bank 40 is in
treasuries 30 is in gold whatever um but usdc usdt doesn't do that um from the last time i you know
read about it uh you're just trusting them unfortunately suppose you have a normal account
owned by system program we can send transaction using private key but you but you just said mint
## [116:30]
account private keys of no use yes that is because um this so my question is the user of private keys
defined inside the program it is owned by that is a hundred percent true inside the program there are
if checks here if this transaction was signed by this account only then send money from a to b so in system
program if you open the code of system program solana um github
## [117:00]
you will see oh uh
sbl token
## [117:30]
um
solana program library let's see if there is a variation of system program here
i think the system program is part of the solana client itself which is why we probably don't see
it here
## [118:00]
there we go
i'm just trying to show you that specific line of code that checks
## [118:30]
if it is a signer but if not here i'm sure we can find it in the token program so let me just show you
there uh that is a good question actually uh token program if you oh okay it's now owned separately
program source if you look at you know instructions.rs or processor.rs you will see
from time to time we check
## [119:00]
if this is not signer then we return an error so in a smart contract if you have signed something
and sent a transaction and if you have not signed something in center transaction it will check have
you signed it or not and if you haven't signed it it will not you know in this case
validate owner is a function that is used a bunch of places but let's see if we can find you know
a different place where it is used so there's like a high level validator
## [119:30]
owner function that they use uh but basically in you know the simplest of the things for example
process transfer when you're processing transfer from one person to another
you need to make sure that those people are initiated they have signed the transaction
that code is actually written at the you know smart contract level um
hopefully that answers your first question is there any preference of always talking about user duty
i have no idea why one is better than the other circle seems a little more legitimate but usdt is
more adopted for whatever reason um how can we know circle is one one to one again uh there's no easy
## [120:00]
way to know but i think circle does do proof of reserves but usd doesn't uh how long is it decrash
so luna was not really backed by anything luna was actually backed by their own you know token luna was
the token and they had whatever their stable coin uh which uh i'll which is basically a category of
stable coins called algorithmic stable coins which are not backed by us dollars but backed by algorithms
## [120:30]
traditionally they've never worked uh and the same thing happened here what ends up happening in them
is they're backed by a token created by the same foundation so they have a stable coin the stable coin is
backed by another token created by the same foundation and if the second token's price drops too much
there's not enough collateral to you know cover everyone's deposits which makes people people
sell their us this their stable coin which causes the price of the other thing to go down and it just
keeps on happening it goes in a death spiral that's exactly what happened in luna um and has happened
## [121:00]
with many algorithmic stable coins in the past uh which is why people say you know i think stable coins are
not the right answer to stable coins it's you know actually bad stable coins um can anyone send rpc call
to get data like balance and transactions yes and if they're expensive how sites like slana explorer are
letting it for free uh the i mean slana explorer will rate limit you at some point they're not expensive but
again you need to run rpc servers um to be able to run these transactions uh now the foundation foundation
## [121:30]
is doing it for us and it's probably very easy for them to do because uh you know they can run full
nodes because they have a lot of solana it's like easy for them to run a bunch of nodes uh and you know
it's not very expensive to you know support a website like explorer.com when people are coming and
getting transactions it's not that expensive uh to send rpc calls yes if you send them at scale that's
a different question then you have to you know you will get rate limited by the default endpoint of
solana you'll have to you know get your own rpc server or rent it from helios or someplace else
## [122:00]
half of the gas is burned in sol is the same in btc if true the number of btc can exist
is limited like unlike sol so what happens when btc is burnt every transaction
the same is true for sol the same for btc both btc and sol are inflationary or ethereum are
inflationary because a lot every time a block is created the validator gets some reward the same is
true here in solana ethereum and in btc the way the new btc sol and ethereum are created
is by when validator validates a block some newly created solana is given to them some newly created
## [122:30]
btc is given to them at the same time if there's a lot of activity then there's a lot of solana btc
ethereum being burnt which is why there's always a balance between is ethereum inflationary right
now or deflationary but there's a lot of activity because solana you know whatever nft came or you
know back in d5 summer 2021 ethereum did become deflationary because there was so much activity
there was so much ethereum being burnt okay the new ethereum that was being created to validators
## [123:00]
was less than the amount of ethereum being burnt so it can become deflationary from time to time that
is a great thing because if it does become deflation you know the amount of ethereum over time goes down
and then the price should go up because there's less and less ethereum to buy uh available in the
market uh your question might be that if it's zero that will not happen uh at least based on the math
right now it's mostly inflationary uh if it does happen that a lot of activity becomes deflationary you
can always change this okay you can always decrease the base fee the priority fees and so on and so forth
## [123:30]
or you know the amount that is being burnt how backpack drives eth worlds i don't get it correct
for backpack before any other phantom so backpack might have a separate derivation path uh you will
find that in the code base why would they choose a separate derivation path i mean you know i can't
think of a good reason you know that's the one that they've used um but generally if you're a late
entrant to the wallet market you should probably follow the ones before so but i think so i think
backpack was first to support ethereum yes ethereum was not on uh phantom it was first on solana on
## [124:00]
backpack and then came on uh phantom uh which is why you know they probably should have uh used the
same derivation path as metamask seemed like they didn't uh you know let's just probably state that
way since uh how investor on a profit in stable coins uh yield is the only way uh which is you know
people borrow your usdc and you know you earn a three four percent yield on it uh what is the hack on
those 14 sole accounts whose private key was sent in chat you tried to pull out in the last quote
## [124:30]
i forgot what this is uh what was the hack on the 14 sole account whose private key was sent in chat
and you tried to pull out in the last cohort oh i think i remember this okay we were able to import
a private key which had 14 so like 1400 dollars or whatever but so i could see 400 here when i tried
to send it wasn't sending it to me the answer was that specific accounts owner was not the system
## [125:00]
program but a different account um we haven't yet discussed what our owners um but to be able to send
soul from one account that account needs to be owned by the system program if you're using the
send functionality here um the send function over here calls a function on the system program
but that specific account was not owned by the system program it was owned by a separate program
it was still very weird as to how that user was able to brute force the private key of that account
## [125:30]
but since that account was not owned by uh the system program its private key was basically useless
uh if there's no counterpart able to swap ugc from uct how does the transaction still happen
yeah that's where you have to understand the concept of amms um which will come you know when we
reach d5 that's not just true for you know usgc usd that's true for any two tokens um but uh there is an
answer over there and the answer is uh oh boy so here is a clear arb you can convert this much jupiter
## [126:00]
usdc to 100 usdc and you can probably go to the jupiter guys and send them 100k they will send you
100k usdc uh 100k of this jupiter usdc which you can immediately convert to this much so you can make
like a four percent on this specific stable coin of you know g usdc um because you know it's a stable
coin it should be at one you know dollar it's currently trading at whatever 1.03 uh which is
## [126:30]
slightly higher than one so here is a clear arb opportunity to make money from you know whatever
uh jupe usdc which is like a new stable coin that came uh by the jupiter guys uh anyways what was
the question um yeah if there's no counterparty available you have to understand the concept of
amms there is always counterparty available when there are amms but what are amms is something we
need to discuss eventually uh the same question can be asked if what happens if there's no counterparty
available on zerodha but that is right because there's this concept of order books and similarly
## [127:00]
on chain there's this order book or this concept of automated amms which they are we'll come to
them later um suppose you have a normal account on my system program can start using private key
but you just said mid okay answer that one um what is the other questions questions question question
a bunch of this can i do videos there are if you're videos from go to i'm happy to copy them
over to a new folder here what there is no one okay answer that one um
why is the next class based on at a creation cli that is correct uh why please check this and give
## [127:30]
me feedback uh i'm sure it's great it's a very simple product i would strongly suggest to to build
something slightly more complicated uh i understand burning for soul or eath because there's no
but because there is no not limit to how much these tokens can exist but it's not true for btc
no there is a limit for all uh soul eath uh actually that i think that i think that is true for soul but
there was some thing i read okay but i think that is true for all of these you know uh tokens uh
## [128:00]
at least for eth it is okay there's a limited supply it's i think the same is true for soul i
could be wrong pretty sure that is i think every blockchain always has a limit to the max amount of
tokens that you can uh you know mint um otherwise no one would if if the if the that number is unlimited
and that's a problem right um is there are there any standards to reduce compute uses for a smart
contract yes there are ways to reduce um you know compute units and optimize your smart contract that's
## [128:30]
also a very popular niche of you know you know something really well uh or you can get hired because
it's a very hard thing to do uh most people write smart contracts in anchor which is not very optimized for
cus uh but then there's another framework now called pinocchio uh that is heavily optimized for cus and
then a lot of times you can write code in assembly um for example these prop amms if you've heard of
them uh have written most of their code in assembly uh because they're actually trying to squeeze as
much cus as possible and you know trying to make their code as optimal as possible all right i'll take
## [129:00]
the last question why anyone want to have dab as is required fee for every small thing like adding to do
so why a user will want to spend their money so again there is no
to do dap that exists or is popular what is a popular app on solana this one which is jupiter
what does it let you do swap one token for another so of course people don't build standard daps that
can be solved by web2 there is a problem that can be solved by web2 it should be solved by web2 it is
only when you want to swap a token which already exists on chain there is no way to do it in the web2 world
## [129:30]
is when you do you know swap those things in the web3 world that too there are centralized
exchanges that do the same thing in the web2 world so like if you're swapping on coinbase or coin dcx
you're not paying any gas free to swap but a lot of times people don't want to use these
centralized exchanges which is when the only way for them to swap is to go through a dex
which is why you know daps make sense only when the dap that you're interacting with uh you know
stalls something that can only be done in a decentralized way and can't be done in the web2 way
## [130:00]
if something can be done in the web2 way it should be done in the web2 way for example
creating a to-do application with that we'll end it i will see you guys next week slightly longer class
uh i'll see you guys on sunday uh when we discuss custom token programs bye
## [130:30]
i'm sure it's great it's a very simple project i would suggest to do something
like for copyright um i understand but because there is no not limit of how for these tokens can
exist but not over btc uh no there is a limit for all uh solely
i think that is true for soul but also if i read
but i think that is true for all of these you know
tokens uh at least what you think it is because limited supplies i think the same
## [131:00]
so that is every blockchain always has a limit to the maximum amount of tokens that you can
win um otherwise no one would if that if the that number is unlimited then that's the problem
is the already standards reduce companies for smart contract yes there are ways to reduce
computer units and optimize your smart contract that's also very popular
you know something very well you can get hired because it's very hard
## [131:30]
uh most people write smart contracts which is not very optimized for CUs but then there's another
framework now called that is very optimized for CUs and then a lot of times you can write code in
assembly um for example these prop amms if you've heard of them uh have written most of their code
in assembly up because they're actually trying to squeeze as much CUs as possible and you know
trying to make their code as optimal as possible all right i think the last question why anyone
want to have dab as is required fee for every small thing like adding to do so why a user will want to
## [132:00]
spend their money so again there is no to do dab that exists or is popular what is a popular app on
solana this one which is jupiter what does it let you do swap one token for another so of course
people don't build standard dApps that can be solved via web2 there's a problem that can be solved by web2
it should be solved by web2 it is only when you want to swap a token which already exists on chain
there is no way to do it in the web2 world is when you do you know swap those things in the web3 world
## [132:30]
that too would there be there are centralized exchanges that do the same thing in the web2 world so like
if you're swapping on coinbase or coin dcx you're not paying any gas fee to swap but a lot of times
people don't want to use these centralized exchanges which is when the only way for them to swap is to
go through a dex which is why you know dApps make sense only when the dApp that you're interacting
with you know stalls something that can only be done in a decentralized way and can't be done in the
web2 way if something can be done in the web2 way it should be done in the web2 way for example
creating a to-do application with that we'll end it i will see you guys next week slightly longer
## [133:00]
class i'll see you guys on sunday when we discuss custom token programs bye bye
