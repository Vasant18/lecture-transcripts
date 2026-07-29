# DSA 4 | Basics of DSA | 22/05

## [00:00]
hey guys good evening
so did you guys practice the one practice question that i gave last day
were you able to solve it how did it go anyway that's going to be probably today's first
## [00:30]
or second problem so we'll see so like how do you solve it like did you take uh any extra
space to solve that problem or string pool concept uh i have a video on my youtube channel
so that i explained it really well here i can also explain it but since you are not learning
java so yeah this is not the class for resume tips but yeah prasanthi sometime later you
## [01:00]
can see we will solve it uh by here uh don't pay the solutions yet for people who haven't
solved it we'll take a look into that so do you want me to first start with that problem
okay let's take a quick poll let's take a poll on how many of you were able to solve it optimally
yeah i see most of the people are looking for guidance
## [01:30]
okay around 67 percent 68 percent i see people are looking asking to ask for me to solve
that question so anyway that i would do uh because that would be needed i guess okay cool
cool i think let's start the class now uh it's around 191 participants so let's go so let me
## [02:00]
see what are the questions for today
uh
okay cool
let me share the screen
okay so this problem says that you are given to integer arrays right one is nums one and nums two
right and they are sorted in a non-decreasing order again we saw in the last class that non-decreasing
order means uh that is basically a descending order where all of the elements are increasing
## [02:30]
uh not strictly increasing because there might be unique duplicate elements and there are two integers
we represent the number of elements in nums one and nums two array respectively so basically this
m denotes the size of this nums one and this n denotes the size of this nums two array the final
sorted array should not be returned by the function but instead stored inside the nums one so they're
saying that okay this is a sorted array plus this is also sorted array so what you need to do is you
need to like put all the elements into nums one like all the elements as in the elements of nums one
plus the elements of nums two and then sort the all combined elements of nums one and nums two and then
## [03:00]
that's it no need to return the nums one the calling function would like take care of it like
they would verify whether this number one is in sorted fashion or not after the elements in nums one
and nums two were combined now you might have a question like for example how can we store the
elements of num two inside nums one we can't right because nums one has a space of m but don't
worry nums one might have m elements but nums one space is m plus and that that is exactly what is
being told so you see with the first n elements you know so if you if you go through to accommodate this
nums one already has a length of m plus n whether the first m elements you know the elements that
should be merged like for nums one this is the original original uh original contents of nums one
## [03:30]
and this this rest which are padded by zeros are just for filling up the nums two values right so you
can consider it like this that the first first three elements are the individual elements or the
original elements of nums one and then the rest three elements are just being given to us so that we can
fill in the three elements extra elements of nums two because at the end we need to have the
combined array we need the combined elements right and we need that in sorted fashion so let's
quickly probably go and take a look at a few of the test cases that are there so here we have one
two three you would ignore this because this is just for the extra space after we combine these two
areas so this is one two three and this is two five six so if you combine these two areas it should
## [04:00]
be one two three two five six right and then if you sort it you would get this right so the areas
we are merging are one two three and two five six the result of this merge is this now another one is
one and another nums two doesn't have any elements right so if you merge it so so it will be one
only right because this is one and this is my elements so the merged output sorted output be one so this is zero and uh
here the nums one is zero that means it has no elements right because m is zero right and nums
two is equals to one so nums two is equals to one means when you merge it you get an output of one
so just let us take another example maybe to make this question a bit more clear so let's say nums one
## [04:30]
has one two uh four five and let's say seven and let's say two more elements of nums two right
so nums two has two more elements let's say that is like one and ten okay so if you merge it how would
you merge it let's say combine it let's take a let's let's make a combine array and if you combine
if you combine these two elements you would get let's copy all the elements of nums one and then copy all the elements of nums two right so this is the combined
array right after putting all the elements of nums one and nums two now what you will do is you need
to sort this array right you need to sort it and then what you would get is one uh one four five seven
and ten so this is this is what this is the answer right so you have to combine both the elements of
nums one and nums two right and then you have to sort it and this sorted whatever like when you
## [05:00]
sort it right after and this array sorted you would simply put it inside this nums one so is this
question clear is this question what are we trying to do let's take a quick poll
if anything is not clear please write it down in chat so that it would be helpful for me to
understand which portion which part of which portion should i repeat but i see 90 of people
appear with this one cool and this should be clear because i've anyway gone to the problem so having
said that let's take a very simple approach to solve this problem okay let us quickly see that which
## [05:30]
companies are asking this problem or you see it's asked in the last six months a lot like it's all
these companies right which have asked this problem so you can understand that these are actual interview
questions which are asked though it's a slightly easy uh it's a problem slightly easier side but still
it is getting asked right just to give you some motivation to solve these problems because if you
can solve these problems on your own you are like probably on the right path because all these are
actual interview questions so what you have to do is let me comment this out and let me just
create a new array right for example let's let's make a combined array which is of length which is a type
in the array and combined array is equals to new end and it will be of length n plus m right because
## [06:00]
the size of nums one and size of nums two okay cool now what we're going to do is we are going to
simply copy the elements right from nums one so point i equals zero i less than i less than uh okay one
thing uh yeah i less than n and i plus plus i less than m okay and what are we going to do is combined
array of i is equal to nums one of i right now we are going to copy the elements uh of uh the second
array into the combined array so j less than n j plus plus and we are going to have combined array of
## [06:30]
m plus j why because combined array has already been filled with m elements right so therefore m since
it's already filled with m elements so m plus j so j would be increasing its index if it is not clear i can
explain it again but this is should be fairly straightforward nums two right so that's it we
have now copied the array of combined like we have copied the elements of both these two arrays right
now what we need to do is we need to simply sort it so we have already a function for this arrays.sort
## [07:00]
combined array right and this is sorted right now what we need to do is they have said that you need
to put back the elements basically you have to like your answer should stay in nums one right because
they're going to verify nums one against the original answer right so basically they're going to
verify whether you have put the right contents in nums one or not so that is what we need to do is
we need to again run through this loop one and i equals zero i less than combined array dot length
sorry and i plus plus and this combined array sorry this nums one i is equals to just simply copy
## [07:30]
combined array i and you should be good you don't need to return anything because it's void the final
sorted array should not be returned but instead be stored inside the array nums one so we are done so
just quickly run through this and it passes all the samples cases quickly let's understand the time
complexity of this the time complexity for this this is o of m right so we'll quickly write it down the
time complexity for this way is o of m plus traversing the next array is o of n right plus
they're sorting it so o of m plus n log because now the we are sorting the combined array the combined
array size is so what is the time complexity of sorting sorting is n log right and what is the value of n
## [08:00]
like what is the size of this combined array it is m plus n so it is m plus n log m plus n right
and are we doing anything else plus we are again copying it so it is over m plus n right now which
one is do you remember the chart which is the chart that i just showed you a last day always remember
this that is o of one is always less than o of log in less than o of n less than o of n log n
less than o of n square and so on okay so according to this chart which one is the highest or the worst
## [08:30]
that is n log right because o of m o of n plus n o of n they're fine they're linear but this one is the
worst so overall time what this time complexity comes out to be this right cool now we do anything in
terms of now what is the space complexity so the space complexity we are taking an extra space of
this combined array and for that our space complexity comes out to be o of m plus n right so time
complexity is o of n plus n log n n plus n and the space complexity is o of n plus n because we are
taking a new uh we are creating a new array that is the combined array uh is this in clear
## [09:00]
clear so far any doubts you can put it down
no number one can't have zero as an element no it can have right it can have but it doesn't it won't
see see the constraints here so does it say that it won't have any zero it would have right but it's not
going to matter because you know the length of the uh nums one and you know the length of nums two as
well so even if it has a zero right and it lies within the first m elements then you know that
## [09:30]
zero is a isn't is a is contents of the nums one array right if it lies after index m then you know
that it is it is like not a part of the number so consider this case right so let's say you're an
array like this zero one two zero zero zero zero okay and let's say your nums two contains two three
so now you and here it would be given an m equals to three and it would be given an n equals two right
so n equals two is pretty straightforward but m equals to three you know that these first elements are
actual at the actual real elements because they're given and given the size of the nums one
array or the actual size of the nums one array beforehand right so if zero lies within this zero
## [10:00]
to m minus one index you know that this zero is actual element of the nums one array but anything
after m minus one index that is these two you know that these are just pillars these are not
the real elements of nums one array but it is just the extra space given to accommodate the second
make sense any more doubts any more doubts
yeah you can also do i plus j but in let's inside c okay see i initialized uh where okay i initialized
int i equals zero inside the fall loop so if i try to access this i here it would give me a compiler
error because this i doesn't lies outside this i doesn't have any uh significance outside this
## [10:30]
fall loop right and we have to use this i over here right we could have done like that in that case
we should have we would put we had to like cut it from here paste it here and then we could have
done this i plus j but it's fine right we know that i i's value is m right i's value would be m
at the end right because after it has like fast or like after after it is iterated throughout the entire
fall loop scope the i's value would be m you know so that's why we are leveraging that anyway we have
this value of unknown from here we can convert array to string and content i didn't get you why
## [11:00]
would you need to convert it into string combined array div is nothing it's basically this is your nums
one this is your nums two you're putting this four five seven and one ten just copying the elements
into this combine like you see let me just copy this over here see this is your nums one these are the
actual elements where is m equals to three because you know so what are the actual number of elements
of nums one n is equals two right of nums two you're just copying the elements of four five seven
and one ten and putting it into a combined array that's it this is what the commander is significant
signifies and then you're sorting that combined array that will give you the answer but since it has been
told that you need to store the answer in nums one therefore you are just copying the combined
## [11:30]
array two that's it what else
any more doubts any more doubts it's fine you can ask it's not really sure
test case 3 is not faulty why would test case 3 be faulty
uh yeah but why do you like need ie right i mean why are you adding the complex to five and you can do it
with them uh in java you have a function to sort i mean and that sort generally uses quick sort so
## [12:00]
i i don't think you can just do much like that yeah time complexity would be n login
any more doubts like this problem is still not done okay there are layers to this problem we just did the
brute force approach because see one more thing is always when you are starting off problem solving always
start on the brute force approach right there should be no shortcuts uh the simple reason is you can
build up you can add more layers to the problem and you can take a smaller problem and you can
optimize it right and based on that your code you would slowly gather this intuition of optimizing a
## [12:30]
problem both from the time complexity perspective as well as the space complexity perspective if you
directly jump into the optimized solution it will make no sense to you right unless you get to that
experience you have solved a lot of problems now you have that experience i don't even want to get
into the brute force stuff let me just try to optimize it before till you reach that stage right until
you are at a stage where you can even code out any brute force solution uh comfortably uh don't just
getting to the uh directly using uh you know uh to the optimized approach first that is size of
increases i didn't get you in that question but i think uh we are good right i mean i think this
## [13:00]
this part is clear right it's a very it's a very straightforward approach where your time complexity
comes out to you of m plus n log m plus n and the space complexity comes out to you of m plus n
so i think this should be clear right yeah i see 95 percent of you guys are good so that's really
great so now let's continue okay so now can we improve it right so i think let's see if there's any scope to improve it so
whenever there's a choice between time complexity and space complexity always remember that you should
always focus on the time complexity part right because space you can still have more space you
## [13:30]
can always have more space you can spend more power uh you know you can spend more on computing power
and you can get some extra space but time you cannot really buy time right so time is it's the most
importance of the most more significance than space space is also important but most of the time when
interviewers would ask you to optimize your solution always think in terms of time unless you see that
okay i mean you can't really do anything with the time then then uh think in terms of space but generally if the
interviewer asks you to space optimize your problem they would generally mention it that hey i think
this this requires extra space you can optimize it in terms of space um but generally the interviewer
asks you to optimize your problem always think in terms of time complexity because time complexity has
## [14:00]
a more significant has more significant than space complexity however i said that space is equally important
so now how can we improve it so let's see so one thing for sure is do we need this combined
array in the first place i mean i mean do we really require this combined in the first place i don't think so
because see here there why are these extra zeros here for these extra zeros are already there to accommodate
the elements of num2 into number one so when the nums1 is already giving us an option to accommodate the extra
elements of nums2 in nums1 then why do we need this combined array we don't need this combined array right because
this comes one already has it it already has extra spaces to combine uh to accommodate our secondary elements
## [14:30]
so all we need to do is we don't need this combined array we don't need to go copy the elements of nums1
we will also already concentrate copy it and what we'll do is we'll simply do this where m plus this
loop will be there right and then we'll just sort nums1 and then also we don't need to like since
we since we were copying the elements of command we don't want to do it because we're directly sorting
nums1 and when we do this our space complexity comes down to o of one now we don't need any extra
space right and a time complexity comes down from this too we don't need to like do this and this o of m is
## [15:00]
not required because we don't need to traverse the nums1 array um then we also don't need to do this
that means we don't need to traverse to the combined array so this is also removed so we better the
time complexity but overall worst case complexity still comes out with this because obviously the
sorting is involved but at least we have optimized in terms of space that means we have now got this
space complexity down to o of one but can we again improve it further because though we did a bit of
betterment in terms of time complexity the worst complexity still comes out to be in log in terms
and log in terms so can we probably move this to a linear solution uh in one of our last problem
squares i think squares of a sorted array right that's the problem we saw we saw that since the array was
## [15:30]
already sorted we leverage that sorted uh property of the array to come to a better or a linear solution
right here also both these areas are sorted right so in that case can we leverage that sorted property
of both these areas to come up with a linear solution and optimize uh this solution in terms of time where
we don't need to perform this extra sorting that's something we're going to look at but till now whatever
i've covered is that clear so that so i will remove this this piece of code are there any doubts
no question it's not always like that don't generalize right at the start uh just try to take
## [16:00]
each problem right and what i would be doing is i would be like making you solve problems topic wise
right so you would start for finding patterns in the problem itself so i would like make you solve
your problems topic wise and once we have covered most of the topics then i will start solving
miscellaneous problem right when you solve miscellaneous problem there because when you're solving
problems topic wise it's good to start off it it's good to know that you know it's good to identify
the patterns but if it's only solving problems topic wise then what happens is when you get a
miscellaneous problem interview that problem doesn't shout that hey i'm a dynamic program or i'm a tree
problem right so how would you figure out how would you apply that pattern to that particular problem
so that is very important to solve miscellaneous problem as well
## [16:30]
what i've done is i have removed the combined array right because the nums1 already has an extra
space to accommodate the nums2 element so what i've done is just forget this i have simple okay this
should be nums array that's one so what i've done is i have taken the nums1 array and in this extra
space this this index starts from m plus uh j right j0 so the first index would be three plus zero that
is three that is this index then j plus one that is this and this and so on so what i've done here is
uh just a second this should be j equals to m and this should be
## [17:00]
j minus okay just a second uh this this uh this should be j equals zero j less than n and this
should be m plus j yeah cool so what i've done is i've simply copied the elements of nums2 to here
like in the extra space that was accommodated to us in nums1 and then we simply sorted
the nums1 array and that gives us the answer and we move this combined array logic
this is pretty straightforward right nothing else we have nums1 array which can accommodate nums1 as
well as nums2 so we what we did was we copied the nums2 at the end of the array right where the space
was given and then we sorted that's it but now since we are doing the sorting the problem is that we
## [17:30]
are since we're sorting the array it is it is increasing our time complexity to o and login right
but we want a linear solution we want to bring the solution of o again so space complexity side we are
already doing the best it is constant time but can we include that time complexity and that's what we're going to look at okay
now forget everything and let's take a look at let's go back to the problem and see how can we better it
cool so for that let's take let's take a quick look at this problem i don't know why this this problem
should have been given only code first and then this problem because this problem is slightly harder or
## [18:00]
trigger version of this problem but it's fine nevertheless it's cool we'll solve this problem
so now let's take a step back from this problem let's forget this problem and let's understand that
let's say we have these two areas in sorted fashion okay let's say this is nums1 and this is nums2
let's say we have another element that's a typically set okay okay now what we are doing is
yeah so now what is being asked to us is it's a very similar problem to this that create a new array
## [18:30]
okay which will come which will have both these elements of nums1 and nums2 right
and they will be sorted so first you can consider like this 3 3 you will just you will just putting
all the elements inside the array and then you will just sort it right so your output will come
to 11 12 22 23 33 45 and 49 right basically what we did we combined these two elements into a new nums3
array right and here then we sorted it out now this this has a time complexity of n log right or n i mean
exactly this time right now our question is can we improve this time complexity to o of n like can
## [19:00]
we do this in linear time in other words can we improve this time complexity from this
from this to o of m plus m it is basically linear right how would you approach this so let's say
that we have two pointers okay that is one pointer is actually so forget about two points think like
this you are going to you so in order to do this in linear time what you need to do is you need to
## [19:30]
fill and you need to traverse this array right you need to traverse all these elements right and when you
traverse all these elements so see i'm giving you the intuition right i'm giving you that how to come
up with this approach i'm not giving you the solution i'm always telling you the intuition right so that
you so you understand it from where this approach is coming from or how am i thinking towards the
solution that is very important so see when i talk about that hey i have to make it linear from an
n log in solution right so now what i'm thinking is okay if i am thinking in a linear way so first of
first of all sorting is out of the equation so now if i don't if i am not able to use the sort
function or actually sort the array then and i have to and but at the end i have but this at the end
is nums3 should be sorted so now my problem is reduced to i have to traverse the elements of nums1
## [20:00]
and nums2 exactly once i have to traverse each elements of this nums1 array and nums2 array exactly
once and i have to insert the elements in nums3 in such a way that nums3 comes out to be sorted
right so again i have to ensure that i would only traverse nums1 once and i would traverse nums2
only once where each element would be traversed or accessed only what processed only once and
while doing so i have to ensure that nums3 nums3 array would be filled in a sorted fashion linearly
## [20:30]
so now ask yourself this question that what should be the first element of this nums3 array so this is
the size of this is three and size of this is four so ideally we have seven spots to pick right so one
two three four five six seven right so now what should be your first element that should come in nums3
the first element should be the the least number of this and the least number of this and whatever
minimum okay so let's write it down so let's say x is equals to or least number okay least number
of nums1 and least number of nums2 right or we can also write like this minimum number of nums1 and
## [21:00]
minimum number of nums2 right and whatever is the minimum of these two numbers is going to be here
right because nums3's first position should contain the minimum of these two numbers right make sense why
again see nums3 since it is going to be sorted in an increasing order right the first element is going
to be the least element so how can you determine the least element from this and this it is going
to be the minimum of this and it is going to be the minimum of this do we need to consider no it is
## [21:30]
not going to the minimum at all because it is these two numbers are not even minimum in this nums1
array itself so how would it be minimum in nums3 right similarly these two numbers are not even
minimum in nums2 array itself so how would you how would it be minimum in nums3 so doesn't these
these are not candidates for the minimum number right but these two numbers like they are since they
are the minimum current minimum of their individual array itself so they are good candidates to become the minimum
right in this nums here so that is why we have to say okay what is the minimum nums1 and what is the
minimum nums2 and we will take the min and we'll fill it up okay so now what is the minimum nums1
pretty straightforward we can calculate it in o1 time that is nums1 of 0 right and this should be
nums2 of 0 that is the first element in this order decreasing order okay and the minimum of them
## [22:00]
would be filled up here so in this case the minimum of 11 and 12 is 11 so 11 should be filled up
here cool now 11 is processed we don't need to take it into consideration because 11 is already filled up
right so therefore let's consider that we have a pointer let's say p1 or let's say p and we have
a pointer that is q here okay we are keeping a pointer just to keep a track that which all elements
are processed so let's say since 11 is processed from nums1 right you would move this pointer to the
right right which denotes that hey 11 is processed so you need to process from 20 to 33 and you need to
process from 12 20 40 by 49 okay now what is going to be the next minimum element now we have to fill the
## [22:30]
next minimum element again that same logic that hey 11 is already processed so we don't need to take care of this
so now our search space is this and this do we need to concentrate 45 49 no right because we already
know that 12 is the minimum among these three so definitely these two numbers these three numbers
cannot be the minimum similarly do we need to consider 33 no because 22 is already minimum i can
see that because they're in sorted fashion see this is this is why sorted property is important and
this is how you're leveraging the sorted property right so therefore we have to compare this nums of
1 nums1 of p and nums2 of q right so if i find that okay nums1 of p is greater than
## [23:00]
oh sorry less than nums2 you can also have equals to as well equals is also fine nums2 of q that means
what that means this number is smaller right this number is smaller so 22 should go in because 22 is
less than 23 and so so what you need to do is nums3 dot and nums1 of p right and what else you need
to do you need to increase this uh okay sorry this should be 12 right sorry so this should be 12 but uh
because uh okay so but let's come back to this let's come back to the pseudo code so what are we
## [23:30]
saying is if my nums1 of p less than equals to nums2 of q which was the previous case right 11 was less than 12
right p was initially here and q uh q was here right so 11 was less than equals 12 so we added
11 here and what we did we did a p plus plus else if that's not the case if that's not the case that
means nums2 is greater uh nums1p is greater than nums2q that means this number should come in as we just
saw here so therefore else in that case because the minimum number should come in else nums3 dot add
nums1 nums2 of q and now q is added so q should be plus plus therefore now q would be pointing to 23
because 12 is done 12 is inserted 11 is inserted and that's how the these two pointers are actually helping us in
## [24:00]
giving you a track which are all of these elements are inserted right now what you will do is you
will follow the same logic that hey which is greater 22 or 23 22 is greater right so it will come here
22 is less than 23 so you will add 22 here and now we will do a p plus plus therefore p is processed
to 33 now again this is processed this is processed which one is greater which one is lesser 33 or 23 23
so we'll insert 23 here and q will be plus plus it comes to this condition right so we get q now which
one is greater 33 or 40 which one is lesser 33 or 45 because p is pointed here and 45 is p is pointed here right
33 is lesser so it will come here right so it will add 33 and you do a p plus plus now p is done p is
## [24:30]
has traversed all the elements of nums1 but q is still left q is still left q is still left q is still
left and we can see that there are two more places to fill it right we have filled i guess one two
three four five elements there are two more elements to fill in so when we have already traversed one array
we have already exhausted one array completely can we safely say that whatever array is left just simply
blindly copy those elements over here because because since they are sorted since this array is sorted in itself
if we just copy these elements here if the resultant array would be sorted because anyway we combine these
two elements and while combining these two arrays one of the areas got exhausted that means there
## [25:00]
was no element in that no element there was no element left for that other array right so that
means that other array was already inserted in a sorted fashion and now we have some elements left and
those elements are sorted in itself so if we just blindly copy them the resultant array would be sorted
because the nums1 was already processed before right and nums1 there's no element to
left to process here now we have some elements left in num2 and these elements are sorted in itself
because nums2 just sorted array right so therefore we would blindly copy the elements of nums2 over here
this could have happened over here as well let's say this was uh let's say this was 45 right and
let's say this was something around 50. so you would have inserted 33 here then the p would have
## [25:30]
pointed to here and q would have pointed to here right and we would have inserted 45 over here then
q would have been done and there would have there would have been one element left but p 50 was still
left to process or let's say there were more elements 50 100 150 right 150 in that case q was done
q was done because q has already processed 45 let's remove this 49 so then what we have what we would have
already done is since these since nums2 is already done right and there are still three more elements
left to be processed you would simply blindly copy all the elements here and since these elements are
in itself so the resultant array would be sorted so here you can see that you are traversing these two
## [26:00]
arrays only once in a linear fashion and hence the time complexity comes out to be o of n plus m
and that's it because you are traversing this n and m so therefore the time complexity comes out to
be linear that is o of n plus n and you don't need to sort the array what you need to do is you need to
insert the elements of this array and this array in such a way that they are inserted in a sorted
fashion and when you do that we are inserting the elements in the combined that in a sorted fashion
you ensure that you don't have to again go back and sort the array right because you are you are
maintaining an order and you use the two pointers that is p and 2 to keep a track that what all
elements are already being processed any doubts here like i would this would be a nice first let's
see how let's take a poll and then we'll take a look at it no we don't need okay let's consider
## [26:30]
a case where numbers are equal okay so let's take this case
let's take this case now one two three and two five six
okay one two three and two five six so let's quickly run through this so p is pointing to what
p is pointing to one and what is q pointing to q is pointing to two right so now p or q which is
lesser one is lesser right so it will come here right so one is inserted now p is at p the one is
done so p would be plus plus now p or q which which is lesser they're equal so you can either take
## [27:00]
this two or you can either take this to any of your calls so either you can do like this that if nums
one like see both are equal so you can take any of these two so either you can take it from p or you
can take it from q here i chose to take it from p because i'm saying that nums one p less than equals
to nums to q then add it from p itself so add it to two at two at this two of nums one here because
it doesn't matter right and increase p that's fine you would have alternatively what could have what
we would have done is we could have removed this equals two from here and in that case what it would
have done is this when when these two numbers equal they would have fall fall they would have fell here right
in this s loop and in that case what would have happened is we would have picked the two from q
## [27:30]
so i chose to do it from here for you if you want to do it from q if you want to take the equal number
from q you can do that in that case you don't even don't you don't need that because we have
pretty much the same right so now you're filled with one two and you pick this number from two so
p is done and your p is here right now which is lesser two or three uh two is lesser so now you
fill it up to two and you increase q right because it falls under this loop so q comes here now two
three or five which is lesser three is lesser right because it comes under here your p is now done
process all the elements of nums one and you are still five six left to process so simply
blindly one copy that and you are done okay i will code it it's it's this is a pseudo code so
## [28:00]
i don't have a problem for this to code it but okay let me type it down so let's say while um
your initial so let's write the code here i don't know i don't have a question for this but i think
there is one question more to sorted list then we will come across a similar thing that uh would again
code it but it is basically a linked list that is why i couldn't i didn't choose that problem because
we have not thought i'm not talking to you right but anyway uh you will have something like this
p equals to zero and q equals to zero and let's say while you know your p is less than this p is less
## [28:30]
than m and let's say your q is less than n right okay so now your if you're this one
copy this if your nums one of p is this is if your nums one of p is less than equals to nums two of q
then you will do this else you will do this right and then we have to check right if there are any
## [29:00]
elements left of p right so it might happen right the first uh the second error got exhausted with
the first error didn't get exhausted so you have to manually copy in that case so what we'll do is
nums two is nums three dot add nums one of p plus plus right similarly
while q is less than n
and we will be done oh this is clear this quote right i mean this is straightforward so what we're
## [29:30]
doing is we are just following this logic right till p is less than m and q is less than n that
is both not both that is not exhausted and when it comes out of this while this means that one
of the array got exhausted so if this array got exhausted we are adding nums one of p uh sorry if the
other i mean if there are still elements left in this array we are simply copying the elements to
nums one nums three and if this if this array like if q is not exhausted that means that there's still
elements that in nums two that needs to be processed so we are randomly copying the elements that's it
that's what do you mean by c plus we can go like into pointer
## [30:00]
this is uh see i mean when you're adding the remaining elements it means that your other other
array got exhausted right so if you see here if you see here uh where did that test case go
see
and you have this right one two three and let's say four five so let's say you're on nums three
## [30:30]
array you filled one two three right and now your other array has got exhausted your p has completed
all the work but your q is still pointing to four five so now you need to also add these elements
right because these are unprocessed elements so that's this is what this is what this loop will take
care of and it will simply add copy four five at the end of this array and since four five is anyway
sorted in itself so the resulting array would be sorted simple right
yeah we are going to apply the same logic and that's why i kind of asked you to solve this
question i mean i kind of made you to solve this question because it's going to be an extremely
important logic like whatever just now what i thought okay this is going to be an extremely
## [31:00]
important logic for merging this is what you call merging two arrays or merging two solid arrays
and you would have a lot of implications going forward right you would find a lot of problems
where you know you you would be using this even when you would be solving interval problems right
it is google's favorite problem side so you will we will actually see you know these these things in
action so this this part is a very simple logic but this this idea is very important
okay so now whatever we learned here right with this concept of merging now let's come back to this
problem and see whether we can apply the same logic over here or not right so let me just probably
## [31:30]
comment it all right and now so we understood how can we merge these two things right so we had this idea
now what we're going to do is we want to apply the same concept of merging over here so again coming
back to this problem what do you have we have sorted numbers we have sorted numbers right same same
problem same problem like whatever problem we just discussed this problem is exactly the same the only
problem here is you cannot take an extra space like here you guys i was taking an extra space of num3
right here i cannot take that extra space and instead instead i have to fill in the values in the nums1
## [32:00]
itself like in that problem in the problem that we just solved right now we had a nums1 we had a nums2 and we were
having a separate array where we were filling uh we cleared a separate array called nums3 where we were
just filling in the elements of nums2 nums1 and nums2 by merging these two elements using two pointers
approach here the only difference is that you cannot take an extra space you cannot create a new array of
nums3 and instead you have to fill all the values inside nums1 uh in itself right so how do you do that
because we don't we want to avoid extra space and we won't want to go we won't want to take any extra space
so how do we do that so one hint is here in nums1 right here in nums1 nums3 here in nums3 when we are taking this extra space
## [32:30]
where did it go where did it go yeah so what we are trying to do is we are trying to fill from left to
right so in other words we are trying to fill from uh we are trying to fill the minimum elements first
right now here if you try to fill the minimum elements first the problem is since now if you
try to like here we don't have we can't use an extra space right so if you just fill in the minimum
elements you and let's say one and let's say this is nums1 right so now let's consider let's understand
the problem if you directly apply this approach here what is the problem that means so nums1 is this
and now remember that this these are the original elements this is just for
## [33:00]
and getting the space for the combined array okay so now the problem is let's say one is
less than two right because you want to fill the minimum elements now one and one and who is this
uh one is this right no let's take this case uh let's say this is two and let's say this is one okay
let's take this this case okay so now which is less two is less or one is less one is less so therefore
previously what we are doing is we're creating a separate array where one would be coming here
right and your p-pointer would move to here and the q-pointer would remain here right but here the
problem is if you directly try to fill in nums1 you remove two you are overwriting this two and
## [33:30]
you're filling one over here so the result what happens is the two that was here it is still not
being processed right it was still not being processed and since you're overwriting this two
this information is lost it is gone so it will result in wrong answer again initially this was two
this is one so now one and two which is less one is less so you want one to be filled up in nums1
over here at this position because one should come here but how can you fill one over here because two is
already not processed here so it will get result in a wrong answer because when you insert one here your two is lost you're
you're overwriting this two and you're
## [34:00]
is not processed so the issue is this
## [34:30]
so therefore what you need to do is you see that if i start filling nums1 from backwards again i can't take extra space i have to fill in nums1 only i cannot use a nums3 so therefore i cannot have extra space but hang on instead of filling it from left to right instead of filling it from left to right if i start filling it from right to left that is completely fine right because here these spaces are accommodated for nums2 so these numbers doesn't make any sense so even if i overwrite the zeros it is fine for me as of now right so can we think of an approach where we start instead of filling it from left to right we would be filling it from right to left and if you're filling it from
## [35:00]
right to left instead of getting the minimum number we have to get the maximum number first right so you can think of it in this way that when you're doing from left to right you're thinking okay what is the minimum number give me that minimum number because the minimum number should come here at the left but here what we need to do is we need to put the maximum number because now we are doing from right to left so we have to first fill in the maximum numbers and go from right to left so therefore what we have to do is you have to see okay what is the maximum number so this will be our modified nums1 right okay no let's not do this so we'll say okay what is the maximum number of nums1 okay so let's see our p would initially point here and the q would now point to the end why it would point to the end and not at the start because
## [35:30]
we are now interested since we are now filling it from right to left we are more interested in
finding the maximum number so how can we find a maximum number the maximum number of nums2 will
be at end with the end and nums1 would be at the end because to find a maximum number these numbers
## [36:00]
and these numbers are not candidate numbers they make no sense because they are we know that
already there's a number which is greater than 1 5 so why not take this and take this into
consideration and leave this one now right so maximum would be between 3 and 6 that is the
maximum number of nums1 and maximum number of nums2 and the maximum of these nums1 and nums2
would be my maximum number that would be filled here in the combined array so here 6 is greater
so i can simply do 6 and i can just decrease q right now i will instead of increasing q i will
decrease q right because i will now traverse networks and process these elements now between
5 and 3 which is the maximum 5 is the maximum and imagine see here i'm overwriting that's fine
i can override because these numbers doesn't make any sense so now 5 is maximum so now u is gone
## [36:30]
so now which is maximum 3 is maximum now 3 is maximum so i fill this with 3 and now again let me
get a border here let me give a border so that you understand it okay this is this is what the elements
are so now your p moves here all right and which is maximum your maximum is so p is pointing to 2
and q is pointing to 1 right so your maximum is 2 so 2 would be filled here right 2 would be filled
here we need to take another pointer actually let's say r r would be pointing to uh so p is pointing
to nums1 you already know right what they're doing you're introducing another pointer over here this r
## [37:00]
this r would basically tell you he uh i consider r as the combined pointer i mean a pointer to the
combined array uh if this is complicated let us again do it from the start
let's take this sorry m is an r pointer i should have counted all straight so again just so that
to avoid any confusion let's take this as two one let's take this as one that's what we're doing
right so initially your p is at this p is pointing similar to the previous form right p and q very
similar to the previous problem they are just pointing to the p is pointing to the last element of the
original nums1 array and q is pointing to the last element of the nums2 array and r is pointing to
## [37:30]
the index in which your current element would go right so r is basically the index right so here you
are adding nums3 dot add right so consider this r as the index of that another array you can think
like this here we don't have another array uh here we are doing it in nums1 itself but r would hard
is simply the pointer where your maximum element would go let's think like this so again three and
six whichever is greater six is greater right so your r would be decreasing by one now r would fill up
this space and your three uh since you filled up three so your q would move by one position three and
five which is greater you would fill five and since you picked it from q your q would move to one now
## [38:00]
one and three which is greater three is greater right so now your p would move one position to its left
okay right and r will also move one position to the left here r would be here because you have
already processed three already processed five six right okay now um so i would fill here now so two
and one which is greater two is it so i would fill here and your p would move one position here or r
would move one position here now two and one which is greater the two is greater right so it will fill
two here and now p is done so all you need to do is all you need to do is so r is done right i will
## [38:30]
now point here all you need to do is you have to just copy the remaining elements of nums2 here that's
it you have that is this clear let's take another piece let's take another piece let's now take this
original case it's again do a dry done things will be more clear so this was the case this was the
case where your nums1 got exhausted right so when your nums1 is getting exhausted what it would do
is it will simply copy all the elements of nums2 in nums1 that's it because all the elements of nums1
are already being sorted so they're already inserted somewhere after that so nums2 is left and nums2 are
already in sorted order so just blindly go and copy the elements in nums1 and even if you're overwriting now it's fine
## [39:00]
see here we over here it was two right and we overwritten it into one but that's fine because
all these elements of nums1 are already processed so there is no chance of data loss because nums1
is exhausted means that nums1 elements are already processed and already put in a sorted fashion in
nums1 itself so nums1 is done so there is no chance of data loss so therefore you can go and
blindly copy all the remaining elements of nums2 in nums1 now let's let's consider a case where
there would be elements left in nums1 but nums2 would be exhausted let's take the reverse case
so this will be the reverse case so nums2
is equals to 256 okay so now what your p would be pointing to here
## [39:30]
your r would be pointing to the end obviously because we try to fill it from the end and what
your q would be pointing to here right so six and five three which is greater six is greater so
do this r would now be pointing to here your q is now pointing to here five and three which is greater
five is greater so now your this would be filled by five the r moves to here the q moves one place here
q and sorry two and three which is greater like this three or this two three is right so put three
here your r comes here your p comes here right so now two or two which is greater you can pick any
## [40:00]
one of them let's say we pick two so now your uh this is two right and your r comes your p comes here
your r comes here okay now one or two which is which is greater two is greater right so here put two q is
now gone q is nums2 is exhausted r comes here right q is exhausted now whatever you don't need to do
anything because this means that you have to copy so p is left that means nums1 all the elements in nums1
are not processed yet so let's say there could have been a zero here as well right and let's say your p was
## [40:30]
here and your r is here right so that means that zero and one are not processed yet and your nums2 is
exhausted so now what you have to do you have to blindly copy 0 and 1 in nums1 itself because they
are sorting itself but since we are doing it in place in nums1 itself it is already copied so we
don't need to take any action so if nums2 is exhausted we can just end the program because this nums1
i mean the remaining elements that are not processed in nums1 are already sorted and already presented
so we can simply exit the program however in the other case that we just saw over here if nums1 was
getting exhausted in that case we have to fill nums2 because we are at the end we are copying the elements in nums1
## [41:00]
right so if again if nums1 gets if nums2 get exhausted we don't need to do anything because
the remaining elements are nums1 and they're already in sort not right but if nums1 gets
exhausted and there are elements left in nums2 as we saw here then we need to go and finally copy
elements into nums1 right is this thing clear is this thing clear i know you guys might have a lot of
questions let's take a quick poll
## [41:30]
why can't i launch it yeah can we have a poll
but anyway uh till that time the poll is being done uh please if any if you have any doubts please
## [42:00]
write down in chats
i see 90 of you have understood this which is very fine which is very nice actually
cool i see a lot of movies and uh cool so now what we're going to do is we're going to code this out
quickly and obviously the time complexity for this is o of m plus n like there is no sorting required
and we have brought it down to o of like we are not performing sorting so it's o of m plus n and we
are not using any space so it is o upon so our time complexity is basically o of m plus n this is
going to be our final time complexity right cool so let's remove all of this i think this is clear
## [42:30]
we'll just simply code this out so what you're going to do is let's move everything let's reset the code
and uh what we need to do is we don't need to create any command again we need three pointers
okay one is going to the p that will point to our minus one our q that will point to n minus one and
our r r will point to nums one dot n minus one at the end of here okay now why our p is greater than
## [43:00]
equals to zero right what we're going to do is we have to check if our if our q okay if our q is uh
less than zero that means what that means that all the elements of nums two are being exhausted so
there are elements left to be processed for p i mean the nums one and nums one are already in
sorted order and already copied inside nums one so in that case we don't need to do anything and we
simply need to break outside this while what would be this loop we will just check after this we'll just
just check the condition but now let's keep it blank but here we understood that if there are no elements
## [43:30]
left to process in nums two we would simply break out okay we don't need to do anything now if we will
see that okay if there are elements left in so now if it doesn't break out that means there are elements
left in nums two now let's also check whether the elements left in nums zero uh nums one right that
means if p is greater than equal to 0 and nums uh one of p is greater than equals to nums two of q that
is the case what we'll do is we will simply add nums one of r minus minus is equals to and nums one is
## [44:00]
greater so nums one of p minus minus this is like a short hand so you can write nums one of r
equals to nums one of p and then you could have done r minus minus p minus so this is just
else what we'll do is nums two sorry nums one because we are copying elements nums one of r minus minus
is equals to nums two of q minus right and this will run till your uh okay so this will run till your
is still all the elements in t are processed right isn't it out here
## [44:30]
isn't it out of the code
um so i think um so i think this you can also write like this and r is greater than
## [45:00]
this would be better i guess yeah because r is greater than equal to zero means that
your uh so this r is basically pointing to the combined length right so till the time it is not
zero we'll continue it okay that would ensure that you know all the elements are being filled
up in nums one in case we find the nums two is exhausted and the elements left in num one then we
can break out then we don't because i know that they're already announced when they're already in
sort of fashion but in case let's say nums two is uh being uh nums one isn't exhausted and there's
still elements have to be nums two in that case what you will be doing is you will be checking that
## [45:30]
hey there are elements there are elements in um that like p is like nums one is exhausted so it won't
enter here that's why you had this check of p greater than equal to zero or not if it is exhausted
then we'll keep on copying elements here right till the time r is equal to you so that's it
let's have a quick poll again in the course
nums one r minus minus is equal to nums of p here see here what we are doing is this
is equivalent to writing as like this this is exactly equivalent this next this line of code
is equal to writing it like nums one r nums one p and minus minus p minus this is a post fix operation
## [46:00]
these are basics of programming this line is equivalent to this line if you want to write
it like this fine but if you write like this this kind of is a swag cool just notice i think it's accepted
let's just run it yeah that's it beats 100 cool any doubts this was not an easy problem at all like
especially for being a beginner this is kind of hard i would say a bit on the medium side i would say
90 percent of your pool p and q values is p is pointer right p is basically a pointer to your nums
## [46:30]
one and q is appointed to your nums two at the end that is what that is according to the algorithm
right this code is not being an extra thing i just copied the pseudocode that i just showed you and i just
uh sorted it out right looks like a very new solution uh i guess people solved it i don't know
how you guys did it but yeah is there any doubts you can probably this would be a right time to
write it down in charts p is a pointer to their loss no p is a pointer to the last element or the
## [47:00]
current element that we need to process in nums one q is the pointer to the current element which we need to
process in nums two and r is the pointer to the element in which where we need to insert the combined
## [47:30]
okay uh let's take this case only now
so see this is our first a and this is your second uh
## [48:00]
right so your q is pointing here sorry p is pointing here q r is pointing here and your q is
pointing here right so now you're between your p and q right between your three and six right which
is greater six is greater so this r now moves here three uh sorry p is still here and your q moves
here right so now between three and five which is greater this is greater so r moves here and your q moves
here right now uh p p is three right and this is two right it comes to this case uh runs p is greater than
## [48:30]
because this case right so now your p comes here and your r comes here it fills three and it comes
here right now compares two and two so it comes to this condition right so it comes to this condition
right p is greater than equals to two in that case p is reduced to here this is filled up with two
and your r comes here right now one and two which is greater two is greater right so it picks fills two
here right r now points here your q is done q is done right so in the next iteration it comes here and
## [49:00]
you see q is less than zero so it breaks and you get the output cool
line 11 bp greater than zero no right i mean you also need to process the remaining element p greater
than zero means it is here to process the first element
no uh the lower first was for the previous problem where we are using an extra space right but here we
cannot use that extra space right from the left to right because if you are using that extra that's
what i explained right i mean when i was using that extra space when i was if i start inserting
## [49:30]
from left to right i mean from the lower first then what would happen i would have been overwriting the
elements so that is why i started from the right to left so that i don't override the elements and that is why when i'm
starting from right to left i have to use the greater first approach
little leak okay three minutes next we are going to solve a similar problem only we are going to solve
a similar two-pointer problem so yeah so these are all concepts of two-pointers this was a three-pointer
problem actually if this if this problem allowed an extra space this would have been a two-pointer
problem but since the extra space was not allowed therefore this problem converted into a three-pointer
problem and why a three-pointer problem because we're dealing with three-pointers it don't go by the
## [50:00]
names i mean just uh you would get the patterns as soon as we solve problems it's fine but they're already into one
programming pattern that is two-pointer we already solved two three questions already in front two
pointers right going to solve one more problem so yeah probably next class uh i will try to introduce
you to add a list on monday we'll see you can do that on weekend so probably solve more two-pointer
problems and then we can get into the list next uh weekend or next week are we going to have monday and
wednesday and wednesday 9 to 11. yeah i agree this should have been a medium problem in my opinion this
## [50:30]
is not an easy problem like it is easy but according to lead codes tag i personally feel it's it's a
equal medium but anyway it was medium is also on the easier side so doesn't matter
## [51:00]
questions are easy but making it optimal is no no it's nothing it's tough i mean with practice you
would uh understand
roadmap uh give me some time i have to understand the piece of this class uh and then i can figure out
the roadmap right
but initially the reason i'm not giving you much problems is i want to solve more problems in front
of you so that you get that how am i thinking about a particular policy i mean everything is available
## [51:30]
over the internet if i give you a problem if you're not even able to solve it you will be seeing
solutions you will be seeing tutorial videos and then you'll be fine with it right but the reason
for making you solve these problems in front of me is i want you to and i want to show you if i would
have been there in your shoes how would i solve this problem or how would i approach this particular
problem how would i come up with intuition right i mean if you see the solution anyway you would get
the solution right that's fine but how do you arrive to the solution is something that very few
people are actually explaining or teaching right and that's where my motive lies is to teach you that how
do you arrive with that solution instead of just understanding the solution if you know the solution
anyone can teach right but how do you arrive on your solution on your own that is more important because
you have to give the interviews we will solve another question uh but yeah i would try to give more
## [52:00]
problems as well uh what you can do is also another approach is you can go to this lead code tab and
you can probably go and see similar questions i don't know whether you have lead code premium or
it does it requires lead code premium but you can see that's where software is something you already
solved merge to sorted list is something you want to solve when you have learned linked list but if you
know linked list you can go and solve this problem interval list intersections you can also go and solve this problem right
this is also kind of a similar problem take key of each character from left and right this i haven't solved but
it looks like a similar question so here's another way right or you can just type on google similar
questions to this because anyway i would also do the same right so just yeah there are extensions beyond
## [52:30]
you for premium and leverage that some of them doesn't work there i'm very sure they're doing
the market i had a youtube video on these extinctions but uh i'm not sure how many of
them work because it has been a year that i made that video and that time it was working
but i'm very sure some of something on the other place anyway let's let's jump into the other
problem uh this is a very cool problem uh this is like a problem that you get asked a lot of companies
even service-based companies also ask you this problem sometimes if they want to play around a little
bit so this problem is very simple you can read to the problem but all i want to say is uh this problem
## [53:00]
basically is about an array which contains just zeros and ones this problem can also be considered as a
true and false but the integral might make slightly uh change the problem statement and say that hey this
problem this is an array only contains a boolean array but it only contains two and
false right here it is zero one right so now it is all about sorting these zeros and ones so that basically it's about
sorting the array right so but but the thing is key if this was a normal array and you would have been
asked to sort it the time complexity would have been n login because you were sorting it here you can
also sort an array right and you take over and login but the thing is key here the interface is giving
you saying telling you that hey i'm giving you an extra property that the array will only contain zeros
## [53:30]
and ones so can you leverage the property and better the time complexity and bring it down to linear time
uh and better the time complexity lies in from one login to o again right so then bring it down to one time
and when you're talking and now when you're thinking about one time i have to understand oh okay i have to
think in such a way that i have to process all the elements only once only if i if i stick to this
approach where i would come up with an approach where i would be processing there all the elements
only once then i can only come up with a linear solution so that should be a thought process and
how can you do that so all you need to understand is that you have a zero you have zeros and ones
that's it and you have to sort it so so now this essentially means that you are basically
## [54:00]
segregating the zeros on the left side and you are segregating all the ones on the right side
that's it okay so now what you can do is a very simple approach to this problem is once you understand this
that okay instead of just sorting this array blind using a sort function what i can do is i can simply
take an approach where i would segregate the all the zeros on the left hand side and i would
segregate all the ones into the right hand side and in order to solve this what you can do is you
can simply count the number of zeros in the in this area so that would require one traversal of
this area where you get the number of zeros so now you have the count of zeros now what you can do is
you can again traverse to this area and you can put all the zeros on this area right because you know like
## [54:30]
let's say this now this array has three zeros so what you can do is you can first like traverse the
array for the first three positions and blindly put in zero right and the rest rest elements would be
just one so you can blindly fill in one right again traverse this array once where you get the number
of zeros right again traverse that array and fill in continue filling in the zeros with that count
right and then when the count is exhausted fill the remaining array this would sort the array in linear
time but this is a problem because here this complexity would be o of n plus o of n now the interviewer
will tell you that okay further optimize it optimize it to only o of n i mean here you are using two
## [55:00]
traversals of the area the interviewer will now tell you no don't use two traversals do it in one
traversal only use it in one pass i mean traversal is something also called as a pass so here we are
using two pass you have to do it in one pass so overall time of worst case time complexity will
still be open but the interviewer would come i am very sure the interviewer if you face this problem
they would come up and tell you hey you can't traverse that twice you have to traverse the area once
that's what we want to solve but first it's very important to understand this logic of segregation
where you are simply segregating the number zeros on the left and the ones on the right a very simple
approach for this is counting the number of zeros that hey here there are three zeros so i will just put three zeros here and the rest i will fill up with
## [55:30]
ones here zero zeros so you won't fill anything and it will just fill it the remaining elements with one
is this thing
dark mode yeah we are already in dark mode right um let's focus on this problem as of now uh
i think we will have some time left so we can discuss on the on the the previous problem if
you have some time there but it's an easy problem so this will be done first
## [56:00]
this is already dark mode now there's already dark mode what okay
is this problem clear or what is the doubt of this problem i can see 10 12 people are not really
comfortable with this
the approach is very simple you have to segregate the zeros on one side and the ones on the right
## [56:30]
side the zeros on one side and once on the right side right so what i have to do is i would just
count the zeros right so for example here i will just reverse the array and see okay what are the
number of zeros three zeros right so i will just fill three zeros at the left and then i will fill the
remaining positions with one because i know that i've already filled in the number of zeros so the other
part of this array would just be the one would just be once because since this array can only contain
zero and once that's it now n by two is not possible n by two is n now n by two c understand this
o of n by two is equivalent to o of n into half now this half is a constant so you can always in this
## [57:00]
worst case complexity you can take half the any constant out and this would be o of n so now your
worst case time complexity comes out to you when because half is a constant any constant value it is not
constant it is always the variable values
no dnf is not required here dnf is required for sorting zero ones and twos that is a three-pointer
approach that is why i'm saying don't try to mug up don't try to like fall for names just take the
problem and like take the problem at its face value and try to solve it why would you use dnf dnf is a
## [57:30]
dust national flag and that is zero one two sorting i would come to that later right that is some problem
for the other day but not today don't confuse yeah yeah you would use two pointers right because
it's very straightforward see you have like zero and one right so somewhere down the line what we
would be trying to do is we would be we would be ideally keeping two pointers one at the right and
one at the left and one at the right what your left pointer would do your left pointer would keep
a track of zeros and your right pointer would keep a track of one now the question can be why the left
pointer is keeping a track of zeros because if you have to sort an array of zeros and ones since zero is
## [58:00]
lesser than one zero should be at the left you know right so that is why you would keep two
pointers one at the right one one of the extreme layer left and one of the extreme right and the
extreme left for a pointer the left pointer it is going to its responsibility would be to put zeros
here right i mean the left and the right pointer what it's going to do is it's going to put one
at the right so let's let's understand this let's say we have this zero zero one one zero okay and let's
see how these pointers say left and this is r right okay so now initially what we're going to do is
we're going to say okay what what what does this left pointer do our left pointer's job is to put
## [58:30]
okay so let's first understand this algorithm first so our left pointer says that our job is to bring
in zero at this particular position right and the right pointer say our job is to bring in one at this
particular position right if this thing is not clear don't go you'll see it so now what we're saying
is okay at the first iteration you have a skip i mean continue doing l plus plus continue moving this l
pointer to the right shifting the l point to the right till you have zeros because if you're if
this is already a zero that means this is already sorted i mean zeroes are already to the left so
## [59:00]
you don't need to do anything so basically it is saying okay in the first iteration is uh apparently
l has a zero yeah l has a zero yeah so your l moves here similarly also for r do the same thing
but for one so if you see if there's a one here consider this was a one right and here your r i mean
your r is pointing the extreme end and it has a one that means it is already sorted right because
it has a one at the end and that is that is how it is supposed to be so therefore do an r minus
minus and continue doing an r minus minus till you have a so let's say there are multiple ones like
this so r was initially here so continue doing an r minus minus till you have till you reach a zero
## [59:30]
right so now your l is pointing to one and your r is pointing to a zero and now that you have a problem
right so in the first step what we did was we skipped l till it was pointing to zero and we skipped r
till it was pointing to one right now your l comes in a position where it doesn't move anymore
why because you encountered a one so again while l is equal to the zero l plus plus and while r is
equal to equals to one r minus minus right now we have to come at a point where l doesn't move anymore
and r doesn't move anymore that means one l is pointing to one that's why this condition didn't
## [60:00]
satisfy and that's why l is now pointing to one and your r is equal to zero because the same logic
right and now means what your left pointer is pointing to one and r pointer is pointing to a zero
so you know what to do all you need to do is you need to swap zero and one because you know your
left pointer should be pointing to a zero and your right pointer should be pointing to one another
thing like this your left pointer is to the left and you have a one here and the right pointer is the right you have a zero here so
should come before one so this should be swapped so basically just swap a of l and a of r and
## [60:30]
simply do an l plus plus or minus minus because you are now you have swapped zero and you have swapped
r is pointing to the right so this should be one and this should be zero right and now simply move
your l and r to this one right now if your left and right is they're equal that means there is only one
element left to be processed and they're already sorted right so you can simply break out so you can
write like this while l is less than equals to r do all of this stuff continue till you till you get
no not less than equals to r till left is less than right right continue doing all of these things and
when you encounter right uh like when you come with to this situation it means that your a of l is actually
## [61:00]
pointing to a left is pointing to a zero sorry l is pointing to one and right is pointing to a zero
therefore you need to swap it and once you accept it just do one a plus plus or minus right also one
more thing what if what for what about this case let's let's take a look at two h cases what if they're
all zeros what if they're all zeros in this case your left right your l is initially let's say here
and your r is initially here right that's that's how it's supposed to be l is zero and let's say
r is equals to n minus one or something so now you come here l is less than r so while l is
## [61:30]
equal zero l will be plus plus right so l would keep l would keep on increasing this this but they're
all zeros right so we have to like ensure that it stops at a point right so we'll ensure that l is
less than r similarly for this as well l should be less than r so now what happens is since everything
is a zero your l would keep on increasing and it would stop here right because uh uh l is l is equal
to r so therefore therefore it would stop stop here then you would make a swap that's that's fine
right again you can make a swap right but again here also you don't need to make a swap so you have to just
## [62:00]
check if l is less than r then only you would make a swap otherwise the swap is not required this
entire thing is not required right so if l is less than r do this and once you're done once you're
done it will again come here and we'll see okay l is not less than r anymore so basically you're not
doing anything here similarly when you would have a one one one these are h cases by the way so l would
be pointing here and your r would be pointing here right l is less than r initially now you enter the
loop and you see l is equal to zero no l is actually pointing to one so you won't do anything
now your r is equals to one so your r would come all the way till here till it is equals to l right and then it
will break out from here this won't happen because l is not greater than r and again it will
## [62:30]
break out of the loop therefore like this doesn't break anything and your array is anyway sorted so
let's quote this out and then we will take any doubts okay let's quickly quote this out this is very
intuitive i guess but you'll see if you guys have any issues so we will have a right left pointer
i think i messed up the indentation left equals to zero and right is equals to let's say n minus one
right now your while left is less than right while left is equals to zero and left less than right
## [63:00]
left plus plus while right is equals to one and left less than right right minus minus okay
okay cool cool now if left less than right so if left less than right then i will swap a of l and a of r
so in java i don't think i will swap function so we'll just do it by hand
the error of left here of left here of left is equals to the error of right and here of right is
equal to 10. okay right plus plus sorry plus plus minus minus to the semicolon and we are done okay
## [63:30]
let's compile and run this
this should be fine okay there is some issue okay one more thing let's before i figure out what is the
issue why don't you guys also write it down in jabs that what is what is the issue that you're having
i also want you guys to figure out what can we do let's let's take two minutes we can understand
## [64:00]
yeah right this should be
cool hello debugging is also something you have to learn because otherwise you might start panicking
right these are very simple tricks but when you do these type of mistakes you don't your brain kind
of hangs and just can't figure out what is the issue geeks for geeks is so slow
## [64:30]
so slow man this is very disappointing but i didn't find this question in the code so cool any doubts
why uh someone said why suryakanta you're uh why coding confusing i mean in what confusing part you
find the pound is in quota and it's pretty straightforward code right if you're not able
to convert an algorithm into code that means you're not really conversing with the programming language
that's what i personally feel
## [65:00]
previous approach this case is o of n plus o of n because you are doing two traversals and one
traversal each traversal has complexity of o of n right so which is overall complexity is any view
of n but here the interviewer would tell you okay what are complexity low of n but still you have to
do it in one class it was one pass or one traversal it will force you
okay let's take a quick poll on how did you find today's class if you understood the problems
## [65:30]
you can use excuse if instead of
yeah you can do it in any way like that's fine
but while makes it slightly better right because while is basically when you come here
you know that okay now this would ideally mean that my error of left has a zero and here of right
## [66:00]
has a one so it would make more sense right sorry here of left has one and it has zero so therefore
we need to sign but again yeah if you are comfortable using whatever method is fine
see you have to uh how to approach when two pointers right so how do i come up with the two
pointers approach understand this so what i did was i saw that okay uh i have to sort zero and ones
so for that what i have to do is and i'll do it in linear time so i can't use the sort function
so as a result what i do it i do is i have to like put the number of zeros like put the zeros
## [66:30]
to the left and put this ones at the right okay so i have to segregate like i have to segregate
all the zeros to the left and segregate all the ones into right and for that i would need
two variables i would need two variables left and right where left variable would keep a track of
the number of zeros that are already processed and the right would keep a track of the number of ones
that are already processed and for the right we would start from the end because ones would lie
at the end so therefore we need to move from right to left and for left we will start from left sorry
for the for the other variable which will keep a track of zeros we need to do from left to right
because zeros would be towards the left and whenever we come across a position where when we
## [67:00]
need when do we need to swap right when we come across a position there's a situation where i find
this was this situation where my left is has a one and my right has a zero then i know i have to
swap that's it so this is basically the approach so therefore you know that you have to keep track
of these two things to where you need two variables and two variables means two pointers simple
why do we need the left less than right you need the left less than right i mean here here you it's
fine if you don't need it uh but ideally ideally you should right you should because otherwise there is
## [67:30]
no point in swapping the same elements i mean this is if you don't apply this this also works but yeah
does that tempo increase the space on basically any auxiliary space that you take would increase the
## [68:00]
space complexity right we're using a temp you increase the space yeah so krishna today we
learned we solved two problems we actually solved three problems one first problem which we solved
was merging two sorted arrays in a separate array right then the next problem was it was a slightly
harder version of the problem where we merged two sorted arrays but we merged it in the same array itself
right so for that what we did was instead of starting it from left to right and picking the lesser element
first we started from right to left and with the greater element first and then we learned to sort
an array which only contains zeros and ones right as a homework you can take
this problem of sorting zeros ones and twos and merging to sorted linked list but again we would
## [68:30]
be anyway solving this problem in the next class so you might feel that we are repeating the problems
but anyway i have to do it for the sake of the class right because i cannot leave these problems on
it also there would be many people who won't be getting these problems
no we are not going to learn linked list in this class linked list has some time right we'll get
some time first what i'm planning is i'm planning to code like have a session on linked list where i
will be coding some linked list from scratch and java so that you all for that you will need the concept
## [69:00]
of oops
the next class is on monday uh you can just go through some two pointer problems if you wish to
uh but yeah completely on you
right now since you have like i have not taught you most of the topics so it's very hard to give
your homework because there are many problems where you know there's a combination of hash
map and two pointers but since i have not taught hash maps i can't give you those problems right
so and i can't even discuss this one so we again come back to two pointers right for example i think
## [69:30]
there's a two-some problem a very famous problem but he uses hash maps right so unless and until
i've covered you so what i'm trying to do for the next couple of weeks is try to give you an
understanding of all the data structures first so now i have taught you arrays and strings in java
right next we are going to cover cover a list right then we are going to cover also basics of oops in
java as well because that would be important that oops is an important concept in itself even if you're
not learning dsm so that is done then we would go into sets and assets and maps right and then when
in maps again you have hash map and a tree map right so we'll solve each of these problems then you
have a priority queue heaps right that is a separate problem in itself friday queues we'll get in a
bit later but yeah now there are some problems which both uses which uses both maps as well as uh
## [70:00]
hash maps maps as well as queues now there are some problems which only uses maps there are some
problems which only uses queues so my first approach would be to teach you problems which only involves maps
teach you problems which only involves queues and then we would go into problems which covers miscellaneous
you know which which involves both um then so yeah add list then uh add list then linked list
sorry add list then oops then linked list then probably stacks queues then maps maps might be
taught a bit earlier as well before maps also have to teach you sets basically hash map and had sets
together then pre-map and tree sets together then keeps and once this is done basic data structures will
## [70:30]
be covered and i would again come back to the algorithmic paradigms and i would again come and solve
two pointers important two points problems with you uh so yeah so on but the next couple of
weeks uh i think uh next next class probably i'm going to pick a couple of more uh area and string
problems probably string problems a bit more because we have not covered string problems that much
so next class probably would be on a couple of string problems and a couple of two-pointed
problems before we jump onto our list in the next next next class yeah that is the plan
yeah it depends on you because at the end you see there are around 150 members in the class
right it's not possible for me to cater to each and every one so it is up to you like some
## [71:00]
people i know might be already knowing how to use maps well some people might have no idea about it so
that's why i mean some of the problems do require every bit of everything so it is up to you but
yeah once we get into that place uh where we know all the important data structures that are put in
use and it would be because then i know that okay all the all the people of this class are on the
same page then it will be more easier for me to give you problems meanwhile it's also important to
practice the problems that i have also taught you and code those problems on your own because that is
also cool i think uh you can enter class here we will meet you on monday and uh we will come up with
## [71:30]
more problems a couple of more problems on string as well uh and uh yeah that would be great so cool
good night i hope you enjoyed the class you'll see in some other class and don't worry we'll get into
peace quickly uh it's just the first initial few weeks is going to be like this but yeah we'll take
the peace thank you so thanks for joining we'll see you on monday and good night take care and have a nice weekend bye
you
## [72:00]
you
## [72:30]
you
