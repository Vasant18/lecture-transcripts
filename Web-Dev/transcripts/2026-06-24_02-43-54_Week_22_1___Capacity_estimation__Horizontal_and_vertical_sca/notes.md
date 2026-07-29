# Week 22.1 | Capacity estimation, Horizontal and vertical scaling, Scaling Node.js and ASGs (1/2)

## [00:00]
and what we'll be doing today is a bunch of this um the things that have checkboxes right next to
it we'll be trying to do today what doesn't have checkboxes we'll most probably be doing tomorrow
we most probably have to do asgs also tomorrow on the implementation of asgs what is an asg and
auto scaling group this probably will be done tomorrow because my aws account has limitations
as to how many machines i can create um and i've sort of used it to peak i've requested for an
increased limit i don't think it has happened right now um so we'll have to do this tomorrow
and most probably these two also we'll be doing tomorrow the rest we'll try to cover today where
can you find the slides you can find the slides at the end of projects.netx.com in this section
called horizontal and vertical scaling indexing in databases that is what we'll cover this week
## [00:30]
basically some advanced concepts in scaling some more advanced concepts in databases we'll also
cover a little bit of rust to show how it's you know better than um node.js specifically you know
when you want to scale what makes it so that's just 10 different things like it's memory safe it's
faster but what makes it scalable node.js is very inferior when it comes to a comparison with
languages like java rust golang because these can spin off multiple threads they are multi-threaded
what is uh node.js or javascript single threaded so we'll try to do some coding and you know
implementation and try to see whether the other languages are better um we'll understand about
## [01:00]
the cluster module that pretty much lets node.js get close to the capabilities of golang or you
know rust let's say not not very close like there is a difference between multi-threading the way it
is done in golang and rust and the way we'll be hacking it on today and one way to hack away you
know using multiple threads in javascript is using the cluster module so we'll spend some time there
we'll understand what is horizontal scaling then we'll understand what is vertical scaling these should
actually be vertical scaling should come here horizontal scaling should come here and auto
scaling groups which let you horizontally scale on aws most clouds will have some construct to let you
create auto scaling groups what does auto scaling groups mean means a bunch of servers that you can
## [01:30]
describe here if the cpu usage goes above 50 please increase the number of servers auto scale up
and then if the cpu usage goes very low like 10 then auto scale down we'll talk a bit about capacity
estimation which is you know just a buzzword and a system design question a lot of times they will
ask you okay estimate the number of videos that are uploaded to youtube every day how do you do that
mental math um load balancers probably not today when we understand asdcs that we understand load
balancers and a bunch of other constructs that are used to create an auto scaling loop indexing
we'll cover today normalization and sharding we'll cover tomorrow uh yeah that's pretty much it um
the interesting bits here i would say are you know probably this um asds and normalization
## [02:00]
um everything else should be fairly straightforward cool that's enough context for today let's get
into it let's keep things off by understanding vertical scaling i actually want to start with a
poll okay how many of you already understand this but either by first principles or you've heard
of it do you know what horizontal and vertical scaling is generally most of us do most of us don't sorry
50 50 50 ish okay so half of us know half of us don't know it's very obvious once you think about
it what does vertical scaling mean maybe even before that why do you need scaling if your application
gets a lot of load then you need to scale up it's not necessary to your application look look at that
## [02:30]
this is what we'll be covering today this is your you know aws machine
easy to machine where you're running a node.js process let's say node index.js this can be used by a lot of
people not just one do you think an application like swiggy is used by only 10 people no it's used
by millions of people so you need to somehow make this process very powerful you need to say here
take as many resources as you want here take you know more cpus and more let's say you know
theoretically gpus or more memory whatever you need more file system i will give you as many resources
## [03:00]
as you want so you can handle these requests when you increase the size of an ec2 machine to do this
when you move from you know c5.xlarge machine to c5.4xlarge machine what does this transition
mean what is c5.xlarge it's just a machine type in aws if you're ever in aws
if you're ever in aws and try to create an ec2 instance it asks you what is the size of the
machine you need the bigger the size the more that you have to pay so if you're scaling this way if
you're like here i'm going to expect a lot of load let me increase my size to be not micro but the
## [03:30]
biggest machine that exists over here let's say c5 a metal which you know is four dollars per hour
how much is that in a day 24 into 4 like 150 a day which is how much 4500 a month if the math is
right somewhere in that range right three four lakh rupees a month if you feel like yeah we are going
to have a lot of load swiggy doesn't care if an application like swiggy is making millions why
would they care if getting a big machine helps them handle the load so this is what vertical scaling
means because you're vertically increasing the size of the same machine this was your machine first it
only had one cpu now it has 20 cpus it's only had 8 gb ram now it has 32 gb labs so you're vertically
scaling a machine and trying to hope you're hoping your node.js process will you know be able to handle
## [04:00]
more requests if you vertically scale a machine but do you think that is possible do you think
that is necessary okay if you vertically scale a machine if you keep adding resources to the same
machine the node.js process is able to handle more requests what do you think the answers do you think
it is possible for your node.js process to handle more load if you vertically scale your machine
50% say yes 50% say no the answer is no you can say yes yeah something might happen you know it might
have more memory if the node.js process uses a lot of memory then sure increasing the size
## [04:30]
from you know 8 gb memory to so much memory might help the node.js process but specifically for
processing specifically for running for loops there is an expensive operation here that's happening
that's being handled over here where does all of this run this run on a cpu central processing unit
and what did we keep saying again and again we said javascript is single
what does being single threaded mean it means it can only utilize one of these cpus it does not matter
how much you scale your machine you could have four v cpus you could have eight 16 32 64 there is no
## [05:00]
point of making your machine beefier and beefier if all you are doing on that machine is running a
node process node cannot take the benefit of all of these cpus it will still run on a single cpu only
irrespective of how big you make your machine so here should i just go with a very small machine
then yes unless it's going to use a lot of memory the only problem that might come in a very
small machine is okay you know some build process is not going not able to happen because the cpu is
not you need like more than one text for it uh what do you mean by build converting you know jsx to
javascript if you compile your react project a lot of times on you know a t2.micro machine which a lot
of you might be using if you are using the you know free tier over here the t2.micro runs on it
## [05:30]
says free tier eligible so we've recommended again and again if you're starting a machine please start
it here running the node.js process here is fine it only has one v cpu doesn't matter if it has one
or your different machine has you know 32 that is fine they will still perform similar not exactly the same but
very similar it won't linearly grow for sure if there is one cpu and you make it 32 times bigger you are
paying 32 times more money doesn't mean you get 32 times the performance you might get 1.1 times the
performance something extra you might be able to squeeze out here and there in a bigger machine
but not linearly the downside is some build process might not be able to build over here your machine
might turn out of your cpu maybe sorry i cannot build your react project but if it's a single
## [06:00]
node.js process then you know just throw it on a micro machine a mini machine it'll work
then the question is is there any point of doing vertical scaling in a node.js process
vertical scaling means increasing the size of your machine to support more load what does increasing the size
mean doesn't necessarily mean increasing the hard drive means increasing the memory it means increasing the number of cpus you have
for example if this is a node.js machine and this is my mac machine this is a node.js
file which i run by running node.index.js it doesn't matter how many vcpus i have
my current mac i have 10 vcpus but my node.js process will run on a single one does not matter how much load it's getting does not matter you know what optimizations i do here
it can only be handled by a single processor or a single cpu because it's single thread it has a single
## [06:30]
thread that's you know going into any sync function an express handler wherever it's going
there's no way to paralyze this you can't be split it so you do this part you do this part you do it on thread one you do it on thread two you cannot paralyze which means node.js
not the most effective way to scale it is vertical scaling you can try but you will see diminishing effect after a point you will see no effects if you have a node.js process no point renting a very beefy machine rent a small machine you will get the same performance this is in stark difference to multi-threaded languages languages that do let you use all the cores of your machine what are good examples of these languages java
## [07:00]
if you have done java you might have created a thread pool over there if you have done rust you might have spawned threads over there if you have done go you might have heard of something called subroutines that let you create small routines that can be run on different threads
what do all three of these let you do they let you parallelize they let you be like you run here you do this task you do this task you do this task so on and so forth and why is this useful this is useful because if you have a beefy machine why do you want to keep so many cores idle why do you want rust you only run over here i will only give you you know one tenth of the power that exists on this machine you don't want that and hence you can write code in a way you have to write code in a way it's not as easy as
## [07:30]
oh i will create a for loop and it will get parallelized to all of these cores no if i give you a problem statement that says find me the sum of all the numbers from one to let's say one million to some big number like this and you write a for loop yeah okay i will do this for let i equal to zero i less than very big number i plus plus answer equal to answer plus i and then you know console.log answer if you do this
or if you write similar code in rust golang or java all of them will be able to compute this on a single thread only right writing multi-threaded code isn't as easy as kh i will write this code and then the
## [08:00]
cpu will itself parallelize no if you want to write the optimal version of this in java in golang in rust you will have to write it somewhere like this here which i need to find a sum from one to
1 million i will split this into a bunch of 10 chunks let's say okay one two
whatever this is 10 square 8 and then 10 square
8 to
2 into 10 raised by 8 and then 2 into 10 raised by 8
2 3 into 10 raised by 8
so on and so forth you will
create a bunch of chunks yeah i mean this is the first
10 percent of the sum that i need to find this is the next 10 percent of the sum that i need to find this is the next 10 percent and you will
## [08:30]
write code that looks something like this
yeah for slice in you know slices let's say
we store these in like bunch of slices you will do a
thread dot spawn you know some function over here
which will actually find the sum for that
run a for loop to find the sum and then eventually you will
aggregate the results from all 10 of the cores and
be like return you know answer one plus answer two plus so on and so forth
## [09:00]
so it's slightly difficult to write multi-threaded code you can't just assume
i write a for loop in golang and it will be extremely fast it will turn on multiple threads
no you have to write code as an app as a developer it's your responsibility to you know
write this code to spawn threads to tell the compiler of golang of rust
okay please break this job down into 10 parts
and individually do these on 10 different threads and eventually accumulate them into a
answer period how would you do a daily task let's say if you have to do three things today
if you have to you know eat breakfast get some medicine and go to the beach
maybe not go to the get medicine and get food you can either do all three of these together
## [09:30]
yourself so sequentially yeah i will do one then two then three or you can parallelize i will do one
thing you do the other thing you do the other thing and when the results are there i will just
join the results and all three of my tasks are done parallel that is what this code on the
right would let you do in a language like raja java golang so the question is
there is no point of vertically scaling a node.js process you are saying okay it works for these
guys and for these guys also it only works if you write code like this i can't write a for loop
and assume it will run on multiple cores i have to tell the compiler okay hey please spawn a new
thread that does this spawn a new thread that does this and here i will of course you know
find the sum from for the first iteration i'll find the sum from 0 to 10 is per 8 for the second
## [10:00]
iteration i'll find the sum from 10 is per 8 to 2 into 10 is per 8 but they're happening
on separate threads they're happening on separate cores they are parallelly doing the results
and then you're accumulating it eventually can we see this in action can you show me okay this whatever
you're saying actually happens sure let's create an infinite value and let's try to run this locally
on you know whatever machine you might have you might have to install htop if you want to see
stats like these um like ic on my machine um you can also run top and you'll see some but either
way you need some way to monitor or you can also open if you're on windows machine which i've seen
a lot of people are you can open your system analyzer and look at the cpu usage either way let's try
## [10:30]
to create not just a for loop that runs finds a very big number let's create an infinite for loop
here keep on running forever and ever let's copy this code very simple let's equal to 0 initialize
a variable and then an infinite while loop that keeps on running the same thing again and again never
stops this should keep the cpu very busy ideally you would want here if i'm on a 10 core machine
this should paralyze this heavy task of increasing c should be paralyzed on various threads or you know
various cores but does that happen let's see let's copy this code let's open
a random variable a random folder and since i don't need any you know dependencies i'm just going
## [11:00]
to open it here v index.js and paste it you can open a file in visual studio code in notepad wherever
and paste it i'll wait for 10 15 seconds in case you want to try it locally as well what i've done
i've just created an index.js file where i've put the contents that were present here on the website
which is defining a variable and then running it in an infinite for loop 10 more seconds and then i will
proceed i have used vim like feel free to use a visual studio code and open the file and run it let me just
open it in visual studio you get the idea it's very simple just open the file and then run the file
node index.js what is this doing infinitely running a for loop that's trying to compute something of
## [11:30]
course it's computing a very useless thing but it's trying to compute something how many cores of my
machine do you think are running if all of my cores of my machine were doing this the zoom call would
have stopped the zoom call would have at least you know fumbled a bit okay sorry we have a very
expensive operation if i open gta on a very own laptop of mine then of course the laptop will begin
to struggle a bit right i cannot open zoom in that laptop so if this was actually multi-threaded you
would have begun to see some interruptions in the zoom call if it is not happening it means zoom is
running on a separate thread most probably you know a separate core is able to handle all the zoom load
separate one the browser load and then a separate one is running this very one of them is very busy
## [12:00]
right now one of these cores is running at 100 capacity time to you know calculate the sum from
zero to infinity but the rest of them are you know doing this terminal zoom call so on and so forth
great question to ask at this point is akirat you are on a 10 core machine does that mean you can only
have 10 applications running because each core will handle one application not exactly if you've
gone through a class on operating system you can have multiple applications they interleave
between each other of course if i start multiple applications that are infinitely running a for loop
then you know none of them will be idle at all and you know they'll keep still keep interleaving but
you know the processes will become extremely slow versus when you have a browser a terminal a zoom
application the cpu doesn't need to be working all the time for example right now i'm sending you
## [12:30]
video at 30 fps which means you know i have to send one chunk every few seconds every few milliseconds
so i don't need infinitely running i don't need the i don't need 100 percent of this virtual cpu
this or this cpu's you know compute i might be like bro i am going to send something to the
other side this video to the other side on zoom to my friends once every 30 times in one second
so please send it once and then you know you're free for the next 300 milliseconds or 30 milliseconds
then please send another frame then free so they can remain idle from time to time and they interleave
the same cpu might be first running my browser code they might be running you know this terminal code
they might be running zoom so on and so forth but one of them is very busy right now how can i confirm
that i can open another terminal where i can run htop which lets me see let's me see the stats on my
## [13:00]
machine and what does it say at the very top what is the most computationally expensive process
running on my machine right now it's this one at the top which is node index.js what's the second most
computationally expensive it's obs that's recording the video right now what's the third most computationally expensive
it's zoom app that's sending the video and everything else is like 8% 2% so on and so forth but 99.3%
which means completely using the powers of one of the cores what is that process that's the
infinitely running for loop that makes sense as well right if you have an infinitely running for loop
and if you're on a machine you want cpu is not like an employee who has labor loss cpu can run at
100 capacity forever so if you have an infinitely running for loop then of course it'll run forever
## [13:30]
why is it less for obs and zoom because zoom might not need to as i said send everything at every
point at some point it might become free from time to time which is why it's not able to use 100%
it doesn't need 100% of any cpu harkirath what if i start 100 applications then what will happen
what do you expect they will begin to chop out why because you know even this for loop even though
this for loop should ideally keep running the os will not have the time to pick it up from time
to time and run it and hence you know it'll slow down that's what happens when you open gta on a
very old laptop right hopefully this is clear here one cpu is being used by this guy now the question
you might have is harkirath toh toh toh toh then node.js is extremely powerless language you should
never use it it only runs on a single thread or a single core and you know you are on such a big
## [14:00]
mac machine yet you're not able to use it to complete power sort of two but you know you can do a bunch of
things you can do this i have to do something competition expensive let me start multiple
node.js processes let me start three node.js processes so that i'm able to use three cpus
of course it becomes very hard to share data between them they can't really talk to each other
which is something you can do in a language like golang or us but you can be like inside at least
the you know infinite for loop is running in three bases so i have you know three workers that are doing
work i was able to paralyze node.js my node.js runs on multiple threads or multiple vcpus my node.js is
multi-threaded can you see that you can technically sure say that you can you know if you're a big
## [14:30]
if you're a big machine you can run multiple node.js processes and you know various
terminals and what would that do if you look at desktop now you will see the top three
processes are node index.js all of them running 100% 100% 100% 100% so can you make a node.js
process use all the power of your machine yes then why do i need golang harkirath as i said
number one this is very ugly opening three terminals doing this it would be nice if i run a single
command that's able to capitalize number two it's very hard to share data between them if this thread
wants to send some data this thread becomes very hard that becomes much easier in languages like
## [15:00]
c++ that becomes much safer in languages like rust which is another reason that rust was introduced
when it comes to cases like this if you if you're spawning two threads they should be able to
allow to share data between each other like amongst each other without you know having dangling
pointers or things like this so we have found a weird way to make node.js sort of work on a beefy
machine and you know extract all of its power but let's see how the same thing happens in rust
if you were supposed to do the same thing in rust would you run three different rust processes
or can you do something better over there if you don't understand this code it's fine this is you
## [15:30]
know syntax is a little different we're using something called the thread think of it as pseudo
code all along i've defined the main function i'm iterating from zero to one to two so i'm running
three iterations of this and rather than doing you know a for loop over here infinitely i'm first
spawning a thread inside which i'm creating a counter and then running a for loop i'm not running
the for loop directly outside over here i'm first spawning a thread and then in that thread i'm
running the for loop and then i have another for loop in the main function call so when i start
this function main if when i call this function main when i do the rust start let's say what
happens control reaches here three threads get spawned zero dot dot three means it will run
three times zero for i equal to zero i equal to one i equal to two or underscore equal to zero one
## [16:00]
two i just spawn three threads which are also overworking they are running an infinite for loop
and then the main function will also run an infinite for loop so we i do have four processes running
or four threads running one three of them trying to you know find some sum this one just
ideally running you know not doing anything at all let's and if you don't understand this
code it's fine i hope you clearly understand it you know after you're spawning a thread which
means you know this is the thing that harkyat said golang provides you or java provides you
has to let you spawn threads uh where you can you know tell another person okay please do this
job or tell another vcpu okay this can be run on a different machine a different cpu this
can be around a different cpu that's exactly what we're doing here if i try to run this
## [16:30]
and it's fine if you're not able to run this we don't have the stompiler locally right now
so i'm just pasting this in a file called oh may not alice will this work without cargo it won't
i'll have to do it in okay let me initialize an empty rust project mkdir
week 22
so if you have cargo locally which means you know the package manager of uh rust very similar to npm
how do you initialize a mt package.json you run npm init dash y similarly how do you
## [17:00]
bootstrapper rust application which has the equivalent of package.json which is cargo.tomal
here the equivalent of index.js which is you know whatever main.r is here you run cargo init
when i run cargo init it initializes a rust project for me if i look at the files it has a cargo.tomal
file which is similar to package.json it also has a source folder which has the main.rs file
where i can just replace the contents of this to be the code that we have cool so i've just
initialized the rust project how did i do that cargo init inside the folder where i want to initialize
it and what is the second thing i did i restarted sorry i've replaced the contents of main.rs
now i can run this rust project locally by typing cargo run gives a bunch of warning that's fine and
## [17:30]
remains stuck over here notice what happens here what does this say it says yeah there is a process
using 385 percent what does 385 percent mean it means four vcpus it's using four vcpus or four cpus
and what is the process it is this cargo run process that's running rust on my machine what does this
tell you i did not have to open four terminals in a single terminal in a single rust file i told
you run an infinite for loop and also spawn three threads that do the same thing that run an infinite
for loop of course in the real world you're not running infinite for loops you'll be like a handle
## [18:00]
request that's coming from a user an http request or you know as i mentioned the use case of you know
finding the sum from one to a hundred billion then you'll be like the first thread please find the
sum from one to a hundred million second thread please find the sum from a hundred million to a hundred
million you'll get all of these values and then finally add them up and return them over here
you'll parallelize this that'll be a real world use case but hopefully it's clear
that's the same thing you can have something using more than you know one cpu of your machine
which is good which is great for you know a backend application because you want to scale
backends as much as you can vertically if vertically doesn't work you do scale horizontally as well
## [18:30]
but you know for the first hundred thousand users scaling vertically is great and it's much
harder to vertically scale in node chess can you do it though you can this should say vertical
over here implementing vertical not horizontal vertical scaling in node chess let's say i say
here fear be you have to implement vertical scaling in a node.js process somehow figure it out
firstly let's do a poll do we understand everything i've talked until now
let's take some questions really quickly then 82 percent um i think two or three questions
## [19:00]
of recap will be fine so you know small three four minute break if we split up decalculation
into small chunks wouldn't it create issues one core going down unavailable wouldn't it be better
to maintain atomicity and then let one transaction task be performed on one core if a core goes down
you can always respawn a core and then you know sorry thread goes down is what you're saying
you just respawn into it then to never auto scale only so you are saying here to maintain
atomicity we should never you know um scale horizontally or vertically or horizontally to maintain
atomicity but you really need atomicity you just need to find the sum from one to 100 million
## [19:30]
if you split it correctly into the right chunks and as long as the thread are doing the thing
they're supposed to do you'll find right node.js has worker thread too this is the first one
ah you can also so you can execute other uh processes from node.js so you can still you
know one node.js process can also spawn another node.js process that will pretty much do something
very similar to a thread pool i guess so yes you if you it does not give you access to a thread pool
it does not let you do lightweight multi-threading but yes you can always spawn one node.js process
can always spawn another node.js process and you know um or another c++ process and then you know
that second process can use a another core of the machine if we see okay i'll see that
uh can you explain what increases when we scale vertically what are vcps terms of virtual cpus
## [20:00]
uh because you know when you're on aws machine you don't they just call vcps how did you start
multiple node.js process paralyzing it and how help fast computation and we making three
different node.js files and dividing three tasks yes that's one way to do it right yeah i will just
create three different node.js files first file will find the sum from one to one million
second node.js file will find the sum from one to you know some other big number so one million
to two million so on and so forth yes that is one you know dumb way to do it of course
you shouldn't do it that way um you know there are other ways to split this calculation um and you know share data
amongst various processes um someone for example mentioned worker threads so you can always spawn
## [20:30]
10 processes get the response from them so you can actually do it technically if you think about
yes you can actually do this in node.js so if i this is a single node.js process it can actually
spawn other node.js processes and you know get the final response or std out from them and you know
do whatever it wants to support it's supposed to do with them so you can technically spawn more and
more processes uh but spawning a process is much more heavyweight than starting a subroutine for
example in gulang um so yeah that's that's the difference but yes you can always do this
start multiple processes rather than running node.js.js 10 different cases
the first process itself can be like no i am going to
## [21:00]
this first parent node index.js that you
Thank you.
## [21:30]
Thank you.
## [22:00]
Thank you.
Thank you.
## [22:30]
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Okay.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
Thank you.
You don't know exactly know what's happening.
You know how many codes it's giving access.
How many codes of CPUs are giving you access to.
## [23:00]
Did you start local recording?
Yes.
I said it.
It's much harder to write.
Very hard to write for.
A lot of times you don't need all the optimizations it provides you.
You only need them when you need very you know core access to memory and we never worry
about core access to memory in a full stack application.
You're creating an e-commerce website.
You know.
The only problem is you know it's harder to scale vertically.
But as I said you can very easily scale it vertically by using cluster module and a bunch
of you know.
You can spawn other processes.
Things like this.
But how does ChatGP use Node.js?
No idea what that question means.
What are worker threads in Node.js?
Worker threads is a good question.
Well I will have to look.
## [23:30]
I would assume it's a thing that lets you that sort of runs when you spawn a process.
Worker is main thread.
Promise worker is a new worker.
I would assume so you don't quote me on this.
Kit lets you run another file.
You know start another Node.js process from this process.
Is that what it is?
Someone already mentioned this.
Let's see.
Worker and worker file name.
I would assume you give it a file name and start that specific Node.js process.
Very simple to spawning.
Is that right?
Could be wrong.
Let me open Chat.
Someone knows what a worker thread in Node.js does.
Or workers in Node.js do.
Chat is open.
## [24:00]
No one knows.
Correct.
Alright.
Cool.
May you explain vertical versus horizontal scaling.
We're coming to horizontal scaling very quickly.
But briefly.
If you have a single machine that you vertically scale.
Which means you keep adding more CPUs to it.
You keep adding more RAM to it.
That's what vertical scaling means.
Because as you can see you know theoretically think of it as.
You're increasing the size of this specific machine.
And hoping QR process scales very well.
And you know it can handle more load.
Because you now have a beefier machine.
From first principles you might think of this right.
If I have a bigger machine.
Then of course it will work.
In fact.
A bunch of starters I worked at initially.
## [24:30]
Had a Node.js process.
And would hope by scaling the machine would perform better.
But it doesn't.
Horizontal scaling means.
Here you have some size of machine.
Let's say you know.
5 CPUs.
10 CPUs.
And you increase the number of servers.
So just scale the number of servers up.
And if you look at it technically.
Horizontally scaling.
Because you're adding a bunch of.
Similar servers horizontally.
Vertical scaling.
Here the same server I'm going to.
Increase the size.
Why there is.
Threadful in Python.
If it is single threaded.
I have no idea.
Python is single threaded.
Probably lets you spawn thread as well.
That's probably the reason why it has a threadful.
Can we use fork?
Yes.
Exactly what we're coming to.
Yes.
## [25:00]
You can fork.
And that will.
Pretty much let you handle.
Multiple requests on various codes.
That's what the cluster module.
That's exactly what the cluster module lets you do.
Small recap of the coding part.
Alright.
The recap of the.
Love the questions guys.
By the way.
The coding part is.
If you're running a very expensive thing.
Which you know.
An infinite follow is a pretty expensive thing.
It will keep the worker busy forever.
Whatever is running that specific.
That specific process.
Will be very busy forever.
Because.
It's literally doing nothing.
But increasing the number.
From 0 to infinity.
You can also.
Make this a smaller example.
And you know.
Make see.
Like.
## [25:30]
Find a sum from 0 to.
500 billion.
Then also it's a very expensive thing.
So if you have this very expensive.
File.
JavaScript file.
What do you mean by expensive?
I mean.
This is.
This will take it.
A long time to find.
What is the sum from 0 to infinity.
In this case.
It will keep on running infinitely.
So what did I do.
I started this JS process locally.
I ran Node index on JS.
And what did I see.
If I run it in three terminals.
A single process running.
You know.
Thousand percent of CPU.
Even though I have 10 cores over here.
As you can see.
From 0 to 9.
The single process.
Is not able to take 100% of it.
It cannot.
Take over all of my cores.
But that is not true for.
Trust.
## [26:00]
If you're.
Creating a thread pool.
And starting.
Multiple threads.
That is also not true for Node.js.
Also to start worker threads.
As someone mentioned.
Or you know.
Spawn a bunch of processes.
But here.
It gives you.
Constructs to spawn.
What I call threads.
Which are much more lightweight.
Than starting another process.
So can Rust.
But threads.
And that's what we do here.
What do we do?
We define main function.
We iterate three times.
And spawn three threads.
To do this expensive operation.
We also do an expensive operation here.
Which means.
Four things are parallelly.
Doing expensive operations.
And how can we confirm that?
When we ran edge top here.
Four hundred percent CPU.
## [26:30]
Which means.
Four CPUs are being used to.
Peak capacity.
So in the same process.
We were able to do this.
If we do.
Use worker threads.
I am guessing here.
But I am most probably right here.
If you do use worker threads.
You will see.
You will still see.
Four processes here.
Four Node.js processes.
Each running at hundred percent capacity.
You will not see a single Node.js process.
With a four hundred percent capacity.
If you do use worker threads.
If you do spawn multiple processes.
In Node.js.
Which you can.
You will still see four processes here.
Hundred percent each.
To start three Node.js process.
Processes.
Rather than you know.
The same process.
Running multiple threads.
## [27:00]
So ideally.
We run Node.js application on three cores.
Doesn't that mean.
We created three servers.
Yes.
You created three servers.
Which you know.
Will create issues.
If you create three express servers.
They will try to use the same port.
So that will be a problem.
We will come to that in the next slide.
But yeah.
Cluster just creates one copy of Node.js.
Doesn't share memory.
I don't think you can share.
Pretty sure you cannot share memory.
If you want to share memory.
You have to do IPC.
Still you know.
Have variables from one Node.js.
Spawn.
Go to the other one.
Using IPC.
But you cannot you know.
Natively share them.
If JavaScript is single-threaded.
## [27:30]
Then how it performs asynchronous tasks.
Great question.
Very popular interview question.
How many people have this question.
If JavaScript is single-threaded.
How does it perform.
Asynchronous tasks.
Oh.
I asked it incorrectly.
A lot of people have the question.
The answer is.
You discussed this when we.
Initially shared how.
What the call stack is.
And you know.
Event loop is.
Done.
If you remember.
There was a.
What was this called?
Stack.
What is the website?
I forgot the name.
Stack.
## [28:00]
And then you know.
Callback queue.
What was this called?
I took you forward.
One second guys.
you have a stack where you know anytime there's an async stack what is this probably called
something else so like you don't quote me on this i can just open and see what it means this is your
mean this is the call stack and what was this what is this called what is this called what was that
website bowl someone in chat will tell me what is the thing on the right call guys let me click and
## [28:30]
flip web apis or you know not just web apis anything that you know offloaded tasks or asynchronous tasks
like database calls as well so what happens when you you know run if this is your node.js file let's
say app.get slash rec, s and you do await db.user.find1 something like this let user equal to this thing
and then you know whatever return s.json user let's say i have two of these i have a get and i have a
## [29:00]
post okay let's say they do the same thing let's say both of them get called at the same time which
means you know two people are sending requests to my website almost at the same time since javascript
is single threaded it cannot handle both of them together this is the truth it will not it's not
like it will be able to like i will run this and this line at the same time the let line here and
the let line here will not run at the same time so one of them whatever came first will go here
in fact even the control comes here through this live second only but i'll ignore that for now
the control reaches this line let user equal to await db.find1 now when this await db.find1
happens what is happening a database call is happening we are sending a request to a database
## [29:30]
or you know in case of web apis let's say you are doing a fetch over here that actually sends out
a request that thing is offloaded to the web api section slash database call section
and is most probably most probably 90 percent running on a separate cpu the actual process
that is most probably don't quote me on this so this could be wrong this most probably is running
on a separate thread for example if you're running it in the browser the actual fetch
to send out the request is being done by c plus plus like the browser in c would be wrong so don't
## [30:00]
quote me on this this request goes out to whatever database and you know eventually comes back
and when this is ready when this database call is done is when it gets put here in the callback
queue kr the db call succeeded this is the response that you got back from it
what was this callback queue what was this
there was one thing over here which was called event cube
so the first request came here control this line is pretty much running currently on the stack or
you're currently on the cpu it runs this line it's like okay i have to get some data it offloads
## [30:30]
this task over here and the database call is happening while the database call is happening
it moves on to this other user request over here and then that call also gets offload over here
and now while these two tasks are happening here while this callback queue is completely empty
it can do a third thing if there is another request it can keep piling up this over here and be like
okay i have sent this task to a database call to somebody else let me do whatever i was doing
if there are there more requests i need to handle it can start to handle them and then eventually when
this task is complete it gets pulled from here to the callback queue whenever the thread becomes
free again is when it pulls it from the callback queue and you know executes the rest of the
things which in this case would be the rest.json user and then the same thing happens here
## [31:00]
whenever this succeeds comes here whenever this rest.json happens the thread becomes free again
this uh things move from the response of the callback queue moves over here and then you
can you know do whatever this second question is supposed to do after this line which is
you know let the user know hey there you go this is the response the only question here is
where do all of these offloaded tasks run when i send a fetch request does it happen on the javascript
thread or does it happen on a separate thread i'm sure it's googleable and some of you have already
googled by now so tell me does it happen on a separate thread my answer is yes it probably happens
yeah so so yeah javascript is still thinking javascript is not supposed to do the fetch javascript
is supposed to offload the fetch to someone else while they're doing the fetch it'll do its own
## [31:30]
thing but we have that to make javascript multi-threaded not exactly the crux of javascript
you know the lines of javascript the for loop the while whatever you're running over here
those lines can only run one at a time versus you know if you're in rust even those lines you can
you know parallelize then this for loop runs over here here here as well so now is that question
answered okay even though javascript is single threaded how does it run asynchronous operations
this question sort of a great question to ask to check someone's fundamentals you know do they
fundamentally understand javascript or not wait cool uh shall we proceed uh can we move on to you know
the cluster module are we good to go guys or do we need more recapping i'm assuming so are we good to go
## [32:00]
all right i'm not taking a break we can take one later on um 87 is great let's proceed
implementing horizontal scaling in a node.js project let's say you do want to implement horizontal
scaling if you you're like i have to have a very beefy machine i want my million users to go to the
single beefy machine and i want to use node.js only what can i do you can either start multiple node
projects and you'll be like take care i will just start node index.js 10 times and then you know my
machine is running 10 different node.js processes and hence i have used all the powers of my machine
but this has a lot of problems first this is a very ugly approach slightly better approach is just
## [32:30]
spawning multiple requests number two processes will have four contracts the biggest issue here is
kr if you start multiple processes together this is an express server running on 3000 you cannot start
another express server running on port 3000 you cannot be doing this um there'll be a port conflict
if you want to try it out quickly you know try it out um you might have already seen this from time to
time but let's see if i have a rust express project somewhere here
let's just do it on the next which of these is an express project weak routine
## [33:00]
isn't
let me quickly create an express project even though i'm assuming this is like pretty straightforward let's
say cd express project
import express from express
const app equal to express and then app dot listen 3000 if you write code like this of course
there'll be a bunch of handlers here but assume there are no handlers
and run node index.js once it'll tell you you don't have express you also don't have
package.json so npm init dash y npm install express i'm not using typescript i'm simply using javascript
## [33:30]
let me open this in visual studio code so it's easier to look at and understand what's happening here
if i run node index.js over here still gives you an error you cannot import like this because it's a
javascript project to require there you go you have this you know express project let's say
cool if you run this once it's all good you have a single thing running on port 3000 if i go to
google chrome over here and go to localescon 3000 it says message overload but if i try to run the same
## [34:00]
thing in another terminal i repeat i open another terminal and run node index.js what happens a port
conflict happens it says address is already in use you cannot start another process that's
happening on the same port so the naive approach that we were talking about okay we will do this
we will start multiple index.js does not work so what can we do we can use the cluster module but i
mean this might have changed recently by the way like someone mentioned worker threads so maybe they
are a better way to do this but historically cluster module is something i've used and that also has
recently changed its api so you know today when i was doing this i realized cluster dot is
primary is depreciating and there's another way to you know start uh multiple or spawn multiple
## [34:30]
processes using the cluster module so you know feel free to look google a little bit
also after the class to figure out is there a better way to do this today but this was conventionally
the way to you know scale node.js applications for the longest time probably as well what does it
say it says import express from express firstly we'll do whatever we're doing importing express like
we were until now import cluster from cluster this cluster is something that node.js provides you
which means it's a node.js internal library you don't have to do npm install cluster it comes pre-built
with node.js very similar to you know fs or http all of these come pre-built with node.js you
don't have to externally install them import os from os this library we are only using to find the total cpus that
## [35:00]
exist on this machine const total cpus equal to os.cpus.length this will give you in my machine
this will print 10 because i have 10 cpus on my machine const 4 equal to 3000 nothing too complicated
here now comes this mildly complicated bit if you've done you know forking in the past then this will be
straightforward if you haven't done forking in you know c++ in the past then this might seem a little
overwhelming but bear with me what are we doing eventually we are starting multiple processes somehow
which means this file that you see here will run multiple times it might run 10 times or 20 times
which means the same code is going to run for all of these workers right yes the same code will run
## [35:30]
so what this if check over here does is is this the user started process eventually i will start a
process by running node index.js and this process needs to start a bunch of other processes right i
will start a process by running node index.js which we want it spawns 10 different processes that handle
all the incoming requests so what does the cluster module say it says here if this is the primary
node.js execution which means if this is the node.js index.js process that's running by the user then run this
code and what does this code do it says for let i equal to zero i less than total cpus i plus plus
## [36:00]
cluster.fork what does this cluster.fork do it starts another process that pretty much runs the same
thing which basically means that process will also start from the top and try to run all of this but
for that process cluster.f is primarily would be false which means the control would reach over here
and you know here you can write all of your express logic to do whatever you're supposed to do
and if you are using the cluster module there will be no port conflicts even though you might feel
like here we're still starting 10 processes there should be a port conflict there will not be another
port conflict if you are using the cluster module to you know fork the same process rather than
starting node.js process again again in a terminal the biggest thing that will feel overwhelming over
## [36:30]
here is this cluster.is primary path what it basically means is okay you know you will run node.js
once in your terminal and once you do the cluster.is primary variable will be two over here because
this is the primary execution of this index.ts file this index.ts file is running from the top
and this is true because this is the user started node index.js but this ends up
forking 10 times which means this ends up starting another 10 processes it ends up starting node.js let's
say 10 times
## [37:00]
but for all 10 of these cluster.is primary is false for this guy it was two for all 10 of these again
the code will start executing from the top but the control will reach the else statement where you
define your express logic that you know actually handles the request what is the express logic const
app equal to express it also prints on the screen worker process.pid started what does this tell you
## [37:30]
every process will have a separate pid which means these aren't lightweight threads that you're starting
you're starting multiple processes this is starkly different to how you do it in golang where you know when the request comes you spawn a subroutine
you handle this request you handle this request here we just start 10 processes they are actually
separate processes only it's just cleaner for us to write and you know there is no port conflict
a single node index.js is able to start 10 processes all of them listening on the same you know
3000 port over here a simple route hello world route a slightly better route app.get slash api slash
colon n which means if you want to find a sum from one to you know some number n this request
## [38:00]
handler will do it if you look at the code that's exactly what it does it gets n from the parameters
starts count equal to zero let count equal to zero if n is greater than a very big number then we
add it to a small number and then we iterate from zero to that number and increase the value of count
and then finally return back to the user along with the process.pid we want to eventually debug
okay our multiple requests being handled by a different process which is why we also send back
process.pid here what is process.pid whenever you start a process on your machine it has an associated
process id pid if you start a node index.js if you do a go run some golang file every process that you start
even my google browser google chrome browser that i have here has a pi process id associated with it
## [38:30]
and this log over here should confirm okay we are able to start multiple processes let's try to run
this code and maybe see we understand something better with the code pasting the code here again
to quickly go it over it from top to bottom bunch of imports you can also hard code this you don't
want to use os fields overwhelming hard code this if you have five cpus on the machine hard code this
to 10 or 5. if cluster is primary we put a bunch of logs and then we fork the process 10 times we also
say if one of these workers exit please fork again so that you know if it does one of the workers do
end up caching for whatever reason we restart it again so that you know we still are using 10 cpus on our machine so if any
## [39:00]
of them stops you do this you can also be like me i will exit the parent process which will exit every
other child process as well when this happens um a lot of times this is the approach if one of the
worker dies we kill everything and then you know pm2 will restart the application again and you know
that's how the restart happens or you can just be like if one of the workers stop i will just do
a cluster.fork to again restart what does cluster.fork do it restarts this file again it starts a new
process with the same file but this time cluster is primary is false and you know control reaches here
and you start an express server that is listening on port whatever was the port over here 3000 let's run
node index.js we cannot because we have these kinds of imports let's convert this into a typescript
## [39:30]
project try this later on let me just you know quickly do this you know if you need to try it in
your own time you can also try it right now but again you know it'll take some time for you to
i guess not like npxtsc that's all i did to initialize a tsconfig.json and then i'm going to
replace index.js with index.js because this is typescript code then let me do npm install express why does cluster
there we go npm install express npm install at type slash express notice i did not have to do an
npm install cluster and then this is the code if i compile this how do i compile this ts3 dash b it
## [40:00]
will create an index.js file it is creating it in the root folder because i did not update tsconfig to
have a root editor and an outer which is something that we usually do but today i did not do it because
we have a single index.ts file this is the typescript file i ran node i ran ts3 dash b to convert it into a
javascript file let me run node index.js and it keeps on erroring because i have something already
running from port 3000 so let me stop and let me start and notice what it says what does it say
worker this thing started worker this thing started there are multiple processes that i have running
## [40:30]
with different pids which means they are different processes they aren't lightweight threads they are
different processes that are now handling requests from port 3000 if i go to localhost code in 3000
slash api slash 10 or 1000 what does it say it says final count is 500 500 and a process.pid which is
912.96 there is one small problem is what would you expect when i refresh this page you would expect
the pid keeps changing but notice the pid remains the same it did change initially but now if i'm
refreshing it remains the same it will remain the same for a while and eventually if i refresh again
you'll see it will change which means even though we have multiple processes the same one is handling
## [41:00]
all the requests here does anyone know why because the answer is i don't know why
statefulness is what i thought as well maybe caching same api caching caching where just single
threaded that's the wrong answer
do worker threads run on far left core of the cpu i don't understand that question
may check for parent process crystal for child process copying the parent one yes exactly cool i guess
no one knows the answer i'm assuming it's yeah somehow you know the request when it goes down
## [41:30]
goes out from the browser it has some sort of a fingerprint as you can see now it changed but you
know it has some sort of fingerprint and then the back end is like nature level you turn it from here
as well you can this does not happen if i start another browser if i start the browser there this
it is handled by 91288 here is handled by 9129 if i send the same request via curl
you will see 9129 so it does happen on it is multi-tracked firstly i thought this isn't working
when i was pressing this out before the class like i'm refreshing why is this not changing
then i realized probably you know something is up with how the back end handles request on the same
device um and you know just i'd say to the same core for some reason i don't know what the reason
for that is but if you wait for a while then you will see the pid change for example if i wait for
## [42:00]
if you wait for like 10 seconds then it changes but if you keep refreshing with no gap of 10 seconds you will
notice the request goes to the same pid i don't know why probably something on the back end
cool that's pretty much it um that's how you do you know vertical scaling in notes yes um
and yeah try to figure out the stickiness to me i have no idea why this happens you know why the
it gets started with the same pid capacity estimation all right so let's i know it could
be a break time we could take a small break how's it going uh should we take a break guys yes or no
i can answer some questions during that time i don't think we'll be able to reach indexing today
because we have to do some backing stuff should we take a break and that is a yes so we will take a break
## [42:30]
we will restart in nine minutes so at 7 15 i would assume that would be in india time so let's restart
7 15 india time until then let me answer questions let me open chat here so feel free to ask questions
we'll go from there recap recap recap all right recap from the top what would we be discussing today
generally we will only be able to understand cluster module horizontal scaling and vertical scaling today
and capacity estimation as well i'll take you through an overview of asgs today tomorrow we will try to
write some code in asgs and tomorrow most probably will understand load balancers and indexing these
## [43:00]
will either be an offline video anyways not super important concept to be normal this is important
but here we'll see probably an offline video so we started off with vertical scaling to begin with
what does vertical scaling means to begin with why even scale you scale because your application needs
to handle millions of billions of users eventually initially it has only five of users that are your
friends but eventually you know most applications good companies have millions of requests so they
have to scale somehow now they can scale two ways either they can increase the size of the ec2
machine which means vertically scale or they can add more and more machines to their fleet here i have three
machines running and any incoming request will first go to you know some load balancer
which will load balance this request across all three of these machines this is called horizontal
## [43:30]
scaling so you can either vertically or horizontally scale an application question is what can you do
in node.js you know what should you do in node.js if you're horizontally or vertically scaling for
vertical scaling it's slightly harder in node.js because node.js was never meant to run on multiple cores
javascript was meant to be single threaded javascript was built for browsers and for some reason they
thought okay javascript needs to be single threaded whatever javascript needs to do which you know back then
was manipulate websites a single thread is good enough for that so javascript never had a concept
of creating a thread pool or you know starting multiple lightweight threads and running them on
## [44:00]
various cores and a single process single thread will keep on running that's why it's called single
thread but we try to find you know first principles ways of how can you get around this can i start
multiple node indexes that way i have multiple processes running and you know my uh i have been able
to paralyze my node.js server i have multi-threaded node.js the answer is probably not you know you
will there will be port conflicts when you do this and so we said here to avoid this we use something
called the cluster module which what does it do it lets you fork your process what does working mean
start another child process that runs the same code only the is primary variable for that child
## [44:30]
process is false which means when the control does reach here for a child process control goes to this
else and it starts the express server that will now handle incoming requests so if i have 10 cores on
my machine the very first parent request will reach the if and then you know will fork the process
10 times and then the else is is what gets called in every child which actually start you know handling
incoming requests then we ran this code locally i went to visual studio codes but i copied everything
and ran node index which yes i saw in the logs what do the logs say it says number of cpus is 10
primary is running on 91287 and then a bunch of small mini workers have been started that run on 912
## [45:00]
96 912 8 912 so on and so forth that is what the logs say which means you know control did reach
here and when i send a request from my browser it does say final count is something and the pid of the
process that's handling this request so if i go here what did i write over here in the slash api
slash colon and handler i do some computation and then eventually run the count as well as the
process of pid and we were just able to confirm that the pid changes if you know refresh this again
and again there is some problem that you know for some reason that is speaking us in the same
device we send the same thing from the browser again again this pid doesn't change we have to figure
out why but if i send it from various you know different devices which is what will happen in the
## [45:30]
real world you know you will have people all around the world then it is being handled by
different processes we were able to somehow vertically scale our application it was very weird how we did it but we were able
to do it in a very weird way express can or you know node.js can handle can start multiple processes
to handle incoming requests on various schools that's all we've done until now next we were moving
on to capacity estimation let me open chat again if you didn't know the answer why did you ask this
question this one why i have no idea i mean i asked because if someone else know why there's
stickiness there's like not a lot of stickiness if i refresh now 91289 i want to check someone
## [46:00]
knows the answer you know maybe give a bounty but i'm i don't know i mean probably probably the hard
thing to figure out um or maybe i don't know we'll open chat again so you can let me know if i start
10 terminals or one is it utilizing more than 65 percent remains same with terminal one or 10 why if i start
10 terminals i'm assuming you mean i start node index.js in 10 terminals or one terminal it's utilizing not
more than 65 percent remains same with other okay so you said you have 10 vcps on your machine and you're
running node index.js with a very you know heavy operation in 10 terminals yet your machine is only
able to reach 65 percent yeah there are a few reasons for this like you have other you might have other
## [46:30]
processes running that are being interleaved so you know just because you start 10 node.js
processes infinitely running doesn't mean your machine will stop doing other processes it might interleave
to you know a google chrome a terminal a zoom meeting that you're on and those might be ideal from
time to time so when it interleaves to zoom it might be ideal for some small time and that is what you
know decreases the net cpu usage on your machine you know uh 65 percent request to move class timings probably
harder because it's something that's committed it's very hard to move back from it
um but okay so yeah probably won't have unfortunately even if a poll is you know 10
percent people say we want to stick this time you will have to uh can you explain the horizontal
## [47:00]
scaling architecture logic again yeah so we come to that next only we've discussed vertical scaling
the next topic we also discusses horizontal scaling so we will reach that in slide number five
clusters are good enough to run multiple instances whereas worker threads allowed on multiple
application threads so worker threads let you do this it seems like so you can start threads now in
such cluster-wise threads um so maybe you can whatever it is worker threads in jess
experimental stage it is worker threads which runs off separate thread to parallelize
## [47:30]
seems like you can do that you probably should do a you know follow up class on this
uh and figure out what this is uh yeah right uh
maybe because of the render i don't know i don't know i don't know i'm just thinking i said that
i've guessed a few times i first thought you know there's some cash response coming here so i refresh
this but you know the status is 200 there's like some 302 or something like some status code that
will give you a response but i don't think that this is that um yeah one way to debug this might be
put a log on the back end and see does every time that i refresh does the request reach the
back end maybe the request isn't reaching the back end the browser is somehow cashing the request all
## [48:00]
right we had 955 here or whatever india time 17 someone asked if i'm in thailand i'm not in thailand
all right but i'm not sure where i am for no reason at all i guess i will share at some point
if rush is better for creating back ends why companies are not just i answer this you know
easier to write not just code easier to hire engineers a lot of times all the optimization that
destroys you you don't need i read this node is ideal for building io intensive operations
should this avoid should you avoid using node.js for cpu intensive operations you should avoid
node.js for cpu intensive operations this is a good this is a great point node is ideal for building
io sensitive applications what does that mean node this is the last question then we proceed um
## [48:30]
node runs on a single track if you have multiple cpus it cannot use all these cpus so what does your
statement say it says it is good for io related applications applications which heavily rely on
input output what does i mean i already means you know input slash output from the user here you
will ask the user hey what what do you want to find the sum for let's you create a terminal
calculator in one chest where you ask the user hey what do you want to find the sum for and the
user gives you one and two this is one good example of io input output database calls
sites requests you can all sort of you bucket them into io what the statement basically means is yeah
## [49:00]
it only has access to one cpu so don't run you know expensive cpu operations here which are you
know this is a good expensive cpu operation that you have to run it says do not run an expensive cpu
operation do not run cpu intensive tasks run io intensive tasks tasks that can be offloaded to other
things that have to wait but can wait asynchronously is what you should use node.js for because you know
if they are being weighted on asynchronously the node.js can do other things
diagram okay cool guys let's get right into vertical scaling um so slide number
four before that capacity estimation this is one of the weirdest you know things we have to sort of
## [49:30]
check off our things to do um i have a video with you know youtube and the first thing she asked me
was you know how much video you think is being uploaded every day on youtube so these are the
questions that you know are asked in these sort of systems a lot of times this is what capacity
estimation means there are some practical learnings from this but a lot of a lot of this sounds pretty
useless to me to you know as an interview question i don't know how many how much videos uploaded to
youtube every day i don't follow those stats right but a lot of times you are expected to you know arrive at a number
close to what is that uh the load of a system like this what is the expected load so you'll sort of
face this question from time to time yeah if you're building a youtube how much do you think every
users come how many users do you come every day how many uploads do you happen every day how many
## [50:00]
uploads you have do you think happen every second so on and so forth so practically they become
useful if you want to understand how to scale your system we'll understand a few architectures here
ppm application sess application i'll also introduce a third one if i forget remind me a video
transporter application this is a common system design question where they'll ask you how would you
scale your servers system design they will never ask you you know your system has 10 people how would you build it
they will ask you your system as a million users how would you scale it how would you handle spikes
the spikes you've had only 10 users and suddenly you have a million users then you have 10 users again
how would you scale up your infrastructure how do you scale down your infrastructure
how can you support a certain sla given some traffic what is sla it's a transfer service level
## [50:30]
agreement sla is basically being if you you know ever use aws let's say or if you use resume
they will give you an sla service level agreement they will say okay 99.9 percent we will be up
which means you know in a year we might go down for whatever that is 30 minutes but 99.9 percent uptime is our sla
and if you go down below that you don't have to pay us or you have to pay us 20 percent less you get a
discount in case we don't follow our sla in case we do not do what we promised you that is what an sla is
and the question is the statement is how do you support a certain sla given some traffic now let's
say you know you don't have to pass anything if you don't follow the 99.9 percent of time
## [51:00]
but if you make such a promise how can you make sure you always do follow that sla and never can
you go down for more than 30 minutes these are the questions that are asked answers usually require
a bunch of number one people net here outside the sla is 19.9 and you know the maximum spike that is
expected is a million users then i should always have you know some servers running or i should always every
three minutes check yeah should i scale up should i scale up but if there's a spike that happens you
know during cricket matches and cricket matches happen two times a year then you know during those
two times mine price will wait for three minutes before it scales up by a lot so you know these are
the things that you have to think of what did i say again i said you know in the past estimation
you have to put things like this yeah ipl happens twice every year my sla is 99.9
## [51:30]
percent which means like my downtime can be at max 30 minutes in a year which means
whenever this spike happens i have to recover at max in 15 minutes if i don't recover in 15 minutes then you
know i've failed to follow through on my sla which means whatever is the logic of mine that auto scales
servers that you know brings up a lot of infrastructure needs to keep checking probably
every five minutes okay do i is there a spike i need do i need to auto scale whenever whenever a spike
happens a spike like ipl happens what you do is you you know go to a bunch of providers the ipl bandwidth
that is expected you know to be handled in india whenever people are watching 20 people are
## [52:00]
watching the same thing is you cannot it cannot be handled by a single cloud provider only aws does not
have enough wires in india to handle that kind of bandwidth so you have to have multiple
you know vendors available whenever the spike happens how can i in 15 minutes quickly start those
vendors so these are you know the things that you talk about when you do capacity estimation
estimating requests per second there's some obsession that in these interviews with the per second
requests per second bandwidth so you know if you will say the last how many requests do you think
come in a day you will say oh there are like whatever a million requests or a million users that
will come in a day or a million active users so they'll ask oh how many requests will each user send
you'll say maybe 10 requests so they'll say so there's 10 million requests in a day what does that
## [52:30]
translate to seconds so you know you have to do whatever 10 million divided by you know whatever the
number of hours are in a day so on and so forth 10 million divided by 3600 into 12 24 hours something
like this these are the number of requests that i need to support per second right if there are 10
million requests a day that means there are 10 million divided by 3624 24 requests a second
when you arrive at this number the request is a second number let's say that number is you know
whatever 100 requests a second then you have to be like how much can infrastructure in my machine my
how much can my infrastructure support if i have a single node.js machine in aws how much can it
## [53:00]
it's reasonably handle in one second let's say the answer is 10 it's not 10 for node.js but let's
say the answer is 10 requests a second is what your node.js process can handle which tells you what
i need to have 10 machines available because i need to handle 100 requests a second so that is how
you will arrive at the first number here for an application like this assuming okay my node.js
you of course need a realistic number here you know node.js process can handle a thousand requests a
second and let's say the number of requests that you're receiving are 10 000 requests a second
so you need 10 servers available that can handle all of this load then they'll ask what happens if
there is a spike how do you scale up scale down so assuming assuming you have monitoring that tells
## [53:30]
you how many requests are coming and you know you can somehow spit out here the current number of
requests per second in the last 10 minutes was this number you can sort of use this to scale up or
scale down your infrastructure auto scaling machines based on the load that is estimated from time to
time from time to time you need to check what is the current load on these 10 machines and then this
load becomes a lot then you have to scale up if this load becomes really less then you have to
scale down so the final architecture looks something like this let's say you have you know four
machines right now in aws all four of these are receiving requests from user and every few minutes they need to
somehow aggregate here in the last 10 minutes i received a hundred thousand requests a million
## [54:00]
requests a million requests a million requests this somehow reaches the system how it reaches the
system you know there are multiple ways you don't have to synchronously do this
you don't have to be like a http request game let me send an http request to tell the other side
okay you know a request has come no you aggregate them here whenever a thousand requests come
i will let the aggregated service no thousand requests get even if this gets missed it's fine
so that is how you will somehow aggregate here in the last 10 minutes these many requests
came you will spit this number out you know some database or some process which will be like oh the number went up
will tell the auto scaling group here you need to scale up you need to bring up 10 more servers
## [54:30]
the load in the last 10 minutes has increased by a lot similarly if this load decreases by a lot and
you know this final number becomes 10 requests a second then this process whatever this process is
that is scaling up and scaling down this can be you know different things based on how crudely
you implement this it can be a not just process for all practical purposes here i will receive every 10
minutes the current number of requests i will scale up and scale down my infrastructure based on that
do we understand it now then we reach auto scaling groups tomorrow maybe we'll actually implement this as well
but do we understand at least theoretically get some multiple machines sending data to a single
service which is aggregating the total number of requests per second and then you know sending it
to a process that's scaling up or scaling out we don't understand this like 80 understand this
## [55:00]
so there is some obvious question that i have missed can you post it in q a really quickly
how many requests can node.js handle uh it depends right uh depends on how heavy that
request is if this request is simply returning back the user hello then not a lot of them maybe 20 000
requests a second if that process is doing some forward loop over one to a million then of course it can handle
less there's no port conflicts that means one port is handling all the 10 requests yes that is exactly
the pro that cluster module provides you someone said answer for cluster pid recap recap recap recap
## [55:30]
please one second okay let me explain one more time you are an engineer forget that this is a
situation you're actually an engineer and you created a simple website to begin eventually you'll get into
complicated use cases like a real-time game and a video transcoder but for now you created a e-commerce website
website all right now right now you have a single server over here on your e-commerce website and
it's receiving requests from end users this is the back end of your e-commerce website where is it
running it's running on a ec2 machine let's say users are sending requests here let's say suddenly
## [56:00]
10 million users come some sale happens everyone's visiting your website and you have no systems to
scale up or scale down then what will happen your server will begin to get choked your users will
not be able to receive requests they will get a bunch of timeouts they'll just get bad status codes or they
will have to wait for a really long time for a response to come back and hence this is bad you should
scale up your infrastructure whenever this happens the question is how do you know how many requests
are coming and you know how can you based on that scale up or scale down one crude way to do this
is not true this is actually pretty good for an application like this what makes sense is you can
create an auto scaling group which you know use as a buzzword for now tomorrow we'll understand this
## [56:30]
better okay what is an auto scaling group mean but you know from first principles what does auto
scaling group means yeah you give it a number you start 10 machines and it starts the 10 machines for
you you give it a number no sorry you now scale down to three and it scales down to three machines it
terminates the seven machines so the most crude way of doing this is okay create an auto scaling group and tell it
hey bro your average cpu usage should be 20 50 percent let's say which means you tell the auto scaling group
care if your cpu usage is going above 50 percent if it becomes 80 percent then please scale up the
infrastructure please increase the number of machines that currently exist so that this number goes down
to you know 50 percent what is the other thing you're telling it here if it ever drops to 10 percent let's
## [57:00]
say all the users leave it is night time in india right now then of course no one is visiting your
four servers so the average cpu utilization will go down and then what will the auto scaling
group do it will be like average should be 50 percent i will delete these slowly so that the average goes
up to whatever 30 percent and of course you always need one machine you cannot be like 30 is less than
50 so i will need the last machine as well the auto scaling group will of course have a minimum but
you get the idea that is the most crude way to do auto scaling but you know when you are asked this
question in a system design interview they will give you weird use cases for example you know one use case
was this here the metric is on requests per second okay they will give you okay this single process can handle
## [57:30]
10 requests a second and they will say okay you know how will you build a system that scales up and
scales down based on the number of requests so your answer should be your implementation also should
be here i will have a certain number of machines and these machines will every five minutes tell
another let's say node.js process for now here i received 100 requests in the last one minute or last
10 minutes i received 1000 i received 2000 i received 3000 this will create an average here on
average we have received let's say 100 requests a second and it will tell this to another process or even you
don't even need another process this process itself will tell the aws auto scaling group here scale up the number of
## [58:00]
requests per second that they're handling is very high so please scale up and if vice versa if the number
of requests that they're handling on average goes below a certain threshold then we can scale down
as well because you know we don't we are over provisioned then we have too many machines and we
we can get rid of them to save some costs so this is one rt texture to do auto scaling when you have
constraints like kr we have a very strict sla and you know the number of requests per second that
process can handle is x and you need to you know scale up and scale down whenever this spike comes
whenever the load slowly load might increase slowly there might be a spike as well so you know irrespective of what
happens you need to scale up this is the slightly more over engineered way this is the most crude and
## [58:30]
easy way okay you know give it an average cpu utilization give it an average incoming
bandwidth if the incoming bandwidth goes above a certain threshold then also scale up if it goes below
then scale down do we now understand this crude way of doing capacity estimation and scaling your
systems this is exactly what we'll try to implement tomorrow you know 50 kind of a thing
all right um i think that was good only yeah great cool so now comes a slightly more complicated what
if they ask you okay now you have a real-time application you have a chess-like application
how would you scale now and in a chess-like application you don't have requests per second
## [59:00]
you have persistent connections if there are 100 000 people active on your website they aren't sending
you a lot of messages the number of messages they're sending is low but they have a persistent
connection to your servers and persistent connections are expensive you can only have you know 10 000
persistent connection there's some metric like this for a node.js process if you have more than 10 000
sockets open you'll run into issues which means for this real-time application the metric that you're
worried about is not the number of requests but the number of people currently active on the website
if i go to chess.com you will see they have this number aggregated somehow okay currently these many
## [59:30]
people are playing if you go to a bunch of other you know live streaming websites like twitch they
a lot of times have on the top right currently 8 000 people are active on this website so you always have
this number how this gets aggregated is a different question in a distributed system like this
this is also a challenge yeah this machine has 100 connections currently open this has a thousand
connections this has 1300 this has 1400 how do you aggregate this you know the answer means the same
you create a aggregation service like this anytime a person connects this guy tells hey i have a
thousand people now every time a person disconnects this guy tells sorry i have 99 people now you can
also back this off you don't have to not every change needs to go from here to here even if this
## [60:00]
number is off by a bit or you know it's slower to finally catch up to the real value it is fine you
don't need this number to be exactly accurate at all times so every two minutes you know they can keep
reporting their active users that number will reach here and this will send this to the database so that
users can see this on the front end as well you want this aggregate number shown on the front end as
well this will also try to find an average here 88 000 people are live we have four servers
currently which means every server has 20 000 open sockets i need to increase the number of
servers because i know okay you know our single machine can only handle 10 000 at a time so this
will tell an auto scaling group it will tell aws please scale up to eight servers and you know the
## [60:30]
number will get increased if these connections go down then of course vice versa would happen
another like one very challenging thing that happens here compared to the last use cases
you know if you have 20 000 people here and you scaled up you need to slowly drain these users to
the other server you need to move some of these users to the other server which you know requires
a bunch of client side logic which means on your website over your react code you write this logic
to you know disconnect and reconnect to a fresh web socket server the other problem comes when you
drain down let's say a bit of increase the number of servers what if you decrease the number of
servers then you know this server will die all the people that had persistent connections here
now need to be moved to other servers so this is one thing that becomes challenging if you have
## [61:00]
web socket connections this is not a challenge for http servers for http servers request
go request finishes so the server dies it's fine all the requests will start to get out to the other
server but for a web socket connection the server that is dying will take down all of these web
socket connections with so you have to reinitiate those connections to a different server from the
browser you probably need to show the user somewhere on the uik you are disconnected and then you
eventually when they can show them you are reconnected something like that
um but yeah that's a beef of how you do this in a web socket system real-time chat application do you
understand this let me share the last one and then let's call it and do questions um so that means
## [61:30]
we will do horizontal scaling tomorrow which is fine um yeah the last one was a video transcoder then i'll
locate two questions the third weird use case is you know video transcoder or replit like website
or you can say even lead code but you know not really lead code submissions happen in two seconds
replit where you have to give the user access to some compute for you know sometimes two hours and
video transporting also takes sometimes two hours what are these three use cases let me quickly share
## [62:00]
and then you know the way you scale in all three of these is actually fairly similar video transcoding
means when you go to youtube.com and upload a video ever i don't know if you've tried it but when
you upload a video you only give youtube a single mp4 file you give youtube a single mp4 file and
youtube converts it into various qualities it converts into 720p 360p so on and so forth
three qualities this process is called video transcoding it is transcoding your 1080p file into
various qualities this can take a long time this is a very expensive operation what do you mean by
expensive i mean you know converting a 1080p file to three variants will take a lot of the cpu on the
## [62:30]
machine that they're running on um so you know if suddenly 100 people come to your website and upload
websites even upload videos even though 100 as a number is really small only 100 people are uploading
you need a lot of compute for this you need almost 100 you know recently sized machines because it takes a lot
of you know time for this to happen for you know um and mp4 file to get converted to 360p so on and so
forth so the question is how do you scale it like this where you know you know okay you will have
a use case where you have to have some compute ready for the user for a long time because video
transporting takes two hours and if you go to replate ever and you know try to create a new repl in any
## [63:00]
language let's say node.js then also you have access to bcv replate machine i have a video on
replate so you can look at it i don't follow this architecture there i follow a very over-engineered
kubernetes architecture i do share this architecture there though okay this is taking a long time for
me so when you go to replate also then you have access to a machine because you have a terminal where
you have a bunch of commands they're running on someone else's machine same happens on lead code
when you submit it runs on someone else's machine only on lead code it's like very small so this
architect isn't really valid for lead code but for the other two what you have to do is whenever
people come to your website and say i have uploaded a video or i want to create a repl you need to give
## [63:30]
them access to some compute immediately what do i mean when i say compute i mean you have to give
them access to some 2gb and you know whatever two cpu machine here this is exclusively for you for the
next two hours when you're doing an mp4 transporting it's a very expensive operation for a really long
time converting 1080p to 360 converting 1080p to 780 is a two hour long process that needs access to both
the cpus at 100 peak so whenever user is uploading they need access to some part of your computer this is
all of the machines that you have in a very big pool let's say and you know you have to sort of
share these machines somehow with users you have to give the first person comes you give them access to the
first machine second user comes you give them access to the second machine third user comes you give them
## [64:00]
access to the third machine then the fourth user comes is when the question comes to what happens
should we auto scale or should we do something else and you know there can be multiple answers here one
answer is yes please auto scale so you know what you can do is you know whenever a new request comes
to create a new mp4 file um or you know upload a new mp4 file you can have a warm pool basically of
servers you can have a warm pool of servers what does warm pool mean it means they are ready these
machines are ready but there's nothing running on them they are ready to get a request from the youtube uploader service
yeah someone uploaded mp4 i will now handle it and then you know another person i will not handle it
## [64:30]
and as these handles keep on happening you keep on increasing the warm pool as well you always have
let's say 20 machines ready that are warm by warm i mean they're ready they're not doing anything
they're ready to pick up requests if you know okay you know peak you will only get 20 uploads in one
minute if you know okay at max your slas okay if you send me 20 machine uh uploads i will handle it
if you send me 21 i might not be able to handle it but my sla clearly states you will you can send 20 to me in a minute i'll be able to handle it
so you probably need a warm pool of 20 at all times so that you know as people send requests you sort of
warm pool keeps on increasing and you know you keep assigning the machines one by one why do you have
## [65:00]
to assign every user machine because as i said you know this is a two cpu two gp machine that all those
resources will be completely used for a video transcoding process the same is true for you if you go to
the plate you get some v cpu some gb memory some space over there until your replied session is closed
so you know they need to give you some part of their compute for a long time so this is one way what is
the problem is number one you're maintaining a warm pool you have 20 machines always running which might
remain idle so you know you're playing for 20 machines always not a problem at scale if you have a lot of machines you know if you have a thousand
users then it's fine you pay for 20 extra machines when you're creating a thousand machines every
month so the cost isn't anything compared to you paying if you have throughout the month you're
## [65:30]
starting two thousand machines it doesn't matter if you have 20 in a warm pool for a long time it's
fine but that's the first problem what is the second problem resource sharing is also sort of a
problem here you know you are restricting the user you will only be you will have complete access
to two cpus even if you are not using it maybe this 1080p to seven uh 1080 1080 takes 100% of the cpu
1080 takes 100% of the cpu but 1080 to 360p does not take a lot of the cpu so you know would be nice if this can be shared you know
if i can just have 20 cpus that can probably be shared by you know 30 videos because you know
a lot of times one video reaches the 360p stage so it does not need as much cpu so you can't really
## [66:00]
share compute you are restricting here every video will have its own set of compute and gba parameters
you know that is the downside of this approach but still a pretty decent approach to following you
know this third use case of having a replete like a website or view transcode website have a warm pool
and increase the warm pool what is the other thing you can do the other thing you can do is
an architecture we've discussed a few times you anytime a video transcode happens you push it to a queue
and then you know you have workers that asynchronously pick this up from a queue and if this queue length becomes
very big is when you scale up your servers so you know if a hundred people submit a video upload and
you slowly can scale up this length has become very big let me scale up the number of servers to 10
## [66:30]
and then as this length goes down throughout the day because they will transcode and as they transcode
this queue will sort of become smaller and smaller then you can scale it out so that is another sort
of architecture the problem with this architecture is it works for video upload because video uploading
youtube says after you upload youtube says you please wait for one hour videos processing so you know
they have that kind of an expectation slash sla video this is not true for reflet when you go to reflet
and that is why reflet takes if all of us will try to create reflet at the same time they cannot have
a warm pool of a thousand people they usually do not get a spike of a thousand people but you know
if all of us right now go here then most probably will crash reflet because they don't have such a big
warm pool and they cannot use this queue based architecture because this is low you may only have
three workers let's say and everyone will pick them you know slowly slowly one by one versus and you
## [67:00]
know you can't expect that sorry wait for the next 30 minutes we will get a computer for you you
cannot sell that to the user which is why this queue architecture will not work for reflet what will work for
for reflet the original warm pool architecture or a kubernetes architecture that i've already discussed
in a youtube video let's call it here guys boy we discussed a little too much i think i've been
speaking for a long time so let's you know do some candid discussions questions all that jazz um
is there any other special kind of way to scale applications in some use case no these are the
three i can think of um generally the thing that will be asked is this um you know i guess the fourth
thing can be you know cricket matches uh because when you have a cricket match uh you know so this last
## [67:30]
thing uh cricket match that's happening in mumbai let's say this is the you know india map mumbai then
the video transcoding is actually something that doesn't need to scale a single stream
goes from the mumbai server to some server you know in some data center let's say in mumbai only
and this sort of converts the incoming stream which usually is rtmp over to you know nhl stream the
problem that comes is how do you send this to so many people so usually the scaling problems we've
discussed here is not about sending data here a lot of people will ask a lot of data at the same time
it's more about a lot of people will be like yeah give me some i want to sign up i want to sign in i
## [68:00]
want to do something or you know very simple e-commerce website backend route handles this is a completely different
problem if you have a cricket match happening the problem is here too many people are asking for
you know 720p video which is a lot of bandwidth and you know india cannot support this much bandwidth
so how do you 720 a lot of people asking for 720p video how do you send this you know for all
practical purposes mp4 video or you know hls is a better format that is used for streaming in these
websites how do you this is the easy bit getting an rtmp stream transcoding it to hls is the easy bit
and the creating three quality out of it is the easy bit the hard bit is sending it to so many people
## [68:30]
how do you scale that and the answer surprisingly over there is also auto scaling groups in aws only there's a video on
youtube where hotstar discusses this how do they scale their infrastructure the answer surprisingly
was auto scaling groups in aws i thought they would have a very elegant slash you know cloud native
architecture but apparently not they use asgs which is something we'll be discussing tomorrow
to scale up infrastructure in case of spikes all right with that let's answer some questions
## [69:00]
clusters in node.js allow multiple instances whereas worker threads allow multiple application threads in a
single instance okay that's what i'm worried about okay it lets you run multiple threads in the same
instance does that mean node.js is not multi-threaded anymore because you're you're saying it lets you
have multiple threads um yeah you send me the second thing uh you know worker threads so so there's the
concept of you know workers in the browser but i want to understand worker threads on node.js if that is
discipline does cluster worker do all the calculation yes if you look at the code
## [69:30]
this calculation is being done on a worker so you know if you have 10 small whatever the child
process if you have 10 child processes that were created and a request comes to a specific
process id this thing over here then you know this logic is being run on that specific process id
or you know that specific process is handling or doing this very expensive computation
um notion can you explain horizontal scaling architecture again yeah we'll do this tomorrow
again let me quickly share horizontal scaling i'm assuming your question is what is horizontal scaling and
the answer is fairly simple if you have you know a backend application if you want to horizontally
## [70:00]
scale it means you want to increase the number of servers that can handle requests you will usually
have a load balancer in front of them so the user will send a request to load balancer and the load
balancer as the name suggests will forward it to one of these instances if you feel like the load is
going up by a lot then you can horizontally scale which means you can add more instances or if you're
using the cluster module if you're using a language like us that's handling you know creating threads
to handle all the requests then you can vertically scale as well you can increase the size of a
machine those are the two ways to do scaling um off-topic request okay i answered that
## [70:30]
let me start on the bottom are we using all the cores by using uh cluster modules yes we are
starting 10 it's similar to you starting 10 node index.js processes so yes if you start if you start
node index.js processes or if you run node index.js 10 times then yes they can theoretically run on
all 10 cores of your machine do they as someone said someone tried and started and node.js processes
you know infinite by loops they all of them cannot all of these are very expensive i mean they are
completely used whenever the cpu comes to them cpu realizes it does not leave me it keeps on
running me again and again so whenever it interleaves back to zoom or google chrome is when they
## [71:00]
might be you know the core might be used for something else but yes theoretically if your machine
was running no other application then yes if you start 10 node.js processes or if you use the cluster module
you can use the power of all 10 of those cores please revise this we will tomorrow revise this
hold on this link to we will anyway start from top but yeah sure happy to
the node keeps send requests the same server because a feature in chrome at the browsers
if both requests come chrome wait for the first request to finish and then save the result and
pass it on so avoid command shift r i tried command shift r as well still did the same thing and also
this happens in postman this happens in curl also so this was a browser specific thing why would it happen in
## [71:30]
curl why would it happen in the terminal if i'm running curl
as you oh no it does not happen in curl so yeah it's definitely something in the browser and postman
so yeah if i send the request on the browser then the pid changes in every request it is a browser
specific thing that's what i had guessed only but uh yeah so that you want you to two stack up
only one of those responding uh makes sense we have a similar problem and what was the solution
the volume you have some problem you might be using set timeout here
## [72:00]
said that being said said that the comment is true cluster does not do round robin load balancing so
as long as work one is available
difference between f5 and control f5 my best guess is that your browser is keeping a connection to the server live
ah that might be it so that might be it the browser is keeping a connection alive to the server how i
don't know but you know because after every if i tried the same thing after 10 seconds then it was
not a problem if i stay here for 20 seconds and then refresh then it was going to another worker
but if i immediately keep refreshing then it went to the same worker so it's probably creating a
connection somehow to the worker and then you're not letting go of it for the next 10 seconds 20
## [72:30]
seconds this is why you know the same pid keep on coming if i wait for some time in the place then
it happens then if i refresh it again and again here only then it doesn't happen so yeah good find
should we do 25 25 dollars let's do 25 dollars in case you need it amount if finding the link
sir can you show how to implement auto scaling in one two hundred projects yes we will
we will yes i will understand auto scaling generally tomorrow we will understand auto scaling groups
uh in sorry auto scaling constructs in kubernetes and then of course we can add them to you know
whatever projects we're creating uh how to calculate requests per second for my application without
## [73:00]
doing a load test you need a load test for that you just need some basic monitoring what is monitoring
that's the name is just monitoring the number of requests there are multiple ways of doing it we
will cover this in one two hundred when we reach new relic or grafana so google about them that
there's one way to monitor number of requests but generally basically your system is you know
logging all the requests that are coming and uh you know you take those requests and put them in
different system but you know grafana does this or uh prometheus does this little more
elegant fashion which is something we'll discuss in one two hundred um sir will you show how to
can you share the cpu realization after poking different processes yes you can when i recreate
## [73:30]
whatever i did and you know i'm not overloading if i put like a while loop here let me put like
let me decrease the num total cpus to three over here and let me in the in this process rather
than creating an app server let me do an infinite volume here
then ctr plus plus now if i run this and if i go to you know whatever htop you will see
why do i have so many i thought it decreased to three worker one two three four five six a lot of
## [74:00]
work started which is all of these over here and there is zero cpu utilization here for some reason
let's also log firstly let's decrease we did oh it's just in typescript my bad tsc-d i forgot to compile it
which is why as you saw there were like 10 processes they were at 0% utilization because you know i was
not sending requested but now let me compile this code what is the code again what is the change that
i've made whenever the fork happens in the else which is in the child process i have an infinite
for loop so you probably keep running for you know infinitely which means it will be a cpu intensive
process let's compile the code let's run it primary is running probably child children as well
## [74:30]
you will see one node.js process running in 96 another one in 96 another one in 96 there are three
node.js processes as i said it's if you use the cluster module a new process is what is started
which means you know you will still see three of them over here it's similar to doing
node.js the thing that cluster module provides you is you have a single port that can now handle all
the incoming requests so yeah that's the auto cpu utilization after starting multiple processes
if you have started normally you know with the original code that we had then you know as you saw
in you know edge top over here i saw 10 different processes they had zero utilization because i'm not
sending any requests from the browser to them so you know the cpu was at zero percent when we
reach kubernetes i have actually i structured the syllabus yesterday i think there is three to four
## [75:00]
more weeks before we reach the right side of the syllabus which includes you know monitoring and
advanced stuff so four weeks i would say how to cancel that the node keeps send requests to
same server okay answer that sir will you show how to implement answer that
i don't remember sir i gave the bounty i'm sorry i was not able to review it um i've seen it um
i just need to merge it there's all the amount here you can get that but yeah i'll merge it soon
all right one more round of questions guys let's do it all right cluster pid answer
## [75:30]
when you when a new connection is established it is assigned to one of the worker processes and the
worker process will handle all subsequent requests for that connection until the connection is closed
there's a connection timeout suppose the connection was assigned to one of the workers which is
why it was having the same id as long as the connection remains open what does connection
remaining open mean the problem is if i open the network tab over here you will notice you know
## [76:00]
the request ends so what do you mean when you say connection is open i did that in the stack of
flow after that someone else sent as well well after something the browser closed the connection due to
an activity so you're saying the http request is somehow active or something else what do you mean
when you say connection causing that makes sense that was the other thing
the master process you know just the cluster model creates a master process the master process
responsible for creating and managing the worker process exactly that's a great way to put it i probably did not
mention this at all okay you know what is the is primarily doing here what is the master process
doing here all it's doing is creating a bunch of forks and what is the other thing worker
processes are actually supposed to you know run the thing that's supposed to run on multiple cores
## [76:30]
and then distribute connections when a client connects to your node.js server the connection is
received by the master process and the master process then distributes it to individual child
processes that's a great sort of you know thing to screenshot and more comprehensive we can
understand um you know what happens all right um i guess you run all freelancing
goes to kia technologies firm can you share the importance of starting agency firm as well yes
for freelancing um the benefit is you know it only applies if you earn under you know some certain
income package which is you earn less than 75 lakhs number one you know if you have a company you
know llc or private you know get the easiest one you can for number one distribute salaries which is
## [77:00]
pretty legal you can say my mom is my ceo my sister is my ceo whatever give them titles and you know
distribute salary what is that why is there a benefit there there are slap income slacks you know whoever is
getting less than 10 lakhs doesn't have to pay a lot in taxes so you know you first distribute amongst 10 members of your family
that's not benefit you have other benefits you know this is not really a benefit if you read about
it 4480 and 4480 um you can't really use them in tech because you have to show expenses
and tech doesn't have any expenses but people do it i don't recommend doing it what i recommend
doing is you know employees and you know distributing money and c is all your best answers
okay notion doc notion doc
## [77:30]
yes uh forking over here is why i'm going to forking in c plus plus jai akumar
browser browser browser disable cash if you enable it again that makes sense so yeah but i still don't
understand what yeah caching makes sense if you say something's being cached somehow
then i mean i'll be like sure when someone said connection remains open i just want to understand
what caching means over here um when the last person come last time will probably come monday
uh and that's a quote probably a month guys uh
## [78:00]
in case of hotstar serving the same things might be multiple users it is a use case for caching right
how does asg help there yes it is a use case for caching but what is caching where do you think
caching happens it happens on machines right what is a cache if there are multiple people in punjab
you want to make sure all the people in punjab get the data from the machine in punjab if multiple
people are in rajasthan you want your source in mumbai sends video to a machine in gujarat then
everyone gets it from the same thing right so you do have to cache and you know a lot of times you
don't need caching you need cds you know content with the networks which pretty much do what you're saying
## [78:30]
the cache files um but yeah go through the video covers it in detail it's on youtube this is for
architecture video you'll see that like a big guy explaining how they do what they do once answer
that i'm not in thailand but otherwise there are multiple a solution countries that can have the same
how much is it's a good question it's something i'm also trying to figure out an answer do we need to
have some flavor of full stack in that three because you know most projects are full stack only other than
writing the contract you do one of the full stack stuff so answer is yes i mean the what you've done
## [79:00]
in the code is more than enough you don't need anything more than that in full stack we might
have a small mini you know full stack bootcamp in web3 as well because yeah which one is better pm2
or the code one what is the code one one pm2 or code one what does code one mean it's pm2 this
is pm2 are there two different pm2's i have no idea i don't use anyone use pm2 um it's um yeah we
just use it right now because i have a single server but you know eventually your containerize your
applications and you just start a dock or container in you know restart mode so if it drops it
it starts um yeah so doesn't matter you use anyone for now but eventually you won't be using them
## [79:30]
what if we have an auto scaling then what will happen if someone ddos is the website considering
we didn't have detection your servers will blow up yes your servers will increase right you of course
have a max limit in auto scaling you have a million max when you auto scale you have a million max
can i at max have 50 machines so someone ddos is you have 50 machines and that's what you'll pay for it
if we drain users and packets will lose our users disconnect from the connection they might see lag yes
if you drain users which you avoid as much as possible in a web socket connection but yes if you do that
there will be a lag of you some message being missed i don't know you will need to refetch the
messages when you when the connection of the users if youtube is so in youtube suppose i upload a video
quality to 1080p will youtube transform also convert it to 1080p or will i try to fix the maximum quality
## [80:00]
interval it will most probably i don't know actually how youtube does it i would assume they they still
convert your 1080p into another 1080p version because you know their 1080p version might have
optimizations a lot of compression that you know is good because you might just upload 100 gp video
if you upload 100 gp video doesn't mean all the end users when they're in 1080p mode they should also
not see 100 gp right so it will compress it the video so it will it will answer is yes it does recreate the
90p variant all scaling and maintaining a warm pool all these things do we code this or is it more like
turning on some service it'll handle great question there are gys for this for what we'll understand
the gyi there are clis for this there are you know node.js libraries for this so you can do pretty much
## [80:30]
all of this you know using anything you want you do it from gyi you of course don't want to do it from
gyi you want you know what we discussed we discussed you know there'll be a process that will be
listening to the aggregate values there will be a process that will be listening to the aggregate values
and telling the auto scaling group yeah please scale it out to 10 machines please scale up to 20 machines
so you know there's a node there needs to be node.js library that can talk to an auto scaling group so
yeah uh see this see this um i couldn't do because of slow laptop decrease this decrease the number
of cps to 2 and then try it right answer answer answer answer all right cool guys should we call it
## [81:00]
or should we do one more round let's do one more and then we'll call it
there is a keep live header in the browser it takes some interval
but there is nothing but yeah fine things i can't select what is that could be the keep live header
i don't know probably yeah i have a few doubts in the thread please check this thing
oh my god you naughty boy akhil i mean i'm not gonna go ppns you would have found out where i was
but no you will not i was able to read it in the title so very very fishy the first time i'm seeing
## [81:30]
like a double check links like i think fishy what he sent was an ip the thing that would you know
sorry sir you're smart i'm smarter if you are bad i am your dad if uh the crypto
course launches in may and it takes five months to end when the crypto bull run end by then
i mean i i trust me i cannot predict this no one can break this if i were to yes it might and might
be on the bullish of the bulls we don't know
uh no cluster only one person yeah i saw this as well in the morning
uh and you know this is answer pretty much gets us nowhere um yeah
## [82:00]
is what if someone sends malicious code to the video what does youtube i mean i'm sure they have
bunch of text to make sure that the video format is like a very common attack vector whenever you're
getting files from an end user video you do a bunch of security checks if some thread or other
process is running in the back for handling asynchronous tasks then the process or thread
blocked then how does node.js claim to be non-blocking
the javascript thread is non-blocking the javascript thread can still run there is an asynchronous thing
that is being handled by someone else there is a file request that might be happening then
## [82:30]
i read that might be happening there might be a fetch call that might be going out there might be a database
call that might be going out but the thread is still busy doing its thing right moving to various code
segments and you know executing the thread is non-blocking whenever what does non-blocking
mean whenever you reach a code that looks something like this you know const x equal to await some
function you are not blocked over here the thread will go and do its thing and eventually come back
here whenever you know this await which is you know just await is nothing it's just syntactic
sure for promise whenever this promise resolves it'll just come back here um
## [83:00]
merchant app on the stack is all i will say it will happen when is the question
how does the cluster exit a process exit stop the process why is that a question why how does the
cluster exit works oh if you stop the process you stop for the children i guess that's a question
it'll stop the process how can two different cloud providers come into picture oh well for example in
case of ticket match one cloud provider is not enough um so you know you will have deals with
multiple cdns content delivery networks and you know some of them will have servers and some of them
will have servers and then you know whenever the peaks peak spike of vehicle happens is then you know
## [83:30]
you will turn on all cloud providers and be like bro every one piece of the right traffic if the crypto
course launch accounts for that can you show the calculation for an sla uh calculation for the sla
for which sla um for example you know one basic paper math was the basic most basic method was k our
server can handle 100 requests per second and our system has a million users each user sends 100 requests or
thousand requests in a day so i did what i did number of users into number of requests in a day
divided by you know 3600 into 24 which is the number of requests per second that is the number of
requests per second we have a single server can handle 100 so how many servers do i need this number
## [84:00]
whatever this number is these are the number of servers that i need um to handle this uh second
question sorry if i already answered this but can chess game be made by http server than websocket
for most practical purposes yes but there is one thing for which you know you cannot use http the problem the
thing with chess is you don't send a lot of data so there are two benefits of websockets one whenever
you're sending a lot of data you should use that socket so you don't have to do the three-way
handshake every time an http request is sent so that's one benefit chess may you don't play a
move as often so it's fine the other problem that there is always server segments you have to push
one person makes a move it needs to be pushed to the other side http cannot do that you cannot push
## [84:30]
something by http so this guy either needs to keep polling here has the movement has the movement which is bad
good thing is that so you you can make whatever you can make in websocket you can make http by polling but you shouldn't do that
yeah i want money not to find my message i will not please ping angkor or rookie they will do it uh
end of month this year is when your money gets spent so you should have it by 31st maybe like
second third also there are a lot of people like small big monkeys but yeah if it's less than 100
what are the best operating system it's open source blockchain especially related to fintech
## [85:00]
all fintech all all d5 protocols uniswap drift protocol have their contracts open source maybe not
open source all right thank you notion doc does not open another notion doc by rohan badia
and one by abhay so last two things guys and i'll call it it's my internet bank
well you're out of luck either notion is down or my internet is
and it is motion
## [85:30]
yeah oh there you go let's see
sorry guys oh no oops did not reload reload we'll have to call it here guys sorry these
two notion blocks got missed create a thread if you're super important create a thread and you know
tag me there i'll get from there soon enough let's call it here guys good class i'll see you guys
tomorrow we will be implementing some auto scaling groups in aws maybe doing a bunch of other things
