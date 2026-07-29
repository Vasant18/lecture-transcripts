# 15.2 | Docker part 2 (Reuploaded)

## [00:00]
you know okay this class has a prerequisite of yesterday's class so if you did not go through
yesterday's class most of you will not understand anything today I won't recap a lot of what we did
yesterday so if you missed yesterday or if you don't know Docker already today's class is going
to be heavy and feel free to drop off if that's the case if you are in yesterday's class then you
should be able to follow along we're still on projects.100xf.com Docker end to end yesterday
we did everything from slide 1 to slide 13 today we'll do everything from slide 15 to 20 slide 14
I'll either cover at the end or in an offline video because this is fairly simple I don't want
to break the flow of today I think when you initially join a class you know you have a lot
## [00:30]
of motivation to discuss difficult things so let's discuss all these difficult things and this we can
come to eventually at the end of the class or in an offline video. Quickly to recap yesterday we did
slide 1 to slide 13 understood what is Docker what is containerization history of Docker how to install
Docker and some more you know Docker specific constructs then around this point is when we
installed a Docker in our machine and started to run a few commands with it understood what was the
Docker file how can you create an image how can you run an image how can you pass an environment
available to an image how can you do a few more things like Docker exec which is something we
discussed at the end of the class lastly we were supposed to cover how you can upload your images
## [01:00]
to Docker as well we did not do it because we did not have the time and I'm skipping it today
because it's very easy I'll cover it eventually or in an offline video and today I want to first
cover some advanced concepts what are the concepts we'll first understand what are layers then we'll
understand what are networks and volumes and then lastly you don't see it here because this does not
scroll right now but lastly the very last slide we will discuss about something called Docker compose so
four things we are learning today layers networks volumes and Docker compose that's the goal for today's
section let's get right into it first thing you need to understand is something called layers in
## [01:30]
Docker I'm repeating one more time if you have not gone through yesterday's lecture all of this is
going to sound a little difficult so yesterday what we did was we created a bunch of Docker images
we built those images and ran them if you remember from yesterday's class we were
we were running these commands like docker run a lot docker run mongo or you know docker run dash p
27017 colon 27017 mongo this specific command would let us start a container on our machine
we also created our own docker files and were running the docker build command if you remember
using something like this and then when we built an image we eventually ran that image as well by using
## [02:00]
docker run backend let's say so this is what we did yesterday and if you remember the docker file from
let's see if I have it somewhere on my machine even if I don't I think it's somewhere here let's see
this is what the docker file was this is the docker file we wrote yesterday at the end of the class
from node 20 this is the working directory copy over the code run three commands expose the port and
then use cmd all of this ran when you are building the image which means all of this runs when you're
## [02:30]
running the docker build command when you're running the docker build command all of this runs when you're
running the docker run command then this last command runs that actually starts your node.js
process this is where we left it yesterday but I said if you remember this is not the most optimal
way of doing docker containers for a node.js application before we understand what's the
optimum way of doing it we need to understand what are layers because the reason they're not optimal
is because they're not using layers effectively hence the first thing we understand is what are
layers in docker in docker layers are a fundamental part of image architecture that allows docker to
## [03:00]
be efficient fast and portable very jargony a docker image is essentially built up of a series of layers
each representing a set of differences from the previous layers so this is a little jargony of a
definition what it means is whenever you create a docker image whenever you run all of these commands
one by one command one command two command three it's creating layers for you one by one it's creating
something called a layer and the final image is nothing but one layer on top of another layer on top of
another layer on top of another layer on top of another layer eventually your docker image looks
## [03:30]
something like this there is a base image that you start from which is this from statement right here
that's the central first layer and then the second line runs another layer gets added on top then the
third line runs another layer gets added on top so on and so forth very similar to an onion it's not a
single command they run one after the other first this thing runs which starts a base image and when
this succeeds is when you say first layer is done then the next line runs and when this succeeds you
say the second layer is done the second layer is only some extra things on top of the first layer so
## [04:00]
the first layer will bring node.js to your machine it will bring an image that has node.js file system all
that jazz and the second layer will just add a working directory on top the third layer will just copy the
code base so if you find the diff between this whole layer three layers minus the two layers it will just
be you know copying over the code base they're incrementally being created and there's a benefit
of creating them incrementally which is that you can cache these layers if i have this from node.js 16
alpine in one docker file and i build that docker file and then i start another docker file i start
another onion which uses the same base image then this layer and this layer can be cached they can be
## [04:30]
reused if i have two docker files with the same base image i don't have to get them from docker
hub again and again i can reuse this central layer that's the benefit of introducing layers if there are two docker
files that let's say have one two three three lines exactly the same assuming the source code is the
same everything is the same then even the three layers can be shared between those docker images
the final docker image that is created can share these internal layers that's why in docker layers
are a fundamental part of the image architecture that allows docker to be efficient fast and portable
a docker image is essentially built up of a series of layers a docker image is just a series of layers
## [05:00]
each representing a set of differences from the previous layer this one has just node.js this has
the working directory this copies over the code base this runs npm install so on and so forth so that's what
layers are how layers are made the base layer the starting node.js or whatever image that you're
starting from that's the first internal layer over here then instruction layers anytime you write run
anytime you write copy anytime you write workdir all of these add a small layer on top they add a
small layer on top of the layer that came before them reusable and shareable layers are cached and
## [05:30]
reusable across different images if there are two images that have the same base image they start from
this base image will be shared across those and lastly they are immutable once a layer is created it cannot be changed
if a change is made if i change this workdir to be slash app 2 let's say then i can no longer use this
second layer the second layer will change and every subsequent layer on top will also change
anytime you change a line over here or if you change your source code that is being copied
that layer breaks and all future layers also can no longer be cached they no longer can be reused
you add new layers on top we'll see this visually very soon if you don't understand this very well yet
## [06:00]
so this is a high level of layers we'll understand them a little bit better as we run commands
but it's sort of an important concept to know in docker especially if you're optimizing docker files
let's understand layers a little more practical i have a simple node.js application over here which is
the same application we had yesterday if you remember this application we had a simple index.ts file
inside which i had a basic express server and some database prisma as the orm and i had two endpoints
a simple health check endpoint and a post endpoint where you can create a user given the body email and
## [06:30]
the body name very basic application does nothing and yesterday we created the docker file for it we
wrote all of this code if you remember and this is incorrect because we used node over here i pushed
this by mistake but i yesterday's docker file was from node latest workdir slash app if you remember
it wasn't even all of this this i probably changed this in a commit but if you remember from yesterday
the docker file looked something like this this was what the docker file looked like let me also
replace it in the code base so you guys get the same thing on your cloning the repository
## [07:00]
so this is the docker file that we had written yesterday now we'll try to understand how layers
work over here when you've written code like this how you're creating one layer over the other
if you look at it practically these are the lines of code that are present in the docker file
and as i said anytime there is a from or a workdir or a copy or a run command a new layer is created
on top of the existing layer which means if i've written from node on the top the first internal
layer is created then this adds another layer on top so on and so forth when you build the image
## [07:30]
when you create the image given this docker file you will in fact see layer 1 out of 6 is made
layer 2 out of 6 adds a working directory layer 3 out of 6 copies over the code so on and so forth
so docker will actually give you this in the logs okay layer 1 created layer 2 created so on and so forth
and notice it says cached over here this is where the power of layers come into the picture okay if
you run this build command twice or thrice you will see all of these steps or some of these steps will
be cached why is this good because if you look at the first step what is it doing it's getting the
node 20 image from docker hub and this can take a really long time this can take some people yesterday
## [08:00]
was taking like two minutes so if you have this already on your machine it's a good idea to just reuse
this layer rather than refetching it from docker hub which is why caching is the biggest reason why
you want to know about layers or you know want to care about layers and write your docker file a
certain way so that you're able to use the benefits of layers what is the benefit caching let's try to
run this specific docker file locally so try to clone this repository with the updated docker file
bring it to your machine and try to run docker build with me if you don't want to it's fine as
well it's a simple command either way doesn't matter we'll just do it very quickly so if you want
## [08:30]
clone the repository i'll paste it in chat it's also present in the slides so feel free to get it from
the 16th slide right over here and clone it locally open it in visual studio code i'm going
to give you guys two minutes hopefully that's enough to just open it in visual studio code
## [09:00]
one and a half more minutes you don't have to run any command you don't even need to have node.js on
your machine i'm sure you do by now but you don't need to because we're using docker to start this
project locally so you don't even need node.js for what we're doing next
why steps two three four aren't in cache we'll get to that very soon i'm looking at q and a for
like the next one minute will the containers have separate os no so depends on what base image you're
using from if you're using ubuntu your container will have a ubuntu file system network kernel not
kernel uh but you know operating system and if you use a different base image you'll have something else
## [09:30]
let's see difference between docker and docker compose we'll get towards the end of the class
github link um paste it in chat one more time oh that's not it um one moment and then we'll start this
paste it in chat um 13 slides can you go over exec we did go over it yesterday so it's in yesterday's
class um towards the end uh and let's not make flow right now um yeah how are how layers are different
images are related uh so yeah as i said if the base image is the same then this layer can be reused
## [10:00]
across two different docker files we'll see that very soon if you've seen the youtube tutorial on
docker by me you should be fine you don't need to attend this class all right let's get back into it
now try to build this image it already has a docker file it looks like a straightforward docker
files um it has some codebase we don't need to explore try building the project um back end
so this is the command that i'm running in the week 15 live 2 folder where the docker file is present
to build the image what is building image this is me creating an image for my code base just how
## [10:30]
someone has written a mongo image for the mongodb code base someone has written a postgres image for
the postgres database i'm creating one for my own backend which is you know a simple backend application
i'm converting i'm creating an image from it what is an image we discussed yesterday but it's this
code base the file system node.js library all the things that you need to start an application like
this if i run this you will see it says one by six getting this it's not cached it's actually still
cached it doesn't say cached over here but it is still cached i'll share later by um and then it says
## [11:00]
the second layer is also cached for me because i was doing the same thing a while back and third fourth
fifth and sixth are not cached for me how is how is the first one cached it doesn't say cached over here
one it came as you can see it happened very quickly this step on my machine which is why node was cached and
secondly if a layer is cached then everything built before it is also cached if a layer ever becomes
uncached and everything after it also becomes uncached this is a weird reason i tried to google before
the class why i don't see cached over here but this is also cached and this is also cached given the
second layer is cached you can almost confirm slash you know uh claim anything before it is also cached
because if this wasn't cached then everything after it cannot be cached layers cannot be cached if
## [11:30]
there's one uncached layer everything else after it will be uncached cool so you might have run this
you might see something else by the way you might see this is cached this is not cached you might see none of them
are cached it doesn't matter first time you might see some random output but try the same command the
second time try to rebuild the image another time and this time you'll see two is cached three is cached
four is cached five is cached six is cached one is also cached you don't see written over here but
everything from here to here is cached run it three four times and you will notice it's happening very
quickly because it's like bro i made this before also i made this before also nothing has changed in
these steps so i'm just going to reuse the layer that i had created before that is what is happening
## [12:00]
as you run this command again and again do you understand this do you understand how caching is
working right now 85 percent um let's discuss this a little bit more and then we'll take a breather
around 7 40 maybe until then let's just focus on layers um for the people who are lagging up it's 85
by the way for people curious um people who don't understand if the problem is you're lagging behind
it's fine try to understand this and if you did not go to yesterday session if you did not go through
## [12:30]
yesterday session then it's supposed to be alright well take questions at 7 40 okay cool um so for
everyone else if this is working for you now change something go to source slash index.ts and then
maybe add a few extra lines over here add a few extra lines to index.ts and then try to rerun
the docker build what do you think should happen do you think anything changed here no nothing changed
do you think anything changed here no nothing changed did anything change here yes you changed index.ts
which means the code that is being copied has changed which means this layer should change
or you know can no longer be cached you cannot use the existing layer because the file itself
## [13:00]
changed right if you use the cache layer it will still not have my changes so if you change a file
you will notice this layer becomes uncached and every layer after it also becomes uncached so if i run
this again you will see 2 by 6 is cached but 3 is no longer cached and 4 is now taking some
time and 5 is taking some time and 6 is taking some time it became a little slower then you know if i run
this again now then everything will be cached but this time only second was cached third one was
nothing was cached because this specific step changed if i rerun this another time then everything
will be cached i haven't changed index.ts again so as you can see everything is cached if i again change
## [13:30]
index.ts let's say i remove these lines then it will again be like okay i cannot reuse the change oh this
is exactly cached because the file is exactly the same but let me make it a little different
and now if you look at it one is cached two is cached and three onwards is not cached
so that's what layers are and that's what caching lets you do let's try to look at the slides a bit
and understand a little better and then in the next few slides we'll understand why this is
important but for now every line over here not the exposed line not the cmd line but everything else
the run the copy the work there the from creates a new layer and if you look at the logs you'll it'll
## [14:00]
basically tell you what is cached and what is not cached it'll also tell you as layers are being
created and what command led to a new layer generation observations are the base image creates the
first layer anytime you run any of these commands that creates a new layer and layers can be used
across docker builds remember i said if i if i take this docker file and put it you know in a separate
place let's say i take just i take everything here and put it in a random folder and then rerun docker build
i would hope okay this cache is showing why is it showing an error in the second step
## [14:30]
i'm running it in a privileged folder let me go to limited random folder
root test and then v docker file and then copy everything from here to here
and then run docker build over here and you will notice it says second layer is still cached even
though i'm running it in a completely separate folder here i was running it in this folder right
here here i'm running it in a new folder which doesn't even have my node.js code it has some
## [15:00]
other let's say golang code but still the first two steps it has to cache from a different place
from a different place so you're able to share layers across images this is a different image i
was creating for my node.js application let's say this is a different image for a golang application
but the first two steps are the same which is why the first two layers can be cached across images
again it doesn't say cached over here but if this is cached the thing before it was also cached
if someone can figure out why that is it but yeah this is cached and everything before it is cached and
we're able to share layers across images do you understand this are we good to go let me do a poll
after the next slide the question now is why are we learning about caching and you know
## [15:30]
layers is it even important why can't i just build and run why do i care okay what is coming in these
logs over here and what do layers mean i can just take it as a black box right you're almost right
you don't worry about this ever but there are some small practices you need to know of which is why
we're learning this um for most cases you don't have to understand what them they are but for one
very specific use case you need to understand them let's discuss that use case it says why let's if you
change your docker file layers can get reused between based on where the change was made as i showed you
if i change the docker file here then everything else afterwards became uncached but the first two
layers are still cached so if you have a use case where you're building a website a next application
## [16:00]
a react application you probably want these number of green things to be really high as you are
rebuilding projects you want as many things as they can get cached you want them to be cached now you
want the least amount of things to be uncached so that's something you optimize for whenever you write
your docker file you write it in a way such that the across rebuilds the number of cached layers is much
higher for example if you are doing local development you won't change this version again and
again okay let me make this 20 and now let me make this 21 and then now let me make this 19 again
every time you do this you get a fresh node.js distribution from docker hub you don't want that
## [16:30]
you don't keep changing this working directory although for kicks i will change this to something
else if you change this then everything else after gets uncached your build time increases you want to
decrease the build time you want to buy the number of green layers should be high number of red
things should be lesser i want as many things cached as possible but when you saw in case one when you
change the source code only the first two layers were cached everything else was uncached let me try that one more time
if i open visual studio code and let's say run this once i see some caching uncaching doesn't matter let me
run this twice without any changes and all the layers are cached now let me change the source code a bit
## [17:00]
let me add a bunch of spaces in index.ts and now when i run this what happens layer one and layer two are
green but everything after layer three four five and six are uncached if i open this full screen one is
cached two is cached three to six are uncached can we change the code a bit can we change the docker
file a bit to optimize this the answer is yes let's understand how case two let's say i ask you to
change the package.json let's say i say okay we are now going to use mongoose as well so please do an
## [17:30]
npm install mongoose and what will this do this will change the package.json file which again means
okay these two can be changed these two can be cached but package.json changed which means this
step changed which means everything afterwards needs to be uncached so pretty much the problem
remains the same if you change package.json then this changes sorry this doesn't change this doesn't
change everything else changes afterwards how did you change package.json usually whenever you
install a new dependency let's say mongoose let's say in the future you might add json web tokens you
might we already have prisma but let's say you know you add course you add there are 100 libraries
## [18:00]
that you might want to use in your project right anytime you run this command package.json changes and
it gets that new dependency for example it now has mongoose which means this step change it's now
copying over a fresh package.json which is why everything gets uncached but here is a thought
experiment how often in a project do you think dependencies change if you are a developer how
many changes in a day do you think you make in index.es or your core logic and how many times in a day
let's say you change package.json and the answer is you don't change package.json as often you don't
add dependencies to your project every day most of the days package.json remains the same once in a blue
## [18:30]
moon when you have a new dependency when you add let's say a script over here is then package.json might
change but most of the time you're writing code over here how often does the npm install layer need to
change if you look at it npm install is something we are running at this point if package.json doesn't
change very often and npm install only relies on package.json i repeat npm install doesn't really
care about what you've written here right npm install does what it goes through all these dependencies
and starts to bring it to your image or if i run it here it will start to bring these to my machine
## [19:00]
if package.json doesn't change 20 times a day should you rerun npm install 20 times a day probably not
but does that happen right now yes if your code base changes and you copy over everything
then if package.json doesn't change even in that case you are re-running npm install wouldn't it be
nice okay npm install only runs when package.json changes if anything else changes if index.ts changes
then we can somehow skip this step that would be nice wouldn't it be nice if you could cache the npm install
step considering dependencies don't change as often so usually this is how you will see a docker
file it will not copy everything in one step it will copy things incrementally look at this new
## [19:30]
docker file base image is the same working directory is the same but it first copies package star which
means package.json package-lock.json any file that starts with package it copies over to the image
everything in the prisma folder it copies over to the image then it runs npm install then it runs npx
prisma generate this depends on everything present here this depends on everything present here the rest of
the source code doesn't affect this and this so why not push these copies first and
anytime now package.json changes then npm install will rerun but if package.json doesn't change and your
## [20:00]
prisma file doesn't change then all of this from here to here remains cached which means only new
source code gets copied and i'm missing an npm run build here you should have an npm run build here
expose and node index.js only these things done all of this from here to here remains cached as long as
package.json hasn't changed prisma files haven't changed and these two don't change very often
what changes very often here everything else index.ts your actual logic changes this does not change
so if you copy over the new docker file which is slightly incorrect it should have a build step in
there it should have a npm run npm run build over here this is the right docker file so after you
## [20:30]
copy it make sure you have this run command over here in case you want to try it locally i'm going
to give you guys 20 seconds and then let's try to you know build the image again and see if it's any
better generally you will notice all projects you know have this separately and then copy everything
at the end all the files which you know in case of a rust project all the dependencies are in a cargo.toml file
so in the rust project you will see copy cargo.toml.first then you will see you know build command cargo
build and then eventually you know here you will see everything else or you know cargo install you get
## [21:00]
the idea now let's try to rebuild the image
so the first time let it do whatever it does does not matter now as you can see it has eight layers
because i've added more layers that means if there are more layers it means more effort not really
right it's still doing the same things it's just copying them first and then running these commands
and copying the rest later just because you have more layers doesn't mean you added more computation
to your image it still you know requires the same level of computation it's a little bit more because
## [21:30]
you're first copying and then copying it again but not substantially high the number of layers
is not the time it takes for a docker image to build is not linearly proportional to number of
layers it's not like if you double the number of layers the time will also double all right now let me run it again
and you will see everything is cached from one to eight now if you change index.ts and save it
what do you think will be uncached everything will remain cached until this point more specifically
this is a very expensive step npm install brings all the dependencies on your image so this you want
## [22:00]
to optimize what you want to optimize for this to be very cached which is what we're doing here we're
making sure okay unless package.json changes let's make sure this image remains this uh step remains
cached and that's exactly what is happening because if i change index.ts if i rebuild the image
you will notice everything until the sixth point remained cached only copy.npmunbuild became
uncached so this is how you defer the source code to the variant the thing that changes the most
which is you know index.ts your db.ts has more files you have that you want to do at the variant that you
want to do just before the final build just before you convert typescript to javascript everything else
## [22:30]
you want to do first every other expensive operation which is npm install npx is not as expensive but
still a good thing to push up the chain the npm install is very expensive and by expensive i mean it takes a long time
so you don't want kbhi i changed my index.ts and i'm re-running npm install which is why you optimize
your docker file to make sure kbhi all of these layers will remain cached these layers will be
uncached but that's fine this is a simple copy over the source code this is a simple npm run build
and this is the final command this expensive step now is cached until i add a dependency if i change
package.json let's say you know remove mongoose from here then of course this will get uncached but
## [23:00]
you don't change your docker file your package.json very often which is why should be fine let's see if
you understand layers now poll or more specifically you know why you need to understand layers which
is you know this is the answer right here surprising random fact which is i did not know what layers
were and the first time i read a docker file in the backpack would be i did not have layers and then
someone actually came and fixed that pr i don't have that pr right now it's a very old pr and the whole
repository is new right now but this is something that someone fixed and that was the first time i
came to this is a concept and you know you push package.json files above and everything else below all right
## [23:30]
seems like 90 understand what is uh layers see if there's anything else before we move to
volumes networks no there isn't so 90 understand i'm assuming means we're good to go um
are we good to go shall i proceed to networks and layers yes or no if the answer is no then i'll take
doubts but shall i proceed no okay 80 so i'll take some notes um so let's do a 10 minute break here
um so 7:50 is when we'll meet back if you want to drop off if it's going a little too slow feel free to drop off
um and you know there's only networks and layers that's one thing that's left and then there's docker
compose that's the other thing that's left so three things are left volumes networks and docker compose
## [24:00]
you can come back to the offline video it's not too difficult it's been structured pretty well i think
you'll be fine i'm looking at q a now for the next 10 minutes and then we'll start at 7:50
oh a lot of people are saying voice gone i'm assuming that's not the case i'm looking at you guys quick
recap all right more descriptive slides all righty let's do some description over here um
you on your mac terminal terminal number one did a docker build where there was a docker file
which looked like this from node 20 and then a bunch of other steps afterwards doesn't matter what
## [24:30]
those steps are this is one docker file that looks something like this and you did in one terminal
docker build then in another terminal you did a docker build of course build has a bunch of other things
after that dash t dot asd let's say and dash t dot asd you have two terminals which are using which
are in different folders so these this folder this terminal is a different folder this terminal is in
a different folder we're running docker build over here and it is using this docker file when you're
running docker over here this is using this docker file the contents are different for both the
## [25:00]
docker files only the first line is the same both of them are using node 20. what do you want when
you want to run the docker build runs what will this do this will go to docker hub the first time
you're running it it does not have the node 20 image so it will go to docker hub and fetch that
node 20 image on your machine it will store that image somewhere this we showed in the slide yesterday
as well okay you usually store this image whenever you bring it from docker hub you can check that
that image exists if you go if you type docker images if i type docker images you will see the
mongo image here you'll see alpine i should see node over here as well i could be wrong maybe not
## [25:30]
maybe one of these is node i don't know probably i could be wrong someone i think i could be wrong okay
this is the node base image i could be wrong so don't quote me on that um but this is the idea
okay you get it here once now if i go to the other terminal and run docker build again should i
go to docker hub one more time no right that is already present on my machine so i want to get a
cached image over here so that i can proceed to 0.2.3.4.5 now let's say your second line is also the
same your second line is workdir/app here also it is workdir/app after this the logic is different
but first two lines are same so wouldn't it be nice okay you know whatever image is generated after these two
## [26:00]
when i run it here whatever image was generated just after the first two steps
somehow gets cached so that this other guy can also use the same image after the first two steps
that's what layers let you do what layer says there will be a lot of reuse one folder you might have
a docker file that looks very similar to the docker file another one so i make every line a new layer
anytime a line is written create a layer number one and then when the second line runs then create a layer
on top of it what does on top of it mean it means if i given this base image change the working
## [26:30]
directory and then if there's a third line more layers get added what is the benefit of this
the benefit is if layer one plus two if this thing is used in 10 different docker files
all those docker files can get the cached image from here that is why each and every step is broken
down to layers because you know there might be a third docker file
where the first the second and the third step are the same as the first second and third step over here
so then the third image which has you know the three layers will now be shared between
## [27:00]
this guy and this guy that is why layers are sort of um a good concept a useful concept it doesn't
really matter across projects across docker files not much i mean it doesn't matter if you have 20 node
projects locally you don't want to pull this image again and again but the reason they are more
beneficial or the reason you need to understand them today is because whenever you're creating a docker file
you need to create it like this you need to have this pattern of first copying over packages running all the package specific
commands and then copying over the rest of the code if you go to the code of app.100x apps.com and you
look at the root docker file you will see here also first all the package files are copied then the
## [27:30]
prisma folder was copied then npm install was run and then npm install has a post install command that
runs prisma generate and then you copy over the rest of the code any code base if you look at most good
code bases unless you know they're written by newbie developers like i wrote it they will first have
the package copies then they'll have npm install then they'll copy the rest of the code and then you know
the rest of things will be present afterwards that's a high level of layers if you want a mental
model this is the best mental model i don't know maybe in my head maybe not in your head maybe a
better model is you know this what remains cached and what doesn't and the answer is you know
whenever a step changes or what happened in a step changes everything else afterwards becomes uncached
## [28:00]
because you know that image changed so you can no longer use the extra things that you added for
the existing image you need to basically change everything afterwards so you optimize for more number
of green layers across builds and the best way you can do it do that is is this um why is this best
what exactly are you doing here um what i'm doing is okay the thing that changes very often which is
index.ts file whatever causes the code the layer to get uncached i'm putting to the end of the file
i'm trying to push this copy command as low as possible so that whenever the source code changes which
## [28:30]
is the thing that happens very often only these layers get affected the layers above or more specifically
this npm install doesn't change if index.ts has changed this npm install only changes when the
package.json changes you can also optimize this further by you know doing this maybe
first copy over package.json then run npm install and then copy over prisma then run this so that
if there is a change in the prisma folder that doesn't affect the npm install you can optimize
this further but at the very least you need to make sure first copy the package.json files
then run npm install then copy the rest of the things
now how are we doing how is the um recap i guess looking at q and a until then 31 minutes and then
## [29:00]
we begin oh wow 95 24 going down slowly but cool 24 is great um so the task is to make docker
image in layers i was confused what exactly are layers but i guess we can just call them steps you
can call them steps layers are steps step one step two step three um yes that's what they name them
uh okay more questions as we copy package.json twice here once in copy don't they clash no they don't
clash um you can also skip if you want really you can skip package.json you can do something like
this if i copy source folder copy prisma folder whatever i guess this is good enough right
## [29:30]
so it doesn't matter though if you override it that's the same file that's getting copied over
again right when we change anything in the source file do we have to build the image again
well if you're using docker to run the project locally then yes unless the whoever has written
the docker file has written it in a way get hot reloads you can write it in a way that get hot reloads
what you can do is create a volume to the main source code what is volume we'll get to eventually
but you can create a volume to the source code folder so that anytime something changes here
the docker image file system also changes and if the final command here is you know something like
npm run dev then the docker images itself hot reloads um so you don't have to you know stop the
## [30:00]
docker image and restart the docker image so we'll get to that if and when we know reach this docker
file over here because this docker file sorry not this one the yeah this one should ideally hot reload
i'm not sure if it does i think it does so actually it might not but either way um if it does not
we will try to convert it into a docker file that does hot reload but here we'll get there
when you copy over src you're copying over tsconfig as well which will fail the bit
why why would copy copy over tsconfig would fail the build why does npm run build what does npm run
## [30:30]
build mean npm run anything npm run start means if i package.json may inside scripts what does start
say and similarly npm run build what do you think it means it means in the package.json what does this
build script do which in this case converts the types of code into javascript code voice problem
a lot of people are saying so let me quickly do a poll and i think it's just a problem for you most
probably because are we good the audio is good
94 says it's good hoping that means it's fine um that also means that we will proceed to the next
## [31:00]
slide which is networks and volumes what have we learned until now we'll learn about layers if you
don't understand them it's fine because networks and volumes are slightly destroyed from it these are
sort of important to know um why do i say sort of important because you even if you don't understand
them your life is still okay for a long time all right networks and volumes are concepts that
become important when you have multiple containers running in which you need to persist data across
docker restarts or need to allow dock containers to talk to each other this is a high level mental
model of what a network is and what a volume is but before we understand this let's understand why
## [31:30]
do you need networks and volumes what does it say it says if you need to persist data across docker
restarts then you should need volumes when would i want to retain data across restarts if you are using
a database if you are starting a mongodb database locally like this docker run mongo with maybe a
port mapping if you run this command it will start mongodb for you let's say you start to store some
data in there and then eventually you stop the container then when you restart this you will see
all your data is lost containers are transitory whatever data you put inside them if you kill the
## [32:00]
container that data goes away that was the point of a container right you start a container you can
store data inside you stop the container the data goes away with the container so if you ever want to
persist data in for example an image like this or container like this you need to use volumes what
are volumes how do you create them we'll get to eventually but why do you need volumes if a
container needs to store data across restarts it needs to have a volume attached to it and what is
the network whenever containers need to talk to each other then you need a network in the past we
started mongodb and i did not have to use a network my backend application was able to talk to
the database yes a backend application running natively on your mac can talk to this database
## [32:30]
but if you start one container that has the backend running and another container that has the
mongodb running this cannot directly talk to this guy we'll see this more practically eventually but
if you need containers to talk to each other they need to be the part of a same network and if you
need data to be persisted across reloads you need something called as a volume let's understand them
one by one more practically let's understand volumes first if you restart a mongodb container you will
notice that your data goes up let's practically try this um let's start a mongodb container locally
the command is as simple as this so try to run a mongodb container locally i'm going to do the same
## [33:00]
docker run dash p port mapping and then mongo as the image that you're running if you run this code
mongodb is running on your machine right you can start a node.js process that is able to talk to it
you can go to mongodb compass and try to connect to this database so do these two things please
try to open mongodb compass and connect to your database so mongodb colon slash localhost
colon 27017 put this mongodb url here and try to connect to it from mongodb compass if you already
## [33:30]
have it if you don't have it just look at the screen it's fine you don't need to do this experiment
um and then in the terminal make sure you have started mongodb i'm going to give you guys 30
seconds and then i'll proceed if you want to try long feel free to in the terminal run this command
docker run dash t port mapping which is 2717 colon 2717 mongo and then in this goi if you have it
already if you don't have it ignore have it try to connect to this database that you've started locally
20 more seconds and then we'll proceed 10 more seconds
## [34:00]
all right now add some data inside populate your database with some random data from you know this
gui you don't have to create a node.js application just add a new database by clicking this plus button
and give it a random database name and whatever database and collection that you've created
add some random data inside it doesn't matter what it is i'm just going to put some default values
and now you're good you have a database you were able to put some data inside
what if your container goes down for whatever reason it crashed you stopped it manually by mistake
## [34:30]
you pressed command c over here and your database crashed your database went down
what do you think happens when i restart the database do you think this data stays over there
or this data gets lost the answer is the data gets lost how can you confirm it close mongodb compass
and try to reconnect to it
and you will notice the dummy data that you added sort of went away
mongodb compass is extremely slow as an application has a very big like boot up time
## [35:00]
so what did i do started a mongodb container put some data inside it stopped the container and then
restarted the container and now if i connect to it
you will notice the data got lost the databases that i added they no longer exist why because all
container data is transitory whatever data was stored there got lost when you stopped the docker
container this is why whenever you're starting a docker container sorry a mongodb container
or generally a database it's a good idea to attach a volume to it because this thing persists even if
this guy crashes even if this guy crashes you manually stop it if you restart it and attach the same volume to
## [35:30]
this container that data can sort of be pulled from here this is why volumes become important for use
cases like this what did we do started mongodb locally opened mongodb compass and added some
data to it killed the container and then restarted the container and we tried to explore the database
in compass and saw that the data did not persist now let's do what this diagram shows you let's
first create a volume this green thingy then when we are starting the container we will attach this
container to this volume and then we will start the container then we'll see what happens as we
## [36:00]
destroy this container restart this container does the data persist or not
so now the first thing you have to do is create this green thing create a volume which is a docker
construct that's how you can create images that's how you can create containers you can also create
volumes in docker which is what we're doing here by running docker volume create and give your volume
a name so run this command first
and it'll say basically just create it if you get back this volume database if you get some error
you might have used this specific name in the past um so try to change the name but docker volume create
## [36:30]
whatever name you want to give it doesn't matter we'll create a volume will create this green thing
if you run docker volume
Thank you.
## [37:00]
It will show you all the volumes that you have, and this is the one that I just created locally.
## [37:30]
Now, when you are starting the container, you have to add something extra over there.
Docker run, port mapping, and Mongo you already had.
## [38:00]
This is the extra thing you need to add.
You need to say, create a volume mount on volume database, this specific volume, which is mounted to slash data slash DB.
The first important thing to know is, what is this slash data slash DB?
Where does this come from?
I get dash V volume, so okay, means that this volume database is what needs to be mounted.
But what is slash data slash DB?
This is the folder where MongoDB actually stores your data.
If you go to MongoDB Compass and you add some data in there, it eventually gets persisted in the file system somewhere.
The place where the data gets persisted is this slash data slash DB folder.
## [38:30]
If I run Docker, Docker and Mongo, and then in another terminal, try to go into that terminal.
Docker, if you remember the exact command from yesterday.
If I try to go into that container and go to slash data slash DB, this is where it's storing all of my data.
So this is the folder I need to be persisted across restarts.
If whenever a container restarts, whenever a container restarts, as long as this folder slash data slash DB is stored somewhere else, is stored somewhere else, I'm good to go.
I don't have to store my complete file system.
## [39:00]
Just this folder, which has, you know, the real MongoDB data, whatever you store in MongoDB is present somewhere in these files.
That folder you need to persist, which is why I say, mount volume database to this thing.
Akira, for Postgres, will it be different?
Yes, for Postgres, the location where they store the data finally might be different.
It also might be stored in three different places.
You might need to mount, you know, three different volumes.
But for Mongo, slash data slash DB is where the data is stored.
That you need to persist to a volume.
So now, if I run this again, the command, after you've created a volume, if you try to run Mongo with a volume attached to the slash data slash DB folder,
## [39:30]
you will notice, basically if you go through the steps of, you know, killing the container and restarting it, you will notice data persists.
So if I open MongoDB Compass, and let's add some random data here.
As you can see, it already has some data over here, because I had already created this specific volume before the class.
But for you, it might not have any databases, or might have just a dummy databases.
But if you add more data here, if you add more databases, and inside the databases, add more data.
For example, I added this KD, KD, KD database.
And let's say I insert some documents inside.
## [40:00]
Now, even if I stop the container, I have stopped the container.
If I now try to connect to MongoDB, it won't let me, because there's nothing running.
MongoDB isn't running on my machine.
So if I open Compress again, it takes a long time.
It takes a really long time.
I can look at QNN, so there we go.
And if I connect, it doesn't let me, because there's nothing running on this port.
## [40:30]
If I start it, and when I'm starting it, attach the same volume again, and connect to it, you'll see the data has persisted.
So that's the benefit of creating a volume.
As you can see, this database is still here.
Whatever data I put inside is still present here, which pretty much tells you, okay, we were able to achieve an architecture like this, okay, irrespective of this pink thing stopping and starting and stopping and starting, the volume is not dependent on it.
The volume is like, bro, I am going to stay here.
You stop as many times as you want, you restart as many times as you want.
Your slash data slash DB folder, I have mounted over here.
So whatever things are being stored over here, I have them in this volume.
## [41:00]
Shut them down, restart, it's fine.
Okay, can a different container connect to this?
Yes.
You can start another container, another MongoDB container, that's connected to the same volume.
And then both of them will be sharing data.
Both of them, you know, will pretty much have the same data, because they are both writing to the same folder or the same volume at the end.
So that's a high level, not a high level, it's a pretty deep actually, into volumes.
Do we understand volumes?
And why they're useful and, you know, specifically useful for a case like this?
So this is what we've done eventually.
The MongoDB container mounts this folder to a volume that we have created, and even if it goes down, as long as you restart it, with this volume mounted to this folder, you'll be fine.
Are we good to go?
Can we proceed to networks next?
## [41:30]
Cool.
89% is great.
Let's do networks really quickly, and then if we have time, we'll do Docker Compose.
If not, we'll cover it in an offline video.
But 89% is great.
Let's understand networks.
They're also, you know, they are useful for a very specific problem.
That's how volumes are useful for a problem.
Networks are also useful for a very specific problem.
In Docker, a network is a powerful feature that allows containers to communicate with each other and with the outside world.
Outside world basically means the Mac machine.
Docker containers can't talk to each other by default.
I repeat, there are two Docker containers.
Let's say one running a Node.js application and one running a MongoDB application.
## [42:00]
Even if this MongoDB application has a port mapping and any request on the Mac machine coming to this URL, even if any request on a Mac machine coming to this URL goes here,
inside the Node.js container, when you try to connect to localhost:27017, localhost for this guy is the same container.
As I said, these are mini machines.
So if inside this container you run localhost, it feels like, "Achha, I'm running some MongoDB here on 2.7.0.1.7," but there's no MongoDB running over here.
MongoDB is running in a separate container of the host machine.
So if you want these guys to communicate, it's not as easy as running localhost:27017 here.
## [42:30]
Until now, we were starting MongoDB in a container, but we were running Node.js here, node.index.js here.
We were running our Node.js application on the Mac machine.
That is fine.
If you run the Node.js application here, then you can visit localhost:27017 and reach this container, but if you're running your Node.js application in a separate container,
if you write localhost over here, it tries to find something running on 2.7.0.1.7 on that container, which nothing is running over there.
For this use case, you need to connect to both of them, or you need to make sure they're part of the same network.
You're able to talk to each other.
That is why networks are useful.
Localhost on a Docker container means its own network, and not the network of the host machine.
## [43:00]
Localhost over here doesn't mean Mac localhost.
It means my localhost, as in, it'll try to find something running on 2.7.0.1.7 on this container.
How to make containers talk to each other?
You need to create a network, very similar to how we created a volume.
In the last slide, we created this green thing.
Now we need to create this blue thing and, you know, tell each of them, you know, you're part of this network.
Then it's pretty straightforward what we do.
So step one, I have another repository, which has some MongoDB code in it.
So if you open source/index.ts, you will notice it imports, you know, a db.ts file.
If you look at the db.ts file, it has a bunch of MongoDB code inside.
## [43:30]
So let's try to clone this repository locally.
Let's understand, basically what we need to understand is this.
How does this URL change?
Do we write localhost over here or something else, you know, creating a use case like this.
So clone the repository.
You don't have to understand the application logic.
Even though it's fairly straightforward.
It has like two endpoints, one post endpoint to create a user, one get endpoint to get all
the users that exist in the database.
No authentication, nothing like that.
Very simple MongoDB express application.
Let's try to clone it locally and then try to containerize it and make it run with networks.
So let me paste a link.
## [44:00]
Well, you can find it here.
But let me also paste it in chat.
I'm going to give you guys 30 seconds to clone it.
I'm hoping it's easy enough.
So the localhost for my machine and image will be, will same be ever.
## [44:30]
No.
Your machine's localhost is your machine's localhost.
As in, if you go to localhost to run 3000 on your machine, you are visiting your Mac machines,
that specific port.
If you run it inside a container, you're trying to hit this mini machine inside.
So the difference.
So volumes are used for, you're in production, but they are used for testing.
You will use them in production 100% if you ever dockerize your databases, but no one does
that.
No one creates a database inside Docker.
What tech stack do you use on daily basis?
These days it's just node.
Yeah.
All right.
I think we're at 30 seconds.
So if you guys were able to clone the repository, let's look at the Docker file really quickly.
## [45:00]
Looks pretty straightforward.
From node 20.
This is the working directory.
Copy over the package files.
Run npm install.
Copy over the rest of the files.
Run npm build.
Expose 3000.
Run node index.
Where is the Prisma line?
There is no Prisma in this project.
It's a MongoDB project.
So it only has MongoDB.
And Mongo is at the library.
We are not using Prisma in this one.
Let's try to build this.
Docker build.
Before we build this.
Before we build this.
Go to db.ts.
What do you think the URL should be here?
Until now that used to be this.
Localhost:27017/database.
This was the MongoDB URL we have used until now.
## [45:30]
Whenever we were trying to connect to MongoDB.
So let's keep it that.
Let's keep this localhost and see if it works.
What are we doing?
We're doing this.
We're going to start a MongoDB container.
We're going to start a Node.js container.
And as you can see the MongoDB URL.
I'm saying needs to be localhost:27017.
Just like we did until now.
But until now what is the difference?
Until now we were running it directly on the Mac machine.
Now we will run it inside a Node.js container.
And see if this is able to connect to this MongoDB instance.
How will we know if it is connected?
As you can see we have logs over here.
So if it is able to connect.
MongoDB connected will get logged.
If it is not able to connect.
Then this error will get logged.
## [46:00]
So after you have replaced this with localhost.
Try to build this Docker image locally.
Docker build dash t.
Mongo app dot.
Or whatever you want to call it.
After you clone the repository.
Number one.
Change this to localhost.
In db.ts.
Number two.
Build your Docker image.
Didn't take a long time for me.
Might take a long time for you.
Mostly not.
Because we are using the same.
20 minutes and it is cached.
But I will wait for 30 more seconds before I proceed.
Build this image.
Don't run it yet.
Just build the image.
This is what we eventually have to do.
So we have to.
We have to run two Docker run commands.
But we haven't done any of that yet.
We have just created this image.
Nothing else.
20 more seconds.
## [46:30]
And then we will proceed.
Right.
If you have built the image.
What is the next step?
Number one.
Start Mongo locally.
I repeat.
First start Mongo locally.
Okay.
First start Mongo locally.
Right.
If you have built the image.
What's the next step?
Number one.
Start Mongo locally.
I repeat.
First start Mongo locally.
Okay.
First start Mongo locally.
If you have built the image.
What's the next step?
Number one.
Start Mongo locally.
I repeat.
First start Mongo locally.
Right.
If you have built the image.
What's the next step?
Number one.
Start Mongo locally.
I repeat.
## [47:00]
First start Mongo locally.
Then start this application.
So in one terminal.
In one terminal run docker run dash p 27017:27017.
Mongo.
In another terminal.
Run docker run mongo_app.
So first run this.
Make sure MongoDB is running locally for you.
What did this command do?
This command started the first pink container.
This first pink container.
Where this port mapping has been created.
What is this command going to do?
It will start the second pink container.
It's going to run the MongoDB application.
## [47:30]
I see the first log.
It says server running at this URL.
Which comes from app.ts over here.
Whatever.
Index.ts.
I do see this log.
I don't yet see a log from MongoDB.
It neither says MongoDB connected.
Nor it says MongoDB connection error.
Which means it's trying to connect.
But hasn't yet reached a timeout.
Let's wait for a few more seconds.
And now it says MongoDB connection error.
Cannot connect to localhost:27017.
So even though you started a Node.js container.
That is trying to connect to localhost:27017.
## [48:00]
It's trying to connect to this port on the same container.
MongoDB is running on a different container.
We need to somehow make them talk to each other.
That's not happening right now.
This guy cannot talk to this guy.
If you run the application natively.
I repeat.
If you don't run it like this.
If you don't run it in a Docker container.
And it's very hard for me to exit these usually.
I don't know if that's the case for you as well.
But let me quickly try to exit everything.
Docker kill.
Docker kill.
So what I was saying was.
If I run it directly over here right.
If I run.
NPM install.
## [48:30]
Followed by ts3-v.
Followed by node dist/index.js.
Then you will see it is able to connect to my MongoDB server.
Because this is running directly on a Mac machine.
If I run it inside a container.
It doesn't work.
I'll go to go.
Do you understand this?
Can we proceed to how network solves this problem?
Do you understand the problem?
Oh, we don't.
It's taking time.
Is that the problem?
Let's see.
So many questions.
We'll take a pause here.
No rush.
We have time.
Q&A is open.
Anything specific.
Is it just taking time?
In windows taking time.
## [49:00]
Anything else?
Can you tell where Docker is exactly in dev and prod?
It's used in prod if you're using Kubernetes.
Or you know.
Some container orchestration engine to deploy your application.
A lot of times you do not use Kubernetes.
You still use Docker to deploy your application.
Dev may use it for you.
Development.
You'll understand it better when we reach Docker Compose.
But it makes it very easy to start projects locally.
Where did the volume get stored locally?
It's on your machine, right?
It's a specific construct on your machine.
Now technically where it's stored is a good question.
I don't know the answer to.
But it's somewhere stored on your machine only.
Can you tell us the Docker or cancel that?
Repeat, repeat.
Recap network again.
Okay.
Let me quickly recap network before we proceed.
## [49:30]
You have a complex application.
I repeat.
This is your Mac machine.
And you have a complex application.
It uses MongoDB as a database.
It uses Postgres as another database.
It uses Kafka also.
It has multiple, you know, let's say services.
Let's say it just uses these two for now.
Postgres and MongoDB.
And what did you do?
You said, "Harkirath taught me that you can start Postgres locally
and MongoDB locally using something called Docker."
So you started to use Docker to start these two services.
This is exactly what we did in this actionable Docker track.
## [50:00]
I just showed you how to start Postgres locally,
how to start MongoDB locally.
So your life was pretty good.
So your life was pretty good.
You had this actionable.
You went through this.
And you understood that here like MongoDB and Postgres
can be started inside Docker containers.
Now here in your normal terminal,
you run node index.js for an application
that uses both MongoDB.
It tries to connect to Mongo colon localhost colon 27017.
And it tries to connect to postgres colon localhost colon 5432.
## [50:30]
Of course, there are credentials here.
High level, this is the URL to both of the things.
And you saw it worked.
This was able to connect to this guy.
This was able to connect to this guy.
As long as you had added a port mapping over here.
As long as you had exposed the ports,
your life was good.
Your node.js application running natively
was able to connect to these guys.
But then when you made this node.js application also containerized,
when you converted this from running on your Mac machine
to running inside a container.
Okay.
## [51:00]
And
into a container,
is when you saw these no longer work.
This container is no longer able to connect to MongoDB and Postgres.
Even though everything is the same.
But rather than running this node index.js in a terminal,
you start to run it inside a container.
And the reason for that is,
containers by default can't talk to each other.
They can't even talk to their host machine.
## [51:30]
They can talk to themselves.
They're like, I'm a mini machine.
I don't even know I have a host machine.
I can talk to myself.
But they cannot talk to other containers.
Unless you attach them to the same network.
Unless you say that you three are part of the same network.
So you three are allowed to talk to each other.
You don't even need port mappings.
When you connect them to the same network.
If you connect them to the same network.
If when you're starting them.
You say that you are all part of the same Hakeerat network.
Let's say.
Then they can directly talk to each other.
They don't even need a port mapping when you're starting it.
That is what we're trying to emulate.
The first part, what did we do?
We started MongoDB.
And we started a node.js application.
And we saw that this guy is not able to connect to this guy.
## [52:00]
If you look at the logs.
If you remember the logs.
It said cannot connect to MongoDB.
This thing got locked.
Now we're trying to fix that.
Now we're trying to connect them.
Through a network.
And see.
This container can talk to this container.
Now do we understand.
I raised my own hand.
Do we understand the need of a network?
Specifically in a use case like this.
Where containers need to talk to each other.
A lot of times containers don't need to talk to each other.
In which case you don't have to worry about networks.
But in a specific case they do.
## [52:30]
Alright.
Great.
So now let's do this thing.
Let's introduce a network.
Which is just a bunch of very simple commands.
Let's introduce this thing.
And try to connect the database and the backend application.
So step one.
We've already built the application.
Step two.
Create a network.
Just how we had created a volume.
You can create a network.
Network is another construct in Docker.
So you can create that yellow thingy.
This is the command to do it.
Docker network create.
And the name of your network that you're trying to create.
If it does work correctly for you.
You should be able to see your.
## [53:00]
My custom network.
Over here.
And as you can see it says bridge.
Because there are various types of networks.
The most popular one.
Is this bridge network that you use.
And you try to connect multiple containers.
So Docker network create my custom network.
What will this do?
This will create this yellow thingy.
Now we just need to make sure.
When this guy starts.
We attach it to this network.
And when this guy starts.
We attach it to the same network.
So first.
Let's start.
MongoDB.
Let's not start the backend process first.
Let's not start the backend process.
Let's start MongoDB first.
What does it say?
It says.
## [53:30]
Docker run.
In detached mode.
With this volume mount.
You can skip this if you want.
Because we're just discussing networks.
But ideally.
You want the data to be persisted also.
So there's a volume mount as well.
We are giving a name.
To this container this time.
We'll see why that is.
But.
You should give a name.
To your container.
I'm going to name it.
Something else.
Because I already have a container.
With this name.
I'm going to name it.
Mongo Harkirath class.
You can name it.
Whatever you want.
And then network.
If I please attach yourself.
To this specific network.
Port mapping and Mongo.
This network name.
Needs to be the same as.
The name of the volume.
That you had created.
## [54:00]
What am I doing?
I'm starting Mongo.
In the background.
In detached mode.
With a volume mount.
And a name.
This name is super important.
So make sure you remember.
Whatever name you are giving to it.
And then just telling it.
Bro.
Please attach yourself.
To this network.
Started Mongo.
I have attached it to.
This yellow thingy.
And I have.
Also given this a name.
For my case.
It's called.
Mongo Harkirath class.
Your case.
It could be called something else.
This name is super important.
We'll see later on why.
Given you have the MongoDB container running.
Given.
And attached to a volume.
We now need to.
## [54:30]
Start the node.js container.
We need to start the node.js container.
For that.
Go to visual studio code.
But before you start it.
You need to change this MongoDB URL.
As I said.
Localhost means my own network.
We need it to connect to MongoDB.
And hence.
We need to replace localhost.
With whatever was the name of your container.
What was the name of my container?
It was called.
Mongo Harkirath class.
So localhost.
Can be replaced with.
Mongo Harkirath class.
Look here.
This looks very weird.
How does this name.
Come in a URL.
What is localhost.
## [55:00]
When you put it here.
It's just you know.
A URL that points to a DNS.
And similarly.
This Mongo Harkirath class.
Now resolves to the.
MongoDB URL.
Inside this container.
This is how.
Whatever name you give it over here.
You can put over here.
Because this name.
Eventually resolves to some IP.
Which is the IP.
Of the MongoDB container.
That is why you can put you know.
A random name over here.
This name has some meaning.
Inside that.
Express container.
That is starting.
Which is why you can you know.
Put the name of the Mongo container here.
That's how this guy can talk to that guy.
Similarly.
If that guy wants to talk to this guy.
It needs to you know.
Refer it by the name.
This name.
## [55:30]
Is just a domain name.
Similar to you know.
Google.com.
Or localhost.
Only.
In the context of that container.
This name resolves to the.
IP of the other container.
Which is why.
This looks weird.
But works.
That's the only thing you need to do.
What did I do.
Number one.
Started MongoDB.
It has a few extra arguments this time.
And starting the.
Backend application.
By running.
Again.
Let's see what the command is.
Docker run.
Again in detached mode.
Port mapping is from 3000 to 3000.
Name.
You can give it whatever name you want.
This doesn't even matter.
Because MongoDB doesn't need to talk to this guy.
So you don't need to worry about the name for this guy.
## [56:00]
Network.
The same network that we had attached MongoDB to.
And the name of the tag.
Which I totally forgot.
What was the.
Name of the specific image.
I called it.
Mongo application.
So.
Mongo underscore app.
For you.
This image tag will be whatever you.
Use when you were.
Building the.
Project that you got from github.
I'm hoping that's.
Self-explanatory.
If not.
Just run the build command again.
Run docker.
Build.
Dash p.
Mongo underscore app dot.
Actually you have to do this.
Since you change this URL.
You need to rebuild the application.
Because.
The new image needs to have this new URL.
## [56:30]
First rebuild the image.
And then run the docker run command.
If you already run it.
Then kill the container and restart it.
How can you kill the container?
Docker.
PS to see the container.
Then docker kill.
Container ID to kill it.
Don't kill the mongo container.
Kill the node.js container.
Yes you started it.
Because you need to first build it again.
You need to have this change in that image.
And now you can run the.
This very long command.
Which will.
Run the mongo.
App image.
With the new.
MongoDB URL.
Maybe don't run it in details node.
And run it directly.
## [57:00]
And as you can see.
It says mongodb connected.
If you do run it in details mode.
Then also you can see these logs.
Let me show that really quickly.
And then I'll recap everything.
And if I stop.
This container that I just started.
And then restart it.
This time in details mode.
And give it a new name.
Because I already have one with the other name.
I can see the logs of this mongo app.
By doing this.
Docker.
Logs.
And the container ID.
If you look at the logs.
It says mongodb connected.
Which means.
The final thing also happened.
I was able to.
Start the node.js container.
The important thing is.
## [57:30]
What is the.
URL that I gave it.
What is the.
URL that I gave it.
For.
The mongodb URL.
And the answer is.
You know.
MongoDB colon slash slash.
Name.
This name right here.
27017.
Too many things to chew.
You probably take a pause here.
But yeah.
This is the mongodb URL that I gave it.
Because that's the name of the other container.
This guy is attached to this guy.
Cool.
Lot of things we did.
Let's do a poll and see where we're at.
I think I went a little quickly.
So I will.
Happily recap.
We can also call it here.
And we might cover Docker file.
It's the last thing that's left.
The Docker Compose file.
In an offline video as well.
Let's see how we're doing.
## [58:00]
Oh yeah.
Decent.
73%.
So let's call it here then.
The only thing that's left after this.
For the people who are curious.
Is this last slide for Docker Compose.
Which is sort of important.
We'll cover this in an offline video.
I'll try to cover this by tomorrow.
And post the video.
This Docker Compose.
And how to push images to Docker Hub.
I'll try to post by tomorrow.
So feel free to.
Drop off now.
If you have no more questions.
I will look at Q&A.
Try to answer a few questions.
And maybe explain volumes.
Um.
If you have no more questions.
So if you have no more questions.
I will look at Q&A.
Try to answer a few questions.
And maybe explain volumes.
Um.
In Q&A.
Is this anything specific.
## [58:30]
You didn't understand.
Or do I just need to recap one more time.
So guys.
If you drop off.
If you understand everything.
Um.
And everyone else.
Every time you do Docker and Mongo.
It starts a new container.
So is it okay to say.
That data persists a cost.
Stops and restart until you kill the container.
Until you kill the container.
It does work.
It does persist.
But as soon as you.
Kill the container.
The data goes away.
Why Docker has Linux OS.
When running containers.
It's a snapshot of a Linux image every time.
Depends on what base image you're using.
If you're using the Node.js image.
If you're using the Ubuntu image.
Otherwise if you use something else.
I don't know if there's a Windows image.
Probably not.
But yeah.
That's the high level.
Let's see if you want questions.
## [59:00]
Considering you're using TypeScript.
How would you.
How would hot reloading work?
I can show you.
You can try to build it.
I don't think this thing has it.
The code.
I don't think this code base has hot reloading right now.
I could be wrong.
I don't think it has it.
So happy to.
Either do this in a video.
We can try this right now as well.
What is the name flag in the last command?
It is how you identify this container.
It gives the name to the container.
Which wasn't important for us until now.
It became important.
It is what you need to put in the URL over here.
Which is why the name argument became important.
Suddenly.
All the motion people I'm coming to very soon.
Just curious.
You can run Nvim.
You can run Nvim on Ubuntu.
Docker.
Yes you can.
Yes you can.
In Docker networks are all the ports shared?
## [59:30]
No.
So network doesn't mean they're part of the same network.
It basically means you can connect from this guy to this guy.
You connect from this guy to this guy.
It doesn't mean they're part of the same network.
You can have something on 3000 here.
Something on 3000 here.
Something on 3000 here.
I think.
I could be wrong.
I think.
Why deploy Docker container in a prod?
In production you use Docker to deploy because these.
Okay.
You use Docker in production because in production you have multiple servers.
You don't have one.
This is server number one.
Server number two.
Server number three.
So on and so forth.
And it's much quicker to start an instance of a container.
## [60:00]
It's much harder to you know.
Okay start the machine and then install Node.js.
And then install nginx.
And then install one more thing.
And then clone the repo.
And then you know.
And then node index.js.
This is very hard.
Okay.
You know.
Start a container.
It's not hard.
It just takes a long time.
Versus.
Images can be cached very quickly.
You can just get the whole thing in one go.
And just simply run a single command that starts.
It already has your compiled code base there.
Which is why you use it in production.
So how does the volume work in an actual project?
Is the volume created push to Docker Hub?
Oh no.
No.
## [60:30]
Volumes are not pushed to Docker Hub.
It's just a local concept right now.
Eventually we will see something called persistent volumes.
When we reach Kubernetes.
And you know.
When you actually push it somewhere.
Or have a volume somewhere.
This is currently just for.
When you are running it locally.
Or when you are telling your friend to run it locally.
Okay.
If I first create a volume on your machine.
And then okay.
Bunch of notion docs now.
How to deploy a container in prod.
The dumbest thing is.
You know.
Get an EC2 machine.
Put Docker over there.
Do a Docker run.
That's the dumbest way.
So you do it.
You can do it that way as well.
And then you want to start a machine.
And just rather than running node index.js.
Rather than doing.
This on that machine.
Just do a Docker.
Run image.
## [61:00]
And you're good too.
You can do it on EC2 machine.
But then you can just run this command.
That's how you can do it on EC2 machine.
But do you usually do it like this?
No.
Usually.
The way you do it is.
You have multiple machines.
And what are called pods.
And you know.
You orchestrate these containers.
On multiple machines.
You can still do it like this.
If you want.
If you want.
Simple version.
Get an EC2 machine.
Install Docker.
Okay.
Please recap.
Recap.
Recap.
Time to recap network.
From top to bottom.
Networks.
In Docker.
A network is a powerful feature.
It allows containers to communicate with each other.
So the first thing you need to know is.
## [61:30]
Containers cannot directly talk to each other.
Unless.
They are part of the.
Same network.
Which means.
Whenever you are starting containers.
That you want.
If they can talk to each other.
You need to first create a network.
And then.
Attach these containers to the network.
So that.
They can talk to each other.
That's.
The why of you need.
Networks.
If you don't have this network.
Codebase container.
Cannot talk to this MongoDB container.
You need to.
Create a network.
And connect them.
Via the network.
Which is why.
What was the first thing we did.
We said.
By step one.
Build your image.
From this codebase.
This is a codebase.
## [62:00]
That we cloned locally.
It's a very simple application.
Which has MongoDB.
And a basic express server.
The thing that we changed here was.
Okay.
What should this URL be.
Should this be localhost.
Or should this be something else.
So we made some change here.
We get two other changes.
And then we.
Build the image.
Then we.
Created a network.
Created this blue.
Thing.
Over here.
The docker network create command.
Creates this blue thingy.
The.
Docker network create.
This command.
Created the blue network.
And then we started the backing process.
With the network attached to it.
So if you look at this command.
That starts the backing process.
It says.
## [62:30]
Docker run.
In detached mode.
With this port mapping.
So because it's an express application.
Need to visit it at localhost:3000.
With this name.
Now you don't need to give this guy a name.
The express application works without a name as well.
And attach it to this network.
This is the.
Image tag.
What is the image tag creator?
Basically.
Whatever you built this image from.
When you cloned the code base locally.
Whatever name you gave to that image.
I'm now.
Running that image.
The only extra thing as you can see we are doing is.
We are attaching it to a network.
And we are giving it a name.
This is how we started the back end application.
And how did we start the MongoDB application?
We said.
We said.
## [63:00]
Oh this looks wrong.
We said.
Now this is a few things.
Run it in detached mode.
Attach it to a volume.
So that the data persists.
So here when you create this volume.
We created a Y back right.
When you are in volumes.
Even if you don't have this volume for now.
It is fine.
Feel free to.
Remove this dash V.
We gave it a name.
Giving a name here is important.
And you cannot give the same name twice.
So if you give the same name twice.
To two containers.
It will give you an error.
So give it a unique name.
And why giving this name is important.
Is because.
This Mongo name.
Whatever name you are giving it here.
Is how this Node.js container.
Talk to the MongoDB container.
This name.
Is what gets converted to.
A domain name in this container.
Which resolves.
## [63:30]
To the IP of this other container.
Which is why.
This name is important.
Whenever you are giving it.
Especially in the MongoDB container.
Attach it to the same network.
Port mapping.
You don't need a port mapping network.
Even if you remove this.
It will still work.
Because.
These guys aren't talking.
These guys aren't talking.
To this guy.
Through the host network.
You don't need a port mapping network.
Even if you remove this.
It will still work.
Because.
These guys aren't talking.
These guys aren't talking to this guy.
Through the host machine.
It isn't going to the host machines.
2717.
And talking to this MongoDB container.
They are directly talking to each other.
So you don't even need the port mapping.
You just need.
The name.
## [64:00]
And the network.
And that's how you.
Start this MongoDB container.
Attached to this network.
So you started this guy.
Attached to the network.
You started this guy.
Attached to this network.
The only thing is.
What should the Mongo URL be.
What should.
This MongoDB URL be.
Given.
You know.
We want this to.
Resolve.
To.
The IP of the other container.
The answer is.
That thing.
Is what you can use.
To resolve to the IP.
Of that other container.
If this other container.
Is on 1.2.3.4.
This name.
Is what is also.
Which is why.
I wrote a Mongo here.
If.
## [64:30]
I started this with the Mongo name.
I started with a different name.
I would start this with a different name.
And when we ran this.
We saw that it actually worked.
That's pretty much it.
Do we now understand.
Volumes.
Of course.
You have to run all of these commands.
Locally.
And see if they work for you.
And what commands.
And why.
Is useful.
Still at 90%.
Good.
Not great though.
But either way.
Not a lot of people now.
So let's open chat.
Any questions related to the class.
Or otherwise.
Shoot.
Not a lot of questions.
Start from the top.
Oh.
Notion doc.
## [65:00]
How does docker know your code has changed.
On step three.
Great question.
My guess is.
And there's probably two.
Is it creates what's called.
A checksum.
It basically creates a hash.
Based on.
The code that it is copying.
And if that hash changed.
Something has changed.
When the code is being copied.
Is my guess.
You can google it.
How.
Does docker know.
Not.
Have you read.
This thing.
Let's see.
If you can quickly find.
## [65:30]
The exact answer.
But my guess is.
You know.
It creates a checksum.
The build cache explained.
The next instruction.
Is compared against.
All the child.
Images derived from.
The base image.
And see.
None of them.
When you turn.
So.
It has been modified.
See.
Removing intermediate containers.
I will have to find.
A good answer for this.
It's a good question.
I also thought of this.
When I was.
Sort of creating a slide.
How does it know.
A specific layer has changed.
How does it know.
A file has changed.
For example.
## [66:00]
My guess is.
It creates a checksum.
How does docker know.
When copying.
Use cached file.
Perplexity.
Docker will recognize.
When you change a file.
It runs every instruction.
You copy only one file.
Not change.
Change.
When the image is built.
Docker doesn't know.
Whether the package is changed remotely.
The only thing.
You can.
Is the modification.
Of the files.
During build context.
And you want.
It will invalidate.
But how does it know.
What your question was.
Right.
Let's see.
If AI can help us here.
But this will be my last try.
Will process it to my cache.
## [66:30]
I get that.
But the question is.
When the files added.
Your question was.
How does it know.
Is it going through every file.
And finding the diff.
If that was a question.
I know the answer.
My guess is.
It could be normal.
Oh.
You had a longer dog though.
Co-founder matching.
They asked me for.
Managing the tech part.
For full stack graphic design.
I told them.
I am.
Only good in full stack.
And I can provide all the sources.
It's a good opportunity.
I can start something.
Can I get a 2 minute traffic class.
Yes.
Ping rookie.
And he will give you my number.
Difference between.
Dash dash name.
Versus image tag.
## [67:00]
It's a great question.
So.
When you run Docker PS.
You will see.
It has.
The image name.
Which is the name of an image.
What do you tag.
You tag the image.
What are you giving a name to.
The name is being given to the container.
So.
This is the name of the container.
This is the tag.
For an image.
That's the difference.
It's trying to do different things.
An image and a container.
By creating a feature.
Aking to WhatsApp status.
Where users can post.
Videos images.
Storing them in S3.
Employing a.
Time to live index.
In MongoDB.
For automatic deletion.
## [67:30]
After a set period.
Sounds good.
Yet the actual objects.
Aren't concurrently deleted.
What.
So one thing you can do.
Is you can have an.
So do you want.
An image to be deleted.
24 hours.
After it has been uploaded.
Accessed.
If it is after being uploaded.
In S3 itself.
You can add an expiry.
I think.
I've seen this.
If not in S3.
You can add it for store in media store.
So you can either store it in media store.
Which is not.
Not usually.
I think it has a similar pricing to S3.
It could be more expensive.
But it's usually used for video.
I'm pretty sure S3 provides expiry as well.
So you can just.
You know.
When you're creating the.
That cleans things up.
## [68:00]
And rather than that.
Your approach looks like.
And eventually whenever it happens.
Send a delete request.
I don't know why it's not happening.
Should we use any other job scheduler.
So first look at the logs.
So why they aren't.
They aren't concurrently deleted.
What do you mean concurrently deleted?
Either way.
I think the right way to do this is.
Add an expiry to the object.
When you're creating the object itself.
Can't install Docker on my Mac.
Hardware.
So I did it on Kubernetes.
And now it's difficult to follow up.
Best thing to get Docker.
As I was going to suggest.
If you get a micro machine.
It will be very cheap.
If at all.
If at all.
It will be free for the first 70 hours.
I don't know if a micro machine is enough to run Docker.
Probably is.
Yeah.
Just get a micro machine in there.
And then you know.
## [68:30]
Test this.
The problem is.
A lot of things when you're visiting on localhost.
You might not be able to visit on localhost.
So you know.
Just make sure you're not visiting localhost.
You're visiting the IP of the server.
That's it.
Could you tell why do we need to use Docker?
When.
Why do we need to use Docker?
When you use all of this in our local.
When we use all of this in our local.
Like this CMS code base.
You will see that.
You can either.
Set up this next.
Yes project yourself.
Or you can run.
A single command.
This is the wrong one.
This is the correct one.
You can run a single command.
Where are the Docker files?
You can run a single command.
## [69:00]
Start it.
But where are the Docker files?
Oh there you go.
Because this is Docker file here.
So you can just build this image and start it.
Why is that beneficial?
Because.
You don't have to have node on your machine.
You don't need to understand all of these things.
And this becomes even more important.
When we reach this Docker compose file.
Which will start.
Not just.
The app for you.
It will also start the database for you locally.
So you don't need to worry about.
You know.
Installing Docker on your.
Sorry.
Postgres on your machine.
It just does it for you.
That's why.
It's a little useful.
To start local blocks.
Build an alternative to blind.
Please have a look.
## [69:30]
Let me check.
Sign up.
You must sign up with your college email.
I don't have access to this email.
Looks good.
Give me access to an email.
And then I can share more.
Do we have to run npx prisma generate.
After DB URL.
Though Docker CLI.
Because.
It shows table user is not in the given DB.
Do we have to run generate.
In the DB.
After sending the DB.
In the DB.
After sending the DB.
If you're not injecting the database.
You are using.
Environment variable.
Then yes.
## [70:00]
You need to regenerate it.
Whenever you give it.
You access the URL.
Or.
If you go to yesterday's class.
We injected it by environment variable.
And that works as well.
I don't know if that answered your question.
If we have application utilizing.
MongoDB talker container.
And performing parent operations with it.
How can we view the data inside.
MongoDB container.
You can just expose it on a port right.
You can also create a port mapping.
27017.
So your host machine can talk to it.
The problem isn't.
The host machine can't talk to it.
The problem was one container.
Can not talk to another container.
But if you run it with a port mapping.
Your local.
Your Mac machine can talk to it.
Which means you know.
You can open it in compass.
If we close the docker container.
Will it delete all the.
Stored operation data.
Yes.
## [70:30]
Unless you attach it to volume.
It will.
If you attach it to volume.
Then it won't.
Joke one for bounty challenge.
Week two.
Why did the Indian math book look sad.
Because it had too many problems.
Why did the week two.
I don't remember.
Week two.
I don't remember.
I don't remember.
I don't remember.
I don't remember.
I don't remember.
Joke one for bounty challenge.
Week two.
Why did the Indian math book look sad.
Week two.
I don't remember.
Second one.
Why do docker containers.
Make great comedians.
Because they always.
Bring their own laughs.
And never say.
It works on my machine.
Joke three.
Why did the software developer.
## [71:00]
Go broke.
Because he used up.
All his cash.
Sounds good.
Sounds good.
I don't know if it's bounty worthy.
But it's good.
Three questions.
Let's open the notion doc.
Answer that.
I'll open the notion docs.
At the end.
What is the blue V.
Oh it's Venium.
It's Venium.
It lets you navigate the.
Browser.
By creating a feed.
Answer that.
Answer that.
This maps the port.
For the main machine.
To access.
Yes.
Main machine colon.
Child container.
Port.
Can you please.
Give some.
Oh.
Use case of a three.
## [71:30]
From a professional.
Except for encryption.
Data transfer.
I don't even consider these.
Use cases.
What are use cases.
There's a lot of money in the market.
People have a lot of assets.
Letting them swap the asset.
Is the biggest use case.
Be it through a centralized exchange.
Like finance.
Be it through a decentralized exchange.
Like Uniswap.
Asset.
I guess.
These are the biggest use cases.
And then you know.
There's something called an RPC provider.
Which is a common use case.
These are the good use cases.
Because there's already a money.
A lot of money in the market.
A lot of people like to swap assets.
Facilitating.
Facilitating that swap.
Is a very big business.
Good business.
Maybe you haven't gone through yesterday's class.
But run.
## [72:00]
Is what tells Docker.
You need to.
Run the following command.
When you're creating the image.
Is there any limit.
To the stored data in the volume.
That's a good question.
I assume it's just.
You know.
Your machines volume.
Machines limit.
How.
How.
Much data.
Can I store.
In Docker volume.
I would assume it's just.
You know.
There you go.
The file system.
If the instance stops.
Is there a maximum size for Docker volume.
That was what your question was.
Right.
And see.
It was pretty cool.
I'm having the same problem.
Okay.
No one has solved it though.
I've been searching.
## [72:30]
But can't seem to find any solution.
And see.
Here are some element links.
No space left on Docker.
So there seems like.
There's some sort of.
A theoretical limit.
Of 400 GB.
No.
100 GB plus.
Using possessor.
But ran into a bunch of possessors.
Was mounting a host directory.
Did not circumvent the space.
On my machine.
I'm also.
Not extend this thing.
No space left.
Seems like.
No one has figured out.
Seems like.
There's a theoretical limit.
For like 100 GB.
Or some big number.
And whenever you hit that limit.
It ends to shit pics.
So to this.
Let's see.
It's possible because.
There you go.
## [73:00]
Read about what this is.
And you know.
How much space this has.
Can you try this thing.
The disk space is 64 GB.
Sparse image will expand on demand.
We currently aren't able to reclaim a new space.
We'll hopefully add that feature.
Yeah.
So there you go.
Could you also try.
Seems like you can also.
Increase the size.
So yeah.
Try to run out some of these commands.
Seems like there's a long theoretical limit.
But as I said.
You don't use Docker.
With volumes.
In production.
You use something else.
Something called persistent volumes.
Which you know.
Doesn't have a theoretical limit.
All right.
What's up next.
Any extension.
You.
Windows machine.
Same extension will work.
## [73:30]
Using premium.
And that's it.
Explain the slash data slash DB folder.
So that's where.
So if I start MongoDB on my.
Let's say Mac.
Or on an Ubuntu machine.
Slash data slash DB is where it stores all the data.
Which is why when I'm starting a container.
When I'm.
Starting a container.
Inside.
This is my Mac machine.
And I'm starting a.
Container inside it called C1.
Which is running you know.
Mongo.
Then this container will have a.
Folder inside called.
Slash.
Oh excuse me.
Slash data slash DB.
Which will actually store all the data.
This file.
## [74:00]
This container has a lot of.
Very big file system.
Has a bunch of folders.
But this is the folder.
That actually has the MongoDB data.
If I go to MongoDB compass.
And put some data in there.
This is where it finally resides.
Which is why.
This is the folder.
You want to attach to a volume.
Because only this folder.
Is where the.
Real MongoDB data exists.
The real user data exists.
Which is why.
You mount this to a volume.
Alright.
Let's look at a few.
Motion docs.
Hack refresh this page.
Counter questioning.
As I'm updating it live.
When you take my questions.
Okay.
Yesterday we saw.
How to containerize the back end.
How would you containerize the front end.
Similar right.
## [74:30]
NPM run build.
NPM run start.
Inside the container.
The only problem.
That's it right.
So for next.
Yes.
NPM run build.
NPM run start.
For React.
You know.
Whenever you're creating.
NPM run build.
Yeah.
This will be the Docker file.
For React project.
Maybe one thing you need to do.
Is you know.
NPM install.
I see.
Serve.
It'll be this.
Or you know.
Some variation.
If there's a bug here.
For the application.
For the next application.
It'll be simply.
This.
NPM build.
And.
## [75:00]
NPM start.
And.
Yeah.
Make sure.
This starts around 3000.
I think it does.
And then.
Just add the port mapping.
Whenever you start the container.
What are industry practices.
For deploying front end.
Back end.
Depends on the framework.
If you're using react plus next.
Front end.
Sorry.
React plus express.
Front end.
Back end.
Depends on how fancy you wanna get.
Simplest.
Simple.
Virtual machine.
Slightly more complex.
Add an auto scaling.
Fleet of machines.
Want to go more complex.
Deployed in a Kubernetes cluster.
Next.
Yes.
## [75:30]
Whatever you did for back end.
Just do it for next.
Next.
It's effectively.
Serving front end and back end.
Both.
You know.
Doing server side entering.
Which is why.
Deployment remains very simple.
Similar to back end.
In your.
This.
Is your Docker file.
But after 10 lines.
There is no NPM build command.
Yes.
Because.
It is.
Running it in dev mode.
So that Docker file is in production.
That Docker file.
Is for development.
Which is why.
Even the command that it runs.
If you look at it.
Is simply next dev.
And next dev.
Doesn't need to build right.
Whenever you start.
React project or next project locally.
## [76:00]
You run NPM run dev right.
You don't run NPM run build.
You run NPM run stuff.
You run NPM run dev.
Which is why.
This guy also runs NPM run dev.
Docker.
It doesn't need to build.
Because it starts it in dev mode.
Refresh.
You said you're going to add follow up questions.
I don't see follow up questions.
Layered architecture.
Volumes.
And Docker networking.
All right.
Beautiful.
Thank you sir.
Let's proceed.
What else is left with 0 to 1.
Now in 0 to 1.
There is open API spec.
There is mono repos.
There is some performance benchmarking.
There is Autogenic Client.
That's it.
That's it.
That's it.
Oh sorry.
## [76:30]
There are more questions.
What are core.
Okay answer that.
That I believe in.
I told you.
Whatever makes money is what I believe in.
In Web3.
Other than that.
There are so many things we are building.
But you know.
The ones that eventually.
In the long run.
Even in the bear market.
End up doing well.
I'm not really using them right now.
Theoretically.
It sounds like a very good use case to build.
Chat is open.
But you know.
Only theoretically.
If I have a node application on 3000.
If I run 4 containers.
On my machine.
Now if a service is running on the same port.
In the container.
I want to connect.
If I have a node application on 3000.
I want 4 containers on my machine.
Now if a service is running on the same port.
## [77:00]
In some container.
Want to connect to 3000.
On node app.
Can you elaborate this a bit.
This is what I understand from the question.
You have an application that runs on 3000.
You want to start 4 containers from it.
So if that is the case.
And you want to start 4 containers from it.
So if that is the case.
And you want to start it 4 times.
If that is what you want.
Then you know just.
Docker run.
Name of your container.
And.
Add different port mappings.
So you know.
First one starts on 3000.
And then.
Second one starts on 3002.
And then the third one starts on 3003.
So on and so forth.
If that's what you want.
I don't know.
If that is what you want.
So you know.
Question.
I want to ignore.
## [77:30]
A salary value question.
Why.
You tell us.
Some good repos.
To look at.
Prod deploying docker.
Will you tell us any.
Prod deploying.
Deploying docker file.
So yes.
You can.
I mean.
It's not a good repo.
But a very elaborate repo.
Is p5jswebretor.
P5jswebretor has a.
Production docker.
Deployment.
Which seems like something you want.
So.
P5jswebretor.
Oh sorry.
If you look at their.
Dockerfile.
They actually have something called.
Multi-stage builds.
Which you're not discussing.
But it's a good thing to know.
They have like you know.
This production build.
## [78:00]
I don't know.
Yeah.
This is a decent one to look at.
Is there anyone else.
That has openly.
A production docker file.
I don't think so.
I can check.
I don't think they have.
Docker at all.
I could be wrong.
No they don't.
Where else have I seen.
Like a dockerfile.prod.
I have seen it in a few places.
I just can't remember right now.
But.
But.
Yeah.
So the idea is the same.
Okay.
You know.
This will be the file.
And.
We will probably build one.
For the BTM project.
We'll have a dockerfile for it.
## [78:30]
We'll have a CSD pipeline.
And a deposit.
Automatically things like this.
Oh.
Okay.
Seems like.
I got access to the website.
If you.
If I have a Node.js.
Okay.
Not.
Now I get this error on the back end.
No such file.
Did you add a dot.
Paste your command as well.
Your command looks wrong.
So I think you.
Forget the dot.
So docker build.
Dash name.
Dot.
And then you build.
You missed this last.
Dot.
How can we use docker with the team for development.
If one developer changes the code.
He has to rebuild the image.
And then share it with everyone.
## [79:00]
No.
You only need to share the source code.
Right.
Why do you need to share an image.
Your image on your machine is for.
Your local development.
If you make any changes.
They are for you.
If you feel any changes are worthy for committing.
You commit the source code.
And then the other person pulls the source code.
And rebuilds the image on their side.
I think none images you see internal.
Old images are not.
Which are not set to none.
When you create a new image with the same name.
Probably.
Maybe.
Important note.
In volumes.
Example you ran docker run.
And created a docker.
Container added to the database.
And you stopped the container.
But again you ran docker run.
Won't you create a new container.
And this obviously.
It will obviously not have this data.
## [79:30]
I was able to see the data.
You should not.
Create a container.
And you stop the container.
But then you.
Again run docker run.
Won't this create.
It will create a new container.
And this obviously.
It will obviously not have this data.
I was able to see the data.
If I kill the container.
The same first container.
With the docker start container id.
If I kill the data.
And run the same first container.
With the docker start container id.
If you are starting the same container.
Then it might be possible.
Docker ps.
So let's do.
Docker kill this thing.
Docker start this thing.
Docker ps.
Yes.
If you restart the same container.
Then you will see the data.
But.
## [80:00]
If you kill the container.
And restart a new docker run.
You know.
Start a new container.
Then you will not see the data.
Interesting.
I will not talk about that.
Yes.
If you restart the same container.
Of course.
You will see the data from that container.
Right.
You got low.
I tried to close.
Okay.
Let's see.
Okay.
A few notion docs.
What if we run in CMD.
Great question.
Run.
Runs every time your image is being built.
CMD runs.
Whenever your container starts.
This thing does not run.
When your image is being built.
So when you run the docker build command.
This thing does not run.
When you run the docker run command.
## [80:30]
This thing runs and none of these run.
That's the difference.
You only have one CMD for Docker file.
You can have multiple runs in the same Docker file.
This is code optimized.
Let's see.
Package.
Configure.
Np.
Install.
Np.
Expression.
Generate.
Source.
Devon build.
Looks fine to me.
Should we containerize Next.js backend?
Containerizing Next.js applications generally.
You can.
Why are they not so beneficial?
Because there aren't a lot of services.
When does Docker become very powerful?
It becomes powerful when you have a database.
A front end.
A back end.
A auxiliary service.
You have five different services.
And Docker lets you give a single command to run them together.
## [81:00]
In Next.js.
As you saw.
When a single user can do an npm run start.
When it becomes problematic.
Is when you have to start database.
Locally.
And then you know.
Start a backend.
And then start a front end.
And then start another microservice.
Start redis.
And then start Kafka.
And then start Postgres.
That is where Docker shines.
If you have a simple Next.js application.
Then also it's a little useful.
Because your application will mostly have a database.
So at least a Docker compose file.
Which we'll discuss eventually.
Let's you do.
You know.
Start a single command.
Why do we create.
Docker compose file.
The difference is.
A lot of difference is.
Docker file is for a single thing.
Docker compose file.
Which we'll eventually get to.
Docker compose.
## [81:30]
As you can see.
The name has compose.
Which means.
Compose is a bunch of Docker containers.
It lets you start.
You know.
An application.
And let's say.
Your Postgres image.
Or Mongo image.
In a single command.
You have to run two different Docker runs.
You have to run a single command.
That's beneficial.
Can we use Bun in Windows using Docker?
Yeah.
Off topic.
We'll cover Microsoft's architecture.
We can.
What is Microsoft's architecture.
You know.
A lot of small services.
We will be building a lot of projects.
Which will have a lot of microservices.
If you want a specific.
Authentication using access and refresh tokens.
A lot of people have asked this.
I don't know why.
I will create a video.
Offline video for it.
## [82:00]
How do you perform?
Aggregations in Prisma.
Aggregations in Prisma.
Aggregations in Prisma.
I know aggregations.
Some you.
So there are multiple types of aggregations.
You mean this.
Which is like grouping data together.
And then if that is the case.
Then this is your answer.
Or you know.
There's another thing called aggregation.
Which means.
You get a lot of data dump.
And then you.
Aggregate all of that data dump.
Into a new database.
If you meant this.
Which is like grouping data together.
Google results give me.
Let's see what it says.
Allows you to aggregate.
On the number of.
On number fields.
So here's your question.
How you can do like a count star.
Or how to get an average.
Things like these.
## [82:30]
The answer is yes.
Then you know.
You find your answer here.
You know.
You can find the average of the age.
In a database.
By running this command.
If this was your question.
Here's your answer.
Okay.
There you go.
Cool guys.
Any other question.
Or can we call it.
A few questions.
Why do you have so many dangling images.
After you run the Docker build command.
Someone said this.
I think that's right.
As you create more images.
You have.
And you give them the same name.
So you have you know.
These nuns.
That sounds right to me.
So you create back and free multiple times.
These don't have the name anymore.
But you know.
You still have that specific image over here.
You can get rid of it.
## [83:00]
I think there's.
You can just do a Docker.
RMI something dangling or something like that.
Do you know.
Remove all the dangling.
So there's some commands.
You can delete all those dangling images as well.
If not.
You can you know.
Go one by one.
But yeah.
I think.
I think the answer is right there.
You know.
If you create multiple images with the same name.
The only ones get the same name.
Those are the dangling images you see.
For running tests on your application.
Do you spin Docker containers.
To host a database in your CI/CD pipeline.
Yes.
I have seen that.
I have seen exactly what you're saying.
You start.
Databases.
You start.
Databases.
You start.
Databases.
## [83:30]
Using Docker.
In your CI/CD pipeline.
Will caching of layers also help.
When we run GitHub actions.
Probably not.
Probably not.
Because every time you're running GitHub actions.
They're probably running on a fresh server.
So most probably.
I have to guess.
Most probably this is true.
There is no caching that will happen.
In the CI/CD pipeline.
Because every time.
The pipeline runs on a fresh server.
It's hard to put questions inside.
How can we upvote questions like this.
So we tried to build something like this.
Didn't really.
Follow through on that.
But if you can build something.
That's easily navigatable.
It's like.
We have too many applications.
Which is why you know.
It's a little hard.
UI looks pretty janky.
## [84:00]
If I'm being honest.
Whoever posted this.
But functionality wise.
Looks decent.
But yeah.
Oh.
I like that you have images.
And animations.
But yeah.
Clean up the UI a bit.
Pretty decent though.
Seeing the problems.
With Play Store.
Yeah.
This is another one of these.
Why is building a decentralized app store.
A good use case.
Build a centralized alternative use case.
App store.
How does decentralizing it help you at all.
Doesn't really.
All of these like.
Feel like.
You need to do them.
A lot of times.
You know.
You can build centralized.
Oh my God.
## [84:30]
Centralized alternative.
That's a lot of questions.
Let me first go to the other one.
First of all.
Thank you for the code.
I am able to build in my own.
Please make sure that you want.
Find out your Paytm clone.
Should contain everything you discussed.
Including bcrypt.
Yes it will.
Recoil.
Yes it will.
I am able to cover it in detail.
But let me do a poll.
So I will do a poll video tomorrow.
With a bunch of offline videos.
And you can just upload.
The most uploaded ones.
Is what I will start to pop off.
Please review my portfolio.
Let's see.
I don't have a lot of.
I have seen similar ones.
I created a different one.
Very simple portfolio.
This one is very obviously known.
Clone from somewhere on YouTube.
These are very responsive.
Can you ping the name of them.
## [85:00]
To your TAs.
To Ruki.
And share some screenshots of when you tagged them.
And they did not respond in 24 hours.
You are not supposed to DM them.
But if you tagged them on your subgroup.
And they did not respond.
Please let Ruki know.
And I will change them for you.
Or something else.
On a very high level.
We have done server running.
Returning JSON and text.
Make a project on server running images.
And videos to the client.
From an object store.
If you have an object store.
You never return them from a client.
From a server.
If you have an object store.
You return them.
Via a CDM.
And the process that remains.
Exactly the same method.
Deploy a front end to.
AWS.
Video.
## [85:30]
So just how we deploy front end.
So you can deploy.
And serve images and videos from.
You never serve images and videos from.
Any C2 machine.
Because they are very expensive.
The bandwidth cost.
Of serving images and video.
From any C2 machine.
Something like that.
Some outrageous high numbers.
Compared to a CDM.
Alright.
This is the last set of questions.
I will take.
Third party image data.
Storage location.
How do you know.
If MongoDB stores data.
In /db.
Oh.
Good question.
I googled.
Docker.
Run Mongo.
With.
Volumes.
And what did it say.
It said.
Your volume.
## [86:00]
Colon.
So I never googled this.
The first.
I never really.
Went to the depths of.
Where do they store data.
I googled.
How do I process data.
It gave me this.
If I do the same thing for Postgres.
Postgres.
Start Docker.
With.
Volume.
It will probably give me.
You know.
Where I need to mount.
To.
SQL.
Data.
This is.
Where.
Postgres.
Restos.
This is.
Where.
Postgres.
Restos.
This is.
Where.
Postgres.
Restos.
This is.
## [86:30]
Where.
Postgres.
Restos.
This is.
Where.
Postgres.
Restos.
This is.
Where.
Postgres.
Restos.
This is.
This is.
Where.
Postgres.
Restos.
- Please make sure that one find by Patreon clone should,
## [87:00]
seen as 100 times more than that of a CDN or something like that.
Some outpages in high number compared to a CDN.
All right, this is the last question.
I'll take why they're like, this is a really long list.
Third party image data stores location.
How do you know if MongoDB stores data in /data/db?
Oh, good question.
I Googled Docker run Mongo with volumes.
And what did it say?
It said your volume colon slash data/db.
So I never Googled this.
The first, I never really went to the depths
of where do they show data.
I Googled it by how do I persist data, it gave me this.
## [87:30]
If I do the same thing for Postgres.
Postgres start Docker with volume.
It'll probably give me, you know, where I need to mount.
So there you go, slash where, slash lib, slash postgreSQL/data.
This is where Postgres stores data.
Oh, I found it.
Good question.
You can get a faster network while doing it on the terminal.
So flags like -s name are difficult to grasp and pick up.
Well, I understood this, but it'd be great
if you could go over them again when you decapitate.
But yeah, I would presume it would become very important
going forward with Kubernetes, sure.
Blind mounts, nothing about blind mounts.
How they are, how coding, how we do coding
## [88:00]
inside a Docker container while hot reloading.
Do you, by blind mounts, you mean what you saw here
in Stack Overflow?
I think, is it mounting a folder on your machine to,
oh, to the other thing?
Did you mean bind mounts or did you mean blind?
Oh, did you mean, you didn't mean bind mounts.
Basically, mounting a folder on your machine
to a folder on the other part, right?
That's what you mean?
Is that what a bind mount is, let's see.
Volume mounts, volume mount is great.
A bind mount is great, exactly.
Share it correctly.
Yeah, yeah.
You probably need to cover that if you need to cover,
you know, hot reloading in Next.js, sorry, in any project.
Yes, there's no other way to do hot reloading.
## [88:30]
Yeah, there's no other way to hot reloading.
We will have to cover bind mounts.
This would have come, even though I would have forgotten,
I wouldn't have like named the thing,
but I would have showed, yeah, mount a folder to a folder.
Docker cache invalidation and checksum calculation.
Also, when you were correct about how Docker checks
if the file changes images, Google a bit.
Docker determines whether the file has changed
and hence, whether the cache needs to invalidate
by recalculating the checksum for every file
and copy or add instructions, that's a lot of sense.
Yeah, whenever you're finding this,
like these checksums are the way to go.
Like most projects, you will not, you know,
find a day for maintain what a file had.
You will have some sort of XM, good to know that, yeah,
this is what they do as well.
Using Docker in production.
## [89:00]
How do you use, how do you code on Docker containers?
For example, for the CMS repo,
how do you manage a piece of code for production
and one for dev,
which has separate container specific commands,
like for the MongoDB, localhost code,
you did in MongoDB app.
Isn't always too much thing to remember?
Do you have, oh no, no, no, no.
I did that here, but generally for things like these,
you have environment variables,
which are different for, you know,
local setup and broad setup.
I don't have a link for this,
but generally you want to optimize for a single command.
NPM run dev, or, you know,
Docker start dev, starts everything dev mode,
and then NPM run prod, or Docker start prod,
starts everything prod mode.
Good question, by the way.
## [89:30]
I'm going to refresh, I see nothing else here.
But yeah, I, right now we copied the change,
the URL and everything.
But eventually when you reach,
so if you look at the Docker compose file here.
Let's see.
As you can see, the database URL,
we inject as an environment variable here.
So no, it's not expected from the developer
to replace this in the code base.
It gets injected.
So yeah, the goal is to optimize what you know,
to do this, all right.
Cool guys, we'll call it here.
Thank you all for joining, this was great.
If you're coming to the panel,
I would love to meet you guys.
I have a few panel of people that are coming,
and I'll try to post a few offline videos very soon, right?
## [90:00]
Let's call it here.
I'll see you guys next time.
Good night.
