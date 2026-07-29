# Week 20.2 - DSA | Sorting - II | 28/05/2026

## [00:00]
in the frequency array one by one. So what we can do? Traverse over the array. So for
i equal to zero, i less than n, i plus plus, do frequency of a of i plus plus. So at the
first we have 8. So we go to the 8th index in frequency array and do plus plus. Go to
8th index and do plus plus. Then the next element is 6. So go to index in the frequency
array and do plus plus. And so on. So is the first part building frequency array clear
to everyone? That how we built out the frequency array? Yes. Great. Now, once we have built
## [00:30]
out the frequency array, next thing is, to the frequency array has now been built, we need
to just print the elements for now. So how we can print them? What we can do is, now we
will start from the given range that the elements can be from 0 to 9. So traverse over this frequency
array, traverse over this frequency array. So for i equal to zero, i less than 10, because
9 is the maximum element, i plus plus. Okay. Now let us say we are at zero. So zero is coming
zero times. So no need to print zero. One is coming one. Two is coming four times. Three
## [01:00]
is coming two times. Okay. So can we say whatever is the frequency of the element, we have to
print this element that many times? Yes. If frequency of two is four, that means we have
to print two four times here. Frequency of six is three. So print this six three times here.
Okay. So we can say while frequency of i minus minus, let us say print this time. That's
it. That's how you can code count sort. Is everyone able to understand this code?
## [01:30]
What if we take map of integer comma string and for each value concat as a string. What I would
recommend is whenever using count sort, prefer using arrays instead of maps. Okay. Arrays are
always faster than maps. Okay. And you just want to do simple hashing. Okay. You would, you
can use a map also, but I would recommend that if you have a choice, prefer using arrays. If both
can work, prefer using arrays. In these kind of scenarios, prefer using arrays instead of
## [02:00]
maps for count sort. Okay. Again in frequency, I minus minus explain please. Okay. So I'll
write it. I think most of you will not be doing CP, so we won't get this loop. I'll write
the same loop in this fashion. For j equal to one, j less than equal to frequency of i, j plus
plus. Are you getting this loop now? What this loop will do? So whatever is the frequency
of this element, i printed that many times, printed that many times. Does this make sense
## [02:30]
now? Okay. That will also work in java. You write a condition for that. While frequency
of i minus minus is greater than zero. That will work. But I think you get the idea, you
get the gist. Right. How we can do count sort? How we can do count sort here? Yes. So guys,
if I ask you to analyze that time taken by this code, how much that would be? This is creating
frequency array and assigning everyone zero. So here kind of 10 iterations will happen internally.
## [03:00]
So here we can say this is order of 10 here. 10 iterations will happen. Okay. What happens here?
this is order of 10? This is order of 10. Why did I write 10? I'll explain. Okay.
Okay. What's happening here? How much time this code will take? Will this be 10 into n? Think carefully.
How much time this code will take us? M and okay. What is M?
## [03:30]
Okay. So let's see. Have we discussed already? How did we, how do we calculate the time taken
by nested loops? Let's discuss that again, right? So we have first loop for i. Yes. So i, we have right.
Then we have a loop for j. Okay. So when i is zero, j loop will run for how many times? Frequency of zero.
When we have i equal to one, j will run how many times? Frequency of one times.
## [04:00]
We have i equal to two. How many times j loop will run frequency of two and so on.
So i can go till nine. And this loop will run for frequency of nine times. Correct.
So how did we calculate the final time complicity? We just add this last column. We just add this last
column, right? We just add this last column. So guys, if we add the frequency of everyone,
if we add the frequency of everyone, one plus four plus two plus, what is the sum of frequencies?
Will that be equal to n? Yes. That will be equal to the size of the given array. Yes or no.
## [04:30]
This is same as thing. This will be that this j loop will run n times in total. All this will be order of n.
And if you want, you can do a plus 10 also. If you want on the top of that, that is still, that is also fine.
Does this make sense to everyone? If you are not sure about this table method,
I would recommend that you watch the time complexity lecture. We have discussed this in
detail in those lectures. People have overrated must be getting this idea with how we have calculated this.
Yes. Okay. So now if we overall combine everything, this will lead to what? This will lead to what?
## [05:00]
Overall time would be how much order of 10 is 10 plus n plus n plus 10. So it is saying it is somewhat
saying it is order of two times n plus 10. We can ignore two. It is a constant. We can ignore 10
also, but why I have kept 10 here? So in this problem, the range was from zero to nine. But let's
say in future, in future, the range is from zero till some k, zero till some k minus one, for example.
Okay. Now you would need, instead of 10, you will need a frequency of area of size k. You will need
## [05:30]
a frequency of area of size k. Yes. Then n will remain same here. Instead of 10, what it will become?
It will become k. That you cannot ignore, right?
Okay. And instead of n plus then we will see, this will become order of n plus k. This will become
order of n plus k. Did everyone understood that how this will be n plus k? That how this will be n plus k?
Yes. Great. And guess how much space we have used in this? How much space we have used in this?
## [06:00]
Extra space that has been used is how much? I think this frequency area is extra space that we have used.
Yes. That's it. So it will take order of k space. It will take order of k space. Yes.
Great. Now, if I ask you guys, in which conditions, in which scenarios you should use count sort?
When it makes sense to use count sort? When the value of k is somewhat small? Yes or no?
So can we agree that count sort?
## [06:30]
Question is, when you should use count sort and when you shouldn't use count.
So we know time and space consumed is this, right? Okay. Can we say when the value of k is small
as compared to n? We should prefer using count sort. Now, what is k here? What is k here? What is k here?
## [07:00]
k is the range of values that we can get in the n. Yes? Yes. If I tell you, if I tell you that
we are given an array of size n, that is around 10 to power 6. Okay? And a of i is just from 0 to 9.
In this case, should we use count sort? Yes or no? Should we use count sort in this case? Yes or no? What will you say?
Yes. Because the given values are very small, right? We should use count sort. The answer is yes.
## [07:30]
The answer is yes. Okay. But if I tell you, the array is this and the values can go from 0 to 10 to power 9.
In this case, guys, will count sort be helpful? Will count sort be helpful in this kind of scenarios?
No, right? What will be the problem in this case? A big no. Here, you cannot make an array of this much
size, right? Right? So when this range is quite big, never use count sort. Never use count sort.
## [08:00]
Too big of the size. All right. So let's see one more application of count sort. Let's you are given a
string. You are given a string. Okay? You need to sort a string now of lowercase characters.
Let's say the string is
C, A, B, C, F, C, I, T, L, O, R. Okay.
First, we need to sort this string. So first way is that we can use an inbuilt sort function. Yes,
## [08:30]
we can do sort S, right? This will take how much time? This will take
order of N log N time, right? Can we sort string which only contains lowercase characters in better
than N log N time? That's what you think?
Yes, correct. So we know, we know the size of string can be very big. That's no problem.
N can be less than 10 to power 6. We know, but it is, it only contains lowercase characters.
That means S of I can go from A to Z. That means how many unique values? How many
## [09:00]
unique values in this case? Only 26 unique values.
So, in this case, can we make a frequency array of size 26? Yes, can we do this? Int frequency
array of size 26, right? Now, what do we do after this? We traverse on the given array or the given
string, right? So for I equal to 0, I less than N, I plus plus. What do we do here? We should do frequency
of S of I. Guys, now, but there is a small problem. S of I is an alphabet. It will be A, it will be B, C, D and so on.
## [09:30]
So what we want to do is, because we have taken a frequency array of size 26, right? So what we want
is that this small A, this small A should map to 0, this small B should map to 1, small C should map to
2 and so on. And small Z should map to 25, right? So whatever is your character, you can just subtract,
do minus A here and then do plus plus. How many of us understand this, that what this line will do?
## [10:00]
Understood that what we are doing here is? Yes. So let us say we have an A here. So A will do A minus A,
that means 0, add 0, do plus plus. B, B minus A, add 1, do plus plus and so on. So this will build the
frequency array for us. So once the frequency array has been built, next step is, you just print the
sorted data. Again, we can have the same kind of loop. We can have the same kind of loop for i equal to 0,
## [10:30]
total 26, i plus plus. Just see how many times this character is coming. So for j equal to 0,
j less than, or j equal to once a sugar low, j less than equal to frequency of i, j plus plus. And guys,
what do we print here? Should we print i here? Or should we print something else? What to print here?
Because if we print i, so let us say frequency of A in this case is how much? It is 2. So this will
print 0, 0, 2 times. But we want it to print A 2 times. So we again do i plus A here, i plus A,
## [11:00]
and make this a character. That's all.
I hope this part makes sense to everyone. That how count sort is helping us in this scenario also
to sort our string. Simple conversions, sky-based conversions, we have done this already.
So again guys, how much time this code will take? Again, here you can assume, you can take the value
of k as 26, exact similar kind of code we have written, like the previous one. Here it was 10,
here it is 26. Only that has changed. Again you will say here, the time and space is how much?
## [11:30]
Less much. Order n plus k, space is order k. Here k is how much? Here k is 26. Here k is 26, only 26.
That means, if you look, compare with n, n is as big as 10 to the power 6. So comparing in 10 to the power 6,
that means, how big is 10 to the power 6? 10 to the power 6 is 10 lakhs. Right? So comparing 10 lakhs to 26,
we can neglect this also. It can be neglected, right? So it is as good as linear. It is as good as linear.
So from n log in, we have optimized till almost linear time complexity.
Is the idea, is the intuition behind counts or clear to everyone? Any questions at this point?
## [12:00]
Interesting things, right? Super simple things, but can be very useful in lot of scenarios.
Okay. Great. So till now we have discussed, when we just had positive numbers or characters in an array,
right? Okay. Let's say, I give you a problem. We are given an array that contains some temperature values.
And we are seeing that the n, the size of the array can go to 10 to power 6. And a of i, the temperature,
## [12:30]
can go from 50, sorry, from minus 50 to positive 50. So in the array, you will have values like
9, 7, minus 10, 20, minus 50, 50, 20, 10. Now you need to sort this array.
So first approach is very simple. You can just do inbuilt sorting. You can say sort array a. Again,
this will take n log in time. That everyone can do. Nothing special, right? Order n log in,
everyone can do this. But the question is, can we solve this problem in a better time complexity than n log n?
## [13:00]
Here we can see, to apply count sort, again, the range is smaller, right? The values are from negative
50 till positive 50. So how many different values we have? How many different values we have in this case?
101? Yes. So can we say, in the previous case, we have only 26 unique values. This time we have
101 unique values, right? Okay. Now the question is, we can build a frequency array. We can build
a frequency array of size 101. That is not a problem. We can make a frequency array of size 101,
make everyone 0 in the beginning. Not a problem. Easy task. The challenge is, how do we handle these
## [13:30]
negative numbers? How do we handle this, these negative numbers? Is any idea what we can do?
Yes, perfect. Yes, good. So we know the minimum value here is -50. So we should put this -50 at 0.
We should put -49 at index 1, -48 at index 2, -47 at index 3, and so on. Yes.
So with this logic, the last element 50 will go at which index? The last index that is 100 index.
## [14:00]
So essentially, what we are doing? What we are doing? Have we shifted? Have we shifted every element?
Y + 50? Yes or no? Is everyone getting this point? So whenever I see a 9, instead of doing frequency
of 9++, what I will do is, so I will do frequency of 59++. Because the first 50 places will be occupied
by these negative values, these negative values, right? So what we can write here now, just iterate over the array.
## [14:30]
Earlier we were doing frequency of a of i++, but we know here a of i can be negative as well.
So if it can go till -50, so no matter whatever we get, just do a +50 here. Do a +50 here and then do +++,
then do +++. Is everyone getting this idea that why did we do this +50 here?
Because we want to ensure that minus 50 is equal to 0. And so on. Looks good.
## [15:00]
Okay, so once we have built this part, next thing is that we print the array in the sorted fashion,
right? So we can have unique values from 0 till 101 or 100, 101, i++. So we will print this value,
the frequency time. So we will write a look for j equal to 1, j less than equal to frequency of i,
j plus plus. Okay, now what to print here? Should I print i here? So if we came to know at index 0,
we have this -50 present one time. So 0 was used by -50. So instead of printing 0 now,
## [15:30]
instead of printing i, you should print what? You should print i-50. You should print i-50.
You should print i-50. That is the idea. So first we shift and again we bring back the original value here.
This is the concept of shifting or it is also known as the concept of offset. That we are adding some
offset value so that we can make this data in the perfect range from 0 to something and then again
getting the original data that we wanted, that we wanted. Looks good, simple maths, nothing complicated,
nothing fancy. Yes? Any doubts, any questions at this point?
## [16:00]
Sir, which part is not clear? Which part doesn't make sense?
Sorry, I would recommend you to watch the lecture after the class because
okay, the problem is if you look at this array, right? Okay, so now we have negative values also,
right? We have negative values also.
## [16:30]
So now I cannot normally do frequency of a of 5 plus plus.
Problem would be for this minus 10 because I cannot have a negative index. I cannot do minus
50 index plus plus because we cannot have a negative index. So what we have seen is that can be from
negative 50 to positive 50. So in total that means we have 1 0 1 unique values.
What I would want to do is I would want to keep the frequency of minus 50 at index 0 at the first spot.
Then I would want to keep the frequency of negative 49 at the next place, at the next place,
other expression and so on. Yes. So if you see, to make this position positive or non-negative for
## [17:00]
this minus 50, we have done a plus 50. We have shifted all elements by 50 so that we can make
the frequency array, so that we can build the frequency array. Does that make sense now?
Because negative array is not in the same way, right? Yes? So we build that and when we are printing
that same thing, just do a minus 50 because 0. So just do minus 50 when you are printing back the
original elements. This concept is known as the offset of a concept. Okay. Great. Now,
## [17:30]
we have discussed when the values are very small, right? Let's say here values were till 50,
values were till a to z 26, values were from 0 to 9, right? What if guys values are bigger,
but the range is smaller? Let's say, now we need to sort an array,
small ranges. Now the problem statement says that n is again till 10 to the power 6. Okay. And a of i
can go from minus 10 to the power 9 till 10 to the power 9, right? So in this scenario, if you just
## [18:00]
have this information, can you apply count sort? Can you directly apply count sort in these conditions?
Yes or no? No, we cannot apply. We cannot apply. But if someone tells you, someone tells you the max of the
given array and the minimum of the given array, if the difference between these two is less than equal
to let's say 100. Now, can these, can this fact, can this fact help us apply count sort? What do you think?
## [18:30]
No idea? Okay. I'll explain. I'll explain. So let's take an array. Let's take an example.
Let's take 100. We have 200. Okay. Then we have 150. We have then 125, 160. Okay. Let's say we have this
kind of array, right? So can you tell me the, what is the minimum element in the array? What is the minimum
element in the array? Minimum is 100, right? Minimum is 100. Perfect. What is the maximum limit in the array?
## [19:00]
It's 200, right? It's 200. Perfect. Great. Now, can we say, we just need to take care of all the values
between this range? Because element cannot be smaller than this and cannot be bigger than this. Yes.
Okay. So can you say while, when we build the frequency array, I will assign index 0 to 100.
I will assign index 1, 2, 1, 0, 1. I will assign index 2, 2, 1, 0, 2 and so on. And I will assign 200,
which index? The index 100. I can assign the index 0 to this 100.
## [19:30]
Minimum value, 1, 0, 1, 0, 1, 0, we can assign 1, 1, 0, 2, we can assign 2 and so on.
So now, can we say, the elements are shifted by minus 100.
Yes. So now, when you build the frequency array, so we can build the frequency array of how much size?
of 1, 0, 1 size, because we want indices from 0 to 100. Right? Write a loop for i equal to 0,
## [20:00]
i less than n, i plus plus, we're traversing on the given array. So, what we can say is,
instead of doing frequency of a of i plus plus, what we can do? So, whatever is the minimum value
in the array, subtract from that. Yeah, yeah, yeah, yeah, minimum we will keep at 0. Minimum
go, we will keep at 0. And maximum go we will keep at the last place. And let's say 100.
Right? It is always given, keep maximum difference of 100. Okay. This would be a good to go.
## [20:30]
This builds the frequency array for us. When the frequency array has been built,
just print the normal data back. Tell this 101. Okay? So, for j equal to 1, j less than equal to
frequency of i, j plus plus. Now, what do you see out? So, if you print i, that will be wrong.
You have subtracted minimum from that. So, just add this minimum back. That's it. That is the idea.
And you can find this minimum before running this loop. So, minimum is the minimum element
in the given array, in the given array. Again, so, if the range is smaller, if the range is smaller,
## [21:00]
again, we can apply count sort because of this particular fact, because of this particular fact.
Is this great, everyone? It is similar to what we have done already, right? Even if the values were
bigger, but the range was smaller. If the range was smaller, then yes, we can apply count sort. Then
we can apply again count sort. Understood? Parag? Offset? It is similar to the offset concept,
not very difficult. So, we will see this concept used extensively in a lot of places.
## [21:30]
So, these were the ratios of count sort that we must know, that we must know. So, the idea is,
basically, when you have the range of values, which are very small, only 10 values, 36 values,
100 values, 1000 values, which are very small as compared to n, then you can use the logic of
count sort to optimize from n log n to n plus k, almost linear time. That is almost linear time.
Yes. So, are you saying, so, sir, count sort is basically hashing the count of elements in another
array at the end? Yes. Yes, sir. Correct. So, we hash it here. We simply hash it here. We build the
frequency array kind of stuff. And because we have the frequency array, from that frequency array,
## [22:00]
because the range was very small, we can retrieve the data in a sorted fashion very easily, very, very easily.
Okay. Can we apply the same logic if I say that we had a string of only uppercase characters?
Can we just solve for uppercase also, uppercase only? Yes. Okay. If I tell you, in a string,
we have, let's say, lowercase also, uppercase also. Now, can we again apply count sort there as well?
In that case, how many different values we can have?
## [22:30]
52. Perfect. We will have 52 values in that case. So, that's it. I think that should be
the count sort. Guys, any doubts, any doubts in count sort? I will share the notes till this point.
Just go through, go through this very quickly. If you have any doubts, any questions you can ask,
then we will start with the next topic. So, in assignments, you can solve the first four
problems, the next four problems with count sort. Okay. To solve next category of problems,
we need to learn a new concept that will start in 5-10 minutes, once we cover all the doubts. Okay.
I think, no doubts. No one has any doubts. Okay. Let's quickly go through this, quickly go through
## [23:00]
this. Let's take a quick 5 minutes break, then we will continue with the next concept. See ya.
920. This is the second one. So, I'll see you.
## [23:30]
1020. This is the second one. So, I'll see you.
## [24:00]
1020. This is the second one. So, I'll see you.
1020. This is the second one. So, I'll see you.
1020. This is the second one. So, I'll see you.
1020. This is the second one. So, I'll see you.
1020. This is the second one. So, I'll see you.
1020. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
## [24:30]
1120. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
1120. This is the second one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
## [25:00]
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
## [25:30]
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
## [26:00]
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
## [26:30]
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. This is the third one. So, I'll see you.
1120. Okay.
## [27:00]
So, let me ask you a very simple question.
Okay. Let's say we have an array like this.
Here is
11, 2, okay.
333, 40, 454,
565,
6, 7,
7,
8. Okay. Yes.
If I ask you. Is this array sorted?
Is the given array sorted?
Yes or no?
What do you think? Is the given array sorted?
No, it is not sorted. If you look at this array.
In terms of values, right? So, 11, 2,
## [27:30]
3, 4, 2. This array is not sorted, right?
So, it is not sorted.
In terms of values.
So, it is not sorted if you look at the values.
These are the plain values.
But if I say.
If you look at only the last digit of every number.
Let's say you just focus upon.
This 1.
This 2.
This 3.
This 4.
This 5.
6.
7.
8.
Now, what will you say?
Is this array sorted?
Yes.
We can see.
Yes.
This array is sorted.
## [28:00]
This array is sorted.
Yes.
It is sorted.
Based on.
The last digit.
Of every value.
Right?
So, guys.
In some scenarios.
We may need to.
Sort the array.
Based on some specific rule.
We need to sort the array.
Based on some specific rule.
For example.
We had.
In this.
We have just plain elements.
Right?
Let's say we have.
Data about flights.
It has.
Some time.
It has some price.
The fare.
Or the price of this flight.
Is 120 degrees.
For example.
Time price.
## [28:30]
Right?
Then the next flight.
Will have.
Something.
Some name.
Some time.
Some price.
And so on.
As.
Sometimes.
You may need to.
Sort this data.
Let's say.
It has 400.
For me.
I'll just open.
Make my trip.
I think.
You get the idea.
Let's say.
We want to go to.
From there.
Let's say.
We want to go to.
Okay.
I want to log in.
Let's check.
The prices.
It's 18,000.
Okay.
## [29:00]
Great.
So now.
You get all these flights.
Sometimes you would want to.
Sort this data.
Based on prices.
Early.
Early departure.
Or.
You may need to.
Let's say.
Late departure.
You can sort.
These flights.
Based.
You can sort this data.
Based on specific rules.
Yes.
So what if.
We have given this data.
To us.
And we need to.
Sort.
Something.
On some specific rule.
In these kind of scenarios.
In these kind of scenarios.
There comes a concept.
Of.
Comparator.
## [29:30]
Or we can say.
It is custom.
Comparator.
That we can write.
Now.
Comparator.
That.
Compares.
Two elements.
That's it.
It is a function.
That compares.
Two elements.
Or you can say.
During the.
Sorting process.
During the.
Sorting process.
It.
Tells us.
Which.
Element.
Should.
Come first.
Don't worry.
It doesn't make any sense.
You will get to know about it.
Very quickly.
Very soon.
Okay.
## [30:00]
That's it.
Let's see an example.
Now.
Let's say guys.
We want to sort.
Let's say.
We have this array.
If I write normally.
The sort function.
What this sort will do.
This will sort the data.
In ascending order.
It will sort the data.
In normally ascending order.
Yes or no.
Yes.
Right.
Now.
What if I want to sort this data.
Based on their last digits.
Based on their last digits.
So what I can do is.
What I can do is.
First I'll explain for C++.
Then I'll explain for other languages.
Okay.
So.
Let's say we have an array.
Right.
So to sort an array.
## [30:30]
We write.
Sort.
A.
A plus size of the array.
So what I can do is.
First I'll explain for C++.
Then I'll explain for other languages.
Okay.
So let's say we have an array.
So to sort an array.
The size of the array.
So this will.
Sort the array.
In ascending order.
If I want to change the rule.
On which.
You have to sort the array.
You write.
You pass.
One comparator function to this.
You write.
One CMPA.
And you write.
A comparator function.
You write.
Bool.
CMP.
It is a name of the function.
You can keep it.
## [31:00]
You can give it any name.
Okay.
Let's say.
It exists two parameters.
Int A int B.
Now.
So this function returns.
A Boolean value.
Now.
What does this function say?
Yes.
It says.
If you want.
After sorting.
If you want.
After sorting.
That A should come first.
A should come first.
Then return true.
If you want.
If you want.
That B should come first.
Return false.
Okay.
That's it.
Let's say.
I put here.
I give you two values.
12.
And 7.
## [31:30]
Yes.
In this case.
What do you want?
If A is 12.
B is 7.
You would want.
Out of these two.
12 should come first.
12 should come first.
Right.
A should come first.
You return.
True from this function.
Another case.
You would send return true from here.
If you get.
Let's say 15.
And let's say.
3 here.
In this case.
What do you want?
If this B should come first.
Then this A should come.
So you return false from this function.
So when do we want.
A should come first.
We can extract their.
Last digits.
## [32:00]
We can say.
Last digit of A.
Would be.
A more than.
Last digit for B.
Would be B more than.
When we want.
A should come first.
Can we say.
If.
Last of A.
Is less than.
Last of B.
In this scenario.
A should come first.
So if A should come first.
Then return true from here.
Then return true from here.
Otherwise.
You return false wrong.
Is everyone getting.
A bit of idea.
That what.
## [32:30]
We have done.
In this.
Comparator function.
Yes or no.
Yes.
So we'll get two values.
A and B.
If A should come first.
So return true.
Otherwise.
Return false.
Let's verify this.
Okay.
Let's open code post this.
Okay.
This is mobile.
Okay.
Let's say we have an array here.
Let's say we take.
N.
C and N.
And I.
## [33:00]
N.
Take the input.
Input is done.
Let's sort the array.
Let's sort the array.
Let's sort the array in the normal order.
First.
A percent.
And then.
Print the array.
Once again.
Everyone can understand this code.
People who don't know.
You can read this code.
It's not difficult to understand.
You take input of N.
The array sorted and printed.
That's it.
Let's say give five.
Let's take the same input.
Let's remove commas.
Okay.
How many elements we have.
One, two, three.
Four, five, six, seven, eight, nine, nine.
We have some nine.
And let's do this.
So if you use the normal sorting function, this sorts the array in ascending order as expected.
## [33:30]
Right.
Is everything fine to this point?
Yes.
This is a inbuilt sort function.
Here.
A pass.
And A plus size pass.
That's how this works in C++.
## [34:00]
Now we have to change the behavior of sorting.
Right.
We'll define a rule.
So I'll write a comparator function here.
So bowl.
Comparator.
Right.
CMP here.
Or let's say we'll not write first.
Okay.
So I'll say a a aeg aeg aeg aeg aeg.
So I'll decide based on their last digits.
So if we want A should come first.
So return true.
If we want B should come first.
Return false.
Return false.
Okay.
So we say.
The last digit for A.
A mod 10.
Last for B.
Is B mod 10.
We will say.
## [34:30]
If.
Last of A.
Is smaller than last of digit of B.
That means A should come before B.
That is perfect return true in this case.
Otherwise return false from here.
Otherwise return false from here.
In this scenario.
B should come first.
That's it.
Let's see what happens.
We got the array again in the ascending order of values.
Not based on the last digits.
Guess what is the problem?
Can you find the issue here?
What we have missed?
Yes.
Perfect.
Let's see what happens.
Let's see what happens.
Yes.
Perfect.
## [35:00]
So.
We have just written a simple function.
We have given a rule.
That's it.
Just write this simple code.
You will get data.
All right.
We have just written a simple function.
We have given a rule.
That's it.
Just write this simple code.
You will get data.
In some custom rule also.
Okay.
How arguments pass.
So.
Let's see.
Just understand the error.
Do not get into too much.
All right.
So.
You will get data.
In some custom rule also.
Okay.
How arguments pass.
So.
Let's see.
Just understand the error.
Do not get into too much.
## [35:30]
All right.
So.
You will get data in some custom rule also.
Okay.
How arguments pass.
So.
Let's see.
Just understand the error.
Do not get into too much.
All right.
Just understand the error.
Do not get into too much of.
Needy details.
Yeah.
Function.
How do you pass.
Signature.
A plus N.
Right.
Don't worry about that stuff.
I'll discuss.
What is A plus N here.
What is A.
In the next week.
But.
Are we getting the idea.
How this is working.
Okay.
That is the main question.
## [36:00]
Focus should be here.
So.
In majority of the problem solving.
This code is the same.
Whatever changes the comparator.
The sorting rule.
Can you tell me.
What is A better way.
To write.
These four five lines.
Is there a better way.
To write.
These four five lines.
Is there a better way.
To write.
These four five lines.
Is there a better way.
To write.
These four five lines.
Okay.
Turnary.
Okay.
Turnary.
Guys.
What if I see you.
All this part.
So.
## [36:30]
I'll just move this.
So.
I can say.
We can replace this whole part.
With a single line.
That is.
Return.
Large digit of A.
Less than.
Large digit of B.
This is true.
Then.
Return true.
If this is false.
Return false.
If this is false.
Return false.
So.
If this is true.
Then.
Return false.
So.
If this is false.
Return false.
So.
Agar.
Here.
True.
I have false.
Is everyone getting this point.
## [37:00]
Agar.
Here.
I have sending true.
Agar.
False.
I have true.
False.
I have false.
Yes or no?
So.
We can say.
Just write here.
Return.
Last of A.
Should be.
Less than last of A.
Or.
To make it even smaller.
You can write.
A mod 10.
Should be less than B mod 10.
Single line.
And.
We are done.
You can.
Expect.
These kind of questions.
In your.
## [37:30]
Online.
Assessments.
Right.
So.
But if you know this.
You have to write a simple function.
Tool.
Three times function.
Super clean.
Yes.
Does this make sense to everyone.
That how we are sorting.
Based on some specific rules.
Ok.
I will talk about Java.
Python.
I will explain that as well.
Let's learn in C++ first.
And in the last 10 minutes.
I can explain for every other languages.
Now.
This looks good.
This looks good.
But there is a small problem.
What is that problem?
This will work.
This will work.
When we have.
Different digits.
## [38:00]
Right.
But if I tell you.
Let's say.
We have one.
Double one.
Triple one.
There can be a tie also guys.
There can be a tie also.
There can be a tie also.
There can be a tie also.
Ki agar sab kahi last digits.
Same aagya.
Then how would you want to sort the data?
Us case na pya karna chao.
So if I open.
Let's say.
The assignment.
If I open the assignment.
Let's see.
What is expected there.
I open sorting assignment.
So we are sorted by units.
So it is expected.
First.
Sort the array.
Based on last digit.
Thik hai.
If two people have.
When we have different digits.
When we have different digits.
Right.
## [38:30]
But if I tell you.
Let's say.
Let's say.
We have one.
Double one.
Triple one.
There can be a tie also.
If two people have.
The same digit.
At last.
They should be sorted.
In ascending.
Order of their values.
Thik hai.
Kaya baat sa hii lagari hai hai.
Ki agar same aaya.
Then.
Sort based on.
Ascending order of values.
To ap do rool aaga hai hai.
For example.
If let's say.
The array is.
1.
11.
21.
15.
2.
33.
3.
40.
## [39:00]
Guys.
Can you tell me.
In this case.
What will be the sorted array.
That we want.
1.
Then.
11.
Then.
21.
Then.
2.
Then.
3.
40.
It is 0 at the last place.
21.
2.
3.
33.
And 15 at the last.
We are sorting based on the last digits.
0.
1.
1.
1.
2.
3.
3.
5.
If two people have same last digits.
Sort them based on their actual values.
## [39:30]
Actual values.
Looks good.
Yes.
Okay.
So.
Let's see what happens.
Let's see what happens.
Will this rule.
We automatically checked.
Kya apna api check ho jayega?
Let's see what happens.
Let's see what happens.
How many elements we have?
3.
4.
5.
6.
7.
8 elements we have.
Let's run this.
Hmm.
What's the rule properly followed?
Ya nahi huay?
Nahi huay?
Nahi huay?
Nahi huay?
Nahi huay.
Kahan peh dikhta ta hai?
## [40:00]
There is a problem.
Problem is here at this point.
Yes.
So.
If we have multiple rules.
How do we write?
How do we write our comparator?
Okay.
So.
It's very simple.
We will go step by step.
Okay.
Dikhta hai.
If we have multiple rules.
Yes.
So.
If we have multiple rules.
How do we write?
How do we write our comparator?
Okay?
So.
It's very simple.
We will go step by step.
Okay?
If we have multiple rules.
What is the first case?
What is the first condition?
What is the first priority?
What is the first priority?
What is the last digit?
Yes.
## [40:30]
What is the first condition?
Okay.
Then.
If they are same.
If they are same.
Type breaker is the absolute value.
So.
Can we say?
What is the last digit?
So.
If the large digit of these two numbers.
Are not same.
Then.
Can we make a decision?
Yes.
If they both are not same.
Then we can make a decision.
The decision is this part.
If both are same.
Keep the smaller one first.
You come to line 14.
Only if they were same.
If both are same.
Then we want to keep them.
## [41:00]
In actual order.
So what we will say?
What should happen?
A should be less than B.
If A less than B.
If A is less than B.
Then A is true.
Does this make sense to the agreement?
If the large digit is not same.
That means we can make a decision here.
Sort based on that.
If they are same.
We come here.
Sort based on value.
Abhya work karega.
Any questions?
Any doubts here?
## [41:30]
Last D A.
Last D B.
No Vishal.
This will not work.
This will not work.
This is wrong.
I will come to internals.
I will come to internals.
I will come to internals.
Then I will divert from the actual topic.
Once more.
Okay.
So.
Was this first part clear to everyone?
When we wanted to sort.
Based on the last digit.
Based on the last digit.
The small problem is that.
What if tie ho gaya?
Let us say this.
Tie ho gaya?
They both have same digit at the last.
If there is a tie.
We want to sort.
Based on the actual value.
## [42:00]
Right?
So.
When we can sort.
Based on the last digit.
We can say.
I will extract that.
Last digit of A.
That is A mod 10.
Last digit for B.
Is B mod 10.
Okay.
I can say.
If.
Dono ga digits.
Same nahi hai.
That means.
I have my answer straight away.
What is that answer?
If both are not same then.
We have to ensure ki.
A wala sota hona chahi hai.
Right?
You come only at line.
17, 18.
If.
They both have same last digit.
Agar.
## [42:30]
Dono ga same.
Aptap kya karna hai.
Sort based on the actual value.
That means.
What should happen?
A should be lesser than B.
That's it.
Kya.
Aap sahi lag ra hai?
This won't work for negative values though.
Yes.
Yes.
Agar negative values bhi hai ha aap ke paas.
Toh aap bas yaha phe absolute laga do.
This can handle the negative values as well.
Okay.
Don't worry we'll do a lot of examples.
This will.
Be clear about time.
Chee ke.
Are most of you.
Are most of you clear with this concept.
Ki how this comparator is working.
How we can write this.
Yes.
Clear.
Great.
Now let's.
Solve one more problem.
## [43:00]
Let's solve one more problem.
Okay.
So currently we have sorted data based on.
Their last digits.
Chee ke.
Now let's say we want.
To solve one more problem.
Let's solve one more problem.
Okay.
So currently we have sorted data based on.
Their last digits.
Chee ke.
Now let's say we want.
To solve one more problem.
Okay.
So currently we have sorted data based on.
Their last digits.
Chee ke.
Let's say we want.
To solve data.
Based on their absolute value.
Let's say the data is something like.
2, 3, 4, minus 2, 3, 5, 1, 0, minus 1, 4, 5.
## [43:30]
Okay.
Now what we want is.
Ki.
We have to sort this data.
Magnitude wise.
How many of us understand what is magnitude.
So magnitude of 2 is 2.
Minus 2 is also 2 only.
Okay.
If I want to sort this data.
This will become.
The person with the least magnitude.
Will be.
0.
Then we will have.
1 and minus 1.
Both are same.
Chee ke.
So let's say.
We want this time.
## [44:00]
Positive 1 first.
So 1i, minus 1i.
Then we want.
2i, minus 2i.
Then.
3, 3.
Both are same.
Anyone can come.
Okay.
The first priority is.
Sort by magnitude.
If same.
The bigger value should come first.
Yes.
Okay.
Everyone understood the question.
Question.
Yes.
Now.
How do we sort it.
How do we sort this.
So.
We don't have to change much.
Yeh part to the same.
What will change.
Is the.
Comparator function.
I will just move it.
Let's take a screenshot there.
Okay.
## [44:30]
Now.
We want to sort data.
Based on magnitude.
Sort based on magnitude.
If same.
Sort based on.
Actual value.
Descending.
And this is ascending for this.
Okay.
So.
First step is.
We get the.
Magnitude of a.
That will be how much.
Absolute of a.
Then we get magnitude of b.
That will be absolute of b.
That will be absolute of b.
Right.
So.
That will be absolute of b.
Right.
Now.
Can we say.
If.
These values are different.
Then we can directly sort.
Based on the first rule.
So.
## [45:00]
We want.
Ki.
This should be.
Lesser than this.
Ascend you a sort karanaan ko.
If the magnitudes are the same.
Then only we come at line 18.
Ami hiya karanaan ko.
If the magnitudes are the same.
Then only we come at line 18.
Ami hiya karanaan ko.
We want.
Ki.
This should be.
Lesser than this.
Ascend you a sort karanaan ko.
If the magnitudes are the same.
Then only we come at line 18.
Ami hiya karanaan ko.
We want to say.
A sort based on the actual value.
Right.
So what we want.
Ki.
If a is bigger than b.
Then return to.
So return a is bigger than b.
## [45:30]
That's it.
So let's take an example here.
Let's bring an example here as well.
1 2 3 4 5 6.
This gives the data as expected.
Any doubts till now.
Any doubts till this part.
All good.
## [46:00]
All good.
Great.
So are you guys getting this idea.
Let's say if you want to sort.
Based on ascending order.
We are putting less than here first.
If you want to start descending or reporting greater than here first.
So Gandam.
In the problem it said that.
If they both are same.
We want to keep.
The bigger value first.
It can change depending on the question.
They may ask you anything.
We should be able to write.
Whatever is required.
If.
Let's say you want to keep.
Minus 1 1 1 say.
Just make it less than.
Okay.
Correct.
Let's solve one more problem on this.
So we have solved this sorted by units.
Let's see what all problems we have after this.
Okay.
Then we have.
## [46:30]
We have to sort the given array in descending order.
This is a comparator.
So.
If you want to sort.
The array in descending order.
This is a comparator.
So.
If you want to sort.
The array in descending order.
Guys.
What you can do.
Now.
When this function will return true.
Jab a b se bada ho.
Then only a can come first.
We return a more than b.
This is.
How we sort.
In descending order.
Simple.
Hey.
Looks easy.
Yes or no.
No.
No.
No.
No.
we will return A more than B. This is how we sort in descending order. Simple, looks easy.
## [47:00]
Yes or no? Yes. We have sorted, reverse sort, we are done. Then sort by units, string sort.
Now, guys, we need to sort these strings based on their length in ascending order. If two
strings have same length, sort them in lexographical ascending order. Now, we have apple, bat,
## [47:30]
cat, banana, ant. So, first we have to sort strings based on their length. So, length three
then length five . If multiple people have same length, then sort by actually the lexographical
order. How we can do this? How we can do this? So, question says, first sort based on their
length. And if two people have same length, sort in actually ascending order. So, let's
focus on writing the comparator, I think the rest of the things can be done very easily.
Because this time, in the comparator, you will receive two integers or two strings. This is
## [48:00]
what compared to my . You will get two strings that we have to compare. Right?
So, first priority is compare based on length. So, can we say length of A would be A dot size,
length of B would be B dot size. If they both are not same, then return. We want the smaller
length first. So, return length of A should be less than length of B. Then only two will come.
## [48:30]
If length is same, then we will come here. We will say,
now what sort? Actual order. So, return A less than A. Does this make sense to everyone?
That how we can sort strings in the given requirement?
The requirement?
We will say some. Looks good? Great. Easy, not that difficult.
Now, we will say, string sort easily. Then we have, magnitude sort. This is also solveable.
## [49:00]
If people have same magnitude, then you put the smaller one first. So, just small changes.
Just less than that. Then we have, okay. Now comes the next concept. Here we have sort scholars.
Okay. Now we are getting some complex data. So, here we are given a list of N students.
Each student has a name and has some marks. Alice 90, Bob 95, Carol 90 and so on. Student name and their marks.
Name and marks, name and marks and so on. Our task is to sort this data according to the following rules.
## [49:30]
The person who has more marks should come first. If two people have same marks. They should come in. They should be solving.
Ascending list of order of their names. So, 95 is highest marks. So, Bob, Eve, right. So, we sort them.
So, we put, we sort based on their names. 1990s.
Here, Alice Carol 80 days. Is the problem great to everyone? That how we are required to sort the data?
Give it homework. So, but still, I need to teach one concept. Then I can give rest of things homework.
## [50:00]
Okay. Guys, can you see a small problem here? What will happen? Let's try to solve this problem.
So, this time we will have two things. One is student names and their marks, right.
So, we need to create two areas for this string. Names and marks of size n. Input in the format. First we get name and then marks.
So, see in names of i, marks of i. Done. First is strings. This. Okay. So, names are strings. Marks are integers.
## [50:30]
We take the input. We can print the output in the same fashion. Okay. Done. Okay. Now guys, the challenging part.
What will you pass in this sort function? Let's see. We want to sort based on marks. First of all. So, marks, marks plus n.
And then comparator. You will see two marks here. We want to sort data based on marks in descending order. So, this part looks like.
Let's give the input here. Guys, what will happen in this case? Let's put an ender also.
## [51:00]
So, if you see here. The marks have been sorted. In descending order has required. But, he joh names wala ares thamara. That has remained unchanged.
Alice ka to 90 mark sa hai thai. But, yohan to 95 dikha ra hai. So, this data remained there only. But, the marks got sorted. Can you see a problem here in this case?
Yes. Currently, we have two different arrays. For names and marks. They are kind of loosely coupled.
## [51:30]
We have Alice, we have Bob, we have Carol, we have Dave, we have Eve. Marks mean what is happening? We have 95, 90, 80, 95. If we sort the marks array, as required. But this became 95, 90, 80.
## [52:00]
Yes, now we have said that if it is sorted in this way, we have kind of messed up the input itself.
When you were sorting, you should have kept this Alice and 90 together and then you should have moved that.
Yes or no, you cannot move marks alone, you have to move marks along with the name while sorting.
Yes, so we want to kind of couple them together, we want to couple these names and marks, this as a single entity.
It would have been better that we could have made something like Alice, that we have in Alice here, then we had some marks 90.
## [52:30]
We had Alice, we have 90, right?
The first entity.
The next entity would have been?
Bob, 95.
Yes.
The next entity would have been?
Carol got 90 marks.
The next entity can be?
Dave got 80 marks.
The next entity can be?
Eve got 95 marks.
And you sort this array.
Out of these two, which one you feel is the correct one?
The first version or the second version?
Which makes more sense here?
Second one.
Second one, right?
So now we want to club some data together.
We want to club some data together.
Yes.
This would have been great if we had our own data type.
Let's say I can create my own data type.
Which can store a name and marks.
So what I'll do is.
The next entity can be?
The next entity can be?
Eve got 95 marks.
And you sort this array.
Yes.
Out of these two, which one you feel is the correct one?
## [53:00]
The first version or the second version?
Which makes more sense here?
Second one.
Second one, right?
So now we want to club some data together.
We want to club some data together.
Yes.
This would have been great if we had our own data type.
Let's say I can create my own data type.
Which can store a name and marks.
So what I'll do is.
I'll create a structure.
How many of you are aware of structure?
Struct or classes.
They have the same things.
I can create a struct called student.
Okay?
## [53:30]
Now this struct will have two things.
First is the name.
And the marks.
So struct is a way to create your own data type.
Okay?
I can say.
Now this student has become an error type.
Okay?
Now I can legit.
Create.
An array.
Of type student like this.
So I can call students.
I'll call it array A.
Of size N.
Okay?
Okay?
Now.
How to take input.
If I say A of 0.
What is A of 0 now?
A of 0 is a student.
Student will have two entities here.
So you can imagine like this.
## [54:00]
I have created.
A student type.
I have created a student type here.
Which has two things inside it.
One is this name.
One is this marks.
Right?
Now.
This is a type.
I can create a variable of a type.
Let's say I can create a student.
S.
What is that?
X name is a variable in memory.
Which will have two things.
Which will have two things.
Name and marks.
How to access these two entities.
To do that you can use S dot name.
Let's say I can do S dot name.
Equal to the roof.
And I can do S dot marks equal to let's say 95.
So this will put drove into this name variable.
S dot name.
## [54:30]
And put marks 95.
Is everyone getting the idea.
That how struct is helping us here.
To club multiple variables together.
In a single form.
Yes.
Looks good.
Okay.
So we have a struct of student name and marks.
Okay.
We create an array of type student.
Okay.
We take input.
Now what do we say.
Take A dot name.
A dot name.
And put marks 95.
Is everyone getting the idea.
That how struct is helping us here.
To club multiple variables together.
In a single form.
Yes.
Looks good.
Okay.
So we have a struct of student name and marks.
Okay.
We create an array of type student.
Okay.
We take input.
Now what do we say.
## [55:00]
Take A dot name.
A dot marks.
Now we have got the input.
In a single array.
Okay.
So this will be like an array now.
Then we will have index to something else.
Index is something else.
So we had some Alice here.
You get the right.
Alice will have some marks.
Then Bob will have some marks.
And so on.
This is an array now.
So now we will say.
Sort this array A.
A plus N.
And comparator.
And when you print.
Again.
The same thing you need to print.
0 to N.
C out.
A of I dot name.
Give it a space.
A of I dot marks.
Great.
## [55:30]
Now.
In the comparator.
Now.
These two parameters will be of which type.
Will they be integer?
Okay.
Instead of integer.
What you should write here.
Yes.
This will be a student.
This will be now a student.
Malam.
Jis bhi type ko array sort kar rahe hai.
Vahi type yahan par anna chahi.
That makes sense.
If you have to compare two students right.
So they should compare.
Now.
How to compare two students.
Pahle compare their marks.
So we can say.
If A dot marks.
Is not equal to B dot marks.
In that case what we want.
We want.
Keep sort based on marks.
Descending.
If they are same.
Sort based on.
Their name.
## [56:00]
Ascending.
So we want.
A dot marks should be more than B dot marks.
If they both are same.
Return.
Based on their name.
So we want.
A dot marks should be more than B dot marks.
If they both are same.
Return.
Based on their name.
So we want.
A dot marks should be more than B dot marks.
If they both are same.
Return.
Based on their names.
A dot name should be.
Smaller than.
B dot name.
That's it.
That's how we can solve.
These kind of problems.
Let's put an endel as well.
We are getting the right answer.
This time.
## [56:30]
Yes.
Does this make sense to everyone.
That when we will require to use a structure.
Yes guys.
So whenever you make your own struct.
It is better that.
You have.
The capital letter here.
In the beginning.
It is a good convention.
Right.
Okay.
Yes.
You can use pairs also.
But I would recommend.
That you use a structure.
This will look more cleaner.
It will look much more cleaner.
## [57:00]
Much more clean.
Scroll down.
Can we use unaudit map.
String comma enter.
And that will become very complicated.
Definitely.
In struct and class.
It is just right away.
With no method.
In C++.
They are almost the same.
If you have learnt about the oops concept.
So struct and class both are same.
Again write a class here as well.
But difference here.
By default in struct everything is public.
In a class everything is private.
You have to make that public.
If you are using a class.
If you are using a class.
That's also fine.
I prefer using struct here.
Because everything is write about public only.
It will be easy.
I have to make that public.
So you have to make that public.
If you are using a class.
That's also fine.
I prefer using struct here.
Because everything is write about public only.
It will be easy.
It will be easy.
It will be easy.
## [57:30]
It will be easy.
It will be easy.
You have to make that public.
If you are using a class.
If you are using a class.
That's also fine.
I prefer using struct here.
Because everything is write about public only.
It will be easy.
It will be easy.
It will be easy.
You have to make that public.
You have to make that public.
Will there be error?
Yes.
Perfect.
Very good question.
Guys.
When I ask that.
If I do not write.
If I do not pass CMP here.
Will there be any problem?
What do you guys think?
If I do not pass CMP here.
Will there be any problem?
## [58:00]
Yes.
There will be a problem.
It will say.
Let's see what is being said.
It is saying.
Random accelerator compare.
So basically it is saying.
The inbuilt sort doesn't know.
How to compare to students.
It doesn't know how to compare to students.
It knows.
It doesn't know how to compare to students.
So we have to tell them.
How to compare.
So of course EMP pass.
So that means.
Whenever you are creating a type.
Make sure you pass a comparator.
Otherwise this will not even compile.
Right.
So we have to tell this question as well.
Right.
Let's look at some more questions.
Let's just quickly see.
Next is like.
A very difficult question.
It is a difficult question.
So.
It is saying.
The inbuilt sort doesn't know how to compare to students.
It doesn't know how to compare to students.
## [58:30]
It knows.
It knows.
It knows.
It knows.
It knows.
It knows.
It knows.
It knows.
It knows.
It doesn't know how to compare to students.
So we have to tell them.
How to compare.
So of course EMP pass.
That means.
Whenever you are creating a type.
Make sure you pass a comparator.
Otherwise this will not even compile.
A very difficult question to answer.
Right.
What's your J rank.
So.
Let's see what we have now.
This time.
The data is something like this.
That.
We have.
In students.
Every student has a name.
Total marks.
The marks we got in physics.
## [59:00]
Chemistry and maths.
You must have seen this.
First.
We sort based on total marks.
If two people have same total marks.
Then we decide with the maths.
If maths score is also same.
Decide with physics.
If it is also same.
Decide with the name.
This time we have multiple.
Rules.
That how we need to sort.
This data.
And decide the ranks.
A phone number.
Very personal question.
Okay.
Did everyone understood the problem statement.
At this time.
How do we know.
How do we need to sort data.
We have a lot of things.
Right.
So this time we have.
First of all name.
So let's write.
Start writing a struct.
## [59:30]
Struct.
Struct.
I will just move this.
In the notes.
Then we will continue.
Okay.
This time we need.
First of all.
The name.
Then total marks.
Then physics marks.
Then physics marks.
What else do we need.
Okay.
Physics marks.
Chemistry marks.
Maths marks.
Right.
We need these.
Information from the user.
Name.
Total marks.
Physics marks.
Chemistry marks.
Maths marks.
Right.
We need these.
Information from the user.
Name.
Total marks.
## [60:00]
Physics marks.
Chemistry marks.
Maths marks.
Maths marks.
Physics marks.
Okay.
Yes.
Everyone find it here.
The input part.
Same comes for output.
Let's make it.
See out.
Okay.
Give it a space.
Okay.
Okay.
Yes.
Give it a space.
Okay.
Okay.
Okay.
Let's make it.
Okay.
Let's make it.
Okay.
Okay.
Let's make it.
Okay.
Let's make it.
Okay.
Let's make it.
Okay.
Okay.
## [60:30]
Let's make it.
Okay.
Okay.
Okay.
Okay.
Let's make it.
Okay.
Let's make it.
Okay.
Okay.
Okay.
I always done.
Right.
Important thing is.
Top of the comparator.
Now.
So, rules are.
These.
We have this time.
Four rules.
Okay.
First compare with total marks.
So, first we can say.
If total marks are equal.
We decide based on math marks.
So, math equal.
Now, math equal.
Not.
Okay.
I always done.
## [61:00]
I always done.
Right.
Important thing is.
Top of the comparator now.
So, rules are.
These.
We have this time.
Four rules.
Okay.
First compare with total marks.
So, first we can say.
If total marks.
If total marks.
Is not same as total marks.
Then.
Who should come first.
The higher one should come first.
So, we will return.
Now, if total marks are equal.
So, we will decide based on math marks.
So, math equal.
Now, we will say.
If A dot math marks.
Is not same as B dot math marks.
In that case.
We should make sure.
That means.
Total be same.
Maths b same.
## [61:30]
Now, compare with physics marks.
Then we have our answer.
We have our winner.
In that case.
Who has more.
So, A dot physics marks should be more than B dot physics marks.
That means.
Total be same.
Maths b same.
Then we have our answer.
We have our winner.
In that case.
Who has more.
So, A dot physics marks.
Should be more than B dot physics marks.
Okay.
When we have reached 35.
That means.
Total be same tha.
Maths be same tha.
Fish be same tha.
Then we have came here.
It is still tied.
Student with smaller name should come first.
So, return.
A dot name.
Less than B dot name.
That is how we can handle multiple rules.
Multiple conditions.
## [62:00]
See.
Let's do this.
Just put handle.
And we should be good to go.
Okay.
Let's look at this quote.
If you guys have any doubts.
Let me know.
This is organic.
Okay.
Chemistry marks check.
So, think logically.
Eek baat.
Total same.
Maths same.
Phase be same.
So, chemistry check.
Read up.
Same.
If total same.
So.
## [62:30]
Tabi check.
Is this clear to everyone.
This might look very difficult.
If I have not done this earlier.
Right.
But.
So, the chemistry is off.
Next.
We have similar problems now.
In the assignments.
We have closest points.
So.
We are given some.
Points on the 2D plane.
We have to sort based on the distance.
From a point.
A, B.
similar problems now on in the assignments we have closest points so given some points on the
## [63:00]
2d plane we have to sort based on the distance from a point a comma b this distance how many of
you know this formula it is reference point so you must have learned this let's say we have two points
x1 y1 x2 y2 the distance between these two points would be yes this would be x2 minus x1 square
plus y2 minus y1 square something like this this is the distance how we find distance so
## [63:30]
sort based on this distance if distance is same sort on x if both are same sort on y
yes good then we have amazon orders okay what is this question amazon orders flight schedule
you are given n orders a higher priority comes first so we are given three things uh order id
times time priority priority priority can be let's say amazon prime user or non-prime user something
## [64:00]
like that priority comes first then if you have the same priority then earlier time time comes
first but yeah three rules and sort of those based on that we have flight schedule we have the same
same works earlier departure times come first if people have same departure time sort based on flight
number and so on okay let's look at this problem
okay now okay comparator will work for all languages let me just tell you a very quick
## [64:30]
okay uh is everyone clear about this that how does this thing work in c plus plus so in c plus plus
how do we write a comparator we say we write a bool comparator okay where we get two parameters a and b
we say if a should come first
you should return two if b should come first you return false that's how it works in c plus plus
in other languages like java java python js right instead of boolean they return an integer integer
## [65:00]
again again same thing integer comparator a and b
okay now if you want that a should come first then return a negative number okay if you want b should
come first return a positive number if both are same if both are same then return what what is left yes
## [65:30]
if both are the same return zero return zero okay that's how comparator works in java python and js
python makes this something known as key also you can sort based on key
i'm not really sure about that okay let's see an example
okay i'll just tell you how to write the same code in java
okay so this will sort data in which order ascending order if you want to alter that pass a comparator here
## [66:00]
okay write comparator like this comparator of integer something like this
you will get some arrow here a b syntax i'm not really sure
## [66:30]
similar syntax then what do you write here let's say you want to sort this array in ascending
order using comparator what you will write we can say if a is less than b we want a should come first
return a negative number let's return minus one if a is equal to be returned zero in that case
otherwise return one this will sort the array in ascending order
if you want a should come first return something negative
## [67:00]
if you want b should come first return positive
yes now we will shorten this i'll shorten this
okay what we wanted what we wanted what i can do is i can replace all these six seven lines with a single
line i can write return a minus b
will this work
so if you want to sort in ascending order return a minus
## [67:30]
okay so if you want to sort in ascending order return a minus b if you want it in descending order
so descending order you write b minus a ascending order you write a minus b that's it okay
## [68:00]
you will make these changes you will make this integer
now come to the same question
now come to the same question this problem
if both people have same if both people have different total mass
salt based on total mass descending
so write b minus a
math marks are different sort in descending right b minus a
risk marks are different you want higher physics marks
you want higher physics marks b minus a
both are same sort based on name return ascending based on name a minus b
that's it you will make these changes you will make this integer
## [68:30]
ithna change karna hai
ascending hai toh a minus b descending hai toh b minus
uh a dot name b dot name no uh this will work only for c plus plus
this bool concept is only for c plus plus
for other languages majority languages this is the concept
there's positive negative and zero
how do we compare string in java so that's why i don't use java it's like very tedious
## [69:00]
simple tasks become so much difficult in java uh how do compare strings in java
i also forgot it compare
string in java in two compare that dot equals compare to that's how you compare
we would want this function to compare
you should use this in java
in cppd is easy just write less than greater than that will work
## [69:30]
they compare addresses in case of java
okay good
now let's solve one last problem that is a beautiful question and then we'll wrap up
yes we have solved this largest number problem already
the first one yes
that we had we were given integer array of digits concat everything to form the largest
number possible we can rearrange this data
## [70:00]
same variation
number two now we're given array of integers the values
can be from zero till 10 2.9
okay concat all numbers of the array to form a number and the goal is to make the largest number
## [70:30]
possible we are allowed to rearrange this data for example we have an array here 12 51 16 okay guys in this case what is the largest number that you can form
but the largest number you can form in this case
yes it is 5 1 2 1 1 6
5 1
you can sort this data
let's say what is allowed is you can sort these numbers you cannot sort individual digits
## [71:00]
inside 51 16 and 12 this can be the arrangement and then you can get it
5 1 1 1 6 1 2
this is the largest possible thing
yes
okay again will the same logic work
just sort the data in descending order and then concat
what do you think should work right
what do you think should work right
let's see what if i give you an array like this
## [71:30]
if you don't know
if we would have sorted this array in some other order let's say in ascending order in this case
we would have got
9 11 that will translate to 9 1 1 which is a bigger number
yes or no
yes so sorting in this sending order doesn't work directly
## [72:00]
yes now the question is how do we sort the data then
how do we form the largest number possible
the last 18
yes yes
sort based on first digit
okay
but what if
the example was this
9 and 9 1 1
how do you decide
## [72:30]
normal length smaller length
no length is again not the solution
no no no
this will not work
so guys let's do one thing
will you guys try this yourself once
this is the next class
we can solve this
it's an interesting problem to solve
## [73:00]
try it to solve
but i would urge everyone don't look at the solution
at least try this for two hours
okay
then you can ask me on discord how to solve this
till then
do not take any hints
it is a very good problem
to understand comparator
indeed
any doubts
## [73:30]
or you can call it
share the notes
guys
this time
make sure
i've added almost
more than 10 problems
from f till s
so make sure i'm compared to strong
with the topic
okay okay
notes
next class topic
so next class we'll do quick sort
uh
and some sorting theory
contest
yes
contest
let's discuss that as well
## [74:00]
last time
that we'll do the contest on monday
monday that is first
june
from
8 to 10
i think we've decided
or 9 to 11
we decided
there's a small problem
if you check discord
we have a super team
web 3 contest
scheduled at the same time
same time
so any suggestion from your side
what we should do
monday ke baat karayi monday se pehle karayi
## [74:30]
what will you recommend
so we have two options
so first i'll add the slavers
slavers would be
bit
bit then what we've done after bit
bit recursion backtracking
we can do on monday
## [75:00]
or we can do on
let's say we can do on minister
or there can be one more option
key let's move it to next monday
maybe at that is 8th june
with one extra topic
that is sorting
and this will be a good contest
this second one
guys what will you recommend
the first choice
## [75:30]
this should be something else
this is third thing
okay
so if you want the first thing
write yes
i'll just no
i'll do a poll
let's do a poll
let's do a poll
all right
so yes for instance
no for monday
## [76:00]
okay good
i think majority ones
on monday
that is the second one
so let's go with that
but next contest will be on monday
with this other slavers
right
let's cross this out
so we'll do this
with one more topic
okay any other doubts
any other concerns
where are some widely used convention
convection
what is conviction
you're asking convention
transfer of heat
## [76:30]
convention as a structure
you can just search for these things
he could code quality practices
what can be there
use camel case
give descriptive names
and all that stuff
passing by references
okay we can do reverse pairs
we can do reverse pairs
okay let's do
quickly do reverse pairs
## [77:00]
reverse pairs
okay so i'll just
bring an example
from the examples
reverse pairs
very bad example
this is really good
let's take this one
two four three five one
okay at this time
we have to count
reverse pairs
they are i less than j
and a of i
is bigger than twice
of a of j
yes
these many pairs
we have to count
so again
the same way we'll do this
## [77:30]
can everyone solve this
in order n squared time
yes or no
can everyone write n squared code for this
yes
now the goal is to solve this in
something less than n squared
probably n log n time
we've done this already for
counter inversions
where this two was not there
we solved this earlier as well
let's see how we can solve this problem
we can use the same method
to solve this problem
how we can do that
so we have this big array
so divide this array into two equal halves
so two four three
we will have five one here
## [78:00]
guys do we have any reverse pair
in the first array
that you have reverse pair
here
check
yes or no
any reverse pair in the first part
no there is no reverse pair in the first half
okay now we have counted all the reverse pairs in the second half
so here we will have 0 reverse pairs
we have got 0 reverse pairs here
## [78:30]
any reverse pair here
any reverse pair in the second half
yes or no
yes we have one reverse pair in the second half
that is this
five and one ka pair
now we have counted all the reverse pairs in the
halves individually
we have two reverse pairs in the second half
then we have two reverse pairs in the second half
and we have two reverse pairs in the second half
and we have two reverse pairs in the second half
and we have two pairs in the second half
and we have two pairs in the second half
## [79:00]
and we have two pairs in the second half
and we have two pairs in the second half
and we have two pairs in the second half
and we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
so we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
so we have two pairs in the second half
so we have two pairs in the second half
and then we have two pairs in the second half
so we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
so we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
## [79:30]
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
## [80:00]
and then we have two pairs in the second half
and then we have two pairs in the second half
and then we have two pairs in the second half
okay
in the merge function
in the merge function there are two things now
merge a l r
there are two things
one is the counting part
and then the merge logic
everyone can write the merge logic here
so i will start from the mid
i will start from the mid
and then merge
## [80:30]
i will start from l
j will start from mid plus one
same looks exactly
normal merge that we write
and then copy
from temp to a
from temp to a
yes
yes
yes
yes
now
the counting part is remaining
let's figure out the counting part
## [81:00]
so to the counting part
we can put two pointers
we can put two pointers
we can put two pointers
we can put two pointers
and merge
we can put two pairs
and merge
we can put two pairs
and merge
we can put two pairs
and merge
we can put two pairs
okay
z
## [81:30]
okay
so can we say
so can we say
so can this be a reverse pair for five
so can this be a reverse pair for five
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
## [82:00]
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
so can we move this pointer forward from here
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
yes or no?
is this three, one a reverse pair?
yes or no?
## [82:30]
is this three, one a reverse pair?
is this one a reverse pair?
yes or no?
is this one a reverse pair?
yes or no?
yes or no?
so for this one
so for this one
is this three, two a reverse pair?
yes or no?
yes or no?
yes or no?
yes or no?
just move this forward. So point is, jabh bhi aapko eek reverse pair mil raha hai, yasai yaha par aapko mila eek reverse pair 3, 2. So all these will be the reverse pairs for this one.
## [83:00]
So this will show you the code, this is not that difficult, not an inventory, simple dhek liathe hai kuch.
Yhe merge kare raha hai, doesn't look good.
It was get the idea ki yam kab kar rahe hai counting.
Sir why 2, 1 is not a reverse pair, because if you look at the problem it says,
## [83:30]
"Ager yaha par 2 hai, or yaha one hai, is 2 more than 2?"
Yes sir, no.
It is not a reverse pair.
Sir can we solve lead code with recursion? No sir, you don't need recursion for that.
It's a simple observation based problem.
Aap on the loop se bhi saka kare saak kya recursion ki need nahi hausme hai.
Yes correct.
Something like this.
I'll share the code if needed.
I'll share the code if needed.
Well the point is ki, aap counting part is,
wohh alert se pahle karelo.
Merge mat kareho aap.
Merge waarnaganda last name.
## [84:00]
I'll see if we have a simpler code.
Maybe I can open one of the submissions.
Give me a second.
Can you guys see this code?
## [84:30]
Can you guys see this code?
Dekho, yaha par kya hor rahe?
We have a normal merge sort here.
Chik hai.
Counting kare hai duno jaga par.
Simple merge logic here, joh merge karte hai normally.
Then the counting part here.
As is their counting.
So not that difficult now, just give it a try.
Isse easily solve ho jayega.
Okay.
Any other doubts?
## [85:00]
What is 2LL?
So LL 2 is the normal region.
LL means long long.
LL means long long.
LL means long long.
Yes.
So in the inversion pair,
or in the count inversions,
we can do the same thing here itself.
Do the same thing here itself.
Because waha par, kyunki one tha na.
To merge and counting were kind of together.
We have to count this separately.
We have to count this separately.
If it was something k.
Let's put a k here instead of 2.
Asahi karna ho ga ho.
Let's put a k instead of 2 here.
## [85:30]
This is not n square.
If you remember what we were doing is.
We're applying two pointers here.
We're going to use a glue.
I'll write this code.
Let's write this code together.
Okay.
I'll keep two pointers.
Okay.
I'll keep two pointers.
1 at L.
J at mid plus.
Okay.
I'll keep two pointers.
1 at L.
J at mid plus.
Okay.
I'll write a value.
While all of them exist.
While I is less than equal to.
Mid.
And J is less than equal to.
.
I'll write a value.
While all of them exist.
While I is less than equal to.
Mid.
## [86:00]
And J is less than equal to.
Okay.
I'll keep two pointers.
1 at L.
J at mid plus.
Okay.
I'll write a value.
While all of them exist.
While I is less than equal to.
Mid.
And J is less than equal to.
Okay.
I'll write a value.
While all of them exist.
While I is less than equal to.
Mid.
And J is less than equal to.
And J is less than equal to.
R.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
## [86:30]
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
## [87:00]
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
Now what do we have to check here.
## [87:30]
Make sure you keep working hard.
The care goes healthy so let me know.
All right.
Bye bye. Good night. Take care.
