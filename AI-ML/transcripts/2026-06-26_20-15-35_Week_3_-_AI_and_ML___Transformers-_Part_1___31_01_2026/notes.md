# Week 3 - AI and ML | Transformers- Part 1 | 31/01/2026

## [00:00]
good good good good good sounds good oh let's start so basically yeah the idea of this series
of lecture or lecture we can say is basically to go from whatever we have understood about
neural networks up till now whatever we have understood about transformer attention up till
now and basically see how they are used in real world what will we what were the algorithms we
used back then what do gpt what do chat gpt claw etc used uses how the basic model of this is built
basically it's a stack of different modules so we basically start with tokenizations which we have
## [00:30]
talked a bit about and then we have also post that we have embeddings post that we have
positional embeddings and then we have the whole transformer module which include your both self
attention and multi-layer perceptron multi-layer perceptron is just a neural network same goes for
attention the only formula we have to care about we see what the formula is and how that is written
in code this will be this will be the agenda i'll think the part one would be just up till
positional embeddings and both the theory and the code as much as i can and then yeah we'll see if
## [01:00]
we need a pytorch maybe a pytorch class and then with that we'll have the self-attention module
code it out cool this will be mostly yeah mostly this is how we yeah move ahead so we already know
what neural networks are just before i start a quick poll of yeah everything's good
should we start yes or no launch
## [01:30]
cool everything looks good let's get started
yeah so basically we already know about neural networks what they are how they learn what are
basic training algorithms behind that what is back propagation what is loss function what is activation
function how does loss get calculated and how the model weight changes we have done all that on a
## [02:00]
very small scale neural neural network and the same goes as however you much however you can scale it
however much you want to a billion parameters to a trillion parameters the core algorithm or the core you
know logic is going to be the same you have to calculate a loss for something you are training on
and then you have to do the back propagation to see what weight or what parameters do you have to change
and this is going to be same for everything nothing is going to change for anything
so we know what attention is intuitively it is basically paying attention to the correct word and
## [02:30]
we'll see how that is mathematically how that is done soon but the missing pieces are basically yeah
how to do tokenization which basically means how to convert actually convert text to word and what the
model sees actually how the model works actually what is embedding you might have heard the word a lot
and all of that stuff there's another term as positional embedding which is seen a lot in you
know the talks when transformer comes into the picture so what is positional embedding how does it differ from
traditional embeddings and why do transformer need positional embedding while r and n so the previous
## [03:00]
versions doesn't did not need that what is the actual need of it how does that happen how do we add
embeddings to positional embeddings and all that and how that all data is then passed to transformer which is
basically a stack of self-attention and different neural networks cool with that basically yeah we know
this slide is just a placeholder i guess the fundamental challenge for any neural network machine learning
## [03:30]
model or transformer is to basically understand text for us text is very understandable for machine it is
not machine understands numbers very well we already know that from the first lecture so we somehow have to
convert this text to number right so that way our model or our machine can understand what this text actually mean
so what so basically the question is how can we do it and i think i have already told the answer
which is tokenization it is basically a process of converting words to numbers in a way the model can
## [04:00]
understand it tune it and basically while training adjust this is the whole crux of a tokenization why
do we need it what is it and yeah all that stuff so we'll start with different approaches like we'll go
from very dumb things you can think of yeah very most intuitive thing you can think of that okay if
i have a word like hello why not just h is one e is two l is three o is four and i can just write um
array with one two three three four which translate to hello why can't we do it this is the yeah very simple
## [04:30]
thing for every unique character you are assigning assigning a number so why did why did this fail
the idea i mean this seems very logical right for every word you have in your dictionary or every
word that can ever be found why not just you know name or just put everything as same thing and let it
work do you guys think it will work let me open chat quickly for this on if it works why it would work
and if it fails why it would work let's see some answers yeah i see no but why
## [05:00]
not efficient computationally expensive correct no semantic meaning correct we cannot yeah correct
correct correct correct no context no pattern a lot of stuff yeah so we do get it why it can work why it
cannot work cool that's great we are on a very correct path everyone knows everyone seems to know
## [05:30]
why is it failing why is it not so the problem is like let's take a word like understanding it has 13
separate characters so for every character we need 13 steps to perform it which is not very efficient
right the only idea of transform was to make everything efficient but this on the other hand is just you
know crushing all that and going into a very expensive computationally expensive kind of way
and for every model there's there's no learn no learning can happen because every model every
character is same to our model it cannot you know understand which character do i pay most attention to
## [06:00]
or which character do i really look after which is the most correct uh what character is actually you know
containing the information in this whole sentence and if it's just by character all characters are same to
model and it does not really try to understand that the other one is extreme inefficiency and high
cognitive load it cannot learn just by looking at these you know different characters which are only a
single uh different tokens which are only just a single character so in total there's like just 26
character if we're just taking in english alphabets but on the other hand as i said for word like
## [06:30]
understanding taking 13 steps just to you know understand one word is very hard and a very
inefficient kind of thing so we know why it struggles everyone seems to know that
good so that second thing we'll come up to is definitely okay a single character is not working
what if i tokenize a whole world that way it seems more logical it does seem so logical let's see what
this concept is and then what the problem is the cat sat let's just say that the should be one token
## [07:00]
cat should be token id two sat could should be uh token id three and the array would be one two three the
cat sat each word represent a single meaning right each everything is a discrete unit here so we solve
one problem which was with character level tokenization is that now we have some kind of meaning in the token
and the model can while training understand something about the word or the token since the token is a
word now in the previous case that was not possible because every character looks same a b c d e f g cannot
## [07:30]
just explain you anything about the meaning of a word but together they can like the cat if you try to
understand it you can set you can right we solve one problem the other thing we solve is the number of
processing we have to do now we can just process the word understanding in a single go rather than
than going rather than have to doing 13 different steps so we solve two problems mainly the big
## [08:00]
problems we understand the context behind the word and we understand yeah also improve the efficiency a
lot so what are the challenges with it uh yeah they are on the same slide so you guys might already read
through them the problem is you can see the different punctuations and yeah synonyms of the word you can say
the cat the cats cats with an apostrophe s these all three are are they a different concept imagine if you as
a student are trying to learn what a cat is and then someone says oh there's a different word which
## [08:30]
is cats and then you try to understand it separately as as well and then there's another word which is
you know cats within a first of yes and then you try to understand oh what's that this is that it is
that a new word or is this just a modification of a word what do you think i mean very intuitive it's just
the same word one is plural one is you know used for something with apostrophes we already know the
concept of that so what in this case the word level approach would treat these as three different words
## [09:00]
and that would basically you know increase the bloat in our vocabulary which we construct out of these
words and that is basically very that is kind of a problem we cannot deal with since if we have to
process these similar looking words or similar meaning words differently then what's the point then we have
to you know this way we can make every word into let's say apple apples and then yeah a lot of things
with apple same words any fruit any yeah anything can be transformed into these two or three words and
## [09:30]
then are they were different or are they just a plural of it and stuff like that so that's definitely a
problem we have to solve the second thing is definitely a tycho sorry typo which is you can
say uh we can consider human not making a mistake but they will and if they let's say type da as teh
how will the model understand what is teh since the only word or the token it has is the there's no
token in its vocabulary there's no token in its mind imagine you're a child and you're a child and someone
## [10:00]
says your word like teh you cannot really understand it because there's nothing existing like that unless
you know the human can make an error or this is a typo same goes for model it will try to look up in
this you know database that okay do i have something like teh it will find no and then it will just
hallucinate so that's the second problem and then there's a whole set of you know increasing the
vocabulary there's many words we want to include or not include in our vocabulary it grows on as we go on
## [10:30]
any word not in the training set becomes a whole let's say i created a created a vocabulary or a
database with 10 000 words but that just restrict my knowledge to 10 000 word do i want that no so
these are the three problems do we understand the character level approach do we understand the word
level approach and do you understand the challenges with the word level approach and are they very
intuitive yes or no
## [11:00]
90 percent says it is very intuitive the other 14 yeah almost 15 percent says it is not cool okay
we'll go through the word level correct approach as well also one more poll is it too fast is it too
slow let me know if it is too fast just take yes otherwise it's okay if it's fast just tell me
## [11:30]
yeah this uh tie between 40 says yes 60 percent says okay i'll try to go a bit slow cool
so the second approach is word level approach we already know what uh character level approach is
in character level approach we just treat every character as a single token so there's a one-to-one
mapping between every character and every token imagine my name ish how many token would that have in
## [12:00]
character level r-i-s-h-a-b-h so there's seven characters which means there's seven tokens seven times
processing the seven times uh processing need to just understand what my whole word is and even then
there's no context about it so that's the problem with character level approach it's too inefficient
it's too in too inefficient and then on the other hand it takes a lot of multiple steps and also does
not contain a meaning in the token itself cool the second one is word level approach which is basically
## [12:30]
treating every word as a single token now the word reshap is just a single token the word the the cat
sat are three different tokens which the being the first cat being the second and sat being the third
what did we solve with this now each token does have some meaning attached to it and our model
via training the whole back propagation and lowest function thing it can somehow learn that okay this
word means the and then it can understand what the means then it can learn about sat and then cat what a
## [13:00]
cat is it is is it an animal what kind of an animal cool it will kind of have that concept in the token
itself not like character rns which were just character tokenizers which were just a single character
and we are also processing a less a lot more for the word reshap we are just processing once now rather
than seven times in the earlier version so we solved to almost all the problems of character level rnn
## [13:30]
but we introduced a few as well we'll see basically three problems we introduced i've written them on
this slide what are these problems let's see idea okay the first one is that you can see our cat cats
and cats within apostrophe s three different concepts or are they the same thing if i ask this to a human
or a student or anything they'll say they are the same thing but they're used at different places the cat is
used when there's a single cat the cats is used with a number of different cats right so we understand the
## [14:00]
concept behind them is the same it's just the way is yeah the thing that's different about them is the
way we are using them cool what's the second problem since we only know about the words which are in our
vocabulary or in our database so let's say the is in our database but imagine me as a human i can definitely
make a human error then teh would not be in the vocabulary now my model does not know what this
word even mean and to my model it's completely a black hole kind of thing okay so my model would be
## [14:30]
like oh i don't have anything for related to this uh characters or the word how am i going to proceed
proceed ahead and it's just going to treat as a unknown so that's the second problem we cannot deal with
typos since as human makes a lot of typos it's a very crucial problem to solve the third one is
anything which is not in our vocabulary or in our database is just unknown to our model let's say i
even if i built a database or a vocabulary with hundred thousand different words or hundred thousand tokens
## [15:00]
you can say in this case it is still going to miss a lot of words there's a lot of lot more words than
hundred thousand in this yeah english or whatever language you use so anything which is not in our
database or vocabulary is definitely a unknown thing to our model and the model will never be able to
understand it now do we understand what was the character uh per character tokenizer and the word level
## [15:30]
tokenizer what are the problems with them what did we solve with what level what word level introduced let's
do a quick poll again polls and quizzes re-launch poll re-launch
great now 95 of the people do understand great
## [16:00]
moving ahead
this is the same thing i was just talking about with word level tokenizer our vocabulary can just
explore this a lot more words than we can imagine and if we just have to include everyone into our
vocabulary that's just a mess we cannot that's a bottleneck right
that's why we cannot go with this approach we know there's going to be a parameter plot which is
## [16:30]
basically just a lot of you know vocabulary words which we have to deal with and we have to know
about the second is unknown problems or unknown words in our database or vocabulary which we do not
understand about because our model does not know what they actually are the second is with as the
language we are gonna as language increases number of tokens of words increases and then there's more
blot in our vocabulary or database and that also means the same the same vocabulary explosion thing
we just did that this just a slide probably explaining that
## [17:00]
cool so what we can do researchers came with came out with something known as subword solution
remember when you were introduced to some new words let's say tokenization and you were not able to
pronounce it what your teacher asked or what your friend or your parents asked you to do is to basically break
it out in different parts and try to say them singularly or in a sequential manner so for tokenization we
can say like talk on ization and if we say it like this for the first time we are like oh did i
## [17:30]
really understand that in a single go did i say that i was not able to say the whole word tokenization
itself but if i break it and say it i understand what tokenization is and i am able to pronounce it
that goes same for the models but what does this provide now it provides a lot of things even though
understanding is now let's say three characters understand blessing we can use this under with
some other things like under the hood or anything like that and then we can use the different token
## [18:00]
stand for something else like standing standy and you know stand up and all of that thing and we can
use the last ing with a lot more words like dying telling making crying and all of that stuff so now
these tokens can attach to different tokens and since they are subwords they can attach to a lot more
tokens and this what this magically does is brings the vocabulary down even though it looks like that
understanding is now taking three tokens rather than one but what is it actually doing it's breaking into
## [18:30]
three tokens understand in each means something in english language if we you know try and make it
match to some other words like understand just understand can be a word in here and then we can use
ing with a lot more words and stand with a lot more words this basically improves our vocabulary
this allows not to blot it now the da which the problem was that people can make make typo
it can be like uh it can be broken into th plus e so the model will now be able to understand that
## [19:00]
okay and this might be a typo since i know that it is made of it is made by some subwords let's see
if i have the if i have those subwords or if i have something related to them then it can understand
oh what really happened is the e came first then h that's a typo now i do understand what a typo is
i understand a lot more words than then are then the words that are actually present in my vocabulary
imagine like our vocabulary now does not have crying but our vocabulary definitely have ing and cry making
## [19:30]
or you know together these make crying but originally my vocabulary or my database did not have the word
crying but by using subword now i can make crying out of cry plusing or die plusing is dying a lot more
words can be made once we broke the break break them into subword these subwords can be reused with
different words so now what did we what did we solve now there's no hope of understanding we can make
a lot more words than they are uh present in our vocabulary let me see some things up with
## [20:00]
uh obs it seems like yeah but yeah now we did solve the vocabulary explosion thing since the same word
can now you know do much more it can now connect with a lot more words before understanding was just
a single word but now understanding are three different words which can attach to multiple different
words and can can make new words this solves the unknown problem also solves the type of problem and
## [20:30]
definitely the efficiency problem since we the vocabulary or the database does not exponentially grow
as we add more words or add more languages do we understand the subword solution and how
that relates to us humans when we try to pronounce a word
## [21:00]
87 percent people do understand it
okay yeah let me just recap it once so that everyone's get it
we previously learned about character and word level tokenizer one was just treating each
character as a single token the other was treating each word as a single token this one is treating each
subword as a single token these subwords can be you know different for different things
## [21:30]
but let's say for word like understanding let's let me just pull up annotation thing so for this word
like under stand and then we having the same word understanding is now made into three different
tokens but understand the beauty about this the word which are understanding is broken into three tokens
right under plus stand blessing the beauty or the magical thing about this is the word under can be
reused with a lot of difference of words like understand if if it's just used with these two these also
## [22:00]
mean something if it used you know single as a single word under also means something same goes for stand
if it is used with stand only stand is being only stand is a part of some sentence let's say
then the word stand is present in the vocabulary as it is a subword for some bigger word and same goes for
so for ing we can use ing with a lot more words like playing walking swimming all those words with
let's say swimming swim plus ing so we definitely have the word swim in our vocabulary and ing is
## [22:30]
definitely a subword from some other word if we mix both of these up we get a new word which might not
be previously in our vocabulary same goes for walking you know understanding and all of that so
treating word a subword give us you know an power to basically make up new words by using these different
subwords together what did this solve this basically solve the bloat or the explosion of vocabulary which
we had with words we have to add every word to our vocabulary but now with this subword thing we might
## [23:00]
not have to add everything let's say we our word our vocabulary had understanding vocabulary or database had
understanding in it but now i have to basically yeah and then our vocabulary also had swim in it
but swimming was not a part of our vocabulary now let's consider a sentence came into our transformer which
can see which contain the word swimming my vocabulary does not contain swimming right my database does not
contain swimming what will it try to do it will try to basically break this whole word into subword what will
## [23:30]
what will it break into swim blessing right now i know my vocabulary or my database has swim in it
and i definitely know my database or my vocabulary has ing in it both these together when they are
broken into oh i know what swing swim is i know what ing is both this together will make that new word
up which was not originally in our vocabulary this is how it solved the vocabulary explosion thing it is also
efficient because it they can all you know can be used in different languages and is also efficient since the
## [24:00]
vocabulary does not go up this is how basically subword it was a very helpful thing and it was it is done with some
frequency kind of thing now do we get it let me turn off the drawings close this relaunch
## [24:30]
great 95 92 cool everyone do seem to get it
great
now we understand that okay character did not work what did not work
subword tried to work and they actually worked cool
byte pair encoding is one of those kind of algorithm which is used you know make subwords so basically every
uh company let's say open ai anthropic deep mind all of them uses some different kind of algorithm
## [25:00]
for them to make their tokenization let's say they use byte pair encoding it basically is it will
basically work on frequency the more words come together are grouped together
it will see it will just look at a lot of words like standing walking swimming and it will figure out
that oh ink comes in all of them i can treat ing as a separate token while swim walk and yeah these are
these are the singular words which i should contain as a different character this is the basic algorithm
## [25:30]
and that's how it works it basically start randomly and by training we teach it that oh
if you look at the word standing walking dying crying what do they have in common
ing i can treat ing as one token and that will basically mean for these four words i have one
token which is you know union or is available in all of them the only thing instead of now walking
dying crying instead of four tokens or by character a lot more tokens i'll just have one token for ing
## [26:00]
and other four tokens for walk swim die cry this is how it solved it
and that's basically the algorithm it basically try to reiterate and see what words come together more
often and try to make a vocabulary out of it it we run it over a set of different characters or words
to be have calculate the loss run the back propagation and then do the same step over and over again until
we want or until we reach to a state of vocabulary that is good with us and the tokenization that is
## [26:30]
good with us do we understand subword tokenization do we understand how about byte pair does it nothing more
it just treats at start it just treat them as random then it starts to look at oh ing ing ing comes in
all four of them why not i just make ing a single token and all these as a different token that way
i can use ing with a lot more words than just a single word this is the whole idea behind it do we get it
## [27:00]
i mean don't get confused between just because i introduced the new word byte pair encoding don't
get confused if we just go back to the previous slide you all understood what tokenization or subword
tokenization is it's basically the same thing the idea is subword solution or subword tokenization how
do we do it is an algorithm like you know how to sum or basically how to add two words and then addition
is an algorithm you do it you know you want to multiply two numbers you know what the answer would be
## [27:30]
the way to do it is basically oh sorry the way to do it basically is multiplication same goes we know
we want subword we know what support looks like what do we need for it we need an algorithm which
can do it for us how can it do it we basically let it see oh what words come close more often
in the english vocabulary or the in the english sentences like i my name is risha and all of that
name is a single token is can be used with multiple tokens same goes for drinking walking talking and
## [28:00]
drinking dying crying what is common in these ing now if i make ing as a separate token or a separate
word i can use it with a lot more stuff than i previously was able to instead of you know i can
attach ing to a lot more words and then can make a new word out of it this is how it basically works
so we wanted subword solution the algorithm we decided or we came up for this was byteware encoding this
is very old a lot more advanced stuff is happening more efficiency more optimization has been done but
## [28:30]
this is how it started we wanted a solution which was a word how did we do it was byte
pair encoding same goes for we wanted to add two words we we made addition we wanted to multiply two words
we made multiplication we wanted subword solution we made byte pair encoding how does it work it basically
looks how much frequency what's the frequency of these word coming together are they coming together more
often if they are coming together more often why not just make subword out of it and then that is how
it works my mac is out of space i think recording might have stopped that's bad but let's do a quick poll
## [29:00]
now everyone who seems to understand it that's great i mean i mean one general consensus of one general
advice is to not read or not get scared by seeing every new word just look at what i explained in the
previous slide and what this new word is solving it's basically like yeah the same thing cool we'll move
## [29:30]
ahead i'll just i'll once check the recording seems to have stopped on obs
just a second
sorry for the background noises if you are getting
just a second i'll check the storage ones
## [30:00]
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
## [30:30]
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
just a second i'll check the storage ones
yeah the storage was full sorry for the delay
## [31:00]
we're back can you guys just let me share my screen again
can you guys see my screen can you guys hear me
## [31:30]
relaunch the poll do we understand byte per encoding
basically the simple concept cool
oh is the poll not up
let me reshare the poll
polls and quizzes
relaunch poll cool
## [32:00]
the poll is up are we getting somebody
i don't see any responses it's is it yeah now i see it
seems like my machine is stuck
yeah it is yeah we get 95 yes cool let's let's move ahead
thanks for the response cool
moving ahead
so now we'll look at what modern tokenizers do
## [32:30]
i have we have looked at subword tokenization
border layout organization character layout organization
what was the algorithm that was responsible to do that
now let's see what there's some more extra thing that that happens with current or modern practices
the algorithm for you know open ai cloud or deep mind is not public they have made it for themselves
they use it for themselves so what is public is you know basic byte level whatever they have used
earlier in the gpt3 times of era they are public you can look at them we will see what how did it use
## [33:00]
to you know tokenize words and what it all was but yeah look at some screws fun stuff that happens in
tokenization one is space handling so hello world is not just treated as hello is one token world is
another token but if you look close to it like here let me just bring my these hello and word is not just two tokens
but if you look at it the word is also having a space let me clear this up so the tokens are here
## [33:30]
hello plus space world the space word is basically how they the current models handle spaces since
space is also a token for them to us it seems very intuitive that we give spaces between words
just to make it clear to us same goes for model imagine the model does not understand or know about
spaces it will it will just generate everything in a single go and it will already confuse itself to
when understand oh what did i generate i cannot even read it myself that's why we give it the power
to understand spaces space space is a special token in this case which get which if you can see here
## [34:00]
is used with hello space world so space is also a token here and then how is it tokenized hello world is
tokenized into two tokens one is hello and the other one is space world let's look at contraction like don't
weren't etc wasn't one is don't and the other one is t same goes for artificial intelligence you might
see official doesn't make much sense we cannot use official with a lot more words but that is very
## [34:30]
you know we how else would we have broken this into because the word art can be used with a lot more
words if we just treated artificial as a single word we would have been we would have missed the art
subword we are getting so just to get that art subword we say we sacrifice or made you know
a decision to also include official as a subword it might get used in subwords like superficial
when the word would be superficial it can be used in subword some words but not in a lot of words
## [35:00]
so we made a decision to let's okay art can be used with a lot of lot more words but if we shall a bit
less but let's okay since art can be used with a lot more words i'll go with this bp said i'll go with this
i'll make art a separate token official a separate token and intelligence a separate token this is how
it goes so basically three things three fun things that happens is basically how we treat spaces if we
don't treat spaces the model will just will never know what a space is and it will just and it will
## [35:30]
it won't be able to understand it what it generated since it will be just a single long word the whole
and that's humans will also have a hard time reading that since we are very adapted to reading via spaces
cool the second is contraction since don't bone wasn't are used a lot these days we also do need
to consider them and once we can now in this word in this don't if you look at it it is broken down
or broken down into two tokens one is don't the other one is apostrophe and t cool what will it help in
## [36:00]
the don't can be used when done don't etc but the apostrophe t can be used with a lot more words like
wasn't warrant and all of that so we solve multiple problems with this and with complex word we make
some obvious choices like art can be used with a lot more words official can be used with subwords and
then we have intelligence do we get it i'll just turn the poll up once i'll relaunch it cool
## [36:30]
cool 90 of the people do get it since yeah very very great
very common thing like if you don't have spaces you are not able to understand and what a space is
and if you don't understand what a space is you will never generate a space that will basically mean
you will treat there will be no spaces in whatever you generate and everything will be so confusing
and the way you treat contraction is basically apostrophe t can be used with a lot more abstraction
## [37:00]
and so it is the other word is complex
for complex word we are making choices that art official and intelligence are three subwords
now you can use art with some words official with some ones and intelligence as another subword
cool we'll move ahead under 10 yeah so we also one other thing is yeah we'll get into it that we if
## [37:30]
you have seen we are we are whenever we use some llm apis we are priced per token and that also means we
have to make it very efficient since the pricing also depends on token so that is one more crucial thing we
have to look after cool now let's look at why tokenization matters and why we cannot just build models
without organization so you must have heard that you know gpt4 has 128k token limit gemini has a 1
million token limit claude has a 200k token limit gpt 5.2 codex has a 400k token limit what does this limit
## [38:00]
means and why is tokenization so important because only because of tokenization we are able to bring
this you know limit into our uh consensus or vocabulary without limits or without you know these tokens it
would be very hard to track cost or you know track the usage or basically setting a limit to how our
model can perform second is since api cost is decided on tokens we have to make the tokens very efficient and
make sure that every token is every word is not just another token but they are optimized in some way
## [38:30]
that most of the tokens can be reused another word or failures you might have seen is that when we
tie when we ask the model how many letters are there in strawberry it get confused and say okay there's
four there's two there's one why does that happen if you think yourself now that you understand tokenization
strawberry to model is not just a single word but it's like str o and berry it is not seeing the whole
word together right it can see stro for str first aw then and be berry again so it definitely can get
## [39:00]
confused okay star had one row had one and then berry had two so there's four letter four hours in this
and that's why it hallucinates on such kind of equations it earlier used to what basically helped to
improve it is basically reasoning when reasoning came model was allowed to look at the word for a longer
time than it previously was previously we asked the question and it starts to return the result what
happened after reasoning was basically we ask it a question it takes it times like it takes it time and
## [39:30]
try to look oh i have to deduce the word how many hours in strawberry let me you know right strawberry is
a single thing s t r a w b e r r y now let's count how many words there are now let's count how
many hours there are oh there's three hours in strawberry now i can tell it but if i just to tell
it in a single go if i just have to model with just three you know or berry has three different
subwords and it will just get confused that's now you understand how strawberry or these birds like
you know when every model released everyone would go and ask the new model that oh how many hours in
## [40:00]
strawberry how many hours and reshap and all that and they'll see oh this is your intelligent model
why is it failing this way you understand why was it failing you really
get you know behind the uh whatever it is behind the wall to see what it is you understand that now
the other thing you now understand is the bottleneck tokenization is a bottleneck there's ongoing research
to solve the organization that how can we make the best organization effort or how can we get rid of
## [40:30]
tokenization in the best way and all of that that's another whole side of research research that's been
happening you understand why tokenization is a tokenization is a bottleneck and you understand why these
logical failures were and you understand what the you know why tokenization matters is because we have to
set limits because yeah setting limits is one thing to manage cost and then we also have to price since
api cost is decided on part token usage we have to make most efficient tokens since we don't want to you
know get price so high although companies don't want to just you know burn a lot of money in that
## [41:00]
same goes for different languages some things can be used some things cannot be used the way the
ultimate goal is to just be very efficient use as less token and do as more work as we can basically
saving the limit and basically saving the limit the cost and also trying to not make these logical
failures do we understand why tokenization matters do we understand what tokenization is do we understand
what were the efforts made into tokenization do we understand the bottleneck and do we understand the importance
## [41:30]
First of all, every model has a token limit.
The company decides that I will train this model and this will be its token limit.
## [42:00]
In a single go, it can only handle up to this amount of tokens.
Why is that necessary?
If the company does not do that, it will be, you know, get bust out of money.
People would be putting so much of data in and they cannot just process everything.
So they do decide on these are the choices a company made for their model.
And that is one thing.
The second thing is the financial cost.
Since every token is costing someone some money to generate or to use this definitely
## [42:30]
a need to basically optimize it as much as we can.
How do we do it is basically assigning per token counts.
And the goal is to optimize this is because we want to, you know, get charged less money
and use more tokens since these tokens can be interchained with subverts.
And that's one thing that happened.
The other thing I explained is strawberry.
Earlier people used to ask with every model release, how many are in strawberry?
How many are in, you know, how many in my name?
How many random character in my, this word cool?
## [43:00]
All of these things were asked and models do get used to do get them wrong.
A lot of times.
Why was that happening because they do not see word as we see them now after tokenization
after subverts, they would have seen like straw plus berry.
They cannot just look at the whole word at once.
They are just looking at a token in one time.
So they basically can hallucinate on it and will hallucinate if they are not given time.
What changed in the current model is basically the reasoning came in.
With reasoning, they take some time to answer.
## [43:30]
And in that time they figure out that, okay, if I look, if I really look at these two tokens,
which strawberry is made up of, let's look in deep into them s t r a w b e r r y, there's
three hours.
Let me report the user that there three are.
It can sometimes still make the mistake because you everything's not perfect in the model
or the AI industry yet.
And for the language, different language require different number of, number of tokens to,
you know, express the same thing.
So it's basically a cost and performance thing globally.
## [44:00]
It's again the cost thing coming here since token decides the cost.
Company also limits how much token we can input and how much token we can output in one go.
Since they also have to, you know, maintain their servers, maintain their GPU and optimize
their GPU for that number exactly.
And then there's the logical failure problem we understood.
Now do we get it?
I just recapped what I've said earlier.
Cool.
83% of the people's cool, 87, 90, 87.
## [44:30]
Some time.
Okay, cool.
We'll take some questions here since I do not seem to understand what's going wrong, but
let's just look at some questions for now.
I'll just open chat for a minute and let's see what the question or thing you are stuck on.
Yeah, I'll show you the demonstration with that link.
## [45:00]
Exactly.
Why not ART if is shell intelligence?
Definitely, you can make a tokenizer algorithm that will do exactly that for you.
I just chose a word at random and break it down.
I did not, you know, actually calculate it by the BP.
But just to give you an idea that ART is something the model can break it into.
An official is something that model can break it into.
Cool.
Okay.
What does giving time to answer mean?
## [45:30]
So great question.
That is basically what reasoning is.
You might have heard that, okay, OpenAI loans thinking model.
Open was the first thinking model, right?
OpenAI loan thinking model.
Cloud Opus is now a thinking model.
Gemini 3.5 Pro is a thinking model.
What does a thinking model actually is?
It is basically taking more time to answer.
What is it doing in that time?
It is, it is basically going over your tokens a lot more faster or not, not faster.
It is going over your token a lot more.
Basically, it's taking a lot more time to, you know, look at your tokens, look at your query,
## [46:00]
figure out what it needs to answer, figure out what it needs to, you know, compute to answer that and all that.
Earlier, it did not have that time.
So it has to output as soon as the query was in.
Now it has some time.
It can definitely take a look into it.
So that's the second question.
Sir, why do you have tokens?
Because we cannot definitely, this is the one side of research people are working into.
Why not just get rid of token?
But currently we do need tokens since we do not have any other, you know, algorithm or way to solve them.
## [46:30]
We tried character thing.
We tried word level tokens.
We tried subword.
Subword stick with us.
Now there's a lot more way to, you know, do subword tokenization.
Each company does their own.
So they can do it in any manner and they can be different from each other.
So these were the main questions.
Everyone seems to be.
Same words can have different context.
Yeah.
That depends on the whole sentence and each.
So that doesn't really depend on the token, but the whole context of the sentence.
Cool.
Because that, yeah, these were basically the questions.
## [47:00]
Now let's do a poll again to see if it goes more than 85.
Cool.
97% of people now do get it and that's great.
That's great.
Let's move ahead into our slides and then see what we have.
## [47:30]
So now we understand some word organization, word level, why tokenization matters.
Why are the model mates, you know, logical failures?
Why do they still make logical failures?
What the bottleneck is?
If you are really good, maybe you can somehow solve the organization.
That would be very good.
Look into this field.
Try to understand what efforts people are making and then you can go from there.
Cool.
So a summary tokenized tokenization is basically the eyes of models.
Whatever the token is, model just sees that to us.
## [48:00]
Basically, a whole line can be arise.
Our eyes can see.
Basically, we can process even a light line at once or a word at once.
I would just lean the granularity balance and I'll understand what it means.
Right.
The model might not model will look at it.
With the granularity balance, it would might it might take more token than as a human.
But it will try to understand and do the same thing as I did.
Since I have much more context, I am much more smarter than a simple model.
I can do much more.
We understand that some tokens are basically the eyes of the model.
## [48:30]
Whatever we show or whatever we have in the vocabulary or whatever,
however, the model breaks the word into tokens.
That's how it processes the tokens.
Cool.
characters are too granular.
Words are too many to make a vocabulary of.
Subword just fit right in between these both.
It's neither too granular nor too many.
You can use a lot more subwords and be very efficient and make a lot more words.
## [49:00]
That's what tokenization means.
Right.
And we see what algorithm, all of that.
We see what impact it has and what perception is like.
If a model can't see a pattern in the tokens, it can't learn the underlying.
Basically, if the model does not understand what the pattern is or what the tokens actually are saying,
it cannot move ahead and deduce what the user wants or what should I reply.
So it all depends.
It all starts with tokens and it pretty much depends a lot more on tokens.
So that that's one research direction.
## [49:30]
People, you know, pay a lot of attention to that.
How can we get rid of this tokenization thing from transformers?
To basically make it tokenization tokenizer free.
And yeah, no, no good answers from there yet, but a lot more research is doing.
Meta is doing something kind of their own byte pair encoding something.
A new version of it, which basically learns from entropy.
If you understand that, but not for now.
They are basically making an effort to get rid of tokenizer, but it's not yet happening.
## [50:00]
So this is how tokenizer tokenizers work.
Token is basically what model sees.
Since as human sees a lot more things to a model, it can just see a token.
Do we understand this whole tokenizer thing?
One more poll for this and then we'll get ahead, move ahead.
Cool, cool, cool. Everybody understand that.
## [50:30]
Cool, great.
Now let's look what GPT-40 tokenizer tokenizer was.
And how did it used to, you know, calculate difference of words, difference of words.
So basically this is the website.
The website names is tick tokenizer.versal.app.
I'll paste this in the.
But what this basically does is in here, you can choose different model and you will be able to see.
And you will be able to see what different tokenizers are for different.
## [51:00]
So we have GPT-3.5, GPT-4, a lot of open-source model, GPT-40, GPT-4, Text DaVinci, earlier models and all of that.
You can choose different models from here and see how different models process different tokens.
So let's start.
You can type anything here and see how GPT-4 decides to break your word into different token.
I was like, oh, this is so simple.
Why are people not getting it?
The screen was not sharing.
## [51:30]
But yeah, now let's input something.
Let's input Rishab here.
GPT-4 decides to break my name into three tokens.
One is R, one is Ish and the other third one is Ab.
So basically GPT-3 had a trained tokenizer which takes in my word and breaks it into three tokens.
The tokens are R, Ish, Ab.
Look at the token ID.
R is 81, Ish is 1109 and Ab is 25482.
Now let's change it to my name is Rishab.
## [52:00]
Now GPT-4 decides that okay, this will be broken down into six tokens.
What are the six tokens?
One is my.
The other thing we learned about GPT or big models or modern tokenizer do treat space as a token as well.
So first token is my.
The second token is space name.
The third token is space is.
The fourth token is space are.
The fifth token is Ish.
The sixth token is Ab.
If you look at Ish and Ab, they are the same token as the name Rishab.
## [52:30]
It was 1109 and 25482.
But R changed.
Why did R change?
Because it is now not just R.
It is space R.
What happens if I remove space from here?
You look at it.
Now it's just R as a single token and it goes back to its original token ID.
So R and space R is different token for GPT-4O.
We understand that.
Now let's remove spaces from everything.
You will see name is different token.
Space name is different token.
Is is different token.
Space is is different token.
## [53:00]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [53:30]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [54:00]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [54:30]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [55:00]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [55:30]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [56:00]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [56:30]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [57:00]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
## [57:30]
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4O works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
## [58:00]
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
## [58:30]
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
## [59:00]
GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
That's how GPT-4 works.
gpt40 decides to break or handle space. gpt40 if we type in 100 treats as a single token cool.
## [59:30]
1000 it treats as two tokens 100 and 0. now if we include a word here it basically
treat three tokens one is 100 one is zero and one is x. the relevant token id is this
100 is one three five four and if we add spaces then that changes as well so space x is a different
token and just x is a different token you can play with this website look at how different tokens are
## [60:00]
produced we can look at like walking as i mentioned walking is just a single token for gpt40 but to my
byte pair encoder or if i trained a byte pair encoder it would definitely be work blessing right if i do
work spacing then the model also treats them as a two token one is work one is place spacing now if i
do swimming here the model basically tries or breaks it down into two we thought that it would be swim
## [60:30]
plusing the model decided that no it would be swim sw plus eming it's basically how they have trained it
they have a lot more data sw might have been used in more words eming might have been used in more words
than we have thought so they have decided on this same goes for many different words 100x is two
tokens one is 100 one is x now do we get it sorry for the screen not being shared now do we get it
how gpt40 produces how it's different from our byte pair encoder we seen earlier
## [61:00]
and how it basically works with spaces emojis and etc
earlier this was all nose
cool now let's look into some code we'll again open a notebook i'll share this notebook after the class
## [61:30]
but we'll see and go ahead with token tokenization so first of all we haven't we are installing a
library don't i mean you don't have to worry much about the code you'll understand it as we go through
it but if you're not just you have chat gpt open up just whenever i share this collab to you just go to
it ask whatever this is and you will be able to reduce the code and yeah python is pretty much readable
but yeah if you are not able to read it then that's enough and i mean that's okay for now i'll go through
the code i'll explain what each step is doing you after the class may try to understand what is
## [62:00]
happening and basically learn after that first of all we are installing a library named tick token
so let's see what happens i'll just yeah the collab not will start and we'll go
it is connecting connecting connecting let's wait for a minute and then we'll go ahead
## [62:30]
so it is connected that's great let's move ahead so it is now installing the tick token library it got
done now we are importing the tick token library from the tick token library we are getting the embeddings
yeah we are getting the encodings or embeddings for this model this is clr 100k base which by the name
suggests has 100k vocabulary tokens in it so we are just loading it and we are printing the size of
vocabulary or the database so this model has 100k tokens in its vocabulary which is very clear for
## [63:00]
its name we can also do it for gpt4o but i don't know if gpt4o is supported by this library
but if we do it yeah gpt4o is not supported by this library we have to download but yeah this library
supports cl 100k model or a lot more different models and if we print the number of vocabulary it
has it basically has 127 270 different tokens which means it have 100 000 different you know subwords
words and all that we saw for you know just a minute back in tick tokenizer that it has if we write
## [63:30]
something these are different tokens and it has 100 000 of these cool now let's look at very simple
tokenization we'll go step by step whatever we learn in these slides we'll go through them
so i have a text here which is hello world i am bringing the library and basically asking it to
encode this or basically tokenize this so this line is basically tokenizing hello world into tokens
and these basically are printing those so let's see what happens so my text is hello world i asked the
## [64:00]
library to basically give me tokens for it it gave me token that hello is 9906 and space world is
1917 let's see if this library or if the not library if this model is smart enough to handle spaces
differently if i remove space from my word is it different token definitely they are still two
tokens but definitely very different tokens now so let's add the space back and rerun it now it's back
## [64:30]
to its original form number of tokens are two 9906 is hello 1917 is space world you can clearly see the
space here that this is space world so now these are two different tokens and without space they are
different tokens cool yeah hello is one token one word with space is another the space attaches to
following words let's look at some more examples so if we look at hello world we already took a look
at it so it breaks down into two tokens which are the two tokens it's hello plus space world don't as
## [65:00]
we have in our slides it's basically don't plus a first trophy t same these are the token numbers for it
same goes for artificial intelligence this model decides to basically treat art official and intelligence so
basically the slide is from this model and gpt4o decides to do something else let's see what's
gpt4o is trying to do with artificial intelligence so i copy this down i go to tick tokenizer i paste it
here gpt is also treating it as artificial intelligence that great that's great same as this model does
## [65:30]
i love ai is another then see this emoji to us it's just a rocket but to our model or to our gpt cloud or
all these things they treat it as three different tokens which are basically you know these random
characters which this yeah they are random characters but they basically define this rocket somehow cool
same goes for spaces like this word has a lot of spaces so it the model smartly decide to you know
treat spaces as a single token and then the word spaces as another token and this one has another
## [66:00]
token so it has three tokens do we understand uh basically how we are doing this via this library it's
the same thing as gpt4o on this website we are just using a different model than gpt4o like if you go on
this website you can also select the same model here but we are selecting the same model in the code and
that's the same thing whatever we had we have done on the website we have just written a code for it
to do it for ourselves cool yeah this is you can basically run it for anything rishabh is two tokens
## [66:30]
for this model if i add my name is rishabh uh let's see how many tokens does this model translate into
it basically transform it into six token which is same as gpt4o but the token ids are different since
they are definitely two different tokenizer models do we understand this do we understand whatever we
have gone through it's basically the same thing in the code or in the theory or in the website basically
## [67:00]
you can read it very easily if not don't worry coding is not you know that hard now you can just
ask ai for a lot more stuff but do try to understand what it's replying do try to understand oh this
is how i write it this is how the logic is this is how all that but all good
## [67:30]
cool everyone seems to understand that great in one go
96 percent said yes very great very great now this slides okay why tokenizing tokenization matters we
talked about in our slides that oh api cost depend on it models have context limit model be a model
behavior like boundaries and number how they process strawberry and all that let's look at some test
cases this is basically simple english this is basically python code this is json this is number and this is a
## [68:00]
url what do you intuitively think that would would take the highest number of tokens to break this down into
let me open a poll if i can
i can can i create a new poll
i i don't think i can create a new poll but yeah so we have these five different test cases one is simple
english one is python code one json one is numbers and one is url let me open chat quickly to see what the
## [68:30]
audience responses what do you think will take the highest amount of token oh
hope i did not show the answer
some say json some say url some say english i see url a lot okay let's see let's run this the code is again
same we are asking the tokenizer to encode this and return us other has just print statement
english took four english basically took 10 tokens python code took 11 tokens json took 19 tokens
## [69:00]
cool cool cool so yeah json is the you can say the most inefficient one since it took the most number of tokens
we got it since you know these are a special these curly bracket is a special character the model might
have to work with them keys then these values and keys and values keys and values for json
we can understand that english is very common for their model the 100k model we are using so they
have broken it down very perfectly
## [69:30]
cool we understand that code and json is often less efficient that why it takes more of more token
and that's why it's more expensive to you know process leads these code from different tokens
so whenever you work with different apis now you know that passing english is much much cheaper than
passing json do we get that do we now understand that in both basically both yeah in theory and in
encode again a quick poll relaunch the poll relaunch
## [70:00]
great everyone understands that that's great
95 percent says yes great let me open let yeah let's get ahead now we'll see the token bounty problem
i have taken the strawberry ask the model to tokenize it and then print it but strawberry is
breaking down into three different characters str plus o plus berry now the model does not see the word
## [70:30]
strawberry is a single word but it sees strawberry in three time well look it basically it takes three
tokens to understand that oh this word is strawberry so it takes in str which str then aw then berry
this is how the model sees the word strawberry and you can basically look at it and try to understand
that oh now i can understand why was it hard for our earlier model to basically answer that how
many are in a strawberry because by the time it is looking at berry it is not looking at str so
## [71:00]
that's why it was hard for the model to you know come up to a conclusion with very discreet or
you know say very conclusive conclusion that okay strawberry contains three r but it often used to
say one r two r four r etc now we can understand that's why this was happening because the tokenization
has some boundary and that is the whole bottleneck that is stopping the model to answer
then we had reasoning models or thinking models which take time to answer and they go like oh
these three tokens make up strawberry let me write s-t-r-a-w-b-e-r-r-y number of characters is this
## [71:30]
let me count how many r first r is this second r is this third r is this and that's how
the reasoning models are able to answer these logical failures and handle these much more gracefully
let's look at this another example i have the word hello here i encode it so basically hello yeah same
thing if hello is one token the model can't easily reverse it it would need to decompose something if
basically you cannot just reverse character and you will think that oh token would also get reverted the
## [72:00]
reverse reverse word would be a new token we'll have to see if the model vocabulary contains it or not
now this is a checkpoint we understand how text is converted into different tokens and are given a
different token id by these token id model can you know look at oh this what is this token id referring to
uh one is referring to r two is referring to h three is referring to um these three tokens or these three
token id together refers to reach up what is support organization why tokenizer why tokens matter because
## [72:30]
of api cost and limits and all of that and why some tasks are hard like number of hours in strawberry
and all of that do we understand all of these things are we ready to go into you know what are embeddings
how do we move to embeddings and all cool 97 is great great great great
## [73:00]
cool before going to the code we'll go back to the slides again and we'll see what happens we understood
now let's go from id to meaning this is basically what embedding means the problem is these ids are
arbitrary arbitrary if you see the number one five four nine six doesn't know what it represents
doesn't know it represents a greeting that hello is a greeting 995 doesn't mean anything about earth
## [73:30]
right we know hello world is a greeting but the model can think about oh hello is some different word
world is you know earth or you know a different planet and all that that's a problem we have to
solve how do we solve it we need representations that captures meaning that is basically what embedding
is embeddings are the representations of words that basically capture the meaning of it we want to
transform these words or these tokens into something which contains you know semantic relationships we
understood in the first class what semantic relationship is we saw that example of king man woman and then
## [74:00]
queen that's how that's what we are basically do gonna do in code today and see that oh
if we train something for this similar words are gonna go into a similar cluster animals are gonna
be in a similar cluster in some 3d space uh bicycles or vehicles are gonna be in some some uh cluster here
while animals are here food is here so they all are in a different clusters uh things that are in
## [74:30]
whatever is in the same cluster are very correlated to each other and we can then do the vector math
between them to reach to a new conclusion that okay king minus man plus woman is queen and we can you
know we'll verify that via code today and see how that goes but do we understand why do we need meaning
and what is basically embedding we already know that from the first class and we'll not spend much time
on it the same the same meaning like words we treat words as different vectors each vector is placed in
some different high dimensional space as we train them similar words get close to each other and
## [75:00]
that's just a way to represent them this is just a 2d way to represent them so in this 2d way i have
taken gender as one thing and age as one thing to uh basically uh oh so i've taken in this two
dimensional space the x-axis and y-axis i have taken gender and age as some representation so let's look
i have to basically represent a boy the gender can be the gender would be male it will be like
## [75:30]
let's say this is female this is male it will be more on this side and age of a boy would be definitely
less than a man and a grandfather so let's play place it somewhere here same goes for a girl this
extreme is for girl this extreme is for boy a male or female same goes here the girl is much younger than a
woman so it will be definitely placed lower than a woman but more on the female side the woman is
also on the same female side but is more has more age than a girl same goes for adult you can see
## [76:00]
adult is in between both female and male female and male because yeah adult does not have a gender
attached to it and that's why we are treating it is same uh equal for male and female the gender or the
age is same as a man and woman since it's an adult then we have the grandfather grandfather is
definitely older than man but is of the same gender as a man or a boy so it is on the same gender as
you know a male a male but is definitely has more age than a man and a boy
this is basically how do we present words as vectors and we already know this from the first class
## [76:30]
if we use if we visualize this in a three deep space there will be a lot of clusters one cluster would
be like uh paternity and one would be maternity one would be cycle uh vehicles one would be fruits and
one would be let's say name of people and etc so there will be different clusters each cluster would
mean the each cluster would can contain uh similar words basically same thing from 2d it will get into
## [77:00]
3d and 3d to n-dimensional each dimension would you know point to us something like in two dimension we
are gender and age three dimensional would have more features and dimension would have more features and
that's how you know the richness of or the context richness gets increased so this is basically a simple
thing if i go back we basically do not want something without meaning so hello world in we do not we do
not want the model to understand world as some planet or art here so we basically have embeddings to solve
## [77:30]
that embeddings are what they are something which captures the representation or captures the meaning
of the representation or the word or the token how how does it do it it basically uses vectors for it
in different dimensions the vector point to different things we have seen it by uh
where this example how it does that let me uh in 3d it does the same thing for more dimension for
more dimensions so there will be different clusters from that thing and that's how it basically does
## [78:00]
in 2d the feature map look so look something like this or this but in 3d it looks a more you know
cluster thing where similar thing are close together the similar thing are different from together and all of
that now we are back this uh cementing vector the same thing we did in the first class if we minus
king minus man plus woman it's going to the same queen vector if we look at it visually so we have a
vector of man here we have a vector of woman here we are we are subtracting king minus man king minus man
## [78:30]
so we are subtracting the vector for king minus man and adding the woman so we reach to queen very
intuitive we have explained it in the first class not getting deep into it directional meaning is
basically the man to when this is relation this is a relation this basically means going from man to
king this basically means from going woman to queen so this basically represents monarchy right if man
## [79:00]
goes into this direction and becomes a king and a woman goes into the same direction what will it become
queen which is the equivalent of king so we can say this direction is a monarchy cool we have done this
in the earlier class and yeah that's why i've just skimmed over it and we know id but for everyone we
break into token and for every token we get some id what is this id why this id the model is able to
you know look at that particular word and basically look at oh this is the number of so let's say a word
## [79:30]
has this id if you're not able let me do so let's say a word has this id now what will the model do is
it will basically look oh for this id let me see what is the vector related to it or what is the word
related to it since our word has broken down into different vectors in different high dimensional space
so it will look at oh this basically this id means oh this is from this word and the word means a number
of different word art and the word is basically a list of vectors or a list of numbers which is a vector
## [80:00]
cool basically for earlier models or you can say a lot of models a word is breaking down or a word is
you know transformed into a vector which is of 768 dimension which basically means that there are 768
different decimal numbers to define a single word and then why do we define these words as a vector
because in that that way we can operate in the vector space that oh i can do this monarchy kind of thing
## [80:30]
and i can do gender gender kind of thing like similarly and that's why we transform them into a vector notation
and then by these vector notation we can reduce a lot more stuff then we were not able to do it earlier
were we able to catch up to these this is basically just a recap from week one or week one class
one nothing has changed here it's the same thing just you know more visualization and all and what
added here is basically we'll see this in code as well so that's the only thing that's been added
## [81:00]
i don't think much happened so yeah is it all good is it not good
80 percent 85 87 cool cool cool cool there are some people who might have skipped the earlier class are
maybe struggling with it but let me see if i can do a quick recap here
if we look the concept of embedding is simple we treat words as different vectors why do we treat
## [81:30]
word as different vectors because if we treat them as vectors we can operate them or put them in a space
where they can you know represent different things so let's say my world is just a 2d world and in this
world we have two things which i care about one is gender and one is age cool i want to put in adult
where would i put it i know that adult is neither female neither male so it will be between these so
it is at five at gender you can see that adult is in five in gender because i know that it is neither
female nor male now what would be the age of it it cannot be you know we definitely know that age of
## [82:00]
adult adult would be somewhere he's definitely older than a child or an infant or a boy it will be
definitely more than that now let's pick another word now the another word is grandfather we know
that the gender of grandfather is male so it's gonna be at this end of the graph we know that the age of
grandfather is you know very very high so it's at nine in the age and one in the gender if we have to
## [82:30]
let me bring if we have to put in grandmother where would it be similar grandmother is a female so it
would have been in this end of it and we also know that age of grandfather and grandmother would be
similar so my grandmother would be somewhere here this is why vectors help us to do that since they can
operate or you know work in multiple dimensions each dimension might mean some different meaning
and that's why vector are very helpful to us this is just a recap of first class so yeah basically look
at that if you're not able to understand in 3d what happens one more dimension get added so we have one
## [83:00]
more meaning to attach word to what this basically means is we have a lot more things that can happen
but this finally basically breaks it into all the similar thing would be at a similar place all the
dissimilar thing would be away from those so all the fruits would be in a basket all the animals would be in
a basket all the computer equipment will be in a basket all of that while the computer basket and animal would be
far away from each other because they're very dissimilar so basically so same thing is going to happen
similar things are going to take close to each other while dissimilar they're going to move from
move away from dissimilar things these are all the stacks if you can read it but it's the same thing
## [83:30]
for example w man the man vector's point here the woman vector's point here so if i bring in my pen here
basically moving in this direction is basically moving the gender if we move king this direction what would
happen we get queen like you can see it right if we move king into this direction we are getting queen if we
are moving man into this direction we are getting woman so we can deduce that oh moving into this
direction changes the gender okay so we deduce one thing now if we look at the other side moving in
this direction man is becoming a king and same goes for woman moving the woman in this direction is
making the woman a queen what can we do from it you can basically say that oh moving in this direction
## [84:00]
is adding some monarchy status to a man or a woman a man is becoming a king and a woman is becoming a queen
so we now understand that oh moving moving in this direction means this moving in this direction means this
so now let's see what the original query i had i had king minus man so king minus man would basically mean this
and then adding woman then adding woman and we have to do the equivalent of it which would be queen
so king minus man plus woman would end up at king we basically get it very easy very yeah same thing
we did in the first lecture just with this visualization and some other visualization we
had earlier of the grandfather adult and all of that but the main thing to understand here is that
## [84:30]
direction also has a meaning and we can deduce a lot more meaning by looking at similar words and how
they behave when they move in different directions and we can also build up different relations by looking at it
that oh man minus woman what would that become and then king minus queen what would that become if i
remove monarchy from man and add change the gender of the man and then add monarchy okay so king
removed monarchy was a man change the gender is woman adding monarchy status is a queen that's how
the relational encoding becomes and we can reduce a lot more universal patterns and that is how embedding
helps us a lot now do we get it basically this slide basically means that each tokens get an id and by
that id we are able to look up that oh let's see what this id represents this id represents some
## [85:00]
vectors and the vector is the same thing we just deduced right it is basically something pointing in very high
dimensional space and basically we can reduce a lot more meaning from the use of it now do we get it
doing a poll again cool 95 98 great so we now also understand what embedding is and how embedding
done the only thing we are adding here or adding in this lecture from the earlier lecture there's nothing
more it's basically just to make it concrete and how does it behave we'll do and say we'll verify
everything that oh even if we do or write it in code things are going to be the same somebody is nothing
that each id is attached to a high dimensional vector each vector by each vector we can you know go in
## [85:30]
different direction and change the meaning of it and pack multiple vector and make in 3d there's going
to be cluster in 2d we can we've already seen the adult boy again for that kind of thing and that's
basically the embeddings now if we move to the code can you guys see my screen before i move ahead
can you guys see my screen do you guys understand are we ready to get into the code
yes yes yes yes yes yes yes yes yes cool 600 people still here very great cool now let's look at it
so we are importing numpy we are importing matplotlib these are basically the same libraries we have used
## [86:00]
earlier this is new one it's not important you understand it you learn it as i've said don't
worry much about the code understand the concept well if you are able to understand the concept well then
you can build a lot more stuff with the use of ai if you just know the concept it's good if you
understand the code it's not well it's not the worst thing that can happen if you don't you already
have gpt you already have claude in your hands whenever you want you can understand whatever you want
cool but you should be able to get a general idea by looking at the code okay so this is what's
happening that's great i understand that if i need to get deeper i can get deeper with the help of
different elements cool i am pro lm most of the code i write is from lms most of the people who are
## [86:30]
writing code in different companies are lm so it's good if it's good you don't use them in the learning
phase but once you are or you're not doing coding from sometime it's okay to use some help if you're
not basically it's very stupid to not use lms in the industry now since it's very you know it improves your
pushing speed or you know efficiency by a lot and why not why don't you want to push fast when you can
cool so we are importing the same libraries here we are defining the vocabulary size of this
we are defining the embedding dimensions what are the embedding dimensions is basically how many
numbers do we want to have in our vector cool so for every word we'll have a vector and that
vector would contain 768 different decimal we are randomly passing these numbers currently because
## [87:00]
at first everything starts randomly and as we train them things get changed and get adjusted we know
that from the earlier class we are building on top of concepts so everything can be deduced and
everything can be you know learned very easily so we defined vocabulary size that we are going to have
only 50 000 tokens in our vocabulary each token is going to have this dimension which means each
vector would view of the shape of each vector would contain 768 different decimals then we randomly
initialize the metrics or embedding metrics and other code is just to print it out so basically the
embedding matrix is 50 000 vocabulary and each token 50 000 tokens and each token is a dimension
so they so basically yeah this total of 38 million parameters just for embeddings so when our model
## [87:30]
trains we have to train 38 million parameters just for our embeddings this is just at the scale of 50 000
vocabulary size imagine the scale of dpt and 40 there's a lot more tokens in embeddings than we can think of
cool now let's look up how now let's see how the lookup works so basically the text is hello world i ask in the next line to tokenize it then it
that word and then it basically finds out which tokens it relate to and what is the first 10 values of
that vector so here the text is hello world the token ids are 9906 and 1917 but if we look at 19906 it
## [88:00]
represents hello a shape is 768 since every token is 768 dimension and the vector of that looks something
like this and at start everything is random so yeah this vector is random as well the second token is
1917 which is space world space world also has 768 why because the embedding dimension is 768 each vector
oh sorry each token is going to be a vector of 768 different decimals the 10 values of it looks something like this now we understand oh i can
i created my own vocabulary i defined the size i generated the weights randomly i know the total
number of parameters this is how the lookup works so we understand a lot more than we had earlier now
we understand everything now we have just looked at or seen it in code as well now let's download or
## [88:30]
install and basically see how the word similarity or the direction kind of thing works in code so we're
going to install a library named gen sim it's basically going to help us to visualize these things
but yeah the same thing so we are loading a pre-trained word vector what that means is we are not
training something on our own we are just using something that is already trained this one is globe wiki giga word 100 so basically this is
100 dimensional a little bit defined 768 dimension but this one is dimensional it might take some time
to load till then are we good with this do we understand everything if not record do we understand
the concepts are we clear on everything do you yourself now can look at the code and say oh i know why
## [89:00]
dimensions are like this i know why this is like that cool 80 90 damn everyone seems smart today
85 percent of people says yes 86 87 we'll just go through the code since it's run
so we are defining a vocabulary size of 50 000 which means that my model or whatever i'm making
is going to have 50 000 tokens each token is going to be of 768 dimension what that means is that each
token is going to have a vector and that vector are going to contain 768 different decimals cool i know
## [89:30]
that then i'm randomly initializing the weights at first or the parameters at first because everything
starts at random at first and then as we train them while bringing the lows down and doing the back
propagation the thing we did in the earlier class and understood about the earlier class we're going to do the same
thing for you know tokenization embeddings and then the what is it different self-attention modules and
transformer as well together each of these have different parameters attached to them and all of
them train as the whole modules get trained so we have 50 000 vocabulary size which means 50 000 tokens
each token is 768 dimension which means that each token it's attached to a vector and that vector
contains 768 different decimals at first we initially randomly initialize it we get this different number of
## [90:00]
vocabulary size and id i think it's still downloading then we are basically looking at how the lookup works
so hello world is basically two tokens one is 9906 and the other is 1917 let's look at what 9906 points
do if i ask yeah so 9906 we all know that it's referring to hello then i know that embedding
shape is 768 why is that 768 because i defined that you know i defined that here that oh the
embedding dimension is going to be 768 cool the next thing here is the first 10 values the first 10
values of the vector the 9906 is attached to a vector which defines you know world hello in a
## [90:30]
different vector space and the first 10 values of it looks like this then we have the next token which
is 1917 which represents the space world so we can see the space and the world here this also has the
shape of 768 because we defined that and the first 10 value of its vector looks something like this
then this is a package or library we are downloading and this by this we'll be able to decide how much
or we'll see the different relation we can have in vectors why am i using this because i cannot train
my own vocabulary this fast so we are using something that's already trained this one is trained and
the name has glow wikiki govern this is trained on wikipedia let's say is the name suggest and these
## [91:00]
have 100 dimensions r the one we have defined is has 768 dimension so each vector here is going to be is
containing 100 different decimals while r1 was containing 768 different decimals let's wait it oh
it's very slow cool now do we understand it as we have recapped it over since it's downloading
earlier it was 85 percent now i suppose it's 90 plus percent
cool now it's 100 percent it's great 95 very great everyone seems to do understand the code as well
so smart cool cool cool we'll move ahead as soon as this is downloaded why is it so slow
## [91:30]
seems to be very slow what do we do we can just wait oh we can just you know yeah we already know
what our vocabulary is what our embedding dimension is we know that at first everything is random or we
initialize random weights as we train them our ultimate goal is to you know reduce the loss
as we reduce loss we use back propagation to you know adjust the parameters and as the adjusting happens
this random matrix gets changed into something which has some more meaning and is more fine-tuned
cool we now we know why we randomly initialize it this is basically how lookup works that the model is
## [92:00]
going to go at oh hello means 9906 let's see what 9906 translates into
oh 9906 is a vector we know that our vector is 768 dimension let me print the first 10 values of
it this is what it looks like the second is 1917 which is space world it is also 768 dimension since
we defined that let's see what the first 10 values of that that are cool this is very slow so meanwhile
we can look also look at the chat and yeah once let me do the poll once and then we have a chat for
a minute reload the poll everyone seems to understand everything today we know tokenizers we
know how to code it out right we know embeddings we know how to code out and build different
## [92:30]
relationships in embeddings great let me open a chat for some time and let's see
yeah the class is too slow because i just don't want to you know
go very fast and write out the code for attention and then half the class is like oh
really loved the class since it was very fast paced i don't want to you know just miss the other half if
you already know this stuff that's very great what you can do is basically you know learn a bit more
yourself you can understand basically try to find out why how the other researchers are trying to you know
get rid of tokenizers and let's see if i am able to understand what they are doing that's what more
you can do why matrices are used in representing data very good question because what we use finally
## [93:00]
to train or you know to do this whole backpropagation kind of math is gpus gpus are good at processing
small numbers and doing small vector multiplications that's why the obvious choice is to go with vectors
since with vectors we can define you know in a lot more dimensions and we can point to a specific
point that's first thing and how do we manipulate these vectors is basically you know doing this
different matrix multiplication to basically come up with something new that's why matrices are used they are
also very efficient on gpus and also help us to define a lot more with loadless cool cool cool
i mean yeah there's definitely a demonstration link for embeddings they're definitely a demonstration
## [93:30]
link for self-attention i've already shared you that you know that how you can visualize and see how
data is flown into gpt3 gpt3 excel and the nano gpt1 that is good why randomize because we do not know
what the actual values are we wanted to you know train and learn that why we initially start with random
values and over the time as the model trains it gets readjusted to something that is basically making more sense
cool cool cool continue continue continue great i think those were the main questions it is downloaded
now let's load the word king and see the most similar so basically this code is i have written
a word which is king here and what am i asking in this line is basically give me the 10 most similar
## [94:00]
word which are matching to my word which is king so let's see what are the 10 most similar word to king
the first one is prince the second one is queen the second son brother monarch throne kingdom father
imperial then there's some random ii these are the 10 most similar words according to this
globe wiki giga word now imagine that gpt or you know claude they might have something which is more precise
this is also very good like prince is very very well related to king queen is also very well related
to son brother monarch are also throne kingdom father emperor are very well related to king imagine
chat is also much more smarter and they have much more optimization much more vocabulary so they are
definitely you know doing a much better thing at him let's try for ourselves if i put my name here i
## [94:30]
don't think i'm let's see what am i most similar to so rishabh let's see oh it definitely figured out
that rishabh is a name and it is suggesting me different names which are similar
super money shivam raiko generic sure way mini krishankumar these are some words that are similar
to mine if i put in computer here let's see what happened it is showing me 10 similar words to
computer computer software technology pc hardware internet desktop and this is basically how different
vectors which are already trained are you know in a similar cluster so this is just giving me the 10
closest word to this cluster or this word in the vector space this way you can understand that oh
## [95:00]
this is why the similar words are you know close together and they can easily help me find similar
words for my input word on my query now let's look at this famous analogy which i'm going about so we have we are
finding more similar words for king so basically i've written king and woman and man positive and
negative means plus minus so king and woman are added because you can see this plus between king
and woman and then minus man so you're going to see what are the four top five similar words to this
equation let's remove it let's see the first one first so which is the most related word to this
kind of analogy and the first that comes up is queen and that was our answer as well now if we do it
## [95:30]
too we can see second similar word which is monarch because we know both of these relates to monarchy
great if we add three we can see oh then there's throne and there's going to be similar stuff to that
then there's dota then there's princess so now do we understand it in code and you know in theory as
well that why does this happen how vectors you know point to something in very high dimensional space
in 2d we did it by gender and age in n dimensional like in this model is 100 dimensional so think about
how better or how richly it can define a word and that's how it can you know play similar words
together and that's how i'm able to find similar words which are close to each other there are more
different analogies like paris minus france plus germany is going to give me the capital of germany which is
## [96:00]
berlin and then bigger minus big plus cold is basically cooler because big r minus big is then
we are basically we are adding er to cold that becomes cooler or colder we have both of these
in the similar words now do we get it in code as well in the theory as well the class might be slow
just taking everyone together next class we'll code up attention we'll just give a gist of it today
and then see the next thing is going to be the new thing we haven't talked about positional embeddings
yet but everyone do seem to get what embedding is what tokenization is cool now let's go back basically
yeah we can do one more thing we can visualize this as well i have the code for it as well so
## [96:30]
don't worry about this this is just about visualizing so let me plot it out and then you can
Thank you.
## [97:00]
Thank you.
## [97:30]
Thank you.
## [98:00]
Thank you.
## [98:30]
Thank you.
## [99:00]
Thank you.
## [99:30]
Thank you.
## [100:00]
Thank you.
## [100:30]
Thank you.
## [101:00]
Thank you.
## [101:30]
Thank you.
Thank you.
## [102:00]
Thank you.
Thank you.
Thank you.
## [102:30]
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
## [103:00]
Thank you.
Thank you.
Thank you.
Thank you.
## [103:30]
Thank you.
## [104:00]
Thank you.
## [104:30]
Thank you.
## [105:00]
Thank you.
## [105:30]
Thank you.
## [106:00]
Thank you.
## [106:30]
Thank you.
## [107:00]
Thank you.
## [107:30]
Thank you.
## [108:00]
Thank you.
Thank you.
Thank you.
I need them.
First of all, we start with the problem.
So here I have mentioned that the dog bit the man.
If we don't say anything and just pass these two information or these two sentences to what?
ZZPT, Claude and any model and ask it, do you, can you see the difference between these?
Do they mean different?
Do they mean different things?
They're definitely going to reply that, oh, they definitely do mean different stuff.
## [108:30]
In first case, the dog bit the man.
And in the second case, the man bit the dog.
But think about whatever we have learned till now, they are just, we are just treating Word
as some tokens.
And then those tokens have some token ID and token ID have some vectors attached to them.
If you remember, first of all, do we remember transformer?
How, why was transformer great?
Because it was fast, right?
Why was it fast?
Let me open up chat.
Why was it fast?
If someone can tell it.
Parallel, parallel, parallel, parallel, parallel, parallel.
## [109:00]
Definitely, a lot of parallel, definitely.
Transformer is fast because it is parallel.
It takes a low, let's say this is a whole sentence and these are different tokens in it.
Transformer processes all these tokens parallelly.
Do you, now do you, can you think about what happens differently here?
Now can you think, why do we need positional amending?
Since everything is passed down to the transformer at once, it does not know where the sentence
start, where the sentence end, where is this word from, where is this word from.
So imagine to a transformer, the dog bit the man goes at the same time.
And the man bit the dog also goes at the same time.
It does not understand.
It just sees, oh, this token relates to dog.
This token relates to man.
## [109:30]
This token relates to bit.
It does not know that the word start or the dog comes here in the first.
It does not know that the dog comes first in the first sentence and the man comes first
in the second sentence.
It does not know that.
And up till now it knows that, oh, I pass everything parallelly.
That's why I'm fast.
That's why I'm transformer.
And every word is some token and some token is some token ID and then some vector.
It only knows that up till now.
We only know that up till now.
Now we can see the problem.
It does not know the sequence.
It does not know where the sentence start.
It does not know where the sentence end, right?
That's the problem of sequence.
Transformers are very bad with this inherently.
We know, and there's very logical reason behind this.
## [110:00]
Since everything is getting passed parallelly, everything is getting passed at single time
to the transformer.
It does not know that, oh, now think about it.
What were RNNs?
RNNs were processing each word at a time.
First word going, second word going, third one going, fourth word going.
It was naturally able to predict that, oh, if I'm getting the first word now, second
word now, third word now, this is basically the sequence.
What is the problem with transformer?
Now that I'm processing everything parallelly, now that I'm processing everything parallelly,
I do not know what the sequence is.
Just a second.
I have to share some.
Yeah.
Now that I'm processing everything parallelly, I do not know where the sequence started,
## [110:30]
where the sequence ended, what came first, what came second, what came third.
This is the problem of sequence.
And we know why RNNs were good with it.
Since RNNs processed every word, you know, one by one that, oh, my name is Rishabh.
It knows that, oh, there's a sequence in it.
My name is Rishabh goes as, as it is passed to me.
That's the same sequence to transformer.
It goes at like you at the same time, everything goes, everything, you know, travels at the same
time since it is a parallel thing.
While the RNNs were a sequential thing.
That was one of the main difference between, you know, RNN transformer that inherently brings
the problem of sequence.
And that's why positional embedding exists.
We somehow add, have to add this information about position to our embeddings.
## [111:00]
Our embeddings cannot just be the meaning of the word, but now they also do have to contain.
Where is this word from?
Is this word from the initial kind of context or the initial kind of initial, initially does
this word come initially in the sentence or is it at the last of some sentence?
This is the problem of sequence.
This is why it happens in transformers.
This is why it does not happen in RNNs.
This is why we need to solve it.
This is why we need to add emotional embedding.
Were we able to get it?
Are we able to get it?
Let me just do a quick poll.
Very intuitive.
If you know why transformer are fast, but you know, very kind of a magical thing that we
have to figure out that, oh, currently I'm passing everything parallelly.
## [111:30]
If I'm passing everything parallelly, I do not know what comes first, what comes last, what comes
second, what comes third.
Do we understand the problem?
We kind of understand what we need to solve here.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
Okay.
So we have to do that.
## [112:00]
Okay.
So we have to do that.
What do we need to solve here?
Let's do a poll.
Great.
96, 95% of the people do get it.
Great.
Great.
Great.
Great.
Great.
One of the very, very fun thing, right?
RNNs by processing everything, you know, by sequence, sequence, sequence.
So they inherently, they, by default know that this comes first, this comes second, this
comes third, this comes fourth.
Instead of what are transformers doing?
Why are transformers fast?
Because they process every token.
Every sentence we in the contest window get passed.
As, as it is passed parallely or as it passed at once, it does not know what comes first,
## [112:30]
what comes second, what comes third, what comes fourth.
If you look at this, these two sentences, the dog bit the man and the man bit the dog.
Both of these basically are made of the same tokens.
Right.
And if all of them get passed at once, our model does not know because we do not have passed.
We did not pass any personal information.
Why?
If this was, if this was an RNN LSTM, it would have gone like the dog bit the man.
They were sequential model.
There was already a sequence in them.
That's why the name sequential model.
RNN, whatever RNN did not hit positional embedding for that.
Why do transformer need it?
Someone asked to recap that.
That's why I'm just going over again.
## [113:00]
Why transformer need it?
Because since we are passing everything parallely, we definitely need to, you know,
add some kind of positional information.
Otherwise my transformer is never going to know that.
Oh, the dog bit the man and the man bit the dog are two different sentences.
Since it's seen what it, to transformer, it looks like, oh, they, they contain exactly
the same tokens and exactly the same tokens.
So they are the same sentence.
But as soon as I, as I pass the information about, oh, in the first one, the dog comes
first.
And in the second one, the man comes first.
Just this change, changes the whole sentence to us.
It is very intuitive since we read the word in the sequence to transformer.
It is very hard because it is doing that in parallel.
Cool.
## [113:30]
Now we have, now everyone understand it.
Let's do a quick poll and move ahead.
We understand the problem.
We somehow need to solve this position, right?
96, 97, 96, 96, 96, 97.
Great, great, great, great.
Going over it fast.
Going over it.
Sorry for the delay guys.
Yeah.
Cool.
We understand one of the biggest problem.
Now, how do we add it?
First solution came.
We will use something known as sine cosine waves.
So we all know sine waves.
Sine waves goes like this.
Cosine wave goes like this.
They said, we are going to use sine cosine waves to solve this.
## [114:00]
If we look at it, how are we going to solve it?
If you look at it like this.
Let me bring up n here.
This P0 is one positional embedding.
This P1 is one positional embedding.
This P2 is another positional embedding.
And this P3 is another positional embedding.
Cool.
So what does this basically mean?
This is the first word.
This is the second word.
This is the third word.
And this is the fourth word.
Cool.
Now, how do I assign these?
So see what is doing.
P0 has the, so we basically generate four kind, four sine cosine waves with different amplitude.
So you can see one has, one has more width, one has less width.
One starts somewhere else, one starts somewhere else.
So we generate these four kinds of different sinusoidal waves.
One is sine, one is sine cosine waves.
## [114:30]
And each one of them have different, you know, amplitude.
That's why one is, you know, more elongated, one is more, you know, concise.
So now look at it.
How the first word gets its positional embedding.
The first word start at the very, you know, start of it.
So from the first wave, it is going to choose this.
From the second wave, it is going to choose this.
From the third wave, it is going to choose this.
And from the fourth wave, it is going to choose this.
And from the fourth wave, it is going to choose this.
Let me see if I can, you know, bring this.
Yeah.
You are able to see.
Nothing else matters from the screen.
So I'll just zoom it in.
Let me clear the drawing and draw again.
Cool.
So this is the first word.
## [115:00]
This is the formula which is used to derive this.
But we are going to see.
So we choose a set of four sinusoidal waves.
Each of them have a different amplitude.
One is from 0 to 2.5.
This one is more longer.
And this one is even more longer.
And this is sine wave, cosine wave, sine wave, cosine wave.
We have a set of these with different amplitude.
Now, let's see how we get this.
For the first position, I'm going to get this.
And this, basically this, and this, and this, and this.
What does this do?
It basically, we make a set of it.
From these four, if I choose this very first position,
that means that is the very first position of my sentence.
cool for the second word what i have to do let's move something up let's move by you know 0.5 and
## [115:30]
i'm going to choose this point i move the same distance of 0.5 in this wave and choose this i
move the same distance of 0.5 in this wave and choose this i move the same distance of 0.5 and
choose this now we got this uh this set of position so this relates to your p1 we we can
clearly see it now i want to position my third word my third word is going to be the same i'm
going to move 0.5 in this wave 0.5 in this wave 0.5 in this wave and 0.5 in this wave let me change
color a bit to highlight it and then this set of it basically this set the set of waves four waves
## [116:00]
is going giving me the third word then i'm going to the next word in my sequence for this word i'm
going to move again 0.5 for this way 0.5 for this way 0.5 for this way and we are again going to get
a new set of words which is basically this oh this is too much uh how do i undo this yeah so yeah we
will we move this and this is our final wave for the fourth word and this relates to p3 why do i need
to do this sinusoidal sinusoidal waves are the first thing that emerges emerges to the mind of
researchers that oh if i'm going to use this let me clear my drawings to make it cleaner i can use
## [116:30]
this i can use you know a set of 3 4 5 10 50 different sinusoid sinusoid sine cosine waves
with different amplitude at each level that way no wave is same at the same point and if i make a set
of these like each column here each column that we you know just do is very unique to itself that
column and that same configuration is never going to repeat again that basically means my position
one is fixed how is my position one fixed i generated four sine cosine waves with different amplitude now
if i selected one point on each of them and made a column of this that same configuration is never
going to repeat that is how i got my p0 it's you can see it's 0 1 0 1 and 0 1 0 1 is never going to
## [117:00]
repeat on this sentence again or in the sequence again of four different sine cosine waves now i
moved some distance up of 0.8 i moved some distance down some distance down equally on all these four
and got the second set of you know values this is 0.8 0.5 0.6 0.7 if i make a set of these a
column of this i'm never going to get the same set again because i moved all of these waves are
different all of these are different amplitude and i'm never going to land on the same set of
configuration so that gives me a unique you know unique column or unique set of weights or unique
set of values for my second position now i could do the same thing again i move to the next point i
move to the next place into into this wave same for same goes for all other three waves i select a set
## [117:30]
of values these set of values are never going to repeat again because everything is different every
wave every wave is different like this is sine wave this is cosine wave this is again sine wave but
this has much much more amplitude this again is a sine coast wave but this also has much more amplitude
so to some so any configuration any column is never going to be repeated again this was the whole idea
of adding position embedding let me small minimize this this was the whole idea of position embeddings
that oh i can generate multiple sine cosine wave with different amplitude and this way i can you know
select a set of configuration select a set of values which are never going to repeat ahead in the
## [118:00]
algorithm or in the sequence of these waves and that's how i am getting my unique value this is the whole
algorithm this is the whole diagram or this is the whole formula that's what is exactly doing we are
generating a bunch of sine cosine wave in each of those waves we are selecting a point which is you
know same on all the four waves at the same position but on that same position every wave is different
if every wave every wave is different on that same position their values are going to be different
and that's how i'm never going to get the same values again and i'm never going to get so that i'm
never going to get the same values again and every set of values are unique here we have selected four
## [118:30]
waves you can see one two three four values and these four values i'm never going to get again so
they are unique and since they are unique at every yeah point i can use them as position so i know that oh
zero one zero one we all know that sine cosine wave starts from zero and sine starts from zero and
cosine wave starts from one my model also knows that since it is very reducible it is very programmatic
it is very you know natural in our world my model will obviously know that oh these are sine sine wave
okay okay zero one zero one is the initialization of any sine wave if you are not going to the negative
side of it so that's how i know that this is the initial starting of my sentence now if i add this
information to my first token or my first embedding of the word if i add these both now i have the
## [119:00]
meaning of the word as well as its positional information if i add these both what does happen why my embedding
for my vector now has the information of both the meaning as well as the positional information
this was a lot do we get it very very intuitive to think about it that i am going to generate four
different sine cosine wave each of them with different amplitude if i select the same point
on different waves are they going to be the same no if i move ahead on this wave and select different
points and you know make a set of values for four four four can they ever be same no because every
wave is different and we are moving ahead in every wave that's how so i can move by the same amount
and then get the well and then get a set of values is and these set of values can define my position initial can be
## [119:30]
0 1 0 1 that's how my model was oh this is where the sequence starts from and as soon as these you
know go up and go down in different waves the model was that okay we are moving across a sinusoidal wave
and i know how that behaves and i can deduce that what is this first sequence but in the second sequence
in the original word embedding or the word meaning we can now add the positional meaning and together
they make the final embedding which we pass to transformer do we get it
damn 70 oh cool you don't seem to get it do you guys know about sinusoidal waves cool well it starts
## [120:00]
with that
this is basically a sine wave sine wave starts from zero have some amplitude amplitude is basically the
space between these successive waves right this is course course wave course wave starts from one this
is again sine wave but it is much broader much higher amplitude this is again a cosine wave but with a much
much longer amplitude do we at least get this let's go step by step do we get this difference of between
sine wave cosine wave and what is amplitude
## [120:30]
cool cool cool yeah basic a 10th class stuff i would say yeah so this is how a sine wave looks
like this is how a cos wave looks like for my model i am selecting four of these one two three four one
is sine one is cosine another we have sine cosine but with different amplitude now how can i make sure that
you know i am going to give a set of values to my first word that are going to be that are going to
define the position right i will choose the very original very start of these so this is the first
let me change the color so this is the first this is the second this is the only third wave this
## [121:00]
is the start and only fourth wave this is the start if i make a set of these what do you think will
happen i make a set of these how it got messed up why is it so hard to draw a rectangle cool now we
chose the initial position of four waves for sine wave it was zero it is one it is zero and it is one
so we go to the very first set of values which is zero one and zero one this is the position this is
the p0 position or you can say the first position now let's look at what this now let's look how we
are getting the second position cool we moved ahead equally in all these like you can see these comes
## [121:30]
in a straight line if i draw the second values all comes in a straight line right uh they all come in
a straight line that means we have equally moved in all of them if we move equally in all of them
we are going to reach to some new position for the first time we reach 0.8 for the second for the
first course where we reach 0.6 something for the third for the second cosine wave we reach this and
for the second cosine wave we reach this so we made a set of these equations how did we end up here we
moved equally in all of the different waves and we ended a different set of you can say a number
we can we ended up at a different set of values what does it help in initially we got our first
## [122:00]
position we got that oh if zero one zero one happens this is the initially the start of sine
cosine waves and that is my first position right if i move ahead by some value and then get the
values of each waves that will give me the second position if i do the same thing and move ahead
by the same value and get and get values of each waves that are going to be different and this is
going to be the second this is going to give me the second position how does my model know my model
know that zero one zero one is definitely going to be the start of any sinusoidal equations even if
there's about thousands it's going to be at first zero one zero one zero one zero one zero one zero one
as we move ahead it knows that oh the sine waves values goes up while the course wave values goes down as we move
ahead and it will know that by the way it is going down it will figure out that this is the amplitude which means this is the
## [122:30]
different wave this is a different wave do we get it do we get that sine wave starts from zero of course
it starts at one as we move in sine wave it increase first then decrease while in cosine wave it decreases
first and increases do we get all of these basic terms last thing let me first clear the drawing and
then do a poll very basic things just applying it to machine or transformer or machine learning
yeah 97 percent people now get it great great great great that's why i you know went with tokenizer and
embeddings first because if i directly started the positional embedding no one would have understood what we
## [123:00]
what we are doing and why do we even need to do this and then why also the information of transformer is
necessary for this that's why this whole was in a progression and yeah it might have looked slow at
start but yeah this is the you know interesting part of why transformer need this and how we are doing
this is basically we select a set of sine cosine values we know how they behave it is very natural form
of it is very natural way a sine wave behaves very naturally a post wave behaves if we increase their
you know amplitude we know that some things are going to change but the way of they behave are going to be same now we
intuitively think that oh if i select the first value in any set of sine waves it's always going to be zero one zero one as i move ahead i
## [123:30]
can see that 0.8 0.5 0.6 0.3 0.7 happened i know that oh 0.8 and 0.7 they increase from zero zero that
means they are from sine waves while the other two decreased i mean they are from course waves and
by the value i mean we move them the same amount and one got you know lesser one got a bit more
lesser and this is because one has less amplitude one has higher amplitude and this is how we move ahead
we are able to figure out oh i started at this position all the column or all the zero one zero one was
here then i moved ahead something same i moved ahead something same i model by training would know that
oh this is the sine cosine wave i am i'm going to be trained for this i know how sine cosine wave behaves
and i know that how personal information is being conveyed to me now do we understand
## [124:00]
positional limiting i'll do a poll again basically very simple things happening you should know what
a sine wave is what a cosine wave is sine wave start is zero cosine wave start is zero sine wave
first decrease first increase then it decrease cosine wave first decrease then increase very simple thing
pull we launch the poll we launch we launch relaunch relaunch
yeah now 95 97 percent of the people do get it great we were waiting we were building up in this
## [124:30]
part so now that everyone understands what personal encoding is now the next question is oh rishabh i
have the word embeddings now i have the personal embeddings how am i going to pass these two very
simple thing the most dumbest thing you can think of that this is again how personal embedding work it
is going to be the same thing if i you know enlarge this honestly it is shown that on a straight line
this behavior thing and why we can't just use a straight line because on a straight line this set
are going to repeat again and again and that will make it harder so this is a straight line and we
are moving ahead on it that's why we choose a total waves for which on which with different
amplitude as we move ahead different values are going to be there and by different values we can
## [125:00]
deduce that oh this moved ahead this moved ahead then this moved ahead and so this way this
creates a unique fingerprint and yeah pod functions are very good sinusoidal and sine cosine are pod
functions and that's why we chose them since a single line if we use if we use a single line every point on
that would be the same and the model would need you would have a very hard time even as human would
have a very hard time record that right so what makes sense obviously to use something that changes
you know as they go and as they increase the amplitude we're making sure that every set of
columns or every set of values that we are choosing are very unique to themselves this is the reason for
fine waves they are repositions and sine waves are very generalized there's nothing to learn about
## [125:30]
them so positional embeddings has nothing to learn about them sine waves and cosine waves are nothing to learn
about them so that's an extra for it and then we can use yeah we can use like 10 000 of different
amplitude and that way you know make sure that it's very unique to everybody every position embedding is
very unique and they're definitely definitely never going to be same for anything now we understand
tokenization it is breaking it is basically converting text into token ideas and then these token ideas
means something which is embedding vectors embedding vectors tries to you know make any attach a meaning
to this via vectors we have seen that already and now we have this which is basically trying to
understand what this which is basically trying to you know add the information about position why do we need
## [126:00]
the positive part of information comes again because transformers work parallelly if they work parallelly
and everything gets passed at once it does not know that oh da came first and my name come my name
is rishabh are all in a sequence we have to pass from ourselves we have to pass it this is the
sequence it's low since you are working at once you do not know what the sequence is let me tell you
the sequence how do i tell you the sequence i add a position embedding how do i add a position embedding
the first step was to basically you know think about oh i can use basically what if i use a single line
and you know do four set of these single lines and give a different column but lines are you know always
the same and they are going to repeat the same things again and again that will basically hallucinate my model
## [126:30]
since it will talk oh earlier this was this position now it is this position earlier it was that will
happen on a single line that was that why we are not just using a single line then this has a thought
why what about if we use periodic functions what are periodic functions sine sine waves are periodic
functions sine starts from zero cosine starts from one cosine decreases sine increases so it was very
obvious to use sine cosine just a second i'm getting a collage
## [127:00]
yeah so basically we know about tokenization we know about embedding and now we also know why did we
need a position embedding at first place because earlier in rns we did not need it why do we need
it in transformer because everything gets processed at first and that's why we need it this is where we
are let me zoom this as well initially we start with a simple sentence we tokenize it we pass it and
get the token embeddings which is basically the 760 dimensional token embeddings now we get this
position embeddings how are we getting it we are getting it from different periodic functions which are different
amplitude if you if i zoom in more let me zoom in more if you look here this has much more
## [127:30]
different sine cosine waves with different amplitude and different height and they are definitely going
to be different at different spaces and that's why we chose to go with sequence uh periodic function
at first because they are very intuitive for us as well as there's nothing to learn about them
sine cosine waves are already learned so that also saves us from learning this position embedding as well
so at first when position embedding came into the picture there were no learning parameters there were
no parameters in this position encoding because sine cosine are already learned we already know what the value of
sine cosine is going to be on any point and we can always reduce it from a formula i want
already showed you what the formula is don't care about that but now do we understand the pipeline
## [128:00]
and how does all these things happen why do we need position and position embeddings how is
when embedding being calculated why periodic functions for the choices for it we can see we are moving
ahead in the journey and we'll soon be looking at self-attention feel for our network residual
correction and all of that let me reload quickly
great great great let me get some water i'll be back so yeah we are just going to see how we're going to do it in code
and then we'll see we already know how do we do tokenization how do we do embeddings and you know
## [128:30]
set them up in a vector space we are going to see how are we going to add these personal embeddings
and we have the token embeddings we have the position embeddings we add them together we get the final
embeddings so if you look at the diagram here as well we have the token embeddings then we have the
position embeddings we add them together we get the final input embeddings and then these final input
embeddings are passed to our transformer do we get it we get it i just did the poll now what we do what do we do
this is the summary i already summarized it much more that the transformer need to know what came first but what came second that's why
potential embedding is necessary for this equation or for this role of transformer earlier rnns and lsgm did
not need it because they were already processing stuff sequentially that's why there was no need of
## [129:00]
potential embeddings now we do need potential embedding because we are passing or processing
everything parallelly and if we are processing everything parallelly we do need something to
define positions how do we define positions recesses we if you think about it intuitively we'll start with
a straight line and if you chose points and straight line they're going to repeat okay what's next
they thought of periodic functions what are periodic functions periodic functions are sine wave cosine waves
sine wave is we already know what sine wave is we already know what a cosine wave is they use multiple
set of it with different way amplitude and different frequency that resulted into multiple different
you know unique fingerprints we can get from these different sine cosine waves and we thought to use
that the plus is that these sine cosine waves are already learned we already know that we can find any
## [129:30]
uh we can find the value of sine cosine wave for any value since they're already calculated and there's
nothing to learn about them so there's also zero learning parameters in it do we get all of this i'll do a quick poll
and i'll get some water and then we are just going to get into the power of it and that will be the end of the class
great great great great great great 100 100 great guys 98 just be back in a minute
## [130:00]
cool cool cool
cool screen is sharing everything is good should we get into the code
sorry for keeping you up this late 10 more minutes and we're done with it then we're going to see
the transformer in the next session but we know up till now that how we process tokenization how
## [130:30]
we did our token embeddings how we did our position embeddings why do we even need position embeddings
why did we not need them in r and n c ls tms they are used why do we need them now why are they not
learned parameters cosine and cosine are already learned you can find the value of sine and cosine for any
other values since you already know what the formula that they are using and we have a different set of
these sine cosine waves of different amplitude and frequencies you can fight we can find unique
fingerprint for each position and that's how we are going to add position embeddings what's the final
step we take the token embeddings we take the quotient embeddings we sum them up and then these
embeddings are then passed to our transformer basically attention and attention things attention and mlp
## [131:00]
things which then process it and work on it cool let's quickly get into the code so yeah the first
sentence you can look here is dog bites man the sentence two is man bites dog to us we can understand
the difference very well but we already know the transformer cannot if we convert them to token you
look at it they're going to be exactly the same tokens just reordered some with spaces without spaces
that's why they're different but overall they're the same token now this is the formula if i go back to the
slides and yeah we know this is the positional formula this is the formula if you put them it in
## [131:30]
code this is this is what it looks like so we have arranged and yeah this is what the formula
looks like i'm not going to you know explain how you write the formula into code very easy you just
arrange it in code you different number operations for now just understand it like that and then we
are separate then we are setting two parameters here the sequence sequence length is 100 so we are
doing the 100 stuff of it and then there's 64 dimensional model nothing but the same thing
repeated this is just me making a function which is known as get position embeddings which is going to
apply the formula i've shown you guys the formula is this for sine wave and this for cosine wave
this for you know even position this for odd position let me zoom it in this is the formula
## [132:00]
for even position this is the formula for odd position you can see that 2i is even position 2i
plus 1 is odd position this is just a formula nothing to worry about you won't understand the
whole concept of it just look at it in code after the class look at the column not book try to
see how the formula is written by the number operations for now i'm just trying to you
know go over it so define that formula now we generate let's see what it looks like in so you can
see now we are doing the same thing if you look at it any if you pick any of the
column from here like this column and then we can have you know this column and then we can have
## [132:30]
uh let me select another color this column let's say this is the position one this is the position
two this is the position three these are the these colors are repeating representing different numbers
these patterns are attached to them but if you look at it position zero position two position one
position two position three you can clearly see that they are very different from each other and
they are very unique to themselves right do you get that do you can can you also see it from the code
we generated it is the same thing i showed you guys uh on the slides but can you look at it can you
basically see that oh these three boxes i put up here are basically three different positions and
they are very different from each other can you see that cool cool cool 90 of the people do get it
## [133:00]
great let me just remove these and basically the same thing if i go back to the slide once you
will understand it much more clearly clearly drawings etc yeah if i go back to the slide this means the
same thing that if i select the first set of values which is zero one zero one they are very different
from the second set of values the second set of values are very unique they're never going to repeat
again the third set of values are very unique they're never going to repeat again so on on the code as
well if we choose this first one it is very different and they're going to repeat again if
## [133:30]
we choose something from here a column from here it is going to be very different from everyone
and unique to itself cool this is how it looks like and when you know try to plot it in
when i'm at plotlib you can look at the code how we do that let me just you know
this will be much more helpful let's run it okay so we are choosing basically one two three four
five different positions position zero position one position two position ten and this is how the position of
them gets involved one time so positional embedding for different position and yeah basically the same
thing we have done i mean this is more confusing this will be deleted same thing the one thing i
have explained here that if you choose any column from here it is going to be very unique and never
## [134:00]
going to repeat again if you choose any column from here it is going to be very unique and never
going to repeat we already know that from the earlier slides as well that if we are going to
choose a set of values they're never going to repeat again since we are choosing them from a set of
periodic functions with a sine function and cosine functions and these are also with different
frequency and amplitude so they are never going to repeat again cool let's go back to the code
we already know the formula we already know how it looks like we already know intuitively that oh why
this works and why there are no learn parameters in it right now how do we add positional embeddings
we already know we simply take token embeddings we simply take positional embeddings we simply sum them
up so let's see how that is done yeah we tokenize this we get it we get the embeddings we get this first
## [134:30]
token embedding matrix we build the positional embedding matrix and that final if you see
embeddings plus PE is the positional embeddings so final embeddings are just the sum of token embeddings
plus the positional embeddings let's see what it looks like so initially if you look at it the tag the cat set this
contains three tokens the space cat and the space set these are the three tokens it contains so the
embeddings look like 3,768 why 3,768 because it has it has three tokens each token is 768 dimension
what does dimension mean that each vector represent every word represent a vector and when every word
## [135:00]
represent a token each token have a token id each token id represent a vector and that vector is 768
different decimal positions cool that's why for this set of text we have these tokens and that's the
embedding shape for it that is 3,768 the positional encoding shape is going to be the same as the embedding
shape since we are we have to add that so we have to make sure we are doing that the same thing
so we also make a positional embedding by the formula we made and make make sure that it is also of the
same size as the embedding shape then we simply sum them up we basically do a plus operation between
embeddings and the positional embeddings and we finally get these the shape of the final embeddings
also look like this what we have done is basically added the positional information to our you know
word information together they are very informative now each word contain the information about its
## [135:30]
meaning as well as the position of it so i come first in the sentence i come second in the sentence
i come third in the sentence i come fourth in the sentence this is the information the
positional embedding is added and earlier the information about uh what am i you know do cat
whatever the whole vector thing we did of king minus man plus woman everything is that all of
that is token embedding the one we learned just is just now is it a positional embedding together they
both make the final embeddings which get passed to you know the transformer module and gets worked there
this is just to show you that same word at position zero and position one have a difference between them
## [136:00]
so i created the word if you look at it this line is basically creating the
word the at zero position i mean the first position is there and this line is creating uh the word at
the fifth position so they are very different from each other and if we apply a simple formula to you
know find the difference of distance between them we can see the difference is 14. so the equidian
which is basically the difference between them the first word and the fifth word is 14 which basically
means them oh they are not the same word even though they are both the but these are very different
one comes very first in the sentence one comes on the fifth position in the sentence do we get what
positional embedding is don't worry about the formula you will have the access to the collab notebook but do we get
## [136:30]
positional embedding do we understand why did we need it how is how is it added to the broken embeddings
what information is this providing let's do a poll
91 percent people do get it cool cool cool cool cool 86 96 okay 90 91 great everyone seems to
do get it if you are just worrying about the formula don't worry we already understood that oh the first
and the fifth position are a lot different even if they are the same word and that is what
## [137:00]
positional embedding is helping it next up we have you know self-attention and then we have
what is it multi-layer perceptron and feed forward network etc but we're going to see them in the
next class since it's very late today but we already understand why do we need signways we already
understand the pipeline up till now if we just take a look at it again let me zoom it in uh
we are already done with you know making input text into tokens tokenizing these into token embeddings
basically token embeddings are what we learned in different backspace of under any of different
clusters then we learned about positional embeddings why do we need for the embeddings how do we do
positional embeddings how why why do they do not have to learn anything because sign in question
## [137:30]
functions are already learned there's nothing new to learn on them and then we simply add them
we get our final input embeddings these embeddings get passed through the transformer blog and then we
get the whole black box magic of transformers cool everything is clear the polls look 90 that's great
everyone do seem to get tokenization embeddings positional embeddings and are we ready to go to
self-attention in the next class 95 95 93 looks great looks great just before we end the class let's do a fun quick poll
you might have seen you might have heard some repetitive stuff but if you didn't understand
## [138:00]
tokenization if you didn't understand embeddings you would have not understood why do we need
even personal embeddings and why can't there be one and why do we need it in transformer it at start
that way you might have it might have looked like you know a slow class of you know recapping a lot
of things we've already done but now do you see the idea behind it that's great all the things look good
let's just do a final poll and then we call off uh how will the class launch and then yeah
cool cool cool no zero percent what is sports to average 60 says it's excellent 30 says it's very
## [138:30]
good and then we have good and some very yeah five four percent says it's average average one of the
people who thinks it's very slow i do get you guys but yeah i have to keep and i have to keep in
consideration of everyone who's you know seeing this class so we can not just go very fast and do
everything in a single group that's why we have to see it just before i go i'll just open the chat for
a bit see you guys wish our kids a happy birthday on twitter and everywhere we can cool i'll see you guys in
next week next week in the next class with transformer but yeah bye-bye good night guys see you next week
## [139:00]
yeah i'll share these slides soon
you
## [139:30]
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
you
you
you
you
you
## [140:00]
you
you
you
Thank you.
## [140:30]
Thank you.
