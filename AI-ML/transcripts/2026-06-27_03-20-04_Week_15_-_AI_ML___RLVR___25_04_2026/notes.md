# Week 15 - AI&ML | RLVR | 25/04/2026

## [00:00]
hello can you guys hear me let me turn up audio
okay hi hi hi hi can you guys see me can you guys hear me
## [00:30]
is the audio okay is the video okay
cool cool cool we'll start in a minute
waiting for anyone to join cool any questions we can answer before we start
feel free to start with questions you can take them and then dive into i think yeah so the context
for today's class would be you know the whole high behind reasoning models how did they come up
## [01:00]
right what was the i mean if you go back one year there was all these models coming out but none
of them was really different from each other until opening i dropped oven and that was like i remember
that time that was like you know mad things happening people going wild like same thing that's been
happening with mythos that was the same kind of you know thing that happened when oven open i dropped on
so we'll learn we'll try to see how it worked you know what did open air give us something that we
could work out from or if not or what happened i don't know how our reasoning is actually passed into
## [01:30]
these models cool i think some questions were like for these fine tuning class what can we learn from
them are they really helpful so that the answer for that is yes i have a friend who's building a
startup and you know for all the small applications like document summarization finding relevant things
from a document or you know any uploaded documents he instead of going for a model api has trained his own
models and has hosted them it costs him like you know close to free if not he would have paid some
money in api costs so these are the small things you know that either you can show up in your projects
if you're building something like that because people really want you know anyone can do something
## [02:00]
by throwing money at apis but at scale that you know starts to hurt when the scale of the products
so yeah those are the things you can add support you know different things you can do with you know these
fine tuning safety things and with reasoning you can you know go on and build a lot of rl environments
let me just open up
## [02:30]
just a second
cool so a lot of these things you can learn you know after these reasoning models and rl
environments you will learn that okay these are actually being used in the industry yeah i'll share my
screen sharing my screen sharing my screen share can you guys see it yeah like if you go here you can
see you know one company has posted out things it wants like you know it has it wants different rl
environments for these xr file crawl github vllm and you know all these different benchmarks
## [03:00]
and a lot of stuff and each are like two hundred dollars eight hundred dollars five hundred dollars
for completing any one of these and people have completed these they have you know submitted their
pull request they got the money out what was this this was just them you know reading about what
the thing is let's say mmlu what is that it's a benchmark for you know how good language models
perform on different languages across you know different tasks tasks and what they really wanted to do with
that is they wanted to build an rl environment around it in which the model can you know go in and play
around and start to learn that okay this is how i learn mmlu and after it has you know learned from
that environment it will be able to perform very much good on that particular environment and
what happens now that all these big companies the improvements they're getting are from just
## [03:30]
solely because they have so many people working on rl environments and a lot of startups are just
you know working for these big companies to just supply them the rl environments in order to
so that they can make them they so that they can use their these newer environments
for training their upcoming models and that's why no scores gets increased every time if you see yc
batch for this or the last batch many of them but you know startups who are just building rl
environments or you know providing rl services so this is the obvious thing that's currently working
in what companies wants so the people who are wondering what to do what not to do and just try
to put yourself out learn these things you know i can give you a starting point you wouldn't how sft
## [04:00]
works dpo works but what are these applications you know how you can start working on these what you
can do with sft now this is the stuff you can do with rlgrp that you're going to learn so just a note on that
cool so with that we start you know the whole hype begin back in 2024 september when o1 dropped before
then the models were you know just okay let's open up xcalidro pre-2024 models were fast not so accurate
## [04:30]
from a you prompt instantly it starts giving you answer right this is what this is what used to
happen in 2024 pre-2024 that there were different models from these companies gp3 gp4.5 you know gp4
cloud 3.5 cloud 3.6 on that and all of these models but none of them was really different if their
personality might have been different but there was no major difference across them because they were all
the same models you've trained them you know on the data which was available to you at the time at training
## [05:00]
and now they're just sitting there the problem goes in and from the training the answers come out and
that's what's happening first what happens is models now don't start to give answer instantly they wait
for my reason internally we all must have noticed this right now the scenario is a lot different
as soon as we submit a prompt it's not going to start answering you right it's going to take its time
before you can now i think i believe when opening i own release fun thing goes that they chose to
## [05:30]
not show the chain of thought or the reasoning that's going behind because they thought you know
people might reverse engineer that and find out how we did that but you know later it was released so
now i think all these companies do show some part of the cot which is chain of thought which is the
reasoning that goes behind when you prompt something and you know when it thinks internally before it
starts to output the actual answer so that starts to happen after let's say after no it starts to
happen post 2024 so for a year and a half i think yeah this reasoning error has been and it's known as
why the reason for this is test time scaling you know this is the new thing that got introduced
## [06:00]
after o1 and the name was test time scaling what was it it was that we give the model a lot of
gpu power while it's training right we give it so many resources but when we ask it for output we just
don't give that much gpu power this was what used to happen pre-2024 that you know they had
you have a model you train it with so many data so many you know resources gpus and whatnot but when
## [06:30]
you ask it something it's you know just a simple inference that your token goes in and it instantly
starts to give out the next token one by one and that used to happen what test time scaling is
is that let it reason oma spend more gpu power while inferencing this was the main idea of test
time scaling that okay while we are inferencing while we are waiting while we are asking the model to
## [07:00]
output the answer that's the time we should give it you know more power currently we are giving it
let's say zero so let's start increasing it and you know that's how it became a scaling and since
then it's been scaled so that now you know more power is given at inference time and training time
before test time scaling all people were you know very much into scaling laws are very true so they
just used to scale the data which means it simply means that uh no scaling laws simply means that
increasing the amount of resources it simply means this its performance is equal directly proportional to
## [07:30]
the resource you spend on it people figured it out very fast so new pre-2024 was just like you know
more data more gpus bigger models more data more gpus bigger models but this o1 or you know the opening
o1 introduced a new access what was this new access this was test time scaling what was that time scaling now
we know that it's like spending more time before answering and not starting to answer as soon as we get the
you know user's question it was you know more like how a human does how a human answers a question
how you answer a question you first have an internal thought that okay he asked me this this is this
## [08:00]
i should reply this and format your answer and you know pass on to the other person the same thing
applied to the models is test time scaling and you know that also came this also comes under scaling
laws so the more resources you provide for test time scaling the better it performs and this has been
quite the scenario after this whole reasoning era which we are still in so now people are so much
bullish on making so many rl environments so that model can learn and perform better on so many different things
cool so let's start so 2024 september open air release o1 you know this was the very hyped thing
## [08:30]
if we go back learning to ease and with lms everyone was so hyped the score you know the accuracy becoming
so good the models becoming so good so this was the gpt4o like this is just the previous generation
and the o1 was killing it like you know you can see that for aime which is a math benchmark
the gpt4o was at 15 percent o1 came in with 83 and people are like you know this was the same you can
believe right you can understand you you might have witnessed that that was the same hype as mythos i
might be more might be less but you know around around and people were like you on code forces
it performed 90 it was you know top 50 people all across the world in code forces for phdl question
## [09:00]
it was so good these were all the different ml benchmarks it was almost good in everything
and what was the reason behind it it was simply test time scaling which they didn't release anything
about they said that you know we give the model a chain of thought for it to work they showed us something
that you know this is it is decode this let me break this down and you know it shows some parts
of the thinking but it does not show its raw thinking which open air uh didn't want to show
because you know their fear of reversing but not the coding performance increased the whatever human
preferences safety scores and all things went up and the whole idea was giving the model a chance to
## [09:30]
think to spend more time to spend more gpu to spend more flops on answering before it starts to output
answer yeah we just saw that right same week so what is this like 70 increase on a benchmark with just a
single update it was destroying everything and so because there's nothing to answer the hype was over
and around very real and they didn't release anything they didn't you know tell how that
happened what they used and it was like in open as the powers what else you know we have talked about
this like what was the different oven was a reasoning model and the difference in reasoning model is
that it thinks before it answers so before what used to happen you prompt and the answer starts to
## [10:00]
come right away but with oven it started to take time for thinking you know this was the time we trained
these models to spend more time and think more like a person how a person would answer is the same
like the moral of the answer after taking some time and this was the whole thing they showed us right
good intuition if you want to build is that you know you can go to youtube and
look at this video by veridazium this tells you something about you know how our brain functions
and there are two systems that have that are in our brain one is system one one is system two system
one is very fast and you know give answers as we know like what is the capital of india daily
## [10:30]
right we use system one for this what is the let's say what is 44 divided by 11 44 into 11 right
484 i need to think for it sometime right these are these questions comes under the system two which
need some reasoning need some you know thought behind them and this is a good way to you know
justify what was pre-reasoning models like and what was post-reasoning models like so system one
and system two is really good intuition you can post the video to you know get more examples and
you know how you can train to go more on system two and not on system one and all that things
cool but yeah again open i did not tell us how to train what algorithm they used we only knew
## [11:00]
that you know they used reinforcement learning because that was very obvious and they used
stain of thoughts these were the only two things that we can get out of open air blogs or whatever
open air publicly told us they didn't tell us about what algorithm you use and what training data they
use what all the steps were needed to do this and there was complete silence in the community
and this was a very brief period of time open air was just killing it right everyone was shipping
drying over and getting better things everything was revolving around the one cool enter deep seek
same reasoning capabilities let's go to our comparison same reasoning capabilities right better than no one
## [11:30]
open source model released by deep seek a company no one knew before this and the open source world
was wild why was that because it was a 671 billion parameter models moe model right with some active
billion parameters right but the whole model size was seven 671 under 700 billion parameters and the
performance was you can see the graph they put out everything the data how r1 performs it's it was almost
competing with o1 and everything and better in some things and cloud 3.5 sonet was you know not a
thinking model so it was just a normal reasoning model not even a reasoning model just another model
## [12:00]
and r1 came destroyed the benchmarks it was an open model and open air was not that happy and topic was
not that happy they put the you know they put so many things anthropic was complaining so much that
chinese companies stealing data distilling from our best models of anthropic still does they still
hate the chinese ecosystem but yeah deep seek was the one which told the entire world how that is done
what algorithm to use what other things you know you can do to replicate these performances the whole
recipe was in the open and that's when it all started every company started to pick it up and from them
we are in the reasoning era we'll see what they showed us what were the things around the whole
paper you know you can very easy to read paper we'll see what this is and all things across it
## [12:30]
any questions up till now
so i am not able to write any form of code i also cannot write any code myself my friend from a long time
i haven't written code but i can definitely read and understand write some lines but never written
i don't know if i don't know the last time and i wrote 10 lines of code together
we how can we distill a model not a topic for today's class cool cool we continue are we getting
it is everything clear is it interesting cool cool cool cool sounds good okay so let's start to get into it
## [13:00]
you know yeah so r1 release the paper this is the link to the paper deep seek r1 incentivizing
reasoning capabilities in rlms or reinforcement learning definitely something to do with reinforcement
learning something to do with the algorithms we saw in the last class but not exactly something
changed some new things came in the performance increased very much and we'll see how those things
## [13:30]
happen so yeah owen was like you know owen and r1 are like owen is closed source r1 is equivalent
open source model but now we know the recipe behind how to make a reasoning model every company in the world knew it
and since then we have seen you know every other company so many companies i'm trying to say yeah kimi
you know great teams working on very great models all and you know a lot of things happening
so rl paper gave us you know what algorithm to use how to train it and you know what are the steps
you need so let's see yeah we have talked about the scaling laws right before so scaling laws is
a very great paper it just tells you and you know there's a lot of experimentation across
## [14:00]
different sizes of models across different you know resources to the models that you know and it
finally comes and concludes that you know more parameters means better models more data means better
models and more compute means better model and that's why this is known as scaling laws that as you scale
any of these resources the model is obviously going to get better and every element was using this
so for the you know 2023 2022 right 2024 before the reasoning came every model was the same no
architecture changes this o1 was the first time any meaningful change had happened in the lm ecosystem
before that nothing much of the ecosystem was changing nothing was happening but this was the
first time a new access was introduced and you know first time the model started to do something
## [14:30]
different which they were not able to do before as time compute all the new scaling access you know
let letting the model think better at the inference time when it starts to answer question you know
obvious things right it would need more tokens to answer the same question before if we compare it to
these simple models because it now has to also generate thinking tokens and you know that's gonna cost us so
much more money but it also increases accuracy by so many uh so many you know points so i didn't
know about that for the hard to do questions what's the capital of france you don't really use the model for that right
your system one is enough to tell you that you know that use any model without reasoning it will be
## [15:00]
able to tell you that but if you need to do some really you know let's say hard coding problem
code forces or whatever you need some time to think you need to go through a lot of different
solutions in your mind that this this is this and after that you come you think that this might work
and you start to output that so this was the new xc so you can see the new thing got introduced
which was then you know applied scaling laws and this is an upcoming one for just giving more
resources at inference time and getting better models so now we have model size you know not okay
so yeah the trade-off was you know we know that you know i mean yeah nothing here just that use
## [15:30]
these models only when you want reasoning that's even valid for today right because these models do
cost more so you only want to use them when you really need those these things or you know those
things in account but yeah because they are very much slower very much expensive more tokens are
needed for a response and latency hearts it's cool so let's get into deep seek and see what it is
deep seek introduced two models one was let's go back to escalator
deep seek introduced two models
## [16:00]
one is r10 and one is your normal r1 the difference in r10 and r1 is that on r10 no supervised
tuning was done while on rl or while on r1 there was you know base model
com then sft and then rl while this r10 if we talk about this was just base model
## [16:30]
done rl on this was just a science experiment you know uh what a theoretical experiment deep seek wanted
to do if you go to their paper you know we can see that we begin by elaborating on the training of deep
seeing r10 which relies exclusively on reinforcement learning without supervised fine tuning they oh
we need to go up so they said that right that they just wanted to do this so they did this right
## [17:00]
they didn't supervise fine-tune on the base model and from the very scratch gave it the new algorithm
which developed which is grpo group relative policy optimization this algorithm itself was released by
deep seeking a previous paper and they used it with deep carbon that that is a different paper if you
want to go into deep mechanics of grpo which you show in your free time with chat with cloud of
chats if you'll be able to understand but yeah getting on to the topic so deep seek r10 was having a
base model then doing a cold start not doing anything and just starting with rl on it so the whole idea
was can a model learn with no supervised fine tuning and if we just do rl will it be able to learn the answer
## [17:30]
that you know this is very non-trivial answer that we think that you know it obviously should not but
the answer is yes it starts to work no the algorithm so they had rl algorithm and they have some rewards
the rewards were very very simple right the rewards were as simple as you can see the reward design
accuracy rewards and format rewards these are the only two rewards that they had let's go back to
excalibro r10 zooming on it grpo we'll look we'll see the algorithm a bit later but now let's just say this
## [18:00]
is the rl algorithm they used behind this what is this the rl algorithm we know from the previous class
so nothing on that we'll see the mechanics so you know some internal of grpo are a bit later but yeah
they use grpo they had two reward function very very simple reward function
one was accuracy reward other was format reward what are they the question should be accuracy reward is as
simple as did it get the final answer right yes or no which is a binary signal either it got the final
## [18:30]
answer right or it didn't got the final answer right what is the format reward format reward is
make sure you output your thinking in
think tags
and answer in answer tags this was these were the very too simple you know very too simple format
## [19:00]
or very too simple reward functions along with us along with their let's say rl algorithm so let's see
what you know happened okay we know that you know we already know that r10 performed increase incredibly well
they didn't you know my intuition was it was not going to work because there was no sft so it doesn't
know how to structure it but they trained it for long enough and after a certain point it started to
pick up things and that was you know a lot of things happened and this was the main thing that blew
up from the whole paper which was that you know they gave it a question a mathematical question and
## [19:30]
the model started to you know output its reasoning in the thing tags but somewhere in the middle of
that it started to wait wait wait there's an aha moment a flag here and this was you know content
on everywhere this was hyped or this was you can say got viral with the name of the aha moment the
researchers aha moment this was just that the model stopped and you know rethought that okay i have
output something but does that even make sense no let me reevaluate and let me start again from the
base and let me get to the answer this is where it was like you know reasoning emerged in the base
model after it was trained on these very two simple rewards and then the whole paper is you know how
it simply worked and then how the full r1 pipeline is which is you know full base model then code start sft
## [20:00]
then your final rl but yeah then they you know just going to talk about deep seek r1 and then the
scores how it performed these are the benchmarks and nothing else this paper is still very updated
after each launch so deep six is very good for that cool so yeah r10 base model grip algorithm very
two rewards simple two rewards answer correctness and format rewards and yeah this was the result very
good on ami aime aha moment we have talked about this you know around eight step so they trained it for
so long they gave it so much time right people would have stopped at two thousand three thousand four
thousand six thousand steps but they let it run they had some you know belief that it might work and let's
## [20:30]
eight thousand something happened and that was what you know all this you know rl can make a base model
work even without a safety but it's not that good we'll see why those things are but yeah these are the
rl what was the aha moment you know aha moment was more like rl can create new behaviors in the data
rl is not just reasoning is not just memorization but it's actually you know understanding and giving
rewards you're seeking rewards and you don't need a model to think you need a reward you need you
know you need very simple rewards to be corrected but yeah so we know these strengths that you know
strong reasoning it you know self-reacted itself in middle while answering a question my question to
## [21:00]
you is do you see any problems what problems can happen on a model if we if we just do rl what can happen
deepsick just yesterday released new model before so it's still here
then what you do so no one quotes i don't know any person who codes
like before no one is typing code everyone is using different coding agents so that's a norm now
## [21:30]
don't be shy to use coding agents is it that irrelevant to code yourself kind of yeah you don't really the
people i know none of them really code themselves even i know people at opening they don't
stuck in thinking only one thing no structure correct can run an infinite loop correct
okay a few correct answers a few not but yeah good the problems are let's see any problems
yeah since you know this was something you would have not got since there were only two rewards one was
## [22:00]
format reward and one was accuracy reward the model was internally thinking sometime halfway
chinese halfway english because it was you know trained a lot of chinese data a lot of english data
and other languages but you know these were the two most used languages so the model was in these
increases was very much either sometimes chinese sometimes english sometimes english sometimes english
in the same chain of thought that was the one thing the structure was the problem once many times it was not
able to structure things correctly output things correctly and then it was not good you know not a good
## [22:30]
user experience so it worked it you know did something things was not good on things other than
math and code since you know someone did point something out about this let me see so some base
knowledge was lost on the base model because it was you know exclusively being trained on rl being trained
being rled on math code reasoning and all these things so it got out of those simpler things but yeah a lot
of problems and so to solve these problems to make it more structured to make it full to make it you
know uh use a single language english which is definitely to follow structure every time to provide
## [23:00]
answers in a correct format r1 happened so deep secreted r1 continuing that which was the full pipeline
right doing a big taking a base model doing a cold start sft supervised fine tuning then followed by the rl
cool the results we have seen anything i miss here cool but yeah this is what
the idea was around you know the full pipeline is very simple you have a cold start sft which is
just a few thousand examples of you know question and answer and we know how sft works so this was
## [23:30]
the first thing that happened then they did grpo the algorithm they developed same uh same training
which they did on r10 but now on sft model then they did rejection sampling so you know some things
that it doesn't they doesn't want to output so rejection sampling to filter quality and to train it
for general task capability and then finally rl with rl hf rl vr so two lessons
you only talked about you know more user facing can be used in production users formats correctly
for r1 r10 was that you know theoretically it can work needs more time both were you know very
good results one was just that can be used for science and future experiments one was more for
## [24:00]
production and you know what uh user experience cool now we'll get into the core thing you know
what rl worked you know we have talked about rl hf which is reinforcement learning from human feedback but
that will not be not the rl that was used in here it was rl vr which is reinforcement learning with
verified records what is that we see how they used it you know what all things it can work on and
where does the rpo comes in why how is it different from ppo and all those questions before that
## [24:30]
do we have any questions we skipped cpt as well you know they it depends on you if you are using if
they have already trained on sony data so they do have all the vocab needed what's going on i'm just
going okay summarizing let's go back and look at what happened let me just have some water
yeah today we are talking on reasoning models how r1 happened how o1 happened what was the hype around
## [25:00]
o1 so before september 2024 if you remember there was let's go back so before pre-2024 models were
very fast right you just give them questions and it starts to output the question instantly but there
was something very some a very major change which happened after 2024 is was that you give the model a
prompt it doesn't start to output answer immediately but started to taking take you know started to take time in
thinking and that's what reasoning is that's what started started to happen with you know o1 which
open air release so much good benchmarks absolutely destroying the evals and people same you know
## [25:30]
mytho situation so that was you know the start of what that was the start of your reasoning era open
AI was the leader of it they were the one who published it out but yeah they didn't release that
how the internals of it worked how can you do it how can you know any one of us do it so they didn't
release anything about that they just you know give us that this is the new way to answer something
this is a new way our model can be trained like you know this is just our intuition that you know our
brain has two systems one is system two one is system one system one is fast you know which is
which we use you know intuitively for a very simple simple answer what is two plus two which is four
## [26:00]
what is 44 11 into 11 484 you know for other question we need some internal thought so that comes
under system two while the things that we can simply output what's many of the job what's the capital of
india daily you know all these questions comes under system one so o1 was more like system two it now
starts to give more thought before it's answering anything but yeah this was open air didn't tell us anything what
what algorithm to use how to do it you know what are the steps to do it they only told what we were
only able to reduce from this whole o1 release they did or the system card was as simple as you know
they are definitely using reinforcement learning they have long chain of thoughts which they showed in
their demo but the cot was hidden because you know they didn't want to give any competitive advantage
## [26:30]
they didn't want anyone to look at you know how the raw cot looks for our model so they have you know
a very naive you know they've made a system to show a very high level cot that was modeled
being cool the four months nothing was happening open early open air leading reasoning
january 20 25 deep seek release is r1 r1 was you know the whole thing that you know this is the
open source equivalent of how o1 works so you know absolutely equal performances open model a lot of
ways and then they showed us you know here's how to build one and they did a few experiments so we
## [27:00]
then talked about scaling laws and the new test time you know this is the new scaling law that happened which
is the test time scaling which means that you know giving more times giving the model more time at
inference so that it can learn better using the inference or you know take it can do or give
better answer at inference cool so there was always straight off you can read that easy so deep seek
r1 happened what was r1 deep seek released two models one was r10 and one was r1 r10 was an
experiment you can say it was more like they just had a base model if we see here they had so
## [27:30]
released two models r10 and r1 r10 was as simple as just a second
yeah so r10 was you know no supervised fine tuning they had the base model and they started doing rl on
that while r1 was more like they had a base model they did sft on that and then they go on to do rl
so yeah from r10 we got to know that they're using zrpo from their paper which you guys can obviously read
with you know kind of easier language than other papers not that much of math only the only math
## [28:00]
is the zrpo math but yeah other than that nothing here but yeah so they showed us that you know
they are using very simple reward functions they are using a algorithm which they developed on their
own which is zrpo group relative policy optimization in the previous classes we have heard somewhat
similar you know ppo proximal policy optimization but yeah we'll see what zrpo is and whatnot but yeah
they used two reward functions very simple one was format reward one was accuracy reward that either you
are getting the answer right or wrong or make sure that you are using these thinking tags and the
final answer tags now r10 performed very good they had their aha moment which was like the model
## [28:30]
stopped in reasoning and started to reconsider everything giving everything a second thought
and then getting to the right answer you know a lot of wins here and then we discussed you know what
problems can r10 have which is basically what problems can happen if you just take a base model
and simply do rl on top of it and we discussed a few problems that can happen that the model was you
know half time using chinese half time using english or some some different languages which the human can't
even understand some different notations let's say why was this because the reward function did not
have any reward or penalty for using only english so if you had that penalty the model would have you
know kept or made sure to use english the other thing was that it didn't have you know proper structure
## [29:00]
it was either sometimes the tags were broken sometimes the reasoning that you know leaked out
sometimes it was just hanging for so long and you know overall it was not a good user experience
and hence they had the second r1 which was you know complete model complete production facing model
which had the full base model sft and rl pipeline as you know very simple things cool after that you
know this is the full r1 pipeline what can we learn from both of these you know it tells that it tells
a lot of things that you know everything is not just memorization it happens it emerges after a
certain point when you train it for long enough they trained it for long long enough somewhere around
## [29:30]
8 000 steps before you know being breaking down the or stopping down the science experiments on r10 so
they had that faith in them and so they did it but r1 and you know further production as it they did the
whole sft pipeline to make it more you know super wild to make it more behave like a but chat board or
whatever they wanted it question answering model and what else now we are at rl vr which is reinforcement
learning with verifiable rewards what is reward what is you know we'll connect to previous class
we'll see what changed in here and yeah that was a quick summary
## [30:00]
deep six also use pts yeah yeah so they instead of relying on cuda use ptx which is a lower even lower
level language to code on the views but nothing on that here rule any questions are we good till here let
me do a quick poll
okay 80 says yes 21 20 says no so for the 20 the chat is open
## [30:30]
chat is open for you to answer your questions what's next after fine tuning most probably if
you want we'll see you know how this whole rl environment thing is done what things to use so
there's prime labs there's a thing known as prime labs which you know i've pushing the frontier for
these rl environments they also have this like you know doc i show you guys which had a lot of different
bounties to make different rl environments generous amount of money 500 250 dollars to a thousand dollars so
## [31:00]
you know a lot of these things they very much believe in open source they have a few of their
libraries uh multiple of the libraries open source so you can go try read that code understand that code
from there you can start you know this is why that this is a whole fine tuning is important because
this is the active effort that is being done in the industry you know 3000 so you can start very
easily you can start to read other people's solution and learn from them and you know later on try to
do your own pick get assigned one of the problems and make some money side money from here
cool coming back to the slides and the questions
## [31:30]
please some what next so either we can you know see one of few of these rl environments and then get into
evaluations and benchmarking which is the another another thing that is happening in the in the current
industry current new startups everyone is building some kind of new rl benchmark every well so we'll see
on that can we can also contribute there yeah not that much but yeah what are we achieve
like obviously mostly a few classes on you know evaluation ah these rl environments and then
evaluations benchmarks and then we'll we can do a poll for the for the topics
## [32:00]
we'll be able to understand the whole you know jargony things that happening in the industry
frontier sw is the one thing that happened recently so we'll see what that benchmark is how that is
enabling companies to you know perform better and make their models do code better hold these
why are even coding performance still increases so what evaluations what benchmarks are helping
the current models to get better at them and then a lot of open source projects are there which you
guys can contribute a lot of open source companies are there which you can try to apply
yeah these are the current things that are happening in the industry so jobs are very much open for
## [32:30]
rl things i would say most of the jobs that are open for yc batches are rl
what roles target there's no defined role i won't say there's a defined role but if you go search for the yc
directory which i showed the last time you'll see a lot of rl companies this is the thing that they're
doing if you give it some time after this class make a few things read some of the solutions which
they're doing read some of their blogs try to build something from there that is a very obvious
part to go for right if you still which is it is very much comes under the research sides of the
thing so a very ambitious direction to go in i'll share the link to the dog as well
## [33:00]
open source projects in which we can contribute a few companies of vices are open source a few
companies i've seen on twitter open source i'll see if i can put up a list but yeah any other
question before we move i see i have answered anything i hope i didn't miss anything cool so the reward
where are we so yeah reinforcement learning with verifiable rewards so yeah in the previous class
## [33:30]
we learned in rlhf that you know we have a reward model which gives score based on the response the
model that generated but you know we discussed what the problem there is the reward hacking thing you know
the reward uh the score being very approximate being very subjected you know either it has given good
score or not and yeah here comes rlbr it is very simple thing it is that can you verify the reward
can you deterministically verify the reward for math it is very true right if the final answer of a math
question is correct then that is correct for the code if your code is working which means that you
## [34:00]
know are all the test cases passing for your piece of code then that code is correct so there's a good
reward for that for generating a json is that correct json can it be passed good then you can verify
deterministically if there is some logic for some code can you verify it by a test yeah you can
these comes under rlbr which is reinforcement learning for verifiable rewards and this is what
verifiable rewards look like you know we can program we can write a program to check for these rewards
and we can make sure you know whenever these things are outputted oh we can easily assign the number
## [34:30]
so deterministic cheap and very perfect so there's no unambiguous things that happening here in
verifiable rewards it's either you are correct or either you are wrong so a binary signal that yes or no
and based on that we have assigned rewards so this is very clear differences between rl and rlhf rlvr we
need a first of all we need a reward model for our relative for rlvr we don't need any reward model
we just need a verifier program that verifies that you know that checks at the end either it is correct
or not very very easy can be written you know in some minutes here the reward signal is continuous
so it can be you know from 0.57.58 while in rlvr it's either yes either one or zero rlhf needs data
## [35:00]
to train on while rlvr is just you know either it simple verifier reward hacking do happen in both but less
chances you know equal chances but yeah supposed to be good in rlvr but the other thing is that rlvr can be used on
things that can only be verified so there are you know some only some domains it can work very good
in and not things like creative writing because there's no verifiable reward you can get there
cool so this is a clear of some things that currently works with rlvr while something that
not which are like creative writing subjective things multiple value things things in which there are
no ground rules like two people having conversations there's no ground truth there there's no binary
## [35:30]
signal any verifier can get you from there so it is not supposed to work there but on math code
logic format day so on and any logical thing anything you can programmatically verify anything you can
deterministically verify you can use rlvr1 things like format rewards so you can take the model's
response and strip and search for does it have think tags does it have answer tags if yes then
you know very deterministic check so you can easily write a piece of verified code
cool we just talked about what the reward function of r1 looks like so this is a format reward and
this is the correctness reward so if the thing in response and you know think starting and think
closing is present in the response then give it plus 0.1 scores and the second reward is you know
## [36:00]
expect the final answer from the response and if the response if the final answer matches the ground
truth then give it the plus reward and these two rewards were able to you know match the own
performance so you need to be not very much about the rewards but you need to make sure that you have
a constraint you want them to follow right they want you want format right because you want to
have a great experience you want to be easily able to define and you know bisect that you know what
was its thinking what was its final answer you wanted to make sure that it answers the correct thing and that's why the correctness
reward cool yeah why format reward matter some people might so yeah perhaps things very possible
## [36:30]
very able to you know evaluate things and chain of thought is very much structured so you'll be
able to see it but as you see the reward we give in format is very less as the reward we give in
correctness reward so that is just a small reward right so it's not that a very very big reward
you are getting if you format correctly it's just a small you know it's like a small nudge for sabashi
that you know good that you did it but yeah nothing great like getting a correct answer so getting a
correct answer is like here and getting format right here so great great that you get a
correct answer but also good that if you got the format correct so you know it's just a small
## [37:00]
nudge that that's you're going correct so it's not the main signal while you correct the accuracy
the correctness is the main signal which the whole model should follow on
so this is one research this is one you know recent research about sampling efficiency
sampling efficiency what is it people tried a lot of different experiments and came to the conclusion
that rl improves sampling efficiency but some still come but you know there are both sides
some say that it only increases sampling efficiency and there is a different side of people who say
## [37:30]
with sampling efficiency it also emerges new learning or new data or new knowledge and
models so these are the two you know teams team a team b red red team blue team that's been happening on
these but yeah what is sampling efficiency sampling efficiency is like let's see anything i missed up till here
nothing nothing nothing nothing but yeah cool so rl can only improve what the base model can do this
is the limitation which the people who believe that only sampling efficiency improves so they say
rl vr can only improve what the base model can do it cannot it cannot bring in new knowledge
## [38:00]
outside of the base knowledge you know knowledge base so it's like if the base model somewhere
has that knowledge in it rl will be able to get it faster so let's say so there's a term here which is like
oh man so there's a term at pass at k what is this term this is like giving models k turns to output answers
you know we give a model k turns k can be any number and based on that we get the sample efficiency
## [38:30]
what people found out that you know for the same hard reasoning question for a hard reasoning question
if we give you know if we are giving x to a rl model or you know yeah if you are giving x to a rl model
you know base plus sft plus rl but if we give you know some multiple of x 3x 4x
passes to the base model it will be also able to get the answer
## [39:00]
and that's why the sampling efficiency comes in which is like the model which have which have been
done rl on they improve the base models in such a way that you know the molly that is in base the
knowledge that is in base models they're able to get it out quickly while if you give the base model
enough tries let's say 256 tries while you only give the rl model one try it will also be able to find
that answer in one or in at least one of those 256 turns or 256 times and that is what the current
research says that rl vr mostly improves sampling efficiency not raw capability so it doesn't
## [39:30]
increases or you know brings brings in any pro knowledge or develops any raw knowledge internally so it's like
rl teaches the model to find it so rl teaches the model the base model to you know find its existing
knowledge faster and not learn any knowledge very hot debate both teams exist very simple thing that
you know you give the rl model needs less turns while if you give the base model enough turns it will
be sometime at least one of those times it will be also able to get the correct answer so rl just amplifies
this thing and make sure that you know the model now finds the things very fast and that is this
## [40:00]
whole sampling efficiency thing do we get the sampling efficiency let me do a quick poll
very common thing not a common but yeah very easy to understand pass that k thing
70 percent says yes 30 percent says no let me see the chat
can rl vr work in ai robotics like you know for robotics it's very much sorted right either
## [40:30]
either you got the cloth in the basket or not so there are definite rl for robotics the rl is much
more advanced that is way more sorted than reasoning models yeah please explain it again so so sampling
efficiency is just that you know sampling what does sampling mean is you know you give the model a lot
of tries and that's your sample and from this from that sample you see if the model got the answer
right so the debate is that for the model that we have done rl on it gets the answer faster than the base model so let's say if we give one try to rl model
one try to rl model it finds the answer but if you give 256 tries to the base model
## [41:00]
it might it will also get it at least one of those six times this is what the debate is so this means
## [41:30]
that rl is not rl is not teaching slash bringing anything new but only making
model
find the answer
fast this is what it means that you know you give x number of tries to rl model but if you give 10x or 200x of
those drives to the base model at least one of those times at least one of those times it will be able
## [42:00]
to find that answer as well so that's why they say rl does not teaches the model anything or any new
knowledge it just teaches the model to find the answer faster from its existing knowledge and that
is a debate that you know a team says that it does not give you any knowledge but b team says it does give
you knowledge and in certain ways in certain different ways cool did we get now is it clear doing a quick poll again
## [42:30]
great 96% that's great cool cool cool cool so we know what rlbr is a quick question you know a quick
catch up if you guys can do in simple words what is rlbr and how is it different in rlhf if you guys can
just type in the chat would be great to know how you're doing
yeah explore your thoughts man might might be might be a true that that's why they exist but yeah please
## [43:00]
do a small research never hurts a good blog will come out this is a condition only you have right you
are only able to think it out of all of us there's something right happening why not just focus you
either get it might be right intuition might be not do a small experiment have a chat on it
millionth right yeah chat is open what is rlbr do we get it in simple words anyone can tell me
chat is open focus on programmatic rules rather than correct word model correct rlhf is human feedback
## [43:30]
yeah cool cool cool so yeah people know since there are no disagrees so yeah let's move on
now and the algorithm previously we have seen some algorithms uh uh yeah correct correct
grpo is group relative policy optimization we know policy optimization from previous
we'll see what this group relative is and you know how it was it's such a game changer
and this is the basically the algorithm that goes behind uh deep sea carbon and most of the open new
models that are coming might be opening also using this but we don't know okay all the different open
models now use a variation of it but yeah we see so from the previous class we know what ppo is right
## [44:00]
even in the grpo paper if we see they do mention ppo
show it all where is it deep seek math let's look at this first this for the paper in which you know
grpo was introduced by deep seek it is known as deep seek math
## [44:30]
where we are where is it so yeah this is what we saw in the previous class that this is what your ppo looks
like might be very complicated to look at but yeah we know there's some ratio between the current model and the
previous model at previous step and we have advantage and we clip it between two values so it doesn't go
too far into off so we don't know it at very high level that's good enough happy you know great if
you want to deep dive on it very any of the models can easily explain that but we at high level know
what this ppo is so we know we have a ratio which is what the current policy which means the current
## [45:00]
model and the model at previous steps so there's a ratio between them that you know how is the model
is the current model doing well for this particular answer and there's a ratio between that and then we
have the advantages advantage is the key you know advantage is like how much is it better than the average so how
much is this answer better than the average of the answers for this particular questions so these are
the two main terms for this ppo and then there's clipping which is making sure that the model is
not drifting out of bounds so there's a clipping between one minus epsilon and one plus epsilon
the problem with ppo is that to compute the advantage we need a value model and value model is you
## [45:30]
know a whole different model trained which is you know how what reward should i expect from the state
so no so to not do that you know because it has definitely has a cost so for a 7 million model
we'll end up needing 60 gb of memory which is not ideal so grpo says that what if we remove the
just a second finding it
## [46:00]
so in ppo we have the value model which we need to get the value because we need the advantage for
advantage we need the value model and we saw them we there's some math there's some memory requirement
for this extra value model and that is why grpo starts with the question of what if we don't need
a value model so in the in the clearest way you can see that the only thing removed from here is that
a reward model and this is the only difference right one thing is that the value model is removed
## [46:30]
and the other thing is that instead of one observation now there are a number of operations
observations what are these observations observations are the answer or the response the model is
generated but we'll see so for a question our policy model policy model is what the lm we are using
generates an observation then rates answer generate in grpo generates a number of different answers
goes into our then we have two models in grpo one is reference model reference model is the
base model because we don't want the model to go very far away from it so we have a kl penalty what
is kl penalty we talked about in the last class kl penalty makes sure that the model doesn't drift away
too far and the probability distribution of the model stays equal to the reference model and the reward
## [47:00]
model you already know you know it gives reward based on the rlvr while this reward model used to give it on the reward
model and they trained and they had a value model but now we don't have a value model cool so the
insight is that what if we don't need a value model what if we estimate how good the response is
because advantage is doing that right how much is the current better than the you know how much is
the current better than the average so it's also somehow estimating this how good the response is
grpo said that what if instead of a value model we just do it comparing responses what if we take you
know what if we ask the model to generate a number of different responses rather than one response
## [47:30]
you know like in ppo you ask it to generate one response and then do the whole reward and get the
advantages now they say that what if we ask it to generate different answers to the same question
like generating eight response to the same question and then we can score each of these
eight responses and we can get the mean radio mean reward and from that mean reward we can estimate
advantage so you can see generate eight response to the same question score each score each you know
each of the response compute the mean and standard deviation and then they're estimating the
advantage by the mean and standard deviation and this tells them estimatedly tells them how much
## [48:00]
better than the average response which is same like advantage and to prove their theory you
know they did it and it works so we definitely know it works but what would be a good intuition
behind is that why is above average a useful signal and you know very simple very easy things if very
intuitive if you really think about it that you know for if for the same prompt you ask the model to
generate a different answer a different reasoning answers because it takes you know reasoning models
take reasoning attempts so you take it you ask it to generate eight different answers for the same
question some of them might lead to wrong answers some of them might read might take you to the
correct answer so now we have you know two signals one is the one which is taking us to the correct
## [48:30]
correct answer one is the which is taking us to the wrong answer we can simply make sure that you
know the one that is taking us to the correct answer we amplify that right and punish the other one
as simple as that so we reward the one that is taking us above average and punish the one that is
taking us below average this is the intuition that grpo currently sits on and the model shifts towards
the one which is giving the correct answer and over multiple generation or multiple time
this being done it finally ends up at a state which is definitely better at most of the times better than average
and you know it doesn't need a value model so the group in grpo is a group of response we asked the
## [49:00]
model to generate in in this case eight responses we are asking so the group is eight and the relative
is that it is it is compared to you know response one is compared to response two response response
response four response eight right so it is compared to its peer and that's where the relative comes
from and that's the name of group relative policy optimization so if we see we ask the model a question
that model generates eight different answers so answer one answer two answer three answer four up to up to the group
size which is these eight and based on that we reward use the word model which is simple
reward did it get the correct answer and the format reward based on that we get eight rewards and from
## [49:30]
these eight rewards we estimate the advantage by calculating the mean and standard deviation
and we finally get the advantages and that's how we can get rid of value model
and the equation is very simple as that you know this is the equation very much similar to uh very much
similar to what yeah the ppo thing if you look at here you know might look scary but you know these
things look similar so there's the ratio and there's the clip so we're making sure it stays in bound and
we are maintaining the ratio and making sure that it is minimum and the other new thing is that one
by g across g so what is the group size so it is summation over all the groups summation or all the
## [50:00]
responses generated which is eight and then doing an average of those eight this is what's happening
this is how you read right this is an average so you sum over all the generations and then you
divide it by the number of generations and you got the average cool so what is the rpo you don't need
our reward model because we are estimating them we are estimating the value we are how we are estimating
by generating the by asking the model to generate a number of responses reward uh rewarding those
multiple responses some leads to correct path some leads to wrong path we reward the one that
takes us to the correct answer punish the one that takes us to the bad answer or the wrong answer
## [50:30]
and finally from that we compute an advantage from the mean and standard deviation of the rewards
and get the advantage and these advantages are then used you know to multiply with the what your
ratios and you know in the equations the kl penalties we'll talk about later so yeah same things we have
g is the group size r is the reward sorry ratio advantage kl is the kl penalty which we talked about
which is making sure that the model is not drifting away far from the reference model so very similar
looking to ppo the only different thing is that there's not a value model now so we are kind of
## [51:00]
estimating value and that is the only thing that is different i hope we will get it
let me do a quick poll do we get it do we get this
oh nice 80 percent says yes for the 20 percent of the people can you please type in the chat so we
can resolve it right here
## [51:30]
and how much longer are we going to continue some slides i guess yeah
almost done we'll see if the collab is not going to take much time because that
is a failed experiment that i'm showing you guys good homework for you to make it work
but after grpo what we have nothing much so i thought 15 20 minutes and then some questions i guess
but yeah when
while making projects for you if you're using if you don't know random you will have no negative
point in using yeah you should just understand the code that it's writing you should periodically
## [52:00]
look at what it's writing clear it up clean it up point from time to time those are some common
things you need currently as the model gets better you won't even need that
so no questions good to continue quick poll goes later someone some people in the chat says
fast or doesn't answer question good to move ahead
cool so everyone seems to understand the high level math of grpo i won't say i have we have
## [52:30]
gone into very internals very very very great math if you go into the internals the deep seek math
paper is not one of the greatest math lm math paper you can read out and you know chat gpt is always
there to help you claude is always there to help you for any of these scary math situations because
if you just look at it you'll be able to understand you know one by g summation over g then there's a
minimum of two values what is the first value first value is some ratio multiplied with some
advantage what is the ratio ratio is the current model versus the previous model and advantage is
how much it is better than the average of these answers and then the other value is a clip value
which is making sure it's keeping in the bound and then there's minus beta something and we'll see
## [53:00]
what that is cool so what is the idea of how is it used in training for a prompt which is q you generate
g responses so one or two or three or four or five or six or seven or eight you score each of these
with the verifier or with the scoring function that you have made so you get different rewards right r1 r2
r3 r4 r5 r6 r7 r8 r9 r8 for them for this whole group you normalize this you find the mean you find
the standard deviation and then you assume estimate the advantage you use this advantage to update the
policy weights to push it you know more in the direction of correct answer and punish it in the
## [53:30]
direct of wrong answer and then you apply a kl penalty to make sure the model stays near reference policy
kl penalty is one thing which is being applied to everything so i don't have a good definition for it
if i can find a good image that would be good
hmm no good image as such
but yeah it's like punishing if the model diverges too much from its reference models
or is it distribution so okay my question okay we haven't seen that slide what happens
## [54:00]
now we actually know what happens behind the scenes right so yeah come here what if the group size
g is equal to two or three can you answer this what would happen
does rp have reward model separately someone asked okay this is again you i would love you guys to
## [54:30]
answer we have talked over it something something so these two questions chat is open please answer
less g to make relative analysis okay waiting for more answers please type if you know it that's great
no reward model correct why no reward model smaller group just mean no easier correct what noise would
it mean grpo just uses the output from rlbr correct cool cool cool so for the first question what did the
## [55:00]
group size is to since we just saw that you know we generated eight responses some of them are correct
some of them are wrong and we were somehow able to you know some because let's say 60 percent of the
our responses are taking us to the right answer so we have a great signal to follow and a kind of a
signal to punish but let's say the group size is two one is taking us to 50 one is taking us to
correct answer one is taking us to both are 50 50 percent right how can we determine which one to
follow because it's not it doesn't have anything else to look for the average will look very weird
and very noisy right and that's how well the second question does grp have reward model separately no
## [55:30]
because we are verifiable rewards very simple rewards which we make a verifier or we write a simple
program from our responses which can verify either the math answer is correct either the math answer is
wrong does it follow the format does it follow not follow the format make sure english is the only
language it is using while answering cool so for very low group sizes advantage becomes very noisy
and yeah so we know this okay cool very simple thing we need three models one is reference one is
policy right very tricky yeah ppo is a little trickier than this number of hyper hyper parameters also go down
## [56:00]
in gp grpo compute required is also lower since we don't need a value model right then sequence and
we can do this in parallel groups so we can run for multiple groups at the same time while ppo will
need to wait for the previous one complete and the model to get updated and then do the next one
so ppo works for any reward grpo works for only when the reward is rlvr type of reward right
which we can easily verify and that's why rlvr plus grpo is kind of like a match made in heaven
yeah the one thing we missed from the grpo loss function is that grpo keeps a kl penalty to
## [56:30]
reference model why same reason you know pp we had the reference policy uh the penalty as well which
is like it acts like an anchor and make sure the model does not get exploited so the model is not
exploiting and make sure that the model is not drifting too far away from the current distribution
you know this is something that if you if you use them in or something like that you might have seen
you know sometime while answering gemini gets stuck in repeating the same model and then
padding tokens and some weird stuff because those they happen with big model gemini is very susceptible
to this so yeah yeah why are grpo rlvr matched perfectly grpo needs a faster reward computation
## [57:00]
and rlvr is very fast reward computation so they both matches as the ppo rlh of matches the rp rlvr you
know came out something new matched very good and every model is now using grpo some variation of grpo
with just a lot more rl environments i wrote a lot more rl people working on rl
environments that's a summary of 2026 cool today's hands-on is like we have a small lm135 million
model definitely if we do reasoning on it it's not going to work i'll see you a failed example i'll
show you a failed example so let's see same things we set up install all the library we download the
## [57:30]
model right we give it the system from that you know respond in this format for reasoning and then
the final answer is this we give it the cot format and then we make some functions to extract the answer
to extract the hash answer and these the data set we are using is gsm 8k our question of math data set of
math and we have reward signals which is correctness reward integer reward strict format reward soft format
reward and xml count reward so these are the reward functions so we don't need a reward model we just
## [58:00]
need reward functions so these are the different reward functions that we have made let's say right
these this is what we made to make sure that you know they are being applied so we made some tests to
see that you know they are being applied they're being applied and then we see something like this the
model starts to fail right we asked it a question the expected answer is this but when we ask the model to output even
up and since we have told it to output in reasoning format and use hashes and all that it got stuck
you know it started to output same thing at the end when you know the number of tokens completion
tokens ended the final scores comes out to be this which is obviously small model i have a good
assignment you know same thing we do i try to do some kind of you know i try to do file on it but you
## [58:30]
can see the loss is zero reward is zero zero zero zero zero zero zero zero model is not training anything
because yeah we just saw that it is not generating anything very common thing for small models to
happen that's why what is the sorry here to do and this is the one thing you learn from a lot since
i know i could have done it myself and shared the notebook take the 1.5 billion para model and do the reasoning
## [59:00]
this will take time you know implement your own rewards don't use my rewards as it is you can just
take two simple rewards as the deep seek paper did but yeah you have to use a quen 1.5 billion model
and do the reasoning on any of the data set you like either my either math code whatever you want on
because for you know this 135 million parameters it's definitely not going to work
you know why because we just saw that the reward was zero the correctness was zero because the model only
generates what 60 to 500 tokens none was containing a reasoning tag none of none was getting the math right
## [59:30]
since a very small model the sm8 care trickier questions to a 100 million parameter model but
yeah that's why everything was getting back to zero zero zero zero no gradient changing and that's
why the model is not even able to output up format correctly and so you know that's why the output
is there's nothing from here i guess reward hacking can happen checking if i missed anything but yeah
no we have completed it cool so yeah to do is no today's notebook doesn't mean anything i'll share for
## [60:00]
the general thing of how you will use onslaught for this but yeah it does no training because it's
a very small model it is not able to even generate the format correctly not able to answer anything
correctly so there's no signal for rl to help it on and that's why your task is to take a 1.5 at least
1.5 billion you can take 4 billion you know whatever more if you want but yeah do a train on it
and then you'll see why and how it happens and how it trains
do we get everything you're doing a quick poll first nothing in core lab today most of it was just
understanding we can now do a class on how to make rl environments how do we train small models on our
## [60:30]
environments i'll do that i'll share a class with that what good resources for dl i'm joining this
summer for dl any any stanford course would work i mean yeah everything is a good place to learn but yeah
before we get into questions how was the class how was the class i've answered every questions in the
chat so that complaint i don't see happening here we have done the math kind of at a high level your
## [61:00]
thing what you have to do is to make sure that you know you understand the group size what's happening
in the rpo the deep sea carbon paper is very written in a very readable language so even a beginner can read
it up so great doing that straight nice polls and but other than that the task is a bit tricky at this
time i have not given you a working solution so you have to make it work you will be responsible
i'll be looking at this board for the next week to see if anyone submits a collab and even shares a
collab with a working solution and that would be good cool now opening it up for questions slides are done
good for good time to ask for any question before we end
## [61:30]
huh just okay i won't say i i know two three top of my mind but okay i'll try to
give at least three five or six but yeah okay your twitter my twitter is rishav10x
which company have you worked i worked previously at a chinese lab where i worked on rl or rl training
## [62:00]
mostly are making an we were working on top of the rp only but yeah an algorithm or a whole pipeline to
make it to take it from synthetic data generation to taking a base model playing it up with these rl
the rpo and giving out a final release model in production so this whole pipeline what they ask in
interview if not code what are the interviews today like so first of all you send in an application
you have a first call they are they discuss you know simple things no nothing no much nothing
code happens at that time based on whatever you submitted where you have worked at you know if
## [62:30]
it's an intern position so very simple things then you get a take home for most of these startups you
get a take home you are allowed to use ai at the end it is like you know it can be for a day
the time duration can be from some hours to some days based on that they get get back to your
working solution and then they can ask anything about the code you have written so you don't have to code
it you don't have to code it out yourself but you need to be able to explain the code why you chose
that architecture you know you know those high system level things and that is what mostly happens
so yeah other than post that they finally have a culture fit around with mostly the ceo and startups
## [63:00]
what roles for the rl investment companies this you know good there's a lot of this rl and intern role
i don't know the exact name so you can just go search for the batch search for some new rl
startups and you can see the intersection in their career page reach out to them
half of it i think anti gravity gives free credits then open code has some free credits open go
open code go is like 99 rupees
## [63:30]
okay few okay cool noted
cool any other question before we end
share share these things okay we yeah and well benchmarks and then we can do
some deep some dives of line graph like saying whatever cool is this good are we good to end
any other questions which people want answered any feedback
## [64:00]
yeah the thing about project is like would it be good for you guys to watch me prompt code or codex whatever
because i don't think that you know it's more like you learn more on yourself if you use coding agents
well what would the point be if i just prompt it out and make it work no that's the problem but yeah
cool okay okay i can give tasks okay
## [64:30]
okay i'll just i'll think on that cool thanks guys for attending we i hope you understand it i hope this
was a great class for you
yeah okay
yeah i mean i'm and then we will do a few classes on evaluations and benchmarks and then we can do
yeah we can do a poll on what we do next but yeah we'll based on that we'll decide
## [65:00]
okay guys i'll see you next week with the next class thank you for attending i'll see you
okay good night i'll share the links of everything bye bye good night
