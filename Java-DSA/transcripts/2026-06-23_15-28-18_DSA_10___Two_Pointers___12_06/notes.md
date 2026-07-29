# DSA 10 | Two Pointers | 12/06

## [00:00]
Hey, hi everyone.
## [00:30]
Everyone is able to hear me, see my screen.
Is the chat disabled for some reason?
## [01:00]
I don't see any chat.
Yeah, let's enable the chat that will be better.
Okay, so one thing which I want to point out before we start today's session.
So we were solving hash maps, hash maps and asset problems, we were solving those problems.
So there was this one question we were solving, group anagrams.
So there was this one issue with that.
## [01:30]
So basically what we were doing was, we were, so basically there was a case where there were
like 1B and 10Ds, right?
So what was happening is when we were converting that into frequency arena, so it was been converted
like this 1, 1, 0, right?
It was being converted into the string.
And then let's say there is another string, there was another string which has, which had
10B, 10Ds and other B, right?
So in that case also, it was getting converted into 1, 0, 1, right?
So as a result, what was happening was like the, okay, no, I think, yeah, sorry.
## [02:00]
Yeah.
So in this case also, in this case also, it was being converted into this 1, 1, 0, right?
Because 1B and 10 zeros, in this case is also it's 1B and 10 zeros, right?
So the issue was that, you know, like we couldn't differentiate between these two strings.
So a good way of solving this question would have been, when you create this hash, you add
the character, right?
And then you add the frequency.
For example, A is 0, B is 0, B is 1, C is 0, D is 10 and so on.
In this way, you would be able to differentiate.
Otherwise, this, this frequency strings were getting matched and as a result, it was getting
a wrong answer.
Right?
So this was the problem group anagrams.
In case, if you haven't attended the class, go and search this on good code and solve it
## [02:30]
for yourself or you can watch that recording.
We like, we had very less time last year, last evening.
So we, I was in a hurry.
So yeah.
So today we are going to, so today we are going to do it with the, sorry, today we are going
to solve two-pointer problems.
We're going to start with a three-pointer problem first, actually because the class says
that it's a two-pointer, we are going to start with a three-pointer problem first.
And then we are going to solve a couple of two-pointer problems.
And we are going to take probably two classes, max three classes, depending on the, how you guys,
how you guys are able to digest stuffs.
## [03:00]
But mostly it's going to be two classes on two-pointers, and then we will be moving on
to sorting, sorting questions.
Yeah.
Well, this was the prefix, some problems.
This I already discussed.
So it's nothing to, this, this problem.
I think I already had discussed.
I didn't, uh, write the code, but yeah.
Did you guys solve that question?
Longest palindromic, uh, sorry, longest non-reputing character.
I think I gave that as homework.
Right?
Please solve that question.
That's a very important question.
If you were unable to solve that question, we will take it in some doubt classes later, or maybe
we can take it up in next question.
No more.
We're here to start the class.
There's this question, right?
Which I gave.
I'm giving it to you.
Longest.
## [03:30]
No, not this one.
Is it?
No, not this one.
Longest.
Uh, subsequent without repeating characters.
You have this one.
Please solve this question.
Because we didn't solve this question in the class.
Please try to solve this question.
If you're unable to solve this question, let me know.
But it is, it is the same logic.
It is, it is almost the same logic that you've done.
You have to maintain a hash map of characters and you have to check whether this character has
appeared before or not.
And if the character has appeared before, you need to check that index, right?
You need the index of that character that has appeared already because you need the length.
You would figure out.
I've given you a hint.
Try to do it.
Uh, if you are unable to do so, we will take up this question in next couple of classes,
right?
Cool.
## [04:00]
No, no, no.
Not the longest consecutive sequence.
I've given the question.
This one.
Okay.
Sorry.
I think I am not writing to all.
I'm writing to everyone.
This is the question.
Yeah.
Longest abstract without repeating characters.
This one.
I, I already gave this as homework, but again, I'm giving it out to you because it's a very
important question.
Please don't leave this question.
Um, okay.
Uh, in case you're unable to solve it, let me know.
Uh, we will, uh, solve it.
Okay.
Okay.
Cool.
Let's start with the class.
So this question is pretty straightforward.
It says, sort an array of zero, one, and two.
Okay.
So, uh, I have already given the question, right?
## [04:30]
No, it is.
Okay.
You can't do a solve using set, right?
Uh, because, uh, anyway, we will, uh, we won't go to the question.
This, uh, we won't go to this question.
Otherwise, uh, we won't be able to, won't be able to continue with this class.
So let's, let's, uh, focus on that.
Okay.
Cool.
So there's a question.
Uh, this question says that you have to solve an array of zero, one, two.
There's a very famous question.
Right?
So famous that sometimes you don't even ask this question.
Don't even get asked this question.
Just kidding.
Yeah.
Basically it says that if an array, right?
You would be given an array of integers that the integers would only be zero, one, or two.
We saw a solid similar question.
## [05:00]
And the first time we already had a couple of sessions on two pointers.
Then you guys, like when we were, uh, solving two array questions over there, we solve this
question, right?
Sort an array.
It will only contain zeros and ones.
And this we already solved using two pointers.
Right?
So what we did was we took an eye pointer that was basically entrusted with the task of putting
zeros on the left side and a pointer J that was entrusted with the task of, uh, putting
one on the right side.
And this was all about it.
Right?
So we could have sorted this.
I mean, uh, we could have used the sort function to sort this array, but you know,
the problem with that was that it was giving a time complexity of N log N, right?
## [05:30]
Since you already know that this is an array, which only contains zero and one.
We leverage that property to bring our solution down to O of N. Okay.
So now very similar to this.
Now we are being told, we are given an extra, extra parameter where we are saying, okay,
there can be a two as well.
So there's now the array content zero, one or two.
There will be no other elements apart from zero, one or two.
And you have to sort this in one time because only organ time is very easy.
Anyone can do it using a sort function.
So again, I'm writing the question, sort an array, which will only contain zero, one or
two.
Right?
So when we are doing it in O of N, that's a very simple solution that comes to your mind
is count the number of zeros, count the number of ones and count the number
## [06:00]
of twos.
This can be easily done by traversing the array and keeping initializing this counters to zero.
And whenever you encountered the individual element, you would increment the individual
counter.
Right?
So now at the end, when you have this, you would just try to fill this array.
So let's say this count of zeros.
So let's say we have an array like this.
One, zero, two, two, one, zero.
So here your count of one would be two.
Count of zero would be two.
Count of one would be two.
And your count of two will also be two.
Right?
So now what you would do is, since you have to sort this array in ascending order.
So you will first fill this array with as many number of zeros as you find here.
So you will fill this with two zeros.
You would fill this with two ones then, and then you would fill this with two twos.
## [06:30]
Right?
This is very straightforward solution.
And your time complexity for this would be O of n.
But remember how many traversals you need to do to solve this question.
You need two traversals.
You need two traversals to solve this question.
And that is like O of n plus O of n.
Though the overall time complexity still comes out to be O of n.
Still, the interviewer would now ask you, hey, can you do this?
Instead of like, this solution is fine.
Time complexity-wise is O of n.
Great.
Can you bring this down?
Can you bring this down?
Can you bring this?
Instead of traversing the array twice to find out answer, can you do it in one traversal?
And that's where this question gets extremely interesting.
Right?
So you have to bring this two traversal down to one traversal.
## [07:00]
Okay.
So is the question here?
Let's take a quick poll.
Is the question here?
Yeah.
I have already prepared a timeline.
So maybe what I would do is I would share at least, like I have prepared the entire timeline.
But what I would do for now is I would share the topics that we are covering for at least
the next two weeks to start off it.
That would be helpful.
So yeah.
I would share it with the team and they would share it with you on the spot.
## [07:30]
Where's the poll gone?
There was a poll, right?
Mohawk, we are trying to solve a question on two, three pointers, basically that we have
to sort an array of zeros, ones and twos.
Okay.
So let's see if the poll, I'm not able to see the poll.
No, no, no.
Nothing is related to previous class.
Yeah.
## [08:00]
83% says clear.
I don't know why people are not clear.
70% because this question seems pretty straightforward, right?
You have to sort an array.
The array will only contain numbers between zero, one and two, right?
And you have to solve this in one time without using the sort function because the sort function
will take over N log in time.
So a very simple solution to this is having a count of zeros, ones and twos, and then filling
the array using the zeros first, then ones first and twos first.
That will sort the array, right?
But since this requires two traversals, one is where you have to traverse the array to get
the count.
And then the second traversal would be to fill this array with the required number of counts
that you just figured out here in the first traversal.
So now, therefore, you understand you require two traversals to solve this question.
## [08:30]
But then the interviewer would come up and tell you, hey, no, you need to solve it using
one traversal.
And that's something you want to see.
Okay.
Cool.
So this is basically a very famous, there's a very famous name for this.
Let me just see one thing, because this is not related to the problem, but just to make
it a bit interesting.
I'm sorry.
That's right.
Red, white and blue.
Okay.
Cool.
So, so this is basically called basically what you call a Dutch national flag algorithm.
## [09:00]
Just what you're going to see.
Okay.
I will let you know what I just Googled right now.
Okay.
That would be at the end.
But that is not important for the class right now.
Let's try to understand, you know, what is going on with the algorithm.
So we'll take, let's say three pointers.
Okay.
So let's say we will take the eye, which you can also call the red pointer.
Okay.
So I would be responsible to track the zeros.
Here, what we were doing is if you, if you remember the sort zero one, uh, uh, if you
remember this problem with the, with the array content only elements of zero and one, then
## [09:30]
we use an eye pointer and a J pointer.
You track the zeros and J pointer to track the ones.
Right.
Here it is zero one, two.
So now very, like very intuitively you can understand you would need three pointers.
So let's say we need a pointer for eye.
Right.
Then we need a pointer to track the ones.
And then we need another pointer to track the twos.
Straightforward.
Right.
So what does this mean is I would keep a track.
The eye pointer would keep a track of zeros.
The J pointer would keep a track of one and the K pointer would keep a track of two.
Okay.
## [10:00]
Cool enough.
Now, when you're trying to sort an array of zero one tools, you know that if you partition
this array, okay, let me now use a different, uh, color.
So that you don't get confused.
So now when you know that you have this array, right.
And if you want to partition this array, you know that zeros would number of zeros or all
the zeros would always be on the left side.
All the ones would always be on the middle and all the twos will always be on the right.
This is a very straightforward intuition.
So what I'm trying to do is I'm not trying to give you the algorithm.
I'm trying to first build the intuition basis on which you would arrive to the algorithm.
Right.
So again, when you see this array, right.
## [10:30]
And you know that you have to sort, right.
You have to sort the array.
You know that you have to put the zeros to the left, extreme left, put the twos to the
extreme right.
And you have to put the ones in the middle.
So as a result, what would happen is this eye pointer would be responsible for putting the
zeros on the left hand side, the J pointer.
And forget the J pointer, the K pointer, right, would be responsible for putting the twos to
the extreme right.
And the J, it would be responsible for putting the ones somewhere in the middle.
So with this intuition in mind, we are going to look at how can we formulate an algorithm.
So for that, let's take an example.
Okay.
## [11:00]
So the example, let's say, let me take a read pointer.
So the example array is 2, 0, 2, 1, 1, 0.
Okay.
Okay.
Cool.
So remember this chart that I is responsible for putting the zeros to the left.
K is responsible for putting the twos to the right of the array.
And J is responsible for putting the ones at the middle of the array.
And if you can ensure that all the zeros are in the left, all the twos are in the right,
and all the ones would naturally be, and it is pretty straight forward.
If all the zeros are to the left, and if all the twos are to the right, then you would
be left with only one and one would invariably be in the middle.
## [11:30]
So that will be any way taken care of.
Right.
Cool.
So now having said that, let's take a look at the algorithm.
So first, what we will do is, we will set an I.
We will set an I to the extreme left.
I mean, the 0th index.
Right.
Why?
Because this I is responsible for putting the zeros to the left.
That is why we are putting the I's at the start.
Okay.
Now, what about K?
Where should we put K?
Or what should be the initialization?
Or what should be the starting point of K?
Since K is responsible for putting the twos to the right.
So the first time it encounters the two, right, it should place it at the end.
## [12:00]
So that is why K would be at the end of the array.
I would be initialized at the starting of the array because the first time it encounters
a zero, it should be put at the extreme left of the array and so on.
Right.
Now, where should you initialize J?
Let's say we would initialize J also with I.
Right.
Because what I'm trying to get at is, don't worry too much about J.
J would automatically be taken care of because see, if you put all the zeros, if you somehow
managed to put all the zeros at the left, right, and put all the twos at the
right, then anyway, your ones would automatically be sorted in the middle.
Right.
Because there is only one number left.
Right.
## [12:30]
Let's say, let's consider a case where you have put all the zeros to the left and all the
twos to the right.
Then you're left with ones at the middle, right?
So that can be taken care of.
So you don't need to worry too much about this J. All you to worry about is the twos
and the ones.
So what we're going to do is whenever we're going to see a two, we're going to say, hey,
put this two at the extreme right.
And whenever we see a zero, we're going to say, hey, put this zero at the extreme left.
Okay.
Okay.
Now let us write on to this example.
So let me put it to green.
So PC nums of zero is equals to equals to two.
Okay.
## [13:00]
Now we see a two.
What do we have to do?
Okay.
Let me, what do we have to do?
We have, we know that whenever we encounter a two, we have to put it to the extreme left.
So who is responsible?
Who is responsible for putting the twos to the extreme right?
My K is responsible for putting the twos to the extreme right.
So what I would do is what I would do is I would swap.
I would swap my nums of J nums of J right with my nums of A.
So in this case, in this case, I would swap nums of zero with my nums of whatever it is
## [13:30]
there is 0, 1, 2, 0, 1, 2, 3, 4, 5 with my nums of 5.
Right.
So let me swap it.
So your zero will come here and your two will come here.
Right.
Fair enough.
So what we did, we saw a two, right?
So we saw a two.
So again, nums of J was equals to equals to two.
So what we did, we swapped.
## [14:00]
Okay.
Let us remove this and let us write it here.
So we, we tried to formulate a case where we saw, where we saw the number two, right?
And J is basically going to be, uh, that.
So basically we have to check always with J, right?
We'll see that in action very soon.
We'll delete it.
Yeah.
So nums of J is equals to equals to two, right?
In that case, what we did was we swapped nums of J with nums of K. Why?
Because we have to put, we have to put two to the extreme, right?
And who is tracking that positions of two or K, right?
So that is why we swap the nums of J that is the current element with nums of K. So now,
as a result, what happened?
As a result, what happened?
The zero that the two that was here now came to here, right?
And zero came over here.
## [14:30]
Okay.
Now.
Now.
Once two is here, once two is here, right?
Can we say that this position is here, right?
Can we say that?
This position, right?
Now.
Now, once two is here, once two is here, right?
Can we say that this position is done?
Like this position is now sorted because two has come here.
So we don't need to worry about it.
And as a result, what we can do is we can do a, we can shift K to the left side.
And K is blue, right?
Yeah.
Sorry, no.
So we can do a, we can shift K to the left side.
And K is blue, right?
Yeah.
Sorry, no.
So we can do a, we can do a, we can shift K to the left side.
And K is blue, right?
## [15:00]
Yeah.
Sorry, no.
So we can do a, we can shift K to the left side.
And K is blue, right?
Yeah.
Sorry, no.
So we can do a, we can shift K to the left side.
Sorry, no.
Yeah.
So now K will point to here.
Right?
So what I'm trying to get at is next time when you encounter a two, that two should come here.
So ideally your K is tracking where your next two, the next time you're encountering two,
where should that two go?
Right?
And similarly, I is tracking the next time when you encounter a zero, where should you encounter,
uh, uh, sorry.
I, sorry.
## [15:30]
I got just a bit distracted with the chats.
Uh, yeah.
So what I'm trying to say is the next, uh, so K is tracking where should my next two that
I encountered via J go to.
In that, in this case, the K was pointing to the last element.
So therefore it went here.
And now I shifted K.
I did a K.
I would do a K minus minus now.
Simply because I know that this part is sorted.
And now whenever I encounter my next two, this should come over in the second last index.
Right?
So K is always pointing to the position where my two would, the next two would come.
Similarly, similarly, my eye is pointing to the position where my next zero would come.
We would now see that in action.
Okay.
## [16:00]
Cool.
So K is minus, minus.
So we have found a formula that whenever we see a two, we swap nums of J with nums of
K and we do a K minus minus.
Okay.
Now we check, again, we check the value of nums J and what is the current value of nums
J?
It is zero.
Right?
It is zero.
We find that nums of J equals zero.
Previously, we saw two.
We swapped it with K because K, it was K's responsibility to place you at the correct index.
Now that we have got a zero, now that we have got a zero, we have to give the responsibility
to I because it is I's responsibility to track the zeros and keep it at the correct index.
## [16:30]
Because again, just like K, I is in a position of tracking where should the next zero go.
So therefore, therefore, what I would do is very similar to nums of J equals two.
I would swap my nums of J again with nums of I.
Right?
In this case, since they are both are equal.
So there would be no change in the area.
But there would be some cases where there would be changes.
We will see that later.
Right?
But for now, understand this.
Try to think it in an intuitive way that whenever I see a two, I swap it with K.
## [17:00]
I swap J with A.
But whenever I see a zero, I swap J with I.
Right?
Okay.
Sorry about that.
Now, I know that zero has come over here.
It is fixated.
So now I can also say that this part is also sorted.
So now I can safely move I.
I can safely move I.
So now my I would be moved one position to the left.
And also it makes sense because now I is tracking just like K.
I is tracking that by next time I see find a zero, it is going to come at this position.
That is what I is tracking.
So I is tracking that if I encounter, if J encounters a zero, where it is going to come?
## [17:30]
K is tracking.
If J encounters a two, where it is going to come?
Right?
I would do a I plus plus.
Okay.
Fair enough.
Now, in this case, in this case, I can also increment the J. Okay.
In this case, I can also increment the J. Okay.
In this case, I can also increment the J. So J would now also point to here.
Someone might someone might ask this question.
In zero's case, we are incrementing the J. But in two's case, we didn't increment the J.
## [18:00]
Why?
See, try to understand this.
Let's say, let's again, I'm writing this array.
Let's say this was one instead of zero, initially, this was zero, right?
This array was zero.
But let's say instead of this, there was one zero zero.
Sorry, sorry, sorry.
Sorry, sorry, sorry.
Let's say initially this array would look like two zero zero.
Sorry, two zero two, right?
Two zero two.
And one.
Okay.
No, I am sorry.
Let me, I forgot what was the initial array.
## [18:30]
The initial array was two zero two one one zero.
Okay.
Now, instead of this, instead of this, let us say this array was two zero two one one one.
Right?
I was pointing to here, J was pointing to here, and he was pointing to here.
Right?
Now, let's say that in this case, when we saw two, we swapped it, we swapped it to two.
So basically, now what would happen is we would swap it with nums of J with the nums of K.
So what would have happened was one would have come to come over here, and two would have come over here.
## [19:00]
Straightforward.
And we would have done a K minus minus.
But what if we had done a J plus plus?
If we had done J plus plus, then what would have happened was J would no longer point here.
Right?
J would no longer point here and J would now point to here.
Okay.
So now, what happens is, it creates a sum.
So now.
Yeah.
Okay.
I don't think I should not explain you this.
This would get you confused.
Let's try to build the algorithm first and then I think.
Okay.
Let's not get there.
## [19:30]
Let's forget about this.
Let's focus on the algorithm first.
Okay.
Because if I give you too many examples right now, I would get confused.
So let's focus on the algorithm first.
Yeah.
Let's just focus on the algorithm first.
Yeah.
Let's just focus on the algorithm first.
Yeah.
Let's just focus on the algorithm first.
Yeah.
Let's just focus on the algorithm first.
Yeah.
Let's just focus on the algorithm first.
Yeah.
Let's just focus on the algorithm first and then we will see what happens.
Yeah.
Let's just focus on the algorithm first and then we will see what happens.
So let's just come to this algorithm.
Okay.
Yeah.
I can see so many chats.
What is the.
Yeah.
Anyway.
So.
Any issues, guys?
I see a few chats.
So we are like, we are doing three pointers, please.
Any doubt so far?
## [20:00]
What we are doing?
Okay.
issues guys i see a few chats so we are like we are doing three pointers please any doubt so far
what we are doing
now let's take a poll
## [20:30]
yeah 81 uh is here let's move on so now we are here again i would come back to the point why
i we are not increasing j in the nums j equals two case i don't want to overcomplicate things
like now for now understand he then you are when you and then your nums j is encountering a two
you start nums j with nums k because he is interested in the task of keeping the two at that
position at the correct position and since now we have got a two k is going to come one step one level
here m to the right to the left and you encounter a zero very intuitively you sort the swap nums of
## [21:00]
j with nums of i because i is entrusted with the task of keeping the zeros at the right place and
you and then you increment i because now i wants to track the next position where the zero comes next
zero comes but here we also increment j because it makes no sense to keep j at this position because
this place is already sorted this part is already sorted so there is no point in tracking the part
which is already sorted rather we should track the unsorted parts cool so now we again encounter the
j that means we so my j is currently here right so again i encounter a j uh sorry uh i again encounter
## [21:30]
a case when nums of j equals zero so again i would do the same formula i would swap nums of j and i in
this case again it is same right and we would increment both i and j and therefore what we can say is
that this part is also now sorted so this part is sorted and therefore we would increment both our i
and j so i was a red one
and j was a white one okay cool now what do we encounter we encounter a two okay now nums of j is
equal to two so now we know what to do we have to push two to the right we have to push two to the
## [22:00]
right we have to push that nums of j with nums of k so what we will do is our one
and two would be swapped okay so here we encounter a two so this would be one and this will be two and
your k would be minus minus there's so many colors okay now k points here and this part is also sorted
right okay now again you might come to this question that hey here i did an increment j it's you want to
## [22:30]
think in a very simple way you can think like this i didn't increment j simply because this part like
this part j is pointing to this position right this position so this position is not sorted yet right
and i have to still like check this position right so therefore i'm not implementing j so think of it
in a very simple terms right so whenever you encounter a two you're decrementing k but you're
not implementing j it's very it's because that this part is not sorted so j is not pointing to a
position which was sorted here when j was here and j was here it it it was pointing after the zeros
were swap it was pointing to a position which was already sorted so that's the reason i was
## [23:00]
incrementing j right but here this this two elements are this two parts is still not sorted and that's
why not implementing j now i've encountered nums of j equals to one right so whenever i encounter nums
of j equals to one that means since j is entrusted with the task of positioning one or keeping a trap
of ones i know that things are good i know things are good so what i would say is if i encounter
if i encounter nums of j is equals equals to one i do nothing but a j plus plus there is no swapping
required nothing required i know that it is it is fine it is it is completely fine because j keeps
## [23:30]
a trap of one and j is now pointing to one so things are fine just just make move j move forward
right so j points to here
right okay now
nums of j is again equals to one so again what will happen is j will move forward and the moment
and the moment j is greater than k i can say that my array is sorted which you can see on the screen
## [24:00]
right so to sum it up if you see the nums of j equals to two you swap nums of j with k because a
keeps a track of the two and you increment k by one if you and if you see nums of j equals equal to zero
you swap nums of j and nums of i simply because i keeps a track of zeros right but in this case you
can increment j since i and j are starting from the same place right so you can increment j because i
will tell you another reason why you can increment j see understand this thing very carefully when you
## [24:30]
are swapping and j with nums of j with nums of i so let's say let's say this is the array right and i
is somewhere here and j is somewhere here right now what does i point i points to the next position
or to the position current position where sorry sorry sorry this is this is k right let me let me
put the colors as well so i was red i was red i points here and let's say uh k was what k was why i
## [25:00]
k is pointing let's say here okay so let's say you're in such a position forget about j okay so
what i'm trying to get at is that if your eye is pointing to this position okay that means what is
i tracking i is tracking that if my j encounters a zero for me that zero would get inserted here
right if j encounter zero and this case tracking is if the j encounters a two that two will get inserted
here right but now what does that mean that means that everything to the left of i has already will
filled with zeros right and and what does this mean when k is pointing to here everything to the right
## [25:30]
of k has already been filled with twos that is why k that is why k moved to the left right i mean k
moved two positions simply because simply because this somewhere down the line this nums of j got the
two condition was met and therefore it was being swapped with two and therefore the k moved two
positions to the right so that means that all the to the right of k it is already filled with two
right and similarly for i it is already filled with zero to its left right by the same logic so
therefore we can safely say that whenever we have this condition we can say that this part
this part is already sorted any everything everything to the left of i is already sorted
## [26:00]
and similarly everything to the left of j is already everything to the right of k is already sorted what
is not sorted is this part is this part right and this is this is how the logic works and this j
is basically keeping a trap of this j is basically keeping a trap of the current unsorted element right
current unsorted right and the moment the moment j crosses k the moment j crosses k we are ending it
because we know to the right of k everything is sorted to the left of i everything is sorted to the right
## [26:30]
of k everything is sorted so the moment j crosses k we can say that we don't need to like check for
other elements anymore because they're already sorted right so this is basically the algorithm and again
just to sum it up j would be starting from here and it will be continuing till it reaches till it
crosses k right and the moment it crosses k it knows that this part this part when it has already
crossed k right it is already sorted so it doesn't need to check anymore and by this time it knows that okay
all the zeros have been filled here and all the tools have been filled here and whatever we are
left in between those has to be ones those has to be ones that is why we that is that is why i was
## [27:00]
saying don't care about j don't care about j or don't care about the middle part because if you're
able to put zeros at the designated position to the left and if you're able to put the two so that is
designated position to the right one will anyway invariably come right so any doubts so far
so this is the algorithm that would work so this will run inside a while loop where am i it will run
till j is less than equals to k right and uh initially your eyes goes to zero j equals zero and k equals to
n minus one any doubt let's take a quick poll and maybe we can take uh one more good example
## [27:30]
which you can give one example like that so i'm going to have
zero zero two one one this example i got from the internet
you know okay and just one thing i was the starting of the class i said i google something right
so basically it was nothing so you see this eye right so this eye is basically red right so i is
## [28:00]
basically your red pointer so this is like this right your j is white right and your key pointer
that is the left is blue so this is nothing this represents a the flag of netherlands formerly
known as dutch so dutch uh like uh we have written history right about that colonization and all
those things so that is now known as netherlands they are very they're playing in the t20 world cup
as well they're a famous football team so i must have heard about the country so this is the flag of
## [28:30]
netherlands right so that is why this algorithm is called dutch national flag algorithm no one is
going to ask you about this but i i like knowing these things like the backstory behind the algorithms
and the naming right so i thought so that is why i use a red pointer uh white for the j right and so
this basically denotes your uh zero this basically denotes your one and this basically denotes your
right so that is why it is called a national flag algorithm but anyway so let's take a look at this
this uh here zero zero two one one two where does your eye points okay now we are going to like
we are not going to like apply colors we are simply going to say i points here j points here and k points
## [29:00]
here fair enough okay now we see that i and j are both zeros right sorry j is zeros j is zero right
so we need to swap it with i right so as a result what happens is i and j both points to here if i if
you see the algorithm what we do is whenever we see a zero we increment i and j both i and j by one
okay so now we know that this part is solid this part is solid right because once i has moved one
## [29:30]
position to its left it is the all the positions to its sorry once i has moved one position to the
right we can simply say all the positions to the to its left is solid this part is now again we
encounter a zero so we do the similar thing so both we encounter we increment both i and j
so they both point to here and this part is also okay now we encounter j encounters a two j encounters
a two so what happens it tries to sort swap k with k right so sorry it tries to swap j with k
so in this case since both are two it is not going to matter much right so what happens is k
## [30:00]
now points to here and we can safely say that hey this part is also sorted no issues right now understand
this remember i told you that hey we don't when in case of zero we were implementing both i and j
but in case of case of two after swapping numbers of j and numbers of k we were decrementing k but we
were not doing j plus plus you are not doing this i was telling you this right why see the detrimental
effect that would have happened if you were if you would have incremented j
## [30:30]
see k is decremented by one that's fine because now two is here and two is sorted right everything
to the right of k sorted but if j instead of pointing here it would have been pointing to
here if you had incremented j by one and now what happened what is the catastrophe that happened
there is a two here there is a two here and j is not here anymore to process this two getting my point
because somewhere down the line this two also has to be pushed and start with k to the right but
this would never happen because now we have also incremented j we have incremented j to the right
and now this two is left here it's standalone it's done right and if you proceed with the
algorithm you will see that this two will be like this array won't be sorted in the right way because
## [31:00]
now you've missed this two basically you've missed this two basically j won't process this two because
j is j has moved forward so that is the reason that is the reason whenever you're swapping with k
never increase j never increment j by one because it might happen that k over there is pointing toward
to itself so two you're like basically just in this case just like very similar to this case right
so a two and two they are both are same so two is coming over here and as a result then might be two
that might be coming over here and two would be stuck in the middle so that is why never never
increment j whenever you're swapping with a two or whenever you're swapping with a nums of i nums of
## [31:30]
j and nums of k right in case of nums of i you can do that right it is not an issue in that in this
case when you increment when you encounter a nums of j equals zero in this case you can do that
why because i and j are moving together right i and j are moving together so in this case it's
possible in this case it's not going to be an issue right but k and j they are moving not moving
together right they're different they're moving in different directions and they're not starting
from the same place as well so therefore it would create an issue right so therefore we would keep it here
right now again i see here two numbers of j equals two so then this two is processed and now this two
and one is swap so this becomes one and this becomes two and now my k moves one step back
## [32:00]
k points here and this part is now sorted okay again my j doesn't know again my j doesn't move
because it might have happened that there was another instead of a one this could have been two
right so in this case this would have been filled with two so again i would have had to process that
two right anyway this is the one so now i see key okay hello uh j is one so things are fine so let
me increment j and now j points here now again i see how j is one so i increment j again and now j has
crossed j which means that my array is sorted and i don't need to do any further operations so let's
## [32:30]
quickly do the code it's very simple and then we would uh basically uh uh like uh uh understand that
if you have any further issues right cool uh while we do that uh let me stop the video for a while
because i need to charge my ipad so i will just take one minute to charge my ipad right i will be like
## [33:00]
Thank you.
## [33:30]
Yeah, sorry about that, so I hope you are able to see my screen.
So what we'll do is, we will take two variables.
One is our zero tracker, zero pointer, let's call it zero pointer, that will point to zero,
## [34:00]
the first index, the one pointer, that is j, that will point to zero as well, and the
two pointer, that will point to the last of the area.
So whenever my one pointer is greater than my two pointer, that is my k, right, I'm done.
I'm done with sorting, and I don't need to do anything.
So now, let me run a switch case, right, where my nums of two pointer, sorry, one pointer.
Okay, let me, let me count this as j, okay, that way it will be better.
## [34:30]
So my j, while my j is greater than two pointer, okay, I think, let's keep it to ij only, otherwise
you would get confused, because I made you understand with this one, so that would be better.
Okay, so ij and j, okay, so j is greater than k, while, sorry, while j is less than equals
to k, this will run, right.
So switch of nums of j, right, and let's say it is of case zero, okay.
So in case of case zero, what happens is, we swap nums of j with nums of i.
## [35:00]
So nums of j is temp, so j is nums of i, and nums of i is equals to temp, okay, and we do
a i plus plus and a j plus plus, and we break, okay.
Now, case one, okay, when nums of j is equals to one, in this case, we don't do nothing,
we just simply increment j.
Case two, that means my nums of j is equals to two.
In this case, we swap nums of j with nums of k, so this will be nums of k, and nums
## [35:30]
of k would be equals to temp, and we simply do a k minus minus, in this case, we don't
implement j, right, and this will be a break, this break is not required because either
of these two would fall into place.
So let's run this code, okay, this is rejected, cool, both the keys are accepted, let's submit
it, yeah, cool, so this beats 100% of users, cool, any doubts, you guys do understand what
switch case are, right, it's also there in C++.
## [36:00]
Yes, yes, we will get, not bad, but we, at the end of the day, try to build an algorithm
algorithm, which will work for all cases, so that's all about it.
Break statement works in switch case, right, so basically what happens is, whenever, if
## [36:30]
you're not putting this break, this will keep on executing the case one and case two as well,
so break is basically saying, okay, I'm done with this case, now move on to the next condition.
You can also do with a, without a switch case as well, you can also do like, with an if
else, that also works, but switch is better, switch is always better.
And you also learned about the switch case in case you didn't know, so let me share the
code.
## [37:00]
If you go to any YouTube tutorial, most of them would basically teach you in a way, where
they would just tell you their algorithm and they won't really explain you, like most of
the tutorials, I won't say all because I have not seen all, but most of you go to any tutorial,
they would just give you this, just throw the algorithm at you, right, and they would, you
would, then basically what you would do is you would mug up, right.
So, very few will actually explain you the intuition that, you know, how are we using
these two pointers or three pointers, why are we, why are we not implementing J in case
## [37:30]
of two, right, why are we implementing J here and here, right, so all these things are very
important.
So, I also like talked about a case, I showed you an example where if you increment J in
case of two, then how does it break, right, so all these things I tried to, I tried to
basically build intuition, so that you arrive at the solution, and it's fine, I mean, it's
not easy to come up with a solution by yourself, even I couldn't come up with the solution,
I became very close to the solution, but I missed this case, when I was solving the problem,
back during my days, I basically did this mistake of incrementing J here, right, but it's not
easy to come up with this sort of solutions on your own, so it's fine, but even understanding
## [38:00]
this, why this works, it's a task in itself, right, so it's fine, if you understood the
problem, you understood the solution, you did a pretty good job, you can give a pat on your
back already.
Cool, so let's move to the next question.
Prashant, I haven't seen how Stryver has explained it, I will actually go and check out the recording,
## [38:30]
I guess, because it's already, we have spent one hour for this problem, if I try to explain
it again, like I've already explained it, try running with two cases, 93% people say they're
clear with it, so if I again start explaining it, it would be like, not, not, the other people
can go, so maybe you can check out the recording, or you can reach out to me if you have any
issues.
Pallavi, in case you want to have some discussion, I always say that if there's any discussion
related to the topic or anything related to the class, reach out to me on Instagram, but
again, time and again, I tell people that whenever you're reaching out to me on Instagram, just
## [39:00]
let me know that you are from this cohort, so that I reply you, otherwise there are a lot
of pending messages, and it's not possible for me to reply to all of them, so yeah, and come
up with a question, I saw a couple of people just pinging hi, which doesn't make sense, so
don't just randomly ping me, if you have any generic questions, please come up to me, and
yeah, I would be more than happy to, I think few people came up to me, I had already replied
them, yeah, cool, yeah, I mean, I just given, I'm just waiting for the iPad, I can't hear,
yeah, I would give the Instagram handle, this is, yeah, so yes, I saw your message, but you had no
## [39:30]
specific questions, that's the reason I didn't reply, I saw your message, but that's what
I said, if you have specific questions, then only ping, otherwise it makes no sense, and
also, let's say you're stuck on a problem, though still few people did it, and I was happy
to respond to them, but in case you're stuck with a problem, try to, there are a lot of
solutions right now on the internet, right, don't just give your, throw your solution at
me and ask me to debug it, because it's very difficult for me, because I am also working
professional, and in the middle of a day, in the middle of work, suddenly I come across
a random, here's a question, and someone's throwing their code up to me and saying how to debug this,
## [40:00]
it becomes a bit challenging, right, so if you have any doubts, let me know, we'll
see, and we'll solve in the next class, okay, cool, so now let's move on to the next question,
meanwhile the iPad is charging, it should get charged within the next five minutes, so let's
move on to the next question, okay, cool, so in one of the classes, we solve this problem
two-sum, which where the input array was not sorted, just a second, hello, am I on it, yeah,
## [40:30]
yeah, I think there was an issue, yeah, so in one of the classes, we saw when we were solving
two-sum problems, when we were solving two-pointed problems, we saw that we came across a problem
where the input array was not sorted, and do you, how many of you remember how did we solve
that problem, yeah, right, we use hash map to solve that problem, we said that during that
time, that it is not possible to, like, hash map would be a better solution for this, the
simple reason is that the input array is not sorted, right, but let's say the input array
## [41:00]
is sorted, we can still solve it using hash map, that's fine, right, but now when we are using
a hash map, we take an extra space, right, we take an extra space of o-n to solve that
problem, when the input array is sorted, do we need an extra space, that's something that
we're going to see here, right, so here the problem says that given a one-index array of
integers, which is a very, which is weird, I don't know why they have considered one-indexing,
normally people consider zero-indexing, but they're saying that, hey, given an one-index array
of integer numbers, right, that is already sorted in non-decreasing order, find the numbers
such that they add up to specific target numbers, so basically it's saying just find two numbers
on the array that sum up to a specific target, that is this, like, we already discussed this
## [41:30]
problem, the only difference is, this is sorted, right, so since this is sorted, can we do this
problem without using a hash map or without taking any extra space, let me, let me, I have
a good example for this, so let me, I have kept this example with me, because these code examples
are very bad these days, yeah, so this is the example, one, three, I've taken it from online,
one, three, four, five, seven, ten, and eleven, right, and let's say the target is nine,
the target is nine, okay, so it is asking that return the indices of two numbers, right,
## [42:00]
basically return the indices of the two numbers, with sum up to two, right, so in this case,
you see two and seven sum up to two, so you return the index of two as one, and the index
of seven as two, and we are considering one based indexing over here, so that is why two's
index is one, so that the first index is one, second index is two, and so on, so that is
a bit weird, but anyway, so here two and seven sum up to nine, so therefore you return one
and two, here two, your target is six, so two and four sum up to six, that is why you return
one and three, that is two is the index of one, and four is the index of four is three,
similarly minus one and zero, sum up to minus one, so you return one and two, right,
## [42:30]
so let us now take this example here, so here, so how do you, how do you solve this problem?
How do you start solving this problem?
So let us start with the very simple approach, so basically we are saying A plus B is equals
to target, right, and this target is known, now what we are trying to do is, we are trying
to say, okay, let's fix it on A, let's try to pick A first, and based on that, we will
try to find our correct B, so what we will do is, we will have a pointer, I, right, or we
will have, yeah, so basically we will, let's say we will have a pointer that starts from
here, right, so let's say this is A, right, and now we are saying, I will write the code
## [43:00]
so that it makes things a bit easy, so let's say, for int, let's take the numbers.lens first
and store it in N, so for int, I equals to zero, I less than N, and I plus plus, okay, now
what does this mean is, this first number, this first number is going to be my A, so now
I fix it at A, that hey, I pick A, so initially this is going to be a first number, and then
what I am going to do is, I am going to run another loop, for int j equals zero, j less
## [43:30]
than N, and j plus plus, okay, okay, not sorry, not j equals zero, j is going to be I plus
one, right, and now I am trying to pick a B, that is numbers J, so if my A plus B is equal
to target, then I know that I can return new int i plus one, j plus one, that means I found
the index, very simple solution, and this is an O of n plus solution, right, here I know
that I have to return something, otherwise Java compiler will complain, because I told
you in the very, you know, in one of the previous classes, that Java compiler always needs an
unconditional return statement, so that is why you are returning an empty array here, but
## [44:00]
here it is being said, that the tests are generated such, such a way that this is exactly one
solution, okay, cool, so I think this is pretty straightforward, right, so what are we doing
is, we are checking every combination of each numbers, so what we are doing is, we are
saying, okay, let's pick A as one, and try to check all the combinations of B, that sums up
to the given target, so what are we saying is, okay, let's say A is equals to one, okay,
so what are we trying to say is, let's say A is equals to one initially, right, so A is
## [44:30]
equals to one, so now we will start B, one by one, from here, right, so we will try for
B, and we will check, is one plus three equals to four, no, then we will try for four, is
one plus four equals to, one plus four is five, no, not equals to target, then we will try
for five, so it is also one plus five, six, no, one plus seven is eight, no, one plus
ten, it is eleven, right, it is obviously not, it is obviously not equals to the target,
and then one plus eleven is twelve, it is not equals to target, so we move forward, and
now we make A equals to two, remember, this A is basically numbers of I, that is pointed
by I, now A is equals to two, so we try for four, five, seven, and we get, whenever
## [45:00]
we find seven, and then we find two, this equals to nine, so we return the
this is pretty straightforward, right, and this is a time complexity of O n squared, but
let us see, can we optimize the solution a bit, understand this thing, that when A was
one, and I checked that, okay, I started from here, so A was fixated at one, and now I was
trying to check all the other combinations of B, so B initially was three, and one plus
three is four, so four is less than nine, I was good, now I got four, so one plus four
is five, it is less than nine, it is still not equal to target, so we move forward, one plus
five, six, less than target, we will move forward, one plus seven, eight, less than
target, we will move forward, now we find one plus ten, that is eleven, right, one, this
## [45:30]
one, so A equals to one, right, and B is now ten, you have exhausted all
of the solutions, so B is now ten, so one plus ten is eleven, it is greater than target,
so now I know that this array is already sorted, and now my A plus current A plus current B
is already greater than target, my current A plus current B is already greater than target,
and since this array is sorted, and my B is increasing, like, obviously B is increasing,
right, you can get that, when I'm incrementing this J, my B is increasing, so now when I know
that one, I have a number, this B, like A plus B, this combination is greater than target,
it makes no sense to check for the rest of the numbers, let's say if there was 13, 14,
## [46:00]
right, and now my A is fixated to one, and now here, I find that I got a B, where A plus
B is greater than target, it makes no sense to check for 11, 12, 13, 14, because this
anyway would be greater than target itself, right, because A plus B is greater than target
for ten, and this B is increasing, so it would keep on increasing, and it would never be equal
to target, so therefore, once I find K, if A plus B, if A plus B is greater than target,
right, it makes no sense, we can simply break out of this loop, that means for this particular
## [46:30]
day, there is no solution that exists, so therefore, we need to move to the next day, that is three,
right, I think, I think this makes sense, right, this makes sense, let's take a quick
call, cool, 91% says yes, I think we are good, cool, we will move forward, so now, we optimize
the solution a bit, by having this break, like this case, but still in the worst case, this
will still come out to be O of N squared, what if this target is very big, right, and
## [47:00]
let's say this number, and this number never, is not greater than 100, so in that case, it
is, it's not going to break, so even in the worst case, this, this is still going to be
O of N squared, right, because of two loops, but still, we did some optimization, right, so
now, using this optimization that we just figured out, that hey, whenever my A plus B is greater
than target, it makes no sense to move B forward, right, then, can we come up with an approach,
can we come up with an approach basis on those lines, right, so the approach is very simple,
so the approach is that, let's have two pointers, okay, let's have two pointers, and make your
## [47:30]
pointer point to your I here, let's have two pointers, one pointer would point to the start,
that is the minimum element, and the other pointer will point to the end, again, remember
this array is sorted, if this array was not sorted, we couldn't have come up with the
solution, right, we had to go with forward with a hash map solution that we solved previously,
right, but since this array is sorted, we are leveraging on that, right, okay, so now,
our current complexity is O of n square, we are trying to optimize it, right, okay, so
now, let's say that J is pointing at the last, and I is pointing at the start, right, so one
## [48:00]
element that is pointing to the left is pointing to the current smallest element, and the J element,
the extreme right element, is pointing to the maximum element in this array, right, now we
check, now we check, so A is equal to num psi, and B is equal to num sub j, now we check
that if A plus B, A plus B, there can be three things, one is, it is equal to equals to
target, then we can simulate an I plus 1, J plus 1, we have found a solution,
right, no questions asked, there can be another thing, A plus B is greater than target, right,
and another thing can be A plus B is less than target, only these two options are possible,
## [48:30]
right, now, if A plus B is greater than target, what does this mean, this means that we have
to reduce B, in other words, in other words, we have to reduce J, right, we have to reduce
J, so therefore, because right now, right now, 1 plus 14 is 15, so it is greater than 9,
so therefore, it makes, because, see, I mean, it is, it is already greater than the target,
so we have to somehow reduce the pairs, right, because currently the pairs that we have chosen,
we have chosen the minimum pair possible and the maximum pair possible, right, maximum number
possible, and we try to create a pair, and now we see that sum of them is greater than the
## [49:00]
target, so we now have to reduce the maximum number by something, right, into the next maximum
number, so that the sum gets reduced, because, because it's very straightforward, right,
the current sum of the pairs is greater than the target, so we have to reduce the sum of
up here, so therefore, we would decrease J by 1, right, so we do a J minus minus, right,
so now, in this case, we see that J is now pointing 13, so 1 plus 13 is 14, so 14 is still
greater than the target, so therefore, we will reduce it to J, so 1 plus 12 is greater than
9, 1 plus 12 is 13, it is also greater than the target, so J is now at pointing here, now,
1 plus 11 is still greater than the target, so J is pointing here, so now, 1 plus 10, it
## [49:30]
is still greater than the target, so J now is pointing here at 7, now, J is pointing
to 7, and I is pointing to the first index, that is 1, so now, 1 plus 7, it is lesser
than the target, so now, when we see it's lesser than the target, the pair sum that we
got is lesser than the target, what, so now, what does that mean, we have to increase the
pair sum of it, right, that means, all these Js, all these Js to the right has been exhausted,
right, all these Js to the right has been exhausted, why, we saw, if we selected any of
these Js or any of these Bs, it was, it was increasing our target, right, it was increasing
## [50:00]
our target, so therefore, we cannot do anything with the J, and we have to somehow increase
the sum of these pairs, right, so currently, my I is pointing here, and my J is pointing
here, I see that the sum of these pairs is less than the target, so we somehow have to
increase the current sum of the pair, because my A plus B is lesser than the target, so what
I would do is, my only option is to increase A, so therefore, I would do an I plus plus,
and therefore, now, my I will point to, okay, this was, there was a case that should have
been a 2 here, which I missed here, so now, my I would point here, so my I is pointing
here, and my J is pointing to 7, so 2 plus 7 is 9, and we have found a solution,
## [50:30]
so we return an answer, so now, what does this mean is, whenever you find
so let's say you have an array like this, 1, 7, 10, 15, like this, right, something like
this, let's say, let's random array, which is sorted, and let's your I is somewhere pointing
to the I here, and your J is somewhere pointing, let's take more numbers, okay, let's take more
numbers, and let's say your I somewhere is pointing to here, and J somewhere is pointing
to here, whether you have found a solution or not that's different, but let's say you're
in this state, this means that all the numbers to the left of I cannot, cannot contribute,
## [51:00]
or cannot, are not the good candidates to be your A, right, and all the candidates and
all the numbers that J is pointing here, all the numbers to the right of J are not candidates
to be B, where A is the, A is the smaller number, and B is the greater number, and A and B together
forms a pair which you want to return, or with, or in other words, A and B are the pair whose
sum is equals to the given target, right, so therefore, whenever you see that your A plus
## [51:30]
B that means this plus this is greater than the target, you know that you have to reduce
J, you have to reduce J, because you have to decrease the, you have to decrease the sum
because it is already greater than the target, and you see A plus B is less than target, you
have to increase this A, right, because it is already lesser than the target, you have
to increase the minimum values, right, you cannot increase J because you've already seen
this cannot be a part of answer, right, similarly when A plus B is lesser than, is greater
than the target, you don't want to increase I, decrease I, because you already
know these cannot be a part of the answer, your answer lies here in this thing, because
this is already out of the range, this is already out, and this is also already out,
right, so whenever, again, so your answer lies here, sum lies here, and then you see that
## [52:00]
your A, nums of I and nums of J plus nums of J is greater than the target, if it is greater
than the target, then you, then you, then you know that you have to decrease your value,
decrease your A plus B, so you decrease B, so you decrease J to here, and if you see
no, this is less than the target, then you have to know that you have to increase
the sum of the pair, so therefore, you would increase I. Is this clear, or is there
any doubt? It's a very straightforward problem, but this is such an important
problem, this is such an important problem, that you would solve two more problems on
the similar lines, that you would use this same logic, and all of these three problems
are actually important for interviews, and this, this would actually sum up as a good follow-up
question as well, so meanwhile, I will code this out, so into I equals 0, and J equals to
## [52:30]
N minus 1, while I is less than or equals to J, or less than J, okay, so my A will be
equal to nums of I, B equals to nums of J, if A plus B is equals to target, we have found
our answer, so we return new end, the index, right, so I plus 1 and J plus 1, if it is not
## [53:00]
the case, if A plus B is now greater than target, we know what to do, we need to reduce J, we need
to reduce the bigger number, else, if A plus B is less than target, we know that we have to
increase the sum of this pair, therefore, we would increase I, that's it, that's it, let's run this,
this, and okay, one more thing, one more thing, this time complexity, therefore, becomes O of N,
right, it is linear now, it is now for two loops, every element is just processed once, therefore,
the time complexity is linear, and the space complexity is constant, if you use the hash map,
## [53:30]
the time complexity would have been linear, but the space complexity would have been O of N,
right, here the space complexity is constant, if this input array is not sorted, then we wouldn't,
we wouldn't have been able to apply this logic, because since the order of these elements were
random, so we, this, this logic would have been, we would not have put an end in this space,
right, so in that case, you have to use a hash map, a different logic altogether, but since
this is sorted, so therefore, we can apply this two-pointed logic, remember this, if the input array
is sorted, then only you can use this two-pointed, two-pointed approach, if this input array is not sorted,
then you have to go for an hash map approach, right, so let's try to run this, and this is accepted,
## [54:00]
let's try to print, submit this, and this is accepted, cool, any doubts?
Let's try to see if you guys have any doubts?
Yeah, we have one more question that we'll solve, I wanted to solve another question,
but the first one took time, maybe I will get that one more.
## [54:30]
Return statement is this one, now?
Returning the, creating an array and returning the, that is, creating a new integer, array,
and returning the indices, that's it, simple.
Cool, I think, let's not spend a lot of time with this question, let's move to the next question,
because things are pretty similar, but remember, this question is the base for the next two questions,
so understanding this logic is extremely important, okay, now let us share this tab,
okay, so this question is, three-some problem, very, very important,
asking a lot of companies, Q1C is still getting asked, like, so many companies are asking this,
## [55:00]
so given integer array nums, right, return all the triplets, right, so basically now it is saying,
that here, what we are doing is, you are saying, give us the pair, that sums up, like, give us two numbers,
whose sum of the, sum of the pairs is equals to target, here it is saying, give us three, the number,
like, give us three numbers from the array, which are not similar, that sums up to this target,
so this is basically what the question says, and also here the question says,
the solution set must not contain duplicate triplets, right, so, I mean, so, what I mean by this is,
## [55:30]
okay, and also one more thing, this, this integer array is not sorted, right,
in the previous question it was sorted, but here it is not sorted, okay,
so, let's say, this is, like, minus one, zero, let's pick up this, this one, right,
so, let's pick up this array, right, and let's say, you have to find these three pairs from this,
from this array, that sums up to the given target, right, in this case, the target is zero, okay,
in this case, the target is zero, because it is saying that num side num state plus num state
should be equals to zero, so, they have fixed array to target, right, there is no specific time,
okay, so, now, what is happening is, they are saying, okay, you have to find three pairs,
## [56:00]
a plus b plus c, which sums up to zero, so, now, it's very simple, in a way key,
what you would do is, you would have three four loops, right, one for a, one for b, one for c,
and you would try to check out all the combinations as you were doing for the last two pointers,
right, and that will give you a time complexity of o of n cube, which is the brute force approach,
right, instead, and there is another, another problem to that, that is so fine, but what if,
let's say, you are running the first loop, where you are picking your a as minus one here,
right, you are picking your a as minus one, let's, let's pick up another thing, minus one,
minus one, and let's pick, let's take this array as this, you can minus one,
minus one, one, and zero, yeah, so, here, let's say, we start with a, here,
## [56:30]
and here, and it is saying that, return all the triplets, return all the triplets,
in the previous problem, it was saying that, return only one, any one solution,
but here, it is saying, return, you have to return all the unique triplets that can happen,
now, the problem with the approach that I just mentioned, with the brute force approach is,
let's say, you start from this loop, you start from this number, right, so, what you will do,
you will just do like this, something like this, i is zero, i less than n, i plus plus,
j equals to i plus one, no, like this, i n minus two, something like this,
right, then i plus one, and j is less than n minus one, and j plus plus, and then another loop,
## [57:00]
k is equals to, sorry, yeah, j plus one, and, you know, j less than n minus n, and j plus plus,
and, sorry, k plus plus, right, so, where your, where your a will be nums of i, your b would be nums of j,
and your c would be nums of k, and then you would be saying, okay, a plus b plus c,
is equal to 0, then, you know, put this as a triplet, so, like, add this to the list,
add this a, b, c, to result, something like that, right, something like that we'll be doing,
so, now, the problem with this is, let's say, you start, you pick this as a, right, you pick this as b,
and you pick this as c, so, now, in your list, you have minus one, zero, and one to your answer,
## [57:30]
because they sum up to zero, right, so, you have found one answer, now, let's say, you come over
here, you, then, your i comes over here, then, your i comes over here, now, your i comes over here,
let's say, okay, and now, i is minus one, so, your a is minus one, right, then, you get the b over
here, so, b is one, right, and your c is zero, so, you see that, okay, again, you hit this condition,
that your a plus b plus c is equal to zero, so, now, ideally, what happens is,
you get minus one, one, and zero, okay, let's, let's try to do like this, okay,
so, let's say, you get this, so, now, so, in this area, you got this minus one, zero, and one,
## [58:00]
right, so, this is one triplet, already you have found, okay, now, let's say, your i comes over
here, right, and your i, now, basically, your a is minus one, now, your b comes over here,
right, your b starts from here, your j starts from here, and it comes to the zero, right,
and then, you get this k, that is one, now, you again come to this condition and see here,
a plus b plus c equals to zero, so, you also add this to your answer, right,
because this also adds to your zero, but the problem is, that these are duplicate triplets,
because they've already found a minus one, zero, and one, this array might content duplicates,
and as a result, what might happen is, you end up, if you follow this approach,
if you follow this approach blindly like this, as you are doing in the other problems,
you would end up with duplicate triplets, and that's what they're saying,
## [58:30]
the notice of the solution set must not content duplicate triplets, right,
so, how do you approach this problem, right, even the brute force approach,
if you do it like this, it will give you a wrong answer, right, so, that's one trick part,
and the second trick part is, the time complexity of this is,
O of n cube, which is also not good, even if you somehow manage to deal with it,
right, this would not be a good solution,
so, one way of dealing with this is, to avoid the duplicates is, sorting the array,
so, if you sort the array, you will have something like minus one,
minus one, and you can sort the array, that's fine, because, anyway,
it is an O of n cube solution that is coming in the brute force,
so, sorting would just take O of n log in time, so, that is still less than O of n cube,
## [59:00]
so, sorting is fine, right, so, if you sort this array, this will give you minus 40,
minus four, minus one, minus one,
then zero, zero,
one, two, I guess, right,
minus four, minus one, minus one,
then zero, zero,
one is, how many times, one, one, two, yeah,
so, now, what you can do is,
now, this becomes slightly easier,
where, what you can do is,
you would, once you have, like, found a, found an element,
that is A, right, so, for example, you check for minus four,
you fix A as minus four, right,
now, you fix A as minus one,
## [59:30]
then, when you, again, encounter A as minus one,
you neglect this, because, you have, you see that the previous element was also minus one,
so, I don't want to start my solution
with minus one again, because, with minus one,
I've already found all the triplets,
see, okay, let me, let me explain it a better way,
see, you come, when you come to minus four, right,
which is basically your A,
so, what are you saying,
that when you come to this loop,
you're trying to fix it A to some value, right,
let's say minus four, to start off with,
and then, for this A, that is minus four,
you're trying to find all the combinations,
all the pairs, that is B, C,
for this minus four, you're trying to find all the B, C's,
such that A plus B plus C is equal to zero, right,
## [60:00]
now, you come to minus one,
and you fix it in this A,
where your A is now pointing here,
that is, A you're pointing to minus one,
and now, for this index,
we've already found,
we've already found all the pairs of B,
such that A plus B plus C is equal to zero,
and you've already added to the answer,
now, when you again encounter minus one,
does it make sense to do,
again, find a,
like, again, find these pairs of B, C,
because this will, this,
like, whatever answer you would get from here,
you would get the same answer from here,
because you've already seen that,
if my A is minus one,
what are the possible pairs of B, C,
that I can find, right,
so, it makes no sense at all,
to calculate for the same values of A,
again and again, right,
## [60:30]
so, and since you have it sorted,
so, what can ideally happen is,
you can just simply check if,
while, if my num psi is equals to,
equals to num psi minus one,
then I can simply do I plus plus,
like, I can simply skip this,
because I've already checked this value,
right, or something,
something along these lines,
right,
so, what I'm trying to get at is,
if you sort this at A,
right,
and then,
if you just check that,
whether you have seen this A before,
if you've seen this A before,
that means you've already calculated the triplets,
that sums up to the given target,
then you can simply skip this,
and you can move to the zero,
right,
then you,
like,
make,
then you make zero as A,
and you calculate all the BCs,
## [61:00]
with A is equals to zero,
right,
and you add it to an answer,
then again,
you find a zero,
and you neglect it,
because you've already seen a zero,
similarly,
for one,
you do that,
you fix it A to one,
and you calculate all the BCs that calculated,
sum of two that given target zero,
and then you pick two,
like this,
you do,
right,
so this is okay,
this is fine,
right,
but still your time complexity is O of N log N,
plus O of N cube,
because at the end of the day,
in order to find the answer,
you are,
like,
you figure out a way,
you figure out a way to give the correct answer,
## [61:30]
by sorting it,
right,
this O of N log N ensure that you do not end up having duplicate sets,
or duplicate answers,
or duplicate triplets,
but at the end of the day,
the time complexity is still O of N cube,
and now,
we have to better this solution,
please remember,
that we have to sort this,
otherwise,
it would give us wrong answers,
simply because the solution set must not contain duplicate triplets,
right,
so now,
we know that we have to sort this array,
right,
that's true for sure,
and since we have to sort this array,
now we have a sorted array,
right,
so now our question has turned into a question,
where,
given a sorted array,
give me the triplets,
where A plus B equals C is equal to zero,
## [62:00]
right,
so now,
current root for solution is O of N cube,
can be optimized,
and when I see optimization,
we can bring it down from O of N cube to O of N square,
right,
so the idea behind this is,
here,
what we are trying to do is,
we are trying to pick a A,
right,
we are trying to pick a A,
let's say we try to pick minus four as the A,
then we try to pick minus one as the A,
minus one as A,
zero as A,
zero as A and so on,
right,
I mean,
we are avoiding the duplicates,
that's different,
we will see that later,
but for now,
what we are trying to say is,
we are trying to find,
we are trying to pick a A,
## [62:30]
and for that corresponding A,
we are trying to find all the BCs,
such that,
A plus B plus C is equal to zero,
right,
now,
A plus B plus C is equal to zero,
okay,
we are fixated this A,
right,
so now,
we know that B plus C should be equal to minus A,
I am just using this equation,
A plus B plus C is equal to zero,
and I know that B plus C,
from this equation,
I can write B plus C is equal to minus A,
okay,
now,
## [63:00]
I know A,
because A is being fixated,
right,
so what I am trying to get at is,
when you are fixated at A,
when you are fixated at A,
let's say minus four,
right,
can we say,
now,
can we say,
that from within this array,
within this array,
find me a B C,
find me a B C,
that sums up to minus A,
again,
when I fixated at A,
right,
I am now asking a question,
for this A,
find me a pair,
that is B C,
find me a pair,
for a given A,
for a given A,
find me a pair,
B C,
that sums up to minus A,
## [63:30]
right,
similarly for here,
when I come here,
when I fixated this A to here,
I say,
within this array,
within the rest of the array,
give me a pair,
B C,
that sums up to minus A,
and what is this problem,
B C,
that sums up to minus A,
can we write this problem like this,
in a sorted array,
since this part is also sorted,
because we are sorted array,
right,
so we are sorted the array,
so this problem,
is ideally turns up into,
in a sorted array,
find me,
two pairs,
find me a pair,
B C,
that sums up to a given target,
where,
## [64:00]
the given target,
is equal to minus A in this case,
according to that equation,
right,
and what is this problem,
this is exactly the problem,
that we just solved in two sum two,
just previous to this problem,
and what is the time complexity,
for this problem,
it is O N,
right,
so therefore,
for every A,
for every A,
for every A here,
for the rest of the array,
if we call this two sum function,
right,
we get,
all the pairs,
we get all the pairs,
for that particular A,
similarly,
we now move to this A,
right,
and then we call,
the two sum function,
for the rest of this array,
right,
we try to find B and C,
such that it is equal to minus A,
## [64:30]
right,
okay,
similarly,
when,
so we will skip this,
then we will come here,
and then for the rest of the array,
we will say,
okay,
give me all the pairs,
that,
that,
sum up to minus A,
so basically,
we will again call the two sum function,
so basically,
what I am trying to say is,
for the two sum function,
right,
that we just wrote,
and this,
here we will pass,
I plus 1,
we will pass the array,
right,
that is nums,
I plus 1,
I mean,
I plus 1,
because the array will start from there,
right,
and our target would be minus A,
right,
this is the target,
anything else we need to pass,
no,
okay,
## [65:00]
so it will return me,
all the pairs of BC,
right,
I mean,
all the pairs,
all the list,
with this A being fixated,
and all the pairs of BC,
right,
and what is the time complexity of this,
the time complexity of this is O of N,
and there is a O of N loop running here,
so the time complexity reduces to O of N into O of N,
that is O of N square,
and there is a sorting involved,
so that is O of N log N,
so my overall time complexity is now reduced to O of N square,
simply by leveraging this two sum approach,
initially it was O of N cube,
plus O of N log N,
now we have reduced it to O of N square,
plus O of N log N,
where we are simply using this two sum function,
## [65:30]
and we know that array is sorted,
so,
fair enough,
we have got the solution down from O N cube to O N square,
right,
is there any doubt?
yeah,
exactly,
it is now a two sum problem,
we have reduced this to a two sum problem,
## [66:00]
everyone got it?
sorry,
I didn't have my iPad,
so it was a bit messy to explain it,
but yeah,
no,
we can't do further optimization,
I think,
why the equation is a bit confusing,
see,
A plus B plus C is equal to zero,
we are trying to,
so what,
according to this,
if A plus B plus C is equal to zero,
what is going to be B plus C?
B plus C is going to be minus A,
right,
and we know minus A,
right,
and we,
because we are fixating A,
we are already saying,
okay,
for this A,
find me the B and C,
so,
so we know A,
right,
so that's what we are passing over here,
## [66:30]
anyway,
now let me code it out,
things will start getting more clear,
so first thing we will do is,
we will sort this array,
first thing,
let me copy the function,
let me copy this,
let me write the code for twosome first,
so,
what this twosome will do is,
let me write a twosome function first,
public,
let's say,
it returns a list of integer,
twosome,
where you will give the pass the nums,
you will pass the,
starting index,
right,
so int,
and you will pass the target,
you don't need to pass the target,
## [67:00]
okay,
chalo,
target pass equal later,
you will get confused,
but you can get away with,
without passing that as well,
but,
let's not confuse you,
okay,
okay,
so now,
what does this two problems,
two some problems is,
that,
your int,
i is equals to,
int,
and your j is equals to,
nums dot n minus one,
okay,
while,
i is less than j,
int,
a is equals to,
oh,
nums of i,
int v is equals to,
nums of j,
okay,
and,
if a plus b,
## [67:30]
is equals to,
the target,
we have got an answer,
right,
but before that,
we have to initialize the list,
so list of integer,
answer,
or answer,
yeah,
is equals to nums of i,
list,
and this list,
this answer list,
contains,
all the pairs,
for a particular a,
right,
and this list of lists,
will contain the final result,
right,
but this list,
this list,
answer,
will contain all the pairs,
for a particular a,
that you are choosing,
for example,
if you are choosing minus one,
for this minus one,
## [68:00]
whatever pairs can be found,
that would be stored in this answer,
right,
so,
new array list,
so if this is the case,
what we will do is,
we will add,
answer dot add,
okay,
wait a second,
so,
you have to return a list of list,
right,
okay,
let's do one thing,
let me pass this list,
let me pass this list,
let me create the list here,
let me first sort this array,
a is.sort nums,
and let me create this list here,
list of list of integer result,
answer,
and list,
## [68:30]
yeah,
okay,
and let me pass it here,
let me get this list here,
it will be a vector in case of c plus plus,
list of integer,
no,
so now what we will do is,
we would first,
clear a list,
list of integer,
so we don't need this,
here,
so we will have this here,
okay,
so let's say,
LST,
## [69:00]
okay,
and this list contains all the pairs,
not all the pairs,
one pair,
right,
so first obviously,
would be your a,
right,
so what would be your a,
let me also add,
so a would be minus of target,
right,
because our target was minus a,
right,
so what is going to be my first element,
my first element is going to be minus of target,
because minus or minus a,
it will give me a,
right,
so I pass minus,
I will pass minus a as target,
so therefore,
in order to get the actual a,
minus or minus a,
right,
so that is why it is minus of target,
right,
LST dot add,
okay,
sorry,
let me make it as B,
and let me make it as C,
## [69:30]
that would make it more clear to you,
okay,
this is B,
this is C,
okay,
so B,
C,
that's what we are trying to find,
so if it is equal to the target,
we do this,
we add LST dot add minus target,
LST dot add B and C,
so these three triplets are added,
and we add it to our result list,
okay,
result dot add,
so one answer,
one pair we have found,
result dot add LST,
okay,
okay,
else if,
B plus C,
is less than target,
you know what to do,
we say,
## [70:00]
we say T,
okay,
decrease J,
right,
increase I,
or else,
B plus C is greater than target,
decrease J,
okay,
one more thing we have to do,
here,
since this can contain duplicates,
once we have found the target,
what we will do is,
we have to increase I plus plus,
and we have to also do a J minus minus,
right,
because we have found the target,
right,
so we have found this one pair,
previously,
we were just returning one answer,
but here they can be multiple answers,
so once we have found a pair,
right,
once we have found a pair,
let's say this and this,
consider this problem is two sum problem,
so let's say we have found this,
and this,
right,
so then we have to increase I,
and then we have to increase J,
## [70:30]
right,
because we need a different pair,
so now what this can happen,
since it can contain duplicates,
it might happen that,
while nums of I,
is equals to,
nums of I minus one,
we will simply keep on,
doing I plus plus,
just to avoid the duplicate,
similarly,
while nums of J,
is equals to,
equals to,
nums of J plus one,
we will keep on doing J minus minus,
in this way,
we are ensuring that we are,
not processing the duplicate elements,
right,
so while nums of I,
equals to nums of minus one,
I plus plus,
while nums of J,
equals to nums of J plus one,
yeah,
so this is basically,
this part is basically avoiding,
this while loop is basically,
for avoiding the duplicates,
right,
and at the end,
## [71:00]
once this is done,
we are returning the,
we are not,
we don't need to return anything,
right,
because we are passing the list,
so that would be,
that is done,
okay,
so now here,
what we have sorted this area,
so what we will do is,
we will run a loop,
for int I equals zero,
I less than nums of Length,
let's take it in N,
right,
and now let's take A,
so A is equals to nums of I,
okay,
we don't need to run this loop,
till the end,
I think nums of Length minus two,
running till two is,
nums of Length minus two,
is more than enough,
right,
yeah,
because we need three pairs,
okay,
so A is like,
## [71:30]
equals to nums I,
and now what we will do is,
we will say T,
okay,
now,
we will call this function to sum,
because we are now fixated on A,
right,
but before that,
we will do one thing,
we have to check if this A is not a duplicate,
so before that,
for that,
we will say T,
if I is greater than zero,
I is equals to zero,
then it's fine,
because this is the first element,
or,
nums of I,
right,
nums of I,
parent nums of I,
is not equals to,
nums of I minus one,
because if it is equal,
that means we have processed this element before,
so we can simply skip this,
we don't need to do anything,
right,
very simple,
just to avoid the duplicate element,
so if I is equal to zero,
## [72:00]
then it's fine,
else if I is greater than zero,
it might happen,
that there is a duplicate element,
that we have already seen before,
and if that's the case,
if it is equal,
then we would not do anything,
right,
now if it is not equal,
that means this is an A,
we have not processed before,
so therefore what we will do is,
we will call the two sum,
what are the parameters that we will pass,
we will pass the nums array,
right,
we will pass the index,
that is I plus one,
that is the rest of the array,
right,
and then we will have the target,
our target will be minus A,
right,
see you are passing the target as minus A,
and that is why to get the A,
you are doing minus of target,
that means minus or minus of A,
right,
target is minus A,
minus or minus of A would give me the A,
and what else,
we need to pass the result that we answer,
right,
that we just created,
so this is the answer,
let me also make this answer,
so that would make things easier,
## [72:30]
answer not at least,
right,
this is my final answer,
right,
so you just call this two sum,
and yes,
you are done,
so we get an A,
and we try to get this,
right,
and we continue,
this is the A loop,
and this is the two sum loop,
right,
and this two sum will find me the BC,
okay,
cool,
and at the end,
we return the answer,
cool,
we done this,
what is the issue,
## [73:00]
did we miss any comma,
list of list of,
okay,
cool,
okay,
so,
with an I++,
right,
so this shouldn't have been issue,
okay,
let me check,
what's the issue here,
I didn't check for an I greater than zero,
but,
## [73:30]
because I'm anyway doing an I++,
right,
so,
this shouldn't be an issue,
but then why it is trying to,
oh,
okay,
no,
this is fine,
right,
nums of I is greater than I++,
minus one,
I'm going to I++,
huh,
okay,
so,
I is end,
I is J,
I'm always passing an I++ one,
okay,
I think I got the issue,
so,
this should be I,
while I is less than,
the nums dot length,
right,
I mean,
it should never be beyond this,
similarly,
but,
you can consider it like this,
## [74:00]
I is never,
I is less than J,
similarly,
for this is when I is less than J,
and,
this,
right,
because there should be some bound condition,
so,
while I is less than J,
and this,
while I is less than J,
and this,
right,
so,
what is the network error,
yeah,
it is accepted,
right,
cool,
let me submit this,
yeah,
and it is accepted,
cool,
so,
did you guys understood the solution,
yeah,
I placed the solution,
yeah,
let me remove this,
## [74:30]
solution pasted,
so,
basically,
here,
what we did was,
we leveraged the two sum,
right,
now,
I would give you another homework,
please do this homework,
if not,
we will solve this next day,
but this is very similar,
now,
four sum,
now we have to find,
A plus B plus C plus D is equal to target,
how would you solve that,
that would be off n cube solution,
giving a hint,
if you,
so,
the brute force would be off n to the power of 4,
## [75:00]
where you would be running four loops,
four nested four loops,
for finding four pairs,
but,
you can bring it down to off n cube,
that's the solution,
yeah,
this was there in my docs,
so,
this would also use this two sum approach,
or this three sum approach,
so,
three sum is the most important problem,
but try to solve four sum problem,
this,
this would actually,
enhance your approach,
like,
enhance your understanding about this approach,
right,
so,
solve this four sum problem,
as this will be a homework for two pointers,
and also solve that longest,
longest,
## [75:30]
what is,
what was that problem that I just pasted,
I think,
repeating character or something,
right,
that was,
that is to be solved using HashMap,
so,
please solve these two problems,
right,
one is on HashMap,
and one is on two pointers,
in the next class,
we are going to solve,
few more important problems on two pointers,
that would be our last class on two pointers,
right,
because we have covered a couple of two pointer problems,
that we have seen a couple of,
you know,
I mean,
by this time,
we should be comfortable with two pointers,
right,
we solved three points,
three problems today,
we solved two sum,
three sum,
we solved,
like,
that's national,
that's national flag algorithm,
previously,
we also solved a couple of two pointer problems,
we solved HashMap problems as well,
we solved a couple of sliding window,
## [76:00]
we fixed problems as well,
so,
next class,
is going to be extremely important,
guys,
so,
people have attended today's session,
please try to attend Monday's session,
it's going to be extremely important,
because we are going to solve probably two,
three,
one of the most important problems of two pointers,
and post them,
we will get into sorting,
and either sorting or recursion,
we will check that,
what we can get into,
right,
so,
yeah,
cool guys,
I think,
things are clear,
timetable is going to be the same as of now,
no changing classes,
if there's any changing classes,
we'll let you know,
okay,
I have given the code,
right,
I have shared the code,
classes are Monday and Wednesday,
## [76:30]
9 to 11,
that's what it is,
okay guys,
I will be ready over here,
we'll end the class,
we'll see you on Monday next,
till then,
solve the four-some problem,
and the other problem that I just gave as homework,
and you'll see in the next class,
but please make sure you attend today,
tomorrow,
the next class,
because it's going to be very important,
we are going to cover some very important problems,
cool,
okay,
hello,
good night,
bye,
take care,
bye,
## [77:00]
bye,
bye,
## [77:30]
bye,
bye,
## [78:00]
bye,
bye,
