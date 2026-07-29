# Week 18 - AI&ML | Memory | 16/05/2026

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
Thank you.
## [02:00]
Thank you.
## [02:30]
Thank you.
## [03:00]
Is the voice good?
Is it low?
Anything like that?
Let me turn it up a bit.
Is it better now?
Cool, cool, cool.
So how are you guys doing?
Anything new?
Yeah, I think a topic for today's class, as you might have seen, is memory.
So you're going to build on what's memory, how is it different in drag, and then a few
different approaches of what these different companies or different framework takes and
## [03:30]
you know, what are they based on, how codex, how code code, and you know, these manages memory
in a, you know, kind of a similar way.
Then we have, you know, different stuff like Memzero, Memzero, Leta, Zep, SuperMemory.
So, you know, they have their own opinionated design and choices they have made based on
the papers or business study they have done.
And they are a bit different.
You know, every framework offers something different.
And we're going to see, you know, what all these things, things are about, what is the core
intuition about memory is, where is memory hard?
And what all frameworks do for you make my mic.
## [04:00]
Yeah.
So yeah, that's what we're trying to cover first most of the applied AI stuff and those
that, you know, whatever, if any new paper drops or something like that, we can definitely
look over that.
Cool.
With that, we'll start with me share my screen.
Uh, I need to give it permission or what?
## [04:30]
I'll need to rejoin, guys.
I'll join in a second.
I should be able to share my screen now.
## [05:00]
Let me try again.
Cool.
Can you guys see my screen?
Is it visible?
Cool.
cool cool cool cool yeah let's start based yeah cool thanks okay we can start this oh no no no
sure
## [05:30]
okay so let's start with the scenario to basically understand what is memory or you know just to get
an intuition of what memory is let's say you are working a project and you know you chose to start
with pytorch but over some time sometime later you saw some you know tweets on twitter with whatever
platform you use and you saw a lot of people you know hyping jacks most of them work in google and
you think you know google only allows jacks as their framework for any deep learning work so you
know they have there's a lot of hype about jacks from early google employees or you know whatever
that is based on that you think that you know let me try switching it to jacks to see if i can you know
## [06:00]
bring out a bit more performance than i'm getting from pytorch things doesn't work out the ipa structure
is not the same you're not getting the let's say you're not getting the same results as you're getting
on pytorch so you switch back to pytorch after some time so this you know has all a time frame you
started using a framework you switched to another one and then you came back to the first one you
started using now if you know someone comes and asks you you know what framework or you know you
go you go to your agent and ask you know what framework should i use what should it say should
it say jacks or should it say pytorch so the correct answer is pytorch right because you went over
to it then you change to something else and then now after you're facing some problem with jacks you're
## [06:30]
back to pytorch so that shows something right and a system which is able to detect these right if a system
is able to detect this thing that is what memory is was it seeing your conversations seeing your you
know turns with the agent or whatever you know llm agent whatever that is it you know learned a few
facts about you that you know you started using pytorch for some reason you switched to jacks
jacks gave us a lot of you know debugging sessions and then we switched back to finally pytorch now if
i you know go back start another chat on the same project i should be using pytorch and there's
nothing to deal with jacks this reasoning this ability to repeat you know what system to use based on the
## [07:00]
previous knowledge that we have gathered over previous turns you know between an agent and a user that is
what memory is is that clear so what framework should i use based on the memory based on the
conversations based on every interaction we had with our agent it knows that you know after facing some
problem with b we switch back to a so now whatever happens a is our choice and that is what memory is
now how would you build memory that's the next question right what things to contain what things not to
contain how do you how do we retrieve it how do we match the correct meaning a semantic matching graph
## [07:30]
you know what to use the very straightforward answer to this you know most people come to the first
answer which is you know we take the conversations we embed them into a vector database generate the
embeddings and then whenever user user asks something we just do you know at runtime we just query our
vector db based on the similarity search the embedding gives us the top result we take the top
results and go back put that into the context and then you know go on in our case right in this case we
started with pytorch switched to jacks and then moved back to pytorch now if let's say this was you know embedded into a vector
database and then my next question is like which framework should i use now it searches based on the
## [08:00]
framework that you know what are the top five searches so five search results from this specific
keyword so it does a semantic matching over whatever our past chats are and it gets you know pytorch is
mentioned at first which is like user started working on a project in pytorch so since it is the most
relevant thing our vector database but our react system is able to find out it responds us back that
you know you should start with pytorch that is something that will happen with a vector database correct
now the problem with that is that it responded as that you know you should start with pytorch but that's not
what we asked we asked you know what we have been into this what a project that we are working on we
have been working on for some months and based on that we made some decisions changed frameworks came
## [08:30]
back to the framework we were earlier using now the correct answer is not to start with pytorch it's
to you know continue with pytorch while also telling that you know you have already faced problems in
jack in jacks and that's what the react system are not capable of doing they'll just return you know
what the most relevant thing to your query is and that would be the user started using pytorch in his
project for this particular thing and the response would this response would again be very similar you know that you
should start working on your project in pytorch while that is a question no one asked to the agent
it based on the retrieval it ranked the started pytorch as the first chunk and so the response would
## [09:00]
be like you know you should start with pytorch and not caring about what other things happened to
our past do we get that let me do a quick poll nothing hard very simple stuff
cool we do get that so we have one side on the left side we have a rack system on the right side we have
something you know let's call let's not even call it memory let's call it some you know other system
what framework should i use everything is stored as you know embeddings we do such and then we get
some results and it returns that you know finally our agent tells us start with pytorch since this was
## [09:30]
the most similar thing that was that our vector db returned right starting learning pytorch on the other
side on the other side if we look if we store everything in a state over time right so that in march the user
started using pytorch in april user switched to jacks in may he came back to pytorch because you know so he faced some
errors he faced some api issues and whatever what happens in this system which is on the right is
that you know the latest statements since we are keeping a memory since we are keeping a state over
time right right that you know first march came then april came then may came now in may what's the
present truth that truth should you know be directly responsible for whatever the most recent truth
## [10:00]
should or is responsible for what the agent is going to response and that is what makes rack
and storing something over state different and this tracking tracking of information over states is what
memory is so you know you can define memory by saying it's we are just storing facts or statements over
time in a state and that's what a memory is and we can clearly see how it is very different than vector
than drag because it has nothing to deal with embeddings you know we do not have to debug
embeddings and all that embedding help we have a very simple state which you know gets appended based
on the time or based on the entries latest entries come at last right and based on the latest entry we
can clearly see that that user is now back to using pytorch and if he should stick with pytorch
## [10:30]
rather than moving back to jacks because he has already tried that faced some issues and that's
that's why the thing the state is helping us to basically determine what should the user use currently after facing or after dealing with
things you have dealt with dealt in past this is what rag versus memory is do i do understand that the
distinction between rag and memory why rag is not useful in this example or in this case and why state
is very helpful cool okay let me open the chat to see anything
## [11:00]
cool no questions in the chat if any question you know 80 20 was the poor result
so no questions about that which i suppose everyone understands up till now now we can clearly see based
on these two things one on left one on right we can clearly see there's a there are two problems
that we're dealing with one is how much do i know or what do i know right what do i know of this user
what do i know of this project and the other thing is what do i remember about you particularly
so one is about project one is about user the boundary between them is not very clear you know
## [11:30]
something might be correlating something might be very different yeah i'll repeat just in a second so
the boundary between these two problems is very fuzzy and that's what we have to solve
going back over it so class is memory just a second
so just we are repeating whatever i've said since some people joined late so let's say we first of
all let's take a scenario we are working on a project for a few months we started that project
## [12:00]
with a framework known as pytorch now after some time we heard something about a framework
named jacks and we tried shifting to it to see if that is able to help us you know be a bit more
better or not we switched to jacks we faced a lot of issues we faced a lot of api related errors
so we finally decided to move back to pytorch why because we faced a lot of things and we don't
want to deal within jacks and don't want to face and you know make everything up since everything
was working in pytorch we switched back to pytorch now if i asked my agent what framework should i use
what would it need to answer that it would need some kind of memory right now
## [12:30]
how do we build memory the first intuition is for the first answer anybody can give it's like you
know take the conversation embed into a vector db and based on the question retrieve it from the db
the top result should be very similar to what i have asked and we should be able to use it
let's see what's the problem with that is if we use rag it would you know it would just do a
flat similarity search and give me that you know you just start with pytorch it is not accounting
that you know i have moved to jacks since i faced some errors in jacks i am now back to pytorch
that is what the issue with rag is now if we have a system which tracks our state over time
## [13:00]
so in march i was using pytorch in april i was using jacks in may i was back to pytorch because
of these these separate errors and we use the latest state or whatever the current state is the most
latest one we use that as the you know the highest priority in our agent's context and that is what
memory is and that is what memory is as well as that is what separates rag from memory do we get that
is that clear now
great so this is the difference between rag and memory and already you know there's a problem of
## [13:30]
what do i know about this project what do i know about this user what does he prefer what is the
project about so there's these two different problems we also tackle with and these also you
know relates very much with the memory thing that we are working on since the boundary between them is
very fuzzy so it makes it somewhat a hard problem to solve and that's why memory is in so much high
pride that there's a separate memory layer for every lm claude uses something else claude and codex
let's say uses a similar path while there are multiple frameworks mem zero zepp letter super
memory which are very opinionated based on the research they have done and they have made their
## [14:00]
systems like that each of them is trying to solve the same problem that it should be able to you
know give out the best information out there is to a particular agent based on the time based on you
know these multiple interactions a user have now if we talk about a human right let's let's go back to
the very basics let me open our texcalidraw tool so let's start with three things what did you eat in
lunch what is the value of pi and the other one would be how did you
## [14:30]
learn to ride a bicycle right each of these questions when asked to a human click something
right what did you eat for lunch let's say i ate some burrito what is the value of pi it's 3.141
whatever that is right you can continue it however much you remember and then there's something how
did you learn to ride bicycle which we do not exactly know how to articulate that information but
we do know that you know that that's some stuff happened and that's how we learned to ride bicycle
## [15:00]
we can connect that directly to three terms which basically are three types of different memories we as a
human face or we as a human have to deal with one is episodic memory one is semantic memory the
another one is procedural memory what is episodic memory these are based on the events what did i
eat for lunch when did where did i go last summer you know what do i when is my class so these are
based on the events i ate something for lunch that was an event right i went to whatever goa last summer
that is also an event and this is what episodic memory is semantic memory is about facts or you know
facts or pointers that we have to remember that you know your roll number is this the value of pi is this this
## [15:30]
this is how multiplication works all these different facts and we can semantically in our brain in our
head go over these facts since these are you know stored information they never change these are
constants while they're episodic they change based on the events now another one is procedural which
which you can also consider as skills right these are the things you learn you reinforce after doing
different different sort of stuff and finally you know them you know at the back of your hand
it can be whatever riding a bicycle learning how to type fast learning how to code and all that stuff
these directly relate to our skill these are the three types of memory human deals with
## [16:00]
so i'll get back to the questions in a second but yeah these are the three types of memory episodic
semantic and procedural so now let's look how our human memory pipeline look like we have continuous
input stream right we are in continuous input stream in every point of our life there's some noise that's
coming to my ear right now there's some light that i can see this laptop i can feel so we have
continuous input stream then we have a sensory filter like the noise coming from my window i do i drop that
noise it comes to my ear since it's of no use to me it's get dropped it's get filtered out and only
## [16:30]
very few things goes past that stage so this sensory filter is the biggest row or is the biggest filter
that you know removes out a lot of information that goes into our brain and you know we start making
different memories from it so that is the first stage that happened we have a continuous we all have
a continuous input stream and intuitively our body is able to filter a lot of it out the thing that
goes in now gets classified into short-term memory and long-term memory short-term memory are you know
things that you just need to remember for let's say 10 minutes 20 minutes 30 minutes and then there's no need of them in your life
these are what's as what's known as short-term memory each long-term memory before becoming a long-term
## [17:00]
memory is a short-term memory when a short-term memory is reinforced you know is being used again
and again is being re-corrected again and again that's when after reinforcing after reinforcing of
short-term memory it becomes long-term memory and then long-term memory out of three times which we
have discussed one is episodic one is semantic one is procedural again episodic is one which deals with
all the events semantic is the one that deals with all the facts procedures are the habits or you
know skills you learned over time episodic is what happened to what happened that day what happened that time
cement is you know what is true what is the real value of this what is the fact value of this
and procedural is how do i cook this how do i cook this dish how do i ride a bicycle and these are the
## [17:30]
three types of memory three types of long-term memory we deal with there comes two more steps one is
consolidation now another one is forgetting each of these memory each of these long-term memory gets
consolidated right they get stained a bit when we learn new things they get updated or some things
get removed so that is consolidation and one other crucial part is forgetting the info that the memory
or info the facts whatever that is which we are not able to you know which are of no help or of no use to us
after a certain point of time we forget those facts and those do not you know stay in our memory
this is what our whole human memory pipeline you know you can debate on it you know this is not how
## [18:00]
it happens but this is to just give you a general sense of you know what memory is how us as a human
you know categorized into into different parts of it and how we can transfer this knowledge back to
agents since all of the things we're going to talk about somehow you know relates to this is built on top of
this so first we get some sensory information based on that sensory information we get all those
information comes into a working memory or short-term memory if that get reinforced in a short-term
memory that goes to become a long-term memory and this is what a three-stage pipeline of a human
learning or of human human memorization looks like do we understand that
## [18:30]
any questions chat is open let me answer a few questions before i go ahead
so working memory short-term active memory yeah they are both the same thing working memory is
## [19:00]
something that you know got into a system right now which needs to be remembered for some time
if if it only has to be for some time after it's working done the forgetting thing can you know rule
it out if that gets used again within the time you get used many times within that window or you know
over a certain period of time that's when it gets become what into a long-term memory consolidation
is basically an operation of these facts change changes in some of these long-term facts long-term
memory over time when you know you learn new things about them do not deal with working memory as
context window you know don't bring those things right now this is just to understand how these things
## [19:30]
or how but how a memory system works this is just to be don't bring this you know don't try to
map each of these blocks into some part of an lm or agent that's not something you have to do
any other question is the lm store all prompt given in hashed or encrypted for another text
design choice if you know obviously a design choice if you have to deal with security and you know a lot
of regulations hashing and making sure that you know that information does not go out making that
encrypted and all my text is what is being used currently
## [20:00]
i know lang chain lang graph mcp server and drag what should i think currently whatever harnesses
hardness engineering is one thing so you can try building your own hardness and then you know that
hardness can be transferred to an rl environment so i would say focus mostly on applied if on applied air
if you have learned a few frameworks that's good but you know try to make something out something out of
it good examples can be a hardness right so after open your shift right so there's a lot of harness tiny
## [20:30]
close and all that stuff you can try to make a harness which is opinion opinionated by you so you
are the you know you are the person who's writing the facts that you know this is how i want my system
to behave and you should have you know very clear thoughts about your opinions that you're going to
put into that system you know for this this reason i have picked this design choice this solves this
this solves this this also deals with this this this and this is how it's an addition to current
frameworks let's try to solve something like that so yeah we'll get into how lillam handles these but
this is just this is just to tell you that this is how a memory system works we have something we you
know rule out a lot of stuff from that lot of from that small stuff that we you know let enter our
## [21:00]
system some is used for a very short period of time if something is you know being persistently used
again and again and again being reinforced then that goes into our what weeper system long-term
memory gets divided into three things episodic semantic procedural then the other two loops
consolidation loop and forgetting loop keeps running so that's what a human memory pipeline would look like
now if i ask you that you know you are building an agent and by monday you have to ship memory in it
what is the first thing you will do what is the v0 version of memory you will try to push out this is
a question to you so chat is open if you have to you know let's say what today is saturday so by monday
## [21:30]
we have to enable memory in our agent what would you do
that is open memory.md so we'll try to so we'll create different okay so one set files one set db
create a dog for storing info okay okay yeah similar question someone said drag you have not heard the
first part of the class sorry for that and sad for you evaluating each one okay so creating a dog
## [22:00]
document right which seems very simple or you know at the first you would think about it it's not you
can't think of it as a very right idea it might work you know you can say like you know for a very
brief period of time i will manage by a single file or whatever number of files but is that the correct
way to go i think i suppose yeah maybe cloud code codex have message in open cloud do prefer this
they have they prefer storing memory in files memory.md cloud.md agents.md other things they
## [22:30]
deal with they load these files at the start of every session containing the info about either the
project or the user and then based on that info the composition starts with it it's a very simple
solution right which looks wrong if you if you know try to think about it but it's working at the scale
how is it working or you know let's see how these three different agents codex cloud code or
Hermes agents by news is dealing with it so anthropic and open ai kind of two very simple stuff very similar
stuff they have a cloud.md and agents.md which is either user return or you know we enter some stuff
into these files and based on these these gets loaded at the start of every session then they manage
## [23:00]
another part of memory which is known as memories memories folder in the root these stores you know
different type of memory that you know what failed what user reinforced what user told not to use and
all these type of different memories from these different conversations we had with these agents
news research or hardness agent thing which is going popular on twitter competitor to what open cloud they store two two files one is memory.md
which deal or which you know stores information about a particular project or thing they're working
on user.md is a thing that stores their memory or information about the user where does he live what
does he do how old he is what does he like how he prefaces code and what style does he like and all
## [23:30]
that info each of these have some you know they have put some hard caps on it so you know news research
or Hermes agents put a cap of 4kb so the files cannot be more than 4kb and tropic puts that no memory
file can be more than 200 lines and they also leave with warnings same with open ai they also have a 32kb of memory limit so all of these
agents which are working at very huge production scale do are using the very simplest form that we
will create files and in those files we you know somehow manage things and you know create different
## [24:00]
files for specific stuff to resolve specific stuff but this is the toys we're going to go with they
are not doing anything with embeddings vector storage or you know vector matching cell etc nothing
like that so nothing to deal with that here why because you know cloud is an agent whenever cloud
code or code is an agent prove that you know searching things via graph or tool calls is much
more reasonable in the llm era rather than creating vector dps for everything since you do not have to deal with
deal with the vector debugging embedding debugging and all and while giving you very much similar results
or even better since it you know can access a lot more info via tools and not just nothing
## [24:30]
cool so before so you know looks looks like that you know file system are working can you think of
the cases where these files that are things in cortex cloud code or Hermes agent fails what are the
points you know it fails at do these get updated after every llm session and who decides what should be
changed inside of so cloud.md agents.md are the user written files you can you know never want to change those and at
start of every session they are appended while the other memory the memory clode and you know codex
made by themselves so auto everything inside the memories folder those are the things you either
ask it to remember that you know for the next time make sure you remember this so it will create a
## [25:00]
memory about that naming the file directly so the main file clode agent clode.md or agent.md other one
who the user is in control while the other ones you know gets created by the agent itself based on the
stuff either you have said or based on the stuff it does think that you know it has auto decided right you
know this is being used again again rather than me going through the whole loop again and again i'll just you
remember what is a way of doing this cool so yeah one is that you know we don't there are infinite
memories we can store so a size limit is not does not look like the very right thing sometimes the
## [25:30]
semantic matching can mess right and there's no point of you know there's no portability and
temporary liberty so i cannot port portably use the same memory in my machine or on the cloud since the
memory or the files only lives on my machine it will not be available on the cloud so i will not be
able to share it with my team or use it on any other device so now let's discuss about each of these
failure modes cap is the biggest one i guess so clode says that you know my memory should be only of
200 lines after 201 lines i should either drop the first one or handle it somehow but the hard ceiling
is of about 200 lines what happens is that imagine you are on line 200 you ask it to create a new memory
## [26:00]
so that goes on to line 201 since the hard cap is of 200 it chooses to decide that you know i should
remove the earliest or the oldest memory which is one so it removes the one and make your 201 as the 200
but imagine if 200 uh if the first memory that we stored was the what the most important thing that
the project ever had and removing that in the next session the model you know would not know a major
part of the project that's a problem we have to deal with with the cap thing right so we understand why
cap is a problem now for cementing missing or you know it might be semantic is that you know imagine my
## [26:30]
memory is stored at you know running these bash scripts will start my training job but there's no
mention of training in these scripts so when i ask my agent how do i start training if he search or
if my agent grabs for training there's nothing he can find in memory since the memory contains the
script's name so there will be no match but if he looks you know at the file names of that cpt train.sh
it can clearly see by the intent that you know if i check what this file is doing it has trained in
its name it might be the thing that i'm looking for so if we are just looking substring and grapping
it would be absolute failure since it might not be able to find these things and such and so semantic miss
## [27:00]
is a failure mode now the third failure mode the temporal and portability we have talked about that
you know file is local so i cannot use it on cloud so that's one thing i cannot share it share my
memories with my team or my my team cannot access my memories the another thing is imagine you live in
delhi and after six months you move to bangalore both of these are in your agent memory what does your
agent use when you ask it where do you live was the earlier memory says the user live in delhi the later
memory says the user live in bangalore so there's this temporal problem we have to deal with
so let's see how do we deal with these problems and with as soon you know as we discuss how do we deal
## [27:30]
with problem a problem b problem c we'll be seeing you know what uh framework solves what another
framework solves and what another framework solves cool before we start and if let me check all clear
tools 85 any questions in the chat can you explain the first two problems again yeah so since cloud or
## [28:00]
anthropic has said that you know each memory or each memory file should not be more than 200 lines now
imagine if i ask it to create if i ask the agent to remember something new about me but that memory
file is already at 200 lines so now the new entry is on 201 line but since the file can only be 200 lines
it has to remove something what's the thing it can remove or the agent thinks that you know i should
remove the oldest memory which is the first one index and imagine that the first thing on the index is
the main thing or the main memory about the whole project removing that and adding the you know new
## [28:30]
memory on the last position the next time this file loads into our agents content it does not know you
know big part of our project since we removed that first line that is what the cap problem is the
another problem is cementing missing right so imagine in my memory this is stored as you know run these
files and the file name is that bash script cpt train.s and config/check10k.yaml but i ask the agent that you know how do i start
training it will search it will grab for train since there's it will grab for training right
there's no mention of training here there's no mention of job here training job nothing like that
so there would be no match to this so agent would either need to use a very huge amount of
## [29:00]
tool calls to finally come at this dash train.sh you know or it can you know search that or if it
has if it is able to search intently it will be able to see that you know cpt train.sh
this does will this does deal with some kind of training let me you know go in and check what kind of training it is dealing with
so that's you know sometimes i'm not saying every time or most of the time sometimes the agent can
miss or can have the semanticness while the cap problem should be very clear
yeah but someone said we can use the least use information so that's how you know yeah good point
you know we you might build a system that you know see how much time of memory is used
## [29:30]
or what is the account that every memory is used so we can remove that but okay let's discuss on this
so someone said that we can remove the least use information right what do you think about this
is this correct or is this or is there something we are forgetting with this
oh chat is open if you want to answer
looks correct okay let's see imagine we have 100 memories we have 100 memories at every at each index
## [30:00]
and we are also store count of how many time it is used right so now and let's say a cap is also 100 lines
now new memory come at line 101 but we can only have 100 lines
so we decide to remove least used correct so this is what someone suggested imagine we have a cap of 100
## [30:30]
lines on our memory our new memory comes in so we have to remove something the thing we have to remove
is decided that you know we should use the we should remove the least used memory and since we are storing
count of everything we can do that but let's see what's the problem with it imagine i'm working on a
project and i have a memory which you know deals with you reading my database and updating a dashboard
somewhere i do that once or you know twice every month and let's right since i do that twice per month
the count of it in a month would be two the other memories might be used you know again and again that you
## [31:00]
know this is how user prefaces code this is how he prefaces naming naming but the memory the memory with
count two is it really least relevant
is it really least relevant what do you think
no right so we cannot really say right that what if the memory is used very less remove it out because
it might be a crucial part of our software that is neat not being recalled again and again and again but
still sits to be a very core part of our what whatever that is do you get that do you get this so it might
## [31:30]
work in some cases or most cases but in stuff like this we have to somehow deal with this okay cool
cool coming back so those are the three three problems we deal with now let's see how we can
you know go on and learn about these different frameworks why why are we going from first principles
thinking from first principles so the first thought that comes is that you know let's say if not even comes
let's we just talk about let's just talk about what comes first so what if we give an lm its own memory
so we can ask them to manage its own memory how we treat context windows ram and external storage disk
## [32:00]
same as a computer operates right a computer is also doing the same thing the thing it needs the most
the thing you know it needs fast it keeps it in ram while the things or the apps that are not running it
they are on the disk so since they are not being used any information on the ram any any app on the ram
which has been there and not used for something is you know took out and sent into uh what disk and
some new process is started on ram similar stuff computers what if we treat what if we ask llm to
manage its own memory like that so the ram become the context window since context window is finite ram is
## [32:30]
finite right context window is where the most active part lives the part that you know gets into llm and
based on that what uh based on it what whatever response you get while this external store can be a
whole bunch of files project related different project related which is not relevant to the parent thing
they are working on and the llm decides what to keep in ram what to keep in disk right so what to keep
in context window and what not to keep in context window do we get this idea cool we get it 90 so
## [33:00]
an llm is managing its own memory and how is it managing it is able to either remove something from
the context window or add something from outer store to the context window since it can do it
it can easily manage its own memory it has you know we have given it some function to manage its memory
you know this is just to show how in ram versus in context window and external memory looks like which
is very similar manages program memory manages contact window this is what our computer works like and
this is what our llm you know decides to our llm managing memory would look like ram is very
ram is mapped out to context window disk is mapped out to external window cool this is sorry this was an
## [33:30]
idea by researchers at uc barclay in 2023 the paper was named as memgpt and it has these three tiers one was
core the other was recall now there was third was archival core are the things that are act always
loaded to the agent's memory recall are the things which sits in the ram right and can be searched
either by a graph or whatever tool it want to use the archival are the things which are there in the
disk but not currently active on the context window so if need he needs to awake or bring those to the
context window first and then use them out so these are the three tiers of this llm management or the
## [34:00]
memgpt paper which came out in 2023 this memgpt 2023 paper later in you know over the years came out to be the
startup by these by the same researchers which is known as letter so letter is very opinionated that
the llm should be able to manage its own memory llm is given different functions so it can call these
different things out so it can you know it can make choices to remove this part from context window
bring this part from disk to context window since because we have allowed the llm to do this because
we have allowed the llm to handle its own memory this becomes our llm management problem so we will
## [34:30]
either deal with a lot of problems with llm so first of all our llm need to be you know smart enough to
understand what it is doing if not it will never be able to manage out so it this it needs some you
know better models than other so since it is since it is managing its own memory it do need you know
lllm or underlying model which can understand what is it doing this is very opinionated the most
opinionated design in the framework i would say since they are allowing they are allowing llm to manage
its own memory by choosing what to keep in active memory what to keep in disk when to recall what and
they have defined these into three tiers do we get it do we get how letter a framework is
## [35:00]
okay so that was the first framework which is letter and the most opinionated i would say since they
are they did not make memory a part of agent or a part of what whatever part of an llm they made memory
very you know built into the agent so if you want to use letter you have to make sure that your whole
agent runtime is being you know being built on top of letter since it will in between conversations do use
## [35:30]
letter functions and whatever then comes the other fact or then comes the other point or other side
of things what if a separate system existed so i do not want my llm my current agent to handle these
old memory things what if i run a separate system which just you know reads my conversation and based
on that create facts new facts update facts right do you understand what's the second thing is about
first was that you know we are incorporating memory into the agent the second is what if we keep
agent and the second system separate the second system listens to my agent listens to my conversations
and based on what it is listening it either updates it you know it stores facts it update those facts
## [36:00]
facts it deletes facts and this is what a separate system would do so we have a memory system which
is running alongside our conversation we are having some some conversation and let's say cloud
code and cloud code is using the system so another system is running in the background which we are
not able to see but it is running it is looking over what conversations i'm having or what you
know chat i'm having with cloud code and based on that it is storing facts removing facts updating facts
based on the new information it is seeing from the chat i'm having with the cloud code it watches these
turns you know every turn it watches and based on that either it updates deletes add new info or you
## [36:30]
know just choose not to do nothing so this is the second design choice someone you know some framework
bent with it it does not uh interfere with the llm the main agent which is doing the project which is
working on the project it works as what you can say as an extension to it that you know you work i will
just see your work and based on your work i'll make facts about you and in the next turn i'll pass those
facts to you so whenever the next time starts all these new facts gets baked into the context window at start
this is what a separate system is doing huh cool so yeah the system has you know after every turn
## [37:00]
it sees the facts so it can choose between these four things either to add either it sees something
new so it decides to add that as a new memory or it sees you know something that is already there so
it updates an existing memory the third thing is that it deletes or invalidate the old things and you
know it can always do that you know i think for this fact there's nothing to do and it can let that
pass so these are the four decisions these this separate system can take now if we come back to the delhi
bangalore problem that the user lived in delhi the user lived in bangalore in this case imagine i
say that now i have moved to bangalore what this system would do is that you know rather than adding
## [37:30]
this as a new memory it will see that you know is there a memory existing like that oh the user lives
in delhi i should update that memory rather than adding a new one and then this system is able to
clearly tell me whenever i ask it where do i live it knows that you know if user lives in bangalore since
the delhi got updated to bangalore do we get that no the same example just moved to bangalore so it will compare that you know is this something is this completely new information so i'll store that as a new memory or new information
is there something existing or a place a user currently lives in oh yes in delhi so i'll add it in place i'll
update delhi to bangalore if there is nothing or you know it can switch to delete and etc do we get the
## [38:00]
second style do we get the second opinion opinionated design
cool 90 percent okay let me look at the questions
wouldn't that need a separate yeah yeah after every what after at each time what is what it is really
doing is right after each time it is passing that to a separate since this is a separate service it is
## [38:30]
running its own llm and this llm is then categorizing that you know either i have these four options
adding updating deleting and operation and i have the access to the current memory based on that i should
see said based on that i should see that you know this fact in this turn should this be added should
this be updated or is there no operation to perform for this fact no is basically no operation no operation
so this is basically what mem0 is mem0 is another uh what uh memory framework which is a separate
service that works alongside with your agent does not deal with you know getting into your agent and
## [39:00]
changing everything from the inside which is what letta prefers mem0 prefers that we will exist as a
separate service along with your agent we'll run in the background we'll update the facts in the
background and we'll you know run this as a separate service you know these are there but benchmark scores
we'll you know see what these different benchmarks of these stuff are so based on the different types of
conversation now based on the four different operations it can perform very different things
and the separate service can be uh the separate service is obviously a different lm which is
running behind the scenes making sure making decisions to you know what to do with the next
## [39:30]
fact what to do with the next fact what to do with the next fact do you get it is mem0 clear is letter clear
cool now comes the next thing memory as graph so in the just in previous slide i said that it can
update right so when i said the agent that i'm moving i have moved to bangalore it updated my memory
and changed delhi to bangalore that is that is what it has done right what if i asked the agent that
## [40:00]
you know where did i used to live last summer the agent only knows where i live currently since it
updated delhi in place to bangalore there's no existence of delhi in my memory in the agent's memory
right what would happen in this case or what would solve this is basically relationships
right our memories can be very related you know our memories can also have a relationship right
that you know for some time you lived here you do some event you got moved off you know whatever
whatever those relations may be so this concept is basically memory can be as well a graph
why because you know memory can memory is doing these three memory can do uh graph memory can do
## [40:30]
these different three different types of operation it can update the previous things right it can extend
the things extend the nodes or adding new information to a node and it can be nice stuff let's see how that happens
so imagine i based in delhi six months ago based in bangalore today so there's an obvious relationship
right that in the past i usually used to live but currently he lives in this framework did not delete
delhi or updated delhi to bangalore in place which the previous one did so it will be able to answer
where did i live six months ago it will be able to answer based on this graph relationship
the another one can be right the second operation can be i teach an ai course right and i prepare that
## [41:00]
weekly the ppt or whatever there's a direct relationship between them and it can also infer
new memory or new information from my memory so i teach an ai course i prefer minimalism so that
designs or the text should be very lean or very you know very simple it can infer that information
this information was never provided by me but looking at you know different relationships between
my memory it is able to infer this information out this is what super memory is super memory is a graph
memory a graph memory framework why graph memory framework because it can deal with these
## [41:30]
different types of relationship it can infer new knowledge based on the relationship
do we get super memory and can clearly see what this is and how the different framework
are working on the same idea of what how a human learns
cool 90 percent
so super memory is they built their own custom engine then they're not just a graph db which is
you know which whatever the did whatever based on top of a graph db they have their own custom engine
## [42:00]
which is allowing them to you know when to update a memory when to update a node when to update a
relationship when doing for new things so they have built their own custom engine which is
which is responsible for doing all these different operations since it is a graph we can traverse
based on the relationship it is you know definitely more complex than the other two that we have
discussed and it does not make sense for you to use it you know it will be an overkill for a very
small memory system but if you have to deal with the user's memory or different kind of things or different kinds of
age and different browsers this is when it makes sense when a lot of memories accumulate in a graph
it is very easy or it becomes very easy to you know see what connects to what and what new information
## [42:30]
can i infer based on these 100 different memories or 100 different information about the user there
might be a single thing that i can infer from these old things and at scale this is where super
memory starts to become you know starts to make a bit more sense then you know why and also you can
understand why it is an overkill for very small projects or very small memory retrieval why for inferring
knowledge or inferring inferring information from a bunch of different memories bunch of different facts it has
stored or you know it has made from all your interaction from your agent a agent b browser a browser b notion
or whatever do we get why and how super memory can be useful and why is it not useful before i get to
## [43:00]
questions where i just did the poll right let me look at the chat
we'll see what cloud and open air is doing how is it different than graph rag again rag we are not
dealing with embedding right so we discussed letter letter is allowing the llm to manage its own memory
## [43:30]
similar to how a computer manages its own memory in ram and rom it is allowing the allowing the llm
to manage its memory in context window and disk that you know what to keep in active memory and whatnot
the memzero guys prefer to run their memory system in parallel to our agent so they listen to our
conversations every time and based on that they choose to either update either add new information
delete information or you know do nothing while super memory also comes in and you know solves the
problem of relationship and you know this past event has happened you know this new event is a direct
relationship to that past event and i can be able to retrieve that past information as well and we can
also see why you know super memory or graph based memory might not be worth it for very small projects
## [44:00]
or very single agent type of thing but for multiple agent multiple you know sources of information this
starts to make sense because there's a lot of things we can infer based on the different you know
places of knowledge we are collecting it from
cool any questions in the chat before we move ahead
that is open
no question cool so that is how we cover relationships in our memory now what if what
## [44:30]
then what is the thing what do you think we are missing what does make a memory current
any question any idea on that
time okay someone mentioned the correct thing our agent or our memory currently does not have any point or
any understanding of time right it does not know when event a happened or you know what preceded event
a what you know succeeded succeeded event a it only knows that you know these events from if it is
## [45:00]
using a graph memory it can see you know these events are related but it does not know you know
what's the relationship you know it does not even know what the time of the event is right so what we
are currently missing is that's what time so what if our memory has time imagine i joined and imagine someone
joined anthropic in january and in october they left to start their own lab
and the question comes where did the user work last spring it cannot simply be solved by a relationship
because the relationship would be you know anthropic
## [45:30]
own lab and the relationship between them would be new work right or something like that
the relationship is not anywhere of time or anything like that right i might have said you
know yeah for the banglore one i might have said it wrongly but yeah
do we get it that why time is a problem
yeah in the delhi banglore one i said that you know graphdv would be able to resolve that but no
how graphdv would be able to resolve that is that yeah let me make it clear before it becomes a confusion
lives lives in delhi
## [46:00]
lives in
so the question was where
did the user live
last summer right and i said that you know it would know based on yeah but that was not the
correct thing since the relationship between them would be the work right it might be that my work
made me move from delhi to bangalore so you know work move or whatever the relation would be but
even this does not have so when i asked the agent where did the user live last summer
it can see that you know what is the current date when was the last summer let me check what memories
## [46:30]
do i have of the user user currently lives in bangalore but he moved to bangalore because of work
so the agent would be able to see you know what the relationship is so why the user moved to bangalore
and since the user has asked me where did i live last summer so it makes sense you know the agent can
reason okay oh they used to live in delhi but this graph relationship even does not deal with time
what would be in time how do we make memory deal with time
so people have to that you know we give it event start
## [47:00]
event and
this is what people you know ended up on our conversion on that you know with every node
if if talking about a graph db with every node which is you know effect
we can store these two metadata of when the event started and when the event ended or if the event
still running or you know we can include this metadata with every other memory or every other
framework that you know when this when did this even start and when this when did this event end or is
this event currently running so we can add time signatures right when did the event start when
did the event end what was the time of starting what was the time of ending if it is still running
so there's no time of end right so we can add these metadata and this will give up big jump so
## [47:30]
workset anthropic this all this memory workset anthropic would contain what our metadata which would be
that you know this event ended in october while workset onlab would contain a metadata which will
say that you know this event is not has not ended and is currently active so if i ask it where does the
user work it will check its active memory and see you know oh active memory user works its own lab
where they where did the user work last spring it will see that you know oh last spring this you
know spring was somewhere here so oh the user lived or user worked at anthropic when did the user
start the lab it can see you know when this when does the event when does the user stop working
## [48:00]
anthropic so it will get a clear date oh user started its own lab his own lab in october this is where
you know we are not deleting a memory but we are closing it out with a tag that you know this event ended
and this is when it ended do we get it by time and how do we sold time
cool 85 so for the people who don't understand the chat is open please ask me anything if here
## [48:30]
yeah not repeating you know go on our things already do we understand how do we make temporal ability
how do we give temporal ability to the agents and how this very very minor thing on the slide it was
written not metadata structure what does that mean let me go back not metadata structural you know this
is what it means so either you can store a metadata which is that you know along with a memory you would
keep another fact or what another list of string you know close date even start event end or you can keep them as a structure you know that
## [49:00]
you can make it very structural that you know this table or this file or this folder deals with the
events that are closed this file this folder deals with the events that are active and that is
basically what a structural thing is not it isn't this a security issue what the agent is running on your
local machine right and yeah for for the security thing so anthropic and or codex in some of the
countries the memory system of them is not allowed because of the local regulations there even on the
local machines just a side note but yeah isn't this a security issue might be if you're running it for you know
## [49:30]
user and you are orchestrating them but if like code codex runs on my machine or if i use mem zero and
run it on my project it is running for my project and you know i can choose to encrypt decrypt or whatever
that is and only keep or only keep the user's memory in a sandbox which i can never access so you can
do a whole lot of stuff for managing security please
no questions cool so we have also discussed you know we have also checked another point which is
now our agent now our agent can also deal with time but there's one more thing i think there's left right
## [50:00]
what if you know we keep and keep and keep going memory becomes some memory also becomes irrelevant
right how do we do forgetting because forgetting is not a bug it's a feature right
how do we deal with forgetting how do we do forgetting correctly imagine like exam tomorrow
and transform my attention this is something i have asked the agent today but six months later i asked
the agent that you know what do i usually study around finals this should not come because this is
not relevant this was relevant to only that day because my exam was tomorrow only then i needed this
example or only then i needed this answer of this but now after six months when i ask how do i study
## [50:30]
around my finals the other the above example or the above chat has nothing to deal with here or is if
if is that if there is anything to deal with the what importance of that is very low
since this memory is stale shouldn't this be removed and that is basically what forgetting is so how do we
we forget before i run i answer to see what how do we deal with any answer in the chat
your memory is in the local system that's why i said right that i cannot access memories of my
team or my team cannot access my memory is one of the uh point of failures we discussed right
## [51:00]
with these different framework we can take them to cloud and then we have to you know handle the
security ourselves they do not give us you know that you know we can also manage your security then
that becomes a simple engineering problem which you have to deal with right nothing extra fancy that we are doing
there but yeah how would we solve this since this information is stale this memory is stale now
when i ask it what do i usually study study around final i do need to you know i do not
need that above answer or whatever answer to that because that information is stale that should
have been forgotten how do i make something forget but also keeping it does not forget the wrong things
## [51:30]
the chat is open waiting for your answer
archive archive archive set in for expiry time okay so we somehow let's delete that info but what if the
point or threshold we have chosen to delete a certain file that you know if their account is less than
this or if they have you know been for more than one month three months six months we delete them
that can be an option so that can be option a option a
## [52:00]
for getting option a we decide
so yeah we decide a threshold and based on that we delete information so we get cool that can be one
thing but the problem with that is it can be uh it can be lossy because the threshold idea we have
## [52:30]
already discussed right this one it can be lossy we get it
so that is how you know that is what my counter is to option a that we can not just set a threshold
and we not delete out things option b or the other option is we can down wait what do i mean by that
we attach a day we attach a day a weight with memories and based on the the rules we have written
## [53:00]
the weight gets dropped down over it you know it gets dropped down
the memory is stale what do you prefer option a or option b
b b b b b b b b b b make sense right so that is what weight decays ah sorry that we'll come to later
but yeah oh no that is basically what weight decays with time we decay these things we decay stale
## [53:30]
memories their weights get down and down and down so even if the agent fetches those things it can
clearly see that you know the weight of this thing is clearly very down so i should not complete
completely base of my response on this on based on this information that i'm getting since the
weight of this information is very low this is basically known as memory decay and you know you can
decide with what factor you want to decay this thing and those are your higher decision of what rules
have you written to basically drop these drop the weights down so that you know and telling your
agent that you know this is what the weight attached to the memory is well no this is not a very new
idea this is something what happens in our brain as well right what time something which we have not
## [54:00]
dealt with for a long time you know we clearly do not make our new choices based on that thing
that is what we are you know ingesting in this agent as well so we can so deleting is lossy
so we can definitely down wait and also this is lossless because no information is removed right
the information is still there the agent can see if it wants to just that we see the weight as well
that you know this weight this weight means this this this that you know this is being there for
some time these are the rules for the weight decay and this is how you're taking weight so you can
choose you know with what factor we can decay or not this is basically what memory decay looks like
based on the different compressions so if we delete it this is what the compression looks like it
## [54:30]
gets completely zero but if you know use the down weight thing it gets down and down and down and
down then you know slowly moves but never touches zero similar to that and this is based on a very old idea
2023 it came back known as memory bank to basically dealing with the same problem that you know
as learning new things is feature for getting things is also feature is what the paper that will
and they came up that you know we should attach weights to different memory in our memory bank
and that weight decay should be you know a clear signal of whether to use this memory or how relevant
is this memory on our current system that is basically at high level not at a high level but why
## [55:00]
and how memory connects with us what is memory what are the different frameworks of memory what are the
you know different products that are using memory what choices do we have to make you know different
framework are based on different opinions what opinions do you match with and the opinions that
matches your gut is the one you go for if you want the realm to manage everything that is where you
choose data if you want a separate system and do not want the current agent or current system to
interfere with memory that is mem zero if you want to build for a lot of people across a lot of
platforms across a lot of relationships across across a lot of data the graph is the
sensible sensible thing to do there right now comes that you know with all these different frameworks we see that
## [55:30]
you know everyone says that we are the best super memory says that we are the best at all
uh everyone reports that you know 95 96 97 percent on the different evaluations so let's understand
what are these different evaluations we have seen these three very famous benchmarks on memory one
is locomo which is released by snapchat the other one is long memory well long memory well is basically
we pass them a very long conversation and based on that conversation at the end we ask the question that
happened in the conversation same way similar to that is one woman so based on these things we do so
memzero report that you know they are 91 on locomo zap reports that they're 95 of dmr super memory say
## [56:00]
we are you know first across everything so if i ask you what is being measured in all these benchmarks
so i'm saying i'm not you know i kind of hate these memory benchmarks because they are not doing
what they should actually do let me answer that what is happening is that you know
memory uls let's see transcript is still available at query time the system can research that retrieval
not memory consideration so i've written three lines here very much not understandable i believe right
## [56:30]
let me bring them here
so transcripts what these evaluations locomo convivents or long memory well they provide
a long long chunk of conversation between user whatever that is let's say one million token
and post that there are questions our agent has to answer from that chat now let's go at each point
## [57:00]
transcript still available at query time so the transcript you know whatever chat they have had or
whatever that one million chat i have that is always available to my agent right that is in the agent
so agent can you know always go back to that transcript and then search again and again and again so
it never needs you know remember things from the transcript what it is actually doing is it just
that it is retrieving the information that you know the question might be when
when did they go for dinner on these evaluation the agent is not exactly remembering the information
## [57:30]
from these benchmarks or from these one million long token in one million long character conversations
it sees the question where when did they go for dinner and it can since it has the access to the
transcript it can go and research and grab right grab for dinner since so and so and so it can reach to the
correct thing that is retrieval right that is not memory it is not recalling something it has learned
from the chat and that is what i think is a problem with these memory evaluations they are testing
something completely different which the memory is which has nothing to do with memory retrieval is
## [58:00]
dealing with search these are more of a search benchmark right we have we have given them a bunch of
data and from that data they are answering us what's the right thing so it becomes a needle in the
haystack kind of thing right which is in turns a retrieval evaluation a search evaluation and that is
basically what the problem with these memory evaluation is transcript being available every time so the system can
you know research and research and research making sure that you know the system is able to search better
not remember better do we get the problem
## [58:30]
okay 80 percent say yes okay it's increasing
so 85 percent say yes and 15 percent say so the people who are saying no please tell me in chat
what is the thing which made you say no i am saying that if why the evaluations are not a good thing
the current evaluation of memory are not exactly checking memory they are checking retrieval that's
what i said and for that i explained that you know they provide you a very long chunk of conversation
and based on that conversation they ask your agents different and different question but for these
## [59:00]
questions the agent has access to this transcript to this chat and it can search whenever it wants and
you know the problem then becomes rather than remembering to searching and that basically makes them a search benchmark
so they just give the updated memory file and our agent has to go through it no you know these benchmarks
are giving you a long conversation right based on that conversation they are asking you different
questions this becomes a search problem right oh no this is not what i only i realized or everyone in
the industry realizes but yeah there's no proper evaluation of memory that has been made yet so this is
a current problem that we're dealing with i'll tell you what you know that is what we are getting to what
## [59:30]
is the way to test memory but yeah this is not just me which ended up at this conclusion but general consensus in
the market if it's such you know are the memory benchmark good you will have the same thing cool
do we get it
cool 100 percent oh what should one do to solve this if you look at this is there something here if we solve
## [60:00]
that's also the whole problem of this memory benchmark i'd see i think there is transcript still available
at query time this is what if we solve we'll be able to have a very good memory benchmark so our agent
should not be able to you know go back to the transcript when it is when it has decided to go to
the question answering phase so if the agent agent uh agent gets the conversation
## [60:30]
that is it can take time to ingest once it decides to answer the benchmark question
it should no longer be able to access the transcript what do you think of this if we are able to do this
don't we somehow solve memory since for the time it is taking to you know not ingest memorize
## [61:00]
it can take time to memorize to create collect memories to create correct memories to make sure
that it is correct storing the correct information once i decide that you know now i have looked over
data i can i'm a bit confident to answer the questions that is when we should you know remove
the access that you know now you can no longer go back and search and you should be only able to
respond from the memory points that you created okay is this clear do we solve it let's see so this i
we call as no replay setup so this is what standard benchmarking is so we ingest question arrives and
## [61:30]
you know we are we have we have the access to the transcripts we start and retrieve the answer while
if we allow that if we don't allow the researching or the transcript we give it that uh composition it's
it takes the time to ingest and you know a scratch pad it can write thoughts on its memories on
different points on and then it only has that access to the memory it has written it can not update
anything and not read anything and now it can only answer from the things that have written since we
have stopped the excess of it that now you cannot go back and search we are checking that you know
how good it remember the fact and that is basically what our better memory benchmark it is do we get do
## [62:00]
we get why the current problem is and how do we solve the current problem and what is the main point
of that current problem is in memory evaluation
we have given that instruction to the agent that you know first we pass it the convolution we ask it
## [62:30]
now create a file scratch create a scratch pad
of your thoughts
keeping an account of everything you want to remember from these from this conversation
once it decides that now it has to go and answer the question we log this scratch pad
now the agent can only read what it has written which is basically
## [63:00]
which is what it decided to keep as this memory notes so now based on these memory notes
it is responding to the question questions rather than searching for searching slash scrapping
## [63:30]
over the whole transcript
understand now do you get it up now is that clear now
cool so this is basically what the problem in standard benchmark is making them more of a
retrieval benchmark and how we can somehow solve this this was proposed by nori play
other word at all a paper so we give it a one-pass ingest and a frozen scratch pad and we do not
allow it to you know go back to the transcript this is basically what a quick note on memory evaluation
## [64:00]
is of how these memory evaluations work they are basically a long chunk of big text and conversation
you know between two different users or multiple users or group chat and based on it we answer
ask it a lot of questions seeing you know how much of the memory it recalls how much of the information it recalls
cool so now let's correct now let's quickly look into you know how these three major things two
basically two major things cloud code and cortex handles memory we have discussed a quick uh you
know just about it earlier so let's just go over it quickly so cloud code maintains two kinds two
kinds of memory one is cloud.md and the second part is auto memory the files it you know automatically
creates and in there there are four types of it and we'll see what this on our side goal means
## [64:30]
so cloud.md is in our project root it contains the thing that we have written and in the dot cloud file
it you know stores these different find there are four types first is user specific memories second is the
feedback we have this feedback the agent got from the user third is the project based memories and
fourth is the reference based memory something which is you know not in the scope of this current
project or current root folder current root project but you know somehow connected to it that you know
use this website to get this information use this website to get that no some part of the code base
you can look from these this different project so these different references all of these memory
files are capped at 200 lines which is basically what cloud has chosen now these are loaded as soon as the new
## [65:00]
session starts so cloud.md is loaded as it is but these memory you know these four different files
different types of memory that cloud makes they are not exactly stored at this so what happens
is whenever cloud needs to be called it sends the file names since the file name is very descriptive
so it is like user feedback and then whatever the feedback was on user feedback response time
and the date dot md user feedback slow response date dot md whatever so the file name is very descriptive
and a one line description of what this file is these are sent to a sonet side call which cloud
## [65:30]
code calls on the backend and date on the response from this it finds it you know from all these memories
i have these are the five most you know five most matching ones which it found out after an llm call
then along with the cloud.md and the selected files from this memory which we did via sonet side call
is then given to the next session system prompt and this is basically what how cloud code runs its memory
only in md files do we get it there's no embeddings no vector like that
## [66:00]
20 90 says yes any questions here on cloud code memory
so cloud code has two kinds of memory one is cloud.md which is passed as it is at every session
the another one is auto-generated memory by cloud they are of four type user specific project
specific feedback specific and reference specific how so cloud.md is passed as it is in the system
realm but from the memory it auto generates we select top 5 or top 10 based on the whatever the
you know task is how are these selected they are not selected by any embeddings or anything
they're selected via a site call so cloud sends a site llm call which gives the name of the
## [66:30]
files along with the description and based on those things the sonet returns that you know these are
the most relevant files for this user's question and those gets added onto the context along with
the cloud.md and the system this is basically what cloud code memory architects look like cool
now comes to the codex thing very very similar stuff rather than cloud.md it maintains any agents.md
and the auto memory is the same thing so agents.md, agents.md, agents.md, agents.md they are always loaded
there's a 32 kilobyte cap on it but one different thing that codex and cloud code does is
## [67:00]
clodex you know in between the runs can update memory but what codex prefer is that you know when
the session ends and it's sitting idle that's when it extract the information from the previous chats
and merge those information down add those new information and update the memory.md file
this is what codex prefer it asynchronously updates memory based on the chats
merge different things create different things in the memory.md file
it updates these async while cloud you know can update in while running as well
this is the main differentiator if you can say between codex and cloud code memory architecture
this super memory is a completely different thing right super memory in general we know what super
memory is graph based memory you can either access it via the rest api use their mcp server or use
## [67:30]
the agent plugin so you can directly allow agent to see how to use cloud code or how to use super
memory and everything oh there's an smfs we'll see what an smfs is but yeah cool so i think yeah
super memory should not be here let me just rule it out i don't know how that stayed
do you will get the super memory but yeah this is how two major parts of cloud code and codex handles
memory now we can clearly see you know what different pattern of mem0 or zep that we didn't discuss
but it's the same thing it's a graph based thing so zep is not that popular as well i would rather keep
## [68:00]
this here yeah so we already know what the trade-offs and you know good things about them are cool
yeah same thing since these agents prefer grab rather than embedding stuff that is what they prefer
and for semantics you know the side is the sonnet side goal that it did to basically it passed the
name of the files and along with that one line description about every file and based on that
it's selected you know these are the most relevant things based on this context and that is how it's
## [68:30]
doing semantic mapping and from that it can you know go in and such things my graph all the different
memory files now one crucial thing or major thing not you know something new something very
new in this thing is that you memory is a very simple thing no major you know nothing hard here
in memory right my question is the new era is coming right let's say voice agents are emerging and are
gaining popularity very well how i am telling you that doing memory is a very hard thing for voice agent my
## [69:00]
question is why is memory a hard thing for voice agent can anybody answer let's think just think
on this memory is a very simple thing to do why is memory hard to do for voice agents format latency
okay someone said that latency let's say that latency format is another because it is wave
sound i don't know what that means fast response
## [69:30]
different format different format cool yeah so the major thing of which makes
major thing that makes voice memory hard for voice agent is latency
in a chat in chat based agent it's fine right if it grabs for one second or whatever
## [70:00]
but there's a window
invoice which is around 500 milliseconds this is the major problem there's a window of 500 milliseconds in
voice agents for the whole round trip right so there's multiple steps which happens right
we talk to a voice agent our conversation stops it converting to sorry one is first step is speech to text
## [70:30]
answering the user's question
retrieving memory
text to speech right this is basically what a voice agent looks like first the speech gets converted to text
it gets answered or you know along with the memory is used or refused it would be there and then again
after the response is created it gets back it gets converted back to the speech again and then the time
to first token to reach the time to time for the first token to reach the customer that is the whole round trip right
## [71:00]
in this this whole window is of 500 milliseconds and in there let's say the max
we can get for memory is 80 milliseconds or 100 milliseconds do you get the problem do you get why
it makes suddenly memory a hard problem for voice agents
## [71:30]
cool basically yeah that is what i've written here that the total round trip is around 500 to 800 milliseconds and the memory budget that we can allow is on up let's say 100 ms
a single network call is you know enough to take that much time so how do we deal with memory making
sure that you know we are retrieving the correct file the correct dot md file in that dot md file
we are correctly getting the correct index so a lot to delete it if you know look over it that you know
speech to text this memory chunk there's you know lm time to first token is 300 milliseconds and then text to
## [72:00]
speech in this is basically your whole round trip and in here is basically what time we have for the memory
and if we just do a simple vector db search it takes around 80 milliseconds to do that
basically yeah these are the solutions to it before the call starts right before the there's a time
window when you know whenever you go to chat gpt and start something it loads for some time makes
connect the web socket connection and in that time since that time you know is good enough time we can
ingest the user's memory that is one thing and then we can asynchronously write memory when the user is
## [72:30]
having the conversation in the background a background thread can be started which will read
you know which will which can write memory and you know update facts so that in the next run those can
be updated but yeah not a clear solution which it's so that is what makes this a very open problem
we can make a hot cache that you know these are the things that we can allow while the web socket is
setting up and can be always available the background retrieval is you know always ongoing we can
asynchronously when you know the chat is happening in the background we can load and in the next time
we can pass that information as well so these are some solutions to it i'm not sure but no other
## [73:00]
types of solutions there can be that's why i discussed the problem if you might have other
intuitions to make and solve this basically our new thing to develop a new thing to get into quickly
not where soon getting a lot of hype so might we start you know might be worth it to work on this
direction to get jobs and these companies these are the different ideas so we can maintain right
before the call starts we can load user profile the last call summary and the open issue that you have
if it's a sales but sales voice agent right in the background we can you know after every three to five
tons we can update memory asynchronously and we can also write memory as well i have also listed the
facial modes imagine an anonymous caller calls or our system is anonymous so there's no user memory
## [73:30]
to start with and you know what to do then and the cost is very high so you know every time you
have to expect something you have to run calls for that run lm for that so the course becomes also
very high so there's no you know complete solution to this problem this is a very open problem
based on how a person want to solve this and what would the next token our voice model model yeah it on
average they burn more than 10 times tokens than on text because of all these different formatting all these
different you know conversions and everything so we have already discussed this sensory thing short-term
long-term memory managers and core the human introduction cool cool cool i don't think anything
## [74:00]
left yeah so that is what yeah memory is not solved that is the highest outline there is no correct
solution for memory everyone uses somehow kind of a different solution you can try and make your
own memory solution i am happy to read out a few solutions if you feel free i am responding to everyone
or x so feel free to share me if you have an opinion of memory or how you would design a framework around
it but how you would solve this voice engine memory cool that is the class so i have not included this
collab since i know since i knew right this would take at least two hours to go through this all the
other parts so i'll try to make one collab if possible but yeah if not you are you can clearly see these
## [74:30]
different framework m0 is open source you can look out for super memory as well do we get any do we get
it the main thing is do we get the idea of memory do you now understand what memory is how
different opinions influence memory now we are open to questions if anybody has any questions 95 on the
poll please the chat is open now feel free to ask the questions or doubts you have
any questions
## [75:00]
memory is something we can say newest in the apply day i think
i've been asking for applied a contest for a long time yeah we have not able to decide you know what
the questions of that context context should be because there's no minute things you can have
if i will now you can can you dm me on twitter i'll be happy to chat with you on that
like i want to understand what type of questions do you want cool enough
## [75:30]
cool
any other question anyone i minster twitter is research 10x research 10x i'll share the slides cool
so latency is a bigger problem than noisy input yes
you you know there are a lot of ways to handle the noisy input you can clear out clear words you can
remove all punctuations you can remove out stop time so and it you know it cuts out a lot of noise
that you are talking about the problem becomes you know it is very hard to start these voice models at a
## [76:00]
scale so the inference and in the whole infly is the bigger problem
any other questions any other questions other than lecture any other any anything you are dealing with
how is memory managing chat interfaces like chat gpt so chat gpt basically does this
it it has a memory.md of what i user wants what i user prefers so that is a high level thing that gets
## [76:30]
ingested into every chat as it starts the other thing it does is that you know at the start of
every chat for the last 15 chat it passes the context of that as well so somebody of the past
15 chats as well that is basically what in the chat gpt.com that is what how is memory being used
one main file containing this user is this this is this working with this if you are working on
if you start you know this a project option in chat gpt as well you can start multiple projects
those projects will you know contain one more markdown file which would be containing every
information about those projects other than that for the last 15 chats the summary of those are
possible you can try to reverse engineer that i tried that i was able to get into that you know
## [77:00]
how did i get into it so you can basically it is very clear that it knows user specific stuff to
understand how many you know what memory or what previous chat it calls you can ask it to chat or
you're going to ask it to prompt or you ask or you prompt it in a way that checks that you know is
the information about my previous 10 chat available there and you know working on that reducing that
you will be able to understand it now up till certain up till 10 chats i believe it stores the memory or it
passes the summary of that as well and now if all the somebody stored in the memory doesn't make a
module consumer yeah it does so every session starts already loads with a pre-loaded context window
## [77:30]
sites uh i don't know of any sites mostly twitter has worked out for me so might work for you guys as well
how do we lower the token consumption in what case there's chrome caching that we can do
other than that what in what context are you asking that major chunk of it help so if you're working
on the same thing and again prompt caching is the main thing that solves token consumption of course as
## [78:00]
well other than that this depends on what in this term oracle has revoked oh yeah i have heard i heard
about that a few friends also face that but yeah not sure of what the companies are doing and so that you
know that also there's also a lot of doubts of what you know is big tech more comfortable than startups
i don't think that is true anymore all of them work very rapidly there's firing happening in everything
so you never know you know when when someone is getting fired or not even if the best engineers
## [78:30]
can get fired so yeah or you can definitely reach out to other people so you can check out a lot of
posts so after oracle revoke their offer a lot of people in startups are you know helping them get a
job or you know offer to help them an interview and everything then look over linkedin and twitter
linkedin and twitter are the only two things you can use for i would say for job other places might
work for someone but these are the two things i've hard work for a lot of people
## [79:00]
a lot a lot how much to dig deep someone asked the very right question how much to dig deep i try to
provide i'm first of all i'm trying to cover a breadth of topic in ai as well so from harness harness model
fit memory agents you know i'm trying to cover bread as much as i can you have to you are you know you
should be going very deep into the stuff you like i like harnesses a lot i like our environments a lot
so if you see right i study about them whenever i get them i love i am all so there's some rl paper that i'm
always looking onto since i like this i am always looking onto some different methods since i know i
## [79:30]
enjoy this so another method of reinforcement learning on policy distillation so i always you
know tinker with these different things i do not understand you know different things different
new things new research so i also read them out so there's you know it's a responsibility of you
to how much people you want how what things i mean the first question is what attracts you the
most and then it's like going deep into that as much as you can
the videos are more like you know making you aware of that these things exist and this is how it works
we can deep dive in anything you know is basically that you know looking over what design option they
## [80:00]
chose and coding is if you think of coding as the deep dive that is not true anymore coding anything
out is not deep diving it or deep diving it means you know it definitely correlates with it that if you
code out a product you will know how it works that is true yet that is true still but it does not mean
that you know you understand it deeply enough you might code out something the next week you might forget it
how to find unique one just you know make a lot i just let claude work on a few different projects
random ideas i drop into it where should we practice mem zero is open source i know that is i believe
## [80:30]
open source you can contribute there if you're interested in memory rl environments a lot of
starters are open source you can contribute there that you know you attempt to solve it directly the
contributors can the maintainers can see the effort you're putting in and that is one way to get a job
build one for reverse acts build building for what should be the next steps
go into multi-time environments from single-time environments to multi-time environments that should
that is what you should do next and then you should check the link of fly i shared that you know
different environments bounty and see one of the sold ones to see if you can build that
some of some of the next steps to follow
## [81:00]
who will handle the question rlms project idea try something you know rlms project idea
you can make a memory so you know you you can you can you let me see that the current memory benchmarks
are not the correct thing right they are checking the retrieval capability you can make a memory
environment which actually checks memory good idea good very good idea just recalled it is for everyone
memory environment you need to you know think of it very deeply what should it look like what would
## [81:30]
the actions be what would we evaluate and all that stuff cool with that and see you guys next week with
another topic but i will you know end up discussing with is it good to make games using rl relevant
depend good for learning i believe yeah but most of the making a benchmark is i would say a better
option but if you are really interested i build games as well when i was learning so for learning
it is very great but not using i mean yeah you can check yeah you can read about it cool i'll see
you guys next week bye-bye have a good night see you guys bye
## [82:00]
Thank you.
