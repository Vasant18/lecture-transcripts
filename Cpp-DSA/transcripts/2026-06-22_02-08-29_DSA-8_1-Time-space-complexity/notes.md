# DSA-8.1-Time-space-complexity

## [00:00]
and then let's see who wins so we said then we saw massive improvement now code is just taking six
seconds then we shifted it to rust now can we say it's beast the winner because his
again maybe no why because let's say mr beast is sitting around let's say mount everest
and turn me somewhere close to a volcano so because of a lot of heat the machine may not
## [00:30]
perform at its best right so we need to provide a similar environment to both of them let's say we
brought turn me to mount everest as well now his code is also taking six seconds
now can you guys see that this execution time that comparing these execution times
can be very misleading to figure out which idea is better yes
so this execution time is not a good parameter i can say this execution time
## [01:00]
is not a good parameter
to compare two ideas or algorithms you can say
what do you think what can be a better idea but it's not it's not a good parameter execution time
because it depends on a lot of external factors there are a lot of external factors involved
## [01:30]
can there be a better idea to compare two ideas or approaches can there be a better idea can you guys
tell me a better idea that what can be a good idea to compare to algorithms yes it is number of
iterations if you want to compare two algorithms number of iterations
is a better parameter is a better parameter to compare
two ideas
okay so now this brings us to big o time complexity this brings us to big o time complexity now what is big
## [02:00]
time complexity take it or let's say how we can find here for this for a written piece of code for
an algorithm how we can find the time complexity it is very closely tied with number of iterations
so as first step first step is to find number of iterations so i'll say find number of iterations
once you find number of iterations next step is to ignore or remove all the constants remove all the constants
## [02:30]
last step is to remove all lower contribution terms
or we can say lower ordered terms
we'll see some examples figure out how we can find the big o time complexity for a given code
## [03:00]
so first step is to find number of iterations okay so let's say we had some code we had some code written
and we saw some number of iterations in that came out to be n square plus 5n plus 600 let's take it 10n square
so number of iterations came out to be this much 10 n square plus 5n plus 600 now we have to find the big o
time complexity for this code for this code for this step one is find number of iterations done that is
done next step is ignore remove all the constants rest can you tell me what are the constants in this
## [03:30]
what are the constants in this this 10 is a constant this 5 is a constant this 600 is a constant right these
are constants so you remove all of them so you remove all of them you will be left with n square plus n
okay great the last step is to remove all lower contribution terms or you can say it is lower
ordered terms lower order terms yes if i ask you out of n square or n
which term will have a bigger contribution which term will be bigger n square will be bigger or n will be bigger
## [04:00]
which one will be bigger guys
yes n square will obviously bigger than n but you can argue with me you can say it's not necessary
because the graph for n will look something like this right graph for n square will look something like
this oh my god this would be like this
draw again this will be okay n square this will be n something like this right this is n square this is n
but you can say add
## [04:30]
uh at this point in this region n was bigger in this region n was bigger than n square i will draw
with different colors that will be much smooth here this is n square this will be n so if you see in the
majority of the part in this part n square is always bigger yes but in this region n is bigger n is bigger
n is bigger n is bigger so this region is what here n is just one n will be just one yes so think
## [05:00]
realistically let's say if i talk about it's a hot star in case of hot star let's say watching a world
cup match and n is equivalent of number of users number of users so guys number of users will be very
small or it can be very big value it can be a huge number it can be let's say five people are watching
40cr people are watching the match right so this number will be a lot bigger that means we are rest
assured yes in that case if n is so big if n is so big will this n square have any major
## [05:30]
contribution as compared to n square no it will not we can simply neglect this n and only keep the
highest term that is n square that is n square so we can see this code which had these many iterations
will have a time complexity of order of n square order of n square
right let's see some more examples okay let's see we have n cube plus five n plus okay n cube
## [06:00]
into log n plus n square into root n okay let's see if we have written a code and number of iterations
came out to be this it came out to be this first step is to count iterations we have figured out that
it is already given to us next step is to remove all the constants we remove all the constants we
remove all the five is the only constant okay now you remove all the lower contribution terms or we
can say only keep the highest contribution term only keep the highest contribution term okay guys is n
okay can i say n will not be the answer because this is better than n this is more than n is not the answer
## [06:30]
if we simplify this this will become n 2 plus 1 by 2 that will be 5 by 2 this is less than 3 so we have a better answer than this so again this is not the answer
out of n cube and n cube log n next which one is bigger which one is bigger which one is bigger is n cube
## [07:00]
bigger or n cube log n bigger yes n cube log n is bigger so we'll say this code will be order of
n cube log n cube log n so in general we can say i'll write a series for you so we have n square
we have n we have root n then we have a log n here yes and we have this constant now what is constant
let's say our code just do like this so number of iterations is always 100 let's say if i have a code like
## [07:30]
this for i equal to 1 i less than equal to 100 i plus plus and some basic work like printing is
so when you count number of iterations you will see a size instead of 100 iterations only
next we remove all the constants so remove all the constants so empty means order of one
because it is always constant it doesn't depend upon n so it is constant then we can have n cube
right and we can have two key power n right so this order is quite useful you can remember this order
## [08:00]
okay so you will major majorly see these two one more you can see that is n log n i'll add
n log n so n log n will be between n square and n n log n will be somewhat here okay we have one
more that is n root n or let's do one thing let's rearrange everything by ourselves let's say we have
2t power n then we have n square we have n we have n log n we have n root n okay then let's say we have
## [08:30]
log n root n and just order one just order one okay guys out of all these which will take the least
amount of time out of all this which one is smallest which one is smallest yes order one is smallest order
one is smallest then we have covered this the next smallest will be next smallest will be will it be n or
will it be log n or root n this will be log n this will be log n this will be log n next will be next will
## [09:00]
be root n this will be root n after this the next will be as it will be n this will be order of n next would be
because it will be n log n or n root n which will have the smaller value n log n after n root n
this will be n log n perfect this will be n log n why n log n because if you see they
both have n as common part so this is this we can cut we can compare log n with root n so log n is
## [09:30]
smaller so this wins this wins n log n then we have n root n okay then we will have n square
then we will have two to the power n you can add one more let's say we add n factorial so this will
come at the last order of n factorial this order you can remember a generic order that you can
## [10:00]
is this part somewhat against everyone okay so today we are not discussing a lot of examples of time and
space complexity okay now from the all upcoming classes in all upcoming classes whenever we solve a
problem there will be an analysis on time and space complexity okay so this topic will get stronger
with time but did you guys get a basic idea okay how did we how do we calculate you find number
of vitations you ignore all the constants then only keep the highest contribution term or you say
remove all the lower contribution terms or lower order terms okay now why we're doing all these
## [10:30]
steps so i'll share a detailed doc with you which you can read if you're interested okay but even if you know just this you should be good to go okay okay okay
so i think the time is already up it's going to be up right so we are left with space complexity part
so maybe we can cover this in the next class itself we'll do this in the next class we can leave it
okay so let's keep it here only for the next five minutes i'll take some doubts okay if you guys have
any doubts let me know we'll keep it in can you please the nested iteration once again okay sure i can do that
## [11:00]
so in case of necessary iterations what you can do is you can make this kind of table
you know i will start from one and go up till n so i'll read it okay i start one thing will two go
to two three and ten this is this point okay so i key value one t how this j will work how this j will
work you enter here j will go from one to n j will go from one to n so just in this case so this case
may how many iterations happened how many iterations happened in this case n iterations happened right
if you go from one to n this loop runs for n times there will be an iterations yes when i became two
## [11:30]
when i became two again you come here loop goes from one to n loop goes from one to n again again and
iterations yes now when i became three again same thing will happen till n again same thing will happen
so can we say for every i for every i n iterations happened n iterations happen for every i now to
find the final answer just add the values in this last column this will be n written how many times
n times so this is n square this is n this is n square okay yes if i ask you to find the time
## [12:00]
complexity of this code what would that be first find number of iteration that is n square you remove
all constants no constants are there remove all smaller terms no smaller terms are there so this is the
answer so answer will be order of n square order of n square what about this now same thing we're
doing when i was one you go from one to one one iteration happened i became two two iterations happened
i became three three iterations happened and so on when i became n you go from one to n n iterations
happened so if you sum all this you will get n into n plus one by two but if you write this in big o
## [12:30]
n into n plus one by two is equal to n square plus n divided by two so first you remove all the constants
then you remove the smallest term that is n this will be order of n square order of n square once
again okay i hope this makes sense position of n is lesser than the row
## [13:00]
lesser than the row is n to our n is same as n factorial only it is same as n factorial
can you give an example don't worry we'll do that in the upcoming classes it will be difficult to
explain it right now that how we can do it but yes we'll do that at the right time now a very
important question here right now when to write normal code versus optimized code okay so i'll give
you an example so i'll add the assignment also in the meanwhile so i'll open the assignments i'll open
so i'll give you an example so i'll give you an example so i'll give you an example i'll give you an example
## [13:30]
so i'll give you an example so i'll give you an example so i'll give you an example i'll give you an example
so i'll give you an example so i'll give you an example
so i'll give you an example so i'll give you an example so i'll give you an example so i'll give you an example
so i'll give you an example so i'll give you an example of the same example so i'll give you an example of the same example
now when to see we have to write the normal code or the optimized code how to check for that let's open
the first question again that is natural sum very simple problem it says we're given n we have to find
sum from one to n we know the formula it is n into n plus one by two right now you can argue what if we
## [14:00]
write a loop here can we write a loop to find the answer logically you can write it is correct
logically it is correct but will that code run in the time limit let's see time limit here is one
second because in one second how many iterations can you perform 10 to power 8 iterations yes okay
now if you see in the worst case scenario n can be as big as 10 to power 9 correct now if you use a
loop to find the answer to find the sum in that case this code will require 10 to power 9 iterations guys
## [14:30]
so will this code run within this time limit yes or no will this get accepted what do you think no this
will not give you accepted why because we can at most do 10 to power 8 iterations and if we use a
loop to find the sum this will take 10 to power 9 iterations hence it will cause a tle it will cause
a tle okay so this code will not work this code will not work the loop code will not work this will
give tle but if i ask you if n was 10 to power 7 or 10 to power 6 then we could have used the loop also
to find that but in this case we are enforced to apply that formula we are enforced to apply that formula
## [15:00]
let's see some other examples as well let's say we have count factors problem
here given the number n we have to count how many factors this number has so n is 10 to power 12 in
the worst case scenario again to count factors we need we write a loop usually from one to n if we do
that this will take 10 to power 12 iterations in the worst case scenario but how much we can do in one
second only 10 to power 8 so this will again give us a tle this will again give us a tle this will not work
## [15:30]
this will not work what we have to use guys what we have to use to count factors yes we have to apply
that square root optimization we have to apply that square root optimization because of that this will
take now 10 to power 6 iterations which is less than 10 to power 8 so this code will work the square root
code will work but the normal code will not work the normal code will not work does this make sense that
how do you think we can write root force or we have to optimize it you can just check this constraints the
constraints are super important and they give you a lot of hint q in which kind of time complexity you
## [16:00]
have to solve this problem we'll discuss about this more in the upcoming classes that i would decide
that but for the basic part this should be clear here if this number if number of iterations exceeds
for the worst case scenario you probably need to optimize it probably need to optimize it
it okay when extension name its name is page marker it is page marker page marker chrome extension
so what extension you can use this page marker
## [16:30]
so in some questions we had to do some of us do not worry we'll discuss this at the right time this is
not the right time for this but i will listen to this as well do not worry
i'm doing dsa but i have a doubt as you have said you'll find good questions and get to know how
questions are sufficient for that topic so christina first when i say don't chase for
she don't shuffle for that again and again first step that you understand what do what we have put in
the class if that part is then first you solve the assignments so from now on what i'm planning is
key you all will get some assignments today is saturday but usually we have classes on thursday right
so on thursday
## [17:00]
on thursday we have dsa class right at the same day you get some assignments
right so this is the bare minimum thing you have to do right this is the must do
so you must solve this assignment must do or it is like the bare minimum thing
okay what i'm planning with this is on sundays if you have solved this by sunday i can give you
extra lead code problems based on things we have covered lead code problems only which is what are
relevant to the things we have done right okay so this is like optional thing you can do this is the
## [17:30]
optional thing you can do right it's the optional thing you can do good to do
okay now instead of chasing sheets what can be a better thing you can do for yourself is to take
part in contest participate in contest now which contest to participate in i will recommend few
contests first one is highly recommend that is ad coder beginner contest
there's a platform so i'll just open that okay this is ad coder so if you see upcoming contest is now
## [18:00]
this today we have an ad coder contest from 5 30. so if you want to participate you can participate
here this is a good one to take part in it happens every saturday 5 30 pm okay then you can take part in
lead code contest as well lead code weekly by weekly and the last one i would recommend is code forces
only div 3 and before rounds as a beginner these will be the contest i would recommend so this
could be a good study to follow instead of solving random sheets you solve assignments understand that
## [18:30]
concepts in depth this is the must-do bare minimum if you're done with this then optional things you
can do is optional things you can do sunday share some lead code problems extra right and then you take
part in contest then you take part in contest when you start taking part in contest i will share some more
details but at least you start first then i will tell how to best utilize a contest how to best learn from
but first you start taking part in them okay last few doubts then will happen sports i will say it's
okay okay but i would recommend let's say if you have lesser time this is the priority order okay i'll
keep courses at the top yes so if you have less time first give time to courses then to add code then
## [19:00]
to lead code course if you want you can take part in course if you have time and want to practice more
then i'll show i'll share the notes with you don't worry what's will be shared so do we cover
it in detail manner so okay okay now the uh interesting part so what i can do is like i see people are
following courses in other languages as well people are following the course in other languages let's say
## [19:30]
they're doing in java some are doing in js some are doing let's say most of the time they're doing
c plus only okay so some classes may be little dependent on the language for example uh we have
stl stl is totally language dependent in java we have collections the same counterpart they are
pointers so these classes are quite language dependent right so what i'm planning is to provide the best
value to everyone so whatever is language dependent no i will cover that in the recorded fashion so i'll
provide you the recordings for str and pointers i will not do this live why because the java and
## [20:00]
j s people may not feel here at the same time if you're doing it in java or j s what i would
recommend is because you're following this in other language i can provide you resources i cannot make
a video for all the languages but i can provide you resources a doc from where you can read to cover
up this part in your corresponding language so stl will have like collections in java whatever the
counterpart learn in that language collections you need to learn point is that you will have address and
references memory management right you need to understand memory management in your language so i can share
resources but i can only record for only one single language so i'll record for c plus and i'll provide
## [20:30]
resources for the language does that work but this will all be done in recorded fashion in live session
we'll probably focus more on the language agnostic part which is more the dsa part okay this sunday test
so we have done a test recently last week so we have done uh this week right next week we will be
doing uh prefix sums we'll do prefix sums next week along with that prefix sums i'm planning to uh let's
say some more techniques like sliding into fear time so these two things will be done next week okay
## [21:00]
and the contest as i saw that on sundays most of you guys were not participating so i'll get back to
register only so we'll have contest on wednesdays only that is from 8 pm to 10 pm i think that gives you
the most amount of time to revise and prepare so our schedule will be like something like this uh next week
## [21:30]
next week on thursday we will have a class on prefix sums and sliding window
okay and on sunday i'll share some more lead code problems
## [22:00]
before this i'll share this tomorrow also
okay and then on wednesday you will have a contest
this week this is the next week
this week next week then we will have a contest
## [22:30]
i hope schedule makes sense to everyone do not worry this will be added to luma as well
i'm not sure how many of you know about luma so if you go to luma
we always keep that updated luma dot hundred school yes
so whatever the schedule you will find it here so we put it every week we update every week so you can
use this link to find the schedule you see the schedule
## [23:00]
okay i think we can wrap up guys please solve the assignments
problems i've added the questions okay if you face any difficulty let us know on the discord channel
there's there are some things that you might need to learn yourself okay for example i've shared about
vectors in the uh discord channel when you were starting with lead code maybe you will require vectors
or array list in java or let's say a dynamic array in your language to solve the last two problems
## [23:30]
okay so i would want to go a little out of comfort zone so because i don't want to spoon feed everything
try to go out of comparison and try to solve the last two as well
okay you may face some issues in the other problems also but yeah this will help you become
a better problem solver and improve your problem solving skills
okay with that let's call off i'll see you in the next class guys bye bye take care
## [24:00]
you
