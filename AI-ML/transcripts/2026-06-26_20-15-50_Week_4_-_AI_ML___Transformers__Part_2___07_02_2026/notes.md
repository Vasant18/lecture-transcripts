# Week 4 - AI&ML | Transformers: Part 2 | 07/02/2026

## [00:00]
hello hello hello can you guys hear me can you guys see me
sounds good let's wait for a minute before everyone joins and then we can start
## [00:30]
the agenda for today would be to get into you know self-attention part of the thing how that works
how what's the intuition behind it and also what's the math behind it it's just a single formula
and then we'll see how to write it in code post that we'll look at some optimization tricks and
attention and then we'll discuss something interesting if we have time
## [01:00]
we'll start in a minute
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
## [01:30]
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
## [02:00]
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
## [02:30]
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
## [03:00]
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
## [03:30]
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
and then we'll see you in the next few minutes
i think yeah there's currently a debate between 5.3 codex and cloud 4.6 opus
the benchmark says 5.3 codex is the best
but yeah in long-running task that seems to be you know
a good model choice when i'm doing my work
## [04:00]
i'll just let it run for hours or 30-40 minutes
but if you have small changes and you have to iterate fast
i think cloud code or any cloud models are good for that
rl fine-tuning is basically yeah it is not rl hf it's basically rl vr
which means reinforcement learning via verifiable reward
rl hf means reinforcement learning via human feedback
## [04:30]
in which you need really real human to you know
give feedback to your ai but in rl vr you can give that feedback programmatically
so i'll see you in the next few minutes
cool that's the time we'll start with
let me share my screen first
then we can start going
so in the previous class we've already talked about
tokenization embeddings and positional embeddings
and i think the first question i would ask you is
do we learn positional embeddings or not yes or no
## [05:00]
most people say yeah so you are saying that when we are training a model that
cosine positional embedding that we learned about we learned that
yeah let's do a poll that would be better
yeah let's do a poll that would be better
## [05:30]
60 percent says yes 40 percent says no the answer is no because yeah
sine and cosine are already learned functions and hence we do not have to train them you know
yeah we'll do a little recap and then we'll move forward
## [06:00]
cool let me share my screen i'll turn off the chat for now and then we'll continue
can you guys see my screen i'll do a poll once again
cool yeah my screen is visible then we'll start so yeah a bit of recap if we need to do is that
## [06:30]
till now we've already learned about tokenization embeddings and positional embeddings
what tokenization really means is that you have a you know you pass characters or sentences to your chat
model or chat gpt or cloud the first thing it does is that it breaks them down to different tokens
it can be word by word it can be sub words we looked over and visualization of how gpt
## [07:00]
for or used to did it and then yeah it really depends on how each model is trained and how the tokenizer
tokenizer is trained and based on that it breaks the row text into discrete sub word units so basically different sub words
and which are assigned a different token id so it's basically like a lookup table then we can you know
search for an id and then we will get the word assigned to it the second thing we learned about
was embeddings the uh the tokenizations we just did which created sub words and their ids
## [07:30]
we now convert them into dense semantic vectors what that means is basically we convert them to vectors
vectors so that we can embed meanings into them and we can operate in the vector space why in vector space
because in there we can do a lot of vector mathematics finding similar words you know direction means a lot
in vector spaces so doing all that manipulations need us to convert these tokens or sub words into embeddings
and these embeddings are meaningful and they contain the semantic meaning of the word the third thing we learned about
## [08:00]
was positional embeddings positional embeddings
especially
using transformers first was this or there's no idea of you know order to learn that and you know not get confused between
similar words but that are placed here oh is the audio lag is
is everything okay doing a poll oh it's 50 50. let me see the wi-fi is working
## [08:30]
hmm let me just try to check the internet speed ones
the speed is fine i'm getting like 20 mbps is the audio still bad let me do one
## [09:00]
poll poll poll once again
is it okay now hello hello hello is it okay now
85% says yes i think i should do once again is the audio fine now is it all okay
## [09:30]
okay now it's okay cool great great might be some audio lag yeah i'll check my phone if i have an idea pings
cool let's start again so we basically learned about tokenization which basically means you know breaking the sentence into different tokens or subwords and then these tokens are assigned a id which is basically which basically make them a lookup so you can look up any id and get the subword or token related to it the second part we learned about was embeddings
## [10:00]
those embeddings these are basically converting these tokens which we got into something uh a vector which is you know which has semantic information about the word and why a vector because in vector space we can operate on the vectors and their meanings similar words will group into similar places and then if we move in a particular direction we will be changing the meaning of that particular token or subword
the third thing we learned about was positional embeddings it's basically used in transformers because the transformer architecture is parallel
and because it is parallel and because it is parallel then there's no sense of you know positioning there
## [10:30]
all the words goes in together so the transformer model does not know that oh this the my name is rishabh what was the first word in it what was the second word in it so to help transformer overcome this problem
we introduce positional embeddings what are positional embeddings it's basically just giving the transformer model a sense of what word is first what word is second what word is third the approach we learned about
what is was let's go slide up and we'll see that yeah this approach in which we use different sine and cosine waves of different amplitude and frequency with these you might have got into the previous class the explanation of it why and how how we do this we chooses four or five different subsets of these sine and cosine waves and based on that we assign different positions and then these are directly added to our embeddings
## [11:00]
to our embeddings so you can see here if we zoom this one we have our input text let me bring a pen here so we have our input text here these this is first converted into different tokens so subvert this is the tokenization parts then each of the token is converted into token embeddings which is the vector vector thing so we can operate in vector space after that we add positional embedding to it because we need to give the
## [11:30]
a sense of positions so that transformer can understand what is the first word what is the first word what is the second word how what is the flow of this whole sentence and all of that the final step before we move to the transformer block is we sum both token embedding and positional embedding together and we get our final input embeddings this is basically a recap of the previous class let
## [12:00]
this is basically a recap and then we move forward is the audio good now no lags I hope
so cool cool cool yeah 96% seems good cool so today we are going to learn about self-attention which is you can say the powerhouse or the heart of the whole transformer
## [12:30]
transformer architecture we gave the word meaning via vector and then gave its positional meaning via positional embeddings but how do we make this whole sentence talk to each other and basically relate or this
it refers to a cat and it refers to a cat and not the mat and you know the famous example of the cat set on the mat so how do we do that the answer for that is self-attention this was basically first arrived in the paper attention is all you need
## [13:00]
and it if we are going to look at it it's a very simple formula which you break down and understand that oh we are doing some similarity checking between two words and then assign it and then you know multiplying it with another value
and that's how we just do it it's a very simple word a very simple calculation but it's really doing the wonders
so yeah self-attention is basically allows the model to you know transfer the information globally so let's say you have a sentence my name is Rishabh
## [13:30]
this sentence would be able to talk to my let's say the my token would be able to is name Rishabh individually and get the information from them and then it will decide what it mostly relates to and then it will keep that in its memory
is will do the same thing name will do the same thing and Rishabh will do the same thing this is how basically the flow of you know transform our self-attention each word pays attention to each other word
and based on that it chooses what do I refer to the most and what and it helps in you know maintaining the context and removing the noise since it is you know smart enough to not fall into the traps and basically only remember the information that matters to it the most
## [14:00]
are we clear on this do we get the general idea
cool yeah we'll see anyway don't worry it was yeah just uh overview of the things we'll go into deeper things
today and yeah at the end of the lecture I hope everyone understands so the intuition of attention we have already talked about it is that
## [14:30]
earlier in sequential sequential models like RN and LSTMs we were you know storing every model maintaining a history and not ignoring all the relevant all the irrelevant words but with you know attention we can be more selective even than LSTMs which are you know
where did I get to either remember or not now in transformer or the self-attention we can be even more selective one word can only focus to one other word which matters to the most and leave the all leave the others and that's how it turns out
## [15:00]
that's the you know limit of selectivity we can reach with self-attention and it also assigns dynamic weights so let's say my name is Rishabh my will assign different weights to each word and these weights mean how much it correlates to that word so attention is able to you know dynamically adjust that based on the sequence or the information that is passed and this is how it will you know maintain context or maintain the information or a big sentence it will basically check
## [15:30]
check that oh this word will check with every other word and then we'll make sure that oh this makes sense to this this makes sense to this this makes sense to this this makes sense to this like in the sentence if we see the bank was closed because it was a holiday right here we have to figure out what it refers to we basically know as a human that oh the bank is closed because yeah the sentence says so but for the model or the transformer to understand it it needs to make sure that the it words has the highest
connectivity or higher has the highest you know relation between the bank word and this is how it will you know adjust it weights accordingly and learn that this is basically dynamic waiting and filtering out noise the it were the it word will not pay attention to any of the other words like closed because holiday the but it will give the most attention or the scores to the bank word and that's how it's going to adjust it weights automatically
## [16:00]
this was just an intuition we'll see how this happens and yeah before that i'll just do a quick poll that just don't worry about that if you don't understand how all of this is happening but you get the general idea of that
how attention is very selective how it gives dynamic waiting and how it gives dynamic waiting and how it gives dynamic waiting and with this example of the bank was closed because it was a holiday you are
you are able to you know figure out that oh the it words needs to you know refer to the bank but the most else the yeah the meaning of that is a holiday you are able to figure out that oh the it words needs to you know refer to the bank word the most else the yeah the meaning of that is a holiday you are able to figure out that oh the it words needs to you know refer to the bank word the most else the yeah the meaning of that is a holiday that you are able to figure out that oh the it words needs to you know refer to the bank word the most
## [16:30]
but the most else the yeah the meaning of that would completely change if these things are okay then we'll you know dive deep into what really happens inside self-attention what are keys what are key what are queries what are keys what are values and how that helps how how that helps us
## [17:00]
nice 80 percent for the other 20 percent we will open chat once and see what the issue is i'll just quickly open chat once and see what people are missing because we have really not covered anything right now we are just going to get into it it's just the intuition but don't worry if you're not getting anything
## [17:30]
yeah i'll share the slides links after this okay going a bit fast okay okay got it got it yeah previous class was like going a bit slow this was like a lot of people are missing out of the
## [18:00]
so i'll keep going a bit fast so i'll yeah i'll yeah very hard to read paper yeah we'll have a class paper reading session for sure not worry don't worry
fast fast fast fast okay okay okay still slow cool
yeah so let's go back we understand that the first step is tokenization we have an input text we break it down to different subwords these subwords are called tokens and these tokens
## [18:30]
can get assigned a different id the second part of these uh process is that all these tokens are given embedding what this embedding is is basically a vector and you know it can be random at start and as the model trains it is going to get adjusted and you know fall into the right place on the vector space and similar words are going to be similar together and the similar words are going to be away from yeah similar words the third part yeah we have already talked about
## [19:00]
we talked about tokenization and embeddings a lot the new thing we did in the last clause was positional embeddings this is a very simple idea if you understand that
it in a parallel process like transformer what happened in sequential model or rnns and lstms for that each word was going one by one so there was no problem of you know position because every word is going one by one so it itself knows that oh
first word came in then second one came in and third word came in the problem with uh transformer is that every word is going together and there's really no sequence between them each word is going to transform block at the same time so the transformer block would not know that oh was this the first word was this the second word was this the third word so to figure out how to solve this problem we came up with
## [19:30]
positional embeddings what these are it basically adds positional information to your embeddings so we basically have different methods for it the one we learned about was cosine embeddings which have different cosine sine waves of different frequencies and amplitude and based on that we assign
## [20:00]
them their positions we have different methods like rope which are rotary positional embeddings and yeah those are those we can talk about later once we have you know bit more idea about self attention and how that works but basically rope is something different and it
instead instead of learned parameters it is also something that we learn while training so it's different than sinusoidal positional embeddings and it's a very different concept so these are the three things that we covered in the last class the new thing or the next thing we are covering is the self attention part so if you look at this diagram
## [20:30]
we have this input embeddings which is the token embeddings plus positional embeddings this input embedding is the one that goes inside you know transformer block we have n different transformer blocks and after the end of it we have the
this final output in which we have this final output in which we have you know probability distribution of this is the next token and then this token is added to the final text generation and then it's again passed and you know this whole process you know goes on repeat and repeat and repeat as we talked about already and each token is generated once one token is generated at one time so it is an autoregressive process of you know generating one token added that to the input then generated the next token adding that to the input then generating the next token
## [21:00]
are we clear on this is this still fast or is this still slow is this the right pace and do you understand everything
cool yeah now it's better
great
## [21:30]
cool
so now the next part is to basically how self attention or attention is working inside the transformer block
transformer block basically contains two things
attention and feed forward layer
attention and feed forward layer
and different blocks of these
so attention feed forward
attention feed forward
attention feed forward
feed forward
is nothing new we have already learned about it
it's basically just a simple neural network
so we pass everything we learn from you know
attention self attention
that information is passed to a neural network
## [22:00]
it basically condenses it
get
retrieves a lot of context from it
and then passes again to the next transformer block
that that you know does more work to it
and finds more contextual words
or contextual information
and then that is passed to the next feed forward
feed forward layer
so transformer block is basically
self attention feed forward
self attention feed forward
feed forward
feed forward layer is basically just a simple neural network
that we have already learned about
and we'll see how that works with the transformer method as well
but the thing we are learning right now
## [22:30]
is the self attention
how does this part of the model work
and what is really is
cool
95% of the vote says yes
so we'll go ahead
self attention is basically you know
it is a method to basically
assign importance to each word
so let's say we have a sentence
the cat sat on the mat
basically the cat and mat should relate
and sat and cat should relate
so for us to handle this
we use attention
what attention will do
## [23:00]
is that it will each
it will pick each word from the sentence
and then do some you know
mathematical work with every other word
so the first token would be the let's say
then the would pick up
and it will do something with cat
then sad then mat
right
so every token you know
talks with another token
every other token
and it retrieves
so you know get some information out of it
and based on that information
it assigns data score
that okay
this word is not much relevant to me
so I'll give it a less score
this word is very much relevant to me
## [23:30]
and you know
add something to my information in this class
or in this sentence
so I'll give it a higher score
so on
so every word
talk to every other word
learn something from it
and then say
do I really need this information in me
yes or no
and based on that
it assigns the different importance score
self attention is basically
assigning different importance score
to different tokens in the sentence
this is what self attention
the whole idea of self attention is
is to basically process information globally
rather than sequentially
## [24:00]
so we are not you know
moving sequentially
each word is talking to every other word
and that is basically a globalization
so we can add once
learn about the whole sentence
and you know
focus on the most important part
and remove all the noise
this is basically what
the whole idea of self attention is
and I would say a bit high level overview
of what attention is actually doing
it's basically just assigning a
important score
of what should I you know
look into more
and what should I give less information to
that's it
the second part of that would be
## [24:30]
yeah we have already talked about it
attention is a method of you know
filtering noise
and dynamic weighting is basically
you know
the one the thing we just talked about
just a second guys
just a second
you
## [25:00]
sorry sorry someone was at the door
can you guys see me
can you guys hear me
all good
yes or no
just a quick poll
cool cool cool
yeah 95% that's great
so do we understand now
the high level overview
and the recap also
is this this right speed
## [25:30]
let me know
so the idea is basically you know
giving important score
to every other token
basically every word asked that
okay what's the meaning of this word
what's what what is my meaning
what is the meaning of this word
that I'm talking to
and is the meaning really important to me
should I pay attention to it
that's what basically
you
## [26:00]
you
you
## [26:30]
you
you
## [27:00]
you
you
you
you
you
## [27:30]
you
you
you
you
you
## [28:00]
you
you
you
you
you
## [28:30]
you
you
you
you
you
## [29:00]
you
you
you
you
## [29:30]
you
you
you
you
## [30:00]
you
you
you
you
## [30:30]
you
you
you
you
## [31:00]
you
you
you
you
## [31:30]
you
you
you
you
you
you
you
you
you
you
the self-attention is doing and based on that it gives that word an important score and that
## [32:00]
important score with i can look at it i do not have to do this calculation again i already have an
important score and based on that i can you know we can choose oh okay this word is important to me i
should pay attention to where it is used and why it is used and leave all the other words that is
basically filtering noise and removing irrelevant words dynamic waiting is basically you know
## [32:30]
assigning different weights based on the importance if some word is you know not very relevant is just
you know full stop let's say something some word that is not adding any information to the sentence or
to or to the context that is given very less score while something that is adding adding you know
information about male female gender height all of these things you know noun pronoun adjectives all
those things would be given very high importance then you know something which is very not important
this is basically the whole idea or the whole overview of self-attention of what is the actual
## [33:00]
idea behind it it is basically rather than you know going sequentially and talking to one word at a time
we talk to every word at once and when everyone talk to every other word at once it gets some
information okay that this sentence even if they are far apart they will know that oh i am related to
this word and not this this is what i mean this is what i should give importance to
now do we get an overall idea of what's happening is this better than earlier
## [33:30]
okay great 95 that sounds good cool now let's get into the query keys and value parts
so you remember we got embeddings then we got positional embeddings we added those two together
we got our final input embeddings but before you know things goes into transformer blog or you know
actually goes into the self-attention kind of thing one more stuff happens we basically take the input
## [34:00]
embeddings and create three other matrices or embeddings from it those are basically at the
start they would be random you know as every other thing that we are going to learn and these three
embeddings that we just created are called queries keys and values these these basically are the main
thing that is you know doing everything in the attention and is responsible for assigning the
different scores and all of that if you look at this diagram right here
let me zoom it in
## [34:30]
this is basically what's happening we have uh if i bring my pen so here we have let's say our input
embeddings which is basically our embeddings plus positional embeddings these embeddings are you know
broken down into three different kinds of matrices one is called queries one is called keys and one is called values
at start they might be same at start they might be different because we are assigning you know random
words to it even let's say this was w it can be yeah it's just you know three copies of this input
## [35:00]
embeddings and we call them three different names query keys and values this is basically very simple
thing we have an input embeddings we create three copies of it one is called query one is called keys
and one is called values let's see what the idea behind this is if you look here we have mentioned what
the are actually trying to do and what you know people are still able to understand okay this might be
happening inside the self-attention head and these are what queries keys and values are helping us to
do we'll have one or two intuitions here or you know different kind of analogies that can help you guys
## [35:30]
to understand
Thank you.
## [36:00]
So query as I asked each word will you know so now what's happening is each token will
## [36:30]
have three different you know ways one each token will have one query one vector one query
one key and one value each each token would have these three because we just learned that
every input embeddings is you know copied into three different stuff which are queries keys
and values so every token will have these three things now queries keys and values so now every
three token every token has these three things that's the first thing that you guys have to
## [37:00]
understand now let's look into what query is what key is and what value is if you look here
I mentioned query by the name suggest is basically it's a query or a question for something someone
else query will basically be what am I looking for each word will ask let's say my name is
Rishabh in that we pick up my token this my token will have a query token or a query embeddings
that will basically be asking that what am I looking for what is the most relevant information
that I have to find for myself it can be name it can be Rishabh right that is the first thing
## [37:30]
what is the key vector doing key is doing basically what do I contain my will say my token would say
that this is the this is what I contain and that would be the key thing that would be the key embedding
the key vector the third thing is what value this value is the you know the real information that
is has we'll basically look at it you know from the db perspective you if you have if you guys all know
about databases we also have queries keys and values something like that in databases too and one fun
## [38:00]
thing is that attention or the attention is all you need paper first of all came out from you know
google from Vaswani and all the other people they basically picked up these queries keys and value
because google if you look at it is a database company and you know that made the most sense for
them it is just yeah just a fun fact so are we clear on this do we know what embedding what
positional embedding is how are we getting the input embeddings and what basically are just just for
now what basically are qkv they're basically copies of the input embeddings we copy them three times one
## [38:30]
is query one is key and one is value query is what am i looking for query is basically asking okay
this is me and this is what i want so it's basically asking okay what am i looking for what am i looking
for it will ask every other word that key is basically what do i contain what do i contain yeah
basically you know english what do i contain mean what is my value what do i contain and value is
basically what information do i offer if someone comes to me and ask something this is the information
## [39:00]
that i will provide them so these are the three things or these are the three vectors or three
embeddings that are very important or you know the key of the self-attention thing
so we get the idea do we understand that how we are getting these query keys and values and do we
## [39:30]
understand them like query is basically if you look at if you think about what a query is right
in a db or anywhere in your life someone says they had a query is basically they are looking for
something they are looking for an answer you only have a query when you are looking for an answer
right key is basically your value or what whatever you contain and then value is the information you
## [40:00]
can actually offer to them value is the information you can actually you know offer to someone when they
ask them do you understand this very basic thing very basic thing to start with is basically you
understand that okay we have an input embeddings and from that we know derive three different vectors
or three different embeddings which are query key and value do you get this 85
## [40:30]
okay 83 okay once again so we have input embeddings cool we from this we derive three different embeddings
one is query one is key and one is value now let's look at it once again what is query what is query
basically mean what is key meaning and what is value mean query basically means what am I looking for
## [41:00]
if we have any sentence like the let's take this sentence the three roles of every word right in
this we have one two three four five six tokens let's say what is the meaning basically this the token will
have three three query are there
## [41:30]
three embeddings which are query key and value what does it mean
the vector will have one embedding which will be basically asking the question of what am I
## [42:00]
looking for or what do I need it will have second embedding which will be the key embeddings and that
will mean that okay this is what I contain this is what I can provide this is what I contain right
and then the third embedding which will have is basically the value embedding
which will basically be if someone comes to me and ask anything this is the information I can provide
so this DA will contain these three things query keys and values query would be what am I looking for
## [42:30]
or what is you know what am I looking for what do I need to find key would be what is my value what do I
contain and value would be if someone comes to me what can I answer them or what information can I provide
them about you know anything do we now understand this do we have a better idea of this not really hard
if you just think about it what a query is query is basically asking someone you why are you asking
someone's anything because you need to know or you need to find about something key is basically you
## [43:00]
know for a query we have a key which basically relates what do I contain and what yeah what is my you
know whole composition what do I look like what do I what am I made of all of that and value is something
like if someone comes to me and ask me something this is the most information I can provide to them
do we get this better than 85 let's say clear my drawings and close this we have input embeddings
we copy it three times query keys and values query means what am I looking for you know basically query if I am
## [43:30]
if I have a query it's basically I'm looking for an answer that's it that's the whole point and key
is basically what do I contain and value is some if someone comes to me and ask me something this is
the most information that I can provide to them about me these are the three things this is the core
idea on what query keys and values were made on and we'll see how these are you know next used into the
formula of self-attention to basically derive the attention score so you know the importance scores do we get
## [44:00]
this now that how we are getting these query keys and values and what do they actually mean by contextualization
or anything 90 percent okay for the 10 percent let me open chat once and see what's happening
chat chat chat chat
yeah
okay most people are saying clear clear clear do we do do we do it for each token yes for every token
## [44:30]
we'll have query key and value for every token that's the whole point for every token we'll have query
keys and token query keys and values why is that because everyone needs to need to ask every other word
every word need to give information about it to every other word every word should know that what is my
real value this is why every word would contain the three value three embeddings query keys and values
what is the source and as in where are the return from the llm there's no source we are at this
## [45:00]
stage after you know getting the embeddings getting the postal embeddings and adding them together we get
our input embeddings that are going to pass into the transformer block this is where we make these three
new embeddings query keys and vectors why do we do it it was just an experiment if we later see at the you
know formalization of how they did and how they thought of it it it basically comes down to this that
they basically wanted to compare you know basically match two different words which are very far along
and how did they do it they basically came up with the names of query keys and values not to be surprised
## [45:30]
it's the paper came out from google google is a database company query key and value are the same
things you learn in a database if you are learning about it so that's you know the major part of it
they are not generating you know from randomly anywhere after embeddings getting to the transform
block they are transforming to three different embeddings query keys and token each token would have
these because each token you know wants to know some answer each token wants to give some answer and each token
wants to know about itself as well now do we get it I'll do a poll once again and try to use Excalibur as well
## [46:00]
I have tried to you know use as much diagram as I can here but if needed I'll use Excalibur
91 let's open chat once more what's happening stop stop stop yeah some people say easy easy
## [46:30]
different between key and value is basically value is you know I want to know about me what information
to actually contain that is key and value is basically if someone comes to me or something
what information do I provide to them one is for myself one is for the other and query is basically
what I'm looking in other people that's it are the are the values of these same no you know at first
we initialize everything randomly so yeah we multiply the input embeddings with something
## [47:00]
and then we multiply them and then we get you know random initializations at the start since
we have already talked about why stuff starts at random and as we train them they get adjusted
and that's how the training method works I would like them okay can you show it how it works yeah if you
go to the yeah let me be body graph
## [47:30]
if you go to this website let's say let's see
i've already share this but let's you know go through this let it open
okay
i pressed back sorry
## [48:00]
if
Thank you.
## [48:30]
Thank you.
## [49:00]
Thank you.
## [49:30]
Thank you.
## [50:00]
Thank you.
## [50:30]
Thank you.
## [51:00]
Thank you.
## [51:30]
Thank you.
## [52:00]
Thank you.
## [52:30]
Thank you.
## [53:00]
Thank you.
## [53:30]
Thank you.
## [54:00]
Thank you.
## [54:30]
You can see clearly we have our positional embedding on this side.
We add them together and we get our input embeddings.
Cool.
Are you clear on that?
That's the same thing we learned on the slides.
Moving ahead.
Let's see.
Now, if you look at it as yeah, this is basically the transformer block.
You can see that we have our input embeddings that came here.
## [55:00]
We normalize it.
Normalize basically mean we, you know, normalize every value from it to make sure that no value
is too small, no value is too big so that, you know, it's easier to do mathematics or,
you know, matrix multiplication.
This is something, you know, very intuitions, very nothing, you know, nothing to learn about
extra, it's basically a normalization so that we can perform, you know, faster calculations
and, you know, not exploding, not go very minimal and not go to very small numbers, not go to
very big numbers and to keep things stable.
This is that.
## [55:30]
So we have our input embeddings and then if you see for every token, we have query vector,
key vector and value vector.
This is basically the part that I'm telling about.
This input embedding is converted for each token into a query part, into a query vector, into
a key vector and then into a value vector.
Let's see it in real time, how does that happen?
So it went by through pretty fast.
But if we look at it clearly, this is our input embeddings after, you know, normalization
to make sure that no word is too big, no word, no, no value is too big, no value is too small.
## [56:00]
Just that it's still the same input embeddings.
And then for every token, we have our query vector, key vector and value vector.
Query vector, key vector, value vector, query vector, key vector and value vector.
This, this is basically what I'm telling about.
And this is basically how we, you know, diverge into make three different heads out of it or
three different embeddings out of our layer normalization or basically input embeddings.
Now, how do we get it?
If I come back to this polls and quizzes, now, now do you get a better idea?
## [56:30]
Okay.
What are we missing?
It's still at 90.
Okay, let's open the chat.
Okay.
How are query, key and value vector at embedding level?
## [57:00]
We are basically creating them out of embeddings that the same thing from embedding from the
input embeddings.
We created these three new vectors, query vector, key vector and value vector.
Basically asking everyone or basically asking, asking the question of this is what I'm looking
for.
Do you have my answer?
Do you have my answer to every word it asks that key is basically what is my value?
What is my true value?
## [57:30]
What do I contain?
And value is if someone else comes to me, this is what I can give to them or this is what
I can offer.
Yeah, this is the, yeah, this is how, how, how small you can break it.
I mean, the best you can break it out, both visually, both, you know, from diagrams or
for the visualization we did.
Okay.
Please move, please move, please move.
What is example?
Explain with an example.
Same.
If you have N tokens, we'll have N different key KQV, KQV, KQV and they will do the all
## [58:00]
do the same mathematical calculation and come to finally get the attention score.
So KQV are just bunch of embeddings put together for convenience.
Yeah.
To make it work.
They had some, you know, experiments, whatever they thought of in Google to basically work
out with it.
So they put out these three things so they can, you know, manipulate them better and get
better information out of them.
That's just it.
Don't worry about this.
This is not something which is, you know, coming from a book or a mathematical concept
that actually exists, but something they made and that worked.
## [58:30]
People are not voting.
Okay.
That might be something.
Yeah.
Oh, yeah.
Also, we'll check it.
Cool.
Most people say yes.
Yes.
Yes.
Okay.
We'll move ahead.
Finally.
So now we understand what after input embeddings for every token, we, you know, get query vector,
key vector and value vector and what that means.
Yeah.
So I've already explained the database analogy.
If we look at it, let's look at it once again in databases.
## [59:00]
What happens since we basically look for exact matches.
So if I ask for, you know, a value, I want to get that value as it is.
That happens in basically databases.
We want exact matches to come out or, you know, give to me from the database.
You can understand attention as soft lookup.
It will do partial matches or, you know, you can say fuzzy matching that, okay, this might
match.
This might match.
This might match.
This is not the exact match, but this can also match.
This can also match.
This is basically, you know, hard lookup or soft lookup lookup, DB is do hard lookup.
## [59:30]
You can do hard lookup in DBs, right?
You can find the exact match.
If this exact match is there, then only return me the stable or whatever the value is.
Soft attention or soft lookup, basically attention is basically give me partial matches.
Don't worry if that is not matching exactly.
But, you know, if it is matching in any way, return it to me and I'll think about it if I
need to pay importance or not.
Cool.
Now we'll see how do we compute these KQV.
Now we have our KQVs.
But what do we do with this?
How do we get the final attention score with it?
## [60:00]
Or how do we put them in the equations?
Yeah, it is the same word.
A single word embedding is multiplied by three separate.
So we have our single input embeddings that is multiplied with some random WQ, WV and WV.
And from that we get KQV, right?
Let's say our input embedding.
Okay, let me open the next character.
Yeah.
## [60:30]
What was I telling about?
Yeah.
So let's say we have our input embeddings named S.
Right.
Is it big enough?
Cool.
And then we want this is basically our input embeddings and we want them.
We want this to convert into query keys and values.
So what basically happens is we basically have three different
learned or random parameters at first, which is WK, W, W query, weight,
query, weight, key and weight value.
These are basically can be random at first or can be not.
## [61:00]
We multiply S with, you know, yeah, we take S, we multiply it with this,
then with this, and then with this.
From this, we'll get our Q.
From this, we'll get, yeah, I can write in this.
From this, we'll get our V.
And from this, sorry, from this, we'll get our K and from this, we'll get a V.
If I put it together, this is basically what it looks like.
From this, we'll get this.
## [61:30]
And then we can have this and this.
This multiply our input embeddings is multiplied with some random weight.
We get query with some other, another random weight.
We get keys.
And with some, another random weight, we get values.
Now, is it clear?
Now do we get it?
How they are?
Basically, how do we get KQV for each token?
And each token has these.
Why do we have?
Why do each token need this?
Because each token need to ask something.
Each token has some of its own information.
And each token wants to, you know, provide some information to the other.
## [62:00]
So that, so that everyone can learn together.
Cool.
We can move ahead.
So that is basically projection matrices.
We have our input matrix.
We multiplied it with some three random values.
We get query.
We get key and we get values.
By as the model trains, these, these weight or these random values get changed.
As they get adjusted via the training process.
And finally, at the end of the training, we get something, you know,
meaningful and something faster.
We've already talked about it.
## [62:30]
Q is basically the searcher.
It will look for, what am I looking for?
It will find, it will ask every other word that.
Oh, what am I looking for?
What am I looking for?
What am I looking for?
Are you my answer?
Are you my answer?
Are you my answer?
It will ask every other word that.
And then it is basically searching for its answer.
V is basically the content.
This is basically what I can provide.
If someone asks me and comes to me and ask a question.
This is the information I can provide to me.
Cool.
And yeah, we've already talked about keys.
And now let's look at the attention formula.
So we understand how input embedding is made.
## [63:00]
We understand how key, Q, K, Q, V are made and how they are made.
Multiplying them with different random values
and then getting the final Q vector, key vector and value vector.
Why?
Because everyone needs to ask something to the other word.
Everyone needs to provide some information to the other word.
And everyone needs to know its own information, right?
Its own meaning.
That's basically the three key parts you need to learn about
to know about query keys and values.
And what do they mean?
You know, intuitively.
Now, if we look at it, the formula might look, you know,
## [63:30]
Oh, what is softmax?
What is, you know, Q, K, T?
What is this D, K?
And what is this V?
Let's break down everything.
This is basically attention takes in three parameters.
This is basically how you write math, right?
Or how you write code.
If you have a function, let's say the attention is the function here.
It takes three input parameters.
What are they?
One is query.
One is key.
And one is value.
We just learned how to make them.
And now let's see how do we calculate attention out of them.
## [64:00]
Are we clear on this?
Do we have no idea?
Are we clear on this?
Are we understanding everything?
Basically, the same thing that I'm going over for the last 20-30 minutes of Q, K, V,
and what do they mean intuitively?
90% that's very great.
Okay.
Great, great, great.
So yeah, let's look at it.
So we have a function attention.
It takes in three parameters, Q, K, V.
What is the first thing that's happening?
## [64:30]
If you look at it, we have Q, K, T.
What is K, T?
If you think about it, K, T is basically K transpose.
If you have learned about matrices in your 10th class or 12th class,
you basically understand what a transpose mean.
If not, if not, let's see.
So let's see for the ones who don't understand what a transpose is.
We'll see what a transpose is, what is the transpose of a matrix.
Example, yeah.
So we have, let's say, A matrix with this row and column 1, 3, minus 2, 7.
## [65:00]
So the transpose of it, A transpose or A T would be 1, 3, 2, 7.
You will see the row is changed by column and column is,
column comes in the place of row.
That is basically what transpose is.
This part moves here.
And if I change the color, this part moves here.
## [65:30]
Do we understand what a transpose is?
Do we understand what a transpose is?
For the people who did not at first.
Now, do we understand what a transpose is?
Yes or no?
Very basic thing.
Thank God.
You guys know, even 10% of the people are still saying no.
So now I do have an idea of what's really happening.
Fun, fun.
Oh, let me clear the drawing ones.
## [66:00]
Yeah.
So now we understand what a transpose is.
So we have our query.
We have a query vector.
We have a key vector.
We transpose our key vector.
Why?
Because we want to multiply that.
So if you know how matrix get multiplied, let me write it.
If you know, I hope everyone knows.
So let's say if we have a matrix of three, four, and if we have a matrix of.
Three, four again.
Because if you think about it, this is what query and key look like.
Right.
## [66:30]
If we have this.
This basically means three rows and four columns.
Three rows and four columns.
This is what query and key looks.
Can you multiply these as it is?
If someone gives you query vector and key vector.
Can you do a matrix multiplication between them?
This will tell if you have done your 12th correctly.
If you have given a query vector.
If someone gives you query vector and key vector.
This is what they look like.
Query vector is 3,4 and key vector is also 3,4.
Will you be able to multiply these together in this form?
## [67:00]
Yes or no?
Well, it's 60, 40 guys.
It's 60% says yes.
40% says no.
This is the day I wanted in my life, right?
On a Saturday night.
This is what I wanted.
This is what I wanted.
So.
## [67:30]
Let me open chat once.
What's what is happening?
Are you just.
Okay.
Okay, yeah.
We have the same.
Yeah.
Fine, fine.
Okay.
Yeah.
For the.
Yeah.
For the people who don't know.
Don't worry.
It's the.
## [68:00]
Yeah.
It's the fun thing.
Cool.
So.
So.
This is.
Yeah.
Good image came in.
We have this.
3 comma 2 comma 3.
This is basically two rows and three columns.
You understand.
This is a row and this is a column, right?
So we have 2 comma 3.
And if you look at the other matrix.
This is 3 comma 2.
We have three rows and two columns.
These are basically.
This can be multiplied together.
Why?
Because 2 comma 3.
## [68:30]
And 3 comma 2 or 3 cross 2.
If we multiply these together.
These two basically gets cut off.
And the final vector would be of 2 cross 2.
If we do the whole calculation.
The final vector would be of the.
You know position 2 comma 2 or 2 cross 2.
This is basically how matrix multiplication works.
If you know your.
Yeah.
These things are same together.
For the people who don't understand it.
This is the easiest way to learn.
Or to basically get the idea of what's happening.
Is basically if the last.
## [69:00]
If the size of the matrix are like that.
You know other of these.
If this is like to.
Let me clear my drawings once.
And.
If you look at this.
This is not fun.
Yeah.
This is.
It's a two finger operation to multiply matrices.
So you go by this.
Basically.
Yeah.
This is 3 comma 3.
And this is 3 comma 1.
So what would.
What would you think the final output would be.
3 comma 3.
And 3 comma 1.
So both three of these would cut together.
## [69:30]
And the final would be 3 comma 1.
This is basically how you do matrix multiplication.
So if you have something like.
3 comma 3 comma 4.
And 3 comma 4.
You cannot multiply this.
Because.
In here.
If you see.
4 and 3 cannot be.
You know.
Just removed.
Because they are not the same thing.
And if you.
Even if you try to do this.
You will not be able to multiply these two vectors.
So how do we multiply these two vectors.
And basically.
How do we take a dot product between them.
We basically need to transpose this.
And we just learned what a transpose is.
Transpose is basically.
Changing columns with rows.
## [70:00]
And rows with columns.
So if you take a transpose of this.
It will become.
4 comma 3.
That is correct.
Right.
Everyone gets it.
Yes or no.
Relaunch poll.
Yes or no.
Yeah.
Great.
Now everyone gets it.
98.
99.
Great.
Finally.
So now we will be able to multiply this.
We will be able to take a dot product between this.
And what would it be.
It would be 3 comma 3.
Right.
Because 4 gets out yet.
## [70:30]
Yeah.
Cool.
So this is how you multiply a matrix.
So if you look at the first point.
Dot product.
They are multiplying.
Or they are taking a dot product.
Between query.
Query.
And key.
Why are they taking.
A transpose of key.
Because they cannot.
Directly multiply query.
And keys.
Because they are of.
You know.
Same configuration.
They have the same rows.
And they have the same columns.
And if they.
You know.
Just go and try to multiply them.
As it is.
They won't be able to.
Because they will.
You know.
End up with the same problem.
## [71:00]
We had just right.
They will.
They will also have.
3 comma 4.
And 3 comma 4.
So they need to take a transpose.
Of at least one.
So they take key transpose.
Now that is the first thing.
That is how you multiply.
Or take a dot product.
Between the matrices.
Now the second part of this problem.
Or the second part of this is.
Do we know about dot product.
Do we know what a dot product is.
Yes or no.
Do we know what a dot product is.
Yes or no.
## [71:30]
Yeah cool.
85 percent says yes.
We will just look at its definition.
What is the mathematical definition.
To learn on the go.
Dot product is a fundamental operation.
Between two vectors.
Correct.
Correct.
Correct.
Dot product basically means.
A B cos theta.
Correct.
Correct.
Correct.
What.
Does.
Dot.
Product.
Between.
Two vectors.
## [72:00]
Actually.
Give me.
Intuitively.
Let's see.
This is how you can ask questions.
Okay.
The dot product.
Intuit intuitively measures.
How much one vector is.
Align with the.
Align with one or another.
Right.
So if you have one vector.
And if you have another vector.
It.
Dot product basically.
Tells them.
How similar.
A vector is to B vector.
That's the easiest definition.
It basically.
Tells the similarity.
Between a vector.
And B vector.
Now.
Do you get it.
## [72:30]
For the people who didn't.
For the people who didn't get it.
Dot product is basically.
Finding similarity.
Between two different vectors.
It will give.
If they're in the same direction.
The dot product.
Will be high.
If they're in a.
If they're in the same direction.
Like this.
Both the vector.
And pointing in this.
In this direction.
They would have same.
Let me open.
Xqlid row.
To basically.
Show this.
Where is that.
So if we have a vector.
Like this.
And if we have a vector.
## [73:00]
Like this.
What do you think.
Would be the.
Would.
Would they have a high.
Dot product.
Or low dot product.
If high.
Say yes.
If no.
If low.
Say no.
If I say yes.
If low.
Say no.
If we have two vectors.
Like this.
Will they have.
High dot product.
Or low dot product.
Great.
Great.
People do get it.
It's 96.
So yeah.
Vectors in the similar.
Direction vector.
Pointing in the similar.
Direction will have.
You know.
Yeah.
And if.
They are in a.
Opposite direction.
## [73:30]
They will have.
Zero similarity.
Because you know.
They are completely.
Opposite to each other.
So that's how.
Dot product works.
And the other thing.
We learned about.
Is basically.
How we multiply them.
So now.
We have solved two.
Problems.
That we cannot.
Directly multiply.
Query and key.
Or basically.
Take a dot product.
Between query and key.
So first of all.
We take the.
Key transpose.
Right.
Because.
Yeah.
We want to.
Take a dot product.
Between them.
Now.
Why do we want.
To take a dot product.
We want.
To find similarity.
Between every key.
And every value.
Every query.
And every key.
Why.
If you.
If you go back.
## [74:00]
And you know.
Think about.
What the definition.
Of query and key was.
Query is basically.
What am I searching for.
And key is.
What is my content.
Right.
What.
What content.
Do I provide.
This is basically.
Every query.
And every key.
Every query of this word.
And key of this word.
Goes and ask that.
Do this.
You know.
Vector dot product.
Similarity.
And find out.
The similar or not.
This is how they find.
If the.
If you know.
This is how query.
Find that.
Okay.
Is this key.
Answering.
Is the.
Is this key.
Does this key.
Have my answer.
Does this key.
Have my answer.
## [74:30]
Does this key.
Have my answer.
So it goes on.
Asking that.
And this is basically.
The mathematical way.
Of saying that.
I'm asking you a question.
Are you similar to me.
Dot product.
If high.
If the dot product.
Is high.
Yes.
You are similar to me.
You might be my answer.
Yes.
Oh no.
You are very dissimilar to me.
You are my answer.
Do we get.
What does.
Q K transpose mean.
And how.
It's.
You know.
Happening in query.
And key.
Query is basically.
Asking it.
If they have high.
Dot product.
Which means.
High similarity.
That might be the answer.
This is basically.
How mathematically.
You get the answer.
## [75:00]
For that word.
Or for.
Yeah.
The query.
Which we learned about.
Intuitively.
In the.
Last slide.
This is how.
Mathematically.
You get the answer.
For that.
Now.
Do we get it.
Yes or no.
Great.
Great.
Great.
93.
Fun.
Finally.
Finally.
Yeah.
Now people.
Do understand this.
Now.
Yeah.
Now.
If we move.
To the second term.
We have our.
Query.
And key.
We have the similarity.
Between these.
And then.
We multiply.
This by.
Root.
Root of.
DK.
## [75:30]
What is DK?
DK.
Is basically.
The dimension.
Of keys.
We have our.
Keys.
Keys.
Yeah.
So in here.
It would be.
You know.
Four.
Come on.
Three.
Come on.
Four.
So yeah.
Four.
Dimensions.
This is basically.
Just to prevent.
This is another.
Normalization trick.
So there's.
There are a lot.
Of normalization trick.
In machine learning.
Why do we need.
This much.
Normalization.
Because yeah.
And if you think about.
If you think about it.
Numbers can get very small.
And numbers can get very big.
Just to you know.
Maintain.
You know.
This healthy.
You know.
Cut off.
That neither.
They get too small.
Neither.
They get too big.
We do some kind.
## [76:00]
Of normalization.
So for every layer.
We do layer normalization.
Or you know.
Bad normalization.
And for this.
Specifically.
Attention.
To you know.
Not blow up.
And to make sure.
That you know.
When we do.
Back propagation.
That differentiation.
Of the gradients.
Do not you know.
Either blow up.
Or you know.
Completely go to zero.
Just to make that sure.
We use this normalization trick.
Which is basically.
You know.
Divide the.
Whatever the similarity.
We got.
With dimensions of K.
This won't affect.
You know.
Similarity.
Because.
That would basically.
Relatively come down.
And if anything.
Relative.
Is coming down.
That basically.
Means the same thing.
## [76:30]
It is basically.
You know.
On a smaller factor.
But still means the same thing.
There's just a.
Normalization trick.
So don't worry.
Too much about this.
You should basically.
Understand that.
I have a key.
I have a query.
I take the transpose.
Of the key.
Because I want to.
Take a dot product.
Between them.
Why do I want to.
Take a dot product.
Between them.
Because we.
Earlier.
We earlier.
Learned that.
Oh.
Query means.
What am I looking for.
So query.
Needs the answer.
For it.
How will the query.
Get on.
Query.
Get the answer.
For it.
By taking the dot product.
Right.
This is how.
It will do it.
## [77:00]
And the.
Scaling part.
We have already.
Talked about.
It's just.
The normalization.
Trick.
To make sure.
That the gradient.
Flow.
Is very stable.
Whenever we.
You know.
Do the back propagation.
And continue with training.
Nothing gets zero.
Or nothing gets.
You know.
Too high.
To work with.
Just to make sure.
That everything is stable.
And everything is.
You know.
Fun.
Fun to work with.
We add this.
You know.
Normalization term.
Don't worry about.
The normalization.
Cool.
Oh.
What.
Did I open.
Are we good with it?
Are we good with it?
Doing.
## [77:30]
Once more.
Sorry.
Where's the.
Pool.
Now.
Do we understand.
This.
That.
How.
We are.
You know.
Finding the answer.
For query.
Why dot product.
And similarity.
And why.
We are doing.
The scaling.
Because we want.
To make sure.
That when.
We are doing.
The back propagation.
Or when.
We are doing.
Any kind of.
You know.
Mathematical.
Function.
Or mathematical.
Operation on it.
We want it.
To be.
You know.
Between.
Stable numbers.
Neither.
Too low.
Neither.
Too big.
Because if.
That.
You know.
Happens.
It's very hard.
To work with them.
And it might not.
End up into a very good training.
This is not something.
## [78:00]
You know.
They initially came up with.
But when they trained.
And find out.
Oh.
At this stage.
The gradient.
So the you know.
Back propagation.
Is completely dying off.
And nothing.
Is getting past the stage.
Something is wrong.
At this stage.
This is how.
They came up with.
Right.
This adding.
This normalization down.
So.
They thought.
Oh.
Something is wrong.
Happening here.
At this stage.
Of this attention.
Calculation.
And we are not.
Able to.
You know.
Move fast.
Via back.
Move past.
This via back propagation.
So we need.
To solve.
What's happening.
Then they dig.
Through it.
And they found.
Oh.
Because of this.
You know.
Query.
Key transfer.
## [78:30]
In the similarity.
The value.
Might get too big.
Might get too small.
And the gradients.
Might completely die off.
This is how.
They find it.
Initially.
They would have.
Just thought.
That query.
Dot.
Key.
Would work.
And we'll.
Find the similarity.
And do the rest.
Of this stuff.
Now.
Do we get it.
Why?
We had normalization.
And it's just.
Something you learn.
6.
## [79:00]
Cool.
Okay.
Now.
Okay.
This.
Both.
These things.
Are wrapped.
In a soft max.
Soft max.
Is a special.
Function.
This way.
So inside.
This.
Whatever.
This is.
Right.
Query.
Dot.
Key.
Divided.
By.
Your dimensions.
Or.
Whatever.
This.
Normalization.
Is.
This.
Can.
Be.
You know.
More.
Than.
One.
More.
Than.
More.
Than.
20.
Right.
Because.
We don't.
Know.
We have.
Not.
Done.
Any.
You know.
Much.
On.
It.
Soft.
Magus.
Soft.
Magus.
Is.
Basically.
Something.
Which.
## [79:30]
Basically.
Compresses.
This.
Down.
And.
Brings.
Everything.
Between.
Zero.
And.
One.
So.
If.
We.
Look.
at.
It.
Just.
A second.
Yeah.
Soft.
Max.
Function.
Converts.
A.
Vector.
Real.
Number.
Into.
Probability.
Distribution.
What.
Does.
This.
Mean.
Probability.
Distribution.
Means.
Basically.
Summing.
Up.
Or.
Basically.
Making.
Everything.
Come.
Between.
Zero.
And.
One.
Why.
Zero.
And.
One.
Because.
It.
Is.
Easy.
## [80:00]
For.
For.
Us.
To.
Know.
If.
You.
Remember.
At.
The.
Last.
Of.
The.
Transformer.
When.
When.
We.
Are.
You.
Know.
Finally.
Choosing.
Which.
Token.
To.
Take.
We.
Get.
A.
Probability.
Distribution.
That.
Is.
The.
Same.
Thing.
Happening.
Here.
We.
Take.
A.
Software.
Function.
Apply.
Apply.
or whatever the number we are getting and it basically gives us something which is between 0 and 1 and is yeah it basically scale them scale the thing down and brings it between the 0 and 1 kind of thing why is that because it's able to work with it's easy to work with that you know probability distribution and find that oh this is 70% this is 30% rather than some random numbers like 238 142 and all of that that might meet that might meet the same thing but it's very hard to find that on a very big scale it's very easier to find these things on a very small scale which is between 0 and 1
## [80:30]
and this is the formula if you are curious about it if you put the same exact values into this formula it is basically exponential of zi which is your first value exponential of zj which is your second values and you yeah you just do it for k times and sum them up and this is how you get the softmax so if you think of yeah this is an example consider these are the input or whatever the input is 2 1 and 0.1 after applying this formula the sum after applying this formula you will finally get something like 0.66 0.7
## [81:00]
0.24 and 0.24 and 0.10 if you sum all of these together you will get one because probability distribution if you sum all of the chances it needs to be one this is what softmax is doing do we understand what softmax is doing now yes or no
87 88 great great great for the people who still don't get it i'll just repeat it once again it's basically just a mathematical function it basically takes in inputs and converts them or converges them between 0 and 1 so if you look at this example we basically have three values of 2 1 and 0.1 this is not
## [81:30]
so it's very easy to understand that oh what what does this contribute what does this contribute and how much does this contribute to basically ease that out we have a softmax function if we do the softmax of yeah let me go back so if we have let me go with this
## [82:00]
this
this
## [82:30]
if you sum this up what will you get 0.66 plus 0.24 is 0.90 and then plus 0.10 is 1 so this is basically softmax now suddenly after applying softmax we know that 2 1 0.1 basically means that this is 66 percent this is 24 percent and this is 10 percent it basically brings them down to a probability distribution and it's much much easier to work with and basically understand as a human
and even as a machine cool let's move back now do we understand what a softmax is with an example it basically converts it down converts the thing down from higher values and brings them down to 0 and 1 why is that because it's easier to you know for a human to read it or you know any any statisticians to read it that this much contributes this number contributes this much this is 66
## [83:00]
etc etc etc relaunch the poll relaunch are we clear on the softmax 1995 great finally we have calculated a big part we have calculated this humanity we have calculated that oh this is what I contain this is my key this is what you want let's see if we are correlating with each other if I am your answer and if you are my question let's do that that's done now the final thing is finally we do the weighted sum weighted sum basically means that whatever we got out of you know this if you go back to xqlid row
## [83:30]
yeah this this is basically what we got out from softmax let's say query key transpose by dk and softmax gave us this what weighted sum will do is it will bring its vector matrix and multiply it with this what will it give it basically each word would say this is my real information and this is what you have already computed add mine if you want and use that if you want because this is what I can provide for you everyone everyone will do this and it will basically change the information if it wants or not this is basically yeah finally we are just multiplying with value with value vector what was value vector value vector was if someone comes to me and basically ask anything this yeah value vector was this is the most information I can provide about myself or this is the most information I can give out
## [84:00]
that's what it's actually doing after this whole calculation it will basically go and you know give everything this is the information for me this is the information for this this is the information from a this is the information from b this is the information from c take it use it if you want use it if you want otherwise don't worry about it this will basically you know give us more context of a representation so if you if we now really look at this formula is it really doing anything it's basically just computing that okay to my question and to my key we basically calculate similarity okay are you my question are you my answer that's the thing going away going over there everybody to every other word is asking
## [84:30]
Thank you.
## [85:00]
Thank you.
## [85:30]
Thank you.
## [86:00]
Thank you.
## [86:30]
Thank you.
## [87:00]
Thank you.
## [87:30]
Thank you.
## [88:00]
Thank you.
## [88:30]
Thank you.
## [89:00]
Thank you.
## [89:30]
Thank you.
## [90:00]
Thank you.
## [90:30]
Thank you.
## [91:00]
Are you my question?
Are you my word?
Are you my question?
Are you my word?
## [91:30]
Are you?
## [92:00]
Are you?
## [92:30]
Are you?
## [93:00]
Are you?
## [93:30]
Are you?
## [94:00]
Are you?
## [94:30]
Are you?
## [95:00]
Are you?
## [95:30]
Are you?
## [96:00]
Are you?
## [96:30]
Are you?
## [97:00]
Are you?
## [97:30]
Are you?
## [98:00]
Are you?
## [98:30]
Are you?
## [99:00]
Are you?
## [99:30]
Are you?
## [100:00]
Are you?
## [100:30]
Are you?
## [101:00]
Are you?
## [101:30]
Are you?
## [102:00]
Are you?
## [102:30]
Are you?
## [103:00]
Are you?
## [103:30]
Are you?
## [104:00]
Are you?
## [104:30]
Are you?
## [105:00]
Are you?
## [105:30]
Are you?
## [106:00]
Are you?
Are you?
## [106:30]
Are you?
## [107:00]
Are you?
Are you?
Are you?
Are you?
Are you?
## [107:30]
Are you?
## [108:00]
Are you?
Are you?
## [108:30]
Are you?
## [109:00]
Are you?
## [109:30]
Are you?
## [110:00]
Are you?
## [110:30]
Are you?
## [111:00]
Are you?
## [111:30]
Are you?
Are you?
## [112:00]
Are you?
## [112:30]
Are you?
## [113:00]
Are you?
## [113:30]
Are you?
## [114:00]
Are you?
Are you?
## [114:30]
Are you?
## [115:00]
Are you?
## [115:30]
Are you?
## [116:00]
Are you?
## [116:30]
Are you?
## [117:00]
Are you?
## [117:30]
Are you?
## [118:00]
are you my word and that is how the similarity is going forward why softmax because we want
## [118:30]
them to come between a probability distribution and then we finally applied a weighted sum weighted
sum basically means that we finally multiplied it with the v vector that's just a mathematical name
of you know saying fancier things of weighted sum we are basically just giving the information of
every word you know everyone that okay this is the final information and you can this is the last bit
of information you need take it update your weight or update the important score you want otherwise
don't worry about it and skip it do we understand the attention formula do we understand the attention
## [119:00]
formula it's basically every question every query and every key which we learned about earlier
intuitively and what am i referring to this is what i contain this is the information i can provide
now it's like it's this this is how it's written mathematically dot product is basically telling
the answer to query okay this is your key this is your key this is your key this might be your answer
this is not your answer this might be your answer this not your answer and then we finally add what
are information that is left from each word by the weighted sum do we get it do we now get it are you smart guys
## [119:30]
wow 95 great great great great
whoo hi it started off a bit you know one thing happened you know vector matrices
but now people do get it cool cool cool let me see what's on the next slide yeah this is
basically if you think about it everything is a square matrix now because if you multiply query and key
you are basically ending up with n cross n matrices right remember our query dot query dot key
## [120:00]
transpose was 3,4 and 4,3 so we were ending up with the final matrix of 3,3 3,3 is a square matrix
what is a square matrix you might ask square matrix is anything which has the same number of rows
same number of columns so you know both of these things are same every attention matrix is a square
matrix because you know however how we calculate query and key transpose that always gives us a square
matrix this is basically a heat map this if i can zoom this in oh yeah
## [120:30]
yeah the quick brown folks jump for the lazy dog yeah so it's basically doing the same thing this
is the query this is the keys they are basically you know doing a dot product between them if they
if the similarity of them is very high if you have a very you know glowing uh glowing product between
## [121:00]
them else it is very dark so this is how you know if you try to visualize the attention weights of
a whole sentence this is what it looks like the higher the similarity or the higher the attention score
or the higher you know the information whatever the contextualization between them the more it will
glow the more it the more weight it will have otherwise it will have very less weight so over the
over here if you can see every every these of every these things are very low weights because they
don't really matter they are very useless kind of thing and even if we miss them nothing to worry about
## [121:30]
but some are very bright and these basically convey the information that okay if i am conveying some
information to you i am conveying some information to you and this is basically how the heat map looks
like heat map is basically just a way to you know it basically yeah if the value is high we make it
bright if the value is low we make it dark this is what a heat map is and for uh if you think about
it the cat set on the mat if we calculate the query keys and vectors for everything and then apply
the attention formula we'll get a single single number which is the attention weight and that attention
## [122:00]
weight is if it is very large the resultant is very you know bright if it is very low it is very dark
this is how it works very easy nothing extra happening on this page now if we think about the
problem again i went to the bank versus the bank was closed earlier this was a very hard problem to
solve with rnns because yeah if sentence gets too big and if they are you know too noisy
even with the lstms they keep forgetting now attention will you know attention will update the
weight very attention will only pay attention to you know in case of bank it basically you know
## [122:30]
look at the other word which can be you know related to river because it can be a river bank and in the
second sentence if you think about it the bank was closed it will think that okay river cannot be closed
this bank means you know the monetary thing we have in our ecosystem or whatever so based on that
attention will you know change the meanings or change the attention weights now do you get why this
attention things kind of work what's the intuition behind it how do you change that intuition and take
## [123:00]
it it i mean you take the intuition and how do you turn it into math how do you do the answer
finding thing and then you know the doing the weighted summon how is softmax helping you and basically how
did we solve the problem of this kind of similar word meaning different things in different context
are we good with this basically the same thing if you were good with attention if you
understand attention you understand everything else great 90 91 great
## [123:30]
cool let me look what it is in the next yeah post this we are going to have a very fun optimization
trick and then we'll see if we have the time we'll also look at some more fun stuff that happened with
you know reasoning models like deep seek r1 or o1 models if you have but now every model is kind of
reasoning like opus sonnet all of them have reasoning token they take their time before they answer
we'll see how that started how was that initially what is the you know mechanism behind it what's the
## [124:00]
field of machine learning behind it all of that if we have the time but for now
if we take if we'll take a look at the example of the animal didn't cross the street because it was too tired
now the it refers to retired and the animal it doesn't refers to the street being too wide right
the query word sends a query what noun am i referring it's just you know an implication of what it might
be doing it's not exactly this but this is something similar to what the query would be doing it would
be asking this what noun am i referring to and then this query or the it word would ask to the the animal
## [124:30]
then then then cross the street it will ask to every other word the same question and will look for a
key that yeah it will look for a key and if there's a match then the weight would be get updated
and it the meaning of it would you know then also have the meaning of whatever the match was
and this is basically how the query keys and values are able to help us to you know add more meaning
to the ad word by looking at what happened in the sentence earlier or after and based on that update
or you know match the update the attention scores or attention weights
## [125:00]
now let's move to the next slide of maybe the fun part that is about to start so we understand okay
this other yeah okay cool the generation flow looks like generating text token by token we understand
that in a transformer or in a model like transformer we generate token by token we have our input sentence
we pass it through the whole transformer we get our token then this we get our one token output then
this token output is added to the input again passed through the transformer we get our another token
## [125:30]
it is again added to the input passed again to the transformer and then again added to the input
this thing is you know repeated again and again however long when you get your answer right cool
so this is so this is basically what happens let's say the first sentence is the so what will happen
we'll compute qkv then we'll compute attention for it and then we'll see oh the next token for this is cat
we'll add the cat to the input thing then we'll again compute the qkv again the attention and then we'll see
oh the next token to generate is set then we'll again add the cat set and then again compute the qkv
## [126:00]
and then we'll again compute the attention and then we'll see again the next token is added and this
will happen so on unless the sentence sets each step we run attention over the entire sequence right
for every uh for every step we are doing the same attention thing we are generating the query we are
generating the key we are generating value we are putting them in the attention formula and then
from that we you know get the next token if i ask you what's actually being computed like okay before
## [126:30]
that are we clear on this that how the step are working that first token come in we find the q
query keys and values for it computes the attention based on that attention we you know assign it a
different score and based on that a probability distribution and then we choose the most relevant
one this is how first step happens then whatever the output we got that is added to the input and
then again pass to this whole process and then get the next token then that is again added to the input
and pass to the whole process do we get this idea we already know this and now we already also know
## [127:00]
how the qk becomes and how the attention is computed 91 great great great 92 great
now let me open chat for no not right now on the next page
each step we run attention over the whole sequence basically my question is what are we actually
computing at each step if you can answer this then you have really learned or you know really thought
## [127:30]
about it in your head if the question is you can see the steps my question is what's actually being
computed at every step think about it take your time i'll have some water and yeah
yeah meanwhile you guys can think about it and then i'll open chat
but yeah the question is based on this step whatever we have learned only the earlier classes in today
## [128:00]
as well each step we run the attention over we run the whole transformer flow again or the entire sequence
my question is what are we actually computing in every step cool let me open up chat for now
## [128:30]
yeah recap yeah for the people saying please give a recap we already have a have a had a recap of like
five minutes at the start of the class so yeah some people are saying next token some people are saying
query some people are saying keys some people are saying probability one of them is correct
i'll give i'll give i'll give i'll open chat once again and then see if someone again gets it
## [129:00]
cool for the person who said query very great you might have heard it somewhere somewhere or you have
really understood what's really happening so for the people who did not next style next slide will clear
it out okay so what does a new token need for us to compare most of the people said on every step we
are getting a new token that is correct but for getting that new token what are we actually computing
that's my question so let's say when generating token 4 which was owned right in the previous sentence
## [129:30]
what do we compute the new token needs all the new tokens need to attend to all previous token
it needs to look at all the previous token that what has happened to me right
and then it the first thing is it generates a new query because it is a new token it has a new question
to us right so it will always generate a new query and that would always need you know the fresh
computation of you know q.k transpose so that will always happen that's the first thing so if you think
about it whatever word will come next whatever token would come next it will always ask a query because
## [130:00]
it would it would always ask a question because it wants to learn about something it wants to learn
about the other word that has happened into the sequence and that is why it will always have a query
then it will look at previous words keys these are the things that are already computed right
they didn't change because we just added a new token these previous keys did not change and then
if you think about the formula again at finally we do awaited some which basically means for all the
## [130:30]
previous words that have passed you know take their values and multiply with them that also don't
change either so can you see now do you understand what's happening if i open chat again will you
be able to answer what are we actually computing for every new token everyone
query query query query query query query query query query query great that's the idea or you can say
## [131:00]
that was the first optimization that was done in people thought that okay if we really think about
it what every for yeah for every token we generate we need three things right query keys and values let's
look at what they are queries what am i looking for so whenever there's a new token there will be a new query
so that is something we cannot you know this discard for every run then look at keys they said that oh
the previous keys are used again and again why are we computing them again they looked at values the
previous values are used again and again and the word is not changing why should we compute that again
## [131:30]
so can you can any one of you tell me if this was you and this was something that you find out what
would you do what would you do what would you do with this information let me open chat once more
what would you do do with this information of you know finding that okay we only need to compute
queries for every run we can we can we don't need to worry that much about k and v keys and values
what would you do with it let me open chat
## [132:00]
oh yes everyone
store it store it store it store it store it great cash it cash it store it you might have heard it
word somewhere but yeah you will basically store these because we are using them again and again
so what's the point of computing them every time why not we just store them right it would be very
## [132:30]
easy for us to store them and then retrieve whenever the next use is coming or next token is coming
that is basically the first optimization that was done to the transformer architecture
before we go to what the name of it if you think about it yeah it's the same thing for the word cat
we generate qkv for the word set we generate qkv but if you really think about it keys and values
are the same as the previous one so we only need q for the new token because k and v are for the
same token again and they are already computed and if we compute them again it's just a wasted work
## [133:00]
so the name behind this or whatever the optimization this is called kv cache we cache the keys and values
and then we use them again and again this is this was basically the first optimization that was made
to the attention architecture or transformer architecture after you know it being used for a while people
figure that out oh why is this happening this dumb calculation is happening again and again when
it should not happen because it's the same number we are getting every time so why do we even need to
compute it and waste the waste that compute and waste that energy we should just store them and cache them
## [133:30]
and retrieve them whenever we need this this is basically kv cache do everyone understand it intuitively
what the problem was how why we only need to you know find query because for every word we need query
because everyone needs a question to you know get answer for and keys and values are basically things
which you know previous word have already been computed so why compute them again if they can be reused this
was the whole idea this was the whole revelation when someone found it out do we get it do we get keys
## [134:00]
keys and values intuitively kv cache intuitively and as well as mathematically 86 86 83
great i'll open chat and see what the problem with this before that i'll just go to the next slide
okay now let's just open the chat
## [134:30]
okay before that i'll just you know do a recap and do a poll once again to make sure that no one is
missing it so the generation flow is basically for every word we need to pass to the entire transformer
blog again and again to basically get the next token and then the next token we get is added to the input
and then pass to the whole transform again and then we get the next token and then the next token is
again added to the input and then we get the next token again this keeps on happening until your sentence added
so i asked so my question was what's actually being computed people replied token people required people
## [135:00]
replied queries both are right we are computing token but to compute that token what are we actually
computing that's the you know necessary question in it so if we look at it whenever a new tokens come
whenever a new token comes a new query comes because with every token we have a query if we if you think
about what query was query is what am i looking for it's a completely new question so every new token
should have it right every new token should have its own question right what do i need what do i need
## [135:30]
what do i need every new token should answer ask that because every new token is different every new
token is new so it needs a new question or a new new way to find its answer right this is why we only
need q to compute and we can use earlier keys and values because we are you know multiplying with
the sentence that has already been computed we are not you know using the future keys and values because
they are not yet calculated and we cannot go into future before yeah we cannot just look into the
future that would be just cheating so yeah even in training models or transform models we just look
## [136:00]
at the thing that have happened in the past and what is the current token so let's say this is the current
token you will find a key you will you have to find a query you will have to compute a query for it
because it needs to ask question to the every other word that has happened right every other word that
has happened previous to it and the word that has happened previous to it already has this key keys
and values calculated so i calculate them again this was the revelation that scientists or researchers
find out and they came to the conclusion that oh rather than finding this or calculating this again
## [136:30]
and again we can just cache them and use them whenever they are needed cool doing a poll once again now do we get the idea of kbcash
and we get the idea of kbcash
92 great 89 90 great cool people now do seem to have fun with it cool now i'll open chat to see if there's
## [137:00]
any you know severe question here
transform yeah transformer just produces a list of you know most element tokens that can come next to
it and that is just a probability distribution does the key value remain for same for each token when we
explore yeah once you calculate the keys and values it's it would say stay the same right
how does the generation flow generation flow is basically the first thing we learned about that
## [137:30]
transformer generates one token at a time so one token go pass through the whole transformer and get a
new token that new token is then added to the input that goes to the whole transformer new token is
generated that goes again to the input and added that again possibly transformer new token comes and
this whole process is how chat gpt works or cloud works they do it very fast they do yeah this is what's
happening in real time cool yeah those are the repeated context people saying caching it caching it yeah
## [138:00]
someone mentioned about size size size so we'll also check that out that would basically be the next
thing so now i think is the here comes my next question oh i think i've already
uh answered here as well so if you think about it whenever you go and talk to chat gpt or start a
chat with chat gpt the first token usually comes longer time than the subsequent tokens right why is
## [138:30]
that now now that you have learned about kvcash can someone of you do you now yeah now that we have
learned about kvcash do we kind of know the idea behind it why does it take so much time for the
first token to come but then all the other tokens are very fast let me do a poll
96 90 great
let me open chat because this is the fun part people are getting intuition from the thing they are using daily
## [139:00]
in starting there is no cash in starting there is no cash in starting there is no cash
great yeah because they have no cash what this yeah so you yeah so now you have learned something
that happens to you daily but yeah no one really pays attention to it and this basically teaches
up something like time to first token and token per second token per second is the basically average
## [139:30]
speed each token gets each token takes you know get produced and time to first token is a very different
metric so these are two very different metric and if someone asks you in an interview what metric would
you use to know find the time or find the response time of our transformer these two metrics if we have
if you say time to first token and tokens per second are the same thing that's a very big red flag because
time to first token is something which means that how fast you are caching things up how fast you are
doing the kvcash thing or you know filling up your cache and all that while token per second is the average
## [140:00]
token speed or token differences you get out so do we understand that why first token is slow
slow and yeah because there is no cache at start and at start then we compute for every kv we build up the
cache so that subsequent token can just you know query from it rather than doing this whole work
so if you think about it if we didn't have this cache optimization every token would be as slow as the
first token because it would redo the same thing it would rebuild the wheel again and again and again
## [140:30]
and that would be of no any benefit are we good on this are we very clear on this let me launch a poll
we launch
great 96
great
92 great cool so we get the idea that oh we now understand how we got the attention
## [141:00]
and how we already know how the steps looks how the generation process look of an autoregressive model
now we also know that what was the first optimization that was done to kvcash and why it is so important to do
that now we also understand that why the first token takes so much time to come out while all these
subsequent tokens are very fast and now we also know that there there are two metrics to you know
care about one is time to first token and the other is token per second cool with that we'll move to
yeah this is just an explanation to it kvcash grows with context 100 tokens small cash fast 10 000 tokens
## [141:30]
yeah this is why oh yeah this also solves the another thing now when now when you think about that oh
gemina has 1 million context now even sonnet or claude has 1 million context and gemin chat gpt has
1 million context this is why it was hard to you know get a long context or why this is why we are
not able to get a very long context size because imagine if we have you know 10 million context size
the first token has to compute that at start the time to first token would increase very heavily we will
## [142:00]
we'll need a massive memory we'll need so much memory to store these 10 million tokens well the value of
10 million tokens of keys and value pairs do you understand that why do you now get an intuition or
do you not not an intuition do you now do you know exactly why it is so hard to do the long context and
so long context let me do relaunchable yes or no you are basically getting answer you are basically getting
answers for you you know very independent questions because kv cash grows with size
## [142:30]
if there are if my model can only take 100 tokens at a time it will only have 100 it will only generate
cash for you know 100 tokens if my model can take 10 000 tokens at one time which basically mean my model
has a context size of 10 000 it yeah it will be a bit larger than 100 tokens but it will still manage that
the next thing would be like if my model has 100k context size it would basically we have very huge
## [143:00]
cash it will be it can be a problem so i will need to optimize and you know think a lot of about that
now with 1 million context my model has to you know computers 1 million token for yeah at the start
that time time to first token would obviously increase because now we have to calculate so many of keys and
values because later we have to use them from the cash right this is why long context is hard this
basically means that as the number of tokens as the number of context size grows the kv cash grows
not exponentially but you know linearly with it that is why it's a big problem we need to we'll have a
## [143:30]
memory problem if you know just increase 10 million context size if sonet or opus right now just you know
change their context size from 1 million to 10 million the system would not work because you know the
memory constraint is so big that neither the server nor the gpu will be at the current stage be able to
handle it are we clear on whatever we learned oh fun class
## [144:00]
yes yes yes yes yes yes yes yes yes this is great 92
let's open chat to see if anyone's missing anything or am i missing anything
we also learned about how to answer dumb questions as well with chat gpt and all
yeah conversation goes drastically that's also the same thing the context window does get hit
## [144:30]
it's the same thing you know when a long chat happens chat gpt gets slow and gets stuck that's
it basically hitting the memory constraint or whatever it is not being optimized properly
so if i had
so i added out even if the size is 100k to context right cool but the time will be used for first
token only then it will fast right yeah the time to first token would increase right but if you optimize
## [145:00]
for it let's say at start the model came with like 20k 30k right and the time to first token was still very
high then someone realized that oh we can do faster calculation with gpu we can use some different
mathematical formula or magical gpu way of doing as a matrix calculation so now we can take this 10 000
and increase this to 100 000 because we can you know match the same time to first token that is still
going on people are still figuring out that okay we can now do 1 million we can you know manage that
memory constraint now can we you know increase that to 10 million or 5 million how if yes how will we do it
## [145:30]
how will you you know manage the context problem and memory problem if you want to do it in the same
memory how fast will you do it or however you store it these are just the optimization problem or you
know infra problem that people are solving right now but this is the limit that is stopping us and
this is why we are stopping right oh yeah everything is just yeah
## [146:00]
yeah so basically it generates qkv yeah it generates qkv i mean yeah that's the whole process
token comes in goes through the embeddings positional embeddings get to retransform breaks into qkv and then
calculates the attention passes through it generates a probability distribution from that a highest one
is chosen or whatever one is chosen and then that is added to the yeah same thing now we clear on this
oh we already are like yeah now let's see what do we have left
## [146:30]
yeah this is okay multi-head attention so we right now only learned about a single head that okay
input embedding came in right we break we broke them down into you know three different things query
keys and vectors and then did the same thing find found the attention and then get the probability
distribution out of it and then choose one look this is just one head right this part of getting you know
## [147:00]
qkv and then their attention scores and then appropriate this so if we go and look at multi-head attention
diagram because i don't have one on my slides i just made them at the last minute
let it load let it load so yeah you will see this is our input embedding this is only one thing
## [147:30]
but for every token here we have different we have one two one two three four five six seven eight eight
different kinds of qkv why is that we only we only learned about you know using a single kqv finding the
## [148:00]
product dot product between them and doing the attention thing and then getting the finest scores
why are we using why are we using these eight different kinds of thing do someone or do anyone
know the answer let me open chat once do someone knows the answer that instead of one why are we
using it and that's basically what multi-head attention is very simple very intuitive
parallel parallel parallel learn go on different a different thing it looks someone said it will
## [148:30]
look at eight different things at one time very good answer so yeah that's the whole idea on if
i'm using only one head i'm just constructing my model to explore very one only one direction which
might be just subject where you know relationship between the tokens this is what multi-head attention
is so head one can focus on one thing head two can focus on another thing head three can focus on
another thing head four can focus on another thing now you might now you might ask how does we
configure this how does that happen we really do not it's still a mystery for us that what head will work on
but what head will gather about information but this is what in general idea of what these multiple heads
are doing people experimented with it single head was not giving them much better results they use two
heads three heads four heads and you know find out that oh four heads gives me much richer context two
## [149:00]
heads give me less richer context one head does not is not that rich in context but if you would end
numbers of different heads it is very you know rich in context because it explores so many different
possible variations and so many different relationships between them context between them and all of that
this is the whole idea of multi-head attention that instead of using one one thing we'll use multiple of
these things you know explore multiple different things so if we explore multiple different things we're
able to you know understand these context behind the thing very much more clearly and able to find much
more relationship between them do we get it yes or no reloads the poll because yeah it's the same
thing if you know about itself if you understood what one thing was you understand what these eight
## [149:30]
things are 90 that's great before initially every scores were you know polls were down but now they're good
and it cool that is basically what means right one head will focus on one thing another
head will focus on another thing third head will focus on something else fourth head will focus on something else
if you look at the diagram that's the same thing for this token we are using eight different heads this
might attend this might you know explore something different this might explore something different
this explore something this time just explore something different how does that happen really do not
know it happens on its own and it's just you know by experimenting we found out that using multiple
heads is better than using one head cool okay let's see what do we have so our general question yeah if
## [150:00]
you if you want to look at it mathematically and in perspective of course this is what it would look like
earlier we would have one only one dimension only one qkv vector with 768 dimensions but now that we have
eight different heads or eight different you know heads of qkv this 768 will get multiplied by eight
so each one of them would be 96 head and then at the last we combine them together because if you look
at the diagram after these calculations are done then they are all you know merged again so again they
are made one so that means that again they are converted into 768 because 8 into 96 is 768 this is
basically how it happens now the problem or the fun part today or what you can try after this class is
## [150:30]
to basically code out multi head attention we'll do single head attention and see how that works and then the
problem would be that how yeah i've already told you what changes that and heads and then this is
basically the dimension of the whole model you basically just have to divide it by the number
of the heads and then that would be the dimension of each qkv this is basically the math behind it now
you just have to write it in code and would be just you know a fun thing to exercise with
let me see yeah one people this was the same comment one one yeah i saw one person asking is that
why eight heads why not more why why not less than eight heads why not have more than eight heads it was
## [151:00]
basically just an experimental study it was basically found out that there's a trade-off between them if we use
more head we'll definitely have more things to explore but each head would be you know a very small
dimension because if you look about look at it we had one head at the start and that had 768 dimension
so it was you know so much bigger dimension that its dimensional space was very big and its vector
space was very big when we choose when we you know broad increase the number of heads to eight each
dimension was 90 dimension it's still you know a good amount of big dimensions but very less than 768
and that's the same problem when you increase number of heads dimension gets smaller so you can you
know not get very far or explore very much different things you can explore you know different
perspective but to a very short range that is just the trade-off people decide that okay this
## [151:30]
works for us this works for us and that is just you know an experimental study that has been done different
companies use different number of heads open ai might use n ads anthropic might use eight whatever
so it's just an experimental experimental study they use whatever works for them let's see yeah so
this is the end of the slide we understood right what input embeddings are and what regards to that
our tokenization embeddings if we go back to the diagram yeah
yeah we understood how something is broken into tokens how that is given in embedding how do we add
## [152:00]
personal embedding why do we even need to do that how that is passed into transformer block that is
transformed into three different vectors query vector key vector value vector what do they mean what am
i looking for what do i contain and what is my real value or what answer would i provide if someone
asked me we take that apply the and basically whatever i told you we do this intuition convert this
into math we also learned that how we do that how the answer is being funded by dot product what is
a dot product how do we multiply matrices what is the softmax how softmax basically brings and compresses you
know big numbers into smaller ones and between zero and one which is much easier to
comprehend look at oh this is seventy percent this is sixty percent rather than looking at big numbers
like two one zero point one and we don't know what each of one each number one contributes to
## [152:30]
then we learn about that okay there's multi-head self-attention there's not just one head if
you even look at this diagram if you look at it there's four behind it so it has basically four
heads and if you look at it like the transformer block there's n layers so there's also n layers of
the transformer block so there's both n layers of the transformer block and each transformer block is
multi-head self-attention we already learned what multi-head self-attention helps in it basically allows us
to explore a lot more directions than we can cool let's do a quick poll do we understand everything last
poll was 90 percent so yeah i think good we'll look at some chats
oh great 90c
## [153:00]
great great i think yeah the final thing would be i had something more planned but i think yeah that would
be too much for a single class we were basically you know wanted to go a reasoning revolution and
how that happened and how that evolved but yeah i would keep that for the next class we want to keep
the next class interesting as well for the people to join so before that we'll just look at the code
we'll reconnect this okay so i'll share the slides as well i'll share this code as well i'll just go
through it once and then yeah someone asked that what library are we going to learn normally numpy is
basically just math basic math so if you can write number you can if you can write code you can write
## [153:30]
numbers same right doing multiplication we have different names for it just and we don't multiply
whatever and we don't dot etc the one thing we do need to you know learn about is the library is
pytorch since that is the you know code behind whatever logic you write and for gpus or for you know
forward passes backward passes pytorch is used and it's faster than most of the other stuff or numpy
you can say so you'll definitely see that so cool we have already done three parts which are like
partial embeddings and how do we add that we here we get the input embeddings after getting our input
embeddings we do this so we have a sentence we define the dimension of the model we define the
dimension of the keys we define the dimension of the values and all of that same thing so the input
## [154:00]
shape is three comma eight three words each had eight dimensions now yeah again wq wkw these are
initially random you can say np.random.random basically generates random values this is the size
basically this is the size we give them that take the size and generate random matrices of this one
so it generates a matrix 8,4 of random values it generates wq wk and wv you can see the shape of
them and it's really not a hardcore tool you know basically np is numpy random means and random
random means you know from out of a probability distribution which is gaussian distribution it's just a
function they have created and then you pass in the size you want to generate tool now you take your input
## [154:30]
embeddings and multiply it with the random weights you generated so if you multiply with the weights of query you get q
query vector if you multiply with weights of keys you get keys vector if you multiply with the weights of
values you get value vectors same thing we have done in the uh we learned about in the slides is done
here okay i have not run this slide so so yeah 3,4 3,4 3,4 is the size of our query keys and values
now let's look at what they mean queries what am i looking for key what do i contain value what do i
contribute this is what initially they look like because they are completely random and we just made them
you can see the above function how we made them and this is what it looks like this is for the
## [155:00]
data this is for cat and this is for sat so for every token we have query keys and values that you're
that answers your question as well now how do you calculate attention we learned that attention is
basically taking q and taking the transfers of keys and then multiply them together how do you do it
in python basically you take q that is a query vector you take k that is a key vector and if you
do dot t that basically means dot t means transpose and this add symbol is basically matrix multiplication
so we do not have to do this kind of multiplication here since these are vectors since these are you know
matrices we do matrix multiplication between them and we already learned that what matrix
multiplication today is right some people didn't know that and the operator we use for that is add in
## [155:30]
python so if we use that if we finally get a shape of three comma three because why every attention
matrix would be a square matrix because yeah if you look at it three comma four add multiplied with
four comma three will give us three comma three so n comma n add n comma n will give us n comma n
which will be a square matrix then what is happening then we are you know mult dividing it by the
square root square root of k dimensions of k this is how you write square root m p is numpy or square
root you write sqrt and then you part and then you put in the value so after that scale by root four
so right yeah the dimension we told that first was root four and root four is two so everything is
divided by two then softmax is done softmax basically means converting them to probability
## [156:00]
and this is the formula again you can use it or you can just import it out so if you use that we know
that the shape is three comma three da da da so they are you know transformed between 0.3 they're
transformed between zero and one earlier they were you know anything they were in minus they were in
plus and all of that they were all over the place softmax basically took them and made them between
zero and one and this is what it looks like now if you try to visualize this i think we won't be because i
haven't uh and this error is because yeah because we have not imported this library and it is up above
## [156:30]
so if we go back now and run that same codes and again it should work so now we'll see the attention
weights visualize so we'll see if it is dark it means that they relate so much so that relates it said
so much and yeah that relates with cat so much and all of that this is how you do it visually nothing
matters the code is the code for visualization don't worry about it it's just something so i don't even
know how to write this myself for the visualization thing but all the other thing i know that okay
this is what a matrix multiplication code operator looks like which is that this is how i will write
a softmax this is what the formula softmax is and that is basically something you yeah don't worry
## [157:00]
about the plotting thing and then finally after we get the attention weight which is basically you know
q dot k transpose then we scale it by dimensions of k and then we finally you know do a matrix
multiplication with v which is basically the weighted sum and then we finally get our attention
weights for every token yeah so that is basically yeah then it is everything together and putting it all
together is basically self-attention self-attention we can define it as a function as well we have our q we have our k and we have our v we have our
dk as well how do we get the attention score is basically query dot key transpose divided by square
root of dimensions of k and then we do the softmax and then we do the multiplication with value and
then that basically gives us our attention weights yeah so this is the input shape this is the output
## [157:30]
shape and this is the attention pattern shape and in somebody we start with tokenization we do embeddings
we add virtual embeddings and when we then we do self-attention and post that we do you know the feed
forward layer of a neural network to the process it more and then we finally get a probability distribution
from that we can choose one just went to record because we have already done everything in the slides as well
nothing no no amount of code in this is very hard or you know something you might not understand by
asking chat gpt that okay numpy what are the what is the np.random function is numpy this is where you
know np.random mean generating random values if you pass the size and shape in it it will generate that
## [158:00]
size of random values do we understand this basically if you understand everything else this is just a way
of looking at it through code the fun thing we understood about is kvcache and how the first token is
taking longer than you know every other token and that was the basically the main thing to understand about
cool 91% great i thought people would be you know saying a lot of no's in code so now if i think yeah
i had plans but i would not like to you know bring this class to something else so that at last people
don't understand what happened it's great you stop here digest what has happened here and look at it
again once again that what was key what was great what was value how did we came up to kvcache and you
## [158:30]
know we we have a lot more you know optimization still done over it deep seek did a lot of it and we'll see
how that how each of those optimizations were made but the first one was kvcache and we learned how that was it
and then we also learned that why first token first token takes so much time to load out and with that
we also learned that why is it so hard to know increase the context size just like that because
it will just you know remove our what is it memory constraints i'll just do a quick chat and then we
call this off oh yeah fun class fun class fun class thanks for that yeah i'll share the basically
## [159:00]
panda and scikitlan definitely we're not going to cover we'll share the videos for it and you guys can
look so that but yeah definitely we'll be going through pitoch you guys will get a notification of when that is happening
attention how basically we take embeddings we convert them into qkv by multiplying them with random weights
those qkv are then used and inputted in the attention formula which is q dot k transpose
and then we divide it by the scaling amount which is the normalization then we do the softmax
to get it into a probability distribution and then we finally multiply it with the value vector
so basically kvcache is a memory optimization not information compression / compensation
## [159:30]
yes kvcache is a memory optimization you already see that we were memory optimizing it
we are making not a memory optimization i would say it's you know speed and latency optimization we are
not calculating it again and again that's also saving memory so at saving memory it's doing a
lot i've got a lot of things that is one thing and then yeah we also know that why we cannot just
scale it infinitely because we do not have that much infra to you know store our memory and
store our cache and then retrieve it correctly how does someone asked very fun question i'll just
means one head might be good in math yeah you can if you want to understand it like understand it like that
it is yeah as i said it is still big we can really don't know that each head is exactly doing what but it's just the idea that okay
## [160:00]
experiment was done number of heads were you know made more progress than single head and that came
to the conclusion the context context was much more richer than earlier so yeah definitely something
like that is happening and then if you will go ahead and look at what mixture of expertise which is you
know basically a completely different thing that is currently taken off that big models have you
know different experts and complete model doesn't get turned on on some questions and something like
that don't worry about that right now huh cool that answers all of the questions with that
i'll end the class i think this was a fun class most of the people said yes so before that i'll do a
## [160:30]
quick poll of how was the class how was the session launch
great 60 percent do so excellent nice nice nice some people have already dropped off so yeah i already
knew that some people are having fun at the start so if you don't if you didn't understand it please go
through it again if you have you know basic things that you don't understand about don't worry about
it's nothing to worry about you already have that gpt or whatever you use just prompt that and look at it from
examples point of view and try to understand that with that i'll see you in the next class where you
know how reasoning are done and then going to the next topic which will be fun to you know work on
## [161:00]
with that bye bye we'll see you again in the next week on the next class bye
you
## [161:30]
you
## [162:00]
you
## [162:30]
you
## [163:00]
you
## [163:30]
you
## [164:00]
you
## [164:30]
you
you
## [165:00]
you
you
## [165:30]
you
you
you
## [166:00]
you
you
you
you
## [166:30]
you
you
you
you
you
you
you
you
## [167:00]
you
you
you
you
you
you
you
you
## [167:30]
you
you
you
you
you
you
## [168:00]
you
you
you
you
## [168:30]
you
you
you
you
you
you
## [169:00]
you
you
you
you
you
you
## [169:30]
you
you
you
you
you
## [170:00]
you
you
you
you
you
you
## [170:30]
you
you
you
you
you
## [171:00]
you
you
you
you
## [171:30]
you
you
you
you
you
## [172:00]
you
you
you
you
## [172:30]
you
you
you
you
you
you
## [173:00]
you
you
you
## [173:30]
you
you
you
you
## [174:00]
you
you
you
you
you
## [174:30]
you
you
you
you
