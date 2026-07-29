# DSA (12) | Bit Manipulation

## [00:00]
hey everyone good evening let me know if you're able to hear me
I don't see no chats the chat is disabled
## [00:30]
hey everyone so first of all apologies like I was away for a while I had like I am currently
## [01:00]
on call for Google so it's like more of a 24/7 support that you have to give I'm still on
call this week till next Monday but just since we haven't had a class for like I don't know
a week more than a week right now so I just thought of you know at least getting this
one in but that's fine okay so good question what does an on call mean so I have a video
on there on my channel I will just share that with you guys that was like my on call experience
at Amazon so when you have time to go and check it out but the just a quick disclaimer that
## [01:30]
it's going to be scary so today we are going to solve bitwise manipulation but so yeah so
just on that just what is an on call so when you join these cyber product companies right
you have to give support like you do development tasks as part of your job but uh they would there
are also give support like for example let's say uh okay so how to explain this uh so basically let's
say you have a product right and you're developing teachers of their product and then there are
customers right and customers face a certain issue for example you might have seen that sometimes
facebook gets down and sometimes uh you know google is down because a particular odd service is down
## [02:00]
right so there's an outage right sometimes you see frequently that you know these things happen
so when these things happen uh customers come up to you and uh try to ask you to figure out that hey
what's the outage and fix this outage immediately because service like google facebook you know or
these type of services which are like which have a very high slo and are expected to work 24 to 7
globally right so they need on call engineers like support engineers who should be there expected to
be available even if it is in the middle of the night uh just in case if any high priority issues
come up they're able to debug it solve it mitigate the issue and get the customers up and down right
## [02:30]
so it's kind of basically like that so every uh quarter i would say depends on the size of the team but
every quarter once a week you uh are the on-call engineer uh for your team right and respect to
solve the customer issues uh now the thing is that uh at amazon things were pretty messed up uh like
i've checked the video you can take a look google is slightly better in that a lot better i would
say and the best part is google would will pays you extra for being on call for that particular week
but amazon and most companies doesn't uh okay these are big tech companies so the on-call thing is
only here like even it was in salesforce as well when i was there but it was not that huge but
## [03:00]
for a company which works with a very large very large scale companies like amazon microsoft google
facebook the on-call is uh can get depending on the part of the service if it's an entirely customer
facing service it can get a bit so yeah this is like a one dreaded week we say in our software
engineering journey so yeah yeah needed there is always a shadow but ideally this should not go
this should not escalate get excavated to your secondary because if your secondary is not available
then it goes to it gets escalated to a manager which is not a good thing so i'm currently in google
cloud i'm working in a security product in google cloud no so every week we have uh we have two on
## [03:30]
callers one is the primary currently i'm the primary last week i was secondary so like every like every
week you would have two engineers one primary and one secondary would be responsible for solving the
tickets and that task for that week would primarily be to solve tickets but currently we are also nearing
the launch of a product so like i i am also like working on teacher development badly but ideally you should
have like your task should be focused only on the on-call yeah yeah google gives you incentive google gives you
uh incentive for being on call but amazon can't use it so so for amazon it was more of a timeless job
## [04:00]
so yeah i mean amazon on-call is pretty scary i would say google is still a lot better but again
depending on the service but in amazon i had like scary days have been on call like there has been
days where i was like on call for three weeks i stretch 12 hours more than that sometimes 15 hours
yeah it's crazy i mean okay
then it depends uh how about what you mean by difficult or easy it's very relative right so yeah but yeah
since we work at a very large scale uh even if you push one line of code change you need to be very
you know skeptical of the changes that you're making because your one line of code change can
break a lot of things and you don't even know the ramifications right so even for to do one
## [04:30]
but to do that one line of change you have to research maybe for two three days and then you can
come up with that one line of coaching so just to make that one line of coaching you have to
research for two three days so yeah things like i'd like that um so yeah no no no this is a
completely new class this is uh going to be on bitwise manipulation so today's class i'm going
to start with the very basics of bit so yeah
thanks yeah so basically this is just for this week i mean i took one class last week and this
one class this week we'll try to see if i can make some time on friday if i have a like if i
get some bandwidth otherwise on next week onwards we will have regular classes uh it's all good i'm
## [05:00]
good for the next three four months but again again probably there will be another one hundred weeks
so yeah no no prerequisite for today we can just start with the bitwise manipulation so i think
cool any more questions on this thing or you are good to start with no punk cp is not must for time
cp is not must for any job unless and until you have pressure i mean understand this uh i used to do
cp a little bit not like i was not a very pro cp here but i did it for fun but uh still i mean uh
you can only do cp when you're in college right once you're passed out from college trust me you
## [05:30]
don't get time to do computer programming at all like the moment i joined the corporate i never got
time to do that for cp so uh i mean but still i crack google right uh i crack google at uh
swap engineering position so at that time i was like completely out of touch from cp so that i think
itself proves the point i again i have a video on this so you can go and check that out let me join from
the ipad
cp is computer programming
## [06:00]
yeah yeah i mean we are going to start
okay uh where you will find all of these on my youtube channel so uh let's focus on the class now
there's one journey video that has there so then check it out sometime
okay i think you're able to see the screen
okay so we had almost concluded two pointers so were you guys able to solve the questions
um the homework questions that i've given there is another question which i was which is again an
## [06:30]
important question i would write down this question here that is container with most water
uh i i this is like very similar to the trapping rainwater problem actually this is easier than
the strapping rainwater problem so that's the reason i didn't cover it but if you like want me
to cover it uh let me know okay uh but let's now move on with the bitwise manipulation if
sometime later you feel you are having issues uh with any of the problems that you have
solved related to the topics that you've already covered we will come back to it and we will
see how it goes right cool so now let's start with bitwise manipulation so i will
start on the very basics right as much as i can and then we will solve our actual problems like
medium problems uh those are actually asked in interviews right so let's see uh so okay so first
## [07:00]
of all you will start with the very basics and start with the truth table right because knowing
the truth tables of these operators are very important okay so there are four things that you
need to learn one is the and then there is the or the other thing is the not or the nor or whatever
it is not and another thing is this right i will go to this quickly because i'm very sure you're
aware of these things you have done it in uh probably electronics uh lab or electronics class
because that's where ideally these things are taught right but this is like very similar to your bits
so basically if i want to draw so so i'm very sure that you guys are aware of truth table right so let me
like write down the truth table of and very quickly so let's say you're trying to uh so let's say there
## [07:30]
is there are zero zero zero ones one zero and one one right so if you're trying to like perform
an and operation between two bits which are okay another thing when you when you have a zero right
we call this an uh zero bit right and when you have one we call this a sed bit this can also be an
unsaid bit so throughout the throughout the course of this class if i call a sed bit understand that
there is a one at that particular position right okay now another thing let's say we all know right any
decimal number can be presented in binary for example if the number is five its corresponding
binary presentation is 101 right and uh i mean for let's say seven right it is like one one one right
## [08:00]
so these things i'm very sure you guys are already there and there's a concept of lsb and rsb lsb is
least significant bit and msb is the most significant bit so the least significant bit always lies to the
left so always remember like this so lsb least significant bit is l and l of left so this is like more of a
memory eight right so this is your lsb and this is your msb right and again just like arrays your uh
bit number or the bit position always starts with zero so this is the zero bit this is the one bit
and this is the second bit for example let's say if i have a number let's say i want to say 15 right
so 15 will be one one one one so this will be the zero bit this will be the one bit this will be the
## [08:30]
second bit and this will be the third bit this is your msb zero bit is the msb uh lsb and the
third bit is the lsb uh sorry mc right there is the most significant bit now why do i call
uh the leftmost bit as the least significant bit and the rightmost bit as the most significant bit you might
have a question right the answer is very simple for example let's say this is 101 okay so if you
change this value right or let's say let's let's consider like this okay let's uh yeah so let's say
that uh we have let's let's have four okay and let's say 100 okay so now you can pad this with any
## [09:00]
number of zeros this you know right i mean let's say you can write this for also as zero zero zero zero zero
one zero zero i mean this doesn't matter because uh i mean anything at the zeros at the start right
at the start it's not going to matter because uh we are going to ideally consider this 100 right because
zero has no value right similar to like a decimal number representation okay so let's say now if
you change so in this case let's say if you have a hundred right if you change this lsb from a zero to
one because i believe in binary you have two options right either to change the zero to one or one to zero
so this becomes your one zero one so your number effectively so one zero one is five so your number
## [09:30]
effectively increased by just one right but let's say our zero one zero zero and you change the zero to one
right so the number becomes one one zero zero which is like i guess uh if i'm not wrong this should be
uh eleven or twelve or something right so the number increases by a lot so that is why you see
you change the bits towards the right your number increases by a significant amount right and if you
change the bits towards the left your number doesn't increase or decrease by a lot right so that
is why this concept of lsb and msb comes into picture but like going forward you would understand
this is not a very important thing okay another thing when we say that your int is of four bits
## [10:00]
or the size of an int is four bytes sorry so we know that one byte is equals to eight bits so therefore
for an integer we have four bytes so 32 bits now if i want to represent let's say five let's say we
want to represent five let's take a better example let's say we want to represent ten so what is the
binary presentation of ten the main representation of ten should be thousand thousand one one zero one zero
this should be the uh by representation of ten right so how the computer so let's say this ten where
is this ten store for example we do something like int a equals to ten right this is what we generally do
right so how the computer because computer understands everything binary it will everything will be stored
## [10:30]
in binary so the way the computer store will store it would be so this would be the 0th bit right this
would be the 1th bit this would be the second bit this would be the third bit fourth bit fifth bit
sixth bit so on till 31st bit why 31st because you know that this number this a is of type integer
and integer has four bytes and one byte we know is eight bits therefore four bytes is 32 bits right
therefore this number in a equals to 10 this a in computer memory would be stored as
one zero one zero and the rest all would be padded with zeros understood now i showed you one concept
## [11:00]
right the concept of int max in c plus plus or in java integer dot uh max value or something like this
right in java so this was done uh when we used to we wanted to find a minimum of a number and we wanted
to set the variable to the maximum integer number that is possible right so what is what do you think
would be the value of an integer variable it's very simple so let's say you have 31 bits all the way to
zero zero a bit so all in all the bits in all the positions it will have a set bit right so this
exactly so if you have all the set bits right you would get exactly this value integer dot max value
which is somewhere around i am not sure it's like a pretty big value but you can find it by using this
## [11:30]
formula 3 by 31 minus 1 right cool i think these are very basic stuff so i'm not spending a lot of
time to comment so now let's come back to this and cut to table so whenever we are ending two bits
right so for example let's say you can say i want to and five and seven so let's say you you have
a variable int a equals to 10 and b equals to let's say seven and you want to print the output of
a and b right so ideally what will happen is ideally what will happen is you are trying to do a
ten and seven operation right so your a would be converted to one zero one zero and your b would
## [12:00]
be converted to uh one one one and zero and now you're trying to perform an and operation now zero
and one like what is the output so basically for every bit we will perform the end operation right
so what is the perform what is the result output of zero and one or one and one this we will get
on the truth table so this truth table you have to remember right this is you have to something
you have to remember so and says that if you have a zero bit if you have two zeros right and you
try to try to end it the output will be zero if you have zero and a one again your output will be
zero if you have one and zero again your output will be zero only if you have two ones then
only your output would be one right so the key takeaway the key takeaway for and is only if
## [12:30]
both the bits these are very important concepts by the way this looks very simple as of now but we
are going to learn some tricks uh just like a few minutes from now on and these tricks will come
into picture right because truth table i'm very sure you already know but this takeaways are very
important right so only if both the bits are set or one then only the resultant output would be a
said bit else it would be a zero this is the key takeaway from and right so now coming back
we will see okay zero and one is zero right one and one this would be one more zero and one again
## [13:00]
zero one and zero is again zero now this is this is your result when you add a and b so zero zero one
zero in binary is in decimal decimal it's basically two so if you s out a and b ten and seven it will
give you the decimal representation two right similarly similarly if you want to do s out a or b sorry a or b
this is the operator let me if you want to do a or b so what will likely happen is here a is one zero one
zero b is we're padding this with zero right zero and one one one right again you have to like follow
## [13:30]
the truth table for this now let's look at the two table for all right so all says that if you have
both zeros in that case it is a zero it's a second yeah if you have both zeros right your result is
zero right if you have zero and one your output is one if you have one and zero output is one and one
and one your output is one so the key takeaway here the key takeaway from this table is that if you have
any of the bit any of any one of the bit has a set bit or a one bit then the result is one or a set bit
## [14:00]
right so for and again so and if any of the bit is a zero then the resultant output would be a zero for
or if any of the bit is a one the resultant output would be a one so taking advantage of that you can
say okay one and one or zero is one this is one and one or one is one one or zero is one and one or
zero is one so this would be basically uh your uh this would be basically 15 right so a or b b
will give you 50 right not is very simple there is nothing much to learn about not and one one thing
## [14:30]
and and or these operators are by operators means that you need two numbers to perform an and operation
two or more numbers right you need two numbers to perform an and or operation uh otherwise it makes
no sense right but not is a unity operator and or binary operators why binary because you need two
numbers to perform an operation not is an unity operator because not simply says that if you have a
zero you flip that bit to one and if you have one you flip that bit to zero so for example if you want
to do not five this will basically your five is one zero one you just flip the bit
so uh so one would be outputted as zero zero would be outputted as one and one would be outputted to
## [15:00]
zero so this will give you not five but give you two okay so this is and or not and now we will also
take a look at zor there is another operator that is represented by this a very important operator
right so let's say now we want to zor five and let's say ten okay so let's say int a is equals to
five and b is equals to ten and we want to do a zor b and print the answer so let's write the binary
representation for five so it is zero one zero one and for ten it is one zero one zero so we have to follow
the two tables for that so for zor it is zero zero again zor is a binary operator only not is a unity operator
zero zero zero zero one one zero and one one right so zero zero so zor says that if both the bits are
## [15:30]
same then only it will be a one okay sorry if both the bits are same then it will be a zero right
but if the both the bits are different then only it will be a one it is it is slightly different
once again if both the bits if both the bits are the same right then your output is zero then your
resulting bit is zero but if you have different bits then your output is one so for example ones or zero it
is says that both the bits are different so the output is one zeros are one different bits so the output is
## [16:00]
one ones or zero different bits so the output is one ones or zero again there's different bits it is
output is one right so let's say this was zero let's say you are drawing five and eight right in that case
zero and zero in this case it would have been zero or let's say both have been one so in that case
this would have been one this would have been zero as well right because both the bits are different
so the key takeaway is if i have to sum it up and or and zor not i mean it's very simple so i'm not
getting there so for and i can say that if uh if one of the bit is a zero the result is result bit is
## [16:30]
zero if one of the bit is one or set result is one we don't care about anything this is the way to
remember it and if both bits are same result is zero result bit is zero else result is result bit is
one send it out let's take a quick poll and these are pretty easy things but still let's take a quick
## [17:00]
good now we will constant so let's say we have a number let's say the number is uh
eight or let's say seven let's take six let's say right now so the six is represented as one one zero
right or uh okay so okay let's let's let's let's take a better example let's take the number one right
## [17:30]
so let's say int a equals to one right because you would be using it a lot okay so just you know the
chat here so now uh there's a concept of left shift and right shift this is what i'm exactly
going to it's very simple concept just need to understand this so you see one how one is represented
so one is represented if you if there's an integer so this is 71 and all the way down to zero zero a bit
and you have one and rest all are zeros right so if you do something like in a left shift left shift one
## [18:00]
right this is the operator this is your operator two is the two less than equals two this
constitutes a left shift operator right so if you do a left shift left shift one basically what happens
is your one as it says is left shifted to this position so your number id becomes so you're 31
and you have these bits this is one this is zero so now you have one here and the rest as it is
the rest as it is right similarly let's say you have a number a equals to 10 okay and you want
to right shift it by one position right so this means that you want to right shift right
and this is the number of positions you want to right shift so again this is 31 and all the way
## [18:30]
down to one and zero right so for 10 i think you have got uh you have something like one zero one zero
right so ideally what will happen is the number and the lsb that is in case of a right shift the lsb
drops one position to the right and everything else shifts to the right so what id will happen now is
this is 31 position all the way down to three two one zero so you have this bit will shift one position
to the right this bit this zero bit the second position bit will come here so it will be zero this will come
here so that will be one and all the rest would be paired with zero right so when you do a right
## [19:00]
shift right here one this is like one zero one so you have one you had one zero one zero now you have
one zero one right now when you have when you let's say now again let us take an example for uh
uh let's say a is value is seven right so we have like 31 and all the way down to three two one zero
right so for seven your binary presentation is what one one one and rest are all zeros right
so if you are trying to do a left shift of this sorry this is right shift right we have to do left
## [19:30]
so a left shift left shift one what happens is as the name suggests each of these bits shift to one
right so let's say this zero will now drop will drop off right and so basically your this bit will come
here so your four three two one zero so this zero will come to four this one will come here right
this one will come here this one will come here right and it will be paired with zero at the end
right so now this id will become your so so you had zero one one one now it will be one one one zero
## [20:00]
which represents 14 this was set so when you do a uh left a equals to seven and basically when you do seven
left shift left shift one you'll get 14 and let's say when you have five right shift sorry 10 right
shift right shift one you get five right so is this thing clear about the concept of left shift and
right so left shift is very easy all you need to do is whenever you're doing a left shift right
this msb drops off and all the bits are being shifted one position to the left and this lsb is
paired with a zero right in case of a right shift what happens is this your lsb's last bit the least
## [20:30]
significant bit the zero bit drops off and all the bits are shifted to the right and this bit is
parallel with a zero just the odds right cool so any questions so far this is an important concept
we would be doing this a lot less shift and right here clear right you are not feeling lost because
these are very basic if you don't understand this okay uh how many ones how many of you want me to
repeat let's take a quick poll if it's greater than 85 then i'm good
## [21:00]
if i have a equals to 10 and decide okay let's take that in the case it solves it out let's say
a equals to 10 right and i am doing something like in result equals to a right shift right
shift what what happens right so we have to bring this up so let's take you can take a look at what
is the binary presentation of 10 so let's have three two one and zero these are the bit positions
right so 10 is basically your one zero one zero if i'm not wrong right and all are added with zeros
right so what happens you are shifting this a that is one zero one zero by one position to the right
so what happens what happens this is three this is two this is one and this is so what happens is this
## [21:30]
zero would fall off to the right because just think it logically you're shifting every bit by one to
the right so this was this zero would drop off and this one this one would come here the zero would
come here and this one would come here and your left with these are all zeros so this anyway would get
shifted so this will all be zero so therefore this would print five right because one zero one
so widely if you are a bit clever enough or if you have observed things closely
## [22:00]
yeah exactly a left shift left shift two will also work similarly for example now let's say you want to
do a left shift left shift two right so here this is like a which is value as a is 10 now this is let's
say your uh okay so your a was 10 right okay now this is a right and now your a is let's say let's take a
better example let's take an example of a equals to eight okay and we want to left shift it by let's say two okay
so uh what happens is let's say what is it so let's write a first so this is like three two one and zero
so your eight is basically one zero zero zero right so this is your a and everything is zero
## [22:30]
now let's first shift by one position first let's do a right shift one first and let's see what happens
so 31 all the way down to three two one and zero so if you're shifting it by right what happens is
this zero falls off this zero falls off so this zero comes here this zero comes here this one comes here
right and all will be parted with zeros because anyway you're shifting it right so what do you get
you get a one zero zero which is five so here it was not five it is four right four this was eight
okay now let us shift again let us shift again so this is 31 this is let's say three two one zero now what
## [23:00]
we have we have a one zero zero because a left shift one we've already done that right shift by one now
we have to again right shift it right because we are doing a left shift two okay this is a left shift
right shift two sorry not left and these are all zeros so what happens what happens your zero the zero
falls off right the zero falls off and your zero comes here and your one comes here and the rest are
all zero so this is exactly two right so what is happening over here is every time every time you do a
right shift by one position this is effectively doing a by two so let's say if you're doing a
## [23:30]
you are doing a right shift two that means you're dividing it by a by two into two just see your a
was eight and you do and did a right shift by one it became four and you again did a right shift by one
it became two simple enough this is an observation similarly if you are doing a left shift left shift
one right so let's say your a was eight right so let's say your a was eight right now i will write
it very quickly so a eight is one zero zero zero if you're left shifting it by one what ideally will happen is
then one would shift here right so this will be one and this will be zero so this is ideally nothing
## [24:00]
but 16. so you see a left shift one is nothing but a into two this is the formula similarly if you do
again a left shift so that is basically we're trying to say that if is this is a into two into two
so if you see one if you like left shift it twice this will be one zero zero zero zero zero zero this
so this is basically a hack or this is basically a formula you can keep in mind
that when we're trying to do uh a right shift one right it is idly it is ideally doing a divide by two and
whenever you're trying to do a left shift one it is basically trying to do a into two
## [24:30]
okay so the interviewer would sometimes ask you the trick questions in interviews that hey
without using a division operator multiply eight by two right or without using a multiplication
operator uh sorry without using a multiplication operator multiply a number by two or without using
a division operator uh uh divided number by two then you have to use this left shift and the right
shift logic and why it is happening it is very simple so you know you have to go back to that binary to
decimal representation uh binary decimal conversion right so if you see let's see what eight was
eight it was eight right so a is represented by one zero zero right so now let's take this case
where we are shifting a by one position so now ideally what happens is this was your zero position
## [25:00]
this is the one position this is the second position and this is the third position that's
all zero so you're not considering that so it is calculated as two to the power zero plus uh
sorry zero into two to the power zero plus zero into two to the power one plus zero into two to the power
two plus one into two to the power three but three is the position bit position and one is the bit right so this will
idly come into one into eight is equal to eight rest are all zeros this is how it is happening right so
now if you're left shifting it by one now what happens is this becomes this becomes your fourth bit
and these are all three two one zero so these are all parallel with zeros so now ideally what is
happening is this all are zeros right so this is like zero into two to the power zero plus zero into
## [25:30]
two to the power one plus zero into two to the power two zero into two to the power three and one into
two to the power four so now what is happening is this this this part is the same right this part is the
same but ideally what is making the difference is instead of two to the power three you are now
having two to the power four so that is why you see you are basically doing into two similarly for a division operator if you
would have been doing so if a was eight and you were doing a right shift one then this would have
been converted to what one zero zero right so instead of one into two to the power three this would have
been one into two to the power two which would have given you a value four so that is why when you're
doing a left shift when you're doing a left shift that means one that means what you're taking the
## [26:00]
most significant bit or taking the one you're taking the one the most significant bit one to its
right position as a result your number is increasing and it's increasing by two similarly if you're doing a
right shift right shift means what you are shifting all the bits and you're shifting the most
significant bit to one position to its right that means what if you're shifting one so from here to here the corresponding power
would decrease because this two is basically what your position of that particular bit and this would
decrease right because if your one is shifted from three to two your position decreases and as a result
your value decreases so don't complicate it too much i mean for understanding like think of it this way
but you want to use it as a formula just remember this whenever you're doing a right shift right shift
## [26:30]
one it is basically a divided by two if you're doing a left shift left shift one it is 82.
why it is happening you need to go back to the very basics that is the binary decimal conversion and you
will understand any doubts
no 5.5 won't be the output okay this is a good question the output would be 5. so let's say your
e equals to 5 right and your 101 okay and now let's say you want to do a right shift right shift one so
ideally according to you you are saying answer will be 2.5 okay so let's go back to the basics you
## [27:00]
will say int a equals to 5 and you want to say int result is equals to a by 2 right and s out result
now how the computer will treat it the computer will treat it like so computer doesn't understand
division operation it only understands bits right and it only understands the shifting of bits
internally computer does only like this they use bitwise operators and stuff right because division
is basically a luxury for computers like we understand it but computers doesn't because they
work with bits and there is no concept of division multiplication in bits right there is only
and or uh these things are there in bits right and or not these things computers understand
so now uh let's say a is 5 so it's 101 so now what will happen is you it is going to uh right
## [27:30]
shifted by one position right shifted by one position so this will become one zero right so what is one
zero one zero is two so output would be two that is why that is why when you now you will understand
that when you do int equals to five and you do a by two you get output as two and not 2.5 right if you
are taking this into float then it would have been 2.5 but again for float float float numbers things are
slightly complex like these things doesn't work like this because float numbers first of all floating
point numbers are represented in a binary in a very different way which is very complicated even
i don't know i read it in i think way back in my computer organization subjects if you're interested
## [28:00]
probably that would be there like how floating point numbers are represented in binary but you
need to don't need to worry about it we are only concerned about integer numbers and that is why
if i do a equals to five and i do a by two i always get the output two right and if you do that
right here by one you will also get the same thing is that correct is that clear kanishk similarly for 11
long is also the same in long is same so see for long the only difference is long
long is what 8 bytes so 8 bytes is basically what you are how many bits 8 into 8 64 bits so instead
of 31 this will start from 63 and all the way down to that's it because it can hold more numbers
## [28:30]
long can hold more numbers long can hold 8 bytes that is 64 bits since they start from 0 the last bit
will be 63 but interest 31 that's the only difference but intel longer basically say because these are
integral numbers right decimal numbers are works bit different don't don't we won't don't want to get
into that because it's it's stored in a different thing yeah right uh they are faster they are faster
than multiplication and division operations okay any questions feel free to put it down so we have
covered left shift right shift we have covered bitwise and we have covered the best basics now we are going
to cover a few important things we can proceed right i mean there's no point in meeting right now you have
## [29:00]
any questions cool yeah yeah cool okay now we'll come to the interesting part this was i feel all the
boring part because most of these things you guys know right now we have to do see some tricks these
tricks would be important for you guys to solve the question right so let's say that first trick trick
number one let's say that i have a number right given a number and these are not just tricks this some
companies might even ask you this question right given a number set the ith bit so input will be
## [29:30]
basically like let's say your number is 10 and it asks you to set let's say the i is equals to let's
say one so what it is asking for is do something such that a how it is represented in binary it is
represented as one zero one zero right this is the zero bit this is the one bit this is the second
bit and this is the third bit right so in this case it is saying that set the id bit in this case
the id bit is already set so the number won't change and the number would be outputted as it is
so the number would be outputted as 10 only the result would be 10. but what if i tell you to okay
## [30:00]
i tell you to set the second bit and again this indexing starts from zero right just like i guess so
what would be the output so what i'm effectively saying is set this bit to one and now therefore my result would be 14. so the question
is very simple right given a number set the height bit where your input is the number and your uh
is the position at which position you want to send the bit right so how can we do this okay
## [30:30]
two things we need to take care of right two things like we would basically use two tricks that
we learned to solve this one is first of all let's represent the number in binary first a is equal to
ten three two one and zero this is your one zero one zero and let's say i want to set this particular bit
if it is zero i have to change this one if it is one then also it will be one it will be unchanged
if it is already a one but if it is zero then it has to be flipped to one okay cool so in this case
since we have been asked to accept the uh second bit so we have to change it right okay cool so
## [31:00]
first of all we have to understand that if we can form a number if we can somehow form a number
right which has so this these are all 31 right so like i'm not writing the positions again you would
understand so if i can somehow form a number so these are all zeros these are all zeros right these
are all zeros so if i can somehow form a number which has since i want to set this particular bit
so if i can somehow form a number that is one that has a set bit at this particular position that has
a set bit at this particular position and all the other bits all the other bits are zeros all the
## [31:30]
other bits are zeros and and if i all these two numbers if i all these two numbers let's see what i
get so what does the truth table of horses that if you are so if you are ordering a particular if you
have two bits and any of the bit is one and any of the bit is one that invariably you would get a one
over here here we have formed a number such that in the ith bit the bit would always be one so that
means effectively when we all the number the original number a and the result number that we just
## [32:00]
created right now this is basically what you call a mask we will come to this data the number nature is
not an important but the number that we create will come across this a lot right right now but again
let's let's forget this and let's say the number that we created the magic number that we created
right so in that magic number we just said key i don't care about any of the bits but the ith bit has
to be one so what ideally happens is for sure we know that okay if it is zero and we audit with this
one it will be a one even if this bit would have been one this would have still been still being a
one it doesn't matter because this bit we have set to one and an all truth table says that any bit
## [32:30]
we so if there are two two bits and one of the bit is one then the result would be one for sure
okay so this position is taken care of now what about the other bits because we have to also make
sure also make sure that the other bits are as it is the other bits are unchanged because the question
says just set the i bit but for the other bits it should be the same so you have to also ensure
that so now when you have padded it with zero and you have padded the other bits of zero what
ideally happens is let's say other bits are zero like the positions at all the like all the positions
except the equation are all zeros for this newly formed this magic number right so now if you have a
## [33:00]
one if you have a one you will get a one if you have a zero you will get a zero so ideally what i'm trying
to say is since you're ordering it with a zero you would get the number you would get the bit as it
is as in the original number right since it is a zero because this doesn't matter so if it is zero
in the if there's a zero in the original number you will get a zero if it is a one you will get a one
similar so if you just want to add this up you want to check this out right so these are all zeros
so here it is a zero you will get a zero if it is zero it is a zero here all you will get all the zeros
here it is a one so you will get a one here it is a one so you will get a one here it is a zero right so what
## [33:30]
you're going to get is all the bits all the bits these bits right will have the same combination
again these bits will have the same combination if you just if you just match this with this so if you
basically match this with this this is same right and you match this with say this this is same the
only difference lies here so what we did was we created a number such that at that i bit we have a
one right and all the other bits are zero and we ordered so what what happened was that as a result
when we ought the the magic number that we created with the original number then the for all the other
## [34:00]
bits except the i bit it came as it is right exactly how we wanted and for that particular bit since
that magic number has a one bit one bit in the i bit it invariably that particular bit would be set
to one because i because we know that in or if you have any of the bits as one it would invariably be
set to one right so is this clear so far like what i just tried to explain but is there any doubt
like why is this working like we created a magic number right and we tried where the magic number says okay
## [34:30]
all the bits will be happy will be having zero only the i bit will be one
in my 100 is 4 so we can try with that but how do you or um yeah i will come to that how to make the
magic number okay so see again like few people are saying uh that they're not things are not here
see if you if you go back to the truth table of all right if you go back to the truth table of all
what does it say it says that if i have a one in any of the bit right so irrespective of whether you
## [35:00]
have a zero or one here it doesn't matter because invariably i will get a one so if i can somehow
have a bit which is one i'm sure sure that is one like i can i can be very sure that that but at the
bit at that particular index is a one irrespective of whatever is there in that other number whatever
bit is there at that particular position for the other number it will invariably be a one just
because i'm very sure that in my magic number the bit is one bit is a set bit at that particular
position now so that means that means if i have to set a particular bit if i have to set the i
bit i have to form a magic number such that in the i bit in the i bit the magic number contains a
## [35:30]
set bit so therefore irrespective of whether it contains a zero or one in the also this is the
original number this is my original number and this is my magic number right so the original
irrespective of whether it is zero or one bit in the original number it doesn't matter
because i know for a matter of fact that in my magic number there is a one in the i bit so
therefore the result and output the result will always be a set bit in the i bit now what about
the other bits what about the other bits right so in this case we have to ensure the other bits
remain unchanged so that is why you're saying that if we have all zeros in all the positions in all
## [36:00]
the positions except i for the magic number ideally what happens is when you're when you have a zero
right and you're in all right what happens is if you have a one in your original number you get a one
if you have a zero in your original number you get a zero so if you have a one you audit with zero you get a
one if you have a zero you audit with zero you get a zero right so that means what
that means that if you are ordering it with a zero you will get exactly the same bit in the original
number in your resulted number right so we have two things one we have two agendas one set the ith bit
and the second agenda is ensure that the other bits remain unchanged
## [36:30]
so how are we fulfilling these two agendas we are saying if we create a magic number where the ith bit is
set if the ith bit is set right in the magic number because if the ith bit is set in the magic number
we know for a matter of fact that that since it contains one irrespective of whether the original
number contains zero or one the output in that particular bit position is always going to be one
and the other agenda is that we have to ensure that the other bits remain unchanged now what does that
mean that means that if we have a zeroth bit in all the positions in the magic number except the ith bit
## [37:00]
right zero bit in all the positions in the magic number except the ith bit that essentially means
that if there is a one in the resultant number if there is a one so this is zero this was sure right
this was uh this zero is the magic number right so this is a zero so if there's a one we'll get a one
if it's a zero we'll get a zero so as it is whatever bit is there we get that but only for the ith bit
only for the i'd bit if it is a one if it is a one we are like we know for a matter of fact we are
going to create a magic number in such a way that it would be a one in the i'd bit irrespective of
## [37:30]
whether it is a zero or one we'll always get a one because we know that once we have a one in the
or the output is one i hope this release this is clear now okay next next thing is how do we create
the magic number but i'm sure this this should be clear right now right any any question
cool so now we know that let's say we have this magic number right equals to something right and what
we need to do is to set the id width and result is equals to my original number original number or
## [38:00]
magic number this is going to be my result right original number or magic number one small thing
which i forgot to mention i should have mentioned the beginning of the class we have a this is an or
this is an and this is a zor right zor toti is pretty much simple i'm not okay but you're also
seeing this operator right you're also seeing this operator two ands two ors don't confuse the two
because this is a logical operator which is used in if conditions while conditions for boolean values
## [38:30]
similarly for this like we have performed a lot of if and else problems right so these are logical
operators these are bitwise operators whenever you have one uh i don't know what to call it but
whenever one ampersand or one uh stick right so i don't know what you call it uh i think uh i don't
know what you call it anyway so basically this single or or this single and is basically a bitwise
and your double bar or double ampersand is your logical so don't confuse between the two so if you do instead of
doing writing like this if you do original number or our magic number this entire logic changes so you
will get an error because this logical operator is supposed to work with booleans right and you're
## [39:00]
not so this is not bitwise a bitwise operators is just one stick or one ampersand so yeah anyway
things are clear right yeah pipe or whatever is it yeah so now how do we form the magic number so what is
the magic number the magic number says that we need a one at ith position and we need all the other other
things should be zero okay so now now let's say we have this number one let's say we have this number
one which is at the zero position okay and all our zeros is 51 and let's say i want to set the i
## [39:30]
bit let's say i want to set the third bit i want to set the third bit so how does it look like right
now this is zero zero zero zero one okay so i have to set the third bit and all the other bits should be
zero that ideally means if i do one left shift three right if i shift one three positions to the right
if i worship one three positions to the right that means what i would get is 31 and these are all three
two one and zero right so these will all remain as zeros fine right but your one would be shifted one
## [40:00]
two three so your one would come here and these would all be padded to zeros so basically all you
need to do is you need to left shift one three three positions you have one three positions to the left
right and that will exactly give you one at that i th index and all the other indexes will automatically
be see your magic number will be equals to one left shift i that's it so your magic number is equals to
one left shift i and the result is original number or magic number is this thing clear
## [40:30]
yeah it's amazing it's bitwise is an amazing thing like it's i think one of the coolest thing in
algorithms like you can probably if you now go to your class right and you teach your friends these
things they have like you can very much you know take some again like yeah i mean they will find you
cool bitwise like if there are a lot of questions you would be able to solve using bitwise you would
come out as a cool programmer like i will teach you certain things uh which would also like code like
that it would make you really cool in class so yeah yeah yeah a lot of questions are coming don't
worry cool okay so we learned that if you want to set the id bit this is exactly what we want to do
## [41:00]
okay now in computer programming world this magic number is what you call a mask but we are going
to stick to the magic number term for today because it sounds cool but like any because if i'm telling
you this because when you will be reading to bitwise editorial you'll be coming across this term a lot
that is mask right they call it masking on mask but yeah i mean this max this magic number is basically
what they call mask that's it okay cool now this is one question that we solved that if you want to
set a particular bit right now what if let's solve this question
## [41:30]
um what if we want to unset a bit now we set a bit now we are going to unset a bit at a particular
position i now i'm going to go quickly because this is like a very similar to the last question so let's
say if there is like a one zero one zero one and let's say you want to unset the second bit so this
should be one zero zero zero one right similarly let's say if you want to unset the first bit then
your output would have been the same because anyway this bit is anyway this bit of bit was zero so it
would continue to be the same how do you do that so basically what you need to do is it's pretty
## [42:00]
simple like i i i want you guys to like uh understand this this is going to be very simple so see let's
take this number okay so let's say one zero one zero and one and let's say i want to unset this
particular bit okay so now if i want to unset a bit if i want to unset a bit that means what that
means i need to ensure that okay so if i want to answer a bit that means that this particular bit
should be zero so if it's already a zero it would be a zero if there's a one it should be zero right
## [42:30]
the rest will continue to be the same so if there's a one it should be a one if there's a zero it should
be a zero if there's a zero it should be zero it should be one it should be on right okay first let's
focus first let's focus on this particular bit because this is the bit where we have to so this is
your this is your original number right original number and this is your result right so first let's
focus on this bit because this is the bit which we want to change rest unchanged so now if i have to
## [43:00]
unset this bit i have to i need a zero here so we go back to the and truth table similarly in or when
we said that if we have a one invariably the result in output is going to be a one similarly what does
and say and says if you go back to the and truth table you go back to the and truth table or what was
all saying if you have a one the output would invariably be one similarly and we're saying
that if you have a zero your output is invariably going to be zero and we're going to leverage this
same concept so in the magic number in the magic number that we are trying to build or we will build
## [43:30]
right you will have a zero stationed here
you'll have a zero stationed here that would ideally mean that irrespective of whether the bit in the
original number is a one or zero you don't care you would get a zero here right this is sorted what
about the other numbers what about this what about the other bits right because you need to get these
bits as it is these should be ones these should be filled with ones make sense because and says
## [44:00]
according to ans logic if you have a one here right if let's say you in this magic number this bit is
one right so if you have one here you would get one and if you have a zero here you will get a zero
because since in the magic number you have a one now it doesn't depend on your magic number
what would be the output of the resultant number at that particular position because anyway it is
one so if it is zero you will get a zero if it is one we'll get a one very simple so your output
here at these bits will depend on your original number so that is why you're setting your bits
## [44:30]
at the magic numbers you're setting the bits of magic numbers at all the other indices as one
similarly as if you were doing it not you're setting to zero because if you're setting to zero it
doesn't matter on the magic numbers which it depends on the original numbers bits but in the i'th position
where you want to change we would have a zero because we know that hey if we have a zero and
if we perform a logical uh a bitwise and operations we know we are going to get that's for sure that's
for sure so again we will create a magic number and this magic number what it will contain it will
contain a zero at the i position and all the other positions would be filled with ones right and then
our result would be a result would be the original number right and your magic number this would give
## [45:00]
you your design how do you create this magic number which has a zero it has a zero at the at the middle
and all are filled with ones this is like this is id complex this is not easy to create this magic
number or not very complex as well so in order to create this magic number first of all always remember
that we always play around with ones whenever we want to create this magic numbers right always
remember that there would be some there would be a one involved and there would be some left shifting
involved right you will solve more problems and that will make things more clear for you but these
## [45:30]
two things would always be there whenever you want to create a mask or a magic number always remember one
would be there left shifting would be there right because why because you want to take a one at that
particular position at the eye position and that's why the left in left index left shift is very
important right so idly i need a zero here i need a zero here and rest are all should be ones so
let's say this is the third bit where i want to insert a zero but let's not bother about the zero right
now and let's say okay let me shift one by three positions so that would give me just we just did
it right we just did in the previous problem so that would give me a one and all the other positions would be zero
so if i do a one left shift three or a one one left shift three i'm left with this this number
## [46:00]
right now if i do a not operation on this like basically what i'm trying to say one left shift
three and a not operation what does the not operation does it flips all the individual bits
then i get exactly what i want then i get a one at all the other positions and i get a zero at the
i-th position so what i'm trying to say is my magic number my magic number would be equals to not of
one left shift my eye so what i'm first doing is i'm putting a one this is this we already know this
you have already learned right in the previous problem so what we did we put a one we created a
## [46:30]
number such that there's a one at the i-th index and all the numbers all the other bits are zero
but what we need we need zero at that index zero at that index and all the bits should be one so
that's why we just did a complement we just did a not operator and that will give us the magic number
and once we have the magic number we do a same planned operation and that will unset a bit at a
particular position is this clear it's not really negate it's it's it's it's uh it's a complement or it's
it's using a not operator don't call it negate let's take a quick explanation let's take a quick poll
## [47:00]
bitwise again this is the most one of the most coolest things i'm not sure a lot of dsa courses
didn't cover it but yeah this is one of the coolest and favorite topics of me
okay now this is clear if this is clear we have set a bit unset a bit now this question is slightly
easier this is the tip number three or the question number three whichever way you want to take it
check if a bit the i bit sorry if i bit
is set or not so basically what it is saying is previously what you were doing yes we are saying
## [47:30]
key forcefully set the bit at the i position forcefully unset the bit at the i position now we are just
thinking just check what does the i bit contain does it contain a said bit or it not means as it contains
a zero bit so for example if the number is something like one zero one zero one you are saying okay
just tell me okay what is the second bit so in this case the output would be one okay so how can we check
this so for these type of questions we know that the i bit is the one we care about right i bit is the one we care about
## [48:00]
so if we can form a number if we can form a magic number which has a one here which has a one here
that means what and if i and it if i and it okay that means that if there's a one here if there's a
one in the original number if there's a one so again magic number will contain one that is for
sure in the i-th index that is for sure okay so now here if you have a one we will know we will get a one
## [48:30]
here if we have a zero we will get a zero so what i can understand is since this one in the magic
number at this particular i think this is fixed what whatever bit will come here will directly
depend on the whatever bit is there in the original number this is how we are leveraging right now if
we have zeros in the other positions and we are ending it then invariably we know since it is we are
ending with zeros this all would be zeros right this all would be zeros okay so now how do we understand
that this this this part is clear right so now we have to understand that whether it's a set bit or
## [49:00]
an unset bit at the i-th position so let's take an example where this is an unset bit okay we will
form this later we'll take two examples one is this where you have to find this bit and other
example being which we just saw again so this is the original number this is the original number
this is the original number and if you form the magic number right or the mask just as i mentioned that
in here you will have a one and the rest would be zeros now if you end it what happens you end it
you know that the position the bit here bit here will depend on whatever is there here because if
## [49:30]
there's a zero here you will get a zero here if there's a one here you will get a one here simply
because you have set up it as one in your magic number so it all depends on the original numbers
so here it is a zero so we'll get a zero okay so this depends on your original number this i
index bit but the bit in all the other indexes all the other indices bearing on i or apart from i
will have zero that won't depend on the original number why because you have zeros in the magic number at all the
other positions and we know in and according to the logic of and or the truth table of and if you have
a zero like close your eyes and know that it is going to be just like you know you close your eyes
if you have one and any of the bits just close your eyes and you answer what you want you don't have
## [50:00]
to depend on the other number at all the other bit at all right other bit at all similarly you have
a zero here so for sure you know that yeah this is going to be a zero so now what you can conclude
you can conclude that and what does this mean what does this mean this ideally means zero
right so you can see that if the is weight is zero my original and magic
Thank you.
## [50:30]
Thank you.
## [51:00]
So in this case, what happens is, this will always be 0, the non-ith bits, because you
## [51:30]
have a 0, right, you're ending it, right, but this will give you a 1, because this is
1, the original number of bits is 1.
So therefore, you get some value, which is a non-zero value, which is a non-zero value.
So can I come to this conclusion that if my original number and my magic number is equals
equals to 0, that means, i-th bit, i-th bit is 0, right, else, the original number and
magic number is something non-zero, I mean, obviously, if it is not equal to 0, else part
## [52:00]
would be something non-zero, then I can say that the i-th bit is the set bit, is exactly
what it is, right, and how can you form the magic number?
The magic number is very simple, we have, like, done it a lot, you have to basically left shift
1, you have to basically left shift 1 to that i-th position, that is, that's it, it's that
simple.
So you have the magic number, which is basically your one left shift i, that will have 1 here,
and that's what you're doing with zeros, and now, you just run this piece of code where
you say, check it, if your original number and your magic number is equal to 0, you know,
i-th bit is set, else it is, it is a, sorry, i-th bit is a 0, else it is a set bit, or a
one bit, clear?
## [52:30]
You have to remember these things, I mean, this will come with a practice, but these are small
questions, and this would be, this would act as a tool to the bigger questions, okay, but
yeah, these are very basic things.
Let's check out the poll.
## [53:00]
Cool, 93% say it's clear.
Yeah, magic number.
So it's all about reading the magic number, and always remember, the magic number will be
created using two things, left shifting, and you have the number 1.
Start with 1, and left shift with that particular position, right?
Okay, now, next question.
So we have solved set a bit at i-th position, unset a bit at i-th position, check if the
i-th bit is set or not, right?
Now, let's solve this question.
Check, this is actually an interview question, like, you can, like, get asked in a couple of
interview, you know, placements, and all you can get asked this question.
## [53:30]
Check if a number is a power of 2.
How would you do this?
How would you solve this problem?
So, before this class, you would probably do something like, you know, while number by
2 is greater than 0 and stuff like that, right?
If number mod 2 is equal to 0, then it's not equal to 0, then you break or something like
that, right?
Or you basically, basically, what you try to do is you try to divide the number, right?
Keep on trying to divide the number by 2, right?
Till you get to 1.
So, basically, let's say if 2 to the power of 4 is 16, right?
So, you try dividing it by 2, 8, then you again divide by 2, 4, then 2, then 1.
## [54:00]
And you know that when you are doing this, when, like, when you are, like, dividing it,
and you eventually reach out to 1, right?
So, while n mod 2 is equals to equals 0, you keep on dividing it by 2, right?
And then, if you find here n equals to equals to 1, then you return true.
That, hey, this number is actually a power of 2, right?
And else, you return false.
Something like that, right?
And then, like, something like that, you do, right?
And you have a basic case, like, if n equals to equals to 1, return true, right?
## [54:30]
This is, because 2 to the power of 0 is 1, so that is why you have to return 2 for 1 is
1 as well, right?
So, this is, like, this is the way you would do it, right?
And this would be, like, since you're dividing it by 2 every time, so this would require your
log n of this 2 time complexity, right?
But what if you are asked, you are said, you cannot use the division operator.
So, what the interval will try to tell is, you cannot use the division operator.
And, yeah, so, you cannot use the division operator, right?
And you have to do it in constant time as well, because anyway, this comes
out to be O of log 2 n, right?
So, you can do it in O 1.
But we'll see about this later.
But mostly the interval, what you would point out is, you cannot use the division operator
## [55:00]
and solve this question.
So, how do you check whether the number is a power of 2 or not, okay?
So, to do that, let's understand or try to find some patterns that what is the power of 2.
So, let's write this.
2 to the power of 0, 2 to the power of 1, 2 to the power of 2, 2 to the power of 3, yeah, till that, okay?
So, let's say n.
n is power of 2.
So, this is 1.
Screen is shared, no?
Okay.
n is 1.
This is 2.
This is 4.
This is 8.
Okay?
## [55:30]
How does this represent in binary?
This is represented as 0, 0, 0, 1, 0, 0, 1, 0.
This is represented as...
## [56:00]
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
## [56:30]
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
This is represented as a power of 1.
Now, let us take a look at what is n minus 1.
Because these are all power of 2.
These are all powers of 2.
Let us take a look at what is n minus 1.
So, n minus 1 for this would be 0 in decimal.
I mean, this is decimal and this is binary, right?
So, this is 0.
2 minus 1 is 1.
4 minus 1 is 3.
And 8 minus 1 is 7.
So, we now convert it into the binary representation.
This is 0, 0, 0, 0, 0.
This is 0, 0, 1, 1.
And this is 0, 1, 1, 1.
Right?
So, now, let us say this is your n, right?
So, what is your n in this case?
So, for 2 to the power of 0.
Let us say for 2 to the power of 0.
Your n is 0, 0, 0, 1 in binary.
Right?
## [57:00]
And your n minus 1 is 0, 0, 0, 0 in binary.
Okay?
Similarly, this is for 2 to the power of 0.
Your n is 0, 0, 0, 1 in binary.
Right?
And your n minus 1 is 0, 0, 0, 0 in binary.
Okay?
Similarly, this is for 2 to the power of 0.
Similarly, for 2 to the power of 0.
Let us say for 2 to the power of 0.
Your n is 0, 0, 0, 1 in binary.
Right?
And your n minus 1 is 0, 0, 0, 0 in binary.
Okay?
Similarly, this is for 2 to the power of 0.
Similarly, for 2 to the power of 1.
Your n is what?
Your n is 0, 0, 1, 0 in binary.
And your n minus 1 is 0, 0, 0, 1 in binary.
Right?
Similarly, for 2 to the power of 2.
Your n is what?
Your n is 0, 1, 0, 0.
## [57:30]
And your n minus 1 in binary is 0, 0, 1, 1.
Right?
And let us also check for 2 to the power of 3.
1, 0, 0, 0.
And n minus 1 is 0, 1, 1, 1.
Okay?
So now if you and n and n minus 1.
What happens?
You get, this is 0.
So you see, all the bits are flip bits.
All the bits are flip bits.
So if there is a 0, there will always be a 1.
If there is a 0, there will always be a 1.
And if there is a 1, there will always be a 0.
So therefore, there will always be a 0 at any one of the positions.
So therefore, the answer would be 0.
Fairly simple.
Just check it out.
Because if your power of 2 always looks something like this.
## [58:00]
Right?
So 2, like let's say you have 2 to the power p.
Right?
So let's say what is 2 to the power 3?
power 2 is 1 0 0 right similarly what i'm trying to say is 2 to the power p would be 1 and followed
by p number of zeros right and you are so this is the power of 2 and what is and this if this is n
right if this is n what is n minus 1 that is basically nothing but 0 followed by these many
p number of ones right so ideally what i'm trying to say is when you and n and n minus 1 you will
always get 0 similarly for this also you see 0 1 is 0 0 1 is 0 1 0 0 0 similarly for this also you
## [58:30]
see 0 0 0 0 and this you will get this right so this as well 1 0 0 0 0 0 right so what i'm trying
to say is there is a property that whenever n is a power of 2 whenever n is a power of 2 n and n and
n minus 1 is always equal to 0. so therefore if you just do that if n and n minus 1 equals 0 you can
say that yes you can print that yes it is a power of 2 or you can return to whatever is it right if
you have a function return true else if else return false this is an important question is this clear
## [59:00]
so if n and n minus 1 is equal to equal to 0 that means it's a power of 2 else it's a non-zero value
it's a false
uh another question can we do n and 1 let's see let's see uh so let's say if you have one zero zero
right let's say this is the n is right and you do it with one so one is this right and these are zeros
so this is one okay this is zero zero zero zero yeah okay and let's also take some
## [59:30]
non-zero values which is not a power of two and do it with zero zero zero one what is that you get all zeros
okay what is what if we have this value uh is this a power of two one one zero zero is this a power
of two i don't think so right we are getting a zero here but i don't think one one zero zero is the
power of two one one zero zero is what eight i think it's 12 right 12 is not a power of two so it fails
## [60:00]
yeah i think it's 12 or 14 i guess or 30 uh what is one one zero zero zero one zero zero one nine
one zero one zero zero zero zero zero zero zero zero one one is 11 higher it's 12 right so 12 is not a power of two but you still get a zero right so yeah you cannot do that
yeah so so you get my point right whoever asked this question tc is almost uh o of one
why this tc is o of one because uh i mean uh i mean you can consider o of one you can consider
o of one because bitwise so computer will compile it will do optimizations
## [60:30]
cool understood we learned how many tricks we learned one two three four tricks already
so next time someone asks you that how do you check whether a number is a power of two
what you would do is you would simply say that if n and minus one is equal to zero and it's a power of
two just ask this question to your fellow classmates in the class see if they're able to come up with
the answer because check this i'm very sure a lot of teachers won't even know this as well in college
we do respect to teachers
three and four what was three i mean uh for the recap you can obviously check the lectures right
## [61:00]
i mean you have the recorded lectures uh that would be better uh because i've explained things
multiple times even if you have doubts after that we will see in the next class but i think that
would be better way to go but so far things up here let's take a quick poll
i showed you four examples not it and think this logical you know your n is always what your if
n is a power of two this is one so let's say two to the power p right so if you have a two to
the power p or n binary representation of two to the power p is always a one represented by p number
of zeros right and what is your two to the power p minus one it is always a zero represented by p
number of ones so when you end it what happens is you have a zeros here so you get all zeros here
## [61:30]
and you have one here sorry you have a zero here so you get zero here as well so therefore it will
come in zero so therefore if you do if you if you are ending to the power p and you are ending to
the power p minus one it will always be a zero that is the whole concept it's just an observation
nothing else okay we will have we have another trick more trick to learn and then we will see
whether we have more time right okay so now we will say simply flip the i'd bit that means that if
there's a number one zero one zero one one and i tell you i choose the this bit for you all i want to
## [62:00]
say is that if there's a one this should be one zero zero one one and let's say if this was like one
zero zero zero one one this is the bit i want you to flip then the answer would be one zero one zero one
one that's it so other bits unchanged that particular bit should be flipped so far we were setting
unsetting checking whether what is that what is there in the particular bit but now we are saying
you have to flip if it's a zero it should be a one if it's a one it should be zero
less of the bits remain the same how do we do it again like so far too you have understood that the
## [62:30]
magic number needs this thing there's a concept of magic number that we need to create you need to create
a magic number in such a way that you know that particular bit is flipped what is i mean
logically you should be thinking like this now you need to create a magic number in such a way that
that i-th bit is you know uh flipped and the other bits remain the same that's one point second is
what should you position at that i-th bit obviously it has to be a one right so your first point that
comes to your mind is we will just do a one left shift right and let us let us do something like
this so let's take this example one zero one zero one one and let's say this is what we are trying
to achieve right so now by far you know you need to create a magic number and the magic number is
usually created by doing some one left shift right so what i will do is i will have this magic
## [63:00]
number so this is a magic number and it's the original number so now i'm saying okay i have one here and when you
you do one left shift type you essentially have a zero the other indices this is one
yeah so you have a zero other indices now the question is so once you have formed the magic
number the question is the second question is what operator should i use or leverage such that such that
whatever is here gets flipped and whatever and the other bits stay as it is
## [63:30]
here comes sort of what does or say what does or say same bit zero different bit one okay so first
let's focus on the i-th bit we have we are saying the magic number has to be one i'm sure the magic
number is going to be one so if there's a one here as well it will output a zero in case in case if there
was a zero the bits would have been different so in that case the output would have been one so can
you understand this so there's a there's a one that means you're getting a zero because now one and
## [64:00]
ones are one is zero so that means your one is flipped to zero similarly if you had a zero here
instead of a one zeros or one is different bits one so zero is getting flipped to one so the first
challenge is solved that if your i bit is getting flipped by sorting with this magic number but this
magic number is nothing but one left one left shift now what about the other bits other bits need to be
unchanged so the other bit so now we found sure we know that the magic number will have zeros in the other bits so if you have a one in the original
number if you have a one in the original number this will come out to be one if you have a zero this will
come out to be zero so you can now just basis on these two examples you can see that hey okay since
## [64:30]
i have a zero since i have a zero in my magic number the output of my resultant number would always
depend on my original number and therefore in a way i can say that my original number remains unchanged
the bits in the original number apart from the position i remain unchanged but when it comes to one in the
i bit it will always get flipped because whenever i'm sorting it with or if it is a one in the original
number it will be zero and if it is a one if it's a zero it will be one but for the other positions
since it is zero so whatever is there here it will come here as well and that's the end of the story
so if i have to say if flip the bit of the i position i have to create the magic number which will
## [65:00]
be one left shift left shift i and then simply my result would be my original number
zor magic number that's it that's it clear yeah i will teach dp dp is one of my favorite topics
the introductory class i already teach dp by the way like i will tell you when you should go and check
it out which part is not here in the so basically what you're doing is you're trying to zor right
you're trying to zor and the property of zor says if you have two different if you have this
if you have same bit your output should be the bit should be zero and if the different bit output
## [65:30]
should be one so if i am fixing one here that idly means that if you have one here in the
original number it will be flipped to zero and if you have a zero here it will be flipped to one
just check out the truth table now and the rest bits are fixed to zero that means what that means
if you have one here it will be one if you have a zero here that means it will be zero so that's
also our challenge where we are saying the whatever bits in the other whatever bits in the original
number will be as it is only for the i-th bit it would get it that's how zor is coming in the picture
is this thing clear
okay cool last one concept last one concept let's say that
## [66:00]
we have two numbers which are same we have two numbers which are same and we try to zor it what
happens what does the zor say zor say i just told you same bit bit is zero different bit it is one
right so if you have two numbers then two number both the numbers are same and we are trying to zor it
that ideally means that in all the bits the bit representation is same right because the numbers
are same so all the bits are going to be same at this respective positions so therefore one zor one is
zero zero zero zero so it will get a zero so output is zero right so what i'm because simple right
zor says that if both the bits are same your output is zero right but result in bit is zero and if the number is same then the representation
## [66:30]
representation is going to be exactly the same so you get a zero zero zero zero what i'm trying to
say is a zor a is always zero this is the logic of zor right so whenever you have two numbers which are
the same the result output is going to be zero right here using this logic now solve this very famous question
give it an array give it an array give it an array where all the numbers
appear
## [67:00]
twice except one number
which appears once find the number find the number exactly a single number this is the question right
so given an array where all the numbers appear twice except one number find the number which appears
one so basically what i'm saying is that given an array two three four two three four five or output
should be five because two three four all appears twice but five appears once so how would you do
this so far what i've taught you would use the hash map and you would count the frequency you and uh
you would find a two and and so this would be like two will be two three will be two four will be two
## [67:30]
and your five would be one and you basically would traverse the hash map and check for the number
which appears once and you print it out so for that your time complexity would be on but your space
complexity would also be on now your interviewer will tell you time complexity is fine remove the space
complexity make it constant how would you do that you would use this logic that if you sort two numbers
it becomes zero so if you take the sort of the numbers of the array so you take the sort of the
numbers of the array what idly happens is two and two cancels out each other three and three will
cancel out each other four and four will cancel out each other will be led with five and that would
be the result so what i'm trying to say is you will have a result or you have the single number
## [68:00]
initialized to zero right because if you initialize to zero so that that would be helpful because the first
number then will set it for like that number itself so then you do for index from that array and your single number
zod equals to x and return a print single number so let's run this example two three three five two
that's it okay so now single number is initialized to zero so now single numbers or two will be
two so now our single number is two right now in the next it should be two or three then it should be
## [68:30]
two zort three zort three so now the three three is cancelled so you are left with two right because
these are three zero same now two zort five right and then single number two zort five zort two two
two is cancelled so you're left with five okay this question could also would have been given array
where all the numbers appear in multiples of two or appears even number of times appears even number of
times except one number which appears once then also the logic would have been the same
right because the pairs of numbers the same pair of numbers would have kept on cancelling each other
## [69:00]
and eventually you would have left with their odd number and that odd number is the second
next day we will solve two more important interesting questions single number two and single number three
uh these are easy questions basic questions those are actually medium level questions you actually asked
thanks so all clear all good i mean there's nothing much to add to this today's class uh we are good
because any of your 10 minutes so i don't think there's any point so yeah
## [69:30]
uh the homework would be to device homework with the device and uh play around with these tricks and the
questions that we solved today one homework i have i can give it to you there's a question sort of a
number in a range you can check this out question but anyway this is fine i mean even if you don't
do this question is fine the homework would be to revise before the next class that we're having
probably on friday or monday or whichever date because yeah i will let you know right based on my
schedule but still monday i'm a bit occupied after that i'm good so yeah so all i would say is we will
## [70:00]
solve few questions on bitwise manipulation next class and then i will give you homework but right now since you're
only covered the easy to easy stuff or the basic stuff i would say instead of solving questions
just revise whatever you have done and next class when i when i start taking the next class you
shouldn't be having doubts that hey what is this magic number how is this mask warming what is left
shape what is right shape no then it would be a problem so if you then ask me to go and like again
explain what a left shape or right shape or how to create this mask and all these things all these
tricks it would be a disturbance for the class so all i would suggest before the next class come
## [70:30]
and uh prepared and come uh like revise the class and revise whatever has been taught today and then
notes uh i have notes
um wait i will give a basic notes
this is what i prepared before the class okay by the way another important thing uh just sharing the
notes in the chats this is all what we like learned today and the code is also there uh one thing uh
## [71:00]
you guys have got the syllabus right i have prepared the syllabus a lot of you were looking for the
syllabus yeah session recording will be posted uh okay i i
yeah okay so uh have you guys got the syllabus
like how are we going to like we have prepared a syllabus that is we'll cover till what topics
we're going to cover in which week okay is it i think it's not uh okay i will ask uh anyone from
the team to uh like share the syllabus okay it will be so yeah yeah so it will be announced after
## [71:30]
this class okay we have prepared the syllabus so you can take a look that is attended syllabus and
that is what we're going to cover so we have already covered a few things so next class
will be on bitwise manipulation problems only two or three problems we will solve and then next
class onwards we will just follow the syllabus as it is cool chalo i think uh yeah we will have
dp and graphs i check the syllabus you would understand like one or two classes can be here
and there depending on the class progress but yeah cool i hope you learned a lot of new things so make
sure to play around with it and uh make sure to go and uh discuss it with your classmates and see how
much they know already and how much they don't it's a good opportunity to like be cool in front of
## [72:00]
the class uh because bitwise it's just like that anyway thank you so much guys we'll see you in the next
class till then stay safe and goodbye and don't worry all the classes will continue i'm sorry like this last
one week has been a bit epic for me so from monday i would be good and uh the classes will continue
my business right good uh bye take care
