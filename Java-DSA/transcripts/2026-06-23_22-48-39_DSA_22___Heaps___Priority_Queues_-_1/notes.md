# DSA 22 | Heaps & Priority Queues - 1

## [00:00]
algorithm so it's language not language specific it's language agnostic so in today's class we are
going to learn uh uh try to use the needs so okay so um you can access the previous lectures in the
recording section right so yeah i mean you can so basically okay since there's so many little
so many new people in the class let me just probably go to the dsa syllabus once and share
with you what are already being covered so that you know it helps you a bit yeah we have these
classes regularly we have monday and wednesday twice a week uh however i had already shared with
the class that i'm going for a vacation so from 14th that is like we have that we have the class
on wednesday this wednesday then we might have an extra class to make up for the missed class that
## [00:30]
you might i'm not sure yet i will let you know on wednesday this friday and then we will have the
class on monday right and then from wednesday to the next four classes i won't be there so again
we will resume our classes uh one and a half weeks later in the uh from 26th of august right so the
last class will be on monday and the next class will be on 28th of august right yeah so we have
already done backtracking so let me just share the syllabus quickly okay i'm going to like probably
stop the chat now provide and yeah okay so i will give my entry quickly so basically i am currently
a software engineer three at google uh i have been with google for around one plus years uh and
## [01:00]
previously i was with amazon for two years and then i was also deeply with salesforce bangalore
um i had around total five years of experience so i have passed out from a taxi college in kolkata
and then i joined started my career with a service-based company and then i switched to amazon after
a year of working in a service-based company and then yeah i already talked about my journey right
um no there's no problem i love uh there's no problem at all uh every class like each i think
you're joining at a good time especially because i will go to the syllabus okay i'll go to the syllabus one so let me share the screen with me
cool i hope you're able to see the screen so in the first five weeks which is not covered like
which is not being mentioned here we covered mostly the basics of java right and the basics of oops
## [01:30]
because normally we write this right code in java in this particular class but again i mentioned in
multiple times the students who are new to this like not new to this class they would know that normally
we focus a lot on the algorithms right and quotes part i tell you i mean i give you the understanding
that okay if you have to code in a different language how would you do it and students are okay with it
right just to let you just do just so that you can follow along i also taught the basics of java a bit
but that's fine anyway i know that some of you already knowing java some of you don't know java i would be explaining the syntax so you would be
following along so that's not a big issue right anyway the things which i've covered so far in
this course we have covered java we have covered uh basics of java we have covered basics of array
## [02:00]
strings some problems on array strings then we covered two pointers right and also okay so we also covered
all the important data structures like we covered priority queues we covered uh we hashing we covered
hash maps assets right we also covered some problems on hashing right uh we also covered uh like the prefix
array and signing like you can get to go through all the classes that has been taught every recording is out
there right two pointers right bit manipulation we also spent a couple of we spent few classes on recursion we spent a few classes on sorting
like on sorting problems like not where i'm not teaching you like how do you do much or no for a
quick start i teach you that you know how can you take an inspiration from the quick start algorithm
## [02:30]
and use that algorithm to solve real world problems right we have taken one class on linked list we have
taken one class and use two classes on stacks which was last class and in this week we are going to
learn like we have already learned biodeqs but we are going to solve heap related problems because these are
very important topics i've kept two classes for it so we are primarily going to solve biodeqs and
heap related problems right next week uh next two classes uh most probably we're going to start on
start with trees right we'll see about that i'm not sure exactly because i told you right there will be some gap right so i won't be starting with binary search because uh
i i don't want to you know like start with a very important topic and not finish it completely and
leave before that so i would be probably picking because after wednesday i will be probably getting
## [03:00]
two more classes at max so one or two right if i'm able to give you the extra class it's two right so
i will be trying to pick up a topic which i can finish right okay so that you know the syllabus comes
to a logical conclusion and then when i come back i start with a problem just on the scratch right so
today we have priority queues and heaps so no prerequisites required for this class next class we'll see what we can do
what topic do we take up like next two classes will be definitely like today's class and Wednesday's class
definitely going to be heaps and priority queues we'll see what we can take up we might take up tries and some other topic once i come back right on august 28th that's the first class after i come back so
we will start with binary search right so we'll spend some time on binary search maybe we'll start
just start from trees right we'll just start from trees we'll spend around the week on trees then
## [03:30]
we will do binary search backtracking is already done so there's a recording is available right
so once this trees and binary search are done we will have the two most important problem
sections left that is the dynamic programming we are going to spend at least three weeks on dynamic
programming and learning that and then one month at least on graphs right that's the basic plan
right so you can consider around three months of course they're left to go and the two most
important topics are still left so you guys join a very good time and then you can go to the previous
lectures and let me know if you need uh rewatch some of the topics or maybe you want me to spend more
time on some of the topics we will see about that right so any any questions how to access them and
## [04:00]
all these questions please ask in the group right and i normally don't teach in a slide type of thing
right you can make notes and stuff i normally uh like you just follow along today's class will
understand my style of teaching right okay um okay i think this is a cohort two i'm not sure this i'm
exactly not sure right i mean i need to ask
## [04:30]
okay yeah quote two and code three mix mix no no i'm not going to teach the implementation i'm going
to solve problems and which uses practically right tries in a while probably this week or next you'll
see how that goes i will teach tries you can continue with today's lecture see i mean continue
with today's lecture see how it goes right and uh then we'll see right that's not an issue right and
anyway you can go and rewatch the previous lectures so that's fine cool then i think uh let's uh
uh okay syllabus i will share yeah okay cool let me now share a start uh you know because i'm already
late and i think 15 minutes we've already spent so we need to be in this class by 10. so uh sorry
## [05:00]
10 30 sorry my match so since we'll still have some time but yeah let's let's start otherwise
you will get late so and i will keep on answering the questions so if you're any doubts you can
feel free to uh like come ping me over instagram this is my instagram so one thing uh before you
ping me over to instagram uh make sure that when you're sending out a message request you make
sure that you are from secrets that gets cohort 2.0 or 2.3.0 whatever batch is there let me mention that uh
yeah so you can like reach out to me for now let's focus on on the class otherwise like i know there's like
there's going to be a huge influx of questions because i mean there are 300 new people to the
class so yeah i mean i don't want to waste a lot of time doing that and just focus on the class
## [05:30]
and don't worry you will keep on taking questions no it's not week one today we have spent some
classes uh we have we have already had some classes um okay cool um let me share the screen
so
## [06:00]
okay so okay um okay let's start with what's the issue so only the most concerns meeting okay where's the post
okay
## [06:30]
just give me a second guys uh
i'm trying to share my screen from my ipad so yeah
meanwhile like i don't understand a lot of people are having this doubts so maybe students are
## [07:00]
already having like um already yeah i think i would be explaining right to you once again but don't
worry but yeah i mean the students are already following my class either maybe takes off some doubts
and that would be helpful for the students uh while i try to solve this what is the issue
let me see
## [07:30]
let's take a look at the screen okay let's start the class now so let me disable the chats uh so that we can focus
okay okay okay let's start the class now so let me disable the chats uh so that we can focus
um okay okay so we'll learn about heaps and predictors today so we're really going to actually solve uh the problems uh
## [08:00]
okay so we'll learn about heaps and predictues today so we're really going to actually solve
uh the problems uh uh let's just check with no one okay i just disabled the chance otherwise
it's going to you guys are not going to pay attention okay uh cool so we already learn about
predictues and heaps we're not going to go too much in depth right because uh normally i would
## [08:30]
be going to uh the things that you are required to get you started with the problem solving however
having said that uh learn about how do you implement keeps and predictues the data structure in general
because that's something i'm not going to talk about normally they're not asked but it's expected
that you quote them at least once and know the pc and have a basic understanding of how things
works like for example if you go to my previous lectures i talked about how maps are implemented
right so i have given you that understanding i mean sometimes they're asked right for example in one
of my interviews i was asked about how the internal working of hash map is there in java right similarly
one of the interviews at amazon like uh like when i was doing for amazon right so i was asked a
question on heaps and that question we're going to solve probably next class right not today but uh
## [09:00]
there also i was asked to like uh put out the priority queue from scratch without not not using
any data structure like suddenly the interviewer felt like i know he wants me to not use any data
structure and solve it but it's just this these cases are very few and far between right so they
generally don't happen but if they happen you have to depend right so it is expected that you know
the data structures that you would be using 99.9 percent of the cases we will be using the
collection framework if you're using java or cstl and c++ where we would be just using this
priority data structure as a black box um like it will already there you know like the class will
like the code will already be there and you're just using the priority due to your operations right
so 99.9 percent of the cases will be like that but for those one percent of the cases where your luck
## [09:30]
might not be good you should know how these things are generated and that is fine i mean you should
actually you should as an engineer you should know how it works right so basically let's take an
example for uh let's say you know you are given let's take this very basic example you're given an
unsorted array right of n integers and you are asked to find the top k elements or in other words the if
you sort the array right if you sort the array in uh ascending order right so then you need the first
## [10:00]
k elements for example you know like let's say let's take an example like two three one five four right
this is the array and your k is two so the answer would be first i sort the array so you sort the array
and you get one two three four five and you want the first two values in the sorted array so the answer
would be one and two right so one of the way to do this is sort the entire array in n log in time
right and then also try to you know uh and then it is o of k right i mean then traverse k times in
the sorted array to get the original array to get the answer right so this is n log in plus o of k
right another way another way of doing this is instead of just sorting the array right what you can do
## [10:30]
is what you can do is you can put put all the elements into a priority queue right so now couple
of things about a priority queue now when you put all the elements into a priority queue for example
let's say you have put two three one five four at the right right or let's say you're putting going
to put them one by one so let's say this is the pq right and this is like a q and here you have put two
right so again the the syntax to add to a priority queue is add and to remove is pq.remove right
## [11:00]
okay so what does this add and what does this remove significant so when you add two to the
priority queue it's very simple you just add two to this priority queue now what happens now what
happens when you do a remove right what happens when you do a remove so let's add a couple of elements
to understand how to move so let's say we add two let's say we add three and let's say we add one
okay now to understand the remove function we have to understand what is this top function there's
also a function called pq.top now after we've inserted two three one to this priority queue and then we call
this function pq.top what will this return this will return me this will return me the minimum
element of the priority queue that is one in this case so what i'm trying to say is that here when
## [11:30]
you insert elements to the priority queue these elements are these elements are basically arranged
in such an order such that the minimum element the minimum element is being put at the top and that
is why when you call pq.top that you ask the priority queue hey give me your top element it will
always return you back the minimum element right and the other elements they are arranged in any order
right but the moment you call pq.remove right what happens is pq.remove basically removes the top
element so it will remove one so it will remove one so pq.remove also returns the element that it just
removes in other words it will give you the minimum element that just got removed right so now let's
## [12:00]
say you are having one two three and you remove one right and you remove one from this priority queue
what happens is like you basically call this pq.remove and it removes the top element so it removes one
right and now suddenly this position is empty the top position is empty right so therefore after one is
removed the two becomes your next minimum element so two becomes your top and then we have three right
okay so let's take a few more examples and this thing will be clear to you so now what happens is
let's say we keep on adding like all the elements so we keep on adding one two three now we add four
and then we also add five right now after we have done with this after you're done with this we are
## [12:30]
left with such a state where one is my minimum element right so it is at the top so if you call at
this structure we have five elements in the queue that use we have two three four five and there can
they are arranged in any order there is no specific order that they are arranged in but one thing is for
sure that the top element is the minimum so when you call pq.top you get you get one as the answer so therefore now when
you try to remove one so let's say you you call pq.remove now understand this thing when you're
calling the remove function you don't pass any parameter right so when you don't pass any parameter
the priority queue structure assumes that you're going to remove the top element okay so now when
you remove the top element pq.remove will return you a one now because obviously it was the top element
## [13:00]
it was the minimum element but at the same time when one is removed the top position is now back in
so it needs to be refilled with a new element and it needs to refill the next minimum element so in this
case two comes up and then you have three four five as the other elements they can be sorted in
any one they can be in any order but now two comes to the top of the priority queue so now if you call pq.top you will get
return two right now again we call pq.remove what happens two is being returned and then the next
minimum element becomes the top and four five are arranged in anyone right so now again if you call
pq.top right the pq.remove three is removed and then four comes at the top right so the next one comes
at the top right and then five is there right in this way you continue till your priority queue is not
## [13:30]
empty right so you continue removing the elements while your pq is not empty right and then you are left with
the empty practice so what we did we added five elements into the priority queue and we kept on
removing all the elements of the priority queue till the elements are empty right so now let's take a
time look at the time complexity of each of these elements right so to add an element into the priority
queue the time complexity is o of log n where n is the number of elements in the priority queue okay
so there is the number of elements in the priority queue okay now let's say also there's another thing
so let's see how this three four five right or let's say you have this one two three four five okay in
## [14:00]
the priority queue so now which is your top elements your top element is one right and you have two
three four five right as the other elements now let's say you do pq dot and minus three now when
the moment you add a minus three to this priority queue your minus three becomes your top your minus
three becomes your top right and your one goes here now one is not not one not being maintained in
any order but your minus three is now becoming your top so now what only happens is whenever you are
adding any element right the top may need to be adjusted or may not need to be adjusted right there is some
sort of if i do not exactly you're not sure that they need to get adjusted or not so to make this
## [14:30]
adjustment right the time complexity becomes log n becomes log of n right instead of it is not a
constant operation remember when you're adding element to the priority queue it is not a constant
operation because why it is not a constant operation like i'm not going to look at too much depth right
now and i'm trying to make things seem simpler for you just remember just because the priority
element needs to maintain a top element which is the minimum element in this case right so therefore
therefore what you need to do is you need to tell the you know uh like you so when you will be adding to
the priority queue the top might need to need some adjustment right so priority queue internally is like a tree
again so internally it is like a tree it's like a binary tree and what happens is like you basically
## [15:00]
at worst case to balance the top right to make the element the minimum element at the top you need
to traverse one branch open of the tree right and as a result your time complexity comes out to be
log in that is what the best i can tell you right now not to confuse you guys so remember to make
things simple to adjust the top right and always keep the top uh insanity to always make sure that the
top contains the minimum element right the add complexity is log in right when you similarly when you do pq.top
this is a constant operation why this is a constant operation because pq.top simply turns the top of
the priority queue which is like just a constant operation right so this is very simple right this
is very simple but when you do a pq.remove now what does pq.remove do it removes the element that
## [15:30]
is there at the pq.top so that's fine so it will return you the it will return you the top element the
minimum element right but at the same time when it is removing you have to again readjust the top right
you have to now find the second minimum element from the tree and then you need and you have to place it at the
root right so therefore again to balance and to again to top like put the element into the into the top
put some new element into the top just like that its time complexity is also o of log right okay
and uh then you have pq.mt which is like a constant operation so these are primarily the
you know four uh methods that you should know in priority queue now you can also choose to
## [16:00]
remove like if you pass an element right you can also choose to remove a particular element from
the priority queue but then in the but for this this remove has a time complexity of o of n
right because pq.remove when you're not passing any parameter it assumes that you're going to remove
that top element so therefore the time complexity is log n but if you're trying to remove
a particular element from the priority queue what is what it has to do is it has to understand that hey
this element is presented which node in the tree so it has to like search the entire tree so
understand so basically you can say that for this priority queue for example minus three it will be
always at the top but then this can be arranged in any order right so this can be arranged like this
so it will basically be a tree underlying right and maybe they say there's five just saying just
## [16:30]
because these they can be in any order right they are basically in a heap so they can be in any order
so therefore you have to so if you want to remove uh let's say five it has to traverse the entire
tree and figure out where the five is right so that is why it is a no-n operation and then it will remove five and then it will adjust the top if it needs to
right but anyway this is this is something which is a which is something we really don't use right
it is not required and now we all mostly use these four elements these four functions right so therefore
now if i have to come back to this question and ask you to give me the top elements instead of sorting
the array like this what i can do is i can put all the elements to the priority queue right so to solve
this question what i would do is i would like for int x from the array right i will just so basically
## [17:00]
i will define a priority queue like this priority queue of integer this for java and c++ is a priority
underscore q and end you know you can do that right you just search it equals to new priority queue
like this right so pq dot add x right now while not pq dot is empty okay and so k minus minus greater than
zero that means you're searching for the first k elements right we need the first k elements so that is
why let's say so now we have inserted elements into the priority queue with one being on top and the other
## [17:30]
elements are two three four five so i need to pop like i need to remove i need to remove elements from
the priority queue only two times right why because oh sorry only k times why because i need that minimum
k elements and i need the first two minimum elements right so therefore i need to remove two elements
in the priority queue that is i need to remove k times on the priority queue so that is why this thing
is there and pq dot remove this will return me something some value like some minimum element and i will
add this to my answer so for example i will have a list or something like that i will have a list of
integer answer equals to new array list right and then i will i will quote this out don't
worry answer dot add x and i will return the answer right don't worry about the code if you're not
## [18:00]
able to understand but at least like try to understand the super okay so this is all about
priority queue like mostly this thing is important these four functions are important and what the
time complexity of these functions now you'll solve some problems and you will understand how they are
being used right but yeah any any doubts so far let's take a quick poll
we'll take up some questions
## [18:30]
open the chat so
okay all clear
any doubts guys i see 70 percent around people here normally my bars 180 percent
yeah you can like do in reverse sorted fashion so that's different but not going there right now
yeah the code is this
and no one by one total yeah it's log in login right because for each operation for each
add operation it's login right now you're adding an element so it makes it end login
## [19:00]
just remember this to add each element it is login to remove each element it's login
just doing the pq.top operation is constant and empty is anyway constant right
how off login again that's like i can go into depth but that is like would be outside the
um what do you call it like outside the scope of this class but for now you can know like this that
this this this priority queue contains a heap data structure right so it's basically like a binary
tree right and to like so basically when you're removing an element right so what you do is you
just pop this element out and now this this root of the tree so the root of the tree contains the
minimum element so now when you report them in your root right so your root is you need to fill any
## [19:30]
one of these elements the root right and you need to restructure the tree so do this restructuring
it is like a login operation because you just you pick one element from a single branch of the tree
so that is what is login yeah yeah the beginner can take this castle don't worry okay cool uh
priority queue uses heap uh behind the scenes priority was a data structure name it uses heap
behind the scenes okay
cool okay let's move ahead now let's also question and these things will be clear right so let me solve
the first question of this class so let me see what question you have
## [20:00]
okay let's take this problem okay
so it's a very important problem merge k sorted list okay so people who have like already uh checked
out my merge merge algorithm classes they would be able to relate to this question a little bit if
you haven't that is also fine right so let's say that you are given k list in this case the value
## [20:30]
of k is three so let's say you are given three list right one is one four five another one is one three
five and the other one is two six you are given three linked list right so now what happens is you are
saying that you have to merge all these lists all these sorted link lists each of these linked lists
are sorted in each other right now you have to merge all these linked lists together and you have
to return one sorted list right so this will be one two one one two three four five five six is the
linked list right the reader understand the question the question is very simple right the question is
that you are given sorted list then you are given k sorted list where value of k is three for this
## [21:00]
particular example and you need to merge these together right so one thing one thing one approach that
comes to your mind is like put all these sorted link lists like put all these sorted link list
into an array right because remember you cannot sort a link list to sort elements you need to like
sort it only like you need to pull the elements of the link list and sort it on the array right so
therefore what you need to do is the first step would be put all the sorted elements that are
sorted link list into an array right second is sort the entire array sort the array and then put the
## [21:30]
elements of the sorted array back into a link list right so this is the basic brute force approach
that will come to your mind right so the limitations of this approach is this approach will definitely
work but the limitations of this approach is just to sort the values you have to take an array of
extra space right which is not good right and then here you see you see the linked list are sorted
itself but that really doesn't matter in the solution because anywhere you're just ending up sorting
the entire elements all the elements again right so not able to leverage the fact that hey each of
these linked lists are sorted in itself and you're not able to leverage that back because anyway you
## [22:00]
are ending up sorting this array once again like sorting all the elements once again so the time
complexity for this will become let's say each of these elements like let's say there are like let's
say there are n elements right in each of these linked lists right and let's say the and then like
n linked list right so there are k linked lists for example let's say k linked list and each of these k
linked lists has n elements the time complexity would be so you put all these sorted elements in your array so
this will be like o of k in operation k into n right k into n because each of each linked
countries content sense claims and there are k such linked lists it is o of k n right and then you sort
the array so this will become o of k n log k n right so this is going to be huge right and then you
## [22:30]
again so this is going to be the time complexity right this is going to be the worst case time
complexity it is going to be o of k n into log k of n right so this is going to be the like the worst
case now can you bring this down right yeah we can so just as i said t okay uh i mean we somehow
need to leverage the fact that uh uh that these two elements right these two these two these all the all of
these linked lists are sorted in itself so can we somehow leverage and can we somehow you know
remove this extra space that we're taking in the right so not to remove this what we can do is
we have already solved this problem how to merge two sorted linked list right we know how this algorithm
## [23:00]
works we've already seen this there's an easier version of the problem that you know you just maintain
two pointers and you just you know like let's say if you're just just giving a quick recap so let's
say one four five is one linked list and the other one is one three five and they're both sorting
each other right so what we'll do is we generally take two pointers like one pointer is let's say
pointing here and one point responding here and then we say okay which one is lesser so we see a is less there
equal so we can take any one of them so when we take one right what we can do is we uh increase the
pointer to here right and now we check which is lesser so we take b and whichever is lesser and
which whichever we take we increase increment that pointer in the array right now we check okay is
## [23:30]
this this greater or this is the three is greater so we take three here so now three is increment
incremented now we say which is greater so is greater is lesser sorry is lesser in this case so we take
four and increment a right and now a points here so we can again that equals we can take any one of them
so we take a and we increment a right so now we are done with a that means there are no elements left so see
simply put all the elements that are left and right so we get this right so this is done in o n time
there's no sorting involved simply because like uh simply because that at the both these two lists
are sorted in itself so therefore we don't need to like perform the sorting operation once again
and we are able to we just using two pointers we're able to get the sorted list like the merge sorted
## [24:00]
list from two sorted lists in excel right so this is the algorithm we have already seen before and
i'm not going to spend a lot of time like if those who have not attended this
attended this lecture you can go and check out right so this this problem actually i've covered twice
right once i was solving two pointers and also when i was solving linked list right so now having said that when i know
that okay you are i know this problem to solve two so much two sorted like this right here we are here
we have to merge k sorted like this so can i do something like this like okay first i would pick
two sort two two elements like the two list and merge them so that will give me one one three four
five five right and then i will take this result i take this result like merge like whatever result
i get from merging the first two and then i take this and then i try to merge this with two six and
## [24:30]
third third link list right so this will give me one one two three four five five six which is my original answer now let's say there are more such sorted
linked list then i would have taken this like after merging the first three like the merging the first
three whatever i get and i would try to merge that with the four right and then i will get the merged
linked list of the first four and then whatever the result is i will try to merge it with the fifth
linked list and so on and we won't continue right and the time complexity the time complexity for
that is so the merge two sorted increase the time complexity is o of n like we can consider this
o of n right and is there anything it's actually o of n plus n but let's consider it's like o of n only for
simplicity right and then there can be k such linked list right so there can be k such linked list
## [25:00]
so it is it is k into o of n and then yeah i mean it is going to be another o of n because when you
are like since this is o of n plus n right so this n is going to add up right and eventually it will
become summation of n so i mean let's not make it that complicated let's let's consider that this
complexity will come out to somewhere around o of n square into k you can consider it like this right
this time complexity will come out to you of n square into k so it is a it is not a good approach it is
not a good approach and therefore and also but the good good part is you're saving on the
array space like you're not taking the area so you're saving out on the extra space you're not taking an
## [25:30]
array for it but this complex time complexity is not that good if you want to follow this approach
so now i want to come up with an approach now i want to come up in an approach right where uh um
i would be achieving let's say uh uh um a k login kind of solution and i won't be taking any extra space
to solve this right so just a second so i would be uh solving this in o of n log k this is going to
be a time complexity right and i'm not going to take any extra space to solve this this is my space
## [26:00]
so so far we have seen solutions right we have seen solutions where uh uh if you're merging the
list one by one we are getting uh time complexity let's say this let's consider this i understand
that this might be a bit confusing so for now let's consider that this is a this is giving you a time
publicity of o of n k right and wow like to merge two linked lists let's consider it takes a time
complexity of o of n that is simple right and we are going to do it we are going to merge k link lists so each of
these merge is going to be often and then we are going to merge it k minus one times because there
are k such lists so let's say it is o of n k right and uh for this like uh when we were just putting
## [26:30]
like using this area approach this approach one this was costing us this like o of k in in log k
so from this we came to o of k in log k we removed this log wall of factor and we came to a better
solution which is o of n k right now we want to even better it and we want to make it n log k obviously
o of n k say it's better we come to a solution which is o of n log k right so this is what we are trying to achieve and this
this will just say you're going to achieve using the priorities right so any doubt so far
let me take the poll
## [27:00]
okay we will open up the chat uh let's see
what doubts you guys have got is there any uh problem in understanding the question the question
seems pretty straightforward right time complexity for the first approach right so the first approach
time complexity is this o of k in little lock in and we better this we better this and we came to
an o of n k solution so from o of n k log n k right we came to an o of n k solution now we want
## [27:30]
to come to a solution that is n log k this is our ultimate optimal solution this is what we want to come
okay how can we know which data structures is in this o of n k solution so basically what you're
going to do is we're going to merge like instead of merging the k list at a time we are going to
merge the first two list right and whatever is going to be the output of those two lists right
so let's consider this so let's consider this we are going to first merge these two lists instead
of merging all of them at once we are going to take these two lists at once right and we're going
## [28:00]
to merge them and the output of them is going to be this right it is we get this this by sorting
by merging the first sorted list right and then what we do is now we have this one left like the third
list left so we merge the output of the first two and we merge it with the third
third list and that will give us the merging of first three sorted elements first two sorted list
right now if there was a fourth one what we will do is we will take this output that is the merge
result of the first three sorted list right and we will merge it with the fourth element so whatever
what we are doing is whatever result or whatever output we are getting by sorting by merging the
previous output we are so we are using the previous output with the new list new sorted list and that
## [28:30]
will give us the merge list of the entire list that we've seen so far forget about the k and square
approach there are two approaches right now there is like this o n k log n k and there is this o of n k right now we are looking at
o of n k solution there are three approaches only one is where we are putting things into the array and
sorting it the easiest one then this approach is about the merge two sorted list approach basically
we are going to only sort you only merge two sorted lists at once when two lists at once right and then
we are taking to take the output and then keep on merging like that right yeah we will use it but
anyway we are using space right i mean just forget about the space uh but again we are going to use
## [29:00]
less space even if you're using space in priority queue you'll see how that that works but even when
you're using right here what we are doing is we are like keeping o of n like we are basically putting
like in the case of the array right what is the space the space complexity is o of n k because
you're putting all the elements you're putting all the elements into the array right it is o of n k extra space
right here also it is also so to merge to sorted list and you need to store it somewhere right so at
max that can be o of n k again it is o of n k right in priority queue we are only going to store the
top key elements okay okay let's let us let me let us let me understand uh if things are a little bit
## [29:30]
clear okay now i think it's a bit clear i get good responses so now let's try to understand the
i'm a bit sorry if you're not able to follow a few things because like uh i was not expecting this
many people so yeah the problem is that we had a flow so you guys are joining straight up so it is
not easy for you guys to understand the new folks to pick up because you're having this class for
quite some time but hang on there we would you would also you know pick up the pace and stuff anyway we
are going to call the important topics uh so by that time you would also be understanding things
## [30:00]
right yeah don't worry about that this is going to be the first class so yeah the first couple of
classes is going to be very and anyway i would be on vacation for around two weeks so you would be
getting two weeks of time because there will be no classes at all so that would be a good time to go
back and watch the lectures that the classes that you've already done uh and refresh your memory and then when we
we rejoin the classes on 20th of august at this by this month and you would be like you would have
a lot of things covered already right not really but yeah something some things it's important right
i mean i mean not really they're needed but even i don't know like i also don't remember what i have
taught a few things here and there the small nugget site which might be helpful for you to understand
## [30:30]
things i might get an older problem right and things then be always a bit easier okay cool so let's
understand this question now so how would you how would you approach this so for that let me pick up the
list so let me again write the test case so these are the three lists right cool now we have to merge
them into a sort list understand this thing that at any instance of time right so when you are creating
the new list when you're creating the new list that is the sorted list sorted link list right then you
## [31:00]
have not put any elements right here you are going to put the first minimum element out of all of these
lists right so you need to put the first minimum element from all of these lists right so now here
you're going to put the second minimum element third minimum element and so on right now one thing
to understand over here to put the first minimum element over here right because this sorted link
list first element will be the minimum element out of these all these sorted lists right out of all
these sorted lists so now what is going to be the minimum element how do you understand what is going
## [31:30]
to be the minimum element the first question that the very basic idea that comes to you is like
calculate the minimum from each of these lists right calculate the minimum by comparing all the elements
in the list right and that will give you the minimum for example you compare all these elements
right and you get the minimum which is one and you put it here right make sense this is the simplest
version that you can think of but now hang on can we optimize this can we optimize the part where i'm
trying to find out the minimum element out of all these three sorted link list the answer is yes we
can optimize it why see each of this link list is sorted right each of this link list is sorted that
means or each of this link list maximum minimum element is going to be the first element itself
## [32:00]
right that i'm sure okay so now if i just compare the minimum at each of the minimum elements of
these sorted link list then can i say i would get my minimum element among all these three link lists
see i mean it's very simple do i need to get my minimum element among all among like among all
the elements in these three sorted link is do i need to like compare with four do i need to compare
with five do i need to compare with six do i need to compare with three or do i need to compare with
this four no right these comparisons are not needed why because i know that the first element the first
element is itself going to the minimum i mean it's itself greater than four and five or this one is
## [32:30]
itself greater than three four or this two is itself greater than six right because these elements these
elements are not lying in the first position in that individual sorted list which means what they
cannot be the minimum element by any means right it cannot be the minimum element by any means so
they are not my potential minimum candidates in here right so what are the potential minimum
candidates my potential minimum candidates are only the first elements are only the first elements or
the rather the minimum elements in each of the sorted list so what i'm trying to say is my potential
element that will come in here are the first elements of each of the sorted list or the minimum elements
## [33:00]
of each of the sorted list so if i get the minimum of these minimum elements that will give me the minimum
element among the entire sorted list right this thing should be clear right because four five three i
mean these elements the other elements i don't even need to check because these elements are not even
um these elements are not even the minimum element in their own respective sorted list so how they can
be the minimum element in the you know in the new list right so that is why we don't even need to
check for them so one three four yeah right make sense so therefore now what you want to say is okay
we will only like check the for the first three elements and get the minimum element get the minimum
## [33:30]
element from them right so now how would we do this like how would we do this like basically we know
that okay we need to push these three elements we need to push the first elements of each of these
lists in this case we need to push the first three minimum elements of these three solid limits and
we need to get the first minimum element from them right so now in order to do this okay so that's
fine so let's say in this case we have one one two so we have like we we have considered okay the
minimum element or from one one two is going to be my first minimum element so in this case it's one
right so in this case it's one and let's say that i have taken let's say i have taken this one i've
taken this one this one is already taken i could have taken this one as well but let's i'm not taking this let's
## [34:00]
say i have taken this one you can take any of these ones right so one is being pushed here right in the
solid request now i'm doing the second minimum element now we need the second minimum element
this thing is already done right this thing is still in your scope this thing is still a potential
candidate for your second element right now there can be another candidate for your potential minimum
element right so this candidate so what so basically what i'm trying to say is each list each list
like each list will have one potential candidate for finding the first minimum element each of this list
we're having one potential candidate right and those those potential candidates were the first elements
of in each of this list right now for the second minimum element these two these two candidates are
## [34:30]
still the potential minimum i mean these two candidates are still the potential candidates
to be the second minimum now for but for this list we already take it we have already exhausted this
value because this value became when to become the minimum so now from this list what is going to be
the potential candidate to become the second minimum element exactly this element not five right
five cannot be the potential minimum second minimum element because there is all there's a four that is
already lesser than five so therefore now i will remove this one i will remove this one that i've just
taken and i will add a four here make sense okay now i will get the minimum element from here right and this minimum element
will be one so this one is now done right now so this four is there so one is done right so one is
## [35:00]
done so i will remove this one so now this one is there sorry this four is there it can be a potential
minimum it's two is there this can be also potential third minimum value right and but for this l2 right
what is going to be what is going to be a potential candidate to be my third minimum exactly the next
value because i've already seen one this one is already seen so now it is either going to be four
either going to be three or going to two right so from here i will insert three and i would get two as
my next minimum because two is obviously going to be a minimum value right okay so now two is also done
so now for the fourth minimum value who are going to be my potential candidates obviously i have from
## [35:30]
list two the potential candidate is three right the list one for potential candidates four that's fine
but list three the potential candidate is going to be the next element right the next next minimum
element there is going to be six so three two is gone and now i have six okay now which is the next
minimum element that i get three so i put three here and three is done so at this stage so three is done
right so at this stage i have four and six of the potential candidates right four from this from list one and six from
this list three and from list two i have four i mean the next value it is going to be inserted
right it is the next one is going to be inserted because three is gone so now let's say this four
comes up so let's say this four it comes up and uh four from the list one you can also put the four
## [36:00]
from the list two as well but let's say we pick this one and we make this four right so this four is
done so therefore now i have four i have six and i will insert five as my next potential candidate
right and in the next iteration i will again get a four it means this four will get removed
right and this four will get removed right so now list two is exhausted so i don't need to put any more
candidates on list two so i am not inserting anything so i'm left with five and six right so obviously i
will get five so five is so this list one is also done because now i have also removed five so i only
left with six so this also we have removed right and then eventually we will be left with six and
## [36:30]
therefore you can see this list is sorted so so now the question is that okay what we are doing is
we are first taking the first three nodes of the linked list like we are taking the first node of l1
the first node of l2 and first node of l3 right and we are pushing into them into some data structure
and you ask the data structure that give me the minimum given the minimum element and i will put
it in the sorted link list and then i will add the next element i would add the next element which can
be my next potential minimum element and the next element will come from so let's say if i take
from list two if i say that okay my new element is now current minimum element is coming from list two
## [37:00]
so okay take that element take the element and insert it in this in the sorted link list but at the same time
if i take from list two push the next element of the list two into this data structure right because now my next potential can get can come from here right and since if they are k-link list
if there are k-link list and each link and so therefore this this this data structure will
at a time contain k-limits this data structure because like for each link list you are having
one representative one potential candidate to become the next minimum so therefore this data structure
will contain k-limits right now if you are just using a simple array if you're just using a simple
array uh for to maintain this data structure right the time complexity to get the minimum for minimum
## [37:30]
element right to get the minimum element yeah the time complexity to get the minimum element will be o of k
which is not good right i mean it's not good because every time you have to traverse this entire array and
then find the minimum element and then we say okay doing it here we want to find the minimum element
in constant time right we want to find the minimum element in constant time and therefore instead of
an array we can use a priority queue to maintain this right so therefore when you maintain a priority
queue you you get the minimum element in constant time right because you just simply call a p2.top
and it will give you o of one and all the better was you get an o of login because anyway i'm sorry
o one will just not work because you have to also remove that element right it is not just about
## [38:00]
getting the minimum element is removing also removing so we see you have to remove the minimum element
get its value and then you have to add a new element back so therefore it will be instead of it
will be o of log k k why because k is the size of the of that of this data structure right as i told you this
can't will contain k elements right so therefore therefore what will happen is uh for each for
each element right it will be o of log k right so therefore this will be there are n elements that's
a capital n elements the total n elements in the sorted link this this will become o of n log k this is
exactly the complexity we are trying to achieve and this doesn't take any extra space you're not
## [38:30]
considering this space because this space is anyway going to be your answer right so it is not an auxiliary
space but in constant time in constant space and o of n log k operation right time complexity we are able to get this solution
but yeah so again this data structure we are going to use as a priority queue right which will contain
key elements at max and this will get me the minimum element in login time right because i'm removing the
minimum element and then i will be adding the next element back right i will be adding the next element
back of that particular link is where i choose to get the minimum value from and that will again be
an all login operation so it will be like remove and add right so o of log k plus o of log k for each
## [39:00]
operation o of log k plus o of log k that will be o of log k itself right so just let me just code it
out so that things would be a bit more clear for you right so let me just code it out otherwise you want like things will be more clear when i code this out
okay so okay okay let me code this out and then i will take out this okay
yeah i think that screen is visible
## [39:30]
good okay yeah it will be easier to understand my code that's why okay so you can see that this is a question
right and uh we are giving this list node class already you can also in c plus plus not a big issue
like it's going to be mostly the same so let me like if this contains the val the next step that's
simple interest right nothing else right so we are going to merge the k-link test right so very first
thing what we're going to do is we are going to take a priority queue right
priority queue of nodes because we are going to we are going to insert the list node right each node into
this priority queue right so this will be pq
## [40:00]
new priority queue
and one thing we require here now for this priority queue what we need to do is
we need to basically say that you tell this priority queue that hey sort the list nodes based on the
value right because this list node contains a next and contains a value right so how would this priority
queue know that okay i have to sort what is the order in which the list node is going to maintain
right because the priority queue maintains things not in exactly sort of order but you've got to
understand to find out the minimum element right it needs some sort of comparison right it needs to
## [40:30]
compare these two elements so let's say how would it compare the two list nodes right i mean
i mean you can compare to integers you can compare to float variables you can compare to strings to
figure out that which is going to be my minimum element but you cannot compare to list nodes
right because this is a custom class it's not a primitive so for that you have to pass in a
comparison function which takes two variables that is a and b so a is one this node and b is one
and i will say just sort them according to their values in ascending order right so it's simple
this is this is basically a comparison function right if i wanted to sort it if i wanted to
sort it in descending order i would have done b dot by minus a dot right here it is in ascending
order so that's why i'm doing a dot by minus b dot right so there were some other parameters let's
say some a dot magic or something else then i would have used that field to sort this priority right
## [41:00]
so this is basically a custom comparator function and this is something you're going to use a lot in
right okay this is what you call a custom comparator let's write it out there's going to be a
lot this is going to use a lot right in private queues in tree maps in tree sets okay
so now what i'm going to do is insert the gaming the minimum element of each list of each sorted list
so what i'm going to do is i'm going to traverse k times point i equals zero
## [41:30]
i is less than lists dot length this is going to be k i plus plus and i'm going to add pq dot add
lists zero and each of this list right each of this video contains currently contains the head
right currently contains the head so you will be basically adding the head element to the first
first node of each of this list that's what it is right so it will contain sorry it is not zero
this is this i so this time so this is basically what so this is this right this is entirely this
list right so now what i'm saying is this i will contain the head so currently this contains the
head so this this link list is noted by what this thing this is already said that is one so this link
## [42:00]
list is currently i said that is one and this link list is noted by its head that is two right so
what i'm doing is i'm saying okay traverse each of this list so i traverse pick up this first list
this list first that is list of zero and this list of zero is pointing to its head head of this
current link list similarly next here next thing this is pointing to the head of this
current english so now my priority queue will contain this node this node and this node remember
i am not storing values in the priority queue but i'm storing the entire linked list node right
why you will get to know about that this contains one this node this node and this node after the
after this after this function is being exactly this piece of code is being executed cool so now we
## [42:30]
we need to create our answer node right so let's note root equals to null right there's no root is
not because you are not creating anything and this node we need a current right we need a current node
current node that is also root okay and this is where this this root is going to be the uh the like
## [43:00]
the root of our answer linked list right okay like the head of our current answer linked list right
so he named this in this here okay this is going to be better okay now why um while my priority
that is not going to be empty so this is going to be effective i'm going to continue doing this
right and so now what i do is i pick up the minimum element i pick up the minimum element from
this priority queue and that is going to be the current minimum node and that is going to be
## [43:30]
my pq dot pool this is basically in c plus plus it's removed in java it's full right in java also
have the remote function but pool is a slightly safer function to use right so this will remove
the current this will get me the current minimum element in login time right remove the remove and
return the current minimum node in o of login located is the size of the link or the number of links
now i will check that hey is my head null that means this is going to be my first element in the
## [44:00]
linked list so i'm going to say okay um okay so one more thing um um i'm going to create my head is
going to be new list node and i'm going to pass the current minimum node dot val right and i'm also
going to make the current node as the current node uh to head right makes sense okay just as you just
basically add a new element in the link this is just as in present else if that's not the case then
## [44:30]
head dot next or no not head dot next card dot next i'm not going to change the head you're just going
to add a new node like this right and you're going to make a point to its just basically this is
simply simple like this is basically adding elements in an increase right and now once you're done with
this add the next minimum element so for this what you will do is pq dot add
now you got this current minimum node right so let's say for this node this returns you one right
so this returns you one so now you need to add four so therefore what you would do is what you do is
## [45:00]
you just add current minimum node dot next but you have to check if current minimum node dot next
right okay so that is why we were checking that yeah that is why the same reason we are using a
priority of list node and not priority of integers because it was if it was just an integer we wouldn't
have understood that hey this one and one when they're both having duplicate values it is coming
from which particular list right and and if you're not able to understand it's coming this value is
coming because current minimum node is coming from which particular list you won't be able to figure
## [45:30]
out that which is the next element that is going to go in because we know the element that is getting
popped out from whichever list that's the next element in that list is from where that element is
getting popped from is going to go next that is why we are using a current node so we are getting
the pointer to that node right we are getting the point to the node and when we have a point to that
node we know that which list is it and we can simply add the next node we can simply add the next node to the
to the to the right so this will continue and uh at the end we'll just return here that's it nothing else
so yeah pretty much it um let's run this code now and then we'll take doubts oops one's fine
## [46:00]
okay here's some exception let me see is it
okay uh okay yeah i think this is the problem is here so let's say the list is empty right so the list i
is not equals to null it might happen there is another there's an empty list so that you will
run classes yes cool this is accepted so now it's a good time to take doubts here's the code
i will just paste the code and now let's focus
## [46:30]
let me see how many people appear
okay okay okay we will take doubts one by one and that wasn't not posted okay
is it not posted yet okay i think there's some issue so anyway you can take a
screenshot i guess i don't know why it is not getting posted
## [47:00]
let me check
no it's not getting copied yeah let me let me send it
uh i i like i will send it for this one just a second let me copy this
let me send it over to our discover
## [47:30]
we'll get this code cool uh so
let me understand that which okay so a few things first first is comparative function right i
understand there are a few doubts you guys have a doubt here see when you are let's see what you
were simply doing priority queue of integers right priority queue of integer okay and pq is equal to
something right so now what is happening is you know when you're adding elements to the priority queue right
the priority queue knows that there is going to be a list of integers so now when you when you have the
## [48:00]
priority queue has to keep the minimum element or the maximum element if it's a if it's a minimum
element it's a mini in this case it's a mini if you have just if it has to keep the maximum element
at the top it has to be right so now depends on which order you want your priority queue to be
to be based out of right so we are considering a mini player because we're keeping the minimum
element on the top that's our use case right so now the thing is key to calculate the minimum
element to calculate the minimum element and put it on top we have to compare each of these elements
right now for an integer this comparison is easy because it's simply a natural ordering right it's simply like
comparing my values of two and three three and five right and the compiler knows how to compare compare
this right so priority queue will eventually know how to compare this but here list note is not a
## [48:30]
primitive data type right i mean it's a it's a custom data it's a custom data that user has made right
user has created so how would the priority queue know out of the box that how to compare two list
nodes it doesn't know it right or let's say if i now create an employee class let's say we create
an employee class or an employee structure and then we ask make a priority queue of employees
right now how would the present and let's say the employee contains salary it contains name it
contains age it contains a lot of things a lot of different attributes so now if i simply say hey priority
queue you are priority we are going to be a priority queue of employees right now how would the priority
queue know how would the product you know that how it is going to compare the two employees or all of
## [49:00]
these employees that can keep the minimum employee on top and first the first question should be and
like if i give you like hey you have to man you have to compare to employees your first question should
also be what on what parameter should i compare these two employees like is it going to be an age is
it going to be based on the salary is it going to be based on an employee id how on what parameter
i'm going to compare to employees so that there needs to be some comparison parameter for you to
basically understand which is the minimum minimum maximum minimum whatever is it right
so i need you even if i'm like forget about private even if i tell you that just to give me the you know
hand like compare these two minimum compare these two employees how would you compare right you need
some parameter right and the second is it would also need the order like okay i know that i tell
you okay okay compare the employees and based on the salary but hey do i need to keep the the maximum
## [49:30]
paid employee at the top or do i need to keep the minimum paid employee at the top right so what do i
need to deal with right so there are two things in here one is the order and the other thing is your
uh other thing is the parameter on which you're basically going to compare right so that is what the comparator
function does the comparator function basically so priority queue takes a comparator right and what
is a comparator a comparator function basically says that hey hey uh give me i mean there are these
two values right so for example there are these two list nodes or there are these two employees and i'm
saying okay compare these two two list nodes based on their values based on their values and in which
## [50:00]
order it is going to be in ascending order like i'm going to put the minimum element at the top
and that that is and how i'm able to do so i'm saying a dot val like compare it with the base of
a dot val minus b dot val right because this comparator function basically returns an int right and if i have
to sort so forget about it forget about it don't need to go up on too depth you need to understand two things what is the parameter on this i'm going to sort
it's going to be well right what is the order ascending order if it is ascending order just like see the
order of the parameters it is a b so do a dot val minus b dot val if you had to if you had to sort
in descending order like if you had to do a maxi you would have done like this if you have passed in
a b b dot val minus well this would have sorted you in reverse order right make sense now if you want
## [50:30]
to understand this how this comparator thing works there is one video i will send like i had this video
so you can go to this video there i have explained comparators in depth so this is the video just share
the link yeah so this is the video over here you would find if you open this right here if you go
to the timestamps you will see the comparator interface actually you can like basically look
from 1 13 like there is an entire uh thing on practice
there's a there's a section on private use in java right there you have covered the comparable
## [51:00]
interface the comparative interface so just what's this video is going to be around 26 minutes this is
compare if you're still having doubts with this comparable comparator this thing uh would get
cleared right but again i mean what i'm trying to say is that the this particular thing right
this particular comparator thing is all about you're letting the priority queue know that hey on what
basis i'm going to solve the sort of lessons right next is what we're going to do is you're saying okay
now this is done i am going to get the minimum node of each sorted list right and the minimum
node currently is the head of the list right so each of this list each of this list points to the head
because that is how a link list is noted right i mean a link list always contains the head of the head
## [51:30]
node right head node uh of a particular list so whenever you're adding this i you're basically
adding the head nodes of each of these lists right make sense now you're just saying okay once you've
added in this private queue now what you're doing is you're traversing till the product is not empty
and you're getting the minimum the current minimum node by doing a pq.pool right and now you are
basically this this this is all about like adding like creating a new link list creating a new link
list that's what you're doing so creating a new link list or an existing link that's what you're doing
so you're passing this current minimum value and here now that you've put the new element the current
minimum element with the current minimum element into the new link list now you're going to add the next potential
minimum candidate and that you're doing while doing current minimum node like the whatever element
## [52:00]
that came as the current minimum element who's the next element the next element of that element just
add it to the priority queue right and then you get the and you continue like this right till the time
the priority queue becomes empty we just saw one example right so yeah this is it like any like
let's let's understand what what doubts you have after this
maybe two days two weeks two weeks two classes a week
the exception here so the exception was i didn't add this condition so now for this case
the link is or let's say this for this case right the link list is empty the head is null so what i'm
## [52:30]
doing is i'm adding a null uh to this link here priority queue right which was giving a null pointer
exception right because when i was trying to do this carbon node dot next right this was carbon node is
null so you cannot do dot next for a null value value right so therefore if there's a null you simply need to
not add anything right you just need to ignore the value and that's what i'm doing so the head is
null and i would be adding it to the priority queue it makes no sense right
thanks all of
for getting more doubts i'm happy to take out more doubts
## [53:00]
it's the same it's the same now a dot val min minus z dot val basically sorts in ascending order
the reverse basically sorts in descending order if you do b dot val minus a dot val it basically
is also descending so basically i will tell you i mean again i would highly recommend you to watch
the youtube video that i just sent you would get the timestamps over there right so like basically
what happens huh this comparator function so this comparator function so here i passed the lambda
as a shortcut right id what happens is this is a compare function this lambda function is basically
something like this right and it takes two list nodes and why is that it's not because i maintained
## [53:30]
a list node right here this is a list node so this function actually is like this
i mean what happened what will happen when you write like this the compiler compiler this is a
lambda function that you're writing right the compiler compiler would like copy like make this this piece
of code into transfer this piece of code this piece of code and it will let's just do return a dot val
minus b dot val this is what the compiler will translate it to now i think it will start making
sense right so now since this compare function returns an int right it takes two list node and returns an int
so therefore if a dot val minus b dot val is what so a dot val minus b dot val let's say if a dot val
## [54:00]
is lesser than b dot val in that case it will turn a negative value so right so whenever it is negative
whenever this int is negative basically the priority queue will know that a dot val is less than b dot right so it will do its operations
accordingly if it is greater then it will do its operations accordingly if you want to reverse the
order in which the priority queue wants to maintain its elements then you do b dot val minus it so
that you know that there's a different invalid that has been written right because the sign is going
to be very important right based on the sign the things will work so just don't complicate things
a lot just remember all i need to do is if i need to sort in ascending order then the first element
minus second element that's it this is going to be my ascending order and descending order is my second
element minus first element this is the shortcut that i always use right to remember right now this is the order and
## [54:30]
on basis of what parameter i would sort it it is going to be based on my batch if there was an employee let's say i wanted to sort in this
case of implies this was employee one and employee two i would have done unless i want to sort it in
descending order right descending order the element of the maximum salary is going to be on the top
so i would have done e2 dot salary minus right there can be most of the examples right there can
be a lot of other examples let's say there are two you're comparing two players right you're
comparing stat of two players so and in this in descending order so you can you could have
do that any multiple stat right number of runs number of wickets taken and number of
catches and all so i can sort it based on the catches right so e2 dot catches minus right so yeah
## [55:00]
yeah any notes
line 26
this one this is just your privacy in the list right
line 32 ah this is basically okay so basically now what is happening is when you are trying to add
the so this this current point current node points to the current node or the last inserted node of the
new link list i mean this new link is this one which you're returning as the output right returning the
head right you're returning the head of the new linguist right so there are two things that you need to
## [55:30]
maintain or maintain for the answer of the new linkedin one is the head because you're returning
the head that is why you have to keep track of the head and the other thing is the current node because
you would be like you would be adding the new node as the next of the current node that's what
exactly we are doing here so we are doing current dot next current dot next and then we are adding
the new node and then we are updating our car to the current node that is being inserted and but if
the head is not in this case we know that is going to be the first first one that is coming in
so this is the first one that is coming in right in that there are no elements inserted added to our
answer yet so i know i also need to update my head as well because i need to return the head after all so
this is going to be my first node that is coming in so therefore i upgrade my head and i make my car
as head but then when the head is not none anymore that means there's already one element that is
## [56:00]
inserted and i have a head for this new element for this new linguist so therefore i do this that
means whatever the last one was add the new note on the as the next of the last note and then update
my card i think this is like basically very simple to the linguist
yeah we are not using the same that's what the that's what the uh question entails us to do
line 28 you're just adding uh each of the head you're adding the head of each of the linguist and what does this
head of each of this country it contains a minimum element that's what we're doing right because
our potential candidates initially are the minimum elements and since these
## [56:30]
linguists are sorting itself the head is going to point out to the minimum
huh okay so there are some questions you need to learn right i mean not all questions you will get
it straight out of your head but as you solve more and more practical problems you will get to
understand i mean i also wanted let me just let you get this space complexity is
o of capital k where k is the all the elements
no no it is not list of i zero right because see what is list of i list of i points to the head so
## [57:00]
okay first of all understand this what is a list let's try to backtrack what is the list this lists
are of type list nodes right so this list aren't of type list nodes now what does this list is this
not an array no right i mean again let me take this list right so this i mean from the from the from
this example it might see that okay this is a 2d array but this is not a 2d array okay this is a 1d array
this list is a 1d array and now what is happening is this list contains head 1 head 2 head c that's
what it is right so i'm just considering this example so now what is this head 1 pointing to
it points to the head of the first link list this is what this is your list right this is your list
## [57:30]
this is your list yeah and this is your list array so your first index contains head 1 that means the
head of the first list this is head 2 that is the head pointer to the second list and this is head 3
head point of the third list right because this list each of this list is not an array in itself but it's a
list node so each of this each of this is a pointer it is a pointer it is a list node it is a node
pointer right so therefore it contains the head initial right and that is why we are doing list
of i that means we're pushing the head element the first element there is a minimum element the queue
and that is another reason we have taken a priority of this node because you know that once we have
removed an element and we have put in the limit let's say we have removed this one right we need to
## [58:00]
push the next element as the minimum potential minimum element so how would we do that right we need
like we cannot we didn't take an integer we could have also taken integer but integer wouldn't have
made sense because then how would we know that what is the next minimum element right so for that reason we
have taken a list node so we can simply do whatever element is popping getting popped off
from the priority queue we can simply do a kermin node.next so i can get the next node for that
particular list right okay any more doubts we are on 10 15 minutes so we are going to only take
up doubts i'm not going to like there's no point in another problem to solve but i don't think like
we have time for that i understand it's a lot of new people so we need to take up some thoughts
## [58:30]
is the things are things a bit clearer because let me take up top key element problem okay let me search
this thing is clear or not let me first understand this
top key frequent elements actually we had already solved i think using quicksort
right but i will just quickly code it if you want
okay i see 83 percent of things up here so i will probably quickly like code this problem that is
a top key if you can tell him this problem right so as i was saying i will take a priority queue okay
## [59:00]
this i want this you can solve using quicksort so if you go and check back my quicksort lecture
you would like understand but we can also use a priority for this but the ideal way to solve this
isn't quicksort right but anyway let's not confuse this for now so we'll take a priority queue to solve
this is an integer so i don't need to pass a comparative function or do i um so if i want
the top k frequent elements okay i think this is not this is slightly different probably saying that
you're done okay this is slightly different problem i need the top k minimum elements right i just just
## [59:30]
give me a second what is that okay okay is that the problem you can also solve this okay let's
let's solve this now because that is a different problem it will require maps and all uh in this
problem kth largest element in there you can also solve this we have solace using quicksort yeah so
let's forget about the quicksort let's take this okay so we'll take a priority
## [60:00]
integer so no issues so the order is going to be the natural ordering and it can be in ascending
order so i don't need to pass any comparative function it is it will work naturally right here
i don't need the comparative function right now what i will do is i will take each element and i'll
start it just add it with the priority queue right now while my k minus i need the kth largest level
right so k minus one is greater than zero and my kth largest element is going to be something
that's it okay um now it's saying that can you solve it without sorting right okay okay right
## [60:30]
so i take some random value let's say integer dot just to initialize right integer dot max value or
something just to initialize it my kth largest element is going to be priority queue dot input
so the kth fold element will be my kth largest element right because i've inserted all the elements
into the priority queue and the kth fold element is going to give me the kth largest element and i will
return the last element in the end so i'll just run this wrong answer why is this wrong answer one
two case two right so okay i got it yeah here we are finding the kth smallest element right so we
## [61:00]
we have to find the kth largest element okay so that's why now we need to sort this in reverse order
right we need to sort this in ascending order so if i don't pass any comparator it will start in
ascending order right so therefore i have to pass a comparator function like two integers that will
sort me in descending order right so if we now run this this should work what is the error
okay okay i don't know what it should mean
okay i think this is semicolon only there yeah now it is getting accepted right because i have to sort
## [61:30]
in descending order and that's why i have to pass this comparator other thing that you can do in
case of integers is instead of doing this writing this lambda there's already a lambda that is written
you can use this i guess collections dot reverse order this is also returns a comparator so if you
just pass this to this function that also works so this also works right so if you submit this piece of code
this also works right so you want to sort this in descending order just do a collections dot reverse
yeah yeah understood
yeah hash map like you need to have that there's a different problem i mean like i will give this
## [62:00]
problem as homework so this problem take this problem you will require hash map to solve it
okay is this problem clear but the best way to solve this problem is using kickstart that we've
already covered so
and i think that code is shared with you on discord so take a look
cool so okay i think we are almost there so let's time complexity is like what time complexity is you
## [62:30]
tell me what is the time complexity i told you right if i had operations if it is log of n like where
n is the number of elements in the priority queue and pole is also of login you tell me what is going
to do the time complexity it is going to be what there's going to be log of uh nums dot length so
it is going to be n log in right n log in where n is the number of elements in nums and yeah that is
going to be complexity for n log in for putting all the elements we can reduce it to k log in that
is also homework you can take it as it is like we don't need to add all the elements into the
priority queue we can just like add k elements to the priority queue and we can still solve it we can better
the solution here we are adding all the elements in the priority queue but we can make some solution
## [63:00]
where we only we'll add the k it's not we can turn the solution from an o of k uh n log into o of k
let's try this out how we do that just think cool i think uh i mean this is all i mean for
today's class i don't want to burden you a lot i mean i had another problem as well but maybe we
will take that up take that up in the next class next class you're going to solve two three more
problems and we'll see see i need one else guys or we will see you on wednesday at 9 pm
code is share in discord oh and this code i will share this is what i will share it here
## [63:30]
again like i was not prepared like for this class there's a lot of students i understand
like there is going to be some mismatch but yeah we will catch up guys don't worry and you can like
for new students you can like reach out to me on my instagram if you have any doubts just let me
know from which batch you are so it will help me to reply no prior to q i think in c plus is
descending order in java it's ascending order so that's the thing but these are language specific
things we will learn right cool then uh if you have any more doubts if you don't have if you don't
have any more doubts you can close this class i'm happy to like spend five more minutes to answer
## [64:00]
your doubts but if you have no more doubts you can like code this class and we can end this class
and we will see in the next class so any more doubts thanks anvir
huh the way you've wasted the code
a poll actually let's say the good thing is um in case of remove if you don't have elements like then
it turns into an exception but whole doesn't really run into an exception right and i think java you
don't even have the remove method that means check over i always use a whole method yeah so this is the
## [64:30]
so this is the from right from the oracle docs so just give it a read why should you use always a pool
versus you it's a good practice that's it because remove constant exception this is this is basically
the idea okay anyway guys let's i think that's good um uh let's end this class here if you have any
doubts we'll be talking on instagram and um okay we'll see you on wednesday thanks guys for joining
in uh i hope it was nice and it was nice on my side as well to talk to you guys we'll see you in the
## [65:00]
next class and then see you guys you guys you guys you guys you guys you guys you guys you guys you guys
