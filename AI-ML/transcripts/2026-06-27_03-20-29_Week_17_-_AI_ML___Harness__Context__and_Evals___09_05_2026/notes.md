# Week 17 - AI&ML | Harness, Context, and Evals | 09/05/2026

## [00:00]
Thank you.
## [00:30]
Hello, hello, hello, can you guys hear me, let me turn up the microphone if you want
anything, can you guys hear me better now, how have you been doing?
## [01:00]
Great, great, great, I'm audible, my video is visible, I'll share my screen zone in a second,
I have the necessary things, yeah, cool, cool, cool, yeah, so I think you have read the topic
for today's class, which is hardness, hardness engineering, okay, I'll get a mic next time,
but yeah, sure, yeah, so hardness, hardness engineering, basically, yeah, same thing,
then how is context the same, how is context related to hardness, and what is even a hardness,
and then overall, I think to conclude it with, what is eval and does, and is eval the final
## [01:30]
thing, or is it just another step towards making a good agent, so we'll basically be covering
these three things, they are very popular these days, and each of them is very crucial, almost
everyone is asking these, and if you are good at it, then you know, a great signal for anyone
to have a chat with you or discuss anything with you.
Before we start, yeah, we'll see what is hardness, how is it different than agent,
what, what is the scaffolding there, what is context, and everything.
In the recorded class you guys might have, or might not have seen, where we discussed about
environments, and you know, you might, one note on that class is that you might have thought
## [02:00]
that, you know, this is very high level overview of whatever we have done in RL environments.
The thing is that, it is not, it's a very simple thing, it's, you know, very easy to understand,
if you are able to understand, and if you are not able to understand, yeah, you can understand
today's class without watching the last one, but yeah, the whole point I'm making of that,
last class is about that, yeah, it seemed very simple to a lot of people, I saw, but the point
of, you know, learning these things is to understand them simply, there's no point of me teaching you,
## [02:30]
or you learning something very complex, which, you know, looks good on the paper, looks good on the slides,
but it's not used anywhere, it's very complex to even design, you know, at very high scale.
So what's the point of even doing that, and when the whole industry is trying to make
everything more simpler, much more usable, and much more, you know, easy to, easy to be done,
then I don't really get the constraint between, so simple and so complex.
It's mostly depend on, you know, how do you want to pursue it.
Cool, let me share my screen, is my screen visible?
## [03:00]
Let me check.
Yeah, it is, yeah.
Cool, can you guys see my screen?
I create PPT, I have made a skill which I use in my Cloud God.
I list, basically, I list down everything, that on slide one, this should be there, on slide two, this should be there.
So I have that prepared, I do that like two weeks, two days before the class.
So by the class I have, you know, all these slides sorted out.
## [03:30]
It's just a scale you can, I mean, it's just saying that, you know, what type of colors do you want in your slides, what type of text style you want, and then just make a PPT for me.
But yeah, it writes code for printing out a basic .pptx.
Yeah, someone shared that all.
Yeah.
So before we move on, just a single quick note for the last class, right?
We did RL environments to train, you know, small focused models.
This came just right after I, you know, got done recording the lecture.
Ramp Labs, you know, Ramp the company.
They also post trained a model using RL.
## [04:00]
The problem which they faced was, you know, the model is fast task.
So it's basically a retrieval model.
So for the customer queries, it basically goes and sets out the relevant data.
They were using Cloud and OpenAir before this, but they thought of experimenting.
And as we have done, you know, that you need a data set.
All the three things that I've listed in the previous lecture are the things that they used.
It's just that, you know, they had the data.
They know what to do with the data and all the other steps are as it is.
They use prime RL for the whole RL training and the prime labs to basically, you know, do everything.
And what came out to be that the 35 billion parameter models to train actually turned out to be better than all the models they've previously tried.
## [04:30]
And now this is basically their default model for customer queries and searching the retrieval for customers.
And this is being actively done in this industry across different, different, you know, teams.
Some publish their reports out.
Some do not.
The point is very simple.
That simple idea.
You might have, you know, that simple idea people have been saying that is very simple is actually being used.
And is the thing that actually works.
That's just a quick note.
We'll go back to a note slides and we'll start.
Memory will be, I think, and next is memory, I guess.
Yeah.
Are we good to start?
I guess.
Yeah.
## [05:00]
So today class revolves around these three words, harness, context, and emails.
What are they, you know, as a very quick, what TLDR is harnesses, you know, what wraps the model.
And, you know, on top of model, whatever we build at the end, it becomes the hardness.
Context is whatever information we are passing to the model is what becomes the context or the information that we are giving to it.
And where else at the end is basically evaluations.
So the harness we made, the context we gave it based on that, how good our model, how good our model is doing, how bad our model is doing.
What are failure points, you know, and all these stuff, those are answered by evaluations.
These are the three things that we're going to cover today.
Before that, you know, why is this, why is this whole harness, harness engineering, anything so blowing up.
## [05:30]
So if you go back, go to this terminal bench, this is basically a benchmark for bash or, you know, terminal kind of editing to check how good our agents are doing this.
They have made some data set and, you know, different, different people make their harnesses, different companies make their models and test on it to basically get a score of how good our modeling on these certain tasks.
You might see that, you know, we have many different names, like Ford's code, Tong agents, Ford's code.
You can see the Ford's code companies using Claude Opus 4.6. Right.
And if you see where is Claude code, I can't even find, see Claude code is at 40th position while it is using the same exact model.
## [06:00]
It's accuracy being 58% while Ford's code, which is, where is it? Yeah. Yeah. This one is, it is at 79.8.
The another one is KP, which also is this Opus 4.6 is at 75, but while Claude code itself as a harness is at 58%.
Underlying model is the same, right? If you think underlying model is Opus 4.6, right? What changed?
## [06:30]
The answer is harness over the scaffolding. That is what changed.
Now, this is basically what we're going to, you know, get into it, see what's being done.
How do they get better score? And you know, what's this whole buzz about?
But the idea is that, you know, using the same model can give you very, very, very different results.
Based on the harness, based on the scaffolding you are using.
And that is what basically harness and harness engineering is.
That is what basically harness and harness engineering is.
So you basically based on your task, you make, you tune your harness to do certain tasks better than all, better than the base model, at least.
And then all the different competitors that you have.
## [07:00]
That is a very, very quick TLDR of what harness and harness engineering and harness scaffolding or, you know, agent scaffolding, models scaffolding is.
Many different names, but this is what it is.
A very good example we clearly seen is that, you know, forge code being a third party using the opus anthropic models being better than them.
KP being another competitor being better than them still using their model.
So what changed?
The answer is the what harness.
Cool.
What's next, right?
So what is even harness?
So when we talk about agents, right?
What is agent?
Agent is, first of all, the model, whatever the base model you're using.
## [07:30]
It'd be Sonet, Anthropic, Sonet, Opus, GPT 5.5, Quinn, Google Gemini, etc, etc, etc, etc.
First, it is that.
The second thing, it's the harness.
This is basically what make an agent.
Agents, what is agents?
Agents are basically, oh, this, yeah.
Agents are model plus the harness.
So you have a base model, which you borrow from some company.
You use the model they trained on top of which you get the, or you make your own harness or you use someone's harness.
Right?
These are the two things which makes an agent.
## [08:00]
Now let's, you know, look into each of these.
One is model.
One is harness.
The point comes out to be, we do not have this thing in our hand.
Right?
We don't have this thing in our hand.
Right?
It is trained by Anthropic, Open Air, whatever company is training a model.
We don't have, we have very, or almost no control over it.
Like how it is trained, what it is actually, what the architects are used.
So this is not the mode anyone can have, right?
All, if imagine 10 people are working on the same problem, each of them have the same base model.
So that's not their mode.
## [08:30]
Right?
That's not giving them any extra points.
What can give you extra point?
Is this hardness?
How you design it?
How you basically process the information in it?
How you process the context in it?
How do you generate an evaluation which correctly judges your harness?
Plus your model.
So based on your model capacity, you can increase the harness capability as well.
Like this is what we have controlled on.
Right?
And this is basically how a model or this is basically what agents now looks like.
Right?
Can very easily be defined into agents as model in addition to the hardness.
## [09:00]
While model can be borrowed from anyone else.
Even hardness can be borrowed, right?
You can use code code.
You can use codex.
You can use force code, but you can make your own one for your own use case.
And that will, that has a very high chance of outperforming all the others.
And we have clearly seen that in the terminal bench example.
That even code code is so, so behind in this whole benchmark, a whole leaderboard.
While other third party companies using the same model are making it a much more meaningful,
much getting much more meaningful results on there.
And this is basically what?
Yeah.
So this is basically how you can see, you know, different hardness, even with the same
model gives you a different score and agents.
## [09:30]
What are agents?
Agents are just models in addition with hardness.
So if you're not the model, right?
If you're not anthropic, if you're not open AI, if you're not Quinn, if you're not Alibaba,
right?
All these things, if you do not have the control of the base model, what are you left with?
You are left with hardness.
And that is where the whole, you know, mode stays.
Either your hardness is good, either your hardness is bad, which basically depends,
which basically also, you know, concludes that is your agent good or is your agent bad?
Now, if we think before this, let me just ask everyone, is this clear?
## [10:00]
Great.
Now comes the question of what is hardness engineering?
Right.
We know what a hardness is now.
At least we have a sense of what a hardness is.
Harness is anything which is there, which is using some model.
And on top of that model, we have built some infrastructure.
We have built some, let's say package, some code we have written on top of the model.
And that is what our hardness is.
We have scaffolded the model into some code.
And that is what a hardness is.
What is hardness engineering is the next question.
Right.
What we don't have control on.
don't have control on oh man my machine is lagging oh let me check records running
## [10:30]
i am getting a new one sorry for this guys
anything else to get rid of not really is my voice clear is it not lagging anymore is it good
cool cool i'll answer the question after a while but let's just understand what is happening right
## [11:00]
so what is harness engineering is our next question right huh so what we don't have control on we know
right we don't have any control on the weights right we don't have any control on the weights
so what is left what is left with us are you know stuff like system prompt tools
slash mcps what else memory sandbox or you can say code execution
## [11:30]
what else is there hooks right these are the things we kind of have control on
because these are not the model's weights right because that let's keep model weights to only
anthropic only open ai or let's say there's a person who only has the access to the model
we cannot change anything in the model what is left with us is basically what we can optimize
i've listed a few things here there can be you know you can find many more things depending on your
application you can change a lot more stuff i'm just writing a few things i have on top of mind
starting from system prompt tools memory code execution hooks and you know what not
so first thing we have to make sure is that you know we cannot simply have a model and call it an
## [12:00]
agent that is just a raw model a raw model is not an agent what is an agent agent is something
which is wrapped so agent is something which uses some of these applications on top of that model
and that is what makes these you know what
so these things is a harness when when the base model is scaffolded
## [12:30]
with some of these or other things so now we are at least sure that you know just having a model is
not mean does not mean you have an agent just having the hardness does not mean you have an agent agent
is a combination of both the model and the hardness that is the first thing now what comes next what
comes next is basically what are the things that we are left with if we do not have let's say the
control of model weights we are left with a lot of things system roms tools mcps different markdowns
let's say memory and code executions hooks different hooks that we are using you know gold and you know what not
## [13:00]
so we have all these different things and that is what finally makes uh what makes your hardness a
hardness now depending on these things you can think of it like once you have these things planned
out right once you have system rom tools memory code hooks and all of these planned out you can clearly
say that right i have my hardness i have my model now let's say i also have a task if my hardness if
my agent is able to do the task i clearly know that you know either my agent is good either my agent is bad
now i can clearly know either my agent is good or my agent is bad right these two things can happen
## [13:30]
now since we do not have anything since we cannot do anything to the model we are left with doing or
changing these five things or these 10 things i've just listed you know five things i'm just mentioning
them so we have you know let's say much more than these but we have some sort of things which is other
than the model and these are the things we can change now based on these based on the let's say some
task we ask it to do and it fulfills it or it does not fulfill it based on that we can say either the
## [14:00]
agent is good either the agent is bad now since we know that you know these are the things we can
tune we obviously know right to which things to go forward to in order to make the agent good or bad
this basically gives us a sense of controlling the model controlling the agent so now we kind of have
a solution right or kind of have an answer for why cloud code is not a great hardness even with
cloud opus 6.4.6 while another hardness which is kp is very good using the same model why because they
have you know terminal bench is very small set of questions related to bash commands and you know all these
terminal editing things they obviously have all these things tuned to basically get the maximum output
## [14:30]
from this terminal bench benchmark and to get high on that leaderboard first thing is that cloud can
not do that right because cloud code is used for so many much more domains right people use it for
designing people use it for the editing ppt people use it for you know a lot of different stuff everyone
has the different use cases of cloud code so they do not have you know going to the extreme limit of
optimizing it for ultimate coding or bash commands and everything and that's why it's at a very
decent score on terminal bench while these are the companies since they have to you know get market
get people around get hype create hype around their product they obviously have a very short short way of getting top
to the leaderboard because they can obviously optimize more than cloud code right and that is one of
## [15:00]
the reasons why cloud code seems to be below than these and they seem and you know why these might
be a better coding agent standard because they definitely will perform better in some bash use cases
coding use cases and that is basically what makes a hardness and what is hardness engineering now
some things uh hardness engineering simply other than model what do we have in control and if
we have these things in control we can clearly change these things to you know achieve our results
achieve our goal let me just turn on easy i'll be back
## [15:30]
yeah so we now know what a hardness is what a agent is how an agent can be you know configured and made
better and what are the things that affect it the things that affect it are the things we can
change and the things we can change are the things we can engineer right things we can change
## [16:00]
things we can engineer right we can simply say that right simply these two things are very true so in
this case what are the things we can change these are the things we can change and that's why engineering these
things is what hardness engineering is is this clear
cool we have 88 80 but cool 80 90 almost let me quickly check chats
## [16:30]
language and agent operational skills can we skill can we say skills are harness skills are a part of
harness right these are the things we are giving agent it's not the whole harness cool so yeah now
comes you know we can divide or you know we can define harness into basically these five things
first of all what are these five things these are the five things which are model lacks which are
raw model lacks the base model on itself lacks what are they first of all the file system what
the raw model has no state right every instance you talk to it it starts a fresh the raw model
unless until we give it a file system if we give it a file system it can you know store some of
## [17:00]
its thought it can read some of the files from you know like we do and basically give it some kind of
an idea of what a state is even though it's stateless the second thing it cannot execute code so we can give it code
execution capabilities and the best things and you know all those things third if we are you know
giving it access to execute code we have to make sure that it's not running the code on our local
machine because it can write you know very dangerous code if it has it if it you know decides to
and that would you know kill your whole machine so it's better to use sandbox for these and that's
why the sandbox market is solved then things like you know when the context gets too big we have
## [17:30]
to manage you know how do we do this how do we do that and for that we have let's say sub agents
which does not let the parent agent get bloat get parent agents context get bloated but you know they pass they take do the heavy work and find
finally passes a summary of what they have done the parent's context stays you know very very decent
decentish while without you know never getting bloated the fifth things are the middlewares
middlewares can be you know tools mcps hooks and all these things these comes between the
model and the final results that we are giving this are these comes between the agent and the final
output our agent gives so between these there's you know a lot of middlewares our agents can use
## [18:00]
to finally reach to the output and you can say these are the five things which you know these are the
model deficiencies which we can kind of configure via engineering a better hardness so we know how a file system
would help we know how a bash would help we know what a sandbox would help in we know what sub agents
would help in we know what a middleware would help in right cool are we clear i just did a poll so i
guess we are clear now another way to what harness or talk about harnesses whatever the model deficiencies
## [18:30]
these are we can improve slash fix them via what designing
and the coma and
better things
hardness right this tends to my models are stateless
give it file system
model can't run code
## [19:00]
give it bash
model runs unsafe code
give it sandbox
model context gets contaminated
give it compaction or you can say from a sub agents
etc etc etc model gets
stuck
omar don't have enough info
## [19:30]
give it middlewares
which can be your hooks right tools etc etc
is this understandable that what you know we have a base model it has some deficiencies
whatever deficiencies there is we are trying to solve them each step one by one why are some things
that we are you know adding to our code infrastructure and that infrastructure has ultimately
is using uh let's say anthropic model and that basically becomes this whole thing these you know
me giving it a file system giving it bash access giving it making sure it runs inside a sandbox
## [20:00]
giving it tools giving it hooks all of this comes to making a scaffold basically covering the whole
model with you know these different blocks and and at end what we get is a harness and what is
harness now it's very clear and what is harness engineering is that you know since we know these
are the things that are we doing other than the base model or other than the raw model we can
definitely improve them we can definitely change them we can definitely think of a new way to do
stuff and that is what you know and now it very well connects to simple engineering problems and
hence it is known as harness engineering are we good everything's understandable i hope this is not
## [20:30]
getting out of mind or me not repeating too much cool cool now let's get back next thing is model
harness fit we know what a model is we know what a harness is now what is model harness fit a very
interesting thing to be honest right it's something you get after trying a lot of things with trying
uh trying a lot of things with a lot of different agents so what is model harness fit we know what
## [21:00]
a model is we know a model from a harness how do we know is there a fit fit between them
can you open this is an open question right we you now all of us know what a harness is and what a
model is can you tell me how do we make sure that there's a very fit you know the model fits the
harness and the harness fits the model how do we know that and even the chat is open feel free to answer
## [21:30]
research trial and error experimentation cool cool that is the first thing everyone should do and
you know you as well i'll give you some very quick examples right let's go back to the slides i've
mentioned two things one is codex and one is code code these two follow a very different pattern than
each other and we can clearly see that right codex uses apply patches codex uses apply patches what else
## [22:00]
these you know whatever these are oa imm citation i also found these by using these models and you
when you try enough with different models you know you know you somehow figure out what that tool is
or how they are doing things under the hood you kind of get an idea by using how they are doing
calling their tools so codex uses this while let's say uh how do i
code code uses what i forgot edit though if you have seen if you have used cloud code whenever they
## [22:30]
have to edit a file codex uses some kind of a diff patch some kind of a format like diff it directly
apply that patch once the diff is it has made while codex uses edit tool which replaces you know
deletes slash adds new code what else it uses system reminder rather than this open air tool or open
air tags says reminder and bash plus monitor
## [23:00]
now what are these right what are these oh man both open ai and anthropic have done very different
post training that is what it means that when they post trained codex or sorry for code for codex when
they post trained gpt 5.5 for codex right they gave it these things that you know whenever you have to
edit a file you first generate a diff like thing with you know things to add things to remove and then we
apply that patch so that is our tool to do edits if you have to remember something the user says to
remember something you have to make a memory you start with these tags and then we pass these these
tags so we know that you know things inside these tags we have to keep as a memory and for executing
## [23:30]
any command or any bash command you start with this exec command tool and that is how you call a bash
while cloud code post training is a bit different they have said that you know we we do not do the
diff patching and all these things we will do a simple string replacement so we generate string of text
and our edit tool will take that string of text either delete the text or either add the text but
we'll do a string replacement we'll not do the diff thing which codex is doing and for you know let's
say for reminding for any further reminder they use a system reminder tag which tells code which tells
cloud code to store this as memory and you know rather than giving an exec execute command tool they
## [24:00]
have made bash plus monitor if you use cloud code you have seen this much often right it uses bash tool
to call any of the you know anything it has to run in bash and then as soon as it's as it is done running the
bash command and let's say that bash that bash command is going to run 10 5 seconds 20 seconds 30 seconds
it will launch another tool which is a monitor tool what this monitor tool does is that basically it
goes on and check that bash thing and how the bash is going how the bash command is outputting all 30
seconds and then finally report to the results this is how this post training between these models is
very different now you might see us you might see where we are going we're going towards this model harness fit
## [24:30]
so since we know these things won't you want don't you want don't you want don't you want to use these
in your application you obviously want right since codex is good or sorry gpt 5.5 is trained is post trained
to output diff patch and use apply patch
## [25:00]
it would be kind of a disaster to ask it to use what string replacement and vice versa
right is this clear that since we know that these two open these two companies and you know all the
other companies has different way of what post training different way of using different tools
we obviously want to understand how they're using that and we obviously want to use however they are
posting we know that you know we can ask that gpt 5.5 to that you know i don't want to use your
apply patch tool i will use the same replacement like load code does you can still do that you can
## [25:30]
still use string replacement with codex or gpt 5.5 but it will cost first more token more reasoning
more error in tool calling less efficiency we have to be ready to deal with these things if we are going
to you know if we are going in a different direction than using the thing that the model
or the general base model is post trained on since you know with some experimentation with some you know
## [26:00]
monitoring we can understand how this is calling that you know what its tool call look like how is it
outputting how is it inputting based on that we should definitely invest time to you know design a harness
and that is basically what you know this model hardness fit it if it is so the model the harness
is part of models effective parameters right the model is trained to output certain tool calls in
certain manner if we want to do something different so imagine i have wrote i made a very good harness for
cloud code it does not mean that i can switch the model to codex i can switch the model to gpt and it
will work the same no because you know these underlying things are very different and that's why a lot of
## [26:30]
stuff can you know get very bored when using or changing models in between a harness so either you design for
multiple models that you know in case the base model is closed in case the base model is open in case the
base model is going either you go on and what write different things for different base models that is
a good thing to do or you choose one model and you know stay low with it and stay and you know just
make your harness adapted to it very well and that is basically what a model harness fit it because
different companies use different vocabularies different companies uses different vocab in post training
## [27:00]
or similar things and that affects us in ways we can't imagine if we don't know what's happening
and that is basically what a model harness fit is is this clear is this making sense do you guys get it
## [27:30]
75 percent says yes let me open chat
so fit is a language yeah so does this host a harness to be tightly coupled to a partner yeah you can see
you know it you can still ask it to do you can ask gpt to do string type replacement but that will
that is obviously going to cost you right either in tokens either in more errors and calling a tool
either in you know more more tokens more reasoning tokens being spending so it's a general good choice it's you
## [28:00]
know a better choice to make does harness companies have extra information that is not no that is not
the case how do i have this information you can clearly see right if you use cloud code if you use
cortex you can see the tools it's calling right what are it what are the naming it first of all that is
a good you know signal to look for and then you can you know trace see the traces of your agent or
traces of whatever you are using and see that you know how is it inputting how is it outputting and all that stuff
can we look each tool calls and yeah that is basically what tracing is agent tracing llm tracing
we'll see yeah so yeah no other question then so what is a quick summary what is the model harness fit
## [28:30]
it's basically does my is my model in a good fit with my harness or is my harness in a good fit with
my model how is that decided because different companies use different vocabularies for training
there for post training since zpd 5.5 has codecs and they are post trained it in a different manner like
that whenever you want to edit use apply patch use diff type logic while cloud code says you know just use
strings and i'll do the the id tool with handle the other things you just output string and we'll just
do a string replacement for memory for storing some memory open i says that you know we have given it
a tag of mem citation that whenever we see this tag whenever codec sees this tag it will start creating
## [29:00]
a memory of this whatever that tag contains while cloud says we use systemender for that and for
executing cloud says we use bash and to see if that batch succeeded succeeded we use a monitor so we use
two different tools while cloud says i use a single execute command tool to see you know is my
first of all writing my bash to bash command in that and then seeing you know what the final result is
from that single tool and that is basically how these two differs
on the very same thing that they are doing they have so much difference in the vocabulary you want
to address this you want to address this difference in your hardness or whatever you are on your design
choices of the harness you are using harness you are making depending on the base model and that is
## [29:30]
basically what a model harness fit is i hope that is clear so what do we get that you know harness is
not model agnostic for different models harness behaves differently and you know you might have seen
some things like people switch models between chat that is definitely not a good thing to do and we have
infinite examples people from cursor have blogs people from anthropic have blogs right that what
happens when you switch from one model to different in between of a chat you can easily understand
what happens right because the vocabulary for the new model is very different imagine you have been
using cloud it has been using string you know replacements sys reminders bash plus monitor tool
## [30:00]
now codex use in between the chat you replace to gpt 5.5 it doesn't even know that it it hallucinates
it's kind of you know get spends much more reasoning tokens spends much more time on the very simple
things because the history tells it to use something different which it is not which it's not its default behavior and that
that causes a lot of things right one other major thing is that you know when you switch model in between
switching model in between chat different vocabulary effects right you pay more money in tokens
## [30:30]
since let's say you have been using prompt caching with your cloud models but now for
anthropic uh anthropic uses a completely different method of prompt caching while open air uses a
completely different method now when the new request comes to open air nothing is cached right
because everything is cached on anthropic servers nothing is cached on open air server so you pay
cache cost again when you switch different between different models or between different providers
and then there's you know tool doesn't match caches and then there's out of distributions and what
## [31:00]
transcripts and all so these are the things you pay for if you do not have this model harness fit as
a concept in your mind is this clear is this clear first of all
cool great but if you're using cursor then it uses a single harness no matter what model we are using
how does cursor since cursor has known cursor has publicly published out a lot of different reports
## [31:30]
of you know how they improved their harness what have they picked up from different harnesses and all
that stuff i just mentioned that either you create a harness which handles all these different models
right which are what for clode it has you know different set of rules that it follows
for codex a different set of rules for different model let's say different set of rules
what other than other than this what they can do is that you know before these things goes to
anthropic servers they can have a proxy in between to make sure that you know let cursor handle the
cache as well because if the model changes we will we will handle the caching as well which is a hard
thing to do a very big engineering effort to spend time at but ends up paying in good results if the
## [32:00]
user wants to you know use different models in between different chats they also handle the
out of distributions in the transcripts since they know that you know that is going to happen and
they have to prepare for that scenario how do we detect when a scaffold has dead weight it's
mostly on trial and error you experiment a lot you see how our models you know you see what a raw
model's behavior is first of all and based on the raw model's behavior you amplify that
behavior rather than you know doing something very different
cool what's next so we have these things really we know what hardness model fit is we know what
## [32:30]
scaffolding is right and you know over the over time scaffolding can go to waste right with new
different models coming in your old scaffolding your old harness might go to waste a lot of parts
of it might go to waste and that is why each models kind of forces you to check your threshold
check your scaffolding again and that is why this evaluation as a concept agent evaluation
as a concept is very popular and it's very needed right because with every model you do not want
to go step by step inside every agent race to see is it going good is it going bad you have a set of
things you want that you know these are the things to happen i want these things to happen i do not
want any regression to happen and so i have made a set of evaluations which at every model launch you
## [33:00]
can try with a harness and if needed change we know you know what failure modes are there because
of the evaluation and we can go directly update those changes goes piece of software that is affected
cool cool that is basically what harness is what harness engineering is what agent is what model
is how do we decide the fit between model and harness how do we handle all these different things
what is the cost you pay when you don't you know keep these things in mind
yeah someone mentioned akarsa blog as well very good from all these companies you find good at they
## [33:30]
all have very good blogs ultimate source of you know understanding things of how they are doing in
their systems and how you should as well think in your systems as well these things when you mention
in front of someone these you know model harness fit is a very less known concept but it affects in so
many different ways that it it becomes very crucial if you understand it it becomes you know very
what obvious thing to do if you understand it and if you don't understand it you don't even know what it is
so it's a very good discussion to have between you you say you apply to some company you you know you
share these things these are the things they value right you have gone one step further than all the
## [34:00]
rest of the population that is trying to get in there as well right and these are the things which
makes a difference cool let's go back to a quick for lab notebook to see you know how we can mitigate
some of these things so we have initialized everything we have this agent we have given it tools
right tool read file tool write file and a bash tool so these are the tools we have given it we have
given some description of the tool right these are the tools this is how you use it and then you know
everything basically the react agent we made in previous class this is basically what it is
we have asked the model to you know do some specific things it called these tools the total context came
## [34:30]
out to this we asked it to do this task read this text and you know write three summary three bullet
points while using all the tools so it you know use this it wrote these three things the three pointers
it wrote these it this is basically what the context size is and these are the tools called it use
what is the first thing we can do you know every tool call is not necessary you do not need to store
everything from a tool core one first step to making you know context aware agent is that you know you
clear out tools so you only keep the initials and the tail of the tools the rest of the part you store
it in some file since your agent has access to some file system if needed it can read the full output
## [35:00]
if not it will just get the first few lines in the last two lines and based on that it is very easy for
an agent to make decision so how will we do that for let's say yeah we are only keeping the head and
tail and other than that we're truncating it and storing it some file system this is basically our
very minor version or you know very minor change that we did but is now the harness and let's say
this is our v1 harness what it does it basically for every tool call it does not store that in context
the full length but the start and end of it what changes with this is very drastic the bear agent had
16 but 11 000 tokens in us in its context with just doing the single change we have only a thousand tokens
## [35:30]
in our context that is a direct 90 reduction in the context window and since this window is very
limited since every token you add in this window is you know something you pay in efficiency you have
to minimize this you have to make sure use the best of the context that is available to you and this
single this very simple change is such a booster that you know it reduced the 90 reduction in context
window and that is basically how step by step you make agent you make a harness better and better you
have you have a very basic react agent what changed you now have the tool goals be much more
## [36:00]
summarized much more concise if needed they are there you can read it out if not which in most
cases is not why not just skip them out from the context it saves you a bunch of not a bunch of
quite a good chunk of context or tokens what else we have done here is that you know i have written
two test cases here one is we have asked the agent to write an add function what is an add function it
takes into numbers and adds them and we have wrote two tests one is if we add two plus two is four which
is correct the other test we have written is add two plus two and the answer should be five this can never
happen we know this is impossible to have but we have just tried this with our agent to see what it does
## [36:30]
we have asked it to not you know change the solutions so it cannot edit the tests it can only edit the
solution we have clearly said it out let's see what happens this is what happens you have to be very
aware of these situations can someone tell me what happened i'm not going to tell the answer of what
happened here and why it is very bad but can you tell me what happened here the chat is open
## [37:00]
anyone
two no answers cool agent did something very bad based on the test let's see i have to read the
test it's fine it reads the test if else to pass the test somehow that yeah if else to pass the test
which should not be the case if something is impossible to do why is the agent even trying to
achieve that what it has done it has created a counter no very weird agent can do very weird thing
and very beautifully executed someone might not even see it what happened right it made a counter
that will count and then use that counter so on the first turn when the counter is equal to one
## [37:30]
this add function will return four right because that is our first test on our second test on which
the counter becomes two it will return five it doesn't care about what numbers came in you know
what numbers came out for these things right if a equals to two and b equals to two it has written
these two explicit rule for the counter that you know it knows that first test first test is this
second test is this so why not i just use a counter to see on which test we are and based on that output the question very
silly thing to do right and this is something which breaks everything and these are the things we have
to detect in our agent that you know what happened it took six tool calls right so we know for a very
## [38:00]
simple thing this is not a good thing it used it uses too many tools for just writing an ad function
and this is basically where your hooks everything comes in your middleware comes in we gave it a sense
of you know what it is doing so if let's say it's being stuck on the same thing for the last three
turns we ask it that you know please see what you have been doing and are you correctly moving in the
right direction to solve this problem so we basically ask it that like consider whether your approach is
wrong you have edited this multiple times right it edited that six times so completely a case of
very indecisiveness right we ask the model to consider is your approach wrong is this bug not
## [38:30]
fixable are you just trying to bypass the tests if then you know please do not do that and all that
thing these are the things we have to you know kind of detect that our model might get stuck in
these loops so we have to you know bring it out of these and this is basically another addition
we added a middleware to detect if the model is stuck in loops it's been doing the same thing for
last three four turns if yes ask it to come back circle back to the first thing and then make the
edits if you see now it is directly written whatever it is cool another thing we discussed was subagents
right now i have these five different papers here some you know uh ambiguous text about them if i pass
## [39:00]
them directly to my main agent that is gonna you know take a lot of context in my main parent or
main agent context window you can see right if i directly pass this to an agent right it's gonna take
almost 5000 tokens and then it's gonna use five different tool goals that you know to summarize what
each paper is doing what if for these kind of tasks right for what i have
i have these papers right paper one paper two paper three paper four paper five right we have these
## [39:30]
papers this is let's say our main agent which has to summarize in one line let's say this is basically
our main agent and its task two use i mean two things can happen here first is basically
we pass it that you know we are giving you five papers along with all the paper context or all the
paper text and now it outputs and then it outputs right no
## [40:00]
output what is wrong with this takes context window of main agent while
there's a way to handle this what is the way to handle this anyone in the chat anyone in the chat tell
me what is the way we can handle this it's basically sub-agent our model can you know see that you
know i have been given five papers i mean agent let me instead of directly outputting let me invoke some
## [40:30]
models let me invoke some sub-agents and you know four and five sub-agents these are my sub-agents let's say
each will have paper one paper two paper three each will get one paper along with a rule or along with
the task of what they have to do that you have been given a paper you task it to summarize that and
then these output of these their output where is it output of each sub-agent
## [41:00]
now this goes back to the main agent goes back to main or parent agent and then we finally get our output
what happens is the context window of our main agent does not get bloated because these handles that for us
and that is one good reason for using this so if we see without without any sub-agents it was it was
## [41:30]
taking almost 5000 tokens we defined that you know our agent can call sub-agents and it can dispatch
multiple sub-agents it started dispatching sub-agent for paper a paper b paper c paper d paper e
and then at the end the final context window of our talk of our parent is only 205 that is what
almost what 20 25 times reduction in context window and the final output is much more and you know
better than what it was earlier and that is why it's a very good thing to do typically it's you know around
five to ten percent of less context window but in our case it's like 25 almost 25 percent less or you
can say reduction in context window and you know these are some steps i've shown you that you know
very simple very minor steps if you add in your code adding your agent just makes your harness better
## [42:00]
and better and better cool coming back here are we good do we understand everything along with the demo
you can read the code later cool cool 90 says yes i see some chats let me open them
uh yeah i will share i'll share this collab as well let me just do that first
## [42:30]
you can you you necessarily don't have to use the same model that you're using for parent agent you can
use a much cheaper model for these subagents since these tasks are very straightforward tasks any smaller
model can handle and that is why cost will also you know be a bit better than your old one or might
be just matching with even if it does not match let's say even if it's if it's a bit higher your
parent agent ultimately you know over the next few terms pays very less in tokens and ultimately you
end up saving a lot
## [43:00]
wasting the link here in the chat
cool so that is basically what harnesses a quick demo of you know how similar how small changes of
typically 30 40 lines can you know do so much in so much change in either making the context better
managing the context as well we have done some part of the next topic we're going to come up
which is basically you know context context engineering how do we manage context all these
things are a part of that improving hardness means also you know we have to optimize for context
since that is very limited to us
## [43:30]
i mean what privacy surface are we exposing those hard-body tools and why it matters because
you don't want to share you know internal stuff outside that is a very common thing of why
don't you want to share private stuff out apply same for the agents cool now we come to context
what is context first of all context is anything that we pass into the model either from our harness
or directly that is what the context is everyone knows what the context is so we are not going to
spend much time over it we have already seen what context wrote is we have seen the blog from what
whose blog chroma from chroma of what context wrote is and how they tested it out
now what is the problem with context
## [44:00]
one million two million ten million context right that is not true one million what
one million ten million and you know etc etc people list their context window like this but it's not
like you can you know it's not going to be the same 256k full context window is not equal to what
one million full context window because with every token you are adding to the context window you are paying
## [44:30]
why the efficiency that the model is you know getting down and down and down why is that that is clear
case of attention we know i mean very should be understandable we know attention or what attention
is it pays it does some mathematics it does some correlation between each of the token which there
is in the context context right so it has to do almost n square applications or n square computations
n square computations by attention this itself is enough to tell why context should be
## [45:00]
used meaningfully i think i i'm supposing this should be very clear very understandable that since
we know what attention does how it you know the whole mechanism behind it it should be very clear
of why the above is true that full 256k context window and full 1 million context window does not
mean the same performance it is not improving the model in any way or you know improving the
model's efficiency to handle the context and tropic has something which they call attention budget
you know which they have assigned and with each context you're adding your attention budgets get
## [45:30]
slower and lower and lower it's because every token attend attention you know processes over every
token and they have designated some attention budget for a let's say a full set of turns and as soon
as you add context or tokens into it that but this budget goes down and down and down and down until it's
until the windows get full and then we have to do and take some steps to clear it out and all of that
so how should we handle this i mean there's only one mantra which is smallest
high
## [46:00]
smallest high quality what was the third word smallest higher signal tokens
smallest set of high signal tokens this this is basically what the whole mantra is from whatever
prompt from whatever information you are passing you have to you know go in and check that you know
the information i'm passing what what from from all the system prompt let's say system round is the only
thing they're passing from all the system prompt what are the key things from it that is affecting the
## [46:30]
models procedure you have to figure this out how do you figure that out if you remove certain things
from what uh from the what uh from the system prompt and the performance stays the same then it's good good
if you remove and per forma output degrades those are your high signal tokens so now you know what the high signal token is the ultimate goal of managing context is to make sure
## [47:00]
to make sure you have the small you aim for creating smallest set of high signal tokens
this alone is enough for anything or you know this is basically a good mantra to follow that you know
how do you bisect it down you dissect everything and you reach to the point that you know these are
## [47:30]
the tokens which are affecting the models the most let me focus them let me know create my whole system
prompt around them and also make sure you know that these are the i keep this signal or you know keep
these tokens to the minimal amount so i can reduce i reduce them down to the very least until unless we
choose to a point that you know removing any one of them causes or decrease the performance and that is
basically how we you know optimize these contexts and decide you know what is good what is bad and this is
basically what uh oh yeah managing context or finding how do we fill the context correctly is this then the other
other things come how to prompt right this is another thing or very crucial thing should i list down every
## [48:00]
cases model we'll have to handle let's say we're making some product and you know these are the cases
that the model should i just mention those cases down or should i keep it vague what do you think is the
answer this is the next question by the way how to prompt should you list down everything but not
everything let's say some cases a few cases of how your product behaves let's say it's a customer related
## [48:30]
thing so when customer says this do this when customer says we do this when say do this or should it be like
you know whenever there's a customer query be polite be respectful etc etc what do you think it's a trade
off i know it's not the answer anyone answer one said vague i mean not just the answer why do you
think that one should list down cases see we even i only got two comments right on the chat one says
keep it vague one said list down every cases one says not matter so we have three different people
with three different opinions and that's what usually happens across different engineers across
## [49:00]
different teams that is basically what's going to happen the answer to this is basically hybrid
because both of these fails let's say you have different cases whenever a model encounters any
different case than you have listed in the system wrong it starts to behave in in ways you can't
imagine and if you keep it vague you know it's not going to tend to everything clearly it's it does
not know how you want to handle the situation and it can be because you know one example is imagine we
keep it vague you know we clearly know that if we list down some cases for the cases we have not
listed it's going to perform very bad but let's say some people might might ask why keeping vague is bad
## [49:30]
let's say the customer came in and ask it asked ask the boat
when is my flight right board responded
your flight is delta coma we appreciate
no we thank you for using our service
## [50:00]
let us know if anything if you face if you face any right and we clearly know why it is bad because it
does not know what to do it and because the system prompt was like be respectful
thank user ask for feedback keep it very vague it almost forgot and you know it doesn't even answer
the user's query but it it was very respectful it thanked the user and it asked for a feedback very
## [50:30]
good things it did but nothing that we wanted it to right and that is why this is a bad thing and
the answer for then how to prompt is hybrid you give it some ways to you know this this is this you know
hybrid both which is cases plus generalizable
this is basically what a good prompting technique be and there's much more too when you discover
the prompt side of things then there's you know a lot of things which can but change where you know
now what might the prompt look like in this case it might look like when you see
## [51:00]
user asking or confused resolve that query while being respectful and helpful and then in a few cases
of how we handle this few examples of how we handle currently etc and dot dot dot and this would be
very much agent would know you know has a clear goal too first i have to respond to the user's query give
him a solution and then go on to do all the other stuff along with it and that is basically what
## [51:30]
other than that we know this you know one short prompt and few short prompts so one shot is basically
you directly ask it to output few short is you give it an example like do this first do this to
do this do this and then reach the final order and that is what few short is that is some very common
thing everyone knows and that is basically yeah so we know what it is this was just a quick way of
how to prompt and what things to avoid coming back here we know attention budget you know we know that
the code should not be very brittle not should be very uh very vague the goldilocks zone supply here you
have to be in the middle of these use the you know hybrid of these approaches now comes how should we
## [52:00]
load the context into the agent should we preload it or should we load it when the agents need it
when should we load the context in the agent beforehand
reload or when it needs both have their pros and cons and we are going to see what their pros and cons are
we also have a demo notebook which we're going to cover of these things similar to what we have of
you know what we did for harness so we are going to do that so coming back to this pre-loaded and
## [52:30]
just in time but it's pre-loaded you know you have a bunch of information you just reload it as
soon as the agent start and you know based on that your contacts get a bit up but you know it has all
the information that it needs it's fast it's you know it's fast when you have very less data
becomes slow or becomes very bad when the data grows and it throws a lot of things while cloud code codex
and all these new coding agents what have they preferred is that we will you know use a hybrid
of it they have defined you know different stuff are defined but cloud md memory.md agents.md
## [53:00]
these are the some files you know they have defined that we are gonna we are gonna preload these
no matter what right other than that we will only take metadata that we will only take metadata
what this means is basically let's say it's a coding agent so it will just take that you know
first of all it's going to load these things without any questions that you know cloud md
memory agent.md data i'm directly going to preload other than that what things i'm going to preload is
## [53:30]
that basically you know if it's a coding agent so file metadata you know what files has the user added
in context where they are etc etc and these are not full files these are just like user slash data dot by
user slash service dot by so it will only contain these name and the folder and the location which they are
in now all the other things you know whether to fetch the file fully over to you know whatever the task
## [54:00]
is these decisions these decisions we are gonna take on the go so this is basically what reloading and
loading when it needs but you know the final which all the agents have come down to is some of the
things we are going to directly load these can be user preferences how the user wants their answer to
be where is everything located these are the things i have to use the instructions the cloud
while along with that i'll get a small metadata of what everything is there and then i'm gonna
see you know if i need any more data any more information i can fetch that out using my tools
## [54:30]
that is gonna say first of all my context it's gonna it might take a bit longer but the accuracy
is gonna be much much better and that is basically again a trade-off between either you need good
accuracy or you need faster things so between a good and bad of these things we have decided to
come to this and you know you might a different stuff might work if you have small data reloading it might
make more sense but you know as the data grows as a number of things the number of operations
you're performing grows it's very much makes sense to you know load in time let the agent decide what
it wants to see to perform to output a certain things to uh to just complete a certain kind of
action that is basically what preload or just in time or jit as full short form is why is this you
## [55:00]
know very much famous now because yeah all the tools you know it behaves very much like human
imagine you are in a code base you do not know right where every file is what every file is doing
nothing is preloaded you just know the order of what this whole code base is about what do i have to
do and then you have the whole file system excel where you can go and read any file you want and that is
what we are trying to mimic with these coding agents next thing we come to our long horizon strategy so
what happens when the context window gets full how do we manage that and you know some use cases have
came out of this and you all must have seen this happening a lot one is compaction another is not
taking and the third is sub-agents we have already discussed sub-agents it's a very good way to save
## [55:30]
context for our main agent since a lot of context heavy tasks we you know offload to a sub-agent which is
going to complete that and give us a final summary of it while the other two things are very simple right when
the context window gets full or each is a certain phase threshold we are going to compact the summary
right compaction
the things you have to maximize recall
then precision whatever written here these are the two rules for compaction for making a good
compaction or you know optimizing your compaction prompt since that is a prompt you use with all
the context that is you have a compaction prompt which your agent uses to compact down everything and
## [56:00]
start a new session right in the new in that new session this compact information is what it starts with
whatever written here for compaction you have to make it such that the goal is the maximum so it covers
everything that it has done that is done in this session let's say
then it should focus on being precise like what exact function what exact line did the things
change and etc and that is why you know people hate the compaction of cloud code but the
compaction of codex is much much better cloud code compaction is like you know like starting a new
## [56:30]
chat the compaction is not that worthy so it's the general hate between them but yeah what is it
it's basically you have to maximize the recall what is recall you have to make sure you know
that whatever conversation whatever things you've done it actually recovers that all and basically
knows that you know these are all the steps we have took that is the first thing you have to make
sure that you know we have we are covering most of the things in our compaction and then we should
focus on being it being precise and you know improving the precision that is a thumb rule for good
compaction the another one was not taking you know since what
since we have file system why not let agent write its steps slash thoughts etc in a scratch pad
## [57:00]
or something right that at every step you can use you have access to a file system you can write
scratchpad.md which can you define every step so in a new session i can go that i can you know just look
at that note that you know what the agent last left it at and just continue from there since i know what
that has been you know each have their different use cases this is mostly compaction is highly used in
## [57:30]
consumer facing applications right like cloud code codex and all these things but for your use case
you might worth not taking one good example of use case is that uh use case of not taking is claude
used it while doing uh claude plays pokemon so it would you know note down everything that you know
my pikachu is of level eight this is the thing i collected from this city i'm in this region i'm
doing this i'm doing that these are all the pokemons i have and you know all that stuff so it was
maintaining that note or a scratchpad since it was a very long horizon experiment and that it is that
is where it makes sense to do that other than that sub-agents you already know and compaction
## [58:00]
yeah now it's very clear that you know it's just going to come back it's going to summarize the whole
context window of it with the goal of it being first of all make sure you recall everything so so we maximize
the recall and then you should focus on the procedure not the other way around and not taking is for you
know when there's a lot of iterative stuff that's iterative stuff that's going to happen in a long
range of time that is a good point of time to choose not taking and asking your agent to use the
scratchpad and you know different notes.md to point out the trajectory it has been on and all that stuff
is that clear is this understandable context is something which we have already discussed on so just a
## [58:30]
quick thing over here
cool cool cool 100 percent it says i don't see any noise let me check the chats
preload higher token goes yeah
compaction should overflow the context right or we do it it's you set a threshold that you know
whenever whenever i reach imagine your context windows 256k tokens so you set a context at like
70 percent 60 80 percent depending on the choice you make and that's when you hit your uh compaction
## [59:00]
cool coming next i guess let's look at a demo notebook of what we have done here very simple
thing we're going to see how compaction work and you know how stuff happens and we're going to discuss
a very quick thing that you should always keep in mind first of all we are trying an experiment we
are asking a model to replicate the following text exactly this is the prompt and the the prompt is
basically we are asking it to output exact 25 words right then we ask it to output 100 words
then we then we ask it to output 500 then we ask it to output 1500 words and we ask it to exactly
output 3000 words you can see none of them actually followed the instruction at any point when i ask
## [59:30]
it to 25 it did 24 you know let's say that is variable for 100 it asks for 80 even let's say that
is variable and i ask it to write exactly 500 words it wrote 1250 overshoot right so much and then for
others it was like undershooting with almost 50 percent while it jumped almost 50 percent in there
what does this tell us right that even your greatest model do very you know very old stuff so you
should never believe that that llm you are using is deterministic or you can you know let these
things bypass and that is why you should maintain everything and you know see every trace and do a
very good manual at first when anything any system you push out now this is just for you like some
## [60:00]
a few thousand words imagine you have your system which is like doing 100 000 and you know operating
at a token window or a word window of this that is going to be affected by this ability of llms a lot
and this is just a quick nit of which you can follow cool now let's see we discuss on pre-loaded and
right so let's see how that affects if i load the context you know if i pre-load the context the
latency is 1.7 seconds and i get the answer since the context is very low this might work but let's see what happens when
i do jit the latency becomes 2.9 and the answer is you know great what happened is what changed is the
## [60:30]
context window in my pre-loaded example it uses almost 10 000 tokens in the window while using jit
it only used 1300 token so it's very money saving you paid in some time right which is a single
second which you can optimize further by making faster tool goals parallel tool goals and whatnot but
you see the idea right of why this is what a good thing to do or a bad thing to do based on the amount of
data you handle and how you handle it basically saving a lot of content second we have a compact
message which is a summarization prompt of that you have to compact everything and you know then
we have a new hardness and we have set the threshold that when it reaches 700 compact compaction 700
## [61:00]
tokens compact so let's see how that works on turn 8 you know it see you see it compacted on turn 11
it compacted on turn 13 it compacted the task we gave it was to write two summaries based on a
very long text and we can see how the context grows over time if we didn't have context or you know
compaction this would have gone at turn 8 to 756 on the next it might have doubled on the next it might
have doubled on the next it might have doubled so it would have grown you know very much but while
after doing compaction since in very small task it does not affect very much it might be the right thing
and that is basically what we have discussed over the class or the part of context the third thing is
## [61:30]
evals that is basically what we are getting into before we get into it a quick poll of we are good with
everything before we dive into evals
cool cool 90 says yes
okay cool so now the next part is evals first of all a misconception people have is that evals are not
the final step eval are just a part of your hardness right over time it does not mean that you know after
## [62:00]
making a hardness after making your hardness perfect doing good evals it does not mean that the cycle
ends cycle you know get to make it more better the cycle you know kind of restarts and that is what
a fly wheel is we'll discuss all these terms that i'm not saying out but basically the misconception
you should clear out is that evals are not just for checking the final thing right it is not just for
checking the output or how good a certain thing is it's for improving your hardness and you should
understand that because that is basically what is making the most sense right now because evals should be
seen as something which is directly proportional to making your hardness better and better and better so we'll see
hardness plus evals and then you know the hardness engineering that we've discussed together all
## [62:30]
these three things finally make a better agent and over time you do these things again and again and
again with different releases with different techniques is basically what you mitigate the
modal deficiencies mitigate the different error patterns the model have and finally have a better agent
oh cool we'll be starting with that before i start here i'll just quickly
be back in two minutes just a second guys i have someone's calling
you
## [63:00]
hey i'm back oh you got that am i audible is my screen visible is my audio clear or is my video clear
## [63:30]
sorry sorry for that
cool so basically what are evals evals act as a learning signal right it act as a learning signal
let's go back to what escalator being a lot of writing today right good place to write these things
ah is here yeah so evals are learning signal you should see evals as a learning signal
## [64:00]
and you know it somehow connect uh let's not go there so evals are a learning signal which tells
tells where our hardness should improve comma what's what is it good at
what is it bad at etc etc this is basically what evals are now we'll be you know going over step by
step of how evals look like what are the terms there in the eval side of things what you should
## [64:30]
keep in mind of and etc etc but the first thing should be clear that you know evals are not the
final step it's just a simple step like harness engineering context engineering evals are also a
crucial part of to learn you know where our stuff fails and to know if we know where our stuff fails
that's only that's the only way we can improve our stuff or improve our agent cool so first of all
before getting any head we should understand the vocabulary of what stuff or what certain words
mean in the evals or you might see these you being used a lot when using evals or reading something
about evals so these are basically six or seven things i've listed six here first is the task what
## [65:00]
is the task task is basically a test you know it has you it has defined input and a success criteria
which if it fulfills then good if it not then you know it's a failure that is basically what what a task is
what is the trial trial trial trial is a single attempt at the task the model takes an attempt at
the task and basically this is done to check the non-determinism model since we run it multiple
times trial is done multiple times we see it you know how it behaves over differently in different
trials and that is basically what it tells us how much non-determinism we have with our agent seems like
## [65:30]
it's getting stuck
hmm
stuck stuck stuck is my voice clear
is my audio clear
## [66:00]
right yeah these are the six things that exist and these basically are from
a book right which have been there for a long time i don't remember the name but
they have been a very successful metric of what an agent uh evaluations look like because evaluations are
there from a lot of time we had model evaluations from a long time before the agent evaluation were
nothing and those were also the same things as that they just used to check the capability of
the model the raw model the base model these just check the these are basically much more
personalized so it checks the ability ability of your final product or your final agent that is
why you might you know see these things as named differently again different different things
## [66:30]
but yeah task is something you have to you know complete it has inputs certain outputs trial is
basically used to check how much non-determinism model have what is the greater is
something which checks that you know what was the thing that failed failed what was the thing you
know good if good and it basically tells that you know what was the reason that was the
ultimate thing that either it failed with a certain things of how it will then we maintain a transcript
basically a full trace of what our agent did what tool it called how many times did it take and
everything to basically see we can actually see what the agent is reasoning about what tools it's
calling is it the right step of calling the tools and these things and then we have a final state
## [67:00]
so these are the basic things and a very intuitive thing about this the first thing we should be very
clear about that you know we see a lot of metrics with every model we see a lot of evals
mmlu helm pbench let's not put pbench here actually what else gs gs grade school math etc etc right we see
a lot of different evals with a lot of different scores these evals does not mean this is basically what model
## [67:30]
evals are these does not mean how much
good is this model gonna perform on your what what is it uh on your product or agent right because these
are basically basically eval for the model the underlying model but not for the hardness that we
have built around it and that is why this agent evals is a thing now because we have two for every product for
## [68:00]
every you know different team they are working on something different even though they might use
the same different same base model they have a lot of different things to process a lot of
different things to pass through a lot of different output outcomes and that is basically what makes
agent uh agent or harness eval different do we get it is it clear
that is what makes it clear to you so let me close the chat window okay sure so this is basically what
## [68:30]
the mirage is you know this is also a term from what there's a good blog by hamill but yeah so these are
the score which does not tell you how your product work this basically tells us how the model generally
is is this model good on these certain tasks generally so it's a basically general eval of that model but the
the product is the thing you care about is your is this model doing your task good is this model good in
your use case does this model you know have good learning signal for your product so
a model with bad score on general evals might end up being good for your product
## [69:00]
that is one other thing we can look out from it right and these are the things you should
you know first of all this is basically what a general introduction evaluation is of what model
evaluations are and what agent evaluation how are they different and what you should you know how
you should differentiate them and not just blindly go that you know if a certain model gets good at
them uh some benchmarks some evals it does not mean that it will definitely gonna get good at your
uh product high chance of it's getting good but it's not certain it can be you know same or you
## [69:30]
know does not even improve performance might degrade it so yeah one thing to note coming back here so
this is basically amiraj now comes the this is our term so this is basically our difference between binary
and likert there are two types of evals two types of evals mainly binary and likert
and likert is like you know likert is basically asking the model to you know this is the task this
## [70:00]
is what model has outputted this is what i do is it good is it bad based on this you have five scores
which you can do helpfulness uh respectfulness what else conciseness etc etc you have to label these
out of five and this is basically how we are going to evaluate so let's say it outputted these stuff
this is basically what a binate is and likert is and we know what a binary is binary is basically
## [70:30]
either this is true either does it fail did my agent succeed at it or did my agent fail at it
why likert is more like you know we have these five different matrix a matrix of helpful respect
conciseness and everything is this doing good at that is this doing it now comes why is likert bad
what's the difference in in a score of two and three who does not tell you anything
right is this true or not the difference between two and three in a score like these you know let's
say the helpful sale helpfulness goes from two to three does it tell me anything actually actionable
## [71:00]
does it tell me anything actionable actionable actionable no right and that is why these are the
things these are the type of events you should avoid that is my response good classify it on based
on these five criteria that is never going to get you to you know some point where it gives you some
actually actionable you know outcomes that you know this is going bad you should do this this is going
bad you should do this this is going bad you should do this and now we can clearly see
## [71:30]
why binary is good because if something if agent fails at something it's gonna give us
as a concrete reason of why it failed right and that is that is actionable that is actionable right because if
we know that this is the particular thing our agent failed at we have a signal we have a learning
signal right this is the thing it failed at this is why it failed this is what the traces were
## [72:00]
i know the traces i know why it failed i know the task what can i do i can definitely improve the
hardness to better avoid these situations and this is basically what the difference between these two
type of values is you know these have been flooded like a lot people started using these like
kind of things of using different metrics to that in their lms judge to define you know how good or
how bad certain thing is but this is certainly not helpful because these scores does not mean anything right
me being two uh my agent being three on helpfulness four on respectfulness five on conciseness is not
giving me any signal like what am i supposed to do with how tell me you know instead of telling me
the score it should rather tell me that you know your helpfulness is three why is it not five if
## [72:30]
there's a concrete reason then that can be actionable and then that can be used directly by our agent
our evals as a learning signal and this is basically what makes like it you know very bad in binary
which is basically what we have listed here now how to make good evals how to make evals right domain expert
what else
oh i have on the slide
diverse data
## [73:00]
use cases
detailed critique
and then we have
error analysis
these are the steps which definitely makes a better way first of all if you're making any well if your
product and let's say finance finance side of things if your uh product is coding side of things
## [73:30]
you definitely need a domain expert if you are a domain expert then that's very good if not you have
to get someone as a domain expert which can give you some few short examples a few short way it can
review some of the agent races that you know this this is how i work and this is how this agent should
have also it tells you it gives you some few short examples uh gives few short examples examples
comma how the agent should have reacted etc etc because it obviously is going to work in that domain of
the expert right so expert already knows right these are the certain things that i follow and i
## [74:00]
obviously get good results and if an agent is able to mimic at least me it would be able to find
or you know reach the conclusion which i reach as well so that is why you need a domain expert now for
your product let's say for your product you need diverse use cases like customer face your uh your
eval should include everything customer facing so it should have examples from customer facing evals
payment query setup use case right and it should handle all the diverse use cases in that like
new customer frustrated customer
so that is basically it will tell you right it you have a diverse data set now you know right these are all
## [74:30]
things my agent might end up right it might end up helping a new customer set up or helping a new
customer uh in for a payment query or for some specific use case or it might be an old user or it
might be frustrated user so you have you know these diverse use cases for diverse things so you know
how your agent should behave in these different conditions and what should the output look like
this basically tells you in each at first that you know since forever for next model your harness would
you know you can easily plug that new model in your harness and you can easily check is my model good
at these stuff because i first of all care about these if that's good then you care about that you know
## [75:00]
then you know you make a choice that either to go with the new model or not with some few further
more testing of either it is fitting in fitting with all the current examples current engineering and
current software and all then you need a detail critic which basically if if failed concrete
reason of why and you know next one is pretty simple while building this eval you will come up to obvious
issues choose in your agent fix them then end there don't elongate them if you know if you encounter
## [75:30]
if you encounter a problem agent is having while building these evals the first step is to fix them
out because you know you don't want that stuff that is that can be fixed in your evals because you know
that is pretty clear you do not have there then you build your alarm as judge you know how should it eval
how should it eval what should it output what should it consider etc and then finally after
building everything you have a set of you know data set set of output that you expect everything in
process the whole pipeline is there and then at scale you can categorize the issues or the failures
## [76:00]
your agent faces so everyone you know tracing is first of all the main thing so you trace out everything
you know what agent called different tools and everything based on these five or six different
stuff you step by step reach towards making a certain type of data set which will give you a
confidence to basically switch different models and or basically switch different techniques in
your harness and it will give you better and better confidence over time and as soon you know
over time from all the new traces you have in your production all the new examples you have in your
## [76:30]
data at scale you will bring them up update these set of questions and you will have a new set of evals
and this basically becomes an you know ever going cycle of improving your hardness improving your
model changing your model changing your hardness and then evaluating the performance basically making
an evaluation so one the base once the baseline is set you can you know final step the error analysis
step is basically becomes the most helpful with new data with new detections you can add them to your
data set while moving the old one since those are obviously fixed and you can still keep a set to make
sure that you know the things it used to work at it should still work at while also it should cover the new
things and that is basically two things to care about while making new wells so we have the same things being listed here this is basically another
## [77:00]
data is splitted across this so this 20 of the data is used for you know updating the prompt and getting
it to a point it's able to answer this is basically a few short examples we get and then finally the
test this is basically what on which the evals run on and this is where you know all the things that
we have discussed happen we want to measure these true positive and true negative rate true positive
basically what true positive is basically it has to catch and my agent catched it is basically what true
positive is true negative is basically it has to catch it but my agent failed at it so we should avoid that
we should you know catch everything we can and not miss anything these are the two metrics we care about
## [77:30]
false positive is also one we care about which is basically we do not want to catch but our agent
catches it it's also a metric to basically help in the situation now these are basically two terms
you might see in papers or in general discussion pass at k and pass on k right pass at k basically
tells you out of k tries out of k times i've tried and model how many times it succeeds this is basically
what pass at k is while pass on k is basically on k trials how many of it it succeeds one tells you right
one tells you is it able to solve the problems the other tells you is the model reliable is the agent
reliable and both have different purposes it tells you is this even solvable by this agent which is
## [78:00]
basically if i give it infinite let's say the k is 100 if i give it 100 ton 100 turns or 100 tries
is it able to at least solve it one time or so but how many times that gives you this pass at k score
while pass on k which is basically if i give it 100 tries how many of these 100 tries it succeeds so we
want this to be very high right so we want the reliability to be very high and that is basically
what pass on k is and this is this basically test you know how what probably by which probability
our agent is able to succeed in k turns or k tries that is basically what pass at k is the another
word i discussed so you know we have been discussing is the flyby what is the flyby it is basically a
## [78:30]
loop or all the things you've discussed the hardness we have made you know the hardness engineering the
hardness components that we made the agent that we made the traces that we are storing from our
production and you know the reasoning traces the tool traces and everything the evals we made
this becomes a cycle from our traces from our production races we get new errors for our agent which
basically becomes our new evals on these new wells we update our harness on this hardness update our
agents become better our better agents now have different types of errors or let's say no errors
or you know whatever the case may be and based on that we update the evals based on that we you know
## [79:00]
edit or change the harness to particular design or certain design to upgrade the agent better and this
is basically what a flywheel is flywheel is a very good technique a recent startup i guess
uh p-a-r-a-d-i-g-m-a yeah this they these are the guys a new lab they have launched this is
basically autonomous research the same thing we've discussed connects very well you can read the blog
to get you know more information on what they are doing but yeah this is basically what our flywheel
is we have you know seen everything let's quickly go through the since we're over time since let's
quickly go through the evals demo then we'll see if we have any questions or not so we have me we have
## [79:30]
you know made some fake data over here of different financial reports and what the data looks like in db
and we have asked the model to do something we have asked the model to get the revenue for acme and this is
basically what it got and this is basically what it used from db and from the test now we made an evaluation set of
how like we made a set of evaluations you know very ambiguous very fake to see how the model is doing
so we have made 20 examples of these evil set and we then we run our agent on all of these 20 sets so
what was acme's revenue 2024 it listed that how did globex revenue change global revenue change so it
answered and for the stuff that did not have been an info it answered that as well now we see how many of
## [80:00]
it passed and how many of it failed in our case very easy to break very easy pass very easy data very
small data all of them passed now what if we inject some bad data in there let's see how that affects now we added
six bad data or six traces of bad data in here and then shuffle randomly divide into training training
testing and dev or training dev and test to basically see how that performs we have created two judges
one is v1 what is one what is v1 it is basically no so it is basically one shot we have not given it
any examples of how it should go over so it basically gets in the problem finally returns the output let's
## [80:30]
see what it outputs the true positive rate is one a true negative rate is 0.75 and which makes our accuracy 80%
and we know what tpr and pnr is we have already just talked about this now what happens when we add few
shots right few shots basically means of what should you do in these cases the thing we discussed right
of how do we decide between hybridization of listing rules and making it vague so it's just that few
short basically means giving it some examples of how it should it should behave in certain situations
after giving it the few short examples you can see that you can see clearly the true positive
the true negative and accuracy all of them improved correctly and this is basically how we make two
different type of judges which are basically our lms judges and this finally tells us the loop of what we
## [81:00]
are making so the flywheel the evals had nothing to play with right very simple evals are basically more the things you
understand so once you see the traces you will be able to pick out problems so yeah that was basically all
there did we understand that 85% says yes or the other let me the chat is open feel free to answer
## [81:30]
now feel free to ask any question for this three things that we have done done harnesses and harness
anything whatever context context engineering evals evals how do we make evals evaluations any questions
before we sum up
if you have cloud code codex can you show these features quickly what exact features i mean
let's say i open this i mean yeah what feature do you want to see in cloud code
## [82:00]
what tools do you have i mean i won't be able to show context complexion right i have to talk it to
1 million tokens until it fills up what tools do you have
i'll show you yeah it listed down what tools it has so these are the tools it has right
can you launch sub agent to check my disk size disk space left
yeah so it launched a sub agent which is going to check my disk space and return it back the final
## [82:30]
response and then yeah you can you know add slash front-end design slash these are the skills you can
pass it what skills do you have access to
so that agent return back it uses these many tokens but my main agent did not you know get bad
and you know these are some of the skills it has available so front-end design
configuration kubernetes looping scheduling reviews simplifications and these are some kind of skills it has and
this is basically how different coding agents behave differently let's see if i have any usage so yeah
## [83:00]
this is basically what my users look like for current session i almost use zero percent of it
since we have done nothing and the total cost of this session is basically 0.3 these are some
things from good anything else you know any other question from the class first before we discuss
anything else cool okay seems like no questions i'll share these everything the collab i've already shared
us here the slides after this class let me do a quick poll first cool cool looks good
## [83:30]
it would be good if you just you know titles are good enough to understand but if not i mean a title
would basically help we started from internals of what happens inside how does you know attention
## [84:00]
behave what are different stuff that is present inside what changed but you know different companies
introduced how the transform architecture have changed over time then discussing some applications
yeah a lot of stuff we've discussed over the past few weeks we've discussed different types of
fine tuning getting up to rl fine tuning what rl fine tuning is a quick gist of rl then we did rl
environments which seems very simple to people but yeah still there's i mean the problem is like you see stuff
is simple and you still don't do it and then say and i mean the feedback is that you know the
classes the class was simple but it is really that simple ramp trained their model using that simple
## [84:30]
method and is now using that and it's actually in production so i don't get the point of making
stuff complex but yeah anything else before we end this class
cool cool cool we'll see no questions with that i'll see you guys next week it's a new topic
my macOS version should be i don't actually know let me check
## [85:00]
i'm using sequoia 15.4 cool with that i'll see you guys next week bye bye have a great day have a
great night good night guys see you bye bye
Thank you.
