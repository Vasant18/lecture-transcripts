# DSA 24 | Priority Queues - 3

## [00:00]
ini everyone, good evening
good evening, good evening
give me a couple of minutes, we'll start the class, I don't have the link here
## [00:30]
okay so yeah so this is going to be the last class before vacation so I would be next taking
## [01:00]
the class probably next to next Monday so there's going to be a two-week gap so in these
two weeks I would give you homework so first let me give you the homework
just give me one moment
## [01:30]
okay let me read a separate box for this
ok cool so I am listed
## [02:00]
okay just confirm if you are able to like open this sheet some of the problems you would see that we have already solved before so there's no harm you can go and revise those problems once again
## [02:30]
okay so I think there are 25 problems which is I think if you start solving in two weeks
it's going to be perfectly fine so 25 problems 14 days not even two problems a day right which
## [03:00]
I think should be pretty manageable and most of the problems have already solved before
this is one thing and second is you should be revised you should revise whatever problems
that you've learned so far all the problems that I've given is it's going to be like within
the within every within the scope of what I have thought so far so today's class is going
to be the last class I need so we will solve two more important problems and then we'll be done right so
again like feel free like again you all need to do is you basically need to solve these questions
uh try these questions to solve when you try to solve these questions on your own if you're unable
to then see the solution I would say yeah you try to give since you see I mean you have to cover 25 problems in 14 days right so
I mean it's just not even two problems a day so try to spend as much time as possible and try as hard as you can to solve a particular problem
## [03:30]
if there is you're not able to solve that problem in a day then try to see the solution and try to understand it and when I come back we'll see
uh like if like if facing problems we can then see that what can be fine if I want to pick that up so we'll see that right so any doubts
any doubts so far let me just take a quick poll
yeah last class on heaps yeah cool what is the doubt guys why are some 60 or maybe 30% says you don't understand
## [04:00]
no this is for everyone right okay um uh so the thing is ki uh for even for people uh who are into like the cohort 3
uh what I would suggest is use this time to like revise the lectures revise the topics that have
already been taught by me right so that you are you get caught up with the time and also you will see a
lot of these problems that are given for homework is already like is already been discussed in the class
right so in a way you would also be solving a couple of these questions right so feel free to mix and match
but again the first priority would be to go to the lectures if you have not gone to any of the lectures
## [04:30]
the first priority to vote would be to go to the lectures and once you're done with that then come back
and solve these problems eventually if you go to these lectures any way you will find out a couple of these problems
like half of the problems are already being solved in the class itself right for example if you see the tracking inverter problem or the missing
number or the first missing positive a lot of these problems are already solved in the class itself right most of these
problems are already solved in the class itself and that is why thinking about both you know I know a lot of
people are new like a lot of people might have not done in my previous classes so with that in mind I have
uh given you these problems so that it's it's not like something that can manage both the ends right so I have
kept both like both the things in mind and I've given some new problems as well so just to mix and match right
previous lectures can be found in the under the recording section like for that I mean for the recordings and all
## [05:00]
please uh feel free to ask the discord chats right uh like they would be the guys to help you out
another thing is I will quickly share the dss syllabus like what we will cover we will be covering once I
come back so you have a very bad stroke today so please pardon me on that so okay so I mean we have
spent a couple of times on heaps right so we are done till this part like after this class we are done
till this part all of these problems are done so all you have to do is you have to revise all of these
problems and and backtracking is also done right so maybe I will try to move backtracking up a bit here
## [05:30]
because this is till now we are done right you will see I think there's an heading missing and you will see
that later but now we will start from here once I come back we will start with my research with uh or
I think we will make most probable search we start with trees right so we'll spend some time on trees
right once we are done with trees we will be doing my research right and there will be one class on
tries which is not included here so we'll cover that and then we will completely focus one month each on
dynamic programming and graphs dynamic programming maybe three weeks we'll see how it goes how you
are able to catch up things right but definitely graphs it will take one month because there are a lot
there is a lot of things to cover in graphs like I was spending a lot of time on graphs right because
## [06:00]
this is one of the topics I know that a lot of people fear and I would take their fear away from
you so that's my concern so yeah DPN graphs this will take some while you can consider two months from
here like once you're once you're done with trees and once you're done with my research you can
consider this entire DPN graphs to be to be around two months so I'll be just looking at October
to complete this visa course right and then we'll see like if we have if you get if you have any extra
classes if you want to touch something else we'll see that right so cool any doubts or we can start
the class because any actually earlier today so I want to cover the two questions but yeah
## [06:30]
okay syllabus I have shared already just
there you go
no no you can continue with today's class not an issue Kumar and later on you can go and check the previous videos
like you have some idea about priority 2 right then you should you can stay and you know
uh what do you mean by some part of maximum meaning I mean and get you covered that right
cool
um okay then let's start the class size uh so we'll share the first problem with you
## [07:00]
so directly sharing from the code data auto usage iPad so
uh let me see what's the first one
okay so this problem says that you know you're given an array right of tasks right
and but each task is represented by the letters a to z okay and each task has a cooling time and this cooling time is
denoted by this factor n okay
now ideally what is being asked to do from you is that
so ideally the thing is see what let me talk a bit about this cooling time right so let's say this task a is happening right and there's a cooling time of two so you cannot let this task run
## [07:30]
till you have completed two units of time for example let us take this example uh not this example let's take this example right so let's say i have these tasks right and control the task it doesn't matter uh you can run the execute the task in any order but you have to like figure out that minimum number of intervals or the minimum number of times to complete the task that's what that's what you have to you know uh figure out what is exactly the minimum time required to complete all of these tasks so the thing is key you have this task a right so and you have to like uh complete uh so there's this task a right so now let's say that you execute task a and then you execute task b right now you again want to execute task a right
## [08:00]
you again want to execute task a right but you cannot because the cooling time is three that means you have to give task a a minimum time period to cool down and that time period minimum time period is three that is why you have to keep this this time frame that is the third time frame and the fourth unit of time as ideal because in this time frame you cannot have cannot execute either a neither b right because both are cooling down at this stage right so there are total nine tasks right there are total nine tasks in this example and there are two types of tasks one is a and one is b and for each type of the task so basically you cannot run it cannot run a specific type of task before it has cooled down so for example if i run task a right then i run it
## [08:30]
then i run then i cannot run task a again here because it is not cool down here right because it is three so you can only so when so this is time one right so you can again execute in the task a at time four right because you have used task a at time z1 that means you cannot can again execute task a at time four right so at time two you can execute task b and therefore you can again execute task b at time five two plus three is five right so therefore at times three and time four you have no task you cannot execute any task at all and therefore you are setting idle and now again the same process
## [09:00]
for the same reasons and now you execute task a here and you execute task b here and you're done
right so there are two things to consider here three things actually one is the total number of
tasks the total number of tasks is nine so you have to execute all the tasks right now each task is
categorized so there are two categories of task here one is task a and one is task b right and
if you if you run one category of task right you cannot run any other task for the same category
till that cooling down period so for example if you're running this first task which is of category
a then this other a task cannot be done before time 4 because the cooling period for each of
these categories is 4 so therefore when you run a you can again run the second day at time 4 right
## [09:30]
similarly for b and so on so you have to give the minimum number of times you have to order this
task in a such a way that the time taken to complete each of these tasks is minimum so this is the
question let me paste it down read to the question
ah okay okay so basically
see you are being given a list of tasks okay and the tasks are represented by some character let's
say a to z okay and now there are two things for these two things one is you shouldn't so
so there are six tasks okay let me take this example only there are there are in total six tasks okay
## [10:00]
now each task is characterized by some rules so understand that let's say there is there are six
tasks so out of them the tasks fall under category a and three tasks fall under category b okay so this
is what the question says now what to do is now the question also says is if you pick if you pick
any if you pick any task from category a let's say we pick the first task from category a okay so now
we have two tasks left from category a okay because all the tasks are running one okay but next in the next unit you cannot pick any task from a because
because a it has a cool every task every task category has a cool year of three three units so
## [10:30]
therefore when you picked a category a's category of task at unit one you cannot pick any other
category you cannot pick any other task of category a before unit four right you can only pick it when
the time is four before that you cannot pick right because it has a cool down so now what you do in
time two you pick b right but again b like the next category of task and let's say now we left it two so
b again can be picked at time five right because b also the cool down of three right so what you will do in this time uh three and four you won't do sorry
uh two three two three four right it has a cool down so if it is running here one two three okay okay
## [11:00]
got it so this id means you have to rest a for after so a runs at one right so you have to rest a for
three units of thing that means two three four so a can run at five right so a can rest at two a have
to rest at three and a have to rest at four so this is what the cooling period means it has to rest for
n periods of time so therefore a has to rest for two three and four and then it can run in at b similarly for b
b runs at unit time two so therefore it can it has to rest at time three it has to rest at time four it has to rest at time five and it can again run at six so what will
happen to these positions what will happen to three and four it will be idle right you cannot run any
## [11:30]
other task had there been some other category of tasks for example c you could have run that c in
this example you have three four categories of tasks so you you there is no need of you know sitting uh
idle and just if you can run some other category right but in this case you only have two categories so
it would be running um so we basically uh uh have to basically have to sit idle right now you're left
with one task of each category now again for the same reason a can run so you have to rest for
three minutes of time to six uh six seven eight a can again run at nine and b can again run at ten right so and the rest would be it would be sitting
idle like seven and eight you won't be doing anything right seven at eight you'll be sitting
## [12:00]
active now you are done so there is no task left therefore the total time the minimum time taken
to complete all of these tasks this is what you're doing so now if you go to the other example you
will find the same thing so let me pick another example right uh okay let me pick this example where
n is equals to one right so this is the case here we have a a category of task two b's category of
task is two then we have c whose category of task is one and then we have b right so total we have how many tasks
total we have 10 tasks one task sorry six us right a2 b2 c1 d1 right so now let us try to fix an order
## [12:30]
come up with an order so let's say we try to a here so a will have one now a has to rest because
n is equals to one right so a has to rest for one period of time so a has to rest for it cannot perform
at two it can again start performing i mean yeah running from three right so let us run a here let us
run b here so b again can run from four it cannot run at three because n equals to one right pulling period is
one then we run c and then we run then we run d as well right so c and d is done don't need it right
so now here c can c is not anymore there d is not anymore there so done so now at five i can either
## [13:00]
execute b i can execute a let me execute b right because we last executed at two so it can execute
now uh at five easily because the cooling period is one so b is done and then a a can execute here
because a last executed one cooling period was one so it can execute here right so the time taken the minimum
time would be six that's what we're returning is the question clear now i think this should be clear now
let me run a quick goal
so you have a very bad voice so just bear with me today as author so
## [13:30]
you can run a r3 any order any order works so if you run a r3 then you run c here that also works
you don't want to run b here c here d here that also works any order is fine but you have to make sure
that you get the minimum time you can also have an order like this right let's say i run a let's say
you want to find an order you want to finish all the tasks at one so then it is like a ideal a then b
ideal v then c and d but in this case what happens is in this case what happens is you take eight units
of time but you want to minimize the time right so that is why we don't want to execute all the
tasks at one and therefore therefore we want to paralyze tasks right okay cool
## [14:00]
okay so now people who attended last the last class especially are you able to find any connection to
any particular question like you got the dry run and how you are picking the task and all you got the
question uh uh now can you uh figure out that uh like can you relate this question to any other
question that we saw in last two classes
cronial i cannot specifically conduct this class in hindi because uh the problem is i'm not sure
## [14:30]
like whether everyone of you understand in the right i think this is supposed to be in english so
i don't think i can become allowed to conduct this class in hindi
yeah so uh not really questions but think about a problem think about a problem that oh see it's very
important to relate problems right otherwise you know the problem the thing is that you will be solving a
lot of problems but you are not able to relate one problem with the other problem
then it would become a bit of a challenge to solve another problem the problem that i want to relate
to is a problem that we just solved in the last class itself i think that was the last problem
## [15:00]
episode okay so what was the problem about so here you can understand that you are dealing with
frequency of characters okay like there is some sort of frequency right and there is an order you
need to come up with so then first you have to find out the frequency of the you know the task
that's one thing and second is you're trying to order you're trying to order your tasks you're
trying to order your characters right and you want to have this ordering in such a way such that
you know you get the minimum time or you know you get the minimum result right
like you want to greedily choose the order such that you get your answer right what was that
last problem that we saw like people at least have like attended the previous class they should be
## [15:30]
able to uh reorganize right exactly so over there what we were doing was we were trying to
first find the frequency of the characters we are trying to sort the frequency of the characters
right and then we are trying to basically print it right so the idea is so the idea is that what we
want to do over here is we're going to keep like what we want to do is we want to first take the
most frequent tasks first most frequent category of tasks fast and executed doing so what will happen
is very similar to the logic that we saw in the last reorganizing problem as well that when you pick
up when you pick a task or when you pick a character which is happening most number of times and there is
## [16:00]
some sort of paralyzing that you have to do right because here you cannot since there's a cooling period
you cannot perform the task one way right you cannot perform the task one after the other because
there's some concept of cooling period so ideally what you want to do is you want to paralyze the tasks
right and therefore what you want to do is you can do and a good way of paralyzation would be to pick the most
frequent element at the start right pick the most frequent element at the start and then so like pick
an element which is which is happening which is operating the most frequently right and then try to
uh like run it and then keep it out of the queue right and then uh bring the next most frequent
element just what we did in the previous previous problem right it's very simple right and uh the
## [16:30]
other thing is uh why do you uh why why do you want to paralyze paralyze it we want to paralyze the task
because you want to minimize the time and if you want to minimize the time right you have to paralyze the task
in order to paralyze the task you have to pick the most frequent element first right because if you pick
the most frequent element first then only you can paralyze efficiently if you don't pick up the
most frequent element first just as i showed in the last problem what will happen is you will come to
a stage where it would be only left like at the latest it will be only left with one type of task
and you have to basically uh you cannot and if you're left with one type of tasks then what will
happen you won't be able to paralyze and you have to wait for the cooling period to complete and then
## [17:00]
no the time will be longer right you cannot there are a lot of ideal times that will happen so now
if this is clear to you that okay you want to paralyze the task and you want to you know first pick the most
frequent element right run it and then pick the next frequent element and so on right and how will we do that we
do that using priority queue so what we'll do is first we will figure out the frequency of each of
these characters put it inside a priority queue right and then inside the priority queue we'll use a
custom comparator that will sort the frequencies that will that will sort based on that so that
will sort the characters based on the frequencies and we'll try to like pick from that priority
queue using the that is being sorted by the fee so till now are things there because this is just one
## [17:30]
part of the problem there's still a lot of things left in the problem this problem is slightly harder
problem than that what we solved in the last class but to get things started why we need a max
feature uh and and because you need a max because you want to like put the most frequently or happening
operating uh task first so that we can paralyze it the next would be how do you calculate the time
even if you do that how to calculate the time what are the pieces that are something you want to see
but is there is a basic concept
## [18:00]
uh it's not possible for me to go like again start covering the basics because we have been
following a trend right and again if i start following the start on the basics the class will
take a hit right i mean then it won't do justice to all the people who have been on justice to people
from power too so what i would suggest is take this two weeks of time and try to go to the lectures
and uh try to catch up because i think we will have more than 15 days the next meet probably almost
at the mountain so we have around 15 days so try to catch up even if you watch one lectures a per
day i think it's going to be enough right and then you will be able to catch up and then we'll see
even after that if there's some sort of lagging we can cover those in the next classes and all
but again completely starting from the scratch won't do justice to the core two people
## [18:30]
okay cool i think 83 percent say this
um well i didn't get your question we are solving this question task scheduler and i'm saying that
this question is question is very similar to the rearrange strings right cool uh okay so this is
thing clear to you okay so let me like now hold up okay just to make things uh a bit easier so that
you will be able to get so first the one thing that we definitely have to do is that we have to
## [19:00]
basically build first get the frequency and put it into the max just similar to what we're doing in the
rearrange string right so we will have this frequency array and we'll calculate the frequency
we can use a hash map as well in whatever you wish to i will use a simple array right so
cat ch of tasks fec of ch minus a plus plus again c plus plus people java people there's not going
to be much difference you just get the corresponding syntax of the c plus you just ask tap gpt give the
java code and they will give you the c plus code it's that simple right understand the algorithm
that is more important okay the syntax of difference is going to be very straightforward cool okay this is
## [19:30]
is going to be like all capital letters so yeah cool so now we will use the so we will calculate the
step one is to calculate the frequency so that was that's something we did here okay that's important
right now create the maxi based on sorted on the frequencies so what we'll do is we create a priority
q of um we'll use the priority of integer pq and we will pass a comparator custom comparator function
## [20:00]
right so basically not custom comparator is not required um since we are just directly we are just
directly going to put the okay so here we actually we can directly put the frequencies because we don't
really need to print the order in the reorganize string problem we all we have to print the order of
the characters right here we don't really care about the order of the characters we just care about the
minimum time required right so therefore we can take up integer and we can just sort them like
we will not put the character you will put directly the frequency and that would sort things for us
how we will like figure it out but yeah i mean you can just you just need to pass the collections of
## [20:30]
reverse order because this would basically create a maxi because you know in java uh by default it is
a mini c plus plus by default it's a maxi right so we want to create a maxi so that's why as a
comparator we are passing collections of reverse order we have already seen this right uh okay cool now we have
created the pq now all we need to do is all we need to do is we need to basically put the frequencies
so we just put the frequencies so that they get sorted sorting the frequencies is basically sorting
integers so that's why you have taken up right to the integer so pq dot add free of that's it right
pq dot add free copy okay cool any doubt so far like what we are doing so basically what we did
## [21:00]
we calculated the frequencies we treated a maxi and we just added the frequencies any doubt so far
since i'm not using the ipads i'm just just be a bit wary to figure out if you're understanding the things
this part is still this far this is still this point is very easy right
okay okay that's what my point is uh there is collections of reverse order basically sorts
in basically creates a maxi if you were not using the collection of reverse order it would
be sort of an ascending order which is basically me right okay what was the other question um
## [21:30]
difference between regression backtracking that is outside the context as of now uh okay what is the
the other talking uh bigger task load the task you know um okay so another question i want to answer
that how will you track the frequencies uh how will you track the frequencies the characters if you're
not storing the characters you don't need to i mean you can just uh store the frequencies and that
that would do the job because at the end of the day you want to just have the frequencies you don't
## [22:00]
want the characters that's right let me show you how how do i intend to solve this and then things
will be more clear to you okay so we need a time variable right we need a time variable and now this
we are going to return this time this is going to be answered right now comes the main algorithm
right here is where it gets a bit interesting so what we're going to do is
we are going to simplify this problem we're going to like think in a very different way in a very
very simple way trust me there is no better or no simpler solution than this see what we're
## [22:30]
going to do is let me take this example okay so here the example is that n is equal to 3 that
means for every category for every category there is going to be a pull down right pull down time
so let's say at this at this time equals to one your first task will start and so on right now
you know that you're always going to execute the first task at a okay that is i mean sorry first
task at one at time one that is for sure right click any task b b b the most frequent task whatever
right so always going to execute the most frequent task i mean the first task at time one right now
## [23:00]
once this execution starts at one once your execution kicks off right then within this time so from one
from one to one plus three that is this pull down period that is n equals to three that is still four
that is still four right within this time frame within this time frame or within rather within this time
frame right you cannot execute any other task i mean you can execute any other task you cannot execute
any other task of the same category that you pick at one make sense right so therefore similarly yeah
so therefore what i'm going to do is i'm going to pick this time frame i'm going to pick this time frame
## [23:30]
right and what i'm going to do is i'm going to say first i've already put inside the priority right so
i have already put things into the priority queue so let's say the priority queue contains uh three and
three okay that's what the priority one gets make sense because a is three and b is three so
okay so consider just for your simplicity just for your simplicity imagine it like this that a is
equal to three and b equals to c we are not storing the which characters has the frequency as the
corresponding frequency but just to make things simpler for you let's say that in the priority queue
you have three and three and these three corresponds to a and this three corresponds to b okay we are
not storing the characters but just to make things simpler for you i'm writing it down okay now
here it can't pick any of the tasks so for example what it can do is it picks a
## [24:00]
right it picks a cool now now what happens is this task is gone right this task is gone so
because what is happening is this a equals to three is a equals to three is now being pulled out of the
priority okay this a equals to three is being pulled out of the priority queue and we are keeping it
someplace else let's say we are keeping it in some we are maintaining this thing in some place right
let's say sometime because we need to also put this thing back into the priority queue right at some
point of time right when we can again put it back from this time frame that is from four from four we can again put it back but
## [24:30]
put it back but till this time till this time till till till one till three we cannot put it back
right till three we cannot put it back actually sorry actually till five we cannot put it back
right because a needs to rest to two three and four this is what i'm missing again and again so
this this entire time frame like two three and four a needs to test right that is the concept of the
question that is the question right so a can again start running at five right therefore therefore
till this still consider this time consider this time frame that is one two four right till one two four
you cannot you pop out a equals to three and you insert it here that's great okay that's great
## [25:00]
but you cannot you cannot within this time frame within this time frame you cannot put this back
into the identity because if you put this back if you put this back consider this case what if your
a was equals to five and b equals to three consider this case okay so let's say you didn't have this
concept of time you put you pulled a equals to five right here okay so your a is populated here and now
your a becomes four and you insert back it into the priority queue now in the next iteration again
in the next iteration again you will again pick the most frequently opening character right so it will
again give you four it will again give you four but this is the problem because you cannot pick a
within this time frame right you can again start picking a from five right so therefore you just
## [25:30]
cannot directly you just cannot directly put back a with the priority queue before five before five
right because the cooldown is three so therefore you have to store a equals to two in some temporary
variable it can be anything it can be a list it can be anything you want wish right so therefore
therefore now what happens is in the next time frame you only have b to pick up from and you will
populate b here right but can you put back b no you cannot put back b because the b is we can only
perform from six right because three four five b needs to rest fair enough okay so three and four we
## [26:00]
know they are going to be ideal right now two things we know one is we are always popping out the most
frequently occurring character right and we are once we pop out we update the frequency that's good but we
don't don't insert the updated frequency straight away into the priority queue why because we know that if we
do that we are going to run into wrong answer because this concept of cooldown period that exists right in the reorganized
string question the cooldown period was always one why because no adjacent characters are allowed
but here the question is slightly harder version of the previous problem because here the cooldown period
can be greater than right because i just know this character means that cooldown period is always one
## [26:30]
here the cooldown period can be anything greater than one right therefore therefore therefore what you
now have to do is so now try to think this problem like this if this thing is clear to you try to
approve this problem like this that okay we are going to we are going to deal with this problem in cycles
that each of the cycles will be n plus one so therefore it is three right so we will take the
first cycle we'll take the first cycle as four three plus one four right so within this cycle we know
that when we pop one element from the priority queue we cannot put it back again so therefore for example
you take a and then you take b but then your product is empty so what we will do is we will directly
## [27:00]
skip to this five considering that this is ideal because there is no other task left had there been a c
right had there been a c right we would have picked that task but since the priority queue is now empty
so therefore what we'll assume is okay now we have to directly skip to five because there is no more
task left that can be done within this cycle and therefore uh it is it is considerably empty right
so just to put things into perspective let me write a bit of code as well so that's so that you can
you're able to you know align to whatever i'm saying this will make things a bit easier for you so what
we'll do is we will run this entire code we'll run this entire code till pq is empty that means there
## [27:30]
are no no no tasks left right inside the priority queue and what we'll do is we'll we'll run this code
this cycle so let's say cycle length is n plus one let me
now what i'm going to do is while my cycle length i'm going to run my code in cycles so this will
represent each cycles right this will represent each cycles where cycles are one to four five to eight
right so cycle length is cycle and minus minus greater than zero and obviously my pq is not empty
right because my pq is empty then i will consider that if the pq is empty and there is still the
## [28:00]
cycle time is still left then i will consider the other uh those remaining portion will be ideal ideal
right so while not cycle uh uh length is greater than zero and my pq is not empty right i will continue
so now i will get the frequency frequency will be getting the maximum the max current max b right current
max peak or the current max task whatever it is and that is pq dot 4 right let me consider it frequently
so this will give me the current max frequency of the task or max frequency of the current task or
yeah i mean max frequency of current or something like that now what we'll do is we have pulled it out
## [28:30]
so if my current max frequency so let me also do like this so once i pulled it up fold it i will do
a minus minus right and therefore if my current max peak is greater than zero or you can also write like
this current max peak is greater than one right if it is greater than one that means there is still
this instance of this task is still left therefore ideally what would you do is you would add it to
the priority queue but no you in this certain cycle you cannot add it to the back to the priority
right because otherwise every reputation because it needs to cool down that is why we would add it
into some temporary list we will add the task in a temporary list because we cannot add it back to
## [29:00]
the priority queue but once this cycle is done once this cycle is done we again need it need to add it
to the priority queue because in the next cycle this task is again valid but in this current cycle we cannot add it back to the priority queue
so let's say let's take this list of integer m is equal to new arraylist so you can use a simple
arraylist too so this okay so we'll just for now for this cycle we'll add it to the we'll add this
the feedback nothing else nothing else okay done okay and the other thing is we need to figure out
that what is the total task that is being performed here what is the task count so task count that is
## [29:30]
perform in this current cycle so task count is plus plus okay okay uh okay current mass peak minus one
because we are we are like this task is already perform so so remains okay good so now once this
loop is not once this loop runs right once this loop runs that means we have completed one cycle so this
loop represents one cycle right and the cycle length is n plus one okay once this loop is done what we
need to do is now a new cycle begins so we need to add all the tasks into the priority queue so int f from
temp we need to add it back to the priority queue we need to add the updated frequencies to the priority
## [30:00]
queue that hey these are the tasks you now are eligible to be used in the next cycle right now what
happens is now you have to increase the time as well right so time you will be increased by your
n plus one because n plus one is the cycle length but hang on what about this case consider this case
where your a b was idle right like consider this case your a b was idle this is one cycle then this was
the other cycle but here you don't need to run through the entire cycle right you don't need to run to the entire cycle
because your cycle length still exists right but your pq got empty so therefore but you have no tasks
## [30:30]
left as well right you have no tasks left as well so therefore you have to take one thing that
if your pq has become empty that means there is no task left so in that case you will just add the
task count that is why we are keeping this keeping this variable so that we can add it here because
here the task count was two so we will only add two we will not add four right because the priority
has now become empty and there is no task left right so therefore that is the reason we are
using task count and otherwise you will just add n plus one because the time will be n plus one
that is that means there are still tasks left right that means we added the priority queue and uh
but yeah i mean we are considering the ideal time and all so we are so we will directly add the cycle
## [31:00]
then but if i see hey there are no tasks left then i will just add a number of tasks executed right
and yeah that's that's it that's it uh i should be good and i should get the time so let me run it
okay let me see what what is wrong okay let me debug this uh so what we are doing is we are adding the okay
and this is cool and this is cool let me try
why not be q is empty in cycle 10 plus one we are taking a temp we are taking a run from zero then
## [31:30]
we are cycling nice and q dot is empty because it was a pq dot pole currently
it's one that's one plus one plus one plus one plus one plus one plus one plus one okay
it's true
uh okay also you guys try to debug um what is the shoe
## [32:00]
okay let me run
okay let's see if we are definitely doing something
what is coming quite large and that we are doing are we are we decreasing our site length
## [32:30]
with the max speed we add the
temp
okay okay i think we do the task on to zero right and then we add the task on otherwise
we are going to press one
oh okay let me i'm sure if this is the problem
this is weird
## [33:00]
what am i missing there must be something very fun silly that i'm missing here let me see oh
what is empty
okay okay makes sense i am adding all the frequencies which are zero right i should be
only adding the frequencies which are non-zero otherwise it would give me all the we'll consider
all the tasks right so you know running yes passes okay cool so doubts doubts doubts let me see how
## [33:30]
you have understood how many of you understood the problem i took a slightly different approach to
to understand the code let's see okay
yeah these questions are asked in interviews like you see there's a company it's all there in front of
of you but this is a medium problem you're expected to solve this i mean it's not that tough a problem
## [34:00]
okay so where are you guys not clear which was a solution one because i sort the task
okay okay so when there was a big time of any task okay so how do you want to sort it like hash map
is not going to sort the task right how do you want to sort it and it's also the concept of you
have to like use the concept of frequencies as well right you have to sort the task based on the
frequencies how do you like with the hash map how do you sort all of these things like how do you
## [34:30]
exactly know that which task to pick because i did the thing of picking exactly the this task at this
time is going to be determined by which is the most frequently active task right now
line 16 okay see this is the like the main code right so it is going to run the priority there is
some task left so this outer while loop is basically you can consider l there's going to run l there is
all the tasks are not completed right now what is this nested file loop this nested file loop is
basically running the cycles right so you know within a cycle a particular task won't be repeated
## [35:00]
right the first task won't be repeated or the particular task will only be like the first task
that you put in this current cycle that won't be repeated that's fair enough right so now what you
want to do is you want to like pull out the task within the cycle and you add it to a temporary list
because you don't want to put it into the priority queue otherwise it will give you a wrong answer
and you add up and you keep a task count why you need a task count that i will show you later but for
some reason we need it now once you are done with the cycle we add back these tasks in back into the
priority queue because now we are again free to we feel free to you we are again free to use it because the next cycle
begins right next cycle begins now let's say you hear what you're doing one thing let's say all of
these task frequency is now zero after removing this task in this case what will happen is this
## [35:30]
priority will be empty so if the priority is empty that means there is no task left so here you don't
want to add the entire cycle length but you just want to add whatever task you execute in this
current cycle for example if you consider this case this is the current cycle where you add it four so
every time so every time when you have some elements when you have some tasks left you're always
adding the cycle length that is n plus one right so here you're adding n plus one here you're
adding n plus one right and now here when you come to here here you're not like you're not really
progressing till the cycle length because now in this cycle your a was one and b was one so when
you pop a when you fold a right you didn't add it to the list and then again when you fold a you
## [36:00]
didn't add it to the list because all of these tasks are now become now become zero so now when
it has become zero right and the priority was now also empty right so you therefore then don't
complete the entire cycle and you can see that right so therefore now you added so now your temp is
also empty so now the temp is empty priority is empty so therefore you are not adding anything
to the priority queue this loop will not even run so now your priority is empty which ideally means that you're
done with all your all of your tasks and therefore you shouldn't add n plus one because once you're done with a and b you there's no point in sitting ideal right for the next two iterations as you were sitting in the other two cycles
you're done with all the tasks so therefore in this case you will only add the task count that is the
number of tasks you completed in the current cycle so that is why you have to keep a track of this task
count and that is why you have to keep this in the last cycle if you're not executing all of these tasks
## [36:30]
right you have done with the task just add the task count or add the cycle because if there are some tasks
left that means like there have been some there we have completed the entire cycle right that is basically the idea
uh first of all everyone i'm not sure like why would you require a hash map like either i'm not able to
understand your solution correctly or maybe there is some gaps uh i don't think the
hash map would be a lot beneficial for you because uh you need some sort of sorting cancer a tree map
yes to some extent again a tree map again we come to the same thing uh not tree map but a tree set but
## [37:00]
we cannot use that right because the frequencies can be similar so you need a priority we discussed this
in the previous class why you cannot use a tree set and why do we use a priority multi-set you can use
yeah it is one time complexity is one because priority queue is log of n but here your size of the priority queue at max can be
how much it can that might be 26 26 is a constant value so it is o of n log 26 that is open so idly
this task input if it is it is going to be open i don't want to cover for each task cool is this
## [37:30]
thing clear now
next problem is going to be an extremely important problem so it is open it is open you are going to
basically run through each of these tasks only once that's it it's simple okay this problem is clear
for you we will come to a very important other problem
cool then good to go cool 80 percent says there okay with the understanding cool now let's jump to the
next problem here's a hard problem and this was actually asked to be in amazon not really hard but
## [38:00]
i mean i could be close this is hard this is this was actually asked to be in amazon and
so this problem basically says that you know what a median is right so median is basically
calculated in case of an even array an array of even length the median is calculated as the
two middle elements and in case of an odd array right odd length array your median is just the middle
element right so it's three and in this case it is two plus three right so basically it is saying
that you know at every instance of time like basically uh it's like a stream our data is going to come in streams
so at every instance uh there are two operations either we'll add this number to the stream right
## [38:30]
and or else we are going to ask you to find a media for example like consider this example
it says that here we are adding one number right so it is now one now we are adding another number
that is two now you are suddenly asked to find the median of all the numbers that we have seen so
far so it is going to be 1.5 because one plus two is by two is two because it's an even length array
so you like in case of an even length array there are two there are two middle elements right
because you cannot directly divide the i by two so that is why you need there are two middle
elements and therefore you take an average of these two elements and return the median it's a
concept of media now you add three right so now you have one two three now in case of this median if
you are asked to find median you just return two dot two because because it is an odd length array
## [39:00]
right and you are expected to basically return the middle right now if this problem is clear to you
the brute force way of thinking about this problem is maintaining an array list whenever there is this
add norm function just add the element into the array list right and whenever you are asked to find
the median what you would do is you would basically sort the array right you would sort the array
because for find a median you have to first sort the array right because you have to find the middle elements
in a solid fashion right so uh the median is a middle value in an ordered integer list or a sorted
integer list right so therefore what you would do is you would sort the array every time you are
## [39:30]
asked to find the median and then what you would do is once the array is sorted take the middle two
values and not i mean if it's an odd if it's an even length array right i mean just let me write it down
so let me just take an integer we have a list here right you will initialize this list and blah blah blah
we'll add this directly to nums so this will be a complexity of o of one because adding to the array in this
is going to be constant here what you would do is you will take collections dot sort this nums right
this will be your co-op and login and now we will just check the
if your nums dot size is you know greater than is it's more too if it's even
## [40:00]
then return nums dot get nums dot size minus nums dot size and nums dot size plus one so basically let me
say t so this is going to be size so nums dot get size by two plus nums dot get size by two plus one
there is a two middle elements by two point zero right else if it is if it is not then it's an odd
length in this case just return nums dot get so for the add num operation it is of the complexity is
## [40:30]
o of one but for the fine median operation it is of n log n now if there are a lot of median operations
fine median operations in this case a time complexity for every query is going to be of n log n which
is not a good solution so i do want to basically come up with a better solution or an average case
better solution where like at least it has to come down to o of n or o of log n whatever right so is
the question not clear is the question clear and the brute force thing clear to you
## [41:00]
read the question once if it's not clear
read the question just give you some time to read the question
okay is the question clear now have you read the question it's very simple the question is simple
## [41:30]
the approach is a bit different okay i think it's a good time now to share my ipad
## [42:00]
problem is i won't be able to share the ipad file there's a mission with my net internet today so
i'm on mobile hotspot so let me see if i can share my ipad
looks like i won't be able to share the ipad today ipad screen so just have to bear with me
cool so any doubts the problem i don't think that cool so let us see that how we can solve this okay
this is a very if you just try to think of it in a uh in a very simpler way just this thing problem
## [42:30]
will get a lot easier right it's not that hard problem to be honest so see you cannot keep on
sorting the array every time right that is like that is keeping taking a complexity to work and log in
so what do you have to do so now what you have to do is you know that okay for median i have to somehow
keep the arrays in sorted fashion okay for medium to get the median i have to get somehow the median in
like the keep the array in sorted fashion as it comes and and in case of and then we have to get
the middle element right then we have to somehow get the middle elements okay so if it's an even
## [43:00]
length array then it will be like the two middle elements by two if it's an odd length array then
it's only one minute right so now with this thing in mind with this thing in mind we have to think
about the cases we have to think about those data structures that would help us to keep our eyes
sorted and one of the one of one of the very data structures that it comes to mind is a priority
but again can we directly use a priority over here no right i mean i mean if you just take one
priority queue and you put your elements of the array as we put this nums into the priority queue
then does it really solve your problem no right i mean uh because okay the priority queue will
## [43:30]
basically solve the things for you but you need a middle element right you need a middle l2 elements
or for the middle element right so to get the middle elements out of the priority queue you have to
always pop out the elements from the priority queue n by two times then get the middle element and then
again put back all the n by two elements in the priority queue so even sure you're going to get back
into an n log n solution again right so you have to smartly use the priority queue here i mean if you are just
using a priority queue putting all the values and then trying to get the n by two value because understand one thing
thing in a priority queue you cannot you can only get the top element that is the most the maximum
element of the minimum element in one time right but you cannot get the n by two element or any
## [44:00]
particular element which is not the top element you cannot get it one get that in one time and in
the worst case it can be o of n that means it can have to traverse the entire priority queue to get that
right so therefore you just cannot use a priority queue like directly use a priority queue to solve
this problem because if you directly use a priority queue eventually you're going to end up with
that n log n solution it'll be very similar to just basically simply solving the array and finding the value
so to counter that what we will do is we will use two priorities okay so let's say that
i mean let me take a good example i don't know why we could take a shitty example but let's say we
have we have the streams coming like this right we have the streams coming like this
## [44:30]
okay so now when six comes when six comes what we'll do is so now we'll take two priority
okay one is going to be the maxi and one is going to be me right now follow along so let's say six
comes right so six comes and we insert six into the left priority queue okay now one comes right so so the idea
basically is we will group the elements up we will group the elements out such that such that there are
like these elements let's say let's say if i want to store these elements this element should be
## [45:00]
stored like this one two three right and five six seven so the larger values the larger values will
be stored in the meaning and the like the smaller values will be stored in the maxi so now if at this
juncture if someone says he comes and asks me that hey give me the median of the numbers right what i can do
is i can take the max value of the left group right which is three and i can take the min value of the
right group which is five divided by two and that will give me my medium right now let's say we come
across another value okay so in this case what will happen is this will be reorganized to five and this
## [45:30]
will be six seven eight now in such a case in such a case where we have an odd number of elements what i
can do is i can i know that this value that means my five that means the top element of my left heap is
is going to be a median so if there's an odd number of elements the top element of my maxi is going
to be answered if there's even number of elements let's say there's some other value
here then the max element the max element of the left heap um left loop and the and the minimum
minimum element of the right group by two is going to give me my answer right so therefore
my left group will always contain a maxi and my right group will always contain a mini
and doing so as a result i would be able to get my top element uh from the left side
that is which is maintained by the maxi and for the right element from the mini
## [46:00]
basically uh one time right it is that simple right and basically consider you are like dividing
the area you're dividing the area out and then maintaining two groups such that here you have
one part and you have your other part right and now you're trying to find the okay give me the
maximum element from your group and give me the minimum element from your group and i'm going to
add it club it and get the media in a case where uh you know that there are odd number of elements
there would be one in in case of one of odd number of elements we'll always keep one value extra in
the maxi and that will denote the medium element median element in the in the odd number of elements
right so in case of an odd number of elements we'll just take the maxi from this left left hand side and that is
going to give our answer right so the idea is to divide it into two groups one is a maxi that is
## [46:30]
going to be that is going to contain the left side limits and the other one is going to be the
meaning which is going to contain the right side limits now one thing how would you maintain this
maximum meaning so for example let's say you have this six uh you will maintain this somehow you
maintain one two three so now let's say six comes right so now let's go one by one how we are going
to like construct this maximum right so now example for example six comes right so six will going to
go to the left side right so that is going to go to the left group and this is going to go to the right
okay so now six comes and now six is the maxi so it's now at this point somehow some someone asked
me that hey what is the median we have only one element so we are going to return and this is an
## [47:00]
odd number of elements so we'll just pop the we'll get the top of the maxi and we'll return it so at
this juncture the median is six right so at this juncture the median is six okay now one comes okay so
what we'll do is we will insert one okay we will insert one at the left of the maxi right but we also
have to take care of this thing if you want to divide the array into two junctures if you want to
exactly divide the array into two parts you see the size of this left heap is two while the size of
the right heap is zero so ideally our left size minus right size right at max it can be less than
equals to one at max either ls minus rs will be equal to zero that can be one case where they both
## [47:30]
they both contain equal number of elements or other thing that can happen is in case of all number of
elements that the left size can contain one element extra and the right group so therefore we are saying
if ls minus rs is less than equals to one left size that group size minus our right group size less than
equals to one that is that means the two heaps are balanced but if that's not the case because in this case
two minus zero is two two that means we need some sort of rebalancing we need some sort of restructuring
right so therefore what we'll do is i will pop this six out and we'll keep it here right we'll
continue doing this till we get this balance in here now ls minus rs is equal to zero which is
less than equals to one so the heap is balanced so at this juncture if someone says okay what is
## [48:00]
going to medium medium is going to be since it's even so left or max of max of left mean of right
that is one plus six by two that is c point right now two comes in the picture two goes into the
mean so first what we will check is we will check hey two okay is it greater than the
minimum element of the right group no it is lesser than the minimum element of the right group so
therefore two will come here okay and now left size minus our right size is less than equals to
one so things are maintained it is balanced so therefore it is at this juncture there are
odd number of elements so what is going to be my medium my medium is going to be simply the
top element of the max heap that is of the left group which is which makes sense right because
## [48:30]
one two six is two right okay now three comes so three is three greater than the right the
minimum element of the right group no three is not greater than six so therefore
three would be inserted here right three would be inserted here okay now ls minus rs is three
minus one is it is not greater than equals to one left size has now more elements so we need some sort
of deep balancing so which element which element now will go to the right obviously the max element
will go so we'll pop the max element and now this you need the balance so now this contains three
six this contains one two fair enough now five comes here now is five greater than the is five
## [49:00]
greater than the minimum element of the right group yes that means five will go here that means i will go
here but i cannot come here right because if i comes here this order will be
this balance i mean i mean if i if five is greater than the minimum element here then we know that
the minimum the current element will go to the right side right pretty much straightforward but
now there is some sort of rebalancing required because ls minus rs is not less than equals one
here the right right right hand group is greater than if you're greater in size than the left side
which is not supposed out which is not it is how it is supposed to be right so therefore we need
some sort of rebalancing where we pull the minimum element back here and now we see that hey ls
minus r is is less than equals to one and at this juncture if someone asks hey what is going to be my
median so when median is going to be since it's like odd elements in this case median is going to be
## [49:30]
3 that is directly the max top value left group top value now seven comes in so now
that i ask a simple question hey is seven greater than five yes if you come here and after insertion
we will always check that if this is balanced yeah yeah it is balanced so in this case you are good
now someone asking the median it is even length so get the left of the max of the left mean of the right
and three plus five by two right which is originating going to be my answer is there is there a solution
is the solution clear this is an amazing solution
## [50:00]
any doubts like you write the code and things will be more clear but this is very easy
i mean if you understand the solution it's just not that hard
in the case when the moment is right it is equal to minus one yeah yeah so there you would be basically
uh just a second ls minus rs didn't get you
yeah so okay i got a question so we will handle that in code right we handle that in code but the
## [50:30]
idea is ls minus rs should always be like either it can be zero or it should be one right so if it is
less than equals to minus one that means what that means here you should pull elements from the right
and add it to the left and if it is ls minus rs if it's greater than one that means what you should
pull elements from the left and add it to the right you will see that in code how that is covered but the idea is that
that left size minus our right size should always be either one or it should be zero that's it nothing
## [51:00]
cool i think should i start coding let's just start the code and we'll see how it goes so that that
would make things more easier right cool so let me take
two variables here one is going to be my left size right size my maxi when i need
right it's a priority walking here my maxi my left loop right and my right
## [51:30]
okay so left is going to be so lsrs is equal to zero anyway this is going to be initialized by zero
but just to increase here okay left is going to be my maxi so it is new priority queue collection
for reverse order right left is going to be maxi so collections are reverse order and my right is
going to be my meaning so it is simple right no reverse order is right natural order make sense that's
it and lsrs will render the size okay cool now add now let me calculate the medium like the five
## [52:00]
medium first because that is going to be pretty straightforward so what we'll do is if rz uh rs ls plus rs
mod 2 is equal to zero that means what we have even numbers so we'll simply turn left dot
left dot top or left dot peak plus right dot peak this is going to be one solution by 2.0 right
left dot right dot peak 2.0 2.0 else return that's it this is going to be done in o of one right okay
## [52:30]
cool now let me complete this function this is where it is a bit tricky this is where we have to handle all
the things and this will be done in o of login we'll see how it goes okay so what we'll do is a new
element is coming in right a new element is coming in so now we'll check e okay that if my num is
greater than right dot right dot peak if it is greater right if it is greater than right dot e right
then it will go to the right before doing that i also have to check whether my right is empty right
so if my right is not empty then only i can do that otherwise my right dot peak with one exception that
hey you are trying to do a peak but there is no element here so therefore always we have just for the
## [53:00]
sanitization but we are in this check and you see okay num is greater than right dot peak that means
what we do are you first add the num to right right dot add now right now right size will increase
right so rz plus plus now if there's a sort of this balance right so in this case after we add element
to the right it might happen that the right size gets increased right so this is rs like the rs the
right size is more than the left size because you just added element to the right so now the right size can
it isn't possible right that right size is greater than l size left size so therefore in such a case
what we need to do is we need to perform a balance so what we'll do is we'll add one element from the
## [53:30]
right to the left okay we'll do is we will make rs minus minus ls plus plus because i added one element
to the left one remove one element to the right right okay cool else we are adding element to the left
okay and now when we add element to the left my ls will increase now in this case what might happen is
ls minus rs can be greater than one in this case what we do is we will add in one element to the right
from the left very simple very simple and we'll adjust the size so ls will be minus minus because
## [54:00]
it goes away from that and right size will be plus plus and we get the balance right that's it that's it
that's the code so now let me done it
nums oh okay
good study doubts any doubts it is going to be log of n right because at max we are polling and we are
adding right so polling and adding will be of log of n max so add num complexity login and find median
complexity over funder let me paste the code here's the code this is the best approach i mean even
## [54:30]
the interviewer will ask you to uh like you will expecting this approach only i mean i don't
think there's any other alternate approach to this not that i'm aware of but this is i think
the coolest approach that you can think of and the another homework problem for you would be
solve this problem this is also this is a slightly harder version but that is also very similar
to this sliding window median is very similar to this problem here also you will have to maintain
two priority cubes solve this you would understand but any doubts and whatever two questions we solved
## [55:00]
yeah it is an interesting solution it is an interesting solution indeed this is like one
pattern of priority cube where you are using where you are using two heaps to solve the problem right
two balancing heaps this is one pattern of problem like it's completely fine if you're not
able to figure out the problem on your own because this is one pattern of problem it's a new pattern
of problem so this is called this problem is basically what you call rebalancing of heaps right
so let's take a look at like we saw we like solve a couple of problems and try to use right so what
are the patterns of problems that we saw okay so let us just quickly go through it before we end the
## [55:30]
class so different patterns that we solved in to try to use are uh in the first class we saw
you we saw the not the first class in the last class um we used the refueling stops for the problem
right so that problem was basically uh using hips for past use right so basically we're trying to
we're trying to figure out that okay we are not really taking the current station into account
we're storing it we're remembering it so that we can later use it so that that is a sort of one type
of problem where you are using hips for past like from the past we're using the hips on the past right
then there was other problem of merging k sorted list right that was another problem we saw in the
very first day itself right then then this then we saw this pattern where it is like basically two
## [56:00]
heaps of balancing right so these two heaps of balancing under these the one problem that we just
saw and the other problem which i gave you for homework that is right here you are basically using two
heaps of balancing then one other problem i also gave for homework that was the ipo problem i don't know if you've solved it
like feel free to take it up as a homework here you'll be using two two heaps for different purposes
right two heaps for different purposes not not for balancing but for separate purposes once you solve
the problem you understand and then there is other problem other pattern which is basically when we
sort based on the frequency and we try to rearrange the characters right so that was like the
re-adding string problem and the the first one that we saw tasks right so these are the various types
## [56:30]
of problems episode cool so yeah still of us are sharing the chat or is asked out in the discord group
and also uh this is my homework please go to the homework my first like i i bleed you guys i implore
you guys so please go to the lectures okay please go to the lectures yeah i'm going to be back
i'm not sure whether 26 will have a class but we'll definitely have a class on 28 and once i come back
there are going to be couple of extra classes so that i will let you know but the next class probably would
be on 28 evening um so let you know on that right don't worry and once i come back we're going to
start with trees uh we're going to spend some time on trees and that's what the syllabus but till that
## [57:00]
time please feel free like whatever time you're getting on 15 days of time right please please
go to the lectures so that especially core three batch go to the lectures so that you're up to date
with whatever has been taught so far right yeah i think 22 28 class 28 next class i will let you know
let me come back on 26 and then i will update you accordingly right uh we'll figure things out and then i will
update you accordingly and there will be some extra classes to make up for the lectures but take this break
take this break to basically get up to speed you know and go to the lectures both go to and go to
people uh to you know practice more and more problems and get up to date with all the things
## [57:30]
that i've been taught so far because the basics are done now we are familiar with all the data
structures now we will be getting into the hardware versions of data structures and algorithms that is
binary programming trees binary search trees are easy please say easy you'll get a bit of that
they will be and also yeah for trees you would require recursion concepts right trees is nothing without
recursion so go to the recursion problems go to the backtracking problems because without backtracking without
recursion you won't have to understand a single thing about trees right so yeah i mean if
i have to go and then make you understand recursion when i'm teaching you trees it's going to be a nightmare
for me as well as for you because we won't be able to focus on trees in that case when you start
trees recursion concept should be correct right okay so feel free to go to the lectures of recursion
## [58:00]
try to queue um not the data sources hash maps right at least these things should be clear
cool okay then uh yeah actually i will check it or else uh if i don't reply back just feel free
to use the qna i normally run a qna every weekend so feel free to ask your doubts about it okay i'll definitely reply
cool then guys thank you so much uh good night uh stay safe and please practice if you have any
doubts you can reach out to my instagram this is my insta id uh if you have any specific doubts
please mention that doubts just don't drop a high okay and we'll see you in the next class
uh ksmallest element is already done so please feel free to go to the lectures ksmallest element is
## [58:30]
actually done using quick sorting that's what that's what that's something you want to cover in the
so please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so please feel free to go to the lectures
and we'll see you in the next class
please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so please feel free to go to the lectures
please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so please feel free to go to the lectures
please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so please feel free to go to the lectures
please feel free to go to the lectures and then get the lectures and get the records out
please feel free to go to the lectures ksmallest element is
## [59:00]
just a little bit like this one that's what we're going to do so please feel free to go to the lectures
please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so please feel free to go to the lectures
please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so we're going to do so
please feel free to go to the lectures ksmallest element is
just a little bit like this one that's what we're going to do so we're going to do so
we're going to do so we're going to do so we're going to do so we're going to
just a little bit like this one that's what we're going to do so we're going to do so
you
## [59:30]
you
## [60:00]
you
## [60:30]
you
