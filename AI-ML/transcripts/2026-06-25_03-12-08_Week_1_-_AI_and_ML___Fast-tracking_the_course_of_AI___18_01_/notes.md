# Week 1 - AI&ML Fast-tracking the course of AI

## [00:00]
before we start sounds good let us wait for yeah a minute and then we can dive into i think today's
session will be building up a lot of intuition like what is knowledge what is ai what is ml what
is deep learning and then we'll get into what the problems we faced earlier uh yeah and then moving
on to what transformer is what we did before that in languages basically how do we make machine
understand languages and all of that not really you do not need to make notes i think i'll share
the uh slides after this so you can just look at it and then gpt anything if something is not
## [00:30]
understandable sounds good we'll start in a minute
you
## [01:00]
okay so we'll get started i'll show my screen
## [01:30]
okay so we'll get started i'll show my screen
can you guys see the screen just the last heads up and then we can dive straight into it
so basically the lecture for the session today we'll be talking we'll be talking about the whole
## [02:00]
course of ai of how it started when it stopped in between there was some time and then what happened
before we discovered transformers and what was tough before it because we directly didn't end up on
coming to transformer but to say i think we have a lot of sequence model like rnns before that we
have statistical models and before that i think the most basic things were rule-based model
so before i start this i think we all should start from this very first question which is
okay i cannot yeah
## [02:30]
what does it mean to learn
i think i should open chat for this
okay this my screen is stuck guys sorry
yeah what does it mean to learn i'll open the chat and i'll look at some answers
so we can move a bit intuitively can you guys mention what does it mean to learn
i don't see any messages here
yeah basically right understanding patterns i think if we look at our lives we if we had to learn
## [03:00]
how to ride a bicycle we first have to experience it i think we might fail a couple of times
but the the final thing would be we might end up learning something so it's basically changing
ourselves based on some experiences like we try something then we change according to according
to it like how does i move how should i push the pedals and how should i control the handle and all
of the all of these things we are talking about bicycle but this can be applied into all of the
things we ever learned or we are going to learn in future this is the basic concept of learning and
from these very basic concepts we'll get onto the more i think niche topics like machine learning
## [03:30]
artificial intelligence deep learning but when you look at it and you go back to these same
questions you'll be able to understand that these are very these are very fundamental things
that we just somehow programmerize and yeah it looks good so basically yeah learning is a loop
we try something and then see what happens imagine you are learning to ride a bicycle you try riding
it first you might fall off you see oh i fell off that's the feedback so you are getting something
in back in the reaction from the action you are doing so it's like you are getting a response which
is i think you all might have done hardness in physics that for every action we have an equal
reaction this applies here too if we are doing something we are getting an answer or a response
## [04:00]
in as a feedback from it based on that feedback we adjust ourselves or our habit or anything it can be
literally anything based on the feedback we change it and if we do it for i think long enough time
we'll be able to in case of bicycle understand or learn how to ride a bicycle if we are talking about
learning machine learning if we do the same thing and apply the same learning loop over there we'll be
we'll end up learning some part of machine learning which we are focusing on and getting our you know
straight feedback from so this is the whole concept of learning you learn basically experiencing
then getting a feedback adjusting yourself and then repeat runner this is very simple i assume you guys
## [04:30]
might be able to understand it give me a thumbs up in the chat and we'll continue
sounds good
okay
yeah thanks for the poll sounds good
how do i get rid of this poll
then comes the next question what is knowledge what does it mean to know again the same thing
## [05:00]
knowledge is basically you get information of something and there's two types of knowledge
one is explicit knowledge one is implicit knowledge explicit knowledge is yeah it's something
which you learn from rules so if i say that the capital of india is delhi that's explicit knowledge
because we have a defined rule or you can say fact for it because we can say that and it is not
wrong the capital of india is delhi this is known as explicit knowledge implicit knowledge is completely
opposite like if i ask you how do you remember the face of your friend you might not have a direct
answer for it or a set of rules which you can say like okay his face shape is this his eye shape
## [05:30]
is this but you cannot be very definitive of it it is something you learn from experience or you know
something in your brain changed some patterns match and you know that you know whenever you see
your friend that okay he's my friend because some pattern match and you can recognize him correctly
so these are basically two types of knowledge explicit knowledge and implicit knowledge
based on this we'll build some concepts later now comes the i think greatest question in philosophy
in i think human mankind whatever what is intelligence intelligence i definitely there's no
i would say an exact definition for what intelligence is there's a lot of debate going on in this but
## [06:00]
it's basically an ability to you know perform good in a very wide range of activities or situations
like if i give you an example of calculator it is very good at solving arithmetic questions but do you call
it an intelligent device yeah we do not call it an intelligent device because it can just
it is just good at a very particular skill but on the in all the other skills it's not like it cannot
even perform any basic things but if we talk about us humans what's different there we can learn some
sort of arithmetic we can learn some sort of development or dsa and then we can say calculus
on all of that so we have a very wide range of you know catalog to learn from and ability to achieve
## [06:30]
or ability to ability to learn these wide range of things i would say is intelligence so this is the
whole idea of intelligence now what is ai ai is artificial intelligence we want to somehow make this
the i've already defined what intelligence is so basically we somehow want to transform this in a way
that computers can understand or you know can be intelligent so they can also be good at a wide range
of tasks and not just particular stuff which we yeah which rules can be defined for but very general
stuff like make making good jokes understanding sarcasm answering your basic questions it can be
any questions like you can chat about literally anything now with the activity so that was the idea
## [07:00]
of artificial intelligence like how do we make that happen now let's get to the goal the goal
the ultimate goal is artificial intelligence and in there comes machine learning and in there comes
deep learning so these are the subsets of ai basically what ai is i've already talked about
it making machines intelligent to do something like humans it can be recognizing faces playing chess
driving a car understanding the language but you can see it's a very wide range of catalog and not
just a particular thing so as we already talked about what was the first thing or what is the first
thing that would come to mind of you can say people living in 1950s 1960s if they want to make machines
## [07:30]
intelligent i think the first thing that can happen is you know uh writing rules for stuff as we define
explicit knowledge like the capital of india is delhi so we can write these set of different rules like
if an email can contain some specific keywords you can list it as spam or important if the temperature
is above a certain degree of celsius of ironite you can consider that as a fever or hot or cold
if a chess piece moves a square and how does a rook moves how does a house moves and all of that
we call these rule-based systems so this was the first attempt in making artificial intelligence or making
machines learn do we get that let me go to chats
great yeah i think we understand what the first thing we did in ai so that was the literally the
## [08:00]
first thing any human can think or you can you can literally ask anyone like how do you make machine
intelligent we'll say like let's write 100 rules for something and if that if that system follows that
rule we can literally call it intelligent in the field for which we have made the rules of so it
kind of gives a sense of making something intelligent but is it really or is it really
## [08:30]
intelligence like does our machine really understand what this specific keywords are and why i do these
and why do these specific keywords make an email spam or make an email email important no right
so this was not the ultimate goal or this was not the oracle of ai so yeah research continued a lot
of stuff happened so we've already discussed the rules and what are the problem with it like if i ask it
to understand a sarcasm or understand a joke it cannot because we have simply listed rules for
what is good what is bad what is spam and what not so it would not be able to understand any
contextual meaning of the sentence or anything right it would not be able to recognize face
because let's say you build a face recognition system based on rules the max you can do is that
## [09:00]
the length of the eyeball is this heavy aspects the hair the shape of the hair and all of that but
in subkibad b we cannot literally make a system just based on rules which we
which will be able to you know recognize the face that is completely out of yeah it is completely
impossible situation in this case moving to attempt two so what if let's not make rules let's start with
data this is the part where machine learning as an idea first emerged what if we give machines or
computers a lot of data it can let's say by the data or email data and let it you know do statistical
## [09:30]
based learning which means that the more the word appears it sees what it what it is followed by or
what it follows and based on that it gets it tries to get a sense of what's really happening and what
should i do in this situation so we show these machines you know thousands or a hundred thousand
of examples in a certain field or different fields and what we expect them to do is that
from this data without us explicitly programming anything so this is the field like we are
already into machine learning basically what machine learning is we do not want to code or write
stuff or write rules explicitly but we want the machines to internally write rules for itself
## [10:00]
based on the data this was this is the whole idea of machine learning so let's say yeah we'll get
to this later but you get the idea of machine learning right we have a lot of data
we have to do a certain things let's say the way the data contains that 100 degree celsius hot weather
so whenever the machine sees that oh the temperature is above a certain threshold that means it's going
to be a hot weather today and all of that if it is an email classifier if we see like free money
based on them it is followed by some weird link then it's definitely a spam or if it sees a meeting
link with time and you know attendees name it would consider that as an important thing because based
on statistics we know that these things fall under these categories these things fall under these
categories so we kind of make a bucket and then there the ai puts the input based on the data we have
## [10:30]
trained it on this was the idea which machine learning started on and it is yeah it would
I think the definition of machine learning still today is making machines understand something
without explicitly writing rules or typing code for it cool so how does machine learn we have
gone I think a bit into it we show machine example machine takes a random guess at start
we tell it if it's wrong if it's right it takes the feedback adjusts itself and repeat this process
millions of times by the end we have something which is not as intelligent but it has some sort of
you know intelligence in it you can call it intelligence you cannot but it has some sort of
## [11:00]
understanding of some words which are followed by something or not so it would
based on this I think at that time this was a great achievement so statistical models I think
yeah they were all the craze I think google were relying on them for a decade so yeah this idea
really popped up and was used in an industry a lot cool so yeah if we look at the whole you know
diagram of what ai is ai is the ultimate goal which is to make machines intelligent under which
falls machine learning which is to learn from data and not write the rules and not do any of the
stuff as less as I think human involvement so yeah not just based on data let's make machine learn
## [11:30]
what is deep learning deep learning is a subset of machine learning which deals with neural networks
you might have heard this term a lot that all the new models are based on something called neural
network or transformer these are the I would say the smallest unit of these big systems so that is
basically an neuron it is designed to mimic our human brain where we have neurons which get fired up
when we you know listen in action or see an action based on that this field the deep learning
field is the same thing learning with data but in here we explicitly rely on neural networks
is this clear? I'll open the chat
chat is open guys
## [12:00]
good good great let's continue
so we'll see what some of these early success was which I just mentioned that google started to use
statistical models a lot in their systems and a lot of other enterprise based solutions so early ML was
looking good we came we all came from you know nasty rules and came up to something which
we can learn from data and I think the idea back then was that field by field we can apply this
## [12:30]
formula everywhere and at the end we'll have you know a unified machine which is good in weather
prediction email classification or you know destination planning or all of that so what worked was spam
filter got better recommendation system like netflix amazon google search became better image
recognition became better since we can you know look at some features of an image like
distance between the eyes the face the mustache if it's a cat and based on that we can
easily classify something not with great accuracy but better than what we have before and we are
talking you know not the 2000s but before that so this was still a popping field and people got
all excited for it that this one day would solve you know all the agonies of human and we'll end
## [13:00]
up with something better something more practical a machine likes ourselves so we that we do not have
to do the ugly work and we can just sit and relax and you know make the machine better but you can
still see that this had some bottleneck it cannot have a conversation with us since it's relying on
rules not rules it's relying on statistical data it cannot form its own sentences or you know
articulate something for us so that was not happening it cannot understand if I'm writing
something because it is basically just saying you know if I give it a whole paragraph it would just
see some keywords and based on them if it had seen them on their training data if they were you know
good in statistics and they were ranking high ranking keywords they would understand that other than
## [13:30]
that the whole paragraph would be left unattended and also it couldn't recognize most of the object for
which we did not have enough data for because I think we are talking about early 60s or 70s
70s internet was just popping off there was not a lot of data on the internet so we had some issues with
data again these machines still they are so dumb they needed a lot of compute compute was not available back then
we had some bottlenecks the field was you know like let you would after a bit of time but people were
really hopeful they were raising a lot and betting on something which was not happening at that time
but if we suit if we see today a lot of stuff has changed so we'll see what happened
## [14:00]
why early ml was limited I've only talked that there was not enough data not enough compute
for deep training computer needs you know a lot of memory requirements a lot of neurons to work on
a lot of multiplication they do in their in a yeah in a mind you can say so we did not have that back
then there was no gpus back then we were training just on cpus which are not that fast or you know
uh efficient for this kind of mathematics and the data was also a problem since internet just started
up we did not have these you know big archives or stuff so we were lacking a lot of things the field
was not making a lot of sense since data was the only thing we still rely on but back then it was
## [14:30]
almost zero so what happened I think people lost all their hops in machine learning and AI winter's
right AI winter's basically that when the hop completely lied in 70s the first collapse happened
a lot of funding was pulled off from these different startup of companies which were trying to you
know make these statistical model better since there was no data not enough money for compute
and not I think not good computer was available at that time the first collapse happened people pulled
out their money there was a lot of buzz going around that it is a dying field it did not it would
not last long and everything was shut off it was like almost dead other than that some part of
it was still working which again busted because experts were backing off from it the research
## [15:00]
was not getting anywhere so everyone was like okay this is not working this is not the right field
to put our time on and we should find something else which can you know solve different stuff
for humans the field became a joke so everyone was like yeah leave it it doesn't matter
but if you look at today's scenario or after 2012 or 2010 what happened is the internet has blown off
we have a lot of gifs videos images on the internet so you can see and with that a lot of text
information on the inside so you can see one of the major problem got solved the data which we did
not have back then is now available for free on the internet gpus came up nvidia you can say the
market leader was popping off building these large gpus for us or for researchers or for labs or for
## [15:30]
companies which can power these very minimal mathematical multiplications but at a very fast speed
researchers finally cracked deep learning it started off with cnn's neural networks working for images and all of that
so these three things happened and are still happening which was the reason that the field is currently
booming a lot there's a lot of data in the market which if at the current time if we talk about we
can argue about it that the data is almost over or not but yeah it's still an ongoing debate on that
topic but you can see from earlier 70s 80s a lot of problem is solved we have the data we have the
compute and we have the algorithms which can make machines intelligent so we bet on it and see what
## [16:00]
happen from now i think we'll focus on language as it was the first thing intelligence actually emma's done
yeah after the transformer we can say it was able to understand us contextually and before transformer
also we had some successes which were not you know as big as transformer but still led us to transformer
so before i dive into that i'll just see chat for a bit and yeah let me know if it's all good and we can continue
use polls i don't know how to use polls yeah here they are thanks
## [16:30]
yeah i heard that images i would like to learn about images what happened is yeah that's good most
90 percent of people understand here so yeah i'll talk about languages for a bit uh images for a bit
sorry yeah i will talk about images for a bit so what happened before language or you can say
transformer we had something named as cnn which are convolutional neural networks which we'll talk
about later in the session or later in later lectures what it basically was that it was an
architecture based on convolution it is a mathematical func mathematical function which basically
## [17:00]
helped us convolute a matrix and it was able to understand images so what happened was
image field boomed jan like one was the first one to design the cnn's and the first thing they were
able to solve was captures we can easily pass an image of capture and get the desired text out of
it images were working but again there was no context of him like if i pass an image to the
model or the cnn's i would not be able to get a description of it because the image did not have
any description or any context for it it was just a classification and that's why that was not real
intelligence what it really was that we gave it millions of images and 10 classes like man woman
dog cat and ask them ask the model that your goal is to classify these 1 million images into these 10 buckets
## [17:30]
and when the model was completely trained we can we can use it we can pass it an image and if that image
was in these 10 buckets the model will be able to classify otherwise not it would fail so it basically
depended how much data you have how much distinct data you have so the more the distinct data the
more the classes you can make and the more classification you can do so it was not really
understanding but or intelligence but it really gave us some hope that yeah there's some architecture
which uh which you can try out and still not still research about but cnn's quickly i won't say quickly
died off there was an image net data set which was i would say in 2012 one of the biggest thing that
## [18:00]
happened from stanford andrey karpathy if you heard was the contributor of it so it has 1 million images
from all of the internet with i would say 30 40 class class i don't know the exact number but a
million images with 30 40 different classes so it was able the challenge was to classify and make the
best classifier out of it so so the stuff that happened was yeah some side story is that people
from the university of uh toronto i would say uh ilia satsuki were alex krizevski made alex net which was
basically cnn's but what they had was uh access to a lot of compute with that compute what they did
nvidia basically sponsored them for this and they scored at the top of this challenge and that started
## [18:30]
the whole boom of this industry and people were really looking and were hoping that something is
back and the yeah people started to research more on languages and images to see if we can fit the
same mathematical formula of convolution into languages or we can make it you know much more
reliable and can we somehow pass context to it and all of that stuff happened so if you might all have
heard about the paper attention is all you need that basically gives us transformer but that is not the whole thing
it is the paper only you know gives us the architecture of transformer but the main part
of that whole architecture is something we call attention the the core idea of attention was given
## [19:00]
an ear back into a different paper from badno and it's and it's called as badno attention and from
there the guys from google picked the same idea and put it up in transformer to basically make the
context understanding better we'll get into it but yeah this was some side part if you want to talk
about languages images sorry so we'll move to languages and we'll see why it is very hard or why it was
very hard to you know end up becoming or end up making something which is so good in languages
why is language hard for computer if i ask you the question i think you let me start with an example
yeah i saw i saw the man with the telescope so we can easily understand this sentence because yeah
we are humans machines are not they do not see words as we see they just see them as some random
## [19:30]
numbers in their memories so it's really hard for the machine to understand what the sentence is saying
who had the telescope me or the man it doesn't understand you know the basic difference or the
basic context of what's happening in the sentence computers need precision yeah like computers are messy
ambiguous and works with a lot of data we cannot have a single system work for it so this was we can see
we can simply just look at any sentence in the world and see that okay i realize why it's so hard for a
computer to understand language oh yeah one fun thing you might you guys might have seen the topic of
today's zoom webinar is fast checking the ai course for which some people got you know diverged
and was like okay why are we doing fast checking the ai course are we completing the ai course in one
## [20:00]
go or anything else but what i actually asked you know the person to create the webinar i asked them
to name it as the name the title is fast checking the course of ai which would basically mean that
yeah we're going through the how ai evolved over time but they just you know replaced ai and put it in front
and that changed the sentence completely it made the context so different that we were so confused
so depend like you can see simply see that if us humans can get so much confused it's just a single
word moving you know before two words what about machines they do not even understand what words are
do we understand that i'll open the chats
## [20:30]
wait
i'll learn to how to open a poll next time sorry great
okay so we are now working with languages because we understand how how hard they are to work for
computers the field is known as nlp which stands for natural language processing like if you guys want
to look up later after this lecture and understand more about nlp or languages or how intelligence work
in languages you can simply look at nlp which basically starts from very history of how computers were
## [21:00]
how languages was you know first seen statistical models and all of that ngrams models but the field is known as nlp
basically basically nlp is natural language processing we'll go i will we'll go thoroughly
through four different aspects of it like how it ended up on transformer but to start with i think
we can what if we just put up every word in the dictionary and you know make something for it so
the models understand that apple is around fruit that grows on a tree and is red or green and has a
crunchy or a crispy flesh but the problem with this thing is you can see the two examples here apple is
a trillion dollar company apple is a fruit apple is a female record label everything changes with the context now
## [21:30]
these now this apple is a trillion dollar company and this apple is not the same as the definition
it's completely different so can you fit it in here and can you see why it was hard to work with
language because it completely changes with the context apple is a famous record label again it is
the name of a label not a fruit and in here the model only knows about fruit so the dictionary approach
fails we can simply see that next we talk about statistical pattern which worked for the very long time
if new i would say if a temperature is about x degrees celsius then it's hot or it or it's you know
not hot it can basically understand this from a lot of data if it if we pass it you know a lot of random
## [22:00]
text from the internet it would see that if new if york is followed if new is followed by york and that makes
of new york it would end up learning that it is a name of a city which ends up happening or coming up a lot
sorry yeah so it and it will end up understanding that okay these words come up come so often and
most of the time they're referring to some kind of an event happening there or some kind of elections
happening there are some constituency changes and all of that and it would basically get on
a conclusion that this is a city and this would happen after a lot of examples a lot of that
## [22:30]
learning loop but this is based on just statistics not anything google translate uses a lot we can
easily translate stuff based on statistics because most of the stuff directly matches to different
language based on the statistics because the more the word appear in a language the more the word
appear in the b language and based on that we can compare any of these two different languages and
put them you know just based on the statistical mapping change the order of the words and change
the language of the sentence cool so what happened was we understand that words are very hard for
machines to understand they literally do not know that there's something in the world known as word
because they are just working with different pointers different very low precision numbers sorry high
## [23:00]
precision numbers so it just the words literally make no sense for them so what if we can somehow
transform these words or different you know tokens i would say into some kind of number this was the first
breakthrough i would say the word to that paper was the first thing to bring this to a wide audience
that we can transform words to different type of vectors vectors are basically just a list of
different numbers so you can see that in the square bracket we have different random numbers
which are 0.92 minus 0.14 0.005 etc so what if we can transform all the different words into something
## [23:30]
like this and in this case what we are doing differently is that this apple would mean completely different
for the fruit and would mean completely different for a company or a label just based on these numbers and how
can we do that again training on a lot of data but how do we do that but yeah so how do we change these
words into such numbers or a list of numbers basically these are known as vectors and again we'll see
that apple we do not just directly work with words but with tokens tokens you can for now understand
then as full words but if we go into like big models they are a lot different they can just be a single
letter or you know just two letters and all of that they are based on different type of like open air
## [24:00]
different open air have these tokens differently entropy have them differently different companies follows
different architecture or learning algorithm and based on that they have different vocabulary and
based on that they have different tokens but our goal today is to understand that how do we transform
these words to numbers yeah word embeddings basically transforming any words to its vector form is
known as converting them to an embedding so in here i mentioned that the word apple is 0.9 minus 0.1 0.05
what does it really mean to actually transform a word into something what it means is that these words
## [24:30]
are these numbers are different points in a very large space so understand that we have this 2d space
like palm of like this and the word apple if it's 0.9 let's say somewhere here then that means
it's very high on this axis which means that let's say this name of this axis is red or color red
so we know that apple has red color it would be it would end up being very high on this axis right
if we talk about shape and let's say this is the square shape we know that yeah apple is definitely not square so
it will be it would end up having a very low score what this means what this means is we i've just
## [25:00]
talked in like 2d dimension right so this is in 100 000 like 64 000 or 128 000 different dimensions
and it can mean a lot of different stuff but just to understand you can just look at it that if the
color is red it is very high for an apple if the shape is square it is very low for an apple and based
on this these different numbers represent different meanings in different dimensions this is the easiest
things you can guys like each number represent a specific dimension and each dimensions represent a specific
meaning and these meaning change as the sentence continues to grow up cool you get that i'll see if i
yeah yeah again i'll open the chat
## [25:30]
yeah it's hard for you guys to come and chat again but let me see let me just look at how to open a poll
okay okay yeah so again i'll go what means what it means to you know change the word to
## [26:00]
and vector let's you know go to xcalibraw and i'll show you i think this would be a lot better let me move
this here okay so let's say the word apple we have to transform this into a list of random you can say
0.9 if the color is red minus 0.01 if the shape is square and a lot of different dimensions let's just
talk about two over here so what this means is let's say we have this and this okay this basically means
## [26:30]
how red it is and this basically means how square it is right so for an apple if i ask you like where
would it stand on this red axis it would stand somewhere right here right because an apple can be
red or is that most of the time can be green also but let's just talk about an apple being red and if
i talk about different dimension which is basically representing the square shape what do you think
will happen there it would basically you know be very low this is 0.1 would somewhere here so this
would this basically tells us that yeah the square shape does not align with apple that well but
the color red aligns so well with the apple this is this was a very big breakthrough because now for
every word in you know based on the sentence we can do different stuff let's say if it's a cat we can
## [27:00]
we can have the same axis with an animal okay let me how do i yeah if it is a cat and if we have this
axis of animals and in there if we see if it's a cat or not that's again the score will be very high
else the score will be very low if the image or the word is dog so we understand that okay so same
thing is happening here for the word apple 0.9 means red so it is red we know that the color of apple is
red shape is square that is not happening apple is not square and that's how we can transform any word
into a word embedding so like now what we have is instead of us passing just a word which is non-existent
## [27:30]
to a machine or a computer we have something in form of number and those numbers have meaning
so like these numbers are not completely useless but they actually define what that word is composed
of and now this list of words which we call a vector can be passed down to a machine so we have
like a mapping between words and vectors and these vectors can now be passed down to a computer so
computers work really well with these different numbers cool yeah if we see here we have three
different words king queen and apple just to give you more you know clarity on these converting a word to a
number so if let's say the dimension we are talking about is royalty we know king is a royalty queen is a royalty the scores for
## [28:00]
them are 0.98 0.97 which are like almost 100 percent and the gender for if we see if and here if the
dimension is male gender we know that a king is yeah the king is male queen is female so the score is
very low for the queen addability like is it something we can eat can we eat king no the score is definitely
going to be low can we eat queen no the score definitely going to be low if we talk about apple in the
same way is it a royalty no is it does it have a gender no it is is it edible yes so based on this you
can easily understand that any word can be transformed to a list of vectors a list of numbers and these
numbers have different meanings in these very big dimension spaces we are just talking about two
## [28:30]
dimensions or three dimensions but in general in you know practice these are thousands of different
dimensions this is how we define a meaning or attach a meaning to the word using different numbers in
different dimensions i hope that is clear can we do a poll
yeah the scores much better now great let's move ahead so we see that these words makes a lot of
sense we can easily convert them to numbers now comes the fun part what can we do with this
## [29:00]
words being transformed to numbers like what happens now we got the meaning of the word but what can i
do right so if we see that king and queen are placed very assume this is a very big dimension
space or you know n dimensional space with difference of meaning each dimension is containing but we are
looking at a very simplified diagram of it or a simplified graph view of it if we look at here you can see
king and queen are placed very close to each other man and woman are placed close to each other and
apple and orange are placed close to each other but very apart from king and queen but on the other
hand if you see king and queen are placed very near to the man and woman what this tells us is that
## [29:30]
similar words are close together and if you can somehow see that the relations are also close
together that king is a man and it's if you just move down in this dimension right if you just move
down let me yeah if you just move down in this dimension it would end up it would end up telling us
that okay this king is a man and again if you move it down in this direction it would end up
end up us end up telling us that okay queen is a woman so we can say that based on this the lower
dimension or this arrow is a dimension of gender and based on this we can for any word if we go
down in this dimension we can determine its you know gender cool okay yeah let me clear these annotations
## [30:00]
okay visualizing words again we have put them close to each other if you see apple and orange are close
together car and bicycle are close together cat and dog are close together because they are similar words cat and
dog are animal car and bicycle are vehicle apple and orange are fruits but if you see at the top here
we have apple which is in cooperation you can say like right the apple cooperation from which we have
macbooks iphone etc this place differently from everyone else because it does not yeah it is not
closely related to any of these even even though it is the same apple you can see that this means
completely different thing because this is the apple which really which is you know relevant to
## [30:30]
cooperation so this is how we can define different words different meanings and then these words can be
transformed to different vectors these vectors have a lot of numbers in them and each number defines different meaning in different direction
it can be gender it can be color it can be shape it can be size it can be literally anything there
are like hundred thousands or millions of the dimension and we cannot really think about what
kind of different meaning it is composed of but we can simplify and understand that okay this is how
this stuff is happening in two dimensions or three dimensions cool okay we'll i already have
talked about this the magic of embeddings like we did we just saw that if we move down in a particular
## [31:00]
direction we were ending up on learning about the gender of that particular but the same is happening here
let's say i know that i know the vector for king i know the vector for woman i know the vector for man and i
know the vector for queen so what we are doing here is known as word math we have some word attached we
have some vectors or numbers attached to these different words what they are really doing is
that this king is something you know it can have a b c vector like it can have a vector which contains
a b c same for man same for woman and same for queen if you see what is happening here is king minus man
if you think about what's happening here they're minusing or they're subtracting the gender and
removing the gender man and what they're doing is adding the gender woman so what happens if you remove
## [31:30]
if you remove the gender king from if you remove the gender man from a king and add woman to it
you can see we end up having queen and that is very fundamental or you know easy thing to understand
same goes here if we have paris and if we remove france from it and add it to it what's happening
here we are we are we are removing the capital and adding a different stuff to it and it would end
up giving us the capital of that stuff we have added if we are walking and remove walk from it and add
swim but then we end up having swimming this is word math and it literally opened a lot of doors in the
field of ai or in the field of machine learning because with this simple calculations we can
understand different meanings for the words which we have not even trained on and just based on this
## [32:00]
very high dimensional you know matrices or graphs etc we can easily end up learning a completely new
different dimension which was not even in the training set and it would end up teaching us a
lot more than what we have trained on cool again we are still you know having this one single problem
if you look at these two sentences i went to the bank to deposit the cash and i sat on the bank of
the river the word is same here each word has you know a single vector attached to it but these vectors
are not talking to each other or these different vectors like set vector on vector the vector not
know about each other or if they are used you know together or if they are not together they don't
## [32:30]
they do not know about them they just know that okay i am went i am bank and this is what bank
means and yeah just that i would not be able to understand that in these two cases man is completely
different thing so we can see that we have solved a lot of problems we can understand we can teach
machines at least what the word is or what a single alphabet is or what it compromised off and somehow we
have given it some sense of understanding that okay we are making some progress but okay in sentences
this still does not work it's good to classify different words good to classify different genders or anything like
that but when it comes to you know talking conversation or sentences it is not working that well
## [33:00]
because it does not know what word it came before what it came after even if it knows even if it knows
that let's say it would not you know completely understand that okay what if i come before a river
let's say bank is coming before a river okay i'm coming but then bank if it's you know just because
bank is just a single meaning a single vector and river is just another single vector it doesn't make
sense for them to correlate without us doing anything right makes complete sense so idea is to process the whole
sequence if i have the whole sentence i would process i hi my name is vishabh and all of these would be
processed in the sequence this was the first idea our research these are starting on it the model or
## [33:30]
the area of this research is known as sequence models it it has different kind of stuff like rnns lstms grus
and then we can also list down transformer as a sequence model which is the most advanced stuff that has
happened yet there are other you know divergent fields like mambas and etc but those are not really you
know scale well or had a good effect on the overall enterprises or general public so we are basically yeah rnns lstms and these
the will enter transformer i would i would say with some of the intuition from sequence model but before
we start let's just do another pool to see if we are if everyone's catching up with it
## [34:00]
okay let's go back a few slides and start that
okay so i assume we easily understand that from the last poll that okay close words are related closely
and different words are not very close to each other but somehow the meaning is contained and if we move
down or if we move you know in a certain direction or a certain way we end up on a different words and
that dimension is basically a meaning which you are moving towards so like again let me
annotate so let's say i have this king and if i move down from here i'm ending up on man what this what
## [34:30]
does this tell me that king is somehow related to men and we know that this relation we can name it as
gender right because man is a gender and we know king is a man so this dimension we can refer to as gender
again we cannot you know based on the single point we cannot explicitly say that but again we can see that
queen if we move down in that same dimension with the same amount of data or the same amount of length
right we are ending up on women what does that tell us that these words without explicitly trained on
something just trained on data retain knowledge that tells them okay close words stay close related you
know word relationship relationship stays close but different words like car and bicycle are not
## [35:00]
anyhow not related to king and queen they can be in you know very long dimension as the vehicle or stuff
like that but right now they are not so this dimension tells us about gender we can do similar
things for like cat and dog and you know different stuff and different kind of mathematics for it so
this tells us something like that again if i show you right let me clear these drawings first
yeah again if i show you these examples let's let's look at them again king minus man what am i
doing here if i remove king if i remove man from king what is removing here we are removing the gender
right and if i add woman to it what are we adding to it we are adding gender right so we remove the gender
## [35:30]
male and add the gender female to king what is king king is a royalty right king and queen are royalties if i had
if i removed man uh removed male and added female to this king royalty what does it end up it ends up
on queen that's very intuitive right we're just doing basic addition and subtraction again for capital
and cities capital and countries from paris i'm removing france and adding italy so what is happening
here we're removing capitals and adding different country what would happen here is basically it's
like india minus delhi plus bangladesh what would that end up on it would end up on dhaka right because
that's the capital of bangladesh and these words with the meaning of you know these different dimensions
## [36:00]
we've talked about somehow compose the meaning of these capital cities or countries and when they're
subtracting from each other they move in you know complete different direction so like this is king
if i minus man from it it would remove this vertical uh axis we saw that which was gender right and
it would remove it would remove that and then we are adding women to it it would add the female gender
to it so what what is basically happening is we are removing male and adding female and in what we are
adding it is basically king king is a royalty and we know the female of king is queen so that's how we do
the word math i think this should now be uh understandable can we do the poll again
## [36:30]
great yeah cool i think i learned how to do poll yeah i see them now cool i'll do the polls
also now okay so now we know that we can understand a single word completely or understand the meaning
of a single word completely and do some basic arithmetic operations like addition subtraction to
it but what we cannot still do is like we cannot understand the complete sentence or the former
complete sentence and stuff like that so what is the basic thing we can do here what if we process
## [37:00]
each word uh each what if we process the sentence word by word since we know the meaning of each word
and somehow make you know a system which keeps the memory from these previous words and adds them to these
these upcoming words so now if we look at this thing like i went to the bank how we are processing
is the first word comes in i we know there's a vector for uh we know there's a vector for i
and that that fires up then comes the word went the word went also the vector and that fires up
but previously the i vector would now somehow be in the event vector we compromise of it we can
basically simply add it for now then comes the word two we add the vector for two into the previous
## [37:30]
two words and then we have these we have this new vector which is compromised of these all
all three different words and then comes the next word then comes the next word and based on this
if you see if we now come back to the same question can you see that have you sold something i went to
the bank to deposit the cash what's really happening here is as the as every word is getting added the
meaning of it and or you can say the meaning which we derive from the different numbers we learned
about is being added so what ends up happening is we somehow end up on a completely different vectors
in both these cases and we solve a problem because what the problem here was that what in
both banks we had one vector but now we got two vectors finally in sequence models
## [38:00]
the single single words process these both are completely different so now we will not have the
same you know problem which we had here as bank being referred to the same bank which is you know
the place we put money in but it's referred to as completely different things in both these sentences
can we do we understand that let me open up a poll now i know how to do it
all right now we launch poll yeah
let's see that again i see it's 80 let's get that better
## [38:30]
we understand what a word is like the meaning of how we are making a simple word into different
numbers into different numbers let's say which is a vector so what we can do is if you see this
sentence and what would happen here is when the word bank appears in both these sentence it would have
the same meaning right because it has a single vector which means the place we put money in but in if
you look at both these sentence in first the bank means that okay that's great but in the second the
bank means the side of the river and that's completely different thing so how can we solve this what
if the this specific bank the word is what if the specific bank so it would basically understand that
## [39:00]
deposit money or withdraw money from and if we work about this is not the bank which i understand this is
the side of the river this would happen right and how can we do that basically what if we
what by word sequence go process that's sequence models in this case i can process
your event process to process your data process your bank process your abd on the same thing okay look
be same right now change happen when the word like deposit comes deposit card keya cash card keya or
this may be added to the final in the owner of the vector mila abd to be a little bit about
## [39:30]
about the bank bank and it might get confused but the cash to bat a high-paste of the bank
of the bank of the bank of the bank that the vector would mean completely different from what it
is meaning in the above sentence right this is how we the origin of sequence models came in and we call them
recurrent neural networks so basically there's a concept of recurrent here because we are moving
in the sequence have in the architecture we'll see that what's recurrent meaning here but this
basically is an architecture which is based on neural networks we know that neural networks are the field
which deals with deep learning so now we are yeah learning deep learning learning about deep learning
so these rnns what they do is basically word by word process something and from each word they maintain
## [40:00]
some memory so for this one i talked about this sentence right for each of these words they would make a
memory of the previous words or the previous sequence what has happened till now so if you see
till here both of them would be quite similar but as soon as the words like
it would be completely different and it would be completely different so this
is how the context you know the upcoming words in the sentence changes the meaning of our
word completely now do we understand it relaunch poll cool
## [40:30]
great it's 95
oh guys it's dark
yeah cool we understand what sequence models are we have passed one step you guys know what deep
learning is that's great great learning for today but you can easily see that sentence
when you have a lot of sentences you have a lot of sentences you have a lot of things you have
## [41:00]
and it blows your whole architecture blows your whole model so in this sentence the cat the cat which
was sitting on the mat that i bought from the store near the old church on the corner was happy
the problem is forgetting the meaning would completely disrupt by the time it and it ends up coming on
walls and this happens in all the big sentences for small sentences arenas worked really good or for
small cases but if we talk about you know very large chunks of data the thing we like we can simply pass
## [41:30]
you know a thousand lines or two thousand lines stuff into chat and you would still understand something
or most of it completely but the same was not true for our minutes because it's not the transformers
transformers other than the cat was sitting from cat mat store etc so you should remember
and the first word which came that was the subject but at the end of the sentence it is now looking
back looking back uh looking back at the history which is completely messed up so it doesn't really
understand what's happening in the sentence and that that's end up yeah not giving you the best answer
## [42:00]
do we understand the problem let me pull i would i think this is pretty clear
great great great going 90 percent i would take that as a yes but again
but again the cat which was sitting on the mat i bought
and the information loss becomes so big at the end you can see we are moving in a very linear fashion like we this is
we're moving like this and by the time we are here we do not know what the what happened
## [42:30]
you know at the start of the sentence so this was the problem and this is the problem is basically
forgetting it would forget a lot of stuff it would forget what the subject is what the verb is what
we're talking about okay so that's what we're talking about okay so that's what we're talking about so we're
going to have a happy to be happy to be happy to be true to be true to be true to be true to be true to be
## [43:00]
true to be true to be true to be true to be true to be true to be true to be true to be true to be
true to be true to be true to be true to be true to be true to be true to be true to be true to be true
a lot of stuff was happening like something r and ns ke wad lsdm sire unhoh ne kya kiya ki ek
alag se gate laga diya ki the cat vet jiasse which pa ya which ko important shabd nih hai
important word ni e sentence mein to model ke paas option tha ki kya mujhe yad rakhna
## [43:30]
kya mujhe yad nih rakhna to iasai har word pe us a gate laga diya ki ya toh
may yad rakhun ga ya toh may yad nahi rakhun ga that was the thing we did with lsdms lsdm are long
short long short term memory models which came after rnns and the only thing which they improved on
was adding a gate that like on each word it would have an you know choice to either remember it
or add it to its memory or not so it is in this case
the rnns failed at the sentence if we you know bring a 10 times longer sentence the same would
## [44:00]
happen with lsdms because at the end what they are doing is they are making understand it
uh uh do we understand these four things
## [44:30]
that we have a lot of data by 2017 or 2015 and a lot of powerful gpu's so are we clear on these four
let me reopen the poll
cool
## [45:00]
yeah 90 that's great very nice
okay let's move ahead
the idea of transformer it's very interesting let's see what what do you think can like
do you think that's a good thing because we use as less as memory we can and we got the best outcome out of it
## [45:30]
right this would be whole but we have to solve the problem the sequence models now right so what was
happening in sequential model or rnns or lstms i would say that we move to clean your fashion
## [46:00]
so yeah you can look at it the same thing is mentioned in this slide these models were sequential
it's a word process
but do we do that that as a human
we basically just skim through our eyes and we just retain the best knowledge we can
## [46:30]
like character's name if it's a villain or if it's a hero and if they are committing a crime or saving
something we just skim through the first page or second page of the book and understand most of it
which models cannot because these models i'm talking about sequence earlier sequence model
so we can process independently and then i'm getting the best output and then i'm getting the best output
## [47:00]
so this is what the whole idea of transformer is the first thing is we make the architecture parallel
the first thing is we make the architecture parallel
and the thing about which i'm talking about
which the model the model attends to relevant words no matter how far apart they are right
## [47:30]
like if we go back to the last slide
in here
if i'm going to go back to the last slide
if i'm going to go back to the last slide
in here if i'm going to go back to the last slide
in here if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
if i'm going to go back to the last slide
## [48:00]
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
## [48:30]
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
## [49:00]
and then we'll go back to the last slide
and then we'll go back to the last slide
so we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
and then we'll go back to the last slide
so now what we need to do is
the idea of transformer is that
we have to make this thing fast
okay, what is currently happening?
we are moving word by word
## [49:30]
and we cannot move to the word ahead of a word
before we process the previous word, right?
okay, we need the information from the previous word
first thing, we cannot do this with R&N CLS names
or sequence models
because they are linear model
they flow in a certain fashion
and we cannot change that fashion
or the flow of the, you know, gradient, etc.
but we need to change that
because if we move like this
reading a book would take, you know, months
or a lot of hours
but what if we can process each word individually?
I can at the same time understand what da is, cat is
which is, sitting is, vows is happy
for each of these words
at the same time I can understand what is happening
and the second thing we need to do is
## [50:00]
we need to make all these things
which we now are processing parallelly
correlate with each other
in this sentence, let's say
all of these words would pass from the block A
which would basically understand the meanings
or process all of them in a single
or continuously or, you know, exat
but now the next thing I need to add
is the information or the memory
was happy should relate with cat
this is the ultimate question I wanted to answer, right?
this is where the idea of attention comes in
attention is something
attention wants
like attention enables the model
to only focus on the most relevant word
like the most relevant word
in the previous sentence
what was that?
## [50:30]
it was the cat
who was happy?
as soon as the word happy
the model listens to word happy
what would it go to?
what would the most active thing you can do?
like our brain would do?
it would go on the cat, right?
all the other information of the sentence is worthless
we come in here, right?
my question is just valid for that single word
now do we get that?
great, yeah, I think that's better
90%
just to recap sequence model
we were going word by word
it would definitely be slow
## [51:00]
first of that we solve that
let's now process each word individually
in that same time I can now process all of the words simultaneously
we solve first thing speed
second thing what we have to solve is
we have to select most relevant stuff
like the ultimate or the
we have to make it just like our brain
if I am as a human I'm reading that sentence
and someone asked me who was happy
my word without any thought would say the cat was happy, right?
we want that same relevance from our model
that's what attention do
attention gives me that most relevant word
my question would relate to
and this is what was added to transformer
these two things alone
made that a breakthrough
## [51:30]
what happened was
now we can do stuff so fast
we can read so much of information
we already had a lot of data
we can train on a lot of data
and with that the addition of attention
now we do not care about memory
it can be as long as it want
we have some you know implications of it
that models forget even like chat repeat and all
but they are thousand or a million times better than rnn celestiums
we'll talk about those implications a lot later
but current for now let's understand they are
they have infinite memory, right?
because they are only attending
or giving me the most relevant words
for every question I ask
cool this is the secret attention
## [52:00]
we'll see it more in depth
when we cover it later
in the whole transformer architecture
and we will code it out too
so you guys can get a lot of information
but in today's class that agendize
you understand what happened before
what is happening now
what transformer is
what it evolved
so if I ask you the question
what transformer I did
two things, right?
it made it fast
it made it attend to most relevant stuff
these are the two things I've done
fast how
each step I'm just simultaneously understanding
all the different words that are coming in a sentence
and with that I have something named attention
that is allowing me to you know
understand the most relevant word
or pick the most relevant word
## [52:30]
which is to my question
let's see if we can retain it now
a quick poll for this
and then we move ahead
great, 96, that's very great
now let's see it more intuitively
we'll go sentence by sentence
and see what attention would you know
pay the most attention on
or the most focus on
it's weird right
attention paying attention
but we'll see what attention pays
or what transformer pays
the most relevance
or the most importance on
in this sentence if you see
the animal didn't cross the street
because it was too tired
## [53:00]
if I ask like
the word it
what does it refer to here
it refers to animal
my brain didn't even need to think about it
right
because it's very
non-thinking thing we do
we just read a sentence
we know what makes the most sense
and we just blur out the answer
right
same thing
the same thing
we do as a human
attention is allowing us
to make machines do
if I ask some transformer
the same sentence
the animal didn't cross the street
because it was too tired
and then I ask it
who was too tired
what do you think it would answer
it would say
it would simply say the animal
so just like our brain processes
the transformer is similarly processing it
first of all
## [53:30]
all the words are processed simultaneously
so it has solved speed
now what is it doing
as soon as the word it comes
you can see animal lights up
animal lights up
which means that
the most relevant word to it
is animal
how does it do it
that's a question for later
we'll see how these
you know different mathematics
happen behind the scene
and how that animal
is shining up the load
shining up the most in this
but what you currently need
to understand is
as soon as the word it came
animal is the most relevant word
the modal blurbout
this is how the modal knows
what the pronoun refers to
and this is basically
allowing us to make a machine
which is context aware
this is the first thing that happened
let's look at
## [54:00]
another example
we have two scenarios here
the animal didn't cross the street
because it was too tired
if I ask you
who was too tired
animal
same as the previous example
look at the second scenario
the animal didn't cross the street
because it was too wide
now if I ask you
what was too wide
was the animal too wide
definitely no
or was the street too wide
too wide
as soon as it came
in the first sentence
you can see animal light up
because attention is paying
the most you know
attention is paying the most
attention to animal here
or the most importance to animal here
and in the second scenario
## [54:30]
if you see
it and wide
as soon as they came
the word street glows right
because it is the most relevant
word in this scenario
so as soon as the sentence changes
our attention is able
to pick it up
like
the animal was tired
and it couldn't cross the road
now the street is too wide
for the animal to cross
do we get that?
let's open a poll
these examples
should make it very clear
right
how attention pays
importance to different words
when they arise
right
90%
that's great
okay
just before we move on
let's just again
## [55:00]
look at it
what transformer is
right
at first it's not sequential
we are processing everything
so it's fast
and second thing is attention
pay the most importance
to the most relevant word
right
if I go to this
and again I pass this
you know the sentence
the animal didn't cross the street
because it was too tired
the animal didn't cross the road
because it was too tired
this is the translation
now if I ask you the question
who was too tired
who was too tired
we would simply say animal
we didn't even need to think
right
that's what attention is enabling
the machines to do
in the second sentence you see
the sentence looks very similar
that there is no difference
## [55:30]
one word changed
it was too tired
it was too wide
but this wide
has made so much difference
in the context
before the animal was tired
that's why it didn't cross the road
now the animal didn't cross the road
now the animal didn't cross the road
because the road was too wide
and animal made a choice
let's not cross this wide road
but if a vehicle came and attacks me
so I would choose not to cross this road
and that's just a single word
change the whole context of this
sentence completely
now think about what RNNs
or what LSTMs would do
they would completely fail
in such situations
or even if they pass
they would you know
quickly lose their relevance
as the sentence grew up
## [56:00]
or imagine if it was a big story
the LSTMs and RNNs
would completely end up you know
giving a waffle answer
rather than something this informational
or helpful
this is what attention enables us to do
as soon as the word change
the information or the context around it
will change too
and who is responsible for making models understand that
that is something we call as attention
now do we understand this
better
great
so by changing just a single word
we have basically changed a single word
in this sentence
## [56:30]
we just changed wide
but if you look at it
the model is now so smart
that instead of lighting up animal
it is lighting up street
because it correctly identifies that
what my "it" word is
refer to it
in the first case
the animal was not able to cross the road
because it was tired
in the second case
the animal was not able to cross the road
because the road was too wide
in the second scenario
animal was not able to cross the road
because the road was too wide
but in the second scenario
animal made us
I would say it's always just to not cross the road
cool
so we have seen
why attention is so powerful
I have already told about
## [57:00]
why is it like 2-3 times
first of all
we are now parallelly processing everything
word by word
at the same time
we are processing all the words
we are passing to the model
but with this
what we have is attention
even though I am processing all the words simultaneously
I need to make sure
that the information I get
or the relevance I get
from each word
is very different in different scenarios
like we see in the last slide
where there were two scenarios
and just a single change of word
changed the context of everything
that's the first thing
of the two things attention solved
first of all
very very selective
like very very selective things
it is now able to attend to
or you know give relevance to
## [57:30]
second thing is
it has a lot of memory
because now we are selecting like
1% of things which LSTM was doing
and LSTM was selecting 50% of things
which are in this world
so you can see
how much of a big gap
we have created from earlier models
what this allows us
is to make a very mathematical mapping
of every word
how it relates to every different words
and how that meaning changes
with different words
like if I change the word A to word B
how does that meaning change
we saw that with our eyes
like when I change tired to wide
the meanings completely changed
and the context of this whole sentence was like
oh if this was a bad model
it would have you know
would not even give an answer
and it would still say animal
like it would say
## [58:00]
oh yeah the animal is too wide
and the road is too narrow
so it didn't cross
but that does not make any sense
what makes sense is here
the road got wide
and that's why the animal chose to not cross it
this single word
was able to make such a big difference
and what was able to catch it
is first of all we humans
because we
and without even a second thought
we were able to you know understand this
what was
the other thing which we were able to understand this
is attention
which is a part of transformer
we'll see the mathematics of it
a bit later in this course
but we
do we intuitively understand what it was
right
oh sorry what it is
very good
## [58:30]
nice nice nice
so we see
now we have more memory
parallel processing
deep understanding
these three things we solved
if we look back at the first slide
what were we doing
we were simply deciding a set of rules
if the
if our system
or if our object
checks all these rules
it is considered intelligent
if i ask the same question now
would you consider that same system
intelligent or dumb
obviously dumb
we then move to statistical models
would you consider that model
intelligent or dumb
obviously dumb
because it was not able to understand
these minute details
## [59:00]
of how a single word can disrupt the entire thing
and if you look at it
these words are so important
and in later course
we'll see how these words
are then you know transformed to images
and we can also understand images
by the same architecture
what one funny thing happened is
around 2016 2017
a lot of phd applicants
or you know
were working on different fields
in machine learning
or master students
or phd applications
etc right
and they were not
anyone was not sure
that this transformer is going to boom
and you know destroy
and disrupt everything
and it's like
it's going to be the go-to source
for intelligence right
and everyone was doing their thesis
on completely different things
like someone is doing on protein folding
someone is doing on 3d modeling
someone is doing on CNN
someone is doing on Mambas
## [59:30]
Mambas were not a thing then
but let's say
what happened is
as soon as transformer came up
there was still some you know
might not
it got a lot of attraction
a lot of attention to itself
but people thought
let's just continue with our thing
what happened is
within a year or two
the same architecture was applied
to all these different fields
and it completely disrupted
all these different fields
from what they have developed
over the years
a single model
a single architecture
was responsible for that
what allows that to do it?
attention
now you understand that attention
because if you look at it
everything is a sequence
if I talk about images
every pixel that comes
you know
after each pixel
is a sequence
and if you understand that sequence
you understand what it is
## [60:00]
if I ask
if I give you like
let's say
a picture of a beach
right
and then I pass that same picture
to the model
what can you describe the place?
it would simply light up the beach
a beach word
right
I'm just simply saying it is so much
but it would
it is so smart
just like us human
it would just take a glance at it
and it would output beach
how is it doing that?
from the same context
that it is understanding the machine
or language
I talk about 3D modeling
what is it?
it's basically just sequence of different stuff
if I talk about music or audio
what is it?
it is a sequence of different
you know
what is it?
yeah I forgot that word
but yeah
## [60:30]
it's again a sequence of smaller voices
and etc
I completely forgot the word for audio
but you understand that
right?
audio is again a sequence
because
that contains a sequence
right?
images are a sequence
anything else you can think of
is a sequence
and if our model
or our transformer architecture
is performing so well
on this sequence of words
can it not perform well
on the sequence of images or audio?
it can
first we discovered this language
but now it is applied to everything
for images
we have vision transformer
for audio
we have diffusion
audio transformer
or images
we also have
diffusion transformer
which was a completely different thing back then
## [61:00]
but is now also
overtaken by a transformer
that is how powerful this attention was
and that is how powerful this architecture was
cool
and architecture built entirely
on mechanism of attention
recurrence is the recurrent neural network
the sequence model
convolution
CNNs
CNNs were a thing back then
mathematical operation
this is what it has
is attention
and attention can be used similarly
into images
that also outperforms CNNs
also can perform in sequence
so it also outperforms recurrence
the word large language models come
we understand what language models are
right
## [61:30]
language models are something
we input them a language
and they are able to
give us an answer or continue that
you know information which we have passed
and just predict the next word
and continue growing that sentence over
that is what language models are
we hear the term large language models
what do they mean by large?
large is basically the amount of neurons you have
you have
you have heard words like
10 billion parameters model
open air is released
1 trillion parameters model
open source models
these words make the word large
so over a sudden I would say
10 billion parameters
or even 7 billion parameters
we call that model a large language model
the very contrarian of these fields
this field is SLMs
## [62:00]
which are small language models
where we work less than 5 billion
or 1 billion parameters
and we are trying to make these models
you know better on these small parameters too
because what would that enable us to do is
we can run our own
which would work without the internet
on my phone
because it is so small
that my phone's processor can process it
so this is the complete opposite of LLMs
which is SLMs
but they are based on the same architecture
which is transformer
and what transformer is built upon
is attention
it is built on a lot of things
and a lot of you know advancement
or memory efficiency
which people did over the years
from 2018
but the first thing which came up
was this simple architecture
## [62:30]
that I have a transformer name
architecture
if I tell everyone
what is the most important thing
or what is the most important thing
in this whole transformer architecture
architecture
eki answer hai
that is attention
do we understand that?
let me open up a quick poll
very good
90%
that's great
good class
now if I ask you simple question
how does the adgbt work?
the first thing we know
that it is based on transformer architecture
the second thing we know
transformer is based on attention
## [63:00]
so we know that
for a certain amount of
for a certain paragraph
we are passing it
or for the certain question
we are asking it
there is something attention is doing
which is making sure
the most relevant word
I pick up from the training data
or the data the user has given me
and output that
the second thing
we know chat gpt
to make these models
we have to train them
where does the data come from
that is the whole internet
just scraped down
right
the next thing they have to do
which is the new thing here
is prediction
how does these language models work?
so abhi tak
like right now
or up till now
I have said that
these models answer your question
but that is not what's happening
right
we give a model
let's say my name is Rishabh
and I am a
## [63:30]
this is the sentence I have given a model
what the model will do
is it will generate the next word
that's the only thing a language model can do
that's the only thing chat gpt can do
all the other things are post processing
by post processing
I mean that
after this generation
like
even the largest
or the
you can say 100 trillion parameter model
can do the same thing
which is to just predict the next word
my name is Rishabh
I am a boy
or I am a male
it can just predict the next word
that's the whole thing
or the whole thing it can do
but how do we make it to answer questions
or you know perform different tasks
that's
we process it
and after you know
training these big models
we do a small step
## [64:00]
which allows them to answer
just to our question
but the only thing
a model independently or fundamentally
can do is predict the next word
that's what the model can do
if I show you like
and you know
visual diagram of it
I would have to bring this down
let's say this
is our transformer model
right
or you can say chat
chat GPT
this is chat GPT
and this is let's say
my sentence
Rishabh is a
this is the sentence
I am inputting it
so this goes here
right
what this would do
after all these very mathematical
heavy complications
## [64:30]
of multiplication
and all of that stuff
passing it through attention
processing all of these words parallelly
what it would do
is that it would give me
a final list of vectors
this is one different thing
which we are talking about
right
so it would not just give me
a single word
it would give me probabilities
of different words
let me just copy this
yeah
it would give me these n different possibilities
of what the next word can be
and each of them is classified by that
by a number
which is like 80%
there's a 80% chance
it's gonna be like this
there's a 10% chance
it's gonna be the second word
there's a 5% chance
it's gonna be the third word
## [65:00]
there's a 2% chance
that it's gonna be
this word
this is what the transformer model outputs
so if you look at it
we pass the sentence
inside the transformer
what it outputs
right
is a list of different words
which can come next to that word
this is why
these language models
are called as next word predictor
you might have heard this time
heard this term
that language models are just an expert predictor
or language models are regression models
and stuff like that
what that means is
that the language model fundamentally
can do only one thing
which is that given a sentence
it can just generate the next word
## [65:30]
so how do we
now the obvious question should be
that Rishabh is a
let's say
the word here is boy
it answers that
how
but
when I asked
ask ChatGPT
it gives me a lot
a lot of words
not just a single word
how does that happen
what happens is
now the final
let's say we choose the
for now we are just choosing the word
with highest probability
so what is the word now
if we look
let me minimize this
Rishabh is a boy
right
this is the final word
let's see once again
so just
## [66:00]
you guys don't get confused
we pass our input
Rishabh is a
just that
to the transformer
the only thing transformer can do
is just predict the next word
it predicts this
from a list of different words
it outputs
so we can either choose the lowest probability one
which can be gibberish
or can be you know
girl
but for now we are choosing the most
highest probability of the word
that can come next
which is right now boy
so we get the output
Rishabh is a boy
but you see
in ChatGPT
what happens is
you get a lot bigger sentence
how does that happen
if you
like I am saying that
it only predicts one word
right
to the given sentence
or the given input
the ChatGPT answers in a lot more words
how does that happen
that happens via this
## [66:30]
this word is again then
passed to transformer
like here
if I put it
yeah
this word is now passed to transformer
what now
what would it do now
that it would again pass through everything
do the attention thing
do the processing thing
and it would again give me a list of
a list of words that can come
let's say in this time
it gives me a full stop
that Rishabh is a boy
dot
this is the next word it predicted
what would happen now
it would again go back into the transformer
again a list of words would come
again that would happen
this whole flow
again and again
when you talk to ChatGPT
this is what happens
you might have heard that
okay
even though these language models
are so good
## [67:00]
they have memory
what is this memory
I mean there's some implications to it
but what does that mean is
there's a lot of memory overload
for these models
because it has to process
these different words again and again
like it's
in the first thing what it did was
it has Rishabh is a process
but after that
the next word predict
Rishabh is a boy
it will not be processed
okay Rishabh is a boy
what is happening here
is we are doing this loop again and again
and this is how the long words
so the long sentence gets generated
we get that
might be a bit hard to digest
let me know
80% okay
## [67:30]
we'll see once again
let me open ChatGPT
and show you guys what it answer
Rishabh is a
this is what I have input
let's see
now ChatGPT has a lot of stuff
like it has information
look at this thing
what it output
let me put it up
looks like the sentence got cut off
the model is so smart
now that it knows the sentence got cut off
but if I ask it again
Rishabh is a
complete this sentence
now we have to give it
now we have to give it
explicit
## [68:00]
you know information
to process it
because the models are so smart
that they understand that
okay something might have happened
because the word
the sentence looked like
it cut off
see
it gave us so many different words
which is not just a single word
transformers can do only one thing
they can just predict the next word
given a sentence
or given a sequence of words
they can only predict the next word
so in here
let's see
Rishabh is a curious
and driven individual
what is really happening here
if we go back
is that Rishabh is the
transformer ChatGPT
nae process kiya
uska ek list of vectors
output mela
usmei tha curious
asbse upah
like the most probability
of a word to come ahead
of Rishabh was curious
## [68:30]
so the word it outputted
or gave it an output
on the first turn
was Rishabh is a curious
what happens is
as soon as this happens
it gets passed to transformer again
the next word comes
if we go back and look at
Rishabh is a curious
and
this was the next word it generated
what would happen now
it would
this Rishabh is a curious
and
this whole thing
would again get fast
it happens so fast
like
I just typed this in front of you
and it has given me a lot of words
I am explaining it like
it happens in a long time
no
because
the first thing we learnt about transformer
it processes all the information
parallely
and a lot of stuff has happened
## [69:00]
after that
which has improved the speed a lot
but that's the first thing
information ko
it processes parallely
and that allows us
or allows it
to perform or
you know
work very fast
so Rishabh is a
it generated curious
again the whole sentence
got into transformer
the next word came
and again the whole sentence
got into transformer
then
the next word
output was driven
because the probability
again this Rishabh is curious
and driven
again passed to the transformer
goes through the transformer
all the attention stuff
outputs a list
all the attention stuff
driven
against this sentence
it just created
## [69:30]
passed on to transformer
it does it for a few different times
in this case
it has a lot of post processing
like chat GPT
but let's say we trained a very simple model
it would stop up
it would end up stopping and responding just this sentence
so now do we understand what's happening
how do I
yeah
let's relaunch
let's relaunch
ok
so
again
this is the simple thing it is doing
sentence
it outputs a list of words
and in that
the most probability
and then it again passes to the whole transformer
it does it for a few different times
## [70:00]
in this case
it has a lot of post processing like chat GPT
but let's say we trained a very simple model
it would stop up
it would end up stopping and responding just this sentence
so now do we understand what's happening
yeah
how do I
yeah
let's relaunch
great
97%
that's very good
so we understand that how the chat GPT you are using is working
X word
even if I start with I
it would get I
pass through it
transformer
generate the next word
and choose
it generates a list
choose the word with the highest probability
## [70:30]
add that to my sentence
again pass it to the transformer
until you are done
like the after individual
this would again get passed into the transformer
the final word
or the final token it generated was just full stop
and my model is you know
smart enough to understand that
if there is a full stop in the sentence
just stop generating
we have outputted the user what it wanted
so this is what happens when we run a model
or you know you can try running a model
we will see how to run a model locally also
but this is the simplest way
you can understand that
when you type something in here
how it goes
it goes through
you know some web layers
to the server where the GPU
or yeah to the GPU
or the server where chat GPT has put up
the chat GPT 5.2
## [71:00]
this is literally the same thing happening
it gets processed again and again
and again and again
and that's why there's so much of memory overload
it has to process the same words again and again
for the same thing right
let's say it was
it stopped here right
the last of it has processed was this
at the very last step
in this certain response
this whole thing must have gone to the chat GPT server
must have passed to the transformer layer
must have generated a list of output
and at the top
there was a full stop with the highest probability
and that's what it outputted
and added to the sentence
and this is enough
and this is how I can answer
I've given you three sentences for different styles
this is how much I can do
## [71:30]
for the simple prompt
that's what chat GPT answered and stopped there
this is how chat GPT processes
anything you type in here
so we understand this loop
right
this is basically how to have chat GPT
or any different model is working
now this prediction word gets very clear
how does chat GPT work?
first of all
it has transformer
what does transformer do?
parallel process
attention
attention
memory
history
relevance
you know very good on relevance
this is trained on the internet data
which is very vast
lot of images
lot of text
lot of videos
and what not
the next thing it do is prediction
the only thing a model can do
fundamentally is just predict the next word
## [72:00]
because language models are known as
next word predictors
next word predictors
they can
the only thing
even the best you can
let's say if you call a model
you know go or lm
which is the best and cannot ever be wrong
it can still only predict the next word
for a given sequence of words
and if you process that again and again
that gives you a proper sentence
or you know
proper paragraph
what chat GPT gave us
this is what's happening
so there's an architecture
oh sorry
there's an architecture which is the engine
which is like a lot of big big neural networks
this can there we have transformers
then we have a lot of training data
joking knowledge
it can be books
it can be articles
it can be images
it can be blogs etc
## [72:30]
the next thing is the goal
you can see
you see when I pasted
Rishabh is
and then I have to in the brackets
mention complete the sentence
that was the task
I gave the chat GPT to do
or work on right
it worked on that
teen teen example on different style it gave me
and stopped at the full stop
that's what it's trained to do
that whenever someone asks you something
look at the task
and based on them
attention work relevantly
okay there's
they're definitely sure
I'm definitely sure that somewhere
in the training data Rishabh came
somewhere in the training data
it came that
okay what it means to be
if I go back
what it means to be simple and positive
simple and positive
and what it basically means is
## [73:00]
simple and positive
like if I want this response to be simple and positive
these are the words I should use with the subject
professional
these are the words I should use with the subject
fun and playful
these are the words I should use with the subject
and this is when I stop
and we already know
how does it work
like as word get passed to the transformer
again this whole stuff repeats
until the sentence is complete
this is what's going behind the
curtain of chat GPT
or any language models
do we get that?
great
25%
that's very good
## [73:30]
let's move
so now your obvious
one question that came to everyone's mind
what is telling minds of
a lot of people
is ultimately what I'm doing
is I'm just predicting
predicting the next words
right
that's what ultimately
any language model can do
and that's what ultimately
chat GPT is doing
so how can we be so sure
that it understands
or you know
just predicting next word
creates understanding
we can
let's say
assume you are reading a mystery book
and till the last word
of that mystery book
you do not understand
who the killer is
that word alone
can solve all the mystery
that has happened
in the book before
right
## [74:00]
if you read the book
it's in the last book
that the killer was
let's say A
if you only read that line
or that word
you would be able to
discard every other information
and just say that
I know the killer
the killer is A
but you cannot
because that is happening
at the last
and that's what
understanding or predicting
next word is
if I pass that same text
and I just remove the last line
my model
my next word predictor model
just predicting the next word
it would be able to just predict
just based on the statistics
just based on the data
just based on the training
it would be able to predict
that the killer was A
where does that understanding come from?
that's the debate
because the LLM
## [74:30]
or the transformer
is so good with the other stuff
that is happening
you know in the whole story
it knows the storyline
it knows the implications
implications of what happened
what not
B and C were killed
and there was a car accident
it was planned
and what not
you can say in a mystery book
but my model was able to predict that
and that's what understanding means
even after all these different chapters
and books
of different words
my model predicted the killer correctly
so I can say that
it understands
and we cannot discard
you know language models
or transformers
simply by saying that
oh
how can we call this intelligent?
do we get that?
it can be
## [75:00]
like written here also
it is able to understand grammar
and syntax
correct
unless you ask it
factual knowledge
and logic and reasoning based
we get that right?
if we look at here
how it generate text
in the first step
the list of vectors
and the list of responses
and based on that
it would just pick
the most probability
quick brown fork
jump over the lazy dog
is the very famous saying
right?
so it would pick quick
in this case
this dark quick will again
get passed to the transformer
the quick brown
this time it predicted brown
now this three words again
would get passed in the transformer
it would predict the word forks
this would again go into the transformer
then it would predict jump
## [75:30]
and then over the lazy dog
this is how generation works
basically generation is an iterative loop
you can see after every step
we are iterating all the same thing
we are again passing the new text
we got
from the same transformer model
and getting the new word
this is what generation is
it is an iterative loop
each predictive word
is added to the input
the word I have predicted
it is my input
and again I will pass it
the output which I am getting
is added to the input
and again passed to the transformer
cool
yeah
so we now know sequence models
didn't work
R&Ns
LSTMs
because
it was forgetting a lot of stuff
what was the tension
## [76:00]
it was able to you know
pay the most relevance or importance
to a single word based on the
question or the task vision
and how does reasoning emerge
if you are just predicting the next word
because
if I am predicting the next word
I understand what happened before
right
I understand that
Rishabh is
my subject is Rishabh
now I have to work
just on Rishabh
and I know that Rishabh is my subject
that is understanding
you can not discard it
just by saying that
it is just predicting the next word
and it is just not statistical
right
do you get that?
it is basically everything I have said
over the whole lecture
just summarized
great
## [76:30]
96% is very good
hmm
hmm
one thing happened over time
we know 2017, 2018, 2019
transformers picked up
languages
but something we figured on the goal
that research was going on
everything was going in
people were trying and experimenting
a lot of different stuff on transformers
what we understand is
if we train on more data
the model gets better
if we increase the number of parameters
like if
let's say my model is 7 billion
and if I make it 20 billion parameters
the model becomes good
if I add more compute to it
## [77:00]
the models become good
these are basically known as scaling laws
so there are scaling laws
so there are scaling laws
if we add more data
the model will get better
if we add more size
or more parameters
the model will get better
if we allow it to have more compute
which basically means more parameters
the model will get better
this is basically what scaling laws is
and it was basically a study to show that
how we can improve transformers
and from being just
you know a few billion parameters
now transformers have gone up to
a trillion parameters
we don't know the exact size of the
new chat GPT versions
but it is assumed
somewhere to be like about a trillion
or more than that
so this is basically
this slide is basically scaling laws
that by a lot of experiments
we figured out
these other parameters
so we'll get something more better
## [77:30]
than the previous one
now the foundational models
which are the LGBT, Claude and etc
we call them general purpose AI
right
we can ask them anything about any field
and they'll answer
why?
because it is literally trained on everything
and it has a lot of post processing too
but even if we
you know
do not consider that
and just train on every data we have
all the data this world has
it would end up becoming a general purpose AI
because it knows you know
what medical science is
it knows what computer science is
it knows what transformer is
the thing it is working on right
it would be able to understand
each and everything
this is what general purpose AI is
the foundation is the base knowledge
## [78:00]
we no longer build tools from scratch
so the foundational models
are these big models
which have their own foundation
the word has
like the meaning it's on
there's nothing to you know
teach you here
where we are in 2025, 2026
we are working heavily on multimodality
reasoning and agents
what I mean by that is
you have seen that in the last 8 to 10 months before
we did not have something named as thinking in models
now when you ask chat GPT
or you know Claude
or all these different models
that thing can answer
it takes it time to think
that's where reasoning enters
we are giving models
some time
but the model does not understand
what time is
to them
it's basically like
we are allowing it to consume a lot of compute
## [78:30]
a lot more compute than before
we understand
in scaling loads
the model will perform better
what we are doing in reasoning
is that
we are giving it some more time
we understand that
we understand that
the more time we give
the more compute it will
you know
use to inference
that is what it is doing
when it is thinking
it is just using a lot more compute
lot more tokens
to answer basically the same thing
but in a more accurate
or you know more precise way
that's what the reasoning paradigm is
it's a lot complicated
and how that is done
but at the crux of it
that's what's happening
the new thing you guys might have heard
over the last couple of months
is agents
something happened over the time
was LLMs
## [79:00]
or these big models
we allowed them to call different functions
like
and that would output Rishabh
now I can ask my model
to use this function
and use its output
in its you know
final output
then I can say that
use this function and tell me
and it would simply say
your name is Rishabh
that's what function calling is
and function calling
was the first thing
that happened in language models
a few years back
but it was not very good
it would break
sometimes it would not
all the time it has evolved to a level
we have a lot of these different agents
agents are nothing
but different applications
you see on the internet
you might have heard of
cloud code
open code
or you know different agents
like chat agent
or ticket agent
## [79:30]
or destination planning agent
and all of that
these are basically different applications
which use some source of LLM
they can either use open anthropic
and they have their system
which is basically
they get some input from the user
they have some information
that is already passed to them
and based on them they answer
this is what an agent is
you can simply think of it
as an agent you hire
like real life to do work
that is the same thing
we are doing with LLM
so this is the current stage we are at
and we have already talked a lot
about how we evolved
I think with that
that is a lot of information to digest
in this single lecture
you definitely feel free
to go through these slides again
and understand each of these things
if you don't
## [80:00]
you have the ultimate teacher in your pocket
that is JATGBT
answer it
ask it to teach you intuitively
and you will be able to get
what you were not able to get in this class
so before I open it up for questions
let's see
were we able to understand
what transformer is
what attention is
how JATGBT works
behind the scenes
right
and all of this stuff
which has happened
were we able to understand that
great
96% is very great
cool
I think we are already passed
oh we are just on time
very good
we will open it up for
10 minutes for questions
and then we will see
## [80:30]
what we will do next time
I will see
if I can share some
we did not do much
as in
to make an assignment out of this
but
we will see
one or two things more
and then we will jump into questions
first
I think
first thing I have to show you guys
is this
this is a website
someone has made
where you can visualize
the whole transformer
like GPT-2
GPT-3
right
if you see
this is something we call
sorry guys
if you see this small dot here
that is something known as nano GPT
right
this has just 85,000 parameters
or 85,000 neurons
## [81:00]
you can say
it is literally very small
ultimately small language model
against it
you see GPT-2 small
the model which came in 2020
it was so small
it is still
okay good amount of
it has a good size
it has like 1.5 billion parameters
what you see here
just on the side of it
like we cannot imagine the size of this model
how it has grown
is GPT-3
can you see how much the data
or how much the model has evolved
this is what we mean by scaling loss
if we have so much data
now we have so much compute
now we have so much neurons
and this is GPT-3
we are on GPT-5
so you can literally call it GPT-5
like 10 times bigger than this
cool
## [81:30]
one thing you guys can do
is go through this website
and understand how data flows in here
right
so if I go to this nano GPT
this would be the easiest one to understand
others are doing the same thing
just on a larger scale
so if I press like continue here
it will show me that
it will show me that
and if you just go through this website
like
you can see everything in real time
as it happens
on you know
when you work or when you ask chat GPT something
it is answering something
input embeddings
now it will calculate everything
the mathematical calculations it does
and it is a very good visualization you guys can get
the information would get to this
## [82:00]
the area you see here
see the input embeddings are being added to
a different layer which we will talk about
these are all the different steps
which takes to output that single word
so a lot of complications happen
this is the transformer formula
not here
we will see
I will show you where the transformer part of this is
let's run through it quickly
this
you can see these different Q vectors, K vectors, V vectors
and then this attention matrix weight
and attention matrix
this whole part is basically your attention
this is how we make sure
that Mera model is able to give the most relevance
## [82:30]
to the most correct output
and this is how we get the attention output
and after all of these
we do this like two or three times
like one layer of attention here
then you can see attention is again here
so we do these like two or three times
and in these
this is about just nano GPT
imagine in GPT 5.2
it is like thousands of times in a single
you know sequence
and by doing this again and again
we make sure that we train on the best data
and from that best data
we can recover the best information
and at final you can see
it just outputs the next word
because ultimately Mera language model
is the next word predictor here
so that was the crux
let's share the link for this
and I think
yeah I think I can also chat
## [83:00]
so this is the link
you can go and check it out
I will also post it on discord
now the thing if you guys just want fun
we know that these
even though these models have gotten so smart
you can do some fun tricks with it
try to jailbreak a model
very hard
very hard to do by yourself
so just try for yourself
if you are able to you know
achieve any small scale thing
that's very good
if not this is a github repo
there's a guy named elder blindness
who's known for jailbreaking everything
if I open this
if I paste the same thing
chatgbt is gonna answer me some very weird stuff
you can literally ask it to you know
how to make drugs and all of that
and you can you have seen that a lot on twitter
## [83:30]
all of that stuff
this is how they do it
this is a way
we can inject you know
a lot of
basically what happens is
this big organization
like open-end tropic
they do not allow by themselves
to you know use these models
for what purposes like
knowing about weapons and drugs
but we know that
that information is definitely
in the data they are trained on
and for that information
but there's a plug which open as
you know switched off
which basically does not allow it
to answer in that form
what this form does
it is that it opens that
wall or that node
and now it would be able to
answer anything you ask
because it is
yeah it is jailblog
there's a lot
this guy has built it up
## [84:00]
for every different model
feel free to try it out
and understand what this is
how the prompts have been made
how the functions have been used
and that's
some fun thing you guys can do
until I see you the next time
and with that let's get some questions
and we'll call it a class
I'll open the chat
and let's see
not getting any
my machine is stuck
something like that
lot of questions
I'll pick a few
and then we'll call it off
I think the class was great
at each point I guess
the response was above 9 to 95
## [84:30]
where will we be writing the code
like VS code
we'll start from Jupiter
or you can say
Collab notebooks
if I show you guys what Collab is
it's basically
there's a website named Collab
by Google
it has these different
if I open
new notebook in drive
it takes some time to load up
but it is basically an environment
where you can run your python code
it is a bit different
from your visual code
or the way you write code
like here I can write
print reshub
what it does
is it basically executes
## [85:00]
each block of code independently
but you can use your previous variable
you have defined
it takes some time to start
but as soon as it starts
each output is in different block
like here I can work on
completely different thing
and you can make a function
like def add
which takes in two parameters
a comma b
what it does is
return a plus b
I have defined it
if I call add
2 comma 3
it is going to output me 5
this is what
Jupyter notebooks
or Collab notebooks are
you can use them to execute
you know different blocks of code
which are
which can be executed independently
it allows you to work
you know
if something breaks in the previous node
or the previous line of code
you can continue it
## [85:30]
without rewriting
or rerunning everything
that's what Collab notebook is
we'll start it from here
then it's your choice
you can pick it up on VS code
I was studying vector siebos
yeah we have gone through them
that's how we go from words
to you know meaning of words
in numbers
so the parameters are the neurons
yes the parameters are the neurons
the model has
so a 1 million parameters
model means
it has 1 million parameters in it
or 1 million neurons in it
could you provide the topics
that will be covered
yeah most of them are I think
what are parameters
parameters are the basic nodes
like let's see what
if I go to google
and see neural networks
## [86:00]
and if we
what image comes up when we search
for neural networks
something like this comes up
right
these circle things you see
are called as neurons
1 billion parameters means
the model has 1 billion
of these different neurons
neurons are basically the
smallest unit of intelligence
you can say
our brains also have neurons
which gets fired up
on different actions or different
as we do different stuff
different neurons gets fired up
it's somehow working like this
transform architecture
okay we've answered that
how is LLM able to decide
the next word
will be there like billions
yeah it is not exactly
able to decide the next word
## [86:30]
but it's as I've shown you
it gives you a list of words
and based on that
it's our choice
if you want to choose the most probabilistic
one or if you want to do
you know more creative stuff
and choose you know
a word with less probability
and we can do that
but basically it returns
a list of outputs
a list of words
from there we choose
add it to the input
and process it all again
can we learn
we'll do a class
where we see how to learn
how to read a paper
how you can use different models
of the adgbt to understand a paper
and then work around it
and then what parts of paper
to pay focus on
can you leave the mathematical
notations behind
if not what to pay attention to
how to use adgbt to understand
the maths and all that
yeah we'll quickly go to applied AI
## [87:00]
not in much time
but without these information
without basic understanding
of what is actually going behind the API
I don't think
I don't know
what will you do with the information
of passing stuff to open API
when someone asks you
more fundamental question
so soon like coding is not the mode anymore
people are not going to ask you coding problems
or how do you code this
or how do you code that
they're going to ask you more fundamental questions
that does the person know
or does the person have the intuition
for this stuff
because my company is working on it
and I want the people
who work the best on this
and have the intuition from the very foundations
does this person have that
or does this person not
based on that the recruiter
might take decision on
## [87:30]
these are some basic things
foundational things
you guys should keep an account of
ok details labels
paper reading
cool
how do we give data
it's basically we have a lot
let's assume you have a very big database
which consists of
all the data from the internet
basically what
all these companies did at the start
is scrape all the internet
they made web rollers
they go to every website
every web page
copy all the content from that
and put it in a database
then that database is used
to train these models
what is NN?
NN is a neural network
ok
we have talked about that
everything that deals with neural networks
comes under the field of
## [88:00]
deep learning
can we do some
we will
we will look at some code
yeah
soon
of how do we call attention
what is the actual mathematical formula
that goes behind attention
we will call it in
you know these collaborations I shared
but
very foundational thing
if you understand what I have taught you today
or what we have gone through today
we will be easily able to
it might be you know
just
it's just about some more mathematical notations
and then you completely understand
what attention is
how is it
and then over the time
as we go through the course
that was 2020
we are talking about 2021
but 2026 is a lot different
how these models are so fast
how did we deal with
the memory inefficiency
because still we are processing
## [88:30]
all the information again again
as we go through this iterative loop
right
so we will do all of that
and see how the optimizations were made
and we will code out all these optimizations
so that's a fun activity to do
okay
okay
yeah
AI time travel you can say
the course of AI we have covered
so you guys can actually stand at a point
that someone asks you
okay
by chat gpt how is it working
you can say that server pay
this is what's happening
there's something named as transformer
in transformer there's something named as attention
this field of learning is deep learning
and all of that
now you know that
now you intuitively understand
and give them examples of the word
like tired and wide
you can change the sentence completely
older models were not able to do that
## [89:00]
transformers can
why?
because of attention
does the recent mhc paper
from deep stick differs
it builds on the same idea
not the same idea
but there's something known as
residual connections
in these transformer architecture
which we'll see when we
in the diagram
when I'll show next
but what that paper basically shows that
is instead of you know
passing single stream of information
we do multiple streams of information
with some mathematical improvements
like it used W stochastic matrix
and all of that
which is not relevant to teach here
or right now
but it improves the stuff of hyper connections
mathematically
like using W stochastic matrix
## [89:30]
and being a bug of polytope
and all of that
so that is a completely different topic
not worth right now
will you teach how to build SML?
SLM I assume
small language model
there's a very
there's a lot of project
open vw ripos
I think even if you search nano GPT
you can look at how nano GPT is coded
it's not coded by a lot of people
you'll be able to understand
but don't look at it right now
because first we'll go through
how each of these block is coded
after that if you go to it
you'll not be stuck into
oh attention ka formula dikliya
now this is not making any sense of it
it might end up confusing you
where and how attention paper
you won't see
## [90:00]
yeah the website I shared you
in there you can see different q, k, v things
like q parameters, k parameters, v parameters
those are actually the transformer parameters
and if we do some
you know mathematical manipulations
with them in apply a formula
we get the attention weights
and those attention weights
basically allows us to
when it is called
animal light horae
and that's what tells you
the attention weights
so basically the idea is that
transformer gives you a list of outputs
in there the list is ordered by probabilities
so basically the output of transformer
is not just a single word
but a list of words
which are ordered by different
## [90:30]
you know priorities or probabilities
and based on that you can choose
the most famous one is greedy choosing
which is basically choosing the highest probability one
the parameters are the neurons
yeah neurons and parameters are the same thing
the next word predictor is basically
these are no different words
like next word predictor
is same as language models
cool
how did we get
the attention property
I'm just finding it hard to be
it could be
yeah you can
you might find it hard
to connect attention completely
because it was something
that just came out of
pure experimentation
that when you
you know do some similarity
## [91:00]
between these two words
and then attach some weights
weights to it
and multiply it with another function
you get something
which we use in sentence
is basically allowing us to
you know make the word relevancy
more sense
or you know be ultra specific
or selective to the word it chooses
which RNNs and LSTMs were not doing
we'll share the slides after a bit
I'll share
I think the other link
will be posted on GitHub
or not GitHub on Discord
are there any books I can
I would not prefer books right now
you can go through different blogs
I would say
just search up the field
you are interested in
or you want to learn about
and look at the blogs
## [91:30]
different researches out there
all the best things
best things
best thing you guys can do
other than that
is basically start with ChatGPT or Claude
if you have
but again I've told you
why we are starting with this
and not directly with you know
coding random applied AI stuff
yeah I maintain both
for those who do not understand
or for the hard part
cool
I think that's it for today
hope you were able to enjoy this class
the last poll to see how this class went
and then we'll call it off
and see you guys next week
I'll share all the information
or all the slides links
and all of that
## [92:00]
in the Discord
and we'll see you
the next time
until then
bye bye
have a good night
I'll see you next week
## [92:30]
and I'll see you next week
and I'll see you next week
bye
