# Week 24.1 | GRPC

## [00:00]
today's class is going to be on grpc which might be something you've heard of but if not maybe you've
heard of trpc or generally rpc remote procedure calls why do you need them you usually don't need
them um you have simple http servers like we've built until now and they are good enough until
your startup reaches a scale when your startup reaches a very big scale though which means you
have a bunch of requests maybe 20 000 requests per second is when these things come into the picture
why do they come into the picture because they can significantly help reduce your infrastructure
cost they can make things a lot faster by infrastructure cost i mean both your ec2
machine cost and your bandwidth cost because grpc specifically compresses data a lot when it's
## [00:30]
transferring data from point a to point b and that's usually the use case in a company like uber
where a friend of mine told me they made this transition not exactly to grpc they made a
transition to something called protobufs which is something we'll learn about today but that's the
high level overview of today's class we're going to understand what are rpcs how do you do rpcs why
do you need remote procedure calls that's what rpc stands for then we will understand what is grpc why
was that introduced and we'll understand what are protobufs we'll be doing a simple implementation in
node.js um and that's pretty much it if you've gone through the open api spec class you can think of
grpc as something similar providing you some benefits similar to open api uh but it provides
## [01:00]
a bunch of extra things when you need them you need them in your application when your cloud bills are
more than 50 000 a month on bandwidth plus ec2 uh which means you're getting swiggy scale of requests
is when you know this comes in handy all right graphql is a similar technology that also you know comes
into the picture at scale uh but here i'll take a pause here and let's get right into it the slides
unfortunately for some reason there's a bug on the website they i don't see them here if i search for
grpc so there's a link i'm going to paste the link in chat feel free to just go to the link and you
know visit the website and follow the slides uh yeah you won't find it if you don't have the link then okay this is the link right here just go to project.netx.com
dot com slash tracks slash grpc let's get right into it forget grpc first what is a remote procedure call
## [01:30]
this will become important even in the web3 cohort because most blockchains expose their apis as
json rpc which is another way to do remote procedure calls rpc stands for remote procedure call the name
itself might give you a little bit of a hint here until now if there are multiple backends let's say
or even a front end and a back end until now this is how we make them communicate with each other
akirat you said we to communicate via pub subs we communicate via redis yes we do that as well
but let's say you have to directly call the other side you have to make the other back end do something and
return a response then you might do something like this let's say you have three backends one
back end is in rust which exposes an http server one is in node.js also exposes a http server if you
## [02:00]
look at this this is fairly simple express code over here app.get slash request response return some
data the first back end if it wants to talk to the second back end it might do something like this it
will do a wait axios.get it'll send a get request and then finally get back the response this is how
backends would communicate or even a front end and a back end would communicate but there are some
problems in this the easiest problem here is if there are no types the back end is returning you the data
the front end doesn't know what the type of the data is it could be anything if you actually write
this code you will see the type of data is any if you check the type of test data which we will very
## [02:30]
soon you will see the type is any you don't know what the type of you know data you got back from
the back end if you've heard of trpc maybe not this is something we covered in cohort one but trpc
gets rid of this problem so if you have a node.js back end and a node.js front end and you need
types on both the front end and the back end you can use trpc but in the real world you'll also have
rust backends you also have golang backends there you cannot use trpc trpc is just a full stack framework for
node.js or you know front end in react or back end in node.js it is not a framework for rust which is
why if you have a very big company which has golang rust node.js bunch of packets usually the easiest
thing you can do for them to communicate with each other is expose everything over http and then
## [03:00]
whatever service wants to call another service can just do an http call get back the response and
you know go from there this is good there is no downside to it but at scale it creates problems
problem number one since you don't know the type of data in your typescript code you can't really
catch a bunch of compilation errors this data you have to go to their company or you know go to the
developer who has written this code ask them hey what data does this return and then you know put
that data here explicitly you might say here open api spec solves this yes that's one thing that open
api spec solves but let's say you don't have open api spec then you know how will you figure out you
have to read the code and understand oh this is what it returns and then you know write your code over
here there is no automatic type that you get when you call this problem number two you as the
## [03:30]
developer need to know your axios is a library that sends http request you basically have to
understand rest or http generally wouldn't it be nice if you could just do a function call over here
remote procedure calls what does the name say remote procedure call rpc which means wouldn't it be nice if
i could just write await get to do's let's say that's what this backend does and then you know
under the hood an axios request goes out to get the response wouldn't it be nice if you could do a
remote procedure call which since you are calling a function it might be able to return you the types
as well but even if it doesn't return types it's much cleaner to write as a developer rather than you
know figuring out this is the url i have to hit this is the route i have to hit this is the
## [04:00]
parameters that i have to send this is where rpc shines rpc stands for remote procedure call
what if you could encapsulate all of this logic somewhere else and the developer has to just write
const rest equal to await get to do's and it gets back all the to do's in this rest object that is
what rpcs are used for grpc specifically does one extra thing the another problem here is here they
are most probably transferring json when you ask something you probably send body in as json whatever
response you get back you get back as json json is very expensive when it comes to serializing it when
it comes to sending it over the wire when it comes to deserializing it json is one of the worst
formats you can use for data exchange everyone uses it because they're very easy to write but before json
## [04:30]
there was something called xml that people used to use today json is very popular you use this on
send it to the other side and the side understand good to go but at scale you will see significant
or you can get significant benefits if you compress the data if you somehow zip the data while sending
it then unzip it here and vice versa before it responds it zips the data makes it really small
compresses it and returns it to the other side then that can lead to significant uh you know reduction
in bandwidth costs and significant increase in the speed which translates to you know less cpu usage
which translates to you can have smaller cpus or smaller machines in your cloud that is why or that is
where grpc comes into the picture number one it lets you do remote procedure calls number two
## [05:00]
the data transfer layer is extremely compressed that data transfer is called protomouse which
we'll come to eventually but if you use the rpc your data transmission number one becomes fast
number two becomes extremely compressed and that's how your cloud costs go down cool this is the
original approach there are some flaws in this approach there are no types so hard to catch
errors at compile time we use json which is really slow we have to know what axios is you might say
that you're a developer of course you know what axios is yes this isn't a very big benefit but still
you have to write all of this ugly logic figure out the url and you know a function call is much
cleaner to write not language agnostic at all if i have to make this fall in rust i have to rewrite all
## [05:30]
the request logic in rust and you know i have to know how to do http calls in rust so on and so
forth it's not language agnostic let's try to do a quick http request to this so this is our classic
sum server sum server.netx.com/todos it returns you a list of random todos from the backend and if i try
to hit this you know in a node.js process by doing const response equal to await axios.get and do a get
call over here the data that i get back as you can see the inferred type over here is any the front end
does not know what the type is you know at compile time you can't really enforce a type that is one of
many bad things with normal http you don't need any of this for a long time http works and json works
## [06:00]
but at scale since we are at 1 200 this is one optimization that you will do when you have a lot
of requests per second basically and you know you want to reduce the time to serve those requests
and reduce your infrastructure costs before we get into grpc let's understand rpc this is a you know
grpc is one type of rpc but trpc is another one there are various ways you can do remote procedure calls
so let's understand what is the remote procedure call the name sort of gives it away what if we could
auto generate a client that a node.js server can call a function on the other service without worrying
about the underlying axios and a fetch call client is a new term here in fact auto-generated clients
## [06:30]
is a new term if you have not gone through the open api spec class auto-generated clients
basically mean some code like this what if some code like this could get auto-generated
a function called get to do's which under the hood does this and you know gets the response and
returns the to do's also defines the type gets how this is going to return an array of to do's
where a single to do looks like this wouldn't it be nice if somehow this code is auto-generated
how is it auto-generated we'll get to eventually but it would be nice if you know this code is already
written and i as the developer don't need to read any of this i can simply do this const to do's
equal to await get to do's and log the to do's to do's also gets a type as you can see it's returning
## [07:00]
a type what is this promise of to do's if your function is asynchronous basically then it doesn't
return to do's array it actually returns a promise and the final thing that it returns after the
promise resolves is to do array which is why you know you have to write this index if you have
an async function if you have an async function you cannot say it returns to do array it will give you
an error yeah this returns a promise and hence you have to return a promise and you can give the
final type of the thing that's being written inside this generic that is what this part is you don't
understand it google after the class fairly straightforward this is what a what you could
technically say technically say is a remote procedure call you called a function which
## [07:30]
under the hood remotely called a function somewhere else got the response back and gave you the
response so what is this this is a remote procedure call you calling a function somewhere
else and you know you're doing the thing getting back the response what is the benefit of a remote
procedure call given this code is auto-generated if this code isn't auto-generated then so it's the same
problem the developer had to write this code then it's just structuring your project this is
beneficial if this code is actually auto-generated somehow somehow this code gets you know if somehow
the other side whoever is the developer of this you know code has written some file for example
an open api spec file if you remember and then this client gets auto-generated then it is beneficial
otherwise you know if you have to write this code then it's just structuring your project it's not
really you know remote procedure call it's still a remote procedure call if you look at this but
## [08:00]
if you have to write this code then you know this isn't very beneficial then you would just write
the same code over here right then why do you have to create a separate function benefits
better types if somehow this code is auto-generated you get better types on the client this
to do's if i hover over this in the plate it will give me the actual type which is an eye of to do's
we are still using json but we fix that soon rpcs don't necessarily always have to compress data
even if you're using json it is still fine and you know still gives you some benefits we don't
need to use axios anymore and you know all you have to do is do the function call so a lot of this
underlying http logic is hidden from you and lastly if we ever get an auto if we can get an
auto-generate client for all the languages then this becomes language agnostic this becomes language
## [08:30]
agnostic if this person has written some file where they've described the shape of their data
right very similar to an open api spec file then given that file you can automatically generate
not just a node.js client but also a rust client also a golang client and if you remember from the
open api spec class it actually does happen given an open api spec file you can generate clients what
is a client a file that looks like this you can generate these clients automatically given the
open api spec file and similar thing happens over here if you can somehow auto-generate it you have
a language agnostic client irrespective of which language you've written your code in you can auto
generate code like this for example in rust there will be a get to do's function that let's say
## [09:00]
it's auto-generated which also under the hood is sending out an http request getting the response and
returning it same for golang and you know if these are auto-generated then great you have remote
procedure calls exposed on this http server whoever is your client who needs to talk does not need to
call you know um an http doesn't need to do an http call can simply call a function is good to go the
thing on the left can be a node.js process a golang process a rust process doesn't matter so that is
what rpc means and we have implemented a dumb rpc over here you know somehow wrote this code and then
this can be used so this is like one trivial implementation of an rpc
## [09:30]
before we proceed into rpcs even though we should probably first go there let's first go to slide
number four and then we'll come back to slide number three
yeah let's go to slide number four first some common rpc protocols so this isn't something i'm
introducing this is fairly commonly used in fact if you ever have tried to interact with the solana
blockchain if you ever if i go over here in my wallet and you know try to send some money to
someone if i click on send solana select another wallet and click on review and then finally click on
accept the http request that goes out looks something like this look at it there is a url and notice
there is no route in the url it doesn't say slash send money no it says here url will remain the same
## [10:00]
but here in the body i'm writing something i'm saying json rpc version 2.4 which means i'm using
some protocol or at least the server on the other side is following some protocol some json rpc protocol
and this is the version of it ignore the id this is the method i want to call on the other side get
balance and you know these are the arguments i need to pass on that function whenever you're doing
a remote procedure call under the hood the request looks something like this even solana and ethereum
whenever you're interacting with the blockchain you will find something similar okay you are actually
doing an rpc or remote procedure call somewhere it doesn't expect you to you know give a slash
## [10:30]
transfer or slash get balance as the route and you know and some arguments here it says your url will
remain the same you are going to follow the json rpc format give me what function you want to call
give me what parameters do you want to call it for example here i said give me balance of this specific
address and the response that i got back was again following a certain format hey hey hey i'm still
following json rpc this is the result and the value of the number of solana that this person holds is
0.01 so it is you know this number if you multiply by 10 is for 9. so this is commonly used rpcs or you
know doing remote procedure calls is a commonly used format specifically here and you know this is
how we will find the write-up code as well there will be a single url and somewhere in the body
## [11:00]
you'll be telling what method to call and you know what parameters to call it with the dumb server that
we create created a few slides ago it's not the you know right sort of implementations very dumb
because you have a separate route under the hood but usually when you're doing rpc calls the thing that you
tell is hey this is the function i want to call this is the arguments i want to call it with there is no http
logic over there because this is the route i want to call and this is the body i want to set cool
so we'll be writing this code very soon in case you don't understand it uh but you know you'll find
json rpc is one implementation of remote procedure calls and there are many other as well um
but yeah this is you know basically a commonly used uh quality term basically rpc is a commonly
## [11:30]
used term and there are various implementations json rpc is one grpc is one trpc is another one
you know each solves its own sort of purposes json rpc is just if you don't worry about the data
going in json because json is expensive but if you don't worry about it then use json rpc you'll get
the benefits of rpc minus the benefits of compressing your data
this is how you can create a dumb rpc server um let's quickly go over this code um should be fairly
straightforward to understand actually if an express server has body parser we do a app.use
bodypasser.json so that all post request bodies can be passed passed we have a function here called
add which takes two arguments and simply returns apsb this function is pretty independently defined
## [12:00]
and then we say hey anytime a request comes to slash rpc right pass these four arguments json rpc
the method that the user is trying to call the parameters that they're trying to call it with
and the id if you remember what were the input parameters i sent json rpc which is the version of json rpc you're
trying to hit id method and the parameters that you're calling it with so if you want to create
a dumb implementation there are libraries that let you do this very easily i've just written it fairly
raw you have written an endpoint that passes all of these things checks if the json version is
actually 2.2 checks if the method that you're trying to call is add and if it is then gets the result
and then finally returns the result to the user that is one way to create a json rpc interface if i have
## [12:30]
other functions over here i can define them and i can you know add more case statements here if they're
trying to subtract then do this if they're trying to do something else then multiply then you know
result would be multiply params 0 and params 1 so this is a fairly dumb implementation of an rpc let me
quickly if you want to write out locally basically is this clear is this straightforward uh the
implementation here i guess the better question is should we run this code and understand this
better should we run this code and understand this better yes or no should we run this code and
understand this better yes all right so let's run it let's see a dumb rpc implementation a dumb
json rpc implementation let me copy this let me go to projects and create a new folder called json rpc
## [13:00]
implementation
here let me do a npm init dash y to initialize it
and then npm install express to add express and lastly v index dot is this a typescript code no this is
javascript code so i can simply do index.js and paste it and lastly npm install body dash parser let me
what did i do i did things fairly quickly but let me quickly explain i created the folder
i created a index.js file i pasted all of the content from here into the index.js file and then
## [13:30]
i did a npm install of all the dependencies which we have two right now express and body parser if i
run node index.js and go to postman you will see in the past i have made a bunch of json rpc calls to
you know solana if i make this call to solana mean at some url which is you know solana server url
and pass some arguments in this format it returns me some response here this specific solana address
if you call get balance on it the value is zero which means the response is zero this person has zero
sold if i replace this with http colon slash localhost:3000/rpc and you know send the same
## [14:00]
version send the same id method is now going to be add because if you remember what method does my
server support my server only supports one method whenever a request comes we check hey the method
that was sent is this method add and if it is add we call the add function and return the response
to the user but if it isn't add then we you know say this method does not exist yet if in the future
we add more methods we'll of course add more cases over here parameters how many parameters
do we need to send what happens with parameters here they get passed and then we pass them to
the add function so i can pass let's say one comma two over here if i send this request it returns me
## [14:30]
the result called three so okay this was an http call only you just change the format yes but
technically this is an rpc how okay this follows a certain format if somehow i exposed all of these
functions right i wrote in a file here we have an add method that expects two numbers and a subtract
method that also expects two numbers then a client like this a client like this can be auto-generated
a sum function can be auto-generated which under the hood sends the request and you know gets back
the response and you can simply use await sum rather than worrying about you know all four of these
things that i have to send a method id times so on and so forth so that is how you would follow the
## [15:00]
json rpc format what is the json rpc format it is one standard okay if you want to do rpc remote
procedure calls this is one format you can follow as we saw a while back the solana blockchain if you want
to send queries over there they also follow the same format it also does and you know we also made a similar
server of course we had to write it in a very weird way and you know there are libraries out there
i'm sure in node that let you you know do this slightly easily we wrote a very raw implementation
here anytime a request comes you parse the method and do all of this i'm sure there's a library out
there that you know you simply define your methods it exposes it over json rpc do we understand json
rpc which is one rpc implementation you're thinking what is the benefit of this oh we don't understand
## [15:30]
it sort of understand it so we're taking a break guys before we move to grpc we should understand rpc
looking at q a reshare let me reshare
trpc versus json rpc which is better they solve different purposes trpc solves a different purpose
the purpose of trpc is you get similar types on the front end and the back end the purpose of
json rpc is here you talk via json yet you have a remote procedure call that you can do on the other
side so there's no better or different things looking there how do you know to put params like this oh
## [16:00]
you are doing a function call right when you do a function call what do you send the name of the
method and the arguments how many arguments does a add method need it means two arguments and hence
the parameters that i'm sending are two of them when you call a get balance function on solana you
actually call this how many arguments do you need the get balance function wherever solana has defined
in a rust program let's say it'll just have one argument and hence i have to send only a single
parameter so it depends on how many arguments does the function have which in our case the function had
two arguments and hence i sent two parameters difference between graphql and rpc if they're
## [16:30]
both using methods under the hood to fetch data graphql is used is a query language it lets the user
specify can you this this this and this and the server sort of returns just that much data that is the
benefit that is why it was why was it introduced graphql was introduced you can people at facebook
or like here if someone sends a post request here veto return them all the data if let's say this request
is sent it's easy then you get back this big object what if the user only needs this so in graphql you can
specify here i only need id i don't need anything else and the back will only turn your id this is
great because you can restrict the amount if you don't need something on your front end you can
## [17:00]
restrict and tell the back and only give me this it also lets you ask for multiple things together
if you can in if you're using graphql you can say hey i need the user details i also need their orders
and you know i need uh how much money they made whatever you can in a single request specify
everything you can't do that in json rpc i cannot say yeah let me do some
let me do some as well as let me do you know subtract and you know here are the arguments so they solve
different purposes the purpose of rpcs to let to hide the complexity of http from
developers the purpose of graphql is to let the developer specify on the front end before sending
the request okay this is what i need a lot of recaps which we can do i'm gonna put a few more
## [17:30]
questions and i will of course recap i've seen this type of functionality in daily code github
which uses firebase functions they yeah so firebase functions are a remote procedure a good way to
describe remote procedure calls when we had firebase removed it but yeah over there also you call a
function which under the hood is sending out an http request so in turbo repo we don't need
trpc both front end backend can access types sort of um trpc is still good if you need very
strict types on both sides then trpc will help yes you don't need them if you use server repo no
technically what is the difference between open api spec and rpc open api they they have similarities
as well as differences open api spec says here if you have a server right cpc open api spec says if
## [18:00]
you have a server um along with whatever routes you've written app.get this is your server write one
more file which describes there's a slash endpoint that does something so that you can auto generate
clients and show these will have functions that you can simply call so yes you can sort of say okay
this also gives you remote procedure calls but here there is the backend doesn't follow a certain
format you can write whatever code you want you can have whatever else it depends on the developer
i can write even route two or i can write something else route three i just have to describe it in a
file and this also auto generates clients where you can simply do function calls so yes this also
## [18:30]
gives you the same benefits but what can you not do um what can you not do over here what is the
difference why is rpc better over open api spec one thing i can think of is you know it follows a
certain format as you saw here every request needs to look like this it needs to have a function name as
well as some arguments versus here you can write whatever code you want that is the only sort of
difference i can think of so you can totally you know write whatever code you want as long as you
have an open api spec file you generate functions and you know you have the benefits of auto genetic
clients wouldn't our api endpoint go in definitely if we use the json rpc server rpc on server what does
## [19:00]
that mean slides uh yeah you have to go to this url they are not visible on daily code there's a mug
so just go to this url um all right few more questions then we'll proceed then i'll recap then we'll proceed
is blockchain then a centralized rpc node no there are a bunch of nodes each one of them supports the rpc
protocol gets the user gets the thing from your you know broadcast it to the blockchain
it is not a single rpc server uh what is the meaning of auto-generated clients great question
if you are able to generate such a file automatically that looks like this then that's called an auto
generated client if this is my index.ts and inside this i only have to do const to do is equal to
## [19:30]
await get to do which as you can see under the hood is sending out a request if this file can
automatically be generated you can say my client my thing that is trying to ask something from the
back end was automatically generated this function was not written by a human this file you ran a
command and this file got spit out that is what auto-generated clients need if i have a back-end
server and in a file i describe all my routes here there's a route slash route which is a get there's
a slash route one which is a post so on and so forth and the body that they have the response that
they give back if i write all of this in a file then you know the file can be parsed and you can
create all of these functions automatically this has a add to do function and you know remove to the
## [20:00]
function so on and so forth so that is what an auto-generated client means you're given a file where you've written the
shape of your http server you don't need any implementation here your implementation is in a
node.js process or javascript file but you also have a open api.yaml file where you have written
all of this your our back-end supports my businesses then you can automatically generate clients from
them what are clients basically a bunch of functions that you can directly call uh rather than worrying
about what i have to do axios.k or axios.port so that is what the auto-generated client is let me
recap what we have done and what we were supposed to do today sort of you know stuck in the middle here
we are supposed to do grpc but before we reach grpc we need to understand rpcs which is remote
## [20:30]
procedure calls what are remote procedure calls if you have multiple servers all around the world
micro services you might have heard of this you have multiple services that need to talk to each
other then how can they talk hakira pub subs queues yes ignore them you have to directly talk and get
back response then hakira they have to they can talk via http yes let's say you this backend server has
a sum function that you know let's you calculate the sum of two numbers and this person or this server
needs to use that function how will it use it it will send an http hakira you can just write the logic
here for a sum function you can but you shouldn't you know if that logic is here in a central place this
## [21:00]
guy should just use that logic this guy should just call a function over there
how can one node.js process tell another node.js process okay please do something with these
arguments and give me a response one way is this you can write an http server here you can write
axios.getaxios.post over here do http calls but why is this bad here are a few reasons why it is bad
explain in the beginning and you know just read through them basically simplest reason you have to
write so much code this is so ugly to write axios.get you have to go over here look at the route
put the route over here and you know write all of this implementation yourself what if you could get an
automatically generated client like this where you know a get to do function is exposed and you can
## [21:30]
simply do this what if whoever was the developer of this second service was also forced by if you're
writing this also write the client what is the client the javascript file that other node.js
processes or other node.js developers can use and simply call a function on them something like this
wouldn't it be nice it would be nice what would what would this be called this would be called a
remote procedure call you are you just as the developer wrote get to do but this function isn't in your
process this function under the hood is sending a request getting back a response and returning it that is what a
remote procedure call is it is nothing it is an axios call only in the end but you as a developer don't
have to write axios.get or remember what the route is that you're hitting or you know figure out the
## [22:00]
types or the input to send you simply call a function and you know get back the response of
course this function call is actually happening somewhere on a different server you're getting
back the response and then you know finally storing it here so that's what a remote procedure call is
then we came to this slide and understood rpc is a pretty common implementation a lot of people use
it uh one good example here is blockchains if you ever want to if i ever open a wallet and you
even look at my balance that is also if i you know inspect element here and look at all the requests that go out they
probably get proxied so you probably don't see them here but that is also a request that is going out
to a server that looks something like this here get balance for this address and you know it this
one follows the json rpc format json rpc is one rpc implementation grpc is another one prpc is another
## [22:30]
one there are various libraries that have been written that all let you do remote procedure calls
how is this a remote procedure call this is a remote procedure call because you are not saying i want
to hit this specific route you are saying i want to call this specific method with these arguments
and then there is a function defined somewhere called get balance that gets called with these
arguments and you get back the response that looks like this that is why this is a remote procedure call and
specifically since you are sending json and getting back json this is a json rpc now do we understand
what is then we implemented an rpc which you know feel free to ignore uh of course the people who
are excellent haven't written this in javascript they've mostly written in trust for c so you know
## [23:00]
you look at that server you will not find functions like this this is a dummy implementation of of json of
json rpc are we good to go guys do we understand the benefits of rpc how do you create a simple json rpc server
didn't move too much let me get q and a for like five minutes and then i'll proceed
where are we sending the params uh p a r a m right here if i open postman if i look at this request
i'm sending i'm sending this is the method i want to call and these are the arguments i want to call
it with params is an array where i can pass multiple arguments if the final function also has multiple
## [23:30]
arguments in this case the get balance function in solana wherever it is implemented looks something like
this function get balance and you know address for which you're trying to get the has some
implementation and then finally returns some number which is why when i'm calling it i'm saying here
i want to call the get balance function with these arguments now since this only expects one argument
i'm only sending one but there might be some other function that requires two arguments then i could
send you know in this array have two arguments right here so that's how you send parameters
so this will help me this will this is a well you have to understand how to make rpc calls you
## [24:00]
necessarily don't have to build the backend so yes it will help you understand or pass these
i guess yeah you should know what json rpc is but nothing more than that it will help you
get about it though yeah yeah sort of when will the server action in nextjs does rpc framework
make sense except the expensive json format yeah you could say that right it's that is a prime
example of an rpc okay you do a function call and it goes to the backend do you need this that's
the next specific right so what if you want to write your backend in go then you can't really use
several actions so what if you want to have different front end backings then you can't use
several actions so yeah what is open if you have a video on it difference between grpc and trpc
## [24:30]
trpc can only be used in node.js process grpc can be written in any language so that's
the one difference they serve different purposes trpc was written so that you know if this is your
front end and this is your backend and they're both in node.js which means frontend is in next or react
and you know uh backend is in uh node.js let's say then you can of course you know define a function
sum over here that you can directly call over here that is why trpc was introduced and it gives you
nice types on the front i think the t in trpc stands for types i could be wrong but it can only be
used if your frontend and backend both are in javascript uh but grpc number one provides a lot more
benefits than just trpc uh number two can be written in any language when we have server actions okay so
## [25:00]
that how will this help the scaling json rpc won't grpc will we'll get to that that will be wrong
can you explain how rpc request is decided okay this is blockchain related uh i basically they've written
that depends on the developer right if they have to write give me the balance function and that would
have been the function name that would have been the function name written here so it just depends on
what they wrote which is like a meaningful thing over here um all righty let's take a pause and you know
do a very small recap and proceed now to quickly recap we understood since the beginning of the
## [25:30]
class whatever we're learning now is sort of disjointed what we've learned so it's fine if you
don't understand anything even though like 85 is good we understood what our remote procedure calls
someone mentioned server actions are remote procedure calls yes they are um someone mentioned
well i mentioned trpc lets you do is sort of a remote procedure call yes it is um grpc i said
is something we will learn today that is also sort of a remote procedure call it lets you
simply call a function on one side and you know that under the hood gets your response from somewhere else um
json rpc is something we learned about which a lot of blockchains follow we also built a small
implementation there is no benefit of these in scaling really if you're using json rpc specifically
## [26:00]
you're still sending json getting back json rather than sending something in the route here i want
to do a get balance you are sending it here as a method parameter so there is no benefit in scaling
if you're using json rpc for example but there's a lot of benefit in grpc let's understand why let's
understand what is grpc and why is it better to use grpc on json rpc if they both solve the same
thing if they both let you do remote procedure calls why is grpc better let's come to slide
number three now again slides are not present here so just paste this url let me paste it in chat
before we get into grpc we need to understand what are protobufs how many of you have heard of
## [26:30]
protobufs it's a it's a common thing used in big companies from time to time even in small companies
in fact my very first gsoc contribution was in a library called for company called open street maps
which is protobufs okay that's a good 50 blend here protobufs and you can read about them here but
basically are google's language neutral platform neutral extensible mechanism for serializing
structured data think like xml or json they are a way in which you can somehow compress either json
and object your data in some format send it to the other side and then the other side can decode it
you don't also have to send it on the other side you just how if you want to ever store some data in
## [27:00]
your file system you can sort it like this right okay let's say you want to store your friend's name
then you can be like a child store an array that looks like this okay my first friend's name is
akirat and age is something this is one format to store data on your machine another might be
simple text here here is a friend of mine his age is 22 another friend of mine is 22.
so you can store data on your file system either in text format or you can extremely compress it you
can convert this into you can zip it you've probably zipped files in the past it creates like a
you know persons.zip file what is the benefit of zipping a file the size becomes really small
protobufs are a similar thing you can define your data in any shape or form it could be an array
## [27:30]
could be would have strings could be a map and then the final thing that you can store or transfer to
over an http wire is extremely small this becomes beneficial when you have scale if
you have a million users sending you requests every day and if the requests are coming in json the
number one your bandwidth cost can be really high because beyond the point you have to pay for
bandwidth and number two json serialization and deserialization is a takes a really long time
or you know is very expensive on the compute versus if you use protobufs i could be wrong here maybe
they're expensive when it comes to compute most probably they aren't um but at least the size
that is that goes over the wire is really small that is why you use protobufs um you know for
## [28:00]
use cases where you know you're going to hit a lot of uh requests or if there's specific requests
that's getting hit a lot or if you have a service that you know end users are hitting and you have a million users
then rather than transferring json you transfer protobufs protobufs have nothing to do with grpc grpc something else
you don't need grpc for protobufs they're an independent thing just like xml just like json
a third format to either store data or transfer it as protobufs the protocol buffers are where we
define the service definition messages this will be like a contract or a common interface between
the client and the server on what to expect from each other the methods type data basically it's
something very similar to an open api spec file whenever you want to use pbfs create protobufs
## [28:30]
you have to first describe the shape of your data yeah this is what my data is going to look like
finally be it you want to use it in an http server or you want to even use it to store data you
first have to describe your schema yeah my data will look like this this is the version of proto that
i'm using proto3 i have a person object which has a name and an age ignore this equal to one and equal
to two for now i have a person who can have a name as string and age as int 32 ignore this as well
maybe notice as well just focus on this much this much syntax is enough for you to store a person
object on your machine in a very compressed manner if i copy this over and go to
## [29:00]
this website right here called protobuffile.com i can tell it hey i want to store you know i can paste
my proto definitions here my schema over here and i can tell hey this person thing i want to store
this is my decoded message which means this is how i would store this person usually uh name is
harkirath and then age is that's a 32 or 21 and i click on encode if i like json
this is how my final thing is stored how do we know this is small this is small we will come to this
eventually but rather than storing this on my file system wouldn't it be nice if i can store a very
## [29:30]
small encoded thing as long as this can eventually be decoded if i remove this and just have this
click on decode it gives me back the json so as long as this json can be fetched back from this
compressed data wouldn't it be nice if i can compress my data somehow before sending it to the other
side and then the other side can of course be coded and get back the json that is what protobufs
that you do there are format for you to store data in an extremely compressed manner
how do you define your format why do you have to define your format here why can't i just give a random
json over here it expects you to give the format it in fact gives you expects you to give extremely
granular detail of your types okay you know the string name equal to one i'll come to what this one
## [30:00]
is but the reason you have to give this one two on each and every field is because when it's compressing
data uh these are called field numbers basically let's start from the top what have we learned
protobufs is a format to store data or transfer data over the wire which is better than json it compresses
your data a lot it's like zipping your data before storing it let's say in your file system and
the way to define your schema is first you have to describe the shape of your data we just focus on this
no need to focus on this even though this is should be straightforward to understand but let's ignore
this let's just focus here you first have to describe the schema of your data and then
## [30:30]
you can you know take any data compress and decompress it what does the schema have number one it has
this thing called as a message a message basically where is that screenshot oh i'll keep it finally
never mind a message basically is the data that you would want to store or transfer ever so if you
have you know an e-commerce website then there would be a message called catalog there would be
message called items a message called cart if you have a game then you'll have a message called
characters you have a message called direction in which you are moving so on and so forth anything that needs to be
transferred over the wire any data that you want to store you create a message for it you give it a
name and then you describe all the types this is like an object right an object in javascript
this is a string the only weird thing is why is why we're giving every field a number your number
## [31:00]
is one and your number is two if you look at this other message that i have called get person by name
request there also i'm giving it a number and the answer is these are called field numbers and the
reason you need them is because you might change your schema right you might move this up
in the future by mistake for some reason so these numbers are attached to every type so whenever your data is
being encoded and decoded it remains backward compatible it if you buy mistake move this
below and move this up your compression and decompression will completely change unless
you have some number attached to every field which is why you need these sequence numbers usually you
see them go from one two three four five no one you know complicates this at all you give the first
one a field number of one second one a field number of two so on and so forth so this is just
## [31:30]
something extra you need to do whenever you're creating protobufs um again this is just
protobufs we're discussing we have not yet reached grpc just how do you store data in a compressed format
specifically the format being pbs we've understood this let's try to store some data on a file system
in a compressed manner and then see does it really give a benefit basically whatever this website is
doing to convert you know this to this i've written some node.js code that lets you do the same thing
we don't have to do it uh if you look at the code it uses this library called protobuf.js which pretty
much if you give it a schema for example if you give it a dot proto file which you know is this file
## [32:00]
right here and you tell it hey i want to create a person and i want to encode it in this person
message and you store it in a file you can look at the contents of the file they look very similar to
what you see over here and you can actually see the size of the file uh compared to you know json
file you can also read back this file that's what i'm doing here and then you know decode it back
to a json and log the json basically the same thing this website is doing i've written the same
code here in node.js to do the same thing load a proto file similar to how these guys are loading
a proto file over here give it the path then get the person message from there which is you know the
thing i have to do here and click on person then create an in memory person object which is what i'm doing
## [32:30]
over here by pasting this then encode it which means click on the encode button and you know get
back the final contents that you see here then i also store these contents in the file i can
explore this file look at it it'll be an extremely compressed file i can also decode the data by
reading from the file and then decoding it here in this variable if i log it i will still see the
original json if you compare the sizes the pdf size will be 9 kilobytes compared to if you store
the same thing in json format if you store something like this in a file it's 31 bytes so as you
can see like four times the benefit when it comes to storing the file it's pretty much just compressing your file
do we understand protobufs and why they are used they're basically this website covers everything
## [33:00]
of why you need a program you need it to compress data only before you compress it you have to
describe your schema over here and you know only then you compress and decompress the other thing
that i sort of ignored was along with the message it lets you define one more thing this one more
thing is called a service which as the name suggests microservices what do you do when you get
multiple frontends and backends you create microservices what was the thing that i saw in the first
slide these are three different microservices so what would this service section be it basically means
what all functions does this service support and you can say hey it supports a remote procedure call
## [33:30]
called add person which takes a person as an input and returns a person as an output and similarly a
remote procedure call called get person by name which takes this other message as an input which you know
has a spring basically so it takes this other you can't simply write string over here basically you have
to create another message and say that the input is this other message this returns a person if a
person with that name actually exists so this is very similar to the open api spec file you're describing all
of your schemas and you're describing all of your methods so if you look at this file it's actually
just the format is different that is a yaml file this is a proto their own schema but both of them
let you describe your final service of course there is no implementation logic here how do you implement
## [34:00]
these functions what do what does add person do what does get person by name do we haven't written
that but this file you can describe your messages as well as your services do we understand
how to create a proto file and why is it used what are proto buffs and you know this message we
haven't transferred this message over the while yet we have just stored it in a file but do we
understand the benefits of protobufs sort of do 78 percent let me look at q and a for five minutes i
wouldn't have thought this would be this difficult concept but we will look at um the bin extension
not necessarily consulting whatever format you want is protobuf.js like sending the metadata of the
implementation from one service to the call service no protobuf.js at least over here is just compressing
## [34:30]
it on my own machine similar to how when i click on the encode button how it takes this data from my
machine my browser and puts it over here similarly protobuf.js is right now taking this person object
and storing it in my machine it is not storing it you know sending it over the web yet what are services
so protobuf is actually just a data compression library you use it for data you don't really use
it for services it lets you define services okay if you ever so why was pbfs introduced we need to
compress data but why was this data compression needed at that point in time you already have zip it was
needed because whenever you do rpcs you send a lot of data you send json data which is bad so whoever
## [35:00]
wrote and this is my assumption maybe they wrote it with a different thing in their mind but whoever
wrote proto assume they said of course you should describe the data but eventually this will be used in a rpc
framework right or it will be used in an http server so along with describing your schema
describe your services describe what all methods does your backend support if you are going to create
an rpc backend what all methods will it have what all methods can people call over there and you know
what inputs do these methods get what outputs do these methods get let's say you're creating a
simple person service where someone can come and register themselves okay hey my name is this
## [35:30]
and my age is this and they can get back their details hey this is my name can i get back my age
so these are the two functions that are back in this or two remote procedure calls that are back in
to support we have just described the type here the implementation of these can be done in grpc
or you know some different rpc framework but proto bugs don't care about implementation specifically
of implementation of services they let you describe data let you compress data let you decompress data
they don't let you describe any node.js logic for you know the actual implementation of these two
that implementation you can do in any language of your choice be it golan uh javascript it gives you
very nice constructs to do those implementations finally by constructs i mean you know given this file
## [36:00]
you can auto generate a bunch of code and you just use or at least auto generate a bunch of
types if you go to the final slides you will see when i write i add in types over here given this
file it will generate a bunch of typescript code for us that we can simply use in our node.js process
so protobuf like the benefit of describing the services you can auto generate a lot of code but
yes protobufs have nothing to do with the service they only worry about the message you know compressing
the message and decompressing the message let's look at a little more q a code execution let's
quickly execute this code let's copy this let's create a new file called index 2.js let's paste it
let's do a npm install protobuf.js let's do node index 2.js and you will see since
## [36:30]
file doesn't exist a.proto i need to create a a.proto file inside the a.proto file i will paste
either all the code or even this much is good enough because i'm only using the person object
i will re-run index 2.js and it says person serialized and saved in person.bin if i do a cat
person.bin it will probably show me you know whatever the contents are which it says it shows me alice
over here but you know it's compressed in a certain way the number is also somewhere the age is also
somewhere here you just cannot see it uh you can also convert this into hex or you know whatever the
formats were on this website basics before hex and you know uh look at the final thing here of course from the
## [37:00]
negative right now you can tell but as your data becomes very big you won't be able to you know
decode or understand this data at all this is a very simple object which is why you're able to see
alice over here if you look at the size of this file the person.bin file you can call it person.txt
does not matter um it's four kilobytes it's actually nine bytes stored on my os for some
reason but like it is the real size is nine bytes only versus if i store a.json file which has this
contents right here and you know look at the size of an a.json you will see the size is 28 kilobytes so
slightly higher you can also you know compress this is only if you want if you really want to optimize
## [37:30]
my json i actually can you know i can remove all the spaces that will reduce the size a bit
but you know at scale so i can agree if i want i can reduce the size of my json but not beyond the
point oh beyond the point you know you need to compress somehow and pdfs are one way to compress
data um why can't we compress you can compress using any generic um compression framework the problem is
how will you write your code will you you know in your server finally let's say
this is your server what will you do you will be like okay i'm going to return the data
and you have to do something not compress you can do that but you have a lot of application logic which will have
let's say the gzip library you can do that uh but you know when you're using grpc you will see you
## [38:00]
don't even have to do it automatically converts your data into uh pbfs on both the sites so you know
but yes you can manually do it as well and use a different compression format a.json extensive
in storage speed is pbf time consuming if your question is is serializing and deserializing
protobufs time consume more time is this is the guy you want to pbf uh pbf versus json time to compress
seems like it isn't they read about it basically it is definitely less in storage i would assume
it is uh easier to pass as well as in the time it takes for a server to pass a json versus the pbf
## [38:30]
is lesser um but you can read about it this is something i wouldn't quote
what algorithm is used by drpc slash protobufs no idea probably have their own sort of algorithm to
compress or you know maybe there's some standard uh algorithm they follow no idea never looked
that deep into it can we do nested compression for more compress what is that what does nested compression
mean decompressing okay let me go pull now are we good to go guys
can we proceed to grpc given we sort of understand um protobufs already great 90 great let's proceed
to the final thing the real thing we have to learn today which was grpc types in previous this is a
## [39:00]
more comprehensive list of things you can put in a protobuf file you know you can have int32 int64
unsigned ints unsigned int64 floatable boolean all that jazz so you know these objects can be extremely
complex you can also have uh arrays let's see if you ever have a person object which has you know multiple
phone numbers uh which are string you can write repeat it over here and then the final thing that is
generated the final thing that is expected here is an array of strings so it pretty much lets you do
describe any shape of data um it you know has a bunch of these primitive types not just integers but
floats as well not just floats but strings as well as well you can also store bytes if you want um
it also has this concept of enums which same as enums in typescripts same as enums in rust
## [39:30]
it lets you describe the variants of something for example you know um this enum can be used where oh
should have had something else here there you go if i describe this enum called phone type which can
be you know either mobile phone or home phone if you have a landline or work phone you can use it
over here like this which means you know this type can only have three variants it can either be zero
one or two basically or whatever phone mobile home or work if you want to explore this you can just
copy this and paste it here and copy phone number paste it here and then you know try to encode the
phone number okay the phone number has a number which is let's say some long string and then has the
## [40:00]
type which is let's say two so if encode this i get some compressed data if i remove this and i decode it
it says the type is work because when i was compressing i compressed it using two if i compress it using
one then of course it will return the same thing or if i compress it using home um then you know when
i decode it i will see the second thing over here so like feel free to play with all the types there are
not too many of them uh this list is good enough basically if you have an understanding of all of
these primitives and uh enums in case you need it maps in case you really want to get fancy although
## [40:30]
i have not seen maps in most or any of the protocols that i've used um and this is a more complicated
protocol if you'd like to look at it um but nothing different from what we already had uh just that
you can have multiple types and you can know your protofile can be extremely complex um let's
proceed um and you write some code um let's start with do we need a break guys it's 8 pm just wanna
make sure uh should we take a break before you move to code grpc do we need a break yes or no
oh oopsie baby bang um slightly leaning towards a yes let's take a small one then uh let's meet
back in five minutes uh let's meet at 8 10. i'll answer some questions until then looking at q a um
## [41:00]
anything that is let me just open chat i guess that's easier for everyone um after the break we'll
simply be going through uh implementing well understanding glpc first and implementing it
any questions much of them are protobufs bosch compatible i don't know good question both uh
data stored on the solana blockchain bosch is just like it stores the data in bytes finally uh
it isn't a format um what is this switch from bosch to protobufs
## [41:30]
the main benefit i can tell you proto is upgradability and breaking to be ideal the other
benefit convention with respect to being ignostive languages and reading the accounts this is the
benefit of ignostive languages and reading okay it's also sealed by bosch plus idl and currently
many for angles so yeah basically what they're saying is bosch plus an idl which you know is the
what does id stand for interface development language something like that is enough i don't know what
why they uh did like this was closed or was this closed still open uh but yeah what's your question
again are protobufs and bosch comparable oh comparable i would have thought before reading this if they're not
but like what is bosch is it a data i don't think it's a data complex it just lets you convert things into bytes i think
## [42:00]
binary object representation serializer for hashing is the bosch binary which is it's also format it
seems i would have my assumption at this point was it's simply simply converting to bytes but bosch
binary which sort of does for critical projects bosch stands for the binary or hatching it means
you can use a project as it practices yeah i would say after this reading they are sort of comparable
and you know both of them compress data uh i would have assumed and this i might actually be right on
this game watch is converted into bytes uh and these guys uh i would assume you know let you encode into the
## [42:30]
right like this they have the wrong algorithm good question uh rpc is just a function call over the
network rather than native function call which means it's slower than it comes in college correct
here comes drpc which is just protobufs to minimize the time of computation okay yes exactly um so it's
language independent yeah we will be doing reviews at like 10 tmos probably on youtube live i want to
ask for trpc since the benefit was types but it needed to be in mono repos front ends and back ends and
in front end we were importing types from chemistry yeah you can import types but you know you have to
explicitly import types on the back end and put them there if you use the rpc you don't have to do any
imports you change the function signature in one place it automatically you know starts to throw
## [43:00]
an error in the front end you don't need the rpc if you use monorepos but if you uh want like if you
don't want to explicitly even if you have monorepos you explicitly import the type on the front end right
the rpc takes that away as well so there's a mild benefit although i've seen you know fairly minimal
implementation of the rpc now no one will use it basically give a real life example if we need an rpc
and where are an rpc is not valid give a real life example of you don't need rpc http is good enough
so there's no you know in this specific use case you should use an rpc there are use cases where you
should use grpc because it compresses data but you can compress data yourself as well is there a clear
## [43:30]
example here you should use rpc here you should use axios and the answer probably is if you have in your
company a lot of uh you know languages a lot of teams we think this is very common in a big company
like goldman everyone is doing you know rpc is left right and center because every team implements
their code in their own language and they can expose it over http but usually you know in at least this
happened at gold but i'm assuming this happens in most big companies you know you have bunch of java
logic this is team 1 that has written one java project and then this team 2 that has written another
java project and team 3 and all of them export slash you know put their um what do you call it um
## [44:00]
auto-generated clients or you know whatever methods basically that other teams can use and you know
they bring this create in this java code and then just do a bunch of function calls so that
this client all it has to do is do a function call for example you know some which of course under the
hood sends an http request and you know gets back the response so i've seen this used fairly commonly
in big companies which have a lot of services and you know where you don't want to get into the
logic of what are you actually writing you simply want to call a function which under the hood you
know somehow reaches here and you know gets back the response that's one case i've seen it used
popularly can you still use it do without it yes you always you know use http you don't need rpc
## [44:30]
all right i'll be back in two minutes i need to grab some water guys so two more minutes then we'll start
what did i want to do it's going to check oh yes ready that's good back in two ways
Thank you.
## [45:00]
All right. Sorry about that. Let's proceed. Cool. Let's get into some coding now. Let's write a GRPC server. If you remember the express class, the first class in which you learned about express, this is going to be a similar class where we're going to learn about how to let people all around the world access some services of yours, call some functions.
## [45:30]
If you have a sum function that you've written, that takes two arguments, a, b, and you know, does some math on it, c equal to a plus b, and then returns c.
If you've written this method, and let's say this is a very complex problem. This isn't, but let's say it was, or you know, if you've written a lot of logic for a social media website, then you want to expose it over the internet for people to interact with your services.
## [46:00]
One way to do that is HTTP. Another way to do that is remote procedure calls or RPC. What are we learning? GRPC, which is, I don't know, the G stands for, probably stands for Google, or maybe something else.
But what are we learning? We're learning about how can people talk to your services? How can you create a GRPC backend rather than creating a HTTP backend?
What happens when you use express? You create an HTTP backend. What are we creating? We are creating a GRPC backend. What are the benefits of GRPC? We can get to eventually.
But how do you create a GRPC backend? How do you expose functionality from it? Number one, you have to write a protofile. This is bare minimum, okay, irrespective of what language you are writing your code in.
## [46:30]
In this case, we're writing it in JavaScript, but we could write it in Golang also. We could write it in Rust also. Irrespective of which language you are writing it in, you first have to describe this protofile.
The benefit of, one more benefit of GRPC is, okay, as long as you've written this, you can implement this in whatever language you want. Can be Node.js, can be Golang. We'll be implementing it in Node.js.
Let's say we have a very simple service. It's called, it has a message called person. It has a service, which is called address book service, don't ask why.
And it lets you do two things. Add a person and get the details of a person. This can be thought of as two HTTP endpoints, one for signing up, one for putting your details on a server, and another one for getting your details back from a server.
## [47:00]
Only, rather than having two HTTP endpoints, these are two remote procedure calls. This has zero implementation. I have not written any logic over here. This is just the shape of my final service.
I need to implement this now in Node.js. So first of all, make sure you have this file handy. Whenever we'll be writing the code, we'll be sort of needing this specific file.
Implementing the services using GRPC. If you go to grpc.io, you'll basically find how you can,
given a proto file, given a file that looks like this, how can you implement it in any language of your choice? You can create your backend in any language and your backend will follow the same format.
## [47:30]
It'll have two functions that people all around the world can call. Depends on you where you want to do the implementation. The benefit of using GRPC is at the center, there is this proto file.
And given this proto file, you can write your backend code in whatever language you want. Let's say Node or Golang or whatever the language. And whoever is calling it right, it will give you auto-generated clients for those languages as well.
If let's say you're making this RPC call from a Rust process, given this proto file, you can auto-generate a client. What is a client? A small file in Rust that has, you know, a function called whatever, add sum, let's say.
## [48:00]
This Rust process, this Rust file can simply call the sum function and, you know, it will eventually reach whatever backend you've written. So it's highly language agnostic, both on the client side and on the server side.
Given this single proto file, you can do an implementation in whatever language you want. You can call the RPC in whatever language you want. It will give you auto-generated clients for every language.
What are we writing it in? At least the backend we're writing in Node.js. The clients, we can write in any language, doesn't matter. We can see, you know, we can do an RPC irrespective of the language.
## [48:30]
Let's initialize an empty TypeScript project. And then, you know, start to write some code. If you want to follow along, feel free to. If not, also that's fine. This isn't too much code that we'll be writing today.
First thing you have to do is initialize the project. I can create a fresh project here called grpcweek24 npm init-5 to initialize an empty package.json and then ntxttc-init to initialize.
tsconfig.json. This have done many times. So I'm assuming this is very straightforward. I'm going to open this in Visual Studio Code next.
Again, I've only followed step one and step two over here in a fresh folder that I created.
## [49:00]
File, open, this is the empty project that I have. If you want, you can go to tsconfig.json and change the rootdir to be source and the outdir to be dist. Even if you don't do it, it is fine.
We have a single file where we'll be writing all the code. So you don't need as good structuring at all. Feel free to put it.
So what have I done? Initialize a package.json, initialize a tsconfig, add it a outdir and a rootdir.
This thing right here. And then maybe create a source slash index.ts file where we'll be writing all of our grpc code.
## [49:30]
Also, you should have the a.proto file handy, whatever you want to call it. You can call it, you know, message.proto.
I'm just going to call it a.proto because that's what I use throughout. First thing you have to do is copy over your proto logic in a .proto file.
So I have source slash index.ts and source slash a.proto.
This file, you know, keeps on getting bigger as your application gets bigger. This is similar to the open api spec file.
You maintain it along with your code. As your code grows, as your application grows, so does the a.proto file.
If you in the future add another function called, you know, delete user, let's say, delete user by name, then you will add this to this file.
## [50:00]
If you support more endpoints or more RPC functions, then you'll have to describe more and more RPCs in this service.
So you're also defining multiple sources, but let's not go there.
This file will grow as time goes by as your application size increases.
This is defining the proto file. Let's describe the implementation next.
Again, this could be any language, but we're going to use index.javascript.
This much code is actually enough to do that. The library that we're using is at grpc slash grpcjs.
This, I think, is an official library. We're also using a at grpc slash protoloader library, which I think is unofficial.
## [50:30]
I think this is also official. It comes from at grpc.
So both of these are official libraries that the grpc foundation provides for JavaScript.
They provide similar libraries for other languages as well.
Let me copy the code and paste it.
But before I do anything else, I need to do a npm install at, oh, this is TypeScript.
That's fine.
At grpc slash grpc dash jess at grpc slash protoloader.
Basically all the dependencies I need to bring into my code base.
See if that fixes errors. It does.
So what did I do? I installed the libraries.
This step was also present here as step number three.
## [51:00]
So initialize the Node.js project, initialize TypeScript, add the dependencies, create the proto file which has your services as well as your messages.
And finally, the code that we write, that finally implements the grpc protocol.
Just how we have used express in the past to create an HTTP server, we are using at grpc slash grpcjs to start a grpc server.
It is a different protocol.
Just how HTTP is a protocol that follows a certain format.
You know, it's described somewhere in some file.
This is how an HTTP protocol should look like.
Similarly, grpc is a protocol.
And the library we are using to implement grpc is at grpc slash grpcjs.
## [51:30]
Are there other libraries?
Probably.
But this is the official one.
The first thing you do is load the proto file by doing a protoloader.loadsync.
This means this will load it synchronously.
Which means, you know, the thread will be stuck here, which is fine.
Before your application starts, there can be a heavy synchronous process that runs.
It will read this file and, you know, package definition most probably parses your proto file.
What does parsing mean?
I mean, it understands, getcha, dot, person is a message and, you know, add service book is a service.
Add service book, dot, add person is an RPC, so on and so forth.
So it parses your proto file.
And then we finally do a grpc, which comes from the official library, dot load package definition.
## [52:00]
With this package definition.
Basically, we get the proto file and we put it inside a grpc function by calling grpc.load package definition.
What does this do?
Probably just loads the proto file, you know.
Still doesn't, still we haven't implemented any of our grpc services.
Still we haven't started a server yet.
We haven't done an app.listen like we used to do in Express.
Ignore this in-memory object.
We are not using a database yet, which is why I just put everything in a variable.
Eventually, you should join a database, store the users over there.
For now, we just have a, you can have an empty array or, you know, a more complex array, it doesn't matter.
## [52:30]
And lastly, this is the implementation.
The add person function.
But notice, the argument that it gets isn't, you know, as simple as a person object.
What was the service over here?
It said, if the add person function gets a person as an argument.
But the arguments that you get in grpc.js include two things.
A call, which means all the details of the function call.
And a callback, which is something you call with the response.
Basically, this call object is similar to the rec object in Express.
We used to do a rec.body.id.
Here we do a call.request.name and call.request.age to get the inputs from the user.
## [53:00]
And this callback object that you get, the second object, is similar to response.
You can actually, you know, if you feel more comfortable, you can make this rec and make this rest.
That is fine as well.
But you're not going to name it call and callback because that's just, I mentioned.
This has all your input details, which for the add person function, what were the input details?
You get back, you get a person object as an input, which has a name and an age.
So you can do a call.request.name to get the name, call.request.age to get the age.
And just, you know, maybe store it in this in-memory object for now.
You should ideally store it in a database, do a bunch of other checks.
Yes, you know, you get the idea.
## [53:30]
But now we're storing it in an in-memory object.
And callback, as I said, is similar to doing a rest.json.
Okay, it takes two arguments.
First argument is an error.
If there was any error, then you actually throw an error here, you know, pass an error object.
In our case, there is no error, which is why we pass null as the first argument.
And the final person that was created, this in-memory object, as the second argument.
Notice, you did not have to write any PBF compression logic, any PBF decompression logic.
It was automatically done by the gRPC library.
This is why gRPC is, you know, popular.
Okay, you get the benefits of protobuffs under the hood.
## [54:00]
When I call this, the data reaches back to the other side using protobuffs only.
But I did not have to write any, you know, PBF.js.encode logic.
It automatically under the hood does it.
What does it?
This library, you know, gRPC.js library for me does it.
Not probably that's library, that's good.
Lastly, we create a server.
Think of this as, you know, const app equal to express to actually create the gRPC server.
Server.addService.
Think of this as, you know, app.use.
Any request that's coming to slash person should go to, you know, some,
## [54:30]
route handler.
Server.addService.
You would have multiple services, right?
This protofile, right now we had a single service.
Might have a new, you know, to-do service in the future.
So as you have more and more services, you can register them one by one.
And if you remember from express, we were doing things like these from time to time.
Slash API slash v1 slash user.
Go to the user handler.
And then any request that's coming to slash API slash v1 slash to-dos.
Then go to the to-dos handler.
So just a better way to structure all of your services separately.
We have a single one right now.
So we do a server.addService.
Person proto, where does this come from?
Here.
## [55:00]
Person proto.
So basically the object that we got when you did a grpc.loadpack definition.
.addBookService.
Then I have to add some TypeScript logic here.
If you ignore it, it breaks.
We'll get to how you fix TypeScript in the next one.
But, you know, that is why I had to add this.
As service client controller, how did I reach this?
I went to the definition and, you know, saw what the other was and then figured out,
get some, amongst the many things that even passed as an argument, you know,
only this will work or this will make TypeScript happy.
And so I did a type assertion here.
We will get rid of this in the next slide.
But, yeah, you can also T-signore it if you want.
If you feel this is weird syntax, feel free to just do, you know, this.
## [55:30]
That will work as well.
But we'll fix it, actually, but it's the next one.
.service.
So basically, you actually need this.
Person proto, .address book service, .addPerson.
Sorry, .service is what you put over here as the first argument.
Basically, it means register this service with these functions.
Right now, I've only put the addPerson function here.
I can put, you know, if I want, I can put the other function here as well,
which was, what was it called?
Delete, oh, sorry, get rid of this.
GetPersonByName.
And then, you know, add another function that handles that specific RPC call.
## [56:00]
Let's just stick to one for now.
But in the next slide, we'll be adding the other one as well.
But this is the final code that I had to write.
Let me make this more so it can be read together.
Let's recap the code from top to bottom.
We import a bunch of things, very similar to how we import a bunch of libraries
when we're using Express.
We import Express.
Then we bootstrapped a person proto object
which sort of has your, has the details of your proto file,
understands that there's an address, book, service, there's a message, so on and so forth.
Function, addPerson, we define the final implementation.
This is throwing some TypeScript errors.
Specifically, you know, since we've not given it any types to the arguments,
## [56:30]
we'll fix this in the next slide.
We initialize the server.
We add a service.
We give, here, the addPerson function will be handled by this guy.
And, you know, if we have more, then we have to give more functions here.
Finally, we say, start the server by doing a server.
SendPerson.bindasync, give it a port to start on, and then, you know, server.start.
Very similar to how you do app.listen3000 in Express.
Do we highly understand the code?
How are we doing?
Let's do a poll.
We still have to start this process, you know, hit it from a ZRPC client.
But how are we doing right now?
Not great.
We will take a breather, and we will look at Q&A.
## [57:00]
What is this addPerson, addPerson?
Great question.
It is the second argument to the addService function.
It says, here, add this specific service, the adbook service.
These are the handlers for it.
What does handlers mean?
Here, the final RPC functions.
What is the RPC?
Remote Procedure Call.
It says, this is the final procedure.
The addPerson function.
I can also copy this from here, and, you know, simply paste it here.
Something like this.
Here, addPerson is this function.
This is the handler for the addPerson RPC.
Whoever calls the addPerson function, this is the handler for it.
## [57:30]
I just defined it separately to, you know, keep the logic clean.
But that is what this second argument is.
The second argument is all the handlers for this service.
What was the other RPC here?
GetPersonByName.
So I can actually also add this person by name.
If the handler for this is going to be a function called getPersonByName.
And then define that function here.
What will this function do?
It will take, again, two inputs, call and callback.
What are the inputs that come to the getPersonByName function?
It is this getPersonByName request message, which means it will have a name over here.
## [58:00]
So what can I do?
I can do const name equal to call.request.name.
And then I can be like const person equal to persons.find.
X.name equal to name.
And then I can, you know, return this.
Something like this.
So that is what, you know, this second argument over here is.
It is registering all of your services.
AddPerson, this is the handler for it.
GetPersonByName, this is the handler for it.
Recap of the code.
Let's start from the, bindSync repeat.
BindSync or loadSync?
## [58:30]
BindSync.
This is basically, it's bindAsync by the way, but basically means it's similar to server or app.listen3000express.
What does this do?
It actually starts to listen on the 3000 port for this, on this machine, right?
And any HTTP request it starts to handle.
Similarly, server.bindAsync starts to listen on port 50051 so that whenever I, you know, try to hit this specific gRPC server, there is something running on this port, on this machine where, you know, I have to send the request.
The final request that I'll be sending out will be to, you know, localhost colon 50051.
Recap of the code.
Let's start from the top.
## [59:00]
Firstly, I import two libraries, gRPC library and the proto-loader library.
The proto-loader library is a library that lets you, most probably, parse an a.proto file.
You give it the location of a file, which, you know, this syntax looks weird.
I don't think you need a path.sign.
I think this will work as well.
But if it doesn't work, what does the other syntax do?
Basically, it does a path.join, underscore, underscore, dename, and this basically means gets the current directory and adds a.proto to the end of it.
So the final thing that you will see over here would look something like this, slash users, slash keywords, slash projects, slash, you know, dot, dot, slash a.proto.
That's what the path library is used for, to join various directories together.
## [59:30]
So, you know, if there's a dot slash here, it gets it out of a dot and, you know, finally, gives you a nice path.
Most probably, you don't need it.
You can just give it dot slash a.proto and it'll work.
Either way, we give it the location of our proto file.
And then we do a person proto, which is like, load the definition of this proto over here.
What this doesn't have to have, no idea.
Similar to, you know, just calling const app equal to express.
What does this do?
It creates an instance of whatever this return, right?
And then you can call a bunch of functions on it.
For example, app.listen or app.get.
Similarly, this person proto is an object that you use to eventually register services.
Okay, our person proto.
## [60:00]
Not register services.
Basically, I guess this will be the name of a service or something.
It's probably best for you.
You get the idea.
We initialize a server over here.
And we do a server dot add service.
Person proto dot.
Yeah, this is like a code that's hard to explain, but it should be obvious.
Let me zoom this out a bit.
This is all the code that we've written.
Let's try to build intuition from the top one more time.
We define a function.
This is our final RPC function.
This is the function that will finally be called.
Let's get it out of the other function.
Let's make the code much simpler to understand.
This is the code that we've written.
## [60:30]
Think of this as some bootstrap, some imports we've done.
We initialize a grpc server by doing a const server equal to new grpc.server,
similar to const app equal to express.
We do a server dot bind async or app dot listen like we used to an express.
This is something we've done in express many times.
This and this hopefully is straightforward.
If I create an express server, if I go to update right now
and quickly create an express server, how will it look?
It looks something like this, right?
const express equal to require express, const app equal to express
## [61:00]
and then app dot listen 3000.
This much code is enough to start an HTTP server
that is listening on port 3000.
I haven't written any implementation logic.
I haven't written any routes right now.
But I started an HTTP server that of course handles nothing.
There is no handler for any incoming request right now.
But if I go here, this is similar.
If I remove all of this logic, I initialize a grpc server
and then I do a server dot bind async this.
I simply start a grpc server that is running on a certain port
and listening for incoming requests.
I have not described any of my services.
## [61:30]
How do you describe a service here or describe an endpoint here?
You do something like this.
Here, if there's a get request, then you do whatever you want.
Yes, dot JSON, whatever message you want to return.
And similarly, if you want to describe a service over here,
you say server dot add service, the type of the service,
the name of the service, whatever this returns.
I would assume this returns a string, but I could be wrong.
And then the actual implementation.
The add person key implementation exists over here.
I would also do this, right?
App dot get slash, comma, add person.
And then I would have a function called add person,
which takes two things as input, rec and res.
## [62:00]
And then, you know, does whatever it wants to do.
It finally returns a res.json, whatever.
So that's how I would write a get handler on slash
that routes the request to this function.
And similarly, what have I done here?
I've said add a service.
In case there's an incoming request on the add person RPC,
forward it to this function.
And this function right now has some logic, but, you know,
yeah, it has in-memory logic to push to a person's array
and then, you know, returns back to the end user.
Hey, there you go.
This is the person that was just created.
Similar to how here I do res.json.
So, do we understand it now?
Hopefully, you know, express on the side.
Let's see.
If not, we'll go with it again.
## [62:30]
That's fine.
Because, you know, this pretty much it.
It's just adding some type fit after this.
And then, you know, some more code.
All right.
We don't understand it.
Cool.
Great.
So given we have this, question is, how do you call it?
How do I send a request and make sure things work?
And the answer is, number one, you start the server.
How do you do that in a TypeScript project?
Asc-b to compile your code and node dist slash index.js2.
Start your code.
It says a.a.pro doesn't exist.
You'll have to copy the a.proto file over to the dist folder or you can do a dot dot slash
a.proto here.
Either works.
But, you know, it will not find the proto file in dist slash proto.
So, you have to find the, give it the right location.
Let's try that one more time.
## [63:00]
Still another.
Cannot find a.proto.
Oh, it's in the source folder.
Okay.
There we go.
The server has started.
How can I send it a request?
GRPC is a popular protocol.
Just like HTTP is a popular protocol, so is GRPC.
Postman, whenever you go to Postman and click on File, New, it lets you create not just an
HTTP request, not just a WebSocket request, but even a GRPC request.
So, you can go to File, select New, and click on GRPC here.
Then, you can start to, you know, send a GRPC request.
Give it a URL, which in my case is GRPC colon slash slash.
## [63:30]
That's right, but let's see.
Localhost colon, 50051.
Select a method.
How do you put a method here?
What's the easiest way?
Should I put ad person?
Or can I do something else?
Thankfully, we have the .proto file.
If you remember, I said initially when I opened Excel at all, okay, the proto file, you can
not just generate some basic code to start a GRPC, Node.js backend.
You can also generate some code to do client-side stuff.
You can give this proto file to the client.
Then the client will understand, okay, these are the methods I need to call.
And Postman is just another client.
Very similar to Rust.
You can send a request from Rust.
You can also send a request from Postman.
## [64:00]
So you can import your proto file.
Import a proto file from, you know, your file system.
And once you do, you can pretty much, you know, it'll give you a bunch of methods that
your backend supports.
My proto had this delete user as well, which is why you see it.
But, you know, let's say the ad person is the method that you want to call.
So you can select the method automatically.
You can also just write this, but, you know, that's the whole benefit of using a proto file.
Okay.
You get automatically generated clients.
It could automatically tell, okay, these are the three functions.
Which one do you want to call?
And I selected that person.
Finally, you can write a message, which will be, you know, whatever.
## [64:30]
This is my name.
And then this is my age.
And, you know, invoke a function.
As you can see, it doesn't say send request.
It says invoke because you're invoking a function somewhere else.
Click on it.
It returns me back my, you know, name and age, which most probably means the code is working as expected
because, you know, this is what the code looks like.
It probably pushed this to the person's array.
And then because callback was called with null and person, this person is what I got here on the front end.
So most probably it works.
You can also just implement the other service, you know, the get user service to actually confirm if it is working.
And, you know, just get call get user by and send your name.
And if you get back the right response here, it means your thing is working.
## [65:00]
Most probably it is.
If you don't understand this, this is just error first callbacks.
A lot of times, very common in Golang, you know, when you're calling a callback, the first argument is an error.
And if it is null, it means there is no error.
And the second argument is the actual thing that you want to return.
That's why you have to write it this way.
It's just a common pattern.
It's called error first callbacks that, you know, GRPC sort of fuses.
All right.
Do we understand this?
How can we create a server?
And how can we sort of use Postman to, you know, send a request to it?
Of course, eventually you won't be sending requests via Postman.
You'll be sending them via a React application or whatever.
But we're good to go.
Can we proceed from here?
Something's up with the polls.
## [65:30]
Launch.
Yeah, I can't.
Oh, there you go.
The last thing after this is just cleaning up the code and adding some types.
But yeah, it seems like something's up with polls.
Yep.
Zoom is being a little...
Let me try that one more time.
If not, we'll just proceed.
Without the poll, we just have to understand one small thing.
And then, of course, we'll open it for Q&A.
All right.
There we go.
Okay.
We're good to go.
Sort of.
Sort of.
85% is decent.
Let's finish the last slide.
And then, of course, we'll open it up for questions.
## [66:00]
The last slide here.
Basically, this code is slightly ugly.
And by ugly, I mean, you know, I'm using TSignore in a few places.
But that's not great.
There's no point of using TypeScript if you're using TSignore everywhere.
So how do you get better types in this specific, you know, server is what the next section is going to be.
Thankfully, the library that we were using, ProtoLoader, had a section at the end.
So I was also Googling this.
I've used Proto, but not in a Node.js project or like GRPC in a Golang project.
So I was Googling this.
How do you get better types?
When I wrote the code initially, you know, I could see the types are really bad.
You know, thankfully, at the bottom of this library, the ProtoLoader library that we're using,
## [66:30]
this library right here, there was a section that said, you know, if you need TypeScript files, you can use the ProtoLoaderGenTypes.
I don't know if this is the right, or like the only way, there are probably other ways to generate types.
But this is why.
This library gives you a script called ProtoLoaderGenTypes that lets you generate types.
These are all the options.
The question is, where is this ProtoLoaderGenTypes CLI, CLI stands for Command Line Interface.
These guys say it comes baked in with this library.
So basically, you know, when you did an NPM install of at proto slash, sorry, GRPC slash ProtoLoader, which is, you know, this library right here.
Along with all the main code it brought, it also brought one more file.
## [67:00]
So if I do a node, dist, sorry, node modules slash at GRPC slash ProtoLoader slash build slash bin slash, there's a script over here called ProtoLoaderGenTypes.
They just, it's a very ugly way to do it.
They should probably give you a CLI, but whatever.
They give you this file, which is effectively a JavaScript file that lets you generate the types of a proto file.
Given a proto file, it gives you a very nice type that you can use in this file.
So you can get away with all the, you know, TSA nodes that you're using.
So what do you do next?
They give you a script that you can run, which is, you know, this script right here.
I think I've pasted it the same here as well.
So you can just copy this code right here.
## [67:30]
Give it your a.proto as an input and give it an out directory.
You can generate all the typescript files, generate all the types in the generated folder.
Or you can rename this to whatever you want.
If you paste this script over here, it says no such file exists because a.proto exists in dot slash source for me.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
## [68:00]
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
## [68:30]
./source/a.proto
And there you go.
After I run this command,
you should run it on your machine as well
if you're following along.
Again, it's a script present in ./knownmodule/addgrpcs.
## [69:00]
When you run this command
and give it this as an input
and give it the out directory as generated,
it generates a bunch of types for you.
As you can see, the best thing it generated is.
This is a.ts file.
Why is there a types of types here?
I don't know.
There are actually here.
I don't know why.
We'll see why that.
We'll see.
That's actually just vscode.
So let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
## [69:30]
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
## [70:00]
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
Let's try that one more time.
## [70:30]
If you remember, I had, you know, a bunch of ugly code over here that I finally PS ignored.
If you remember, I did something like this as unknown or as some server, some type over here.
If you automatically generate types, if you create this generated folder, then amongst the many things it returns you.
It returns you this global proto grpc type that you can just set over here, I think.
Of course, I can import it.
Oh, that makes sense.
I need to just move the generated folder to source.
So the generated folder I have outside the source directory, which is why there are a bunch of type errors.
## [71:00]
So I just need to move it here.
And then things should be fine.
There you go.
And yeah, as you can see, it's already throwing an error and telling me.
Get person by name request person.
Maybe this is not the right place.
Let's see.
Where do you add the type?
Oh, you have to infer the type.
That makes sense.
It's still pretty ugly.
But this is what they recommend.
You can't put the type here.
You have to infer the type on the right.
Basically something like this.
## [71:30]
There you go.
And now you can get rid of all that.
All that yes ignores.
If you don't understand this, this is sort of, you know, Google might not Google my way through.
You know, went through the library.
Where'd it go?
This library and you realize this is what they are doing.
They created const example server equal to this is the type.
And you know, whenever they're creating proto, they do this thing as unknown as proto grpc type.
So basically follow the steps that they mentioned over here.
What are the steps they mentioned?
They said first generate all of your types by running this command.
Give your proto file as an input.
Give an output directory where you want to output all of your types.
And then as I said, whenever you are creating your, you know, proto variable by doing the grpc.loadpackage definition.
## [72:00]
Infer or like give an explicit type over there of proto grpc type.
Why as unknown as proto grpc type?
Whenever, you know, you cannot do this.
Is when you do this.
If you directly do it without as unknown, it'll say, you know, the type of this thing cannot be converted to this.
If you ever want to force types, you will see this in code bases from time to time.
You know, you first convert it to unknown and then convert it to whatever type you want.
So yeah.
Now this object has a specific type.
If I hover over this, you will see it has a proto grpc type, which is defined in the automatic client.
And you know, that pretty much, if I use this anywhere now, if I do a, you know, proto dot adbrew service dot service, this actually exists.
## [72:30]
And you know, I don't have to put it here.
I just had to before.
And you know, if I hover over this now, or if I move this function over here, basically, then you know, this will also automatically get types.
If I hover over call, you will see it has, it doesn't have an implicit any type.
Server dot.
This should have been able to infer type.
Something small I'm saying, let's see.
Oh, you have to, oh yeah, you have to create handler security.
## [73:00]
Yeah, let me quickly do it in the next frame.
Okay.
What should be the type addresses book service handlers?
There you go.
And this needs to have add person.
And then get person.
All right.
There we go.
So the other type that it gives you is this address book service handlers, which again, you know, how did I find this?
I went over here and realized when he has created the handlers of its final RPC, it got the type from somewhere.
## [73:30]
I got the type from the same place.
Said a few things very fast and everything went over your head.
But I will take a pause before I complete the implementation.
Let me start from the top on this specific slide.
What was the problem in our original approach?
The problem in our original approach was I had a bunch of any's or a bunch of TS ignores.
Basically this add person call had no type.
I did not know what the type of call is.
It wasn't auto-generated.
Same for callback.
So, you know, I could either make it any or I could just TS ignore it.
Similarly, here also I had to infer the type of person proto dot address book service as something else.
Because there was some type script.
## [74:00]
This shouldn't be error.
But for whatever reason, there wasn't error here.
So I had to do a bunch of type assertions.
I had to put a bunch of TS ignores to get better types.
The one thing that these guys recommend is we will give you all the types given your proto file.
Given your input proto file, I will give you all of your types, which means, you know, interfaces, types, things like these.
I will automatically generate them for you as long as you give me the input proto file.
This was our input proto file.
It had, it has two services now.
I just saved it.
And you know, this was automatically generated from it.
This has three because I forgot to save, but this would be the final file that would appear.
And this type that is automatically generated, I can just use in index.ts when I'm creating my handlers.
## [74:30]
And what is the benefit of that?
You know, now I don't have to, it automatically tells me that add person is something.
If I give it the two arguments, call and callback.
If I do a call dot, it automatically tells me a call dot metadata is something or call dot request is something.
If I do a dot, it gives me automatic types, age is something here, name is something here.
That was not the case in the last slide.
If I go to the last slide, here I, here I did not know what the type of call is.
I did a tsignore, it was any.
So I did not, no call dot request is something.
TypeScript wasn't able to tell me or check if I was doing something wrong.
If I wrote a dot, name two over here, TypeScript would not complain.
## [75:00]
But now, thankfully, since I have these types, I can, you know, do a call dot request, age.
But yeah, it's fine even if you don't understand this.
I guess it's like that is really too much.
How was this?
I think this was pretty bad.
But you know, let's take questions after this.
And if needed, let me just copy the whole implementation and show you that it does run.
The code is still the same, you know.
Oh God, the code is still the same.
Let me just copy the implementation really quickly.
So, you know, the function call should be the same.
But only we have better types now.
Basically, I don't have any tsignores anymore.
So, you know, this is a more strict code to write.
But even if you write the other one, I guess it's mostly fine.
## [75:30]
And here, if you look at it, in the getPersonMyName, I also return an error in case the person isn't found.
So I try to find the person given the name.
In case they're found, I return the person.
In case they're not found, I give the first argument, which has, you know, some details.
If the user is not found, this is the status code for it.
These are the details.
This also I figured out through the types.
I went in there.
Went to the definition of the code.
## [76:00]
So, addPersonName and value.
I'm curious about the camel case.
I think it works.
I get your question.
I can just use index.es when I'm creating my handlers.
And what is the benefit of that?
Okay, you know, now I don't have to.
It automatically tells me that addPerson is something.
If I give it the two arguments, call and callback.
If I do a call.
It automatically tells me a callback.
It automatically tells me a callback.
If I do a call.
It automatically tells me a callback.
If I do a call.
It automatically tells me a callback.
If I do a call.
It automatically tells me a callback.
If I do a call.
## [76:30]
It automatically tells me a callback.
If I do a call.
my handlers and what is the benefit of that? Okay, you know, now I don't have to, it automatically
tells me, add person is something. If I give it the two arguments, call and callback, if I do a
call dot, it automatically tells me a call dot metadata is something or call dot request is
something. If I do a dot, it gives me automatic types, age is something here, name is something
here. That was not the case in the last slide. If I go to the last slide, here I, here I did not
know what the type of call is. I did a tsignore, it was any. So I did not, no call dot request is
something or TypeScript wasn't able to tell me or check if I was doing something wrong. If I wrote
## [77:00]
a dot name two over here, TypeScript would not complain. But now, thankfully, since I have
these types, I can, you know, do a call, but yeah, it's fine even if you don't understand
this, I guess it's like, that is a little too much. How was this? I think this was pretty
bad. But, you know, let's take questions after this and if needed, let me just copy the whole
implementation and show you that it does run. The code is still the same, you know, oh God,
the code is still the same. Let me just copy the implementation really quickly. So, you know,
the function calls should be the same, but only we have better types now. Basically, I don't
have any tsignores anymore. So, you know, this is a more strict code to write, but even if
## [77:30]
you write the other one, I guess it's mostly fine. And here, if you look at it, in the get
person my name, I also return an error in case the person isn't found. So, I try to find the
person given the name. In case they're found, I return the person. In case they're not found,
I give the first argument, which has, you know, some details. Okay, the user is not found.
This is the status code for it. These are the details. This also, I figured out through the types.
I went in there, went to the definition of the callback function, you know, slowly, slowly,
reset, return the status and then understood. I said, this is what I have to put.
And then, now that's the other thing. Basically, if someone calls this function with a username
that doesn't exist, we return an error to them rather than returning another name. Cool.
Cool. This will work when you start it. But, let's take a pause here. Let's open chat and
## [78:00]
let's answer some questions. I feel there were a lot of questions, at least in this section,
logically. Let me just look at Q&A first and then I'll open chat. If you understood everything,
then, you know, feel free to, yeah. Call it classes. Done. All right. Let's see.
Why a.proto rp server is add person and index.ts as an add server? Add person name and
value. I'm curious about the camel case. I think it works. I get your question. I think even over here,
if I write add person rather than having capital A, the handler is able to understand,
can you share a repo with an open source repo? I have a closed source repo where it was implemented,
but let's see. GRPC, like you probably need a better company or slash, you know,
## [78:30]
a real world example, which I don't have right now. And your GRPC is usually not used in Node.js.
Whenever you're using protopiles and GRPC, they're mostly used either in Golang or maybe in Java,
but Golang is the most popular language in case you're ever using GRPC. I can tell you one thing.
GRPC is used here. Have you heard of Cosmos? So if you really want a repo and, you know,
if you want to go fancy, this will have a bunch of protopiles. If you ever create,
so Cosmos is a blockchain that lets you create your own blockchain. I repeat,
if you look at, you know, this thing right here, Cosmos is a blockchain that lets you create other
blockchains. It's written in Go. And here, if you ever want to create your own blockchain,
## [79:00]
all the messages over there, the format that they use is Proto. So if you want to,
basically this was given to me as an assignment, you know, create your own blockchain,
create your own social network blockchain thingy. So if you ever want to create one,
you will have to use Proto. I might just have it if I'm being honest. Let's see.
What was that called?
Cosmos. Social network. It's there somewhere. But there's a repo I have. It was like an assignment
that I had to do for a company that was on Cosmos when I was like interviewing last year.
## [79:30]
The question is, do I have it?
Too far along. If I find it, I mean, let me just look for it right now if I'm being honest. I will
forget. Cosmos. Crypto. Decentralized. Yeah, I can't find it. But yeah, try creating your own,
go to Cosmos SDK, basically. And, you know, here you'll find, if you want to create your own
blockchain, you know, you have to basically define all of your schema, what data you will
store in similar Proto files, and you have similar implementations like we did today. But all of
those implementations will be in Golang. Data returned in Postman's into JSON, not in BBF. JSON also
## [80:00]
understands. Sorry, Postman also understands. Even if you use a client-side library,
if you automate a client, the library will decode the data and, you know, give you the data in your
final JSON command because that's what's human, that's what is human readable, right? So over
here also Postman understands. Okay, this is a GraphQL client. Oh, sorry, a GRPC client. Whatever
data I get back will be in BBFs, it sort of decodes it. Can you share the repo with GRPC? Okay,
I'll answer that. I'm not able to understand how GRPC is better than JSON. It's compressed,
right? You're sending much less data over the wire. Oh, better than JSON RPC. Same. And it's able,
then also used by all Ethereum. What is the logic behind it? Is readable? Oh,
## [80:30]
yeah. So just because you are sending the data to the blockchain in JSON RPC doesn't mean that's
how the data is being stored. Data that's stored on the blockchain is heavily compressed. Also,
JSON, you know, it's so easy to go in Postman. GRPC becomes highly, you know, a niche library for a
blockchain to support. Most blockchains should support HTTP. I'm surprised they even support JSON RPC or
they expect, I'm sure there's a reason for it. Most probably one blockchain data and every blockchain
followed. But yeah, it is what they do and, you know, they do not follow. Should they follow?
So probably, probably makes sense to, you know, compressed data considering Sony plus sending
## [81:00]
so many transactions to the blockchain all the time, but yeah, they don't.
Why null in callbacks? As I said, this is error first callback, which means the callback here
expects KR, just how you used to do rest.json, the final data, or if there was an error,
if you remember, you used to do rest.status411.json and send, you know, message,
there is an error, something like this. So this is how you would tell the other side,
the client, there is an error. In case of GRPC, you give the first argument as a null. If there is no error,
this is an error first callback. Null means there is no error, then you give the final object here.
But if there is an error, then the first argument here is the error object and the second argument
## [81:30]
here is null because it doesn't matter what the second argument is, there is an error. So that's
what will be properly to the end user. So that's what you know, that's why you need nulls over here.
In the first place, it means there is no error. In the second place, it means there is an error,
which means we don't really worry about the data.
I read that we can host RPC nodes for Solana. If it is that hosting RPC node,
being a middleman for different users, passing the request to the server, getting the response to the server,
sending back to Solana response, or please explain in this context. Also,
GRPC is a protobuf compression plus RPC. You can say that. GRPC equal to protobuf compression plus RPC.
## [82:00]
GRPC equal to JSON-RPC minus the JSON plus the protobufs. And to answer the first question,
yes, hosting, there are two types of RPC nodes that you can host on Solana, for example.
Basically, lightweight and not lightweight. Voting nodes and not voting nodes.
So basically, if you remember, in the beginning, I showed you this, right?
I was hitting a specific RPC URL that Alchemy is hosting. A lot of people need to send these
requests. Here, what is happening on the blockchain? Tell me, give me the balance of a specific
wallet address, stolen, so forth. So you can run lightweight RPCs. These don't participate in
consensus. By consensus, I mean, they don't really, if you understand what consensus is, you know,
they don't really verify all the transactions, create a block and submit it on the blockchain.
## [82:30]
They simply are for reading data. There are many such RPCs. Most of all, that's what Alchemy does as well.
They don't have a voting node. So this is like much cheaper to do, to create a lightweight node,
you just have to pay for compute and bandwidth. But the other thing is, what was your question again?
Is that hosting RPC node as being a middleman? It is a middleman. That's what Alchemy does, right?
They did the heavy lifting, heavy work of bringing up an RPC and then they charge people if whoever
wants to use an RPC and, you know, not host their own. So yes, it is becoming a middleman. It is
transferring your transactions, taking transactions from, you know, talking to the blockchain.
How to, how handle is replacing previous functions? Oh, handles basically, you mean. So yeah,
## [83:00]
previously I had an object here. Yeah, here is an object where there is a add service or whatever,
add person, which is a function that was defined above. Function add person. And then, you know, other
functions. This is how I added before. Now I said, rather than defining the
object here, let me take this creates a new variable called handlers. And that handlers
variable is an object. And then you can define everything in there. So rather than having this
object directly over here, I just move it to a separate function. Why? Because separate variable,
why? Because I can just give this a type. And if I give this, this specific type,
it'll give me all the type assertions, you know, call.request.name is something. Why is it
not giving me right now? Oh, because it needs to be capital. There you go. It just gives me,
## [83:30]
you know, call.request.name is of type string. It infers all of these types for me,
which is why, you know, created a separate handlers method over here. You talked about
back-end role opening. When? I have solid level expressed. What are the expectations offering?
There was one, two people, although like two people have already been chosen. That person also said
they'll start next month. So nothing really happened there. But I think two people are already
chosen for that. In postman, you need to use grpc1/s. That is correct.
Where is data stored? Right now it's stored in memory variable. Persons, this array right here. But of course,
## [84:00]
you can replace it with the database call. The way we can call this server from client is
different as WebSocket. Yes, you cannot do a fetch. In fact, you can't, your browsers don't even
support the grpc protocol. If you want to call a grpc server from the browser, you don't do that.
Usually, grpc is only for back-ends to communicate. Back-ends can have grpc clients and grpc servers.
Browsers usually do not talk grpc and you know, there are weird ways to make it work, but usually it's
for microservice communication. And it's not, you cannot use a fetch over there or WebSocket over there.
## [84:30]
So long story short, full stack is the core skill, right? Everything else is how much
needs knowledge do you have on Web3? If you have it a little bit, do you have it enough to be able
to contribute? For example, in Backpack, I do not know blockchain very well. I didn't know a lot of
smart contract logic. I did not need it. So, you know, it's about how much, how can you get enough
knowledge to be a full stack in one of these companies? That's, you know, how you think about it.
Okay, one question where is a repo link? All right. Just answering questions first and then I'll look at
people and other things. For the backend role, we need to be comfortable with, for that specific role, it was just, I think
## [85:00]
they're pure nodes. Yes, you're not worried about anything else. Where exactly is GRPC in industry
and how much value does it add to someone's resume? Oh, if you are applying to any Cosmos company,
then you need GRPC knowledge. You need GoLang knowledge as well, but you definitely need GRPC
knowledge. Other than that, a lot of games use it, basically gather all the messages that, you know,
that were exchanged between clients. They did not use GRPC, they used protobufs. Protobufs are more
commonly used in places, in companies. GRPC, not so much, but you'll like, you'll find some
ecosystems where it's heavily ingrained. For example, as I said, Cosmos ecosystems, like find the biggest
company in Cosmos or even small companies. And, you know, I'm sure there aren't enough people who know Golang and GRPC. So, you know,
## [85:30]
easy way to get in. Yeah, that's, if you're thinking about what's the best outcome for me to follow,
if I know this specific stack, the answer is some Cosmos company, at least that's what I know.
Solidarity roadmap for, what the hell, someone posted that DB. Solidity roadmap, look at all the
contracts in open Zeppelin and understand them. You know, all the standard contracts that have been
written, try to go through Uniswap, B1, B2, B3. Yeah, that's the best thing. If you know them,
then you will find your place somewhere. Although, you know, smart contracts are not something you write
day to day. So, I will keep repeating this, you know, full stack knowledge, plus enough knowledge to, you know,
understand the companies, you know, the best thing you can do. All right, week 23 of the GRPC,
## [86:00]
explain how to handle timeouts in an RPC system. Oh, you can do something like this, right? So,
if you basically have bad timeouts, I guess you mean, on the client, you can be like,
if the function call hasn't succeeded in five seconds, I will forget about it. On the server,
you can put a timeout over here. Yeah, if certain thing is taking more than five seconds,
or if, you know, the database call is taking more than five seconds, then you can simply return,
you know, an error case, sorry, it took more than five seconds over here. So, you can, you know,
add ad hoc logic. I don't know if, probably on a GRPC client, you can specify some sort of a timeout,
and it will, you know, automatically error out in case it takes more than five seconds,
## [86:30]
or whatever the timeout is. Third, assume this already exists on the, on the client,
if it doesn't exist, then you can just write that logic. What is protocol buffer? What is protocol buffer?
Well, you should go back to slide number one. Protocol buffers are a protocol that lets you
compress data a lot. Basically, one second, basically to transfer, to transfer data between
multiple services, initially XML was the most popular format. Then JSON came. Today, if you look at it,
most people use JSON. Don't even worry about it. Use JSON, you know, call HTTP servers, get back some
response, so on and so forth. But JSON is very expensive. Unfortunately, the world has moved to a
## [87:00]
place where everyone uses JSON left, right, and center. But if everyone moved to a more compressed format,
it would be nice. The question is, can you create your own compressed format? Can you write your own
logic? So, you know, before you're sending the data compressed it, before you're getting on the
client, decompress it? Yes. Protobufs are more standard. Again, this is the problem we solve.
We know JSON is bad. We are better JSON. If you want to transfer data, transfer using us.
Purpose of GRPC in Microsoft's architecture. Slide one had a bunch of downsides. All of those downsides
go away if you use GRPC. What were the downsides? No types. We use JSON, not a slightly smaller format.
The developer has to know what Axios is, and not language diagnostic. All of these problems go away if you use GRPC.
## [87:30]
Let me give you an example where we would use HTTP instead of GRPC.
If you want your browser to talk to your server, you have to use HTTP.
Browsers don't understand GRPC. It's not a browser protocol.
Browsers haven't implemented GRPC yet, which is why, you know, if you ever have a full stack
application, then you have to use HTTP. If backends are talking, then you can use GRPC.
Why not use GRPC? Why GRPC use HTTP2? It's a conscious choice. Also,
GRPC as a protocol is not just for one-way communication, but also for two-way communication.
And you know, you can't do that in HTTP 1.1. It's probably one of many reasons to use HTTP 2.0.
Can I define a GRPC call with a null request or no response?
Yeah. You don't have to have any inputs. I guess your question is, can a service have
## [88:00]
null over here? And the answer is probably yes. You can probably do this only.
Can I have an empty request? Or, you know, I'm sure there's a different way to achieve the same
thing that you're asking. No input slash, you know, doesn't return anything. I'm sure there's a
bit to it. The syntax might not be exactly this, but yeah, you know, I'm sure there's a way to
not have any response or not have any incoming data. In the OSI model, for example, you know,
in the OSI model, what is where? For example, protobuf is at layer four. I have no idea. Protobuf
is probably nowhere. GRPC is probably at the application level. I could be wrong, but most
## [88:30]
of you, GRPC is at the application level. Is protobuf somewhere? Protobuf is just data format, right?
So yeah, I don't know if it even lies on the, on any layer in the OSI model. Is GRP, I don't
know if it's faster than HTTP, faster than REST or HTTP2? I would assume it is because, you know,
sending data in a more compressed fashion and hence it should technically be faster.
Can we implement REST plus protobuf? Yes. If you have protobufs or REST plus, yes, you can.
I'm sure there's a library. Express with PBF. I'm sure there's a library that, you know,
## [89:00]
you can first write it yourself, like compress data before you're sending, but I'm sure, you know,
there's some library that lets you do npm proto, just like plug-in and, you know,
directly converts your income data to protobufs. There you go, just look at this library and, you know,
this code and see what it does. Um, yeah. Alrighty. Now let me open chat. I think Q&A is filled up.
Alrighty.
Do we have to add dot proto in all microservices? Yes. Uh, whoever wants to talk to microservice,
whoever wants to define the microservice needs to have the dot proto file
## [89:30]
present. So they can auto generate client and auto generate the server logic. Um,
can we auto generate proto file like open API spec file? No, unfortunately not.
Yeah, they're thinking of it. They're like, opposite thing. Um, if you have a code,
you generate an open API spec file for it. But if you have a proto file is when you write, um,
if you have a proto file is when you write the node.js logic for it. So, you know, it's,
you cannot write the, you cannot write any node.js logic unless you have the proto file. So it
cannot be auto send it. Unfortunately, it needs to be in my hand. Um, oh, I've implemented the blockchain
hello world post. Yeah, that's exactly, that's almost exactly what I wrote. Let's see what you've
## [90:00]
written. But yeah.
Thank you.
## [90:30]
Thank you.
## [91:00]
Thank you.
Thank you.
Where is the proto?
Oh, there you go.
Proto, buyout, buyout.
There you go.
Genesis.proto.query.tun, that's not proto.
## [91:30]
So yeah, basically someone also wrote this probably is a Cosmos application, right?
So yeah, that's probably the most, that's why I also used proto files heavily.
I've used them at different companies as well, but you're not as heavily as when creating
a Cosmos blockchain of my own.
Stuck here for two days.
Let's see.
In order to get a remote job, I want to contribute, I need to contribute.
Where do I need to contribute?
I want to contribute.
Where do I need to contribute?
You can contribute to one of many open source reports.
Today, almost every company has been disrupted by, you know, just look at YC, you'll find
some open source Forex.
For example, recently I saw someone created an open source Loom.
## [92:00]
Loom itself is, I think, got acquired for a billion dollars.
So there's a high probability there is, if there is, you know, if you're the top contributor,
they will have, but you'll have to find these projects yourself.
I can tell, but you know, everyone flogs to those projects.
There are some standard ones that everyone knows.
Document source one.
W.S.H.
Yeah, W.S.H is one.
There are a bunch of others.
But you know, find one your own.
That's half the, find an open source project that's either about to be funded
or it's already funded.
And then you know, contribute to that.
Or how fast should us move to Web3 videos?
Okay, I've said that one, I think.
Like fully functional.
Should we start doing Web3, learn Rust?
Or first, yeah.
The easier way is just, the video, for example, doesn't have any Rust.
## [92:30]
You don't write contracts on most days in a company, in a Web3 company.
You write standard full stack stuff.
You talk to the blockchain from time to time.
Have to be a little more secure when debiting and creating money.
But other than that, it's a lot of, you know, full stack code that you write.
So basically, yes.
The video is pretty relevant.
In the sense that, you know, it doesn't touch a lot of Rust concepts.
Rather focuses a lot on, you know, the blockchain.
Or, you know, full stack plus blockchain kind of stuff.
Which is what you mostly do.
Which is enough to get in.
Like, internship, Golang, can you please search a few resources.
Golang, yeah.
So, wait, what's that called?
I learned from, Go from example, I think.
But again, you know, most languages you go from example.
## [93:00]
Most languages you learn on the go.
Go, what's it called?
Golang with examples.
Go by example.
There you go.
This is a decent resource.
I've created a mini wallet using RPC nodes and get bogged.
Question is what to do next.
Can you show what you've built?
Does it sign transactions?
Is it an extension?
Can it be used by dApps?
Have you connected it to common wallet adapters?
There are a lot of things to do about it.
Are you parsing the transaction yourself?
Are you using someone else to parse it?
But yeah, either way, if you've built a wallet, I guess the question is what can I build next?
What is probably the last thing that you build?
## [93:30]
Try creating a DexosX.
Maybe create some, maybe get good.
Understand L2s.
One thing I'm learning these days is a lot of ZK stuff.
So maybe try going there.
Understand about L2s, rollups.
And you know, how do you create your own blockchain?
I guess.
It's the next thing I have to create a wallet.
Or maybe try to make your wallet multi-chain.
I guess that's a decent thing you can do.
So the most general use case of GRPC is to be a mediator between different services.
Yes.
In a company, if so, how does it connect functions from different services together?
How does it connect functions from different services together?
That's exactly what it does, right?
## [94:00]
If you remember, I said at the center there is a protofile.
And it doesn't matter.
Your implementation of the protofile can be in any language of your choice.
Node, go, whatever you want.
And any other client, be it a Rust client or a Postman client or Golang client.
Can direct, not directly call function, but do an RPC.
Can call a function like this, for example, sum.
Which of course under the hood will send the request.
But you know, all of that logic is hidden from you.
So that is what, that's exactly what it does.
I know.
Your question was what?
If so, how does it connect?
It doesn't connect anything.
It just automatically generates a client.
Which under the hood sends a GRPC call here.
It gets the response, passes the response and just returns the thing to you.
## [94:30]
Alrighty.
Let's do one more guys.
I think I missed a few.
Then we call it.
Where have you deployed the CMS database?
I've used neon.tech.
And we don't have object storage if we do it in S3.
Basically calling functions on server which you don't want exposed to the world.
Kind of like ChatGPT of accessing GP3 and GP4.
Can you suggest some repos I've contributed to?
I've seen Pioneer video Zoom.
Weren't many issues.
You mean WebRTC?
I didn't understand the first question, sorry.
## [95:00]
First statement.
You want WebRTC repos like it?
Have you tried like it?
I'm sure there's a lot of activity there.
Yeah.
I would do like it.
For a bunch of reasons.
Yeah.
It's in Golango.
Stuck here from two days.
Let's see.
Can you just a little demo on how to find a YC company?
Company on YC.
It's been a while.
I've done it.
What's it called?
So there's work at a startup.
I don't know if this works but work at a startup is the official YC director.
See?
So you can try this.
Or YC company summer 2024.
You'll find all the companies from the specific batch here.
Yeah.
For example, you know, what all companies were selected in summer 2024 and then you go through
them and see which one of these are open source.
Why is it only showing one?
I guess some 24 is about to start maybe.
## [95:30]
But yeah.
You know, that's how you go through all of them.
This also doesn't cover all the companies.
I think maybe it does.
You know, just find the one that you need here and go from there.
Find the founders, LinkedIn, Twitter, messaging.
Yeah.
All the other I guess.
What are the steps to follow for this?
What are the steps to follow for this?
I think maybe it does.
You know, just find the one that you need here and go from there.
Find the founders, LinkedIn, Twitter, messaging.
Yeah.
All the other I guess.
What are the steps to follow for this?
Let's see.
I'll see.
I'll see.
Yeah.
I'll see.
all the companies i think maybe it does um you know just find the one that you need here and go
from there uh find the founders linkedin twitter messaging yeah whatever i guess what are the steps
to follow from me to senior developer i have five years experience in node.js seems like there is a
## [96:00]
knowledge gap where whatever is happening in the current market whatever i'm doing right now it's
hard to contribute open source yeah so your answer is your question which is you know you've probably
done the same thing again in javascript but the world has moved to typescript rbc javascript is
what so you need to upscale and the best way to do it is get uncomfortable you know you're saying
i'm not able to contribute a project that's exactly what you have to do you know and just do the hard
bit of understanding what they've done one good thing even one easy thing you can do is first build
out of your own projects or contribute to smaller ones um but yeah in the end this is something
one can teach you have to you will only build the muscle how can someone else build muscles for you
## [96:30]
they can't right you have to pick up it yourself so the same project applies here you can be handheld
in one issue or two but eventually unless you're doing the hard thing yourself uh it'll be very hard
to do what you want to do it's like get a job or yeah already um sorry i opened this a few times
where are you snack for two days akash um please add drp cvd from cohort one just
everything this rookie has his number right um let him know uh week 16 of the next about cookies
you said cookies are more secure so i'm limited but once that cookie is not visible following issues
first the client server are the same domain so cookies will work in one more cell front end is here
## [97:00]
back end is here problem browser is not able to set cookies okay block this domain attribute was
invalid in the case of the current host url can you show your cookie configuration you probably just need
to give the domain cookie has a few options there you go options equal to secure are you sure this comes
out to production basically are you sure it's coming out to two um same segment looks fine it's working
when i set the cookie from the back end with this thing so where do you face this where does it not
work but basically should i try to improve security tackle cease of attacks by adding uh what do you
## [97:30]
add from here to here secure domain when you add the domain is when it stops to work are you
sure the domain is right should it work with the domain yes it should um can you try hard coding the domain over here
uh this will probably return you a very big business a very big set cookie header can you log that as
well or like show that put that in the document here let's see what else um
can we auto-generate proto files like okay you cannot you cannot auto-generate proto files uh like you
## [98:00]
know because when you when you're in the open api spec you first write your code and then you generate
the open api spec file so you can auto-generate it when you're writing grpc code you first write
your proto file and only then can you write any node.js code so yeah you cannot do that it cannot be
auto-generated you have to write it by hand all right uh so json rpc is used for rpc without compressing the data yes
how the server actions is similar to rpc because you're calling a function which under the hood sends a
a http call right if you remember the server actions class even though you're calling a function on the
client under the hood it sends an http call to a server runs a function that gets back response so it's
very similar to an rpc right you're doing a remote procedure call you're calling a function but under
## [98:30]
the hood it's sending out a back-end request and why do cal.com is a turbo repo it also just trpc
but i don't only they know right why they chose turbo repo slash chose to use rpc i don't think they
use trpc throughout their code base i think use it for some services how do you fix types of errors just by
going through the declaration files i usually understand it it comes with experience uh for example today you know this
specific type status and everything how did i reach there i was trying to not happen let's say callback
what is the type of callback it was this grpc dot unary sender um i went here then i went to unary
what was it uh callback this is the second argument this thing the second argument here was send unary
## [99:00]
data then i went over here then i realized it has two arguments error looks something like this server
error response so i went over here which had two types the first one was this which was a partial of
this which is how i reached ah so there is a status code i need to send then how about this i realized ah
so these are the status codes that the server supports then i realized okay so go back here
the callback when you're sending another there's a code that you need to send which can come from
this status object that i just showed over here and then you know the details can be whatever details
that's how you it comes with experience nothing else yeah you write a lot of types of code it becomes very easy um
## [99:30]
can we do all the stuff with grpc as compared to regular express server which supports middleware
or you can do everything authentication yeah all that does external libraries or mt yeah you can do
is there a limitation of grpc no to you no no no off topic you have view on angular
no idea completely disconnected from angular for me for years now um webc videos live nice off topic
how i hope i am not annoying with sign all good already uh cool guys you're supposed to do a live
let's see if that happens if it happens it probably happens now 10 30 i need to go for dinner and then
in the live i'll most probably bring some requests we'll let you know if that happens like probably post
on discord we'll just be reviewing all the pull requests from all the repositories with that good class
## [100:00]
let's end it here guys i will see you guys tomorrow have a good night in case you're sleeping in case
not i will see you guys in the live stream all right oh my god a few more things
i think that's a important question
all right let's go guys bye
