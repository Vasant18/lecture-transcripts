# Week 4 - Token Program-3

## [00:00]
but here comes the original concept of rent the reason why the Solana blockchain will scale is
because there is limited Solana and anyone who wants to store anything on the blockchain needs
to have Solana so in the end there is a deterministic number where it will end how
much the account how big the account state on Solana can be it has been growing over time
validators have had to increase you know the RAM on which they've been running the Solana validator
## [00:30]
but it is deterministically not very big by the time everyone who has Solana is taking all of their
Solana to store data on chain tap tak machines will have enough RAM to be able to support that
kind of data and hence you know it's not infinite data that you can store because anytime you're
storing some data you're putting in some soul and soul supply is limited and hence the data that can
be stored on chain is limited and the math has been done to ensure you know the amount of data that
can be eventually stored on chain if everyone uses their Solana to put data on chain then also the RAM
## [01:00]
today can you know sort of understand that if the public private key are in base of data data store
account is basically for why not follow the same encoding again public private key pair is bytes
it's not stored in a specific format anywhere what is stored everywhere is bytes encodings are just how
you see them Solana recommends that you to wallets to people to everyone base 64 is how you should
view the public keys but when you're eventually talking to the blockchain when if I click on send over
## [01:30]
here and send some soul to a different account what I send to the blockchain is a bunch of bytes
okay this public key with these bytes wants to send money to this public key which is this bytes
I what the final transaction that reaches is just a bunch of bytes and not the you know base 58 or
base 64 or hex public key or you know sorry whatever hex encoded public key or whatever you're sending
you only send bytes it's just a visual representation here okay it appears to be in base 58 but what's
stored on the blockchain and what gets sent to the blockchain when you click on send is just bytes
## [02:00]
it has nothing to do with encodings pdas are program owned and their owner is the program itself
but if we see the token program mint account is a normal account whose owner is the token program
that is correct it is not a pda then how a mint can change its data the price of the pda
change the data of the pda or is the token program we interact with changes modifies data of the pda too
much confusion too many program tokens yes too much confusion indeed I'll start with your very first
## [02:30]
question which was okay this is not a pda this is only for people who understand pda the mint account
indeed is not a pda but its owner is still token program if an account is owned by a specific program
that program can change its state that can change all the data that is stored in here that can also
debit the solana on that specific account so every mint account owner field is set to the token program if I
## [03:00]
do this curl request for the trump token
to remember let's do that
let me do this dreadful thing one more time
what was the contract address that trump had on his website it was this let's copy it let's paste it let's press enter who is the owner of this program owner is the token program so the owner I mean this is only for people who understand the concept of
## [03:30]
owners we're coming to the concept of owners we're coming to the concept very soon but specifically to answer your question what was the who was the owner of the mint account of trump it was the token program hence
token program has full authority to change whatever it wants over here that is why it's able to update the mint account how to close an ata I mean there is a close ata instruction that you can call in the associate
token program account where you can you know specify where to forward the rent so on and so forth if you call that instruction it will close the ata it will return you the you know whatever
## [04:00]
the rent that you have there are also websites that people have created claim your soul dot com or something like that where you know it finds all of your empty atas where the amount is set to zero and you know closes them and returns you all the solana
when someone send me some soul and the account wasn't on chain then the user will create a new account the sender will pay the rent exempt limit correct and suppose he sends one soul then I receive one soul or one minus rent exempt soul that depends on the wallet implementation most wallets will debit the sender's account with one plus the rent and hence you will receive one soul and your rent for the account the other person will see one point zero zero zero one debited from their account the sender
## [04:30]
we'll see less so it really depends on the wallet implementation most wallets do it this way they send the one soul and some extra soul for you know wallet creation very good questions the other one we create a multi-sig to keep our assets more secure but there are many tokens with large market caps what if by chance one in a million probability they get the private key of mint authority it's very very rare does multi-sig i mean no um thankfully computers are not there yet i mean honestly if you do want to brute force millions of accounts what you would really try to find is satoshi
## [05:00]
um because you know that's probably the most richest account um because you know that's probably the most richest account on chain right now um but unfortunately machines today are not there um until we reach quantum computing um you can't brute force to any account you have to be you know when i say extremely lucky i just mean you know lot lot lot lot even lottery lucky like you know i don't know extraordinarily lucky um to which which basically cannot happen like probably probabilistically mathematically is impossible for you to find the private key of satoshi's account it's equally impossible for you to find um the you know
## [05:30]
you know mint authority of trump's wallet of trump's wallet or even the trump's wallet account uh and you know be able to do anything with it uh so the logic remains the same if you can find the mint authority's private key you can find satoshi's private key which you can't if you would then you know we'd be very rich
## [06:00]
um where are these accounts saved every account on the blockchain is effectively a very big hash map on these validators the validators
when i say they store these three kinds of accounts you know when i say they store these three kinds of accounts you know data accounts you know data accounts what accounts this it basically means there's a very big hash map over here
this public key may lamp ports is these many whatever data is whatever now data could be empty for most of our wallet accounts data field is empty
## [06:30]
for associated token accounts the data field has whatever 108 bytes 102 bytes of data for mint accounts it has uh
whatever 82 bytes of data um so on and so forth so based on the program how much data it needs how much data the user needs
a very big hash map stores all of this um okay you know if this account has this data field this account has this data field
now this data field is passed separately for token program token program data has 108 bytes uh mint account has 82
## [07:00]
bytes looks a certain way the first few bytes mean the freeze authority the next few bytes mean the mint
authority the next few bytes mean the next few bytes mean the next few bytes mean is it initialized or not
right um so there is a certain structure in which every program is storing data on chain um but for a validator
what stored on chain is simply this public key has this data these many lamp ports is executable false
or true this public key has this many lamp ports this much data this data and you know if it's executable
## [07:30]
or not so on and so forth it just has a very big hash map that stores the data about every account it's
effectively a javascript object or a java hash map that stores you know these key value pairs
how to mint account to associated how from okay i'll recap the whole thing the whole flow um
rpc and rest different uh so i mean it's like non-crypto very youtube-able google question or
## [08:00]
you know uh yeah very google-able questions which is probably two but just search for
json rpc versus rpc versus grpc versus rest versus uh graphql you'll find your answer um
what if private keys of associated token accounts get
hacked uh what if hacker transfers all of my users unity great question um
here i will introduce something i wanted to introduce later but associated token accounts
## [08:30]
are actually what are called pdas if you remember a while back we said there are various types of
accounts specifically the data accounts we said are of two types normal data accounts and program
derived addresses the second ones program derived addresses have a property and the property states
they don't have a private key in ki private key hoti hi nahi hai associated token accounts do not
have a private key and hence your answer doesn't apply even if they did mint accounts do have a private key
## [09:00]
but again you can't really brute force them and you know uh go through all of them um the private key
also mint account ki private key also becomes irrelevant after the mint is created i repeat
jo mint account hota hai um this one right here it does have a public key and private key
associated token accounts only has a public key does not have a private key
the mint accounts private key becomes useless once you have interacted with the token program and
## [09:30]
initialize this because this owner becomes this and then only this can change the code if you remember
cohort last cohort may someone actually brute force a private key which if you opened over here
had thirty two hundred dollars in it but when i clicked on send and tried to send it to myself i
wasn't able to why because that specific
wallet was like this mint account it did have a public and a private key but its private key was useless
once it it's you know it was initialized through the token program or its owner was set to the token
## [10:00]
program there is a concept of owners we'll come to very soon then this will become a little more
clearer there is a slide on owners this one right here but before we get there i'll answer a few more questions
i will recap very soon let me do a few more questions then i'll recap
if i create a paper key on solana how does it have some soul already and how show account data does
not exist sometimes if you create a public private key it should not have any soul in it if you're
## [10:30]
seeing it you're just very lucky if i create a random public private key pair over here it will
not have any solana in it i will have to ask my friend for it notice no solana no ethereum no
nothing um if you initialize one you will not have any public in it an associated token account does
not have a private key because it's a pda but we'll get to this once we understand and reach
program drive addresses or pda i agree theory is getting boring but you know i need some we're
getting to the coding part really soon um i would actually love to proceed to it as well i'll do a
## [11:00]
poll and if more than 85 percent say yes we can proceed but if you have more questions we can do
questions um the coding part is over okay no we cannot proceed we're at 70 percent so we will answer
questions even lesser 60 percent we will answer some questions q and a create a message token account
for user to store their trump token balances as a pda you want me to create a associated token account
for a user to store their trump token balances pda if the public key of that user is this
## [11:30]
then there are many ways to create associated token account in the end what is happening is
you are interacting with uh let me show you you are interacting with the associated token program
account which is sorry contract which is this contract right here in the end you are
interacting with this rust program on chain and you are calling the create
## [12:00]
this function process create associated token account i want to call this function and the
inputs that i want to send is my friend's public key and the trump token so what i have to do is
something like this right your spl token hopefully there is a you know a cli that lets me do
do this spl token create you know associated
## [12:30]
token account something like this for my friend's public key which is this is my friend's
public key with the official trump token so i am hoping that there is some cli where i can call this
you know sub commands instruction with my friend's public key and the trump token
there is such a cli uh that is called you know uh let's see spl token
## [13:00]
create create token lets you create a token and create account lets you create that so if you run spl token create
account give it the mint address for uh trump and give it my friend's public key
it will you know it should create account public it expects me to give a key pair and not a public key
## [13:30]
so this cli will only let me create one for myself unfortunately but there are ways you know we can
very soon see a javascript function that lets us do the same thing but if i run this spl token create
account this i'm sure there's a flag that i can pass here other than the account key to you know
let's see dash dash help um fee pair can be different and then the account can be something else i think
## [14:00]
dash dash fee pair can be you know my private key
followed by the trump address you know this one right here followed by my friend's public address
or you know some command like this i can run to create my friend's associate token account on cn if
you if i want to create my own associate token account on cn then it's as simple as spl token
create account and the mint address if i run this then it will create you know the
## [14:30]
associate token account for me the problem is i think i'm on devnet solana uh config get
yeah i'm connected to devnet and trump token is not on definite it's only on mainnet but if i change
this conflict to mainnet and i actually have some stolen it i should be able to very soon we'll
create our own token you will see this command again that lets me create an associate token account
for myself for a friend i am unsure if i'm pretty sure i've seen this in the past spill token can
## [15:00]
also do it um from javascript you can do it we'll see that once we reach the javascript slide over
here is the mint account connected to all associate token account or does it have the data of all
associated token accounts if yes how no it is connected in the sense
okay every associated token account has you know the field called mint set to that
mint account address so every ata stores the mint address every mint does not store the
## [15:30]
at address mint may charge and store the we saw a while back the mint account simply stores
who is the mint authority that means who can mint the new token what is the current supply what's the
the decimal is initialized with the authority that's it it does not store anything else around
you know ata1, ata2, or ata3 every ata does store what's the mint you know which mint does its
ata belong to um more questions oh boy suppose we have created a mint and now how can we do the
## [16:00]
distribution from here like how do you just get this token who will send this token to user in exchange
of solana that's a beautiful question that is where unfortunately you have to introduce a new smart
contract a new program a token distribution program where you know you might have some white list
are these are the good users of mine in the past i want to give them the token you might have seen
## [16:30]
people are farming airdrops or farming tokens um that's exactly what happens over there so every
protocol decides that i'm getting out of token today so how will i distribute these tokens i might give
some to my influencers my developers my investors so you can write a different program where people can
come and claim their distribution um but generally there's a whole process you know of what happens once a
token reaches the market and how its price is decided during the launch phase again as i said this is a
solved problem and you know platforms like pump.fun have their own smart contracts here that you know
## [17:00]
let you decide how the initial supplies reaches the users and who can buy it for what price um but
basically depends on every token for example the trump token 30 percent of the supply trump kept for
himself okay and it had unlocks so there was a smart contract that would unlock 10 percent of the supply
every three months something like that up so you know some tokens have this okay 40 percent is reserved for
the team but the team can't pull it out right now it's stuck in a in a in an account like this can only be
## [17:30]
pulled out when a specific you know date is met only after 31st march can they pull out 10 percent so on and so forth
so when you create a token mint on chain you sort of decide um okay you know how you want to distribute it
i have to give it all to myself if you give all to yourself it's all on chain your users will understand
no one will buy hence you have to be very fair hence when you're releasing a token you clearly write
that 30 percent goes over here 40 goes over here 20 is in the open market so people make an informed
decision based on that can we have multiple for single token harkirath will have only one ata for usdc
## [18:00]
harkirath will have only one ata for usdd so on and so forth a single user can have only a single eta
how that is enforced is through you know something around pdas and how pdas are derived but short
answer is no you can't have two accounts for same user same mint associated token account means pdas if
not then explain a bit short in associated token account associated token account doesn't mean pdas
## [18:30]
pdas are a more generic set of you know accounts that you can create um in this case atas are pdas
associate i mean i know this gets very complicated what am i saying atas are pdas get any complicated
statement believe in atas are pdas uh but i did not want to discuss pdas today um but if you do want to
you know if you do want to discuss it um when we said okay you know accounts can store data on chain
i said there are two categories of these pdas and you know call them non-pdas or normal accounts
the mint account that we created initially that mint account was a normal account and all the pd all
## [19:00]
the associated token accounts that we are creating these atas are program derived addresses mint accounts
normal accounts atas program derived addresses and ata is a program derived address but
many accounts on chain are eventually you know pdas it's a more generic concept and your question was
associate token account means pdas so that is sort of no um associate account does not mean pdas
## [19:30]
they are just you know by design pdas pdas are a more generic slana concept you know there are two
type two types of ways you can store data on chain um and the way atas are stored on chain is through pdas
but when we reach pdas we'll see how do you remember this stuff it is used while creating a project yes
i would select the most basic thing that you need to know token program is the most popular program on
chain um on solana on any chain most probably um so yes you have to sort of understand it um all right
## [20:00]
more questions um can anyone create token in the name of our pm yes you can unfortunately um but unless pm
comes i mean anyone could create the trump token people today create elon musk token but trump actually
tweeted his website which is how people understood he actually trump card token so yes anyone can create
any token but only when trump actually tweets about it or you know our president or our prime minister
tweet about it will people actually feel yeah and actually buy it um
when i create a mint account of a token we first use system program to create the account correct so
## [20:30]
that particular account owner should be simple right no beautiful question in fact i can show you okay
when in javascript let's say you call this is like basic javascript code
here is an index.tsy which you know has a function called create mint for token
method creating the mint token account which calls a create mint function which comes from
## [21:00]
the at solana slash spl token library if you look at this create mint function you will see
