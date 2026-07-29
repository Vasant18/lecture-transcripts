# DSA 18 | Sorting-III Cyclic Sort & Problems

## [00:00]
Thank you.
## [00:30]
Thank you.
## [01:00]
Thank you.
## [01:30]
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
So, next class I will also try to keep around 8:30 because a couple of you raised concerns
that 9:00 to 11:00 is a bit late.
So, we'll try to keep the class a bit early, at least for the next one month, and then I
have to check my schedule.
So, how is it going, guys?
We'll wait for a couple of more minutes.
## [02:00]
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
depends yes it depends on you personally uh so six months generally it is required again depends
like uh how much time you're going to know so today's class you are going to run learn a new
## [02:30]
topic cyclic sorting this is again like a very very important topic there are not much questions
in it like we will be solving around two or three questions we'll be giving you a couple of homework
and we would be good with this topic it's a very important topic one of these questions are very
very famous it's a very very famous question that you're going to solve um and yeah i mean i'm not
sure whether you've heard the name of this topic because very few people talk about it but it is a
very important topic and you just cannot skip this um small topic you just need to know the tricks and
how to solve it and when to use this technique because you do get asked questions around the same
so so yeah this is important today's class is going to be important um okay we'll wait for a couple of
## [03:00]
minutes by the time you can post the questions if you have discuss
now you can do them together in fact dsa you can definitely start uh there's nothing wrong with dsa
because dsa would help you in development so yeah um we are going to start right yeah we are waiting
## [03:30]
for a couple of minutes four five minutes and then we will get started
yes uh lld you can but it's too early if you are in like learn development first lld you will get it
side by side you can do but yeah so
yeah i think we only did linked list in that class uh it's fine i mean it's okay let me go to the
syllabus as people join so as i do for every class so yeah so how many of you have already got the
## [04:00]
syllabus you guys know the syllabus right comment if you haven't if you don't know the syllabus yet
yeah for the interview rounds and also for working right in the company so
okay let me share the syllabus how many of you have not got the syllabus guys
dsa is required yeah this is required for scenes of india
## [04:30]
if you have time i would prefer don't go for sd sheet sd sheet are meant for people uh
whom who has very less time and they're just two three months you know away from their placements
because that's one thing and the second thing is um uh i have not seen his sheet so i don't be a
good idea to comment on that i've seen his old sheet i felt that it is a it is a good sheet but
again like uh if you have time you should definitely solve more problems because that is like
quantity problems uh again like if you have more time you should solve more problems increase your
chances that's what i want to say okay so let me go to the syllabus so we have covered around oops and
## [05:00]
uh hash maps assets a bit of java right um we also covered i think array strings two pointers
with manipulation we have two classes on the calculations these part are done we are done with
recursion we have taken two classes on recursion sorry i think i messed it up but anyway um we are
done two classes on recursion first was the introductory class you if you haven't attended you should
definitely go and check it out and then we solve some problems and then we have also covered
backtracking along with us so this week is also done right now next we have done we are done with
sorting we are done with quicksort we have done with merge sort and when i talk about merge and quicksort
we didn't learn much in pixel we just we didn't just learn more in pixel we actually solved problems
that are asked in interviews we did linked list we solved few linked list problems specifically the most
## [05:30]
important concept we learned at the head and the author is the first and the slow point algorithms i've
given you a few homework so you should definitely go because linked is mostly about your hair and
slow and fast pointers and one important problem which we solved and linkedin is all about
linked list is all about adult problems right so i'm not going to spend much time with
linked list that is why i am like making i'm learning on this new topic which i think i missed here so
today is going to be on cyclic sorting which is going to be an important topic uh and we will see
a very famous question being asked in this topic then we are going to move to stacks and queues so
we are going to spend a couple of time with stacks and queues and keeps and private queues so this
is going to be our agenda for the next couple of weeks and then we will move to the important
## [06:00]
topics we'll move to my research we'll move to trees uh we will move to backtracking is done we'll
move to dp and drafts we are going to spend most of our time in this in this right so that is why
linked list and all i'm spending on not a lot of time there um even stacks and queues i'm not sure whether we
would be like to see i have to check but most most probably stacks and queues also we won't be
spending more than three classes um similarly heaps also i don't think he will spend more than two
classes um my research might take some time my research might require more than two classes
because it's an important topic uh there are three four varieties so maybe uh you know um three
to four classes at least trees is easy so trees again i've kept four classes we'll see how that
## [06:30]
goes um but we are going to spend most of our time with dp and especially especially graphs i mean
i want to give graphs at least a full eight class i don't know how many classes i've taken here it's
five six seven years so it's almost eight classes eight classes means one month right so i'm going
to spend most of my time with graphs right graphs and dynamic programming so that's how it looks
so then we can see after this if you have time we can see that you know um like i think there are
also tries i uh tries also needs to be covered so maybe yeah there will be one or two extra week that
might be added over here so yeah i mean we have to cover tries tries a very important topic tries will
hardly take one class so that's not a concern and then we will see if there is any uh miscellaneous
## [07:00]
topic or any topic where you feel he you need to practice we can uh check that out how that goes so any questions around the same
any questions around the syllabus before we start the class
any question please
abhita you don't need to uh we'll start the class in one minute yeah no no there is no order as of now but when we get into topics like trees
## [07:30]
dynamic programming graph specially that the order of the class is going to be very important otherwise you won't understand i think because these are very uh
it's mutually exclusive topics in itself they're hardly the classes are for one or two days right
but when we get into topics like trees dynamic programming graph specially that the order of the class is going to be very important otherwise you won't understand i think because these are very um
um it's mutually exclusive topics in itself they're hardly the classes are for one or two days right
## [08:00]
uh so i mean in particular topic for example cyclic sorting is going to be done within two days right so
there is no order as such now but uh once you start the time programming in class it's going to be important
the order is going to be important but having said that every topic is important every topic is equally important otherwise uh it's going to be an issue
so don't think that any topic is less important just because it's for example this topic right
i mean i was saying at the start of the class think this we have covered uh one class right
## [08:30]
i think that should be good enough but we will see if we if we need one more class we will
see at the end right so see the idea is that see for example this cyclic sorting right
it's it's a it's a topic that not many people will talk about and you might feel that this we can leave
out this topic but there's a very famous question that comes right you want to solve that question
uh and when i used to take interviews on amazon i asked this question one so yeah i mean uh like
again like every topic is important you can just get asked questions on any topic so yeah
that's what my point is so don't take any topic like even if you would be sitting for the interviews
go make it make sure that you're going through all the topics revising to all the topics and all the
## [09:00]
lectures that have been covered right cool so you can start the class any more questions or we can start the class
it's already 30. we're going to wrap up by 10 today anyway cyclic sorting is easy so not going to take much time
cool let's start the class there are around 49 students maybe because the time change there is less
found but yeah cool um uh any more questions i can start
cool let's start okay so we whenever when we were solving bitwise right i hope my screen is visible
right here so when you are solving this uh when you're learning bitwise manipulation there was this
## [09:30]
question okay where there was an array right you were given this array where every number was appearing
twice let's say okay except one number and you were asked to find that solitary number which was
appearing just once do you how many of you remember what did we do to solve this question
chats please let me see how many of you remember
sort right when i will be asking this question try to reply to me not to everyone so that yeah that's
the thing anyway cool uh so yeah we used to solve right so now let's say i give you a very similar
## [10:00]
question i give you a very similar question where now i'm saying that every number every number
appears once except one number which appears twice so now find me
the duplicate number right and there's also one more constraint there is also one more constraint that
the numbers numbers in the array are guaranteed to be between one to n right so now how do you solve
such a problem
## [10:30]
sets okay it's a good start um so basically what you would do is that you would put all the numbers in the
set right so what you will basically do is um for int or we will basically say for int x you use the use
the for each loop you'll define a has set here and then you will take all the numbers right and you
will just check if set dot contains x that means i've already seen this number then return x that
means this is the duplicate number right otherwise if it is not seen then add it to the set that's it
## [11:00]
right so this is this is my solution this would take me over n time time complexity because
i'm traversing only once and set is has set is basically you have one complexity to but this
contains and the add method so time complexity is going to be o of n but the space complexity is
also going to be o of n right fair enough it's jumps down see it seems to be a decent solution but
now the interviewer will tell you here remove this extra space that you're taking and try to do this
in constant space your time complexity seems to be fine but try to do this in constant space so how
how will you do this is the question set is fine okay it's a good start but the interviewer won't
## [11:30]
be happy to find the set i mean even if you take boolean arena you are still taking an extra space i
mean what is going to like even if you're taking boolean array you are basically saying you know that
is exactly what sets that's right kind of so it's not going to make sense you have to do it without
any taking any extra space the question says that given array all the numbers are going to appear
only once right except one number which appears twice so find the number that appears twice or in
other words find the duplicate number right and you have to do this in constant space
so this question is asked in amazon meta microsoft couple of companies so yeah and this is an easy
## [12:00]
question this is a question on the easier side so next question is going to be slightly harder but
if you understand this question even the next question you're going to uh solve it very easily
okay so we will sort okay okay so now there's another solution that you think has provided so if
you're sorting it right so good that we are coming up with these different approaches so set
solution we understood that we are having a time complexity of o and a space complexity of o
of n right now if you're sorting right so if you're sorting it what the algorithm how the algorithm
will look like you will like basically sort arrays dot sort or whatever sorting algorithm used in a
## [12:30]
language there's not sorting algorithm like whatever your syntax just a second
yeah so basically we will sort the array and then for int i is equals to 0 i less than n i plus plus if my err of i
is not equals to i plus 1 then i can return that hey a duplicate element is er of i right did anyone
understand why the solution will work the solution will work because there is a constraint given in the
## [13:00]
problem the numbers in the array has to be between one to n right there is a constraint right so therefore
let's say if i take the sample example for let's say that the numbers are um
yeah so let's say the numbers are one three four two two right so the numbers will lie between
one two five because the size times i'm the like the size of the array is five right so the numbers
if you see all the individual numbers in the area it will always lie between one to five
so now if you sort this area you will see it will look like one two two three four right now what am
## [13:30]
i doing so now once i've sorted this numbers it's very important to understand this once i've sorted
this array right so in a sorted form in a sorted fashion we can say that a particular element like
a particular element arr of i will always lie in a sorted in the sorted fashion in the software you will
always lie at the position i plus one considering uh zero based indexing right so for example one will
always appear at index zero because again the numbers are between one to n right that is guaranteed all the
numbers in the area are guaranteed to be between one to n and if you're sorting that array then we know that
one if i one if one is there so one would be present at index zero right two would be presented index one
ideally three should have been there but yeah three should be presented index two four should be
## [14:00]
present in index c and so on right so therefore i can say to make it generic that error of i right
the element error of i in a sorted array will always lie at the index i plus one right so now what i'm
doing is i'm first sorting the array now this since the numbers are between one to n so this gives me
a surety that hey if the numbers if the number is not a duplicate number right then definitely it is
going to lie at this position that is i plus one so we start from the starting of the array and we check hey
is one that is the error of i is one at index zero yes then move on so one is that it's one is not a
duplicate number right so far now two this is two does two lie in the position one because two should
## [14:30]
lie at position uh sorry this should be uh i minus one right because we are considering zero minus index
it so this should be i minus one so error of i should lie in index i minus one right so two does it
lie in position one then yeah it's fine we this this is also fine then here we again come across two
right and two is supposed to uh lie in position one right but what is the current position the current
position is two therefore this condition this error of i not equals to i minus one sorry this is i
minus one this condition is violated this condition is violated because three was supposed to be here
three was supposed to be here but wait two is here that means two is a duplicate number right that
## [15:00]
is why since two is a duplicate number that is why it is taking that extra space uh and it is pushing
the other elements it is pushing three and four and other elements that were supposed to be there
one place uh to the right right while taking up the indices because if the two was not duplicate
here then i believe three would have come here four would have come here right and uh and that would
have that would have made sense right but this is not happening just because two is duplicate two is
appearing more than once and therefore two is taking up the position of three let us take one more
example let's say though let's say that we have an index like this where we have your number input like
this two three one five four five right something like this so when you sort this we'll get one two three
## [15:30]
four five five imagine there are six elements right so the numbers will definitely lie between one to six okay
so now there is one duplicate number that is for sure okay um okay so now what we are doing is
we will check hey one is is it lying at index zero because error of i should lie at index i minus one
yes one is done is two lying at index one yes three and lying at index two yes imagine like
please note did you have sorted this out right now four does it lie at index three yes because that's
where it is supposed to lie right does five lie at index four yes now this is what this is five right
so it is index five right so index five what should have been the correct number the correct number is
## [16:00]
six should have been six right but the correct number is not six it is five so therefore i can say
that five is the duplicate number because this is exactly where the condition doesn't match and we can
return the error of i right so is this solution clear is the solution clear
let's take a quick poll uh
yes yes yes that is also solution uh what you're saying um but we're not going to use this because
i'm teaching you something which that whatever solution you're proposing that would work for
## [16:30]
this problem but not for the other set of problems that is why i'm taking this problem an easier problem
to make you understand a concept which you can easily go and apply to other other pieces but yeah that is
definitely one solution yeah cool so if this is clear to you if the solution is clear to you then you have
to understand what is the time and space complexity so the space complexity is o of one which is good
that's what the interviewer wanted but hang on the time complexity has increased to o of n log in
because now we are sorting the array right so in a quest to bring down the time right sorry in a quest to
bring down the space we have increased our time complexity and that is not acceptable because again
## [17:00]
we are we are always bothered about time first and when we are talking about whenever the interview is
talking about optimizing the space you have to most of the time 99.9 percent of the time you have to
understand that you cannot compromise on the time complexity right time complexity needs to be the
same you need to just bring down the space complexity so therefore what we can understand is now the
interview will tell you you need a fine job but we need to keep the time complexity to o of n
but a space complexity to o of one so therefore therefore the sorting algorithms that we know
that is quick sort merge sort right these things definitely are not gonna work okay now you might
have a question he if you're not sorting it right if you're not sorting it then though for sure we
## [17:30]
have to use something called sets we call a boolean array because we have to understand to figure
out whether the number exists or not right this is my this is my basic criteria right because
only if i'm able to sort it right then only i will figure out hey what is the correct position of
the number and then i can check whether the number exists in its correct place you know one thing
right but if the array is not sorted right then it's not possible to do it in constant space
right there's a bottleneck here if the array is not sorted if i'm not if i'm not giving the power
to sort the array then i have to use sets of boolean array right which is not acceptable so therefore
if you get this time complex space complexity of o of one i need to somehow make this array sorted
right if i need to make this array sorted i know the best sorting algorithms that we have is our
## [18:00]
quick sort merge sort they're all o of n log in algorithm so the interview is saying no no no
you have to do this in o of n time so that's where this cyclic sorting comes into picture which will sort
the array in over n time but we can but now you will ask that hey then why do we call why do we say
key uh when login is the best algorithm sorting algorithm that we ever had in history right this
is because the cyclic sorting or is on the solution right will only work is only working sorry will
only work over here just because we have this constraint that your numbers would lie between
one to n right so if you have an array of n your numbers will lie between one to n and that is the
only reason this cyclic sorting concept or logic will work right in other cases where the array numbers
## [18:30]
can be anything right then obviously you cannot use the cyclic sorting then you have to use
o of n log in algorithms that will be that are there right quicks or whatever the sort here or the
generic sorting uh library that you have got which has a complexity of what in login so therefore one
thing we understood is to get this time complexity we definitely have to sort the array once if we
sort the array somehow then we know that we can get we can easily check without any sets uh whether the
array elements is at its correct position right because at the heart we are going to implement this
particular solution only but the problem is that we have to sort the array in on right at when right
## [19:00]
so that is done and then time complexity to keep it to n right we have to use something called a cyclic sort
and we can only use cyclic sort if just because just because the numbers are between one two now what
exactly is the cyclic sort not very uh it is a very straightforward thing nothing really fancy in
it not a very fancy sorting algorithm right but yeah i mean there are when you code it out there is a
lot of there are chances that you might confuse a bit right so coding is a bit confusing sometimes
but yeah uh this is like uh but this this concept this whole concept is very easy so exactly let's
understand what it is right so cyclic sorting talks about that hey since we know the numbers are lying
## [19:30]
between one to n right so here we know exactly that this particular number for example if i have to
sort this array let's say two three uh one four uh one five four right this is this array two three
four five one five right so when we take the array right for then we take the first element take the
first element two we know exactly where to put two that for sure we know right there is no question
about it okay in a normal array where in a normal array because in this area there is a constant every
array element will be between one to n where n is the size of the array right where normally
there are elements can be literally anything something like this right 55 63 one two you
## [20:00]
cannot apply cyclic sorting because obviously you don't know that which position 55 will go there
is no surety right there is absolutely no surety and therefore what you have to do is you have to
compare each elements and from there the relative positions the position the relative positions
between the the array elements will give you the position of 55 so for example you will see 55 is
lesser than one or two and greater than 63 that will tell you hey 55 will go at this position there is
the third position right because there is a relative comparison of position that you have to do but
just seeing 55 just seeing 55 and not checking any other element you cannot say that hey 55 is going to go at the third
position you cannot see that you have to compare it with other elements right but hey when you know
## [20:30]
that your array elements are going to be one two between one two and always right then for sure you
can say just because just we just based on the logic that we just saw that hey we don't need to check
the other elements we can just look at this element two and we can just say hey two for sure is going
to go at position one so what we can do is just closing by blindly closing our eyes we can put two here
right we can just put two here okay because this is position one and two will go at position one that we are sure
now what will happen to this three that comes here right because this three is also needs to be taken
care of right so for that reason what we will do is we'll bring three here first right we will swap
two and three just because we know that two will definitely go at position one and three needs to
## [21:00]
be also taken care of so we'll bring three to the first position right one where we took two and we
can say that okay two is done two is being put at the correct place right and the rest of the array
will remain as it is now we will pick three right three is the current element you're still standing at
this index by the way you're still standing at the zero with index right let me mark it by red you're still
still standing at the zero with index and we are trying to like basically put the elements in its
correct order in the correct place so you're standing at two initially so we took two right
let me again mark it with the red so that you don't get confused so we're standing at initially at this
place right and we took two right and we put two at the correct position and we bought like whatever
## [21:30]
number was there at two's place we bought it down we bought it to this red index right that is the zero
of this now we have to take care of three right so we know as a matter of fact that three will
definitely lie at position at index two right so we will put this three over here and we will say okay
three will go definitely what position two and we are done with placing three at its correct position
but hang on we also need because four was there right four was at this place so we also need to
take care of four we cannot just leave four as it is so therefore what we will do is we'll swap four
and three we will bring four to this red index red index that is marked by red that is the current
index right because we now need to take care of four but before but at the same time we know that okay
## [22:00]
three is being put to its correct place now we'll try to do the same thing for four so we'll try to put four
here right at its third index at this current position and we will swap four and five because five is
the now the next index which we want to take care of right now where we will put five we will put five
at this index right we'll put five as this index because five will go to position four and we will
bring one at this index okay now when we bring one to this index we do the same thing for one we try to
## [22:30]
put one at position zero but hey one is already at position zero so therefore we don't need to bother
about it so that's where we know that okay starting from this red index starting from this red index
right this entire cycle of putting the elements right this entire cycle of putting the elements
in the correct position by swapping it right so what we are doing we started at element zero
right we started index zero that is the red index and we put one number the number that was there
right to its correct position and bought some number from that position to the first position
and we tried to put again that number to the to its correct position and what the number that was
there in that position because in this way we kept on going right we kept on going till the point
## [23:00]
we bought a number to this red position that that was originally supposed to be there itself right so
we now know that okay this number this position is sorted right so we can go now to the next index
right so we'll go to this index now two now this red pointer this red pointer will move here right
so this red pointer will move here because we have now reached a position where we have got a number
which was supposed to be at this red index and in the process also and in the process also we also
made sure the other numbers are also put at the correct index right so now this red pointer will
point to two and it will check hey two is already at its correct position then we'll move to three
so you see we won't do any operation at this index right because two is at the correct position
## [23:30]
then three and three again is at the correct index fair enough four is again at the correct
index five is again at the correct index now we come to this position that is five right so now
what we will do is we will check here we will try to put we'll try to put five at its correct
position right we'll try to put five at its correct position and we will check okay five is already
there at the correct position like basically we will swap five we'll basically swap five and five
right but that won't make any difference that's going to keep the thing same and then so basically
like this five will be started with this five right and this will like this this doesn't basically
## [24:00]
basically make changes to the area that it will still look the same right and then then once
we are done then we will check the okay okay so so like yeah so then we will stop right so now
what will happen ideally is now we have the array which is in this sorted fashion right the array is
now sorted okay so now what we're going to do is we are going to apply the same logic like since now
we have solved this part we have solved this part in often right we have solved this part in open
we're doing cycling sorting and this part is going to be exactly the same because now that we have
got the array in sorted fashion therefore we can just apply this formula and get things done in open
## [24:30]
right and we don't take any extra space to do it as well we didn't take any extra space and we also
sort in open and why you open because think like this every number every number we are processing only
once like whenever we are encountering a number right whenever we are encountering a number all
what we are doing is we are trying to you're trying to bring the number with correct position right so
that's all what we are with okay so yeah so this is this is basically what cyclic sort looks like so
let's take a quick poll if things appear
## [25:00]
all right so
so
so
so
so
so
so
## [25:30]
89 percent understood very good okay let's take a look at this example
two one three four three five six
first let me check with this one two three three four five six yeah so yeah i mean you pick two right
the two will be put at this index right then your one will be done one will be at this index and one
will be done then three is fine right then three will be put at this index three is already there
then four four will be tried to put in this index right okay and three again this will put at the
## [26:00]
correct index and then five is already put at the correct index and then six is already put at
the correct index right so so we'll see the code right so let's let's take take how the
cyclic sorting code looks like and then only we'll try to take you things will be a bit
easier for you right so basically what we'll do is the cyclic i'm just writing the cycling
sort cyclic sorting code okay so basically what we'll do is we will just check t okay
we'll run a loop current i equals to zero i less than n and i plus plus okay cool and we are
going to take the current number the current number which is basically the error of i okay
cool now we are going to continue the cycle we are going to keep on continuing the cycle
## [26:30]
till we place the correct element at this current index that is that is this ir index right so what
we'll do is we will simply do while we have to check one thing that is not required for this
question okay so we'll just check here ar of car minus one because ar is from one to n so we are
following zero based indexing that is why you're doing a car minus one right otherwise we'll have an
array index upon the index upon the exception right so while ar of car minus one right not equals to
not equals to cur right then what we'll do is we'll basically swap we'll basically swap the error of
current minus one error of current minus one and my current element right um right this is my current
## [27:00]
element okay and then you're done so this is this is basically what the cyclic sorting looks like
okay so now just try to just try to take this piece of code and you can understand that every element is
process one so therefore the triangle is open now just try to try it on this piece of code with any
of the examples that comes to your mind and you will understand why this works so basically what
are we doing is you're taking the current element right we're taking the current element and we're
trying to put it so we are taking curve right and we're taking curve and we're checking hey
## [27:30]
curve should lie at which position it should lie at error of third minus one so if this is two
so two two should lie at position two minus one that is the error of one is it already there if it is
there then this way it will break out of the while loop it won't do anything right it will
directly go to this fall loop again into the next element right but hey it is not in this while
loop right i mean if it is getting inside the void while loop means means that there is some issue
that i mean this current this current element is not placed at the right index right so what we will
do is we will swap curve to its right index that is the error of curve minus one so basically we will
swap the current element to its exact position where it should be right so in this case two we will
push to the correct index where it should be and now the current element will contain one right so then
## [28:00]
we'll try to push one with current index right and then current element uh we'll try to put current
whether it is one at the correct index and uh yeah so so now the current okay so just if you have to write on it let me write on it for you so it will be a bit better so two one three four
three five six right so let me i'm just going to this code right so initially what we have let me take
a blue color so let me take this two okay so this is my current element in my first first iteration so
now i'm coming here okay so two two point two index one right that is this index so therefore i have to
swap because two is not at this index so therefore what i will do is two will come here because i'm
## [28:30]
swapping two right with my car what is my current value value was initially two right now i put two over
here and now my current curve value becomes one because i'm swapping curve with this index where two was
supposed to go i'm swapping curve with my actual index where my curve should go so therefore my current
value is now one right now where should one go one should go at this index because in the next iteration
now that is one right in the next iteration card is one so now one should go at position zero so that's
where i now now it has two right it has two because it has two right so now my current will go here
at one and my curve will again become two because two was here right and i put one here so now one is
## [29:00]
at the correct position but since two was there so my since i'm swapping current and kind of error of one
minus one so now my current value will point to two right and now in the next iteration i will check hey
is two at this current position yes it is correct position so it will break out of the value right
now it will move to the next index what is the next index it started from here right it started from
here let me mark it by that it started from here so and then in this iteration in this set was from
this right position while i was pointing to zero it stopped these two positions right so now i will
move to here and it will check okay current is already like two is already there at two so move forward
three is already there at three so move forward four is already there at four so move forward now
it will come to three that means this position and then again it will try to enter the value okay
## [29:30]
so now it checks you okay is three present car is present at the correct position that means three
is three present at zero one two that is this position yes so move forward again don't do anything
right and then um yeah so then comes five right so five what it does is it tries to put itself at
this position that is zero one two three four right so five will try to move at this position five will
come in this position right and then what will happen is uh it will be start with three right so curve
## [30:00]
points curve value will point to three and three is already there so it will break out right so then
it will move forward five five is already there it's going to position six six will come here
right six six position should be here so six comes here and then current value will be five right and
five uh uh five would be put in this current it's okay so now we have five so five we already know
is there in the correct position and i think at the end your array will do something like
uh this right uh one two three four five six
okay is this thing clear how this algorithm is working now this is not the same question i will
## [30:30]
give you the question this is the question
just saying one thing if the array numbers can be negative or something
okay there can be a thing where the array numbers can lie between uh okay nums dot
length is n plus one you can just want to pick a number okay cool
## [31:00]
okay uh can we move on to the code
okay let's let's solve this code uh let's try to solve the code and then things will get more clear
let me share the screen
i'm sharing this code
## [31:30]
so this is the question right so let's go to the question one second give an array of integers
containing n plus one integers like i've already repeated the question there's only one repeated
number in the array right so that's that's what you're supposed to do okay so first we have to
basically sort the array right so let's take the length of the array right and then we are going
to run the while right we're going to run the while loop for int i equals to zero i is less than
n and i plus plus right and now what we're going to do is we have to take the current number it is
## [32:00]
and then you have to write a while loop right so just trying one thing can the current element be
negative all right okay and okay cool so we're just going to do nums of car minus one
if it contains a duplicate element yeah so it should be between so i'm just checking the constraint so
nums i should always be equals to n right nums i is less than equals to n and nums dot length is n
plus one cool so in that case that is fine we can tell you that is taking care of so it's not
equals to car right so what i'm doing is i'm saying nums of car minus one till the time nums of car
## [32:30]
minus one is not equals to car so i'll keep on strapping so i will take in temp
equals to my nums of car minus one nums of car minus one will be equals to my car
and then my current equals to nums i equals to i have to also bring the nums i to its correct
position right i have not only have to stop but i have to also bring the nums i to its correct
position right previously what we are doing okay you can also like break it down break it down like
## [33:00]
this you can also do 30 equals to temp and nums i equals to temp but i just wrote a shortcut okay
because you also have to swap nums i and nums can minus one right so that is it is also important
and therefore then also this is important you have to also um replace like keep on swapping that
cool so once this is done once this is done so that means now you're done with your cyclic
sorting code so this is your cyclic sorting okay now what we will do is we'll basically
now now the thing is simple so basically now we have to check the duplicates
so we'll just check the i less than n i plus plus right so now we'll check if my nums of i
## [33:30]
is not equals to so your nums of i uh should be equals to your i plus one right but it's not
equals to i plus one then we know that your nums of i is the culprit right your nums of i is the culprit
and uh in case just in case i'm not sure there is an output like that in case there is no duplicate
number then we're just returning a minus one uh sometimes it might happen right there might be a test
case though it is not mentioned here but in an interview that might be a test case that you know
there are no duplicate numbers in that case you have to return a minus one or whatever the interviewer
## [34:00]
asks you to return right cool so i think this is cool right so let's let's quickly test it out
accepted cool it's accepted right so now any doubts now is there any doubt you can you can take some
time out because this code is going to be the same like this entire piece of code is going to be the
same for the next problem how we're going to apply it that is something you have to understand but let's
spend i also say let's spend some five ten more minutes if you want to to understand how things work
## [34:30]
you can probably write on the code if you have any doubts whatever test cases we're coming up with
here's the code give me one second
that depends uh that depends i like in google you have to write in google doc
## [35:00]
um i'm not sure exactly from which place you're going to join but uh we are trying to learn cyclic
sorting where this problem says that given an integer there will be the numbers would lie between one
to n always and you have to find the duplicate number because there will always be one number
which is appearing more than one other numbers are appearing once so so therefore we are doing
cyclic sorting right because we know as compared to other sorting algorithms that at which position
this particular number would go right and we're just trying to take we're trying to leverage that
and we have to solve that right
## [35:30]
yeah
any doubts are we going to the next question
## [36:00]
the class was the class was supposed to be at 8 30 right i mean guys got the you guys only told
to like put like start the class a bit early so that's why i thought i have time today so why
not start the class a bit early try to follow the discord discord the group guys ah that would be
beneficial but anyway we will again we are again going to solve the next question this question that
question is a harder version of this question but this is going to like apply the same logic so
you will understand it and then we solve the next question right how example 3 works okay uh example
## [36:30]
3 3 3 3 3 3 3 okay just think about yourself right so if you take cur like the first element 3
it is supposed to go at its correct index right so 3 where it will go 3 will go at here right so 3 will
go here right and it is correctly placed at its correct index right isn't it so 3 is supposed to be
is supposed to be placed here and we see that it's already placed there so we don't need to do anything
and similarly we do it for all the elements right and uh yeah so now we do it for all the elements
## [37:00]
so therefore the array remains as it is right now what we are doing is now we start this right so
at this if you print this array here the array will exactly be this right make sense if you print
the array here okay now after this what we'll do is we'll just check here nums i is it equal to i plus one because in this case
one should have been there right but it is not the case three is there so therefore i can say that
three is a duplicate number because three is that number which caused all the problems and therefore
one was not there so we just have three right so just return three and make sense
## [37:30]
okay we'll take a poll uh even nine is also even i for me nine is more suitable but uh this week i
thought maybe we can do it at eight because you guys only want to keep the class from eight a bit early
right so yeah i mean this week i was thinking since i have a bit of time we can wrap things up a bit
early maybe next class would be an 8 30 right so we'll see
any question guys or we will like uh move to the next problem okay let's let's move on to the next
problem because i think if you saw the next problem right things are going to get even more
clearer because that is actually a very hard problem not a very hard problem but it is just
## [38:00]
based on those things it's very similar to the problem that we have okay cool i've said i'm going
to the next problem and this is actually the problem which is which was asked right so let me share this
time okay so if the problem says there are given unsorted integer array nums okay return the smallest
positive integer that is not present as nums you must implement the algorithm in one time and use this
one auxiliary space right so now here's a trick whenever you see that there's an unsorted array nums
okay okay we'll come back to that you cannot um so read this problem and try to understand the
## [38:30]
examples so now the example is one two zero so what is the smallest positive integer that is missing from
this area that is the question says right the first missing positive that means it's a very important
question it's a very important question if you see the companies ask you see how many companies are
asking this so it's a very important question you just cannot afford to miss this question okay
so this is very commonly asked question so now this question is all about that hey you're given
this area right let's go to run to the examples one two zero so the first missing positive number
that is not present in this area is three right now zero is not considered a positive uh number by
the way right okay and there are different ways to solve this problem i'm going to give you the
easiest trick okay then three four minus one one okay then there can be negative numbers in the
## [39:00]
area and all so there can be everything in the area but you have to give what is the number that is the
first missing positive right so if you take a look carefully in this area the first missing positive
it's two right though we have a four and a three but the first missing positive in this number is
two because c minus one is not a positive number so therefore we don't care about it zero is we don't
care about zero because we are not considering zero and positive because zero anyway the neutral number
now we see that okay one is there fine two is not there so therefore two is the smallest
positive number the first positive number which is not there in this area what about this case in this case
the first missing positive number is one this array is not in itself but this number the first
## [39:30]
missing positive that should be there is one it's a very interesting problem by the way and there
can be various edge cases to this problem but i'm going to give you a such a solution
that we don't even need to bother about the edge cases and things gonna work perfectly fine
see it can there can be zero in this area there can be a negative numbers in the area
there can be an example like this if the numbers are sort in itself right but but still
the first missing positive comes out to be one right so yeah i mean is the question understood what you have to do
is the question is the question understood we'll we'll check uh what the class time is later on
## [40:00]
don't worry but now let's focus on the question and if you miss here and there it's fine uh you
have the recordings right normally the classes let me see i mean i will let you know even i have
outside to check my routine and how things goes because you know what happens is in my company
uh sometimes there are shifts and sometimes not shifts but we work very closely with us teams so
if i have meetings with us teams then it becomes sometimes it becomes a challenge
two because normally we have these meetings around 7 8 pm right to match the indian and the us timings
um but if the meetings are not dead then you can tap it up
## [40:30]
okay quick sort video not uploaded let me quickly put down in charge
i will i will let i probably let my team know they will take care of it like turkey let's team basically
okay is the question clear guys the lap of the class by 10 today there's nothing much to cycling
sorting so let's do it quickly and so that we can sign for some questions there are two questions
that this is going to be the last question and then i will give you one homework and i think cycle
sorting is a very small topic these two questions are primarily important especially this question
is actually important this is the actual this is the actual question which is important right there
can be some other variations of this question so but yeah this is the most if you solve this question
## [41:00]
you understand this question you're going to solve you will be able to solve the other questions
okay cool let me see if i can give you some homework
there is a question missing number which you can solve which someone already gave in the chat that
is like an example you can solve this problem as well
not sure i've never solved this problem but it shows in the similar problems that we can solve it
anyway but yeah this this problem is very important not i mean the problem that you're solving
## [41:30]
the first missing positive right okay let's try to solve this question let's take an example
saucy screen is shared now cool so
first let's take a look at this example one two zero right so again when i start about when i talk
about the positive numbers i'm starting from zero so to solve this question right to solve this question
all i need to know is that what i'm what i'm going to do like if i have to do it by the brute force
## [42:00]
what i'm going to do is i'm going to put all the numbers into a asset right that will take me take a
o right and then i'm going to run a loop from one to pretty much it can go till integer of max because
that can be the maximum that can be the maximum number in the uh that can be max that can be the
maximum number present right in the array itself right so then what we can do is we can run this
loop from one to int max and then we want to check that is the current number present in this
set right and the first number which won't be present in the set is actually going to give me
the answer so what i'm trying to say is okay one two zero put all these numbers into a set okay and
## [42:30]
then we will run a loop from one to in max i mean we will basically what i mean to say is in max is
basically we are trying to help we will keep on going independently till we find a number which is
not there right um so basically what we'll do is one is one present yeah then one is fine is two
present then two is fine then we go for three we want to sequentially increase according to the number
line and we say hey three is not present so three is my answer and we break out right similarly if you have
three four minus one one right so we let's say we put all these numbers into the set right and then
we say hey we start from one and we go forward so is one present here here one is present here is two
## [43:00]
present here no two is not present here and we are since we have a set we can take do this look up in
constant time right so this is going to be an easy solution right but one thing is since we're using
space the question says that you have to do this in constant space and o n time first of all space is
coming out to be o of n that is linear and we are and time complexity there is no guarantee that it is going to be of n yeah the time
complexity at max will be open right time complexity at max is going to be open because i mean we are
going to go indefinitely but let's say if all the numbers let's say all the numbers are present right
let's say we have one two three four five and this is something 60 right so when we also run this loop
## [43:30]
this this fall loop right we don't need to go to lindmax like i told just for a sake of it but
we don't need to go to lindmax because you see he at some point at some point we'll get a number
we'll get a number that doesn't lie here right for example six doesn't lie here so that number
that the extent to which this fall loop will run will basically be equals to o of n
right will basically be equals to o of n now what what about this use case for example one two three
four five with the array is perfectly sorted starting from one right so in this case we'll see okay one
is present two is present three is present four is present five is also present is six present no so
## [44:00]
therefore we say that six is the first missing positive that worst case we have to run a loop till
o of n plus one like this fall loop will basically run till n plus one okay so therefore this time
complexity is okay time complexity is o of n according to the subject but the space complexity will be o of n and that is
something not acceptable because we have to do this in o of one okay now we cannot use a set because
we cannot use this extra space what is the other approach that we can take okay
so the other approach can be
## [44:30]
if i know first of all let us understand few things let us take the example of negative numbers
do negative numbers make any sense to me negative numbers or a zero do they make any sense to me no right
because i am trying to find the first missing positive numbers in the array right so negative
numbers of zero they are very insignificant to me so even when i was traversing this array and i was
trying to put the elements into the set right what if i had omitted minus one if i had not put it into
the set did it would it like would it matter no it won't matter right because this is our search
## [45:00]
space this is our search space and this is what we're trying to check that hey between one to n plus
one between one to n plus one does which number is not present in the array right so this in this search
space we don't have a zero we don't have a negative number right we don't have a zero we don't have a
negative number so therefore we can safely say that this negative number or the zeros that are there
in this array we can safely ignore that we don't even need to put in the headset or we don't even
need to need to consider that so put the negative numbers under zero out of the equation and now we
are only left with the positive numbers in the array and that's what we care about right now what if
now what if we sort the positive numbers in the array does does it make any sense to us right okay
## [45:30]
so now if you sort the positive numbers in the array for example the first first number was one to zero so let's say we sort it so it will be zero one two right
similarly let's say uh we had three four minus one and one right so let's remove minus one let's just
consider minus one right and let's try to sort this and we'll say one three and four right this is what
our result will come out to be in this case forget about zero let's consider this array right let's
so basically what we're doing is we're removing the negative numbers in the zero we're only considering
the positive numbers and we're just sorting them right similarly in this case the third example
which we had seven eight nine ten eleven this is already sorted so we don't need to do anything and let's say
## [46:00]
there's another case one two three four five or let's say four two three one five if you sort it
you get one two three four five right so now let's see so this is sorted this is sorted this is another
example which is sorted and this is also sorted so now let's take a look at this for examples so now
what we will do is we'll run a loop from i equals to one till n plus one and we will check that okay
which number is not there so one is one present okay now now what we'll do is basically this one to n plus
one right so can we say if the numbers are in the sorted fashion again like related to the last
## [46:30]
problem if the numbers are in the sorted fashion and we know and we know that the numbers are going
to lie between one to n right because this search space is between one to n plus one right then
ideally one should lie at the first index right so basically in an ideal world in an ideal world
we are saying that we're trying to find the first missing positive between these numbers right and
we're running a loop from one to n plus one right so we are first checking for one so the number is
sorted so the numbers are sorted and it contains all positive numbers so the arrays are sorted and it
contains all positive numbers right so if one has to be present in this array it always has to
be the first element in the array because why i've sorted this array that is a point a and what is
## [47:00]
my point b my point b is the array doesn't contain any negative numbers because i've already removed
the zero and the negative numbers because they are insignificant to me so therefore can i say that
if one has to be present in this array it always has to lie at the first index if it is not present
in the first index then that means that one is not present in the area is it is it is it clear so here
in this case one is present so therefore now we are going to check for two so again for two if two has to
be present it has to lie at position index one i mean if there's a number nums of i right right it has to lie at position i-1
right in other words if you are searching for a number i it has to lie yeah so if you're not
## [47:30]
basically this is basically what it is right so if you are searching for a nums i right it has to
be presented i minus one or if you are searching for the number i right it has to lie at position
so basically nums of i minus one nums of i minus one should contain it that's what i'm going to say
so if i'm searching for one it should lie at zero right if i'm searching for two it should lie at
one now i'm searching for three but three is not present i mean three is not present in this array right
we have run out of this array so three is my answer in this case let's take an example for this right
so we are going to run like this one two three four so one so now one it should be presented position
## [48:00]
one we have got it two not present at this position there is some other number so therefore we can
say that this is my first missing positive let's take a look at this seven eight nine ten eleven we
have one right so is one present at the first position no that means one is the first first missing
positive right because if one would have been present then seven wouldn't have come in the first
position seven is coming in the first position means it said that one is not present one is not present
two is not present three is not present but we don't care about that because we need the first missing
positive number right there's a very interesting um follow-up question to this which i would tell
later but let's focus on this right similarly one two three four five so one is present two is present
three is present four is present five is present six is not present right so what are we trying to do
## [48:30]
is what are we trying to do is we are trying to remove the first step remove all zeros and negative
numbers so we all have a positive number next step sort the positive numbers right and the third step
is basically do this foreign i equals to zero two sorry one two n plus one check if i is present in
the array or not and how will you check that that will basically equals to if i is not equals to your
nums of where should i say i should say index number i minus one in that case you know that i is the
## [49:00]
number which is the first missing positive right well is this is this part here forget about everything
just forget about cyclic sorting and everything is this algorithm clear the algorithm that i'm using to
solve the problem is this particular let's take a quick poll because it's very important to understand
so i asked this question in amazon when i was when i was interviewing not when i was interviewed i
used to interview amazon and yeah this is like very commonly asked 91 question says yes cool uh if you have any doubts
## [49:30]
uh feel free to put it down in chat or we'll just move forward okay cool so now so now this is clear
right so now the question is that how do we sort the positive numbers because if you sort the positive
numbers we run into the same problem where we get an one n log in time complexity but we have to do it
## [50:00]
right so always remember this this is a trick that i'm giving out to you whenever you see whenever
you see that the array numbers will lie between one to n though this question doesn't necessarily shout
that hey i the last question the duplicate number question was was this very explicitly mentioned that hey
the numbers are going to be one to n so that is a very straightforward question that is why it was a
medium question but this this question it's a hard question so it is not explicitly saying that hey
the numbers are going to be one to n but based on the reductions that we're having based on reductions
that we are having we can understand that the numbers i mean the numbers need to be between this
range right if the number is not between this range if any of the positive number is not between
## [50:30]
this range right then this condition would fail and you will get an answer this is what it is
right this is at the heart of the problem right so therefore whenever we find such a use case where
the numbers should lie between one to n and we have to start the at that array and the array has to
so basically you have to sort an array but the array has numbers between one to n so that means that
we know we don't need to do a relative comparison for the numbers and just by seeing one particular
number we can just know that hey this number is going to go at this particular index that is for
sure we are absolutely sure that this is where the number will go for example if you see a number
## [51:00]
two we are we can for surely we can say this number will go to position one right if you see a number
five at any place we are sure that this number will go to position four right we'll put five here
that's what we saw so therefore whenever you have to sort an array the array numbers are between one
to n you can always use cyclic sorting and because we know that seeing a number we don't need to do a
relative comparison we then directly put the numbers at its correct position and therefore this this
this this is this basically gets it done within one so the sorting just to sort the array you don't
you no more no longer need o of n log n algorithms you can use cyclic sort and you can get it done in
or and linear time right but again you can only do this if the array numbers are between between one to n here we can leverage this
## [51:30]
although you can say hey 7 and 9 and 11 doesn't it doesn't fall in the loop of one to five because
the array size is five so we cannot just put you can cannot cannot use this but still we can right
you'll see that how it goes right you still we can okay how okay so imagine this case when i told you
you remove all the zeros and the negative numbers right i told you this now i'm telling you one more
constraint to this consider this example seven eight nine ten eleven okay is like this is our example okay
just try to think do we need seven i mean when we have an array size of five we know the size of the
## [52:00]
array is five okay fair enough so that means now try to question yourself do we need any number which
is greater than n plus one do we need any number which is greater than equals to n plus one which is
seven in this case seven is greater than five because in an ideal scenario if n is equals to five
your array should be like this one two three four five right and then only you can say if your array is
ideally like this then only you can say that hey all the numbers are present so therefore my first
missing positive is going to be six right right but in this case in this case so so so id what should
## [52:30]
happen is your first number should always be one right then only you can move to the next number
right and if your next number is true then only you can move to the next number into one right but if
your one if one is not even present if one is not even present right so then you know that one is
going to be your first missing positive which is going to be the case here at the same time what
should i to understand is that when you have a seven here which is greater than five
it is not going to it is it does not have any significance because because we are going to start from one
right and we are going to continue till n plus one max n we are only going to continue till max max n
## [53:00]
max n we will continue right so if you are running this loop from one to n if there is
any number that is greater than n if there is any number that is greater than n or greater than equal
to n greater than any so we don't need to that is of no significance to us because within this one
to n we will find our answer that is for sure even if you don't find our answer between one to n we
are sure that answer is n plus one so let's understand this let's say for this case let's say this is the area
so here between one to n we don't find an answer so we can safely say that n plus one that is six that
is my answer hands down eyes closed right so and let's say if this is this was this was my area in
## [53:30]
that case between one to n i would have found two just using this uh formula like check if i is not
equals to n minus one right so i know my search space is always going to be between one to n so if
i find a missing number either i would find it over here and if i don't find any missing number then for
sure i know my answer is going to be n plus one right because i have to find the first missing
positive and the first missing positive like my search space is itself in sorted fashion right so
search space isn't sorted fashion itself it's very obvious right so either i will find my answer in
my search space between one to n or if i don't find so for example this for this problem i know n
plus one is going to be my answer so therefore now the question is do we need any numbers which are
## [54:00]
outside my search space like numbers which are greater than n for example 7 8 9 10 11 do we need these
numbers no right this doesn't make sense to us i mean we can omit this and we can simply omit this
right that's it so if you omit this if you omit this we get an empty array and now let's traverse to this
empty array what do you get you see okay hey is one present no one is not present in the empty
array so the answer is one make sense so what are we trying to say is the algorithm the heart of
the algorithm though we are going to pull it out a bit differently but the heart of the algorithm is
omit zeros negative numbers and all numbers that are greater than n right once you do this this
## [54:30]
question is very straightforward we're gonna loop from i equals to one to n and you basically check
if current of i is not equals to i mean basically your uh i not equals to current of i minus one then
return i that is i is the first missing positive or else if you have if this condition is not reached
between one to n then for sure you know that your i n plus one is going to answer so this is this is
basically your logic right this is basically your logic right so okay and one more thing you have to
sort the numbers as well right not just by omitting it won't help you have to sort the numbers right
then sort that will be a step two and then the third step would be to do this right is this thing
## [55:00]
clear so far and now now you understand now since you're omitting all these negative numbers and
all the numbers that are greater than n so therefore you're getting a problem where your numbers would
only left in numbers that lie between one to n and now since you're left in numbers that lie between one to n you can easily do it using
cyclic sorting so that would bring your complexity down two of n and since you're not using any
extra space that will bring it down your time space complexity two of one how do you how we are going
to apply this supply cyclic sorting is very similar to the code that we are going to write i mean you
will write the code we'll see that but yeah is this thing clear what what if condition you're talking
about this if condition this condition is very simple right you are just taking if my
i that is my current number it where should i like i should lie at position um
## [55:30]
yeah i should lie position where i should lie position nums of i minus one i mean one should
lie at position zero right two should lie at position one because it's zero based indexing right one
so yeah so this is a number i it should lie in nums i minus one
let's take a quick poll
## [56:00]
one and this question you know the thing is key this question i mean duplicate numbers will
a question first of all you can okay duplicate number question i can also don't even need cyclic
sorting for that you could have just done some of the numbers by doing the summation formula
and you can just deduct it by minus whatever and that would have also worked right but the reason i
taught you cyclic sorting in that question because this question is hard in itself let me let me be
clear it's it's not that easy a question to solve so i first made you understand cyclic sorting
## [56:30]
by solving that question right and now you already know cyclic sorting and now you're trying to figure out
how can we apply cyclic sorting over here so that is going to be the key over here and now you can
understand that this question is hard because this is like no one is telling you hey the numbers
are going to be one to n because you saw that they can be negative numbers they can be number
from any any part in the spectrum right it can be from anywhere but we know that the search
space that the first missing positive that search space this i loop that is going to that we're
going to run this is going to be between one okay so therefore we know that we only care
about the numbers which lie between one to n and we need to only sort that and now we know that
we have to sort the numbers that lies between one to n so therefore it becomes a cyclic sorting problem
## [57:00]
right so in this way we need a deduction that is a cyclic sorting problem
uh i'm sorry for that but i'm not sure what is exactly the problem over there i would take a note
of it and share it with the team because i don't handle the recordings part uh there's a team with
harkirath who takes care of that so i will i put it down uh i put the in the group so i think
yeah cool uh so now let's write some code i guess that would be better and easier for things to
understand so it is exactly equal to uh what we were doing you know uh for the duplicate numbers
right just have some checks and that's it so there's one change that you're going to have and that's
## [57:30]
just going to be same okay so let's quickly run the first run the i mean write the code
so this is the problem right so first what we're going to do is we are going to
seeing this visible right first what we're going to do is we're going to cyclic sort but make sure
we're going to do the cyclic sorting only for numbers that lie between one and n okay so that code is
going to be almost similar there's not going to be much change so for n i equals to zero i less than n
and i plus plus okay then what we're going to do is we're going to check key by my nums of i
## [58:00]
again nums of i is it greater than equals to one basically we are trying to omit the negative numbers
and the zero okay also we are trying to omit the numbers that are greater than n because we need to
omit that we don't care about those numbers so nums i is less than equals to n so if this range is
maintained so if it is greater than equals to one and if it's less than equals to n right in the previous
problem we didn't we were not we didn't have this condition inside a while loop but now we need to have
this condition in the value right and obviously nums of i right not equals to nums of i not equals to
## [58:30]
nums of nums of i minus one this is exactly what it is right nums of nums of i minus one because nums of
i should go to which position ideally should lie at which position it should lie at nums of i minus
one at position so basically if nums of i is two then it should lie at nums of two minus one that is
one right this is x-min tree so you'll basically swap it so n temp is equals to nums of i nums of i is
equals to nums of nums of i minus one we are going to swap these two positions and then nums of nums of
i minus one equals two right this is this will take care of your cyclic sorting part okay
## [59:00]
cool so yeah cool now we are done with our cyclic sorting part so now it's then the rest of the part
is going to be simple the rest part is going to be finding the first missing positive
so you want to run a loop my equals to one to n right if my i not equals to nums of where should
i lie i should lie at nums i minus one right so if i is not right or in other words you can say
## [59:30]
um yeah this should be fine right so if that is not the case then we know that i is the missing number
else else within this within this loop from one to n we don't find any missing number for example this case
like let's consider this case where one two three four five is there so in this case we don't find a
missing number we don't reach this condition inside the fall loop so we know that six is the number so
we can safely return n plus one right so yeah so this should be it so let's run this case there's an
## [60:00]
index out of bounds exception where is that okay line 10 okay uh okay yeah i got the problem so this should
be nums of i minus one yeah we are stopping this right nums of nums of i minus one uh line 11 oh same problem here
sorry about that sorry about that uh okay again what are we missing nums of nums of nums of okay sorry about
this temp nums of nums of one temp is nums i nums i i'm going to nums of um okay let's try to
## [60:30]
do the same but okay let's take this here so nums of uh nums of i minus one let's say let's take this
here okay and let's put here right so nums of i minus one should be equals to my nums i right and
## [61:00]
then my nums i you see the same thing but you catch it off i'm saying this yeah okay so this is this
is cool so now let me submit it should work hopefully yeah cool um if you mess up with these uh conditions
now or this wrapping then there's a high chance that you would run into an infinite loophole error
so be very sure or runtime index out of bounds that you're seeing so be very sure that you know be very
careful when you write this piece of code because this algorithm is easy in itself but writing the
## [61:30]
code is a bit of a challenge right so make sure that you practice these problems before you go into
the interview especially these conditions and the stopping part this part is easy but always make
sure that this this part sometimes you mess it up right and uh then it would become very hard to
debug into you so there's a code right i will paste the code there's nothing much the code the code is
easy but time complexity is o of n and space complexity is linear are you sorry constant
okay guys any doubts um one problem for homework would be this problem was all about finding the first
missing positive right this problem is not a leap code this is my invention kind of find the k missing
## [62:00]
positives right again now you'll be having two parameters
so now we're only finding the first missing positive this problem this follow-up question
would be finding the k missing positives where k would be given as input so for example if you go to
this problem and say hey for this number for this question find the value of k is 2 that means
find me the first two missing positive numbers in this case it would be in this case it would be
three and four in this case let's say k is three find the first three missing positive numbers in this case it would be two which is the first missing positive
number then five that is the second missing positive number and six that is the third missing positive
## [62:30]
number in this case let's say the value of k is six that means find me the first six missing
positive numbers so it should be one two three four five that is the first five missing positive
numbers and then the six positive missing positive number would be 13 right so try to solve this
question how will you solve this this will be given to you as a homework okay and you can reach out
to me with the approaches on my instagram because i'm not on discord so this is my id you can reach out to me on instagram with the approach i will take a loop
um yeah try to solve it but yeah any doubts any doubts you can also discuss it now for a while
we have 10 minutes of time so if you want to discuss
## [63:00]
but yeah things here let's take a poll next class uh we are going to try we will try to keep it
around 8 30 8 ish i will let you know on discord so please uh make sure you go to this uh the discord
probably 8 30 because someone was saying they have office so not keep it at 8 probably 8 30 so we can wrap
it up by 10 30. so probably keep it around 8 30 uh 9 to 11. this is just swapping right this is just
swapping so basically we want to check hey where will nums go nums i will go to nums of nums of i minus
## [63:30]
one right so again if nums of i contains two so two will go where go where two minus one that is at
position one right so we are just checking okay if nums i is two that is the current element is two then at
position one is two present if it is not present that means they're going to be unequal so we are going to
put two at its correct position and that's why we are doing the swapping just what we saw in the
duplicate number problem that's what it is 100 says they've understood cool um
wait uh okay i think i typed out to host and panelist thanks this is the code
## [64:00]
this is my other things last one is my inside the first one the second one is the homework like first
missing positive is what we solved key missing positive is a homework for you to make things
even more clear for you right it can be a follow-up question to this question but yeah this question
again is going to be the most important question but practice is wrong guys this problem is these
problems are important i mean it's not a very big topic there are one or two problems on this topic but
especially this question at least don't miss out a very important question asked in a lot of
## [64:30]
companies just go and check the where it where all it is asked you will understand how important this is
right so it is a very very important problem these type of problems now are actually like
like your students tend to miss and then then it becomes a problem
okay guys uh just think about this no how would it work right because you have to keep on doing a
while you have to keep on swapping
k missing same time publicity you just need an extra space which should be at the max
## [65:00]
um at max o of n yeah so yeah i mean time complexity space same space complexity can be
i don't even do that in constant space you need some extra space but linear space and time complexity
will still be the linear key missing question is very simple see
let's take this example here and k is six so here you are trying to find out the first six missing
positives so the first five missing positives are one two three four five here we are only running one
because one was the first missing positive here we are trying to find the first six missing
## [65:30]
positives so the first five positive first five sorry let's say k is seven okay so the first five
so first six missing positives are for sure one to six now what is the seven missing positive seven
missing positive is thirteen make sense similarly for one two zero if i ask you to find the first two
missing positives where k equals to two and in that that case the answer would be three and four
similarly let's say three four minus one other case and let's say the k is
is two so the first missing positive was two and the second missing positive would be
five right because c4 is present so you have to return this two pi here you have to return this three
## [66:00]
four you have to return this okay guys uh 10 is not missing right ishika where is 10 missing
oh okay okay sorry my bad yeah right so 10 is missing so in that case let me say t is equals to 8 so in
this case your answer will be 10 30 okay if it was 7 then your answer would have been 10 so yeah
this part this part is basically saying hey if what does cyclic sorting says this is the art of
## [66:30]
cyclic sorting right two should go to position one so if my nums of i is equals to two right if my nums
of i is equal to two that means my nums of nums of i minus one i mean two should go where two should
go to position one so that is what we are checking that hey nums of i is two so that means where should
two go two should go to position one so that's what i'm checking the nums of nums of i minus one in
other words nums of two minus one that is one right so if i have two two should go to position
one right because if i have a number between one to n considering zero based indexing two should go
to position one and that is why we are doing nums of i not equals to nums of nums of i minus one and
## [67:00]
it looks a bit weird i know so that's why in the last problem i took an extra variable to make things
easier for you but yeah i took that curve variable remember here i didn't take it because it's not
needed but i took that in the last problem because i wanted to make things a bit easier for you so that you
don't get confused okay guys i think you're already done there's nothing much to talk about for this
class just keep uh understand let's keep this again this problem is very important i can't emphasize
more uh so all these topics whatever we are like whatever i'm teaching is going to be extremely
important equally important they can get asked you are seeing this like you can see these companies
they're asking it in the last six months yeah i mean you should be very serious about all these
## [67:30]
things uh okay so in the next session probably we are going to start with stacks stacks problems okay and
let's see if the class is on 830 online i will let you know in the response so make sure that
you will get it you will get it uh you let you will be getting to know that by Wednesday cool
yeah linked list i think i've covered one class is enough for now i'm trying to keep more problems
for graphs and dynamic programming because those are harder topics my research as well then there are
trees we'll come back to linked list if it's required but these topics uh there's nothing much
to it i mean there's just you have to practice that's it more and more problems cool uh thanks guys
uh heaps we will cover heaps we will cover heaps we have two three classes i went to the syllabus at the
## [68:00]
start of the class so heaps we have classes right i mean just sharing the syllabus once again so yeah heaps is there right so you see
now we are at the cyclic sorting next we have stacks and queues we have done all these we have done
with backtracking so we'll get an extra week here because we've already covered backtracking we have
already have two classes on that so stacks and queues is going to what is what are we going to cover
in the next two classes and then we are going to start with high hips and hips and trite queues
then the important topic starts these four are the main four important topics my research is dp
graphs graphs though itself will take a month dp also around three weeks so yeah next class Wednesday
8 30 or 9 came i will let you know okay cool chalo bye take care good night and uh you can reach out to me on my
## [68:30]
instagram with the solution just let me know that you're from this court okay cool bye
## [69:00]
Thank you.
## [69:30]
Thank you.
## [70:00]
Thank you.
## [70:30]
Thank you.
## [71:00]
Thank you.
## [71:30]
Thank you.
## [72:00]
Thank you.
## [72:30]
Thank you.
## [73:00]
Thank you.
## [73:30]
Thank you.
## [74:00]
Thank you.
## [74:30]
Thank you.
## [75:00]
Thank you.
## [75:30]
Thank you.
## [76:00]
Thank you.
## [76:30]
Thank you.
## [77:00]
Thank you.
## [77:30]
Thank you.
## [78:00]
Thank you.
## [78:30]
Thank you.
## [79:00]
Thank you.
## [79:30]
Thank you.
## [80:00]
Thank you.
## [80:30]
Thank you.
## [81:00]
Thank you.
## [81:30]
Thank you.
## [82:00]
Thank you.
## [82:30]
Thank you.
## [83:00]
Thank you.
## [83:30]
Thank you.
## [84:00]
Thank you.
## [84:30]
Thank you.
## [85:00]
Thank you.
