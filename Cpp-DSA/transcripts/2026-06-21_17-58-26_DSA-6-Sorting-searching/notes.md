# DSA-6-Sorting-searching

## [00:00]
searching so let me share my screen yes let's remove one from the beginning let's take
guys what is search i'll open it again when i ask you some questions
let me share my screen yes great so now i'm just turning off the chat
i'll open it again when i ask you some questions all right so let's start with
the first topic today that is searching now guys what is searching searching means to
## [00:30]
look for something to find something right searching means
to look for something or to find something let's start with a very simple example let's say we are
given an array the array looks something like this that we have one ten seven six four three two
eleven nine fifteen seventeen twenty eight okay so we have this random array with us let's remove one
## [01:00]
from the beginning let's take this array okay let's see we are given an array along with this array we are
given a target value let's say target here is nine so if i ask you you have to search whether this
target that is nine is present in this array or not so what will be your answer is this target element
## [01:30]
nine present in your array yes or no you can just give a quick thumbs up if you can see nine is there
if it is not present you can give a thumbs down can you guys see nine in this array somewhere yes nine is
clearly visible here right okay so if i ask you to write the code for this what will you do what will
be your approach so you will say sir what i will do is i will start looking from the very first element of
## [02:00]
the array yes you will see achcha is this element matching with the target or not so these two are
not equal so you will go to the next element you will go to the i'll just with this like this start
let's say we are here right searching here you will see this is not matching the target element okay so
## [02:30]
we'll check here at this point is this equal to nine no it is not nine so go forward is this nine no it
is not nine check ahead is it nine no check ahead is it nine no check ahead nine no no yes it matches
the target element so we'll say this nine is present in this array so what will you do you will write a
for loop over this array check with compare with every element one by one that is it equal to the
## [03:00]
target or not if it is equal you will say achcha flag value will make it true and you can come out of
the array and say your answer is yes that this target element exists in the array so what we can do is
we can maintain a boolean boolean flag it's equal to false initially okay then we can write a for loop
over the array over the array then in i plus plus
## [03:30]
we'll just say if this a of i is equal to target
that means we have figured out that this element exists in the array so we'll see
flag is true and you can come out of this array come out of this loop sorry and once you are out of
this loop based on the flag value you can say whether the element was there in the array or not
## [04:00]
so if flag was true that means the we have we were we were able to find the element in the array
we can just print yes it exists otherwise we can say this doesn't exist
okay i hope this code makes sense to everyone this approach makes sense to everyone
let how we are searching for an element in the entire array one by one going through each and every element
## [04:30]
yes great wait okay guys can you tell me let's say currently this array is in any random order okay
now what if i sort this array what do i mean by sorting sorting means i will arrange this data let's say in ascending order
## [05:00]
so if i arrange the data in ascending order this array will look like first statement will be 2
then it will be 3 then it will be 4 6 okay 7 then next will be 9 then 10
then 11 15 17 28 okay now again the same question the array is sorted and again we want to find the 9
## [05:30]
again we want to check whether 9 is there in this array or not okay this can we again apply this same
approach to check whether 9 is present in the array or not what do you think can we again apply this same
approach to check whether 9 is there in the array or not
yes we can do that again we can start from the beginning we can start from the very first point
we will compare does this two matches with 9 no it doesn't match does it match no does it match no
## [06:00]
go forward it matches no it matches no it matches yes yes so it matches with the target element so we can
see we are able to find it and break so this algorithm will work in this idea will work in the sorted array as
well because this idea in which we are checking every element one by one this thing is known as linear search
## [06:30]
this entire idea is known as linear search this thing is known as
linear search
that linearly we are searching over the array one by one okay now if we know key the data is sorted
if we know the data is sorted the data is sorted in ascending order
## [07:00]
now can we search little faster in that array what do you guys think let's say if i was searching for
maybe 14. so what we can do is we'll start from the beginning itself now we'll compare this two with 14
they don't match go forward they don't match go forward go forward go forward go forward go forward go forward go forward go forward go forward go forward go forward
## [07:30]
now guys you reach at this 15 and you were still not able to find 14.
now tell me do we even need to continue searching in this array i already know the data is sorted in ascending
order so can we directly stop here and say if we are not able to find 14 up till this point
we will not be able to find 14 ahead also why because the data is sorted in ascending order we got a bigger
## [08:00]
element here and we cannot find 14 ahead of this does this make sense to everyone that if the data is sorted
we can break early if the data is sorted we can break early as well
this makes sense to everyone yes okay so in the same code what we can add in the same code what we can add
## [08:30]
we'll say if target it matches break it we can just copy the same code
we can have one more check here that if a of i has become more than the target
then we know because data is sorted we can break data is sorted we won't find the target now in ahead
in the remaining part of the area so we can break early as well we can break early as well
## [09:00]
now this can make our idea little faster but now if you think guys in the worst case there you let's say
if target was given us 29 if target was 29 still we have to go up till last of the array in the worst case
scenario the bear loop will start from first place and we'll go till the last so this early break
early break strategy won't be very helpful in that case right even if data was sorted here we cannot break
## [09:30]
early because we are going linearly one by one we are going linearly one by one all right now can we make
this even faster can we exploit this fact the data is sorted and try to find the target element little
faster let's see what we can do now this brings us to the concept of binary search binary search is an
## [10:00]
extremely powerful technique and it works only on the sorted data sorted data it means we can apply binary search
okay let's add few more elements here let's say i add here
35 35 40 60 70 65 69 okay
## [10:30]
now we have this big of an array okay let's also give them indices let's write indices also in front of them
so this element is that index zero index one index two index three four five six index seven index eight
## [11:00]
index nine
index 10 11 12 13 14 15 and 16 okay so we have given them the indices required indices okay now let's
say we want to search let's just zoom up this a bit okay
## [11:30]
there's a target element we're looking for is for example 60 in this case
we are searching for 60 okay we are searching for 60 now in the earlier strategy what we were doing was
that we're checking from the first element we were starting the loop from here and iterating over this
array one by one like this first you start at two then go to three then four six seven and so on
## [12:00]
in binary search instead of starting from the left what we can do start from the middle element
start from the middle element
all right so in this list we will we are currently the array is the complete part 0 to 16 if i ask you
guys what is the middle element here in this array what is the middle element here
so currently
so currently
## [12:30]
our array starts from here array starts from here
maybe i'll just do it array starts from here okay i'll call this the l point the starting point
array starts from here okay and array ends at this point that is r
## [13:00]
okay so currently our l we have this l variable
we have this r right l currently is at 0 at this index 0 r is at index 16. so now you if you want to find the
middle element middle element mid will be equal to what yes it will be equal to the average of these two that is l plus r
## [13:30]
divide by 2. so in this case l is at 0 r is at 16. mid will be at 0 plus 16 by 2
that is 8. so mid will be somewhat here mid will be somewhat here right okay now instead of comparing
with 270 or anything else let's just compare this target element with this middle element
mid is at 8 mid is 8 what is there at index 8 it is 15 it is 15. guys is this 15 equal to target
## [14:00]
does this matches target no it doesn't matches but can we predict here we are at this 15 okay data is
sorted now can you tell me if 60 exists in this array where it can exist can it exist in the left part
is it possible that we find 60 on the left hand side yes or no can we find 60 here on the left hand side
## [14:30]
yes or no can we find 60 on the left hand side
sit down if you think the answer is no can we find 60 here on the left hand side
i think the answer is no we cannot find 60 here why because data is sorted so 60 is bigger 60 can only
## [15:00]
exist in this part 60 can only exist in the right part so what we can say at this point key we can
discard this search space and we should only focus upon this remaining array
right chicken now this l is at 9 this l is at index 9 r is still at index 60 now we again find the middle
element here so now mid will be equal to 9 plus 16 by 2
## [15:30]
that is 25 by 2 that will be equal to 12.5 but we're only concerned about the integer value so we'll just
write 12.5 so mid will be here mid will be here now again compare the middle element with this target
now does do they both match is 40 equal to 60 no they don't match but can we say because data is sorted
## [16:00]
can we say 60 cannot lie on this left part if it exists it can only lie in the right hand side of this
so again we can do we can do the same thing discard this part of the array
and let's just focus upon this part now l is at index 13 r is at index 16 all right let's again find
the middle element middle will be at 13 plus 16 by 2 this will be 29 by 2 equal to 14.5 we just want the
## [16:30]
integer value so just 14 okay so mid will land somewhat here mid will land somewhat here at 14. we again
compare this middle element with the target do they both match is this 65 equal to this 60 no but can we
say because data is sorted 60 can only exist in the left hand side right so what we can do we can just
## [17:00]
discard this entire part and in that case the search space is just this single element now l and r now are
both at this 13 l is still at 13 r is also now at 13 so 13 plus 13 divided by 2 mid will also be at 30
mid is now also at 30 now we compare this 60 with the target do they both match yes they match hence we say
## [17:30]
we were able to find 60 in this array now if you see it just took us four steps it just took us four
steps to locate 60 in this array because the data was sorted this is much faster than the previous one
the previous strategy in which we were looking for the element one by one okay does this idea make sense
## [18:00]
to everyone that every time we go to middle every time we go to a middle element we compare with this
middle element we compare with this middle element we check if this a of mid the element at this middle
index if it matches the target then boom we have found the answer we can say flag is true
and break great else if we say
## [18:30]
if a of mid is more than target as if a of mid is more than target in that case in which side we should
search if it is bigger we want to find a smaller value so search in the left hand side so search in the
left hand side
otherwise we should search in the
## [19:00]
right hand side
is this idea somewhat making sense to everyone i'll just open the chart to see if this idea is clear
or not we'll do some more examples but is the intuition making sense
yes
okay guys do not worry about the time complexity we'll discuss about that in the later lectures in
## [19:30]
the future lectures so do not worry about that okay so now what we're doing is we were saying the data
was sorted let's take one more example i'll just copy this array again
now let's see an example where the target element does not exist in the array okay in that case let's see
## [20:00]
what happens let's see what happens let's say target is for example 52
target is 52 okay so initially l will be at this index 0
l will be at index 0
r will be here at the last index
i'll copy the indices as well we need them as well
## [20:30]
okay so index 1 will be here
3 here 5 here 14 and 50 okay great let's bring this table again as well we will need this
so initially l is at 0 r is at 16 at the corners of the array
## [21:00]
okay so first we find the mid index mid will be 0 plus 16 by 2 that is 8 so mid will be somewhat here
mid will be here all right now let's compare the target element with this 15 do they both match no
they don't match but because the data is sorted can we say if 52 exists it can only exist in the right hand
## [21:30]
part 52 cannot be there in this left hand side because it is bigger right so we can discard this
entire thing no need to search here no need to search here okay and in this after this case
where this l should go now this l should go to mid plus 1 at this point okay now what we are doing is
we have changed l to mid plus 1 i will search in this part okay now l is at index 9 r is still at index 16
## [22:00]
again find the middle element middle will be at 9 plus 16 divided by 2 that is 25 by 2 that will be
12.5 we just need the integer value so 12 will be 5 so this will be the middle index okay now compare
this 52 with 40 do they both match no they don't match okay but can this 40 still help us to figure
## [22:30]
out where this 52 will lie yes 52 is bigger so it can only exist in the right hand part so we can
again discard this left hand side again discard this left hand side again what will happen this l will now
move to med plus one l will again be equal to med plus one okay now l starts now l is at index 13 r is still
## [23:00]
at 16 okay find the middle element middle will be at 13 plus 16 divided by 2 29 by 2 so 14.5 we just need
the integer value so 40 so middle will now be here at 40 now compare 52 by 65 do they both match no they
don't match now if 52 exists where it can lie can it lie on the right hand side no it can only lie in
## [23:30]
the left hand side because it is smaller so what we'll do we'll discard this entire part we'll discard this
entire part and now this right will move to this place so in this case what has happened r is now
equal to mid minus one r has now is equal to mid minus one l is it at 13 r is also at 13 middle will be
## [24:00]
13 plus 13 plus 13 divide by 2 this will be 26 by 2 13 only okay but will also be here
okay now compare this target with this middle element that is 60 do they both match no they don't match
they don't match okay now if 52 want to exist it can only exist in the left hand side on the left hand
## [24:30]
side but guys now do we have something on the left no there is nothing on the left
so we'll just discard this and stop our search and just stop our search now is this example
great everyone in this case the last element was also not equal so we were not able to find the
target element and again we just took four steps here we just took four steps here yes
## [25:00]
okay i'll show you one more video let's see if i'm able to find it
guys are you guys are you able to see this tab this screen of youtube
## [25:30]
let me just on the chat
yes okay great so guys in this video he is trying to find a word denture
denture in the dictionary he has a dictionary with him in which the words are arranged in ascending order
so let's see what strategy he uses to find that word
## [26:00]
so the first word in this book is accountants and the last word is woodworkers
okay first word is accountants last word is woodworkers and the words are arranged in ascending order
so let's see what it does
## [26:30]
okay
so now if we open the middle page we have lawyers in that
okay so we have lawyers we are looking for this word denture
okay now let's see what it does
so denture exists it can only exist in the left hand side right part is of no use so let's see what it does now
## [27:00]
i don't need that i will just search in this remaining part again what to do in this remaining part
## [27:30]
accountants
again find the middle now we land at doors okay so guys if denture want to exist in this dictionary
where it will exist where it can exist only on the left hand side so again can we say right hand side
## [28:00]
is of no use
okay
okay
okay
the right part
with no use
now you can see we just did two comparisons and book size was that much now book is just this
## [28:30]
right
accountant is the first word now the last is now doors okay again the strategy would be to check at the
middle point
middle is now bridle okay looking for dentures now guys which part is of no use i think left part is of no use
so again we destroy data
## [29:00]
only this right records can you see now how this strategy is how faster
okay so again find the middle now it starts from
bridle
to door
## [29:30]
i think
i think we found the dentures in the middle part okay but is this strategy clear to everyone that what we
were doing
yes right so that if let's say dictionary was of thousand pages we were looking into thousand pages
## [30:00]
one by one one by one instead of doing that what we did we were going to the middle we were seeing
okay it will exist in the left or right side we will just focus on that that side and destroy the remaining part
okay all right so let's see how we can write the code for this
okay so first we create one variable that is l l will be at zero r will be at the last index that is n minus one
## [30:30]
chicken okay okay then we write a while loop now what condition will come here come here in the while loop
we'll decide that we'll decide that in a moment chicken at every step do what find the middle middle will be at
l plus r by two chicken now we check if a of mid matches the target element if it matches the target element
## [31:00]
we can say we are able to find it so we can make our flag equal to true
and break from the array
so let's also maintain this flag this is usually false she can create
else if if this a of mid is more than target
## [31:30]
as if the middle element is more than target where we should search we should search in the
left hand side because we want to reduce this value otherwise search on the right hand side
now how we how we can do that how we can search in the left hand side
## [32:00]
let's see here what we what we're doing is we have
one l variable one r variable we find the middle element okay
now if it is equal then great we have found the answer otherwise if it is more than what we're
looking for then we have to search in which part
if this value is more than target for example we are looking for
## [32:30]
52 and this value is 60.
in this case where we should search we should search in the left hand side it means this part
that means we should move this r to mid minus one we should move this r to mid minus one
okay this should be our new search space so what we do here we update r to mid minus one we are
searching in the left hand side okay let's look at this case what if we were looking for 52 and this
## [33:00]
value was smaller let's say it was 40. now in this case where we should search
in this case we should search in the right hand side in the right hand side so what will happen
this l will move at this point at mid plus nine at mid plus one
everyone will understand this code that if it matches flag is true break if the current element if the middle
## [33:30]
element is more than the target so it's in the left hand side that means move this move this r to
mid minus one great if it was smaller then you have to search here in that case move this l to mid plus
one and repeat the same process here now let's try to figure out what will come here what will come here
## [34:00]
like if you just make a small guess we just want key search space should always exist so it should be
l less than equal to r l should always be less than equal to r we'll prove it also key why this should
be true l is less than equal to r let's look at a very small example let's say we have an array
like this one seven eight eleven fifty okay and here let's say we're looking for target target is
## [34:30]
nine target is nine okay so initially l will be here at this point r will be here index will be this is index zero
index one
index two
## [35:00]
index three index four okay great now if you want to find the mid mid will be zero plus four
by two so it will land here somewhat here okay now we'll check let's through let's see through this
code mid will be at this two is it equal no it is not equal is it bigger no it is not bigger so come in
the else case now we should search in the right hand side so move l to mid plus one should search in
## [35:30]
this part this part that means this part has been discarded amazing tk now again you find mid mid will
be three plus four by two that is seven by two floor value will be three so you land here mid is here
okay now you compare is this 11 equal to nine no is this 11 more than nine yes so search in the left hand
## [36:00]
side so for that make r equal to mid minus one so mid is here r will be here now if you see
these two pointers l and r have crossed each other yes so at this moment we can stop at this moment
we can stop same key we have checked in the entire array and we were not able to find we were not able to
find this is this logic clear to everyone that how binary search is being applied on the sorted data
## [36:30]
on the sorted arrays
yes sir why l less than equal to r why not l less than r so because it can happen if you remember
this example in which we were able to find 60 in the last iteration yes so in this case l we was at 13 r was
at 13 here also we need to check the last element chicken so it should always be l less than equal to r
## [37:00]
because at last it is possible only one single element exists only one single element exists
i hope this makes sense to everyone that how this binary search code is working yes and once this loop is
completed at the end we can just say if flag was true if flag was true
## [37:30]
we can print yes so we were able to find the element otherwise we were not able to find the element
that's it
so now we have applied this logic on an integer array in which we had an array of integers but there is
the same logic can the same logic can work with strings also if i give you some strings in sorted fashion
## [38:00]
like a dictionary if i give you a lot of words in sorted fashion can this strategy still work there
can this strategy of going to middle and then discarding one side completely and repeating the
same process until you find that word will it work there as well yes we just saw that in the dictionary
example that how this person was able to find a word in minimal steps every step it go to the middle
## [38:30]
element compares with the required word if it matches great if it doesn't he decides should i search in left
or right one of the part will be destroyed we'll focus on the remaining part only so in the beginning he
started with this big book but when he reached towards the end only one or two pages were left
that's the power of binary search that's the power of binary search
so with this knowledge with this knowledge you would be able to solve the first three assignment problems
## [39:00]
so i hope everyone solves them before the next class so this completes our basic searching part that what
was searching searching is nothing but to look for something or to find something if the data is in any
random order if data is not sorted in that case what we should apply if data is in it in random order we
## [39:30]
should apply linear search because it can happen in the worst case what we are looking for can be there at the end
can be somewhere in the middle can be towards the end towards the left it can be anywhere right so we should
search at each and every point but if the data is sorted if the data is sorted we can leverage that fact and
use binary search there to find the answer in minimal step to find the answer in minimal steps
## [40:00]
this was the idea of binary search
we'll do advanced binary search also when we start with the dsa phase so this is like the last class
of phase one where we were learning the language and the basics okay so phase one so if i'm able to find
let's say the syllabus part just open the syllabus
## [40:30]
guys can you see this tab the syllabus tab
yes so our phase one gets completed today that is the introduction level printing iris 2d array string
sorting certain right now from the next week we'll start with pointers possible reference this is
## [41:00]
more about the dsa part this is the memory management time and space set and maps now the real dsa starts
after this okay so people who are waiting for the dsa to start you can join in from the next classes
all right so now we are done with the searching basics let's move on to the next part
next part guys is sorting
## [41:30]
next part is sorting yes if i ask you what do you guys understand when i say sorting what is sorting
sorting means to rearrange data in a specific order in a specific order
okay it can be ascending order it can be descending order right it can be ascending
## [42:00]
it can be descending as well
all right now for example if i give you an array let's say array is somewhat like this one two four
eight eight eight ten twenty thirty forty guys if i ask you is this array sorted
kai array sorted hai yes the array is sorted this array is sorted in
## [42:30]
in ascending order in ascending order
let's see one more array
here it is 11
hundred maybe
now guys if i ask you is this array sorted is this array sorted yes this array is also sorted but in
## [43:00]
descending order but in descending order
okay now our task would be our task would be that we will be given an array
we will be given an array like this any random in any random order let's say 11 is there then 2 14
18 20 27 maybe 3 and 40 and here our goal our goal is to sort this array
## [43:30]
goal is goal is goal is to sort this array in ascending order in ascending order
goal is to sort this in ascending order and we are not allowed to use any inbuilt function we
cannot use any inbuilt function for this okay so there are a lot of algorithms there are a lot of strategies
to sort an array okay there is let's say i'll start with the simplest ones simplest is selection sort
## [44:00]
we have bubble sort we have insertion sort
then we have
merge sort
heap sort and quick sort
so these three last three months a little advanced
this will be covered in the dss section in the future classes today our primary goal would be
## [44:30]
to learn the basic sorting algorithms that is the top three the first three algorithms that is selection
sort bubble sort and insertion sort so these are not the best way to sort the array but we should be
knowing them because a lot of times in interviews you can be asked question based on them so it's good to
know okay so we'll start with the very first idea that is selection sort key how we can sort this array
## [45:00]
so we can start using selection sort let's begin with selection sort
okay now is this selection sort we have this word selection it means we need to select something we need to select
something okay now if i ask you we have to sort this array we need to sort this array right so we have
## [45:30]
how many spots one two three four five six seven eight one two three four five six seven and eight we
have eight kind of spots yes if i ask you what should come at the very first place if we want to sort
this data in ascending order we should have the minimum element of the entire array yes what is the minimum
## [46:00]
element of the entire array that is two okay so
here two should appear so what we can do is
we'll write a loop that will find the minimum element in this entire array
once we find the minimum element we'll bring it at the first place so we'll swap these two
## [46:30]
so two will come here and eleven will go there can i see after this step after this step
this part is sorted and this part still needs to be sorted
yes this two is now in the sorted region this is the complete unsorted region okay great now can we
## [47:00]
again repeat this step for this remaining part for this blue part now what should appear here at this
place the minimum of all these elements minimum is three so what we can do
three should come at the 11th place so three will come here and 11 will go there 11 will go there
right now can we say this two three is sorted and this still needs to be sorted
## [47:30]
okay again repeat the same process repeat the same step in this blue part in this blue part so in this
blue part guys what is the minimum element it is 11 so 11 should come here at the beginning and 14 should
go there great so what will happen 11 comes here 14 goes there and now we can say
## [48:00]
this part is sorted and this part is still unsorted we have to sort it great
again repeat the same step in this blue part so in this what should appear here at the first place
the minimum element the minimum here is 14 so what we can do we can bring 14 here
and send this 18 at the place of 14 so we are swapping these two and after this step we can say
## [48:30]
this two three 11 14 is sorted this part still needs to be sorted from 20 to 40 great again repeat this step
in this blue part so guys what should appear at the beginning the minimum of all these elements
minimum is 18 so 18 will come here and 20 will go there 20 will go there we can say
now the data is sorted till this 18 now the data is sorted till this 18 and the remaining part is still
## [49:00]
unsorted again repeat this same step in this blue part so what should appear here at the beginning
20 should appear okay the minimum element should appear
so 20 appears so 20 appears here 27 goes there we swap them and we can say now data is sorted till this
till this 20 this part still needs to be sorted this part still needs to be sorted now we come at 27
## [49:30]
again find the minimum element minimum is 27 only so we don't do anything we swap
it with itself so nothing happens and we say
now the array is sorted
till this point and this one element still needs to be sorted
## [50:00]
but guys now do you think we even need to sort this 40 we have only one element left right so i think
we can end the process here we can end the process here we can end the process here and say the array
has now been sorted the array has now been sorted
there is now being sorted
like is this idea of selecting the minimum element from the unsorted region and swapping it with the
beginning makes sense to everyone so what we have done at every step is
## [50:30]
select the minimum
in the unsorted region
and bring it to the front
by swapping it with the
first element of unsorted region
## [51:00]
is this idea clear to everyone yes or no
yes great
yes now let's move to the coding part for this how we can write the studio code for this okay
first we are trying to find the minimum element in the entire array yes after the first pass
## [51:30]
array sorted in this point then we are trying to find minimum in this part then in this part then in
this part right okay all right so let's start writing some code
okay first first we are deciding what will come at index zero then we decide what will come at index one
then we decide what will come at index two then we decide what will come at index three and so on
## [52:00]
so we should write a loop starting from index three and index three and i plus plus
now we are deciding first of all what will come at index zero
now to find that we need to find the minimum element of this region
chicken so we'll start a loop j now guys this inner loop should start from which point
so initially we are at this index zero
## [52:30]
we are at index zero at this point chicken then we're trying to find minimum in this
zero to n minus one then in this part we should try to find minimum in this
in this part then in this part then in this part
so while we are at index zero we are trying to find i'll just write it here
when we are at index zero we are finding minimum in which part
## [53:00]
from zero to n minus one
when our index is one when our index is one we are trying to find minimum in which region from one to n minus one
when i becomes two when i becomes two we are trying to find minimum in this part from two to n minus one
## [53:30]
so can we say for any index i for any index i we should try to find the minimum in which part
i2 n minus one i2 n minus one find minimum in the region unsorted region
that is i2 n minus one both inclusive
## [54:00]
or you can say this is i2 n exclusive
okay so how we can find minimum element in this part so let's assume the minimum element is a of i itself
and let's write a loop starting from i or i plus one go till n j plus plus just have a check
## [54:30]
that if this a of j is better than minimum
so update this minimum to a of j update minimum to a of j and once you are out
now we need to swap these two guys now we need to swap these two guys for example in the first pass
we'll try to find minimum from here so this minimum will come out to be two minimum will come out to
be two that's perfect now we had to swap this two with eleven now how do we know where is this two
## [55:00]
present in this array where is this two isn't this array so that we can swap it
how we can swap it we also need to maintain the location location is i right now here location will
become j once we come out we also have now the location of this element now we can swap
## [55:30]
a of i with this a of location the location of this minimum element that's it
that's how we can write the code for selection sort i'll do a quick dry run so that it's crystal clear
to you how this code is working okay initially i is zero so we are here we are here we have to find minimum
in which part in this entire region so what we say minimum is currently 11 minimum is 11 perfect and
## [56:00]
the location is also index 0 now find the minimum with the location this is the standard thing we have
done already so when you come out of this loop when you come out of this loop the minimum will be 2
and location will be 1 so now what you do you swap a of 0 with a of 1 so what happens this 2 comes
here and 11 goes there and 11 goes there perfect first step is working perfectly fine then what
## [56:30]
happens i becomes 1 i becomes 1 now we want to find minimum in this region in this region so we assume
this 11 is the minimum guy at location 1 and standard process to find minimum here so once this loop ends
we will say minimum is that minimum is 3 and whatever index it is index will be 0 1 2 3 4 5 6 minimum is
## [57:00]
at index 6 so you swap a of 1 with a of 6 so what happens 3 comes here and 11 goes there perfect
in the next step i becomes 2 now we will find minimum from i to i equal to 2 till the last standard process
again to find the minimum once you come out you will say the minimum is at this index index it this index is
0 1 2 3 4 5 6 index 6 check it so swap this a of 2 with a of 6 and array becomes like this
## [57:30]
you can keep on repeating this process until the array is completely soft does this make sense to everyone
that how we are applying selection sort to sort this array
yes we'll do a quick poll we'll see how many were clear
## [58:00]
okay so i'll see i am seeing that most some of you are not clear okay so let me ask guys are you clear
## [58:30]
with the logic i'll come to the coding part because logic clear
is logic clear to everyone i'm doing a quick poll for logic
okay so our goal is to sort this array in ascending order
## [59:00]
okay so initially we have this array 11 2 14
okay so our goal is to sort this array in ascending order
okay so initially we have this array 11 2 14 18 20 27 3 40
so if we want to sort this array first place
at the first place we should have the minimum
## [59:30]
Thank you.
## [60:00]
Hello, hello.
Sorry guys, my laptop died in between.
I'll just share my screen again.
## [60:30]
All right.
Guys, is everything fine?
Can you hear me?
Can you see me?
Is screen visible?
Is all good?
Yes.
Great.
So, I'll again start with the logic part.
Our goal was to sort the array.
Goal was to sort the array.
All right.
Okay.
So, we were saying that we had this unsorted array.
We have to sort it in ascending order.
So, first place by the minimum of all these elements.
So, minimum what will we do?
## [61:00]
We will swap this two with the first element.
We will swap these two.
So, two here and the remaining part is still unsorted.
We will say that this part is sorted.
Great.
Then, in this unsorted part.
Now, what do we need to do in the second place?
What do we need to do in the minimum of all these elements?
So, minimum what do we need to do in the second place?
It is 3.
It is 3.
So, we will swap this 3 with this 11.
So, 3 comes here.
11 goes there.
And we have this array now.
## [61:30]
Okay.
Now, we will say the first two elements are sorted.
And we still need to sort the remaining part.
Okay.
Next part may kya ho ga?
You will try to find the minimum element here.
Minimum yaha par kya hai?
11.
So, you bring 11 to the front.
And send this 14 at the place of 11.
You swap them.
Now, the array is sorted like this.
2, 3, 11.
First three elements are sorted.
And this remaining part is still unsorted.
Thik.
Then, you are here.
## [62:00]
Up for this unsorted part.
Again, you find the minimum element that should appear here.
So, minimum kya in sab ka?
Minimum is 14.
So, you bring 14 here.
And send 18 there.
So, once you do that.
This part is also sorted now.
And this part is still unsorted.
Thik.
You repeat these steps here.
So, again, find minimum here.
Minimum is 18.
You bring 18 here.
Send 20 there.
Now, this part is sorted.
All right.
Then, you find minimum of this part.
## [62:30]
Minimum is 20.
So, if you bring 20 here.
Send 27 there.
Great.
You repeat the same process here.
27, 40.
Minimum is at 27 only.
You swap it with itself.
Great.
Then, this part is sorted.
And only this part is left.
At this point itself, we can say the entire array is sorted.
I hope the logic is clear to everyone.
What we are doing is, we are selecting the minimum element in the unsorted region.
Bringing to the front by swapping it with the first element of the unsorted region.
## [63:00]
Hope the logic is clear to everyone.
Yes or no?
Is the logic fine?
Yes.
Great.
Now, let's see the coding part of this.
Coding part of this.
So, in the very first pass, our unsorted region.
So, I will just say in this part here, the sorted region is empty.
## [63:30]
And unsorted region is from 0 to n-1.
This part is unsorted in the first pass.
Then, in the next part, from 1 to n-1, it is unsorted.
So, 1 to n-1 is unsorted.
Then, in the next part, 2 to n-1 is unsorted.
Okay.
Great.
Then, in the next part, 3 to n-1 is unsorted.
## [64:00]
So, can we say for any generic value i, for any i, for any i, i to n-1 is unsorted region.
Here, from 0 to n-1, n-1, it was unsorted.
Here, from 1 to n-1, it was unsorted.
From 2 to n-1, it was unsorted.
Okay.
And so on.
So, when we are at index 0, we will try to find the minimum in this entire part.
## [64:30]
In this entire part.
So, how to find minimum element in the array with its location?
You can write a loop here.
You can also start from i if you want.
There are no issues.
You start from i.
Okay.
You find the minimum element.
You find the minimum element in the unsorted region.
In the unsorted region.
By this code.
## [65:00]
Once you have your minimum with the location.
Just swap the current element a of i with a of location.
With a of location.
Okay.
Just see this code for a couple of minutes.
Let me know if anyone has any doubts in this.
I will quickly open the chat section for it.
## [65:30]
Okay.
Okay.
Run it once.
We were saying why not location equal to 0.
Because guys.
We are always trying to find the minimum element in the unsorted region.
If I take location as 0.
It will always become 0 at the end.
Because 0 is the best guy.
Right.
0 is the best guy.
## [66:00]
We have to find minimum in this part.
In this part.
And this part is.
I to n minus 1.
I to n minus 1.
Okay.
That's why we have assumed.
Achcha.
This a of i is itself the minimum.
Location is i.
Find minimum here.
Find minimum here.
And swap it with a of i.
Swap it with a of i.
I will quickly do a small try run here again.
## [66:30]
Chik hai.
Initially i is 0.
Chik hai.
So we will find minimum.
Of this part.
So ya minimum kya ayega.
Minimum will be 2.
With location 1.
Perfect.
So we will swap a of 0 with a of 1.
So array will become something like this.
Now in the next step.
We will find minimum.
I will become 1.
We will find minimum.
From 1 to n minus 1.
From 1 to n minus 1.
Minimum kya ayega.
At whatever index it is.
## [67:00]
Let's say 0, 1, 2, 3, 4, 5, 6.
So we will swap this a of 1 with a of 6.
Once we come here.
So this becomes 2, 3.
And 11 goes there.
Now i becomes 2.
Minimum finding will start from.
2 to the last.
You find the minimum.
Will again be at index 6.
So you swap a of 6 with a of i.
11 comes here.
14 goes there.
And this will keep on happening.
Till the last.
And the array will be sorted.
And the array will be sorted.
## [67:30]
Now this makes sense.
You can even do j equal to n i plus 1 as well.
You can also do j equal to i plus 1.
That is also fine.
Because we have already assumed i to be the minimum guy.
So that is already considered.
It is same as the thing we have done earlier.
## [68:00]
Let's say you are given an array.
And you want to find the minimum element.
In that case, what we used to do was.
We said achcha minimum is at index.
A of 0 is the minimum.
And location is 0.
And location is 0.
We write a loop.
Now it is your choice.
You can start the loop from 1 also or 0 also.
Both are equally good.
We will say if a of i is better than minimum.
Update location.
## [68:30]
Update minimum equal to a of i.
And update location equal to y.
Update location equal to i.
We are doing the same thing.
But now we do not want the minimum of the entire array.
We just want the minimum of the unsorted region.
Of the unsorted region.
Right.
And that starts from i.
For any index i.
Unsorted region starts from index i.
And goes till the last.
## [69:00]
So we will assume i to be the minimum guy.
Location is i.
And you can start the loop from i plus 1.
That's it.
The same thing.
This will become j then.
That's it.
Okay.
Explain at 27.
So when you reach 27.
## [69:30]
So this will get sorted.
Now let's say you are here.
Right.
So this is index 0, 1, 2, 3, 4.
Index 5.
Check it.
Now index 5 means you will find minimum in this region.
5 to 7.
5 to 7.
Minimum guy that you will end up with this is 20.
At index 6.
So we will swap a of 5 with a of 6.
And we will say this part is also now sorted.
This part is also now sorted.
## [70:00]
So just finding minimum in the unsorted part and bringing it to the front.
Bringing it to the front.
I hope this makes sense now.
The selection sort part.
I'll do a quick poll now.
Even if you guys have a little bit doubt in this, I'll clear them at the end.
## [70:30]
You guys, the majority is still clear.
I think 95% of people are clear.
Great.
Cheek.
Good.
Now this covers our selection sort.
This was the first basic idea.
Okay.
Now let's do the next one that is bubble sort.
Next thing we have to cover is bubble sort.
## [71:00]
Now what does bubble sort says is that it says if two neighbors
or adjacent elements
are in the wrong order,
swap them.
That's it.
If two neighbors
or adjacent elements
## [71:30]
are in the wrong order,
just swap them.
So let's do
this algorithm
with this array.
So
what we do
we start
from this place.
Now guys, we compare
this 11 and 2.
Are they both
in the correct order
or they are in the wrong order?
If we want to
## [72:00]
sort this array
in ascending order.
No, they both are not in the correct order.
So do what?
Swap them.
So this
2 comes here.
11 goes there.
Perfect.
Now compare the next two elements.
Next two elements.
Are these two in the correct order?
Yes.
They are in the correct order.
11 is less than 14.
Perfect.
Move forward.
Compare the next two elements.
Are they in the correct order?
## [72:30]
14 and 18.
Yes.
Perfect.
Move forward.
Are these two guys
in the correct order?
Yes.
Perfect.
Move forward.
Are these two guys
in the correct order?
Yes.
2027 is perfect order.
Move forward.
Are these two guys
27 and 3
in the correct order?
No, they are not.
So do what?
Swap them.
So 3 comes here.
27 goes there.
Perfect.
Move forward.
Compare next two neighbors.
Okay.
## [73:00]
So these two guys
are these two guys
in the correct order?
Yes.
Great.
Move forward.
Oh.
Now we are out of the array.
There is no next element.
So the first pass is done.
So first pass is done
and we have the array like this.
Okay.
Great.
Now let's
keep on repeating this
until the array is sorted.
Again we start
from the beginning.
Yes.
Are these two elements
2, 11 in the correct order?
Yes.
## [73:30]
We can move forward.
Are these two
in the correct order?
Yes.
But here let's move forward.
Are these two
in the correct order?
Yes.
Go forward.
In the correct order?
Yes.
Move forward.
Are these two guys
20 and 3
in the correct order?
No.
So do what?
Swap them.
3 comes here.
20 goes there.
Amazing.
Compare these two.
Are they both in the correct order?
## [74:00]
Yes.
Great.
Move forward.
Are they both in the correct order?
Yes.
Great.
Move forward.
Okay.
Now we have reached the end.
There is no next element.
So second pass is also done.
Second pass is also done.
Great.
Let's again repeat this process.
So again we start from the beginning.
Are these two guys
2, 11 in the correct order?
Yes.
## [74:30]
Say order.
Move forward.
Compare 11, 14.
Yes.
Correct order.
Do nothing.
Move forward.
Are these two in the correct order?
Yes.
Move forward.
Next is 18, 3.
Are these two in the correct order?
Yes.
Oh.
No.
18 is bigger.
So what we should do?
We should swap them.
## [75:00]
3 comes here.
18 goes there.
18 goes there.
Move forward.
Are they both in the correct order?
Yes.
Correct order.
Yes.
I think the remaining part is fine.
Reach the end.
We can stop.
So third pass is also done.
Let's move to the next pass.
Compare these two.
2, 11.
## [75:30]
Perfect.
No problem here.
11, 14.
Perfect.
No problem here.
I'll just remove this.
14, 3.
Yes.
They are in the wrong order.
So do what?
Swap them.
3, 11.
Correct order.
Correct order.
Correct order.
Correct order.
End of the array.
Great.
This pass is complete.
Go to the.
Next pass.
Compare these two.
Perfect.
Oh.
Here.
Oh.
Did I miss something?
## [76:00]
2, 11, 14, 3.
Oh.
This should be 14.
My brother.
This should be 14.
Not 11.
We swap numerate.
Chik hai.
So these two.
In the perfect order.
Great.
In the wrong order.
Swap them.
Okay.
In the correct order.
Correct order.
Correct order.
Correct order.
Correct order.
So this pass also ends.
Let's do the one more pass.
## [76:30]
Now in the next pass, if you see, everyone is in the correct order.
Everyone is in the correct order.
So we can stop.
We can stop and say the array has now been sorted.
The array has now been sorted.
Chik hai.
Is this idea making sense to everyone?
A little bit sense that what we are trying to do?
We are saying that if two neighbors are in the wrong order, just swap them.
And keep on doing this until the array is sorted.
## [77:00]
Until the array is sorted.
Chik hai.
Let's see a better example.
Let's see a smaller and a better example.
Let's say we have 10, 2, 4, 12, 6.
Let's make this maybe 2.
Okay.
Let's try to run this algorithm for this array.
Chik hai.
So we start with these two elements.
## [77:30]
Are they in the correct order?
Yes.
Perfect.
Move forward.
Are they both correct?
No.
4 should appear first.
So we swap them.
4 comes here.
22 goes there.
Great.
Now compare these two.
Are they both in the correct order?
No.
Swap them.
So 12.
22 goes here.
Then compare these two.
Are they in the correct order?
No.
Swap them.
6 comes here.
And 22 goes there.
Now there is no next element.
Guys.
## [78:00]
Can I say after the first pass?
After the first pass.
What has happened?
What has happened after the first pass?
Can I say this part of the array has been sorted?
And this part still needs to be sorted.
The largest element, I can say after every pass, the largest element of the unsorted region
## [78:30]
will reach at the end.
Yes.
Let's see this in the next step as well.
Okay.
The next step.
We again start from the beginning.
Start here.
Compare these two.
## [79:00]
Are they both in the correct order?
No.
They are not.
So swap them.
4 comes here.
10 goes there.
Great.
Compare the next ones.
Are they both in the correct order?
Yes.
Great.
Are they both in the correct order?
Yes.
Oh.
No.
6 should come first.
6 comes here.
12 goes there.
Compare these two.
Are they both correct?
Yes.
Go forward.
End of the array.
Hmm.
Great.
Now we can stop.
Now can we say.
## [79:30]
These two elements have been sorted.
And this part is still unsorted.
Yes.
So now A is getting sorted from the back.
From the back.
K.
Let's repeat the same process.
Let's do the next pass for this.
Okay.
Compare these two elements.
## [80:00]
Are they correct?
Yes.
Are they correct?
No.
Swap them.
6.
10.
Are they both correct?
Yes.
Are they both correct?
Yes.
Out of the array.
We can stop.
Now we can say.
This part of the array has been sorted.
Only this part is left.
Only this part is left.
## [80:30]
Great.
So let's again do the same process.
Compare these two.
Are they both in the correct order?
Yes.
They are.
Are they both correct?
Yes.
Are they both correct?
Wait a minute.
Do I even need to check further?
If I already know this part is sorted?
Do I even need to go further?
I think just comparing these two elements should be enough.
Should be good enough.
## [81:00]
Right?
Because this part is already sorted.
So no need to go ahead.
Just check for this unsorted part.
Just check for this unsorted part.
All right.
Check.
Check.
So let's see.
What is happening?
What is happening?
Initially the complete array was unsorted.
Right?
Initially the complete array is unsorted.
In the beginning.
Unsorted is
## [81:30]
0 to n minus 1.
The last part.
Right?
What is sorted?
Nothing is sorted.
Okay.
Then once the first pass is completed.
We can say.
The last element is now sorted.
Last element is now sorted.
Or I can write like this.
Key n.
Exclusive.
Or let's write this only.
0 to n minus 1 is unsorted.
In the next pass.
## [82:00]
When we reach here.
Can we say.
Now 0 to n minus 2 is unsorted.
And n minus 1.
To n minus 1 is sorted.
This part is sorted.
The next step what will happen?
This part will be unsorted.
And the next two elements.
Will be sorted.
So I can say.
The sorted region will be.
## [82:30]
Starting from the last two elements.
That is.
N minus 2.
N minus 1.
And unsorted part is.
From 0 to n minus 3.
This is now the unsorted part.
Okay.
Eventually what will happen?
If we continue doing this.
What will happen?
At the end.
Only two elements remain here.
And this part is now completely sorted.
Here we can say.
## [83:00]
At last.
0 to 1 is unsorted.
And from 2 to n minus 1.
It is sorted.
We just do the last step.
In the last step.
What will happen?
Only one element remains here.
And this entire part is sorted now.
So we will say.
This 0 to 0 is unsorted.
And 1 to n minus 1 is sorted.
## [83:30]
Like.
Is this progression clear to everyone?
Right.
How this algorithm will work?
First the entire array is unsorted.
Then this part is unsorted.
Then this part is unsorted.
This part is unsorted.
And eventually.
The entire array will be sorted.
Okay.
So now.
What we are trying to do is.
On every pass.
We are checking here.
What will come at.
Let's say.
N minus 1.
Then what will.
What will come at.
## [84:00]
This last place.
Then what will come at.
This second last place.
Then what will come at this.
Third last place.
And so on.
Okay.
So what we can do is.
We can write a loop.
Instead of going from 0 to n.
I will write a loop.
From back.
That I will start from n minus 1.
That what will come here.
At n minus 1.
Till what will come at 1.
Till what will come at 1.
I minus minus.
Okay.
Now.
## [84:30]
In the first step.
In the first step.
I can say.
The entire array is unsorted.
So here.
If you see.
I is.
N minus 1 here.
I is.
N minus 1 here.
At this point.
Here.
I is.
N minus 2.
Here.
I is.
N minus 3.
At last step.
I will be.
At 1.
I will be at.
1 here.
## [85:00]
Yes.
At this point.
We can stop.
Okay.
Loop starts from.
N minus 1.
We say.
The entire part.
Is unsorted.
Chik hai.
So.
Can we write a loop.
Like this.
For.
J equal to 0.
J less than n.
J plus plus.
You can say.
If.
## [85:30]
A of j.
Is more than the next guy.
That is.
J plus 1.
Do what.
Swap.
A of j.
A of j plus 1.
Swap.
These two guys.
If they are in the wrong order.
Just swap them.
Just swap.
Chik hai.
Now.
Is this code.
Somewhat.
Makes sense to everyone.
That.
What.
We are trying to do.
## [86:00]
Yes or no.
We can make this.
Little better as well.
But.
First tell me.
Is this one making sense.
At first we say.
Achcha.
This part is unsorted.
Repeat this.
Full process.
For this part.
Then this part is unsorted.
## [86:30]
Repeat the same process.
For the entire array.
We are doing here.
But.
If we want.
We can stop this.
At i.
We can stop this at i.
We can stop this at i.
Because.
Only till i.
Is the unsorted part.
Only till the i.
We have the unsorted part.
Explain.
External loop.
## [87:00]
Do the code.
What if the largest element.
Is the first index.
Okay.
You will confuse between.
i2 and minus 1.
Okay.
So i'll make.
Things a little easier for you.
Just give me a second.
I'll just connect my ipad.
Just give me a minute.
I'll just make it easier for you.
Just give me a second.
Nice.
Nice.
## [87:30]
Nice.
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
Okay.
So, people are asking why did we do n-1 here?
Why we need this loop?
Okay.
First thing I just want to understand like is everyone clear with the swapping part?
What exactly we are doing?
What exactly we are doing?
We are just swapping the, looking for every consecutive elements.
If they are not in the correct order, we are just swapping them.
## [91:00]
We are just swapping them.
Okay.
Okay.
Now, what is happening at every step?
Let's say, let's say we have this array.
4, so 10 is here, 12 is here, 10 was here, so 22 was here, 6 was here.
So, let's say this was our initial array.
Let's say this was our initial array.
This was the array given to us.
This was the array given to us.
## [91:30]
Okay.
After the first pass, in the first pass, what we are trying to find, ki what will come here?
What will come here?
Okay.
How we are finding that by comparing the neighbors that if they are in the wrong order, just swap
them.
So, let's do a quick dry run.
But what will happen?
Let's say we have this array with us.
Let's just copy this entire thing.
## [92:00]
Okay.
Okay.
Okay.
Okay.
So, we start from here.
Initially, i is n minus 1.
Okay.
So, what do we do?
We search in this region.
We apply the process.
In which region?
We apply the process in this region.
In this region.
Okay.
We check.
Okay.
## [92:30]
Are these two elements in the correct order?
Yes.
There are no issues.
Are they correct?
10, 12.
10, 12.
1 should be 4.
This should be, if 10 is here, this should be 4.
This is not correct.
Okay.
10, 12.
This should be 4.
This is not correct.
10, 12.
## [93:00]
Thank you.
## [93:30]
Thank you.
## [94:00]
Thank you.
## [94:30]
Thank you.
## [95:00]
Thank you.
Thank you.
## [95:30]
Can you guys see me, hear me?
Is my screen visible?
Yes.
All good now?
Yes.
Great.
Thank you guys for the patience.
We will continue.
We will continue.
Okay.
So, we were saying initially i is n minus 1.
## [96:00]
Okay.
So, what we will do?
We will start this process of swapping from this array.
Right?
We compare 10 and 12.
Are they both in the correct order?
Yes.
No problem.
So, move forward.
Is this 12 more than 4?
Yes.
They are in the wrong order.
So, do what?
Swap them.
So, 4 comes here and 12 goes here.
Then compare this 12 with this 22.
Correct order.
Do nothing.
Compare this 22 with this 6.
## [96:30]
They are in the wrong order.
In the wrong order.
So, you swap them.
This becomes 6.
This becomes 22.
Perfect.
Now, j has reached i.
j is here.
We should not run a loop at this point.
Why?
Because it will go out of the array.
This thing will go out of the array.
So, we stop.
That is why we have less than i here.
Now, this part has been sorted.
Now, repeat the same process for this part.
## [97:00]
Now, we are deciding what will come at n minus 2.
What will come at n minus 2.
Great.
So, again we start from 0.
Is 10 and 4.
Is 10 more than 4?
Yes.
So, swap them.
4 comes here.
10 goes here.
Then compare these two.
They are in the correct order.
So, nothing will happen.
Compare these two.
6.
Wrong order.
Swap them.
6, 12.
Cheek.
Now, j has reached i.
## [97:30]
j has reached i till the last.
So, stop.
So, stop.
We can say this part now has been sorted.
Again repeat the same process for this part.
So, 4, 10.
In the correct order.
No worries.
Then compare these two.
They are in the wrong order.
Swap them.
So, 6 comes here.
10 goes there.
And we have reached i.
And we have reached i.
So, we can stop.
Now, this part has been sorted.
Great.
## [98:00]
Now, i is at this point.
i will be at this point.
Cheek.
You compare these two.
No swap happened.
Nothing happened.
We can reach i.
Great.
Break.
Now, i reaches 0.
And we have run loop till 1 only.
So, now this part, this complete array has been sorted.
This complete array has been sorted.
Now, do you guys understand that this, how this i is taking care of the unsorted and the
sorted part?
## [98:30]
Yes.
So, we can say at every point, at every point, 0 to i is unsorted.
0 to i is unsorted.
We will apply the swapping logic only in that region.
We will apply the swapping logic only in that region.
We can say 0 to i is unsorted.
So, swap there.
## [99:00]
Now, does this make sense that how this code will be working?
How this code will be working?
Let me do a quick poll.
I will open the chat also.
So, if anyone has any doubts on this bubble sort.
Great.
## [99:30]
I think everything is clear.
That's nice.
Great.
Now, guys, we can optimize this bubble sort a little bit.
Thicken.
Guys, can you tell me if no swap happened in the process?
For example, I give you an array.
Let's say we have 1 and 2.
## [100:00]
We have 5, 4 and 3.
Let's say we have this array.
Initially, the entire part is unsorted.
So, we will do the swap process in the entire array.
Okay.
So, we start with 1, 2.
Are they both in the correct order?
Yes.
Let's check here.
Again, no problem.
Here, there is a problem.
They are in the wrong order.
So, swap them.
## [100:30]
4 goes here.
5 comes here.
Wrong order.
Swap them.
3, 5.
That's it.
We can say now this 5 has been sorted.
Now, this 5 has been sorted.
This 5 has been sorted.
Amazing.
And the remaining part is still unsorted.
So, let's repeat the same process here.
Are they both sorted?
Are they both correct?
Yes.
Are they both correct?
Yes.
Are they both correct?
Yes.
## [101:00]
Thank you.
## [101:30]
Thank you.
## [102:00]
Thank you.
## [102:30]
Thank you.
## [103:00]
So, let's continue for two, five, five minutes more.
Let's just complete bubble sort and I'll put the remaining video offline for instance,
it's an assault and the remaining part.
He can, let's just complete the last part.
He can, you were saying here, can we break early?
Can we stop the process earlier?
## [103:30]
So, here there is a wrong order.
So, what we do?
We swap these two, three, four, and that's it.
We can say, now, the array is sorted till this part.
Till this part.
Till this part.
Okay.
We again repeat the process.
Are these two correct?
Yes.
Are these two correct?
Yes.
We have reached the end.
## [104:00]
Guys, we have reached the end and no swap happened during this process.
Yes.
If no swap happened, can we say the array has been sorted?
If no swap happened during this process, can we say we can stop the array has been sorted?
So, what we can do is, in this only, we can do a small optimization.
That is, we can maintain a boolean that any swap happened or not.
## [104:30]
Any swap happened or not.
So, swap is initially false.
If there is no swap, then, if there is no swap, if there is no swap, then, if there is no swap, make it true, then, a swap is done.
Okay.
Then, when you come out, you can say, if swap is still false,
then, what we can do?
We can stop the process in saying, the array has been sorted.
They can say here, the array has been sorted.
The array has been sorted.
## [105:00]
Did everyone understood this swap optimization that we can break early if no swap happened?
We can break early if no swap happened.
That means the array was already sorted.
Let's move to our next algorithm, that is, insertion sorted.
## [105:30]
As the name suggests, we are trying to insert something.
We are trying to insert something.
So, how does this algorithm start is, that in this array, we have two regions.
One is this sorted region and one is this unsorted region.
Okay.
So, we assume this only one single element is already sorted and all these elements are unsorted right now.
So, what we will do at every step, we will try to move one element from the unsorted part to the sorted part.
## [106:00]
We will try to insert one element from the unsorted part to the sorted part.
So, if we want to insert this one here, how this part will look like?
So, this 23 should come here and 1 should go there, right?
So, we can say, now this part is sorted and the remaining part is still unsorted.
Okay.
Great.
Great.
Then, we try to insert this 10 into this sorted region.
## [106:30]
So, where this 10 should go?
Yes.
This 10 should come here.
So, what should happen?
1 should come here and 23 should go there.
So, we can say, now this part is sorted and the remaining part is still unsorted.
Okay.
Great.
Then, we try to insert this 10 into this sorted region.
So, where this 10 should go?
Yes.
This 10 should come somewhat here.
Okay.
This 23 should go there and 10 should come here.
## [107:00]
Okay.
So, once this happens, the array will look something like this.
10 goes here and 23 comes at the last.
Now, we can say, the first three elements are sorted and the remaining part is still unsorted.
Okay.
Great.
Then, we will try to insert this 5 into this sorted region.
Okay.
So, where this 5 should go?
Okay.
So, where this 5 should go?
This 5 should go between this 1 and 10.
## [107:30]
Between this 1 and 10.
So, how we can check that?
We can check.
Is this value more than 5?
Yes.
Is this value more than 5?
Yes.
So, it should come here.
Is this value more than 5?
Yes.
So, it should come here.
Is this value more than 5?
No.
No.
So, what we can do?
At the next spot, we can insert 5.
We can insert 5 at this spot.
So, what will happen after this step?
What will happen after this step?
23 goes here.
10 goes here.
And finally, 5 comes here.
And we can say, this part is sorted and this part still needs to be sorted.
## [108:00]
Now, we will try to insert this 2 in this sorted region.
Now, where this 2 should go?
This 2 should go between this 1 and 5.
So, what we will do?
We will move this 23 here.
Move this 10 here.
Move this 5 here.
## [108:30]
And then finally, place this 2 at this spot.
So, after this step, what will happen?
The array will be 1, 2, 5, 10 and 23.
Now, this part is sorted and this part still needs to be sorted.
Great.
## [109:00]
Now, we just need to insert 4 in this sorted region.
Now, where this 4 should go?
This 4 should go between this 2 and 5.
So, what we will do?
We will move this 23 here.
We will move this 10 here.
We will move this 5 here.
And finally, place 4 here.
So, let's do that.
This will become 1, 2, 4, 5, 10 and 23.
## [109:30]
And we can say, now the entire array has been sorted.
Entire array has been sorted.
Yes.
Great.
Now, let's see how we can write the code for this.
How we can write the code for this.
Okay.
So, in the very first step, we are trying to insert this element in the sorted part.
We are trying to insert this element.
Then, we are trying to insert this 10.
## [110:00]
Then, we are trying to insert this 5.
Then, we are trying to insert this 2.
Then, we are trying to insert this 4.
Yes.
So, first we are trying to insert element at index 1.
Then, element at index 2.
Then, element at index 3.
At 4.
At 5.
So, we need a loop.
We need a loop.
We need a loop that starts from 1.
We need a loop that starts from 1 and goes till the last.
## [110:30]
That we are trying to insert the element at index i into the sorted region.
Okay.
Okay.
Okay.
Now, what is the process we can apply?
What is the process we can apply?
Okay.
Let's see.
We are on this step.
Let's see.
We are on this step.
Our i is here.
Our i is here.
Okay.
We can create a variable j.
We can create a variable j at this point.
## [111:00]
At this point.
At i minus 1.
We will check.
Is this value more than 5?
Yes, it is.
So, what we should do?
We should move this 23 here.
We should move this 23 at the next location.
So, we move this 23 at this place.
Oh, no.
But if we do that, we will lose this value 5.
We will lose this value 5.
We will lose this value 5.
So, first step should be that let's store this value 5.
## [111:30]
Let's store this value 5 in a temporary variable a of i.
Temp will be a of i.
Okay.
J is currently at i minus 1.
J is currently at i minus 1.
Okay.
Is this value more than 5?
That is at temp.
So, at this point.
Temp is equal to 5.
Okay.
So, is this value more than 5?
Yes.
Yes.
So, move it to the next spot.
## [112:00]
Move it to the next spot.
So, we can say a of j plus 1 should be equal to a of j.
We can say a of j plus 1 should be equal to a of j.
Okay.
Once we do this, this place becomes 25.
This place becomes 25.
Perfect.
Sorry.
23.
This becomes 23.
And then we do j minus minus and go away.
Okay.
Now, check.
Is this value more than 5?
## [112:30]
Yes.
It is more than 5.
So, move this value one step to the right.
So, we do again a of j plus 1 equal to a of j.
So, this spot becomes 10.
This spot becomes 10.
Then you compare with the previous one.
Do j minus minus.
Is this 1 more than 5?
No, it is not.
So, we can stop our loop and insert this 5 here.
Insert this 5 here.
Insert this 5 here.
## [113:00]
Okay.
So, we need to write a loop here.
Loop will be.
While this j is greater than equal to 0.
And a of j.
A of j is more than 10.
You can do this shifting.
You can do this shifting.
And do j minus minus.
## [113:30]
And once you are out of the loop.
You can say.
A of j plus 1.
Should be equal to 10.
Equal to 10.
Let's move this code here.
And let's do a complete diagram.
Or a given array.
Okay.
What we are saying is.
Let's store the current element.
In a temporary variable.
Let's create a variable j.
That starts from i minus 1.
So, while j is greater than equal to 0.
And a of j is more than 10.
We will shift it.
Once that towards 0.
So, let's do a complete diagram.
And let's do a complete diagram.
And let's do a complete diagram.
Or a given array.
Okay.
What we are saying is.
Let's store the current element.
In a temporary variable.
Let's create a variable j.
That starts from i minus 1.
So, while this j is greater than equal to 0.
And a of j.
Is more than 10.
## [114:00]
We will shift it.
Once that towards the right.
So, we can say.
A of j plus 1.
Should be equal to.
A of j.
And do.
J minus minus.
And once.
The shifting of larger elements are done.
You can place the current element.
At j plus 1.
And do j minus minus.
And once.
The shifting of larger elements.
Are done.
You can place the current element.
At j plus 1.
And do j minus minus.
And do j minus minus.
And once.
The shifting of larger elements.
Are done.
You can place the current element.
## [114:30]
At j plus 1.
At.
J plus 1.
At.
J plus 1.
Alright.
Let's do a quick dry run of this code.
On this given example.
Let's start with this one.
## [115:00]
We have it here.
We can actually erase this part.
Okay.
Let's say.
We have this array with this.
I'll just remove this.
Okay.
Let's say.
We have this array with this.
I'll just remove this.
Okay.
So.
Initially.
I'll just remove this.
I'll just remove this.
Okay.
So.
Initially.
Our variable.
I is here.
At index 1.
I is here.
At index 1.
Okay.
Then.
We store this value.
In a temporary variable.
Temp is.
A of i.
That is 1.
Then we create a variable.
J at i-1.
## [115:30]
Then we check.
Is this value.
More than 10.
First.
Is j greater than or equal to 0.
Yes.
J is at index 0.
1.
2.
3.
4.
5.
So.
J is still in the array.
And.
It is more than 10.
Yes.
It is.
So.
Do what?
Do.
A of j plus 1.
Equal to a of j.
So.
This moves.
Right.
We'll say.
This spot.
Equals to.
This current spot.
So.
## [116:00]
Now.
This.
Is this value.
More than 10.
First.
Is j greater than or equal to 0.
Yes.
J is at index 0.
1.
2.
3.
4.
5.
So.
This value becomes.
23.
And.
We do.
J minus minus.
We do.
J minus minus.
Now.
We are out of the array.
We are out of the array.
That means.
This loop will break.
We'll come out of the loop.
And.
At j plus 1.
We insert 10.
So.
## [116:30]
J is right now.
Minus 1.
So.
At.
It's plus 1.
That is 0.
We insert 1.
We insert 1.
So.
Now.
We have.
Now.
We can say.
This part has been sorted.
And.
Now.
You can do.
I plus plus.
Go to the.
Next.
Now.
We'll try to insert this 10.
In the.
Sorted part.
In the sorted region.
Okay.
Now.
You update your temp.
To.
10.
## [117:00]
J will be where.
J will be here.
At.
I minus 1.
Now.
You compare.
Is this.
23.
More than.
10.
Yes.
It is.
So.
Move it.
One step.
Towards the right.
Move it.
One step.
Towards the right.
So.
23.
So.
This place.
Now.
Becomes.
23.
And.
We do.
J minus.
Minus.
Minus.
## [117:30]
Check.
Now.
We check.
More than.
10.
No.
It is.
False.
So.
We will.
Come out.
Of this.
Loop.
And.
Put.
This.
10.
Comes.
Here.
And.
We can.
Say.
Now.
The.
First.
Three.
Elements.
Have been.
Sorted.
Perfect.
Now.
You.
## [118:00]
Do.
Five.
That.
We have.
To insert.
J.
Will.
Start.
From.
I.
Minus.
One.
Compare.
Is.
This.
23.
More.
Than.
Five.
Yes.
It is.
So.
Move.
This.
One.
Step.
Right.
So.
Ten.
Goes.
## [118:30]
Five.
And.
We.
Do.
J.
Minus.
Minus.
Check.
Here.
Is.
This.
One.
More.
Than.
Five.
No.
It is.
Not.
So.
This.
Loop.
Stops.
And.
At.
J.
Plus.
One.
You.
Put.
This.
I.
I.
Plus.
Plus.
Now.
## [119:00]
Try.
To.
Insert.
This.
Two.
Here.
What.
Will.
Happen.
Tenth.
Becomes.
Two.
J.
Again.
Start.
From.
I.
Minus.
One.
Check.
Is.
This.
Value.
More.
Than.
Two.
Yes.
So.
Move.
It.
Right.
Move.
It.
Right.
## [119:30]
This.
Becomes.
Ten.
You.
Do.
J.
Minus.
Minus.
Minus.
Minus.
Minus.
Minus.
Now.
You.
Check.
Is.
This.
Value.
More.
So.
You.
Stop.
And.
Finally.
Insert.
Two.
Here.
Now.
If.
You.
See.
## [120:00]
This.
Part.
Has.
Also.
Been.
Sorted.
This.
Is.
One.
Two.
Five.
Ten.
And.
Twenty.
Three.
Now.
You.
Put.
The.
You.
Start.
From.
I.
Minus.
One.
Is.
This.
Value.
More.
Than.
Four.
Yes.
It.
Is.
So.
Move.
It.
One.
Step.
Towards.
## [120:30]
The.
Right.
So.
23.
Goes.
Here.
23.
Goes.
Here.
And.
We.
Do.
Eight.
This.
Is.
Ten.
And.
Then.
Do.
J.
Minus.
Minus.
Is.
This.
Value.
More.
Than.
The.
Four.
Yes.
Move.
It.
Here.
So.
Five.
Goes.
There.
And.
## [121:00]
You.
Just.
Insert.
Four.
At.
J.
Plus.
One.
And.
Then.
You.
Do.
I.
Plus.
Plus.
You.
Are.
Out.
Of.
The.
Array.
This.
Makes.
Sense.
Try.
To.
Code.
It.
Your.
Assignments.
## [121:30]
Let's.
Solve.
Question.
For.
The.
Day.
That.
Is.
Merge.
Two.
Sorted.
Array.
That.
Contains.
The.
Elements.
From.
Both.
The.
Arrays.
So.
This.
Will.
Be.
Something.
Like.
One.
Seven.
Eight.
One.
Fifty.
One.
Eighteen.
## [122:00]
Nineteen.
Fifteen.
Nineteen.
Fifteen.
Right.
What I've done is.
I've put.
The.
Elements.
Of.
Array.
A.
First.
And.
I've.
Put.
The.
Elements.
Array.
A.
First.
And.
I've.
Put.
The.
Array.
First.
And.
The.
Array.
Thank you.
## [122:30]
Thank you.
## [123:00]
Thank you.
## [123:30]
Thank you.
## [124:00]
Thank you.
## [124:30]
Thank you.
## [125:00]
Thank you.
## [125:30]
Thank you.
## [126:00]
So, we need to return the array in ascending order as well.
## [126:30]
We need to merge these two arrays and sort them.
So, one idea can be that first let's say if the first array is of size n, it is of size n and the second array is of size m, then you can create a new array c, you can create a new array c of size n plus m, copy all the elements of array a first.
## [127:00]
Here, then copy all the array c, then copy all the array c, then copy all the array b here in the remaining part and then apply any sorting algorithm like selection sort, you can do bubble sort or you can do insertion sort.
Okay, and finally sort this array, you may use inbuilt sort function as well, okay, but can we solve this problem without using any sorting algorithm because the given array are already sorted.
## [127:30]
So, let's see how we can do that, let's see how we can do that, okay, now first of all, first array contains 5 elements, second array contains 1, 2, 3, 4, 5, 6, 7 elements, okay.
## [128:00]
Okay, then we create an array c, an array c of size 12, so 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12.
Okay, now if I ask you, what should come at the first spot, what should come at the first spot?
## [128:30]
Can 7 come here, can 7 come here, or can 6 come here, no, because we already know that these two arrays are sorted, the first element will either be 1 or it will either be this 2.
## [129:00]
Yes, so what we can do is, we can maintain two pointers, let's say one pointer i is here, i is placed here, I will just write it like this, i is here.
At this location, j is here, j is here, in the second array, and we maintain a k here for the third array, okay.
Then we check, is this a of i less than this b of j, yes, this one is smaller, so what should come here?
## [129:30]
One should come here, so we put one here, we put one here, and move this pointer forward, this k also goes forward.
Then we compare this 2 with this 7, out of these 2, which one should come first?
Yes, this 2 should come first, so we put this 2 here, and do j++, j++, and k also moves like this.
## [130:00]
Then we compare 5 and 7, which one should appear first?
5 should appear first, so we put 5 here, and do j++, and k always moves forward.
Make sense?
Make sense?
Make sense?
Make sense?
Make sense?
Then we compare this 6 with this 7, out of these 2, which one should come first?
Yes, 6 should come first, so we put 6 here, move this j forward, and k always move forward.
## [130:30]
Great!
Then we compare this 7 with this 9, which one should come first?
Yes, this 7 should come first, so we put this 7 here, do i++, and k always move forward.
Great!
Then we compare this 8 with this 9, now which one should come first?
Yes, this 8 should come first?
Yes, this 8 should come first, so we put 8 here, do i++, and do this k++ as t.
## [131:00]
Okay?
Now, out of this 9 and 180, which one should come first?
Yes, this 9 should come first, so we put this 9 here, do j++, j goes here, and k goes here.
Okay?
Then we compare this 18 with this 150, yes, 18 should come first, so we put 18 here, add
c of k, we put 18 here, then we do j++ and k++ as t.
## [131:30]
Then we compare this 19 with 150, out of these 2, 19 should come first, so we put 19 here,
and do i++ and do i++, then we compare 59 with this 150, which one should come first?
Which one should come first?
Or let's make it maybe 519, let's make it 519.
Out of these 2, which one should come first?
## [132:00]
Yes, this 150 should come first, so we put 150 here and do i++, then we compare this 160
with this 160 with this 519, so 160 should come here, this ends, and k is here.
160 put here, okay, now we should move k to here, okay.
## [132:30]
Great.
Now if you see, i is completed, i is completed.
Now it is possible there could have been more elements as well, can we say, now just directly
copy all these elements here, just copy all these elements here, yes, that's it.
So we can put this, 519 here, to j++, to k++, and this process ends.
Now if you see, we have merged 2 sorted arrays without using any sorting algorithm.
## [133:00]
Isn't that amazing?
Isn't that amazing?
Yes.
Let's try to write the code for this.
So what we are doing is, we are resuming, we have an array A, we have an array A, of size
m, we take the input for it, input we can take using a loop, then we have an array B, of size
m, we take the input of B as well using a loop, once the input part has been done, we can create
## [133:30]
an array C, of size n+m, correct, then we create 3 pointers, we create pointer i for the first
array A, we create j=0 and k=0 as well, i is for A, j is for B, k is for C.
## [134:00]
Then in the first loop, what we can do?
We are comparing elements from both the arrays, we are comparing elements from both the arrays, right?
Like this.
So the comparison will be done until both of them have some elements, till this i is in this
array and this j is also within this array, okay?
So we can write, while i is less than n and j is less than m, what we can do?
## [134:30]
We compare A of i with B of j. If A of i is smaller than B of j, then what we should do?
We should do C of k equal to A of i and do i++. Otherwise, we can pick from the second array that is B.
## [135:00]
We will do C of k equal to B of j and do j++ here and k++ will be done at every step.
That's how we can do the comparison and put the best one into the C array.
Now this loop will stop when one of the array is completed, when one of the array is completed.
Let's say in this point, when i reached the end, j was here and at that time we should just copy all the remaining elements.
## [135:30]
So we can just say, while j is less than m, what we can do?
We can do C of k equal to B of j and move both pointers forward j as well as k.
Now one more thing is remaining. It can happen, let's say, if it was the other way around.
## [136:00]
What if this array was written first, this was A and this was B. It can happen, right?
And in that case A was still remaining and B would have been finished.
B would have been finished. In that case, we should have copied the remaining elements of A as well.
Remaining elements of A as well. So same loop should come. Same loop should come for i as well.
## [136:30]
Maybe I will write that first. While i is less than n, C of k equal to A of i and do i++.
In case any one of the array is remaining, we just copy the remaining elements as it is.
So I will do a quick dry run on a small test case. Let's say A is 10, 20 and B is 7, 8 and 15.
## [137:00]
Okay. So first we create an array C of size 5. 1, 2, 3, 4, 5. Initially i will be here, j will be here, k will be here.
Is i less than n? Yes, it is. Is j less than m? Yes, it is. So compare.
Is this 10 less than 7? No, it is not. So we pick 7 here. We pick 7 and do j++ and k also moves forward.
## [137:30]
Great. Then we compare 10 with this 8. 8 is smaller. So we put 8 here. Do j++ and k++ as well.
Then we compare 10 with 15. Here, now this is true. 10 is less than 15. So 10 comes here. And we do i++.
## [138:00]
Then we compare 15 and 20. Here 15 wins. So we should have done k++ also. So 15 comes here. We do j++ and k++ as well.
So now if you see this v is completed. Now the remaining part is just copy all the elements of the array A to this array C. So in this case we will come out of this loop and which loop will run now? This loop will run. This loop will run.
## [138:30]
So we will just copy this. So this 20 will come here. And we do i++ and k++ as well. Now this loop stops because i has also reached the end. Now will this loop run? No. This loop will not run because j is already out of the second array. So these two loops will help us just copy the remaining parts.
## [139:00]
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
## [139:30]
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
## [140:00]
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the new array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [140:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [141:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [141:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [142:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [142:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [143:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [143:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [144:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [144:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [145:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [145:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [146:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [146:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [147:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [147:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [148:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [148:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [149:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [149:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [150:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [150:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [151:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [151:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [152:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [152:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [153:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [153:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [154:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [154:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [155:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [155:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [156:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [156:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [157:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [157:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [158:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [158:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [159:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [159:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [160:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [160:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [161:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [161:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [162:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [162:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [163:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [163:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [164:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [164:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [165:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [165:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [166:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [166:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [167:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [167:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [168:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [168:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [169:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [169:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [170:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [170:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [171:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [171:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [172:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [172:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [173:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [173:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [174:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [174:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [175:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [175:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [176:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [176:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [177:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [177:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [178:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [178:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [179:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [179:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [180:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [180:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [181:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [181:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [182:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [182:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [183:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [183:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [184:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [184:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [185:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [185:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [186:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [186:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [187:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [187:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [188:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [188:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [189:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [189:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [190:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [190:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [191:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [191:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [192:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [192:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [193:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [193:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [194:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [194:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [195:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [195:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [196:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [196:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [197:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [197:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [198:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [198:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [199:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [199:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [200:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [200:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [201:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [201:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [202:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [202:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [203:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [203:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [204:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [204:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [205:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [205:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [206:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [206:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [207:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [207:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [208:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [208:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [209:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [209:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [210:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [210:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [211:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [211:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [212:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [212:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [213:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [213:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [214:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [214:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [215:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [215:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [216:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [216:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [217:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [217:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [218:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [218:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [219:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [219:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [220:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [220:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [221:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [221:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [222:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [222:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [223:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [223:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [224:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [224:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [225:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [225:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [226:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [226:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [227:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [227:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [228:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [228:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [229:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [229:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [230:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [230:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [231:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [231:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [232:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [232:30]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
## [233:00]
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
The remaining parts in the array. That's it.
