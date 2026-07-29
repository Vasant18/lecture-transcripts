# Week 17 - DSA | Recursion - II | 07/05/2026

## [00:00]
Hello, Hello, good evening everyone, how's everyone doing?
Hi Shubham, Hi Nurag.
We are saying, sir, can we have classes twice a week?
Yes, sir.
So this Sunday, we'll have a class.
We'll start with backpacking from Sunday.
So can you please send some more problems on previous topic?
## [00:30]
Sorry, have you completed additional problems?
We already have additional problems on dsi.kira.dev.
If you have solved that as well, then let me know.
Uh, finally saying, sir, can you please send last class notes?
So you can find everything at this link.
I've shared a link in the chat.
You can always use that.
Right.
Friday coming.
Yes.
Finally, weekend is there guys.
One more day to go.
So great.
Can anyone hear me properly?
Is everything fine?
## [01:00]
Yes.
Shall we start?
Yes.
I'm using the standing desk.
I'm standing.
Congrats, sir.
Congrats.
Contest on weekend, please.
So that will be the contest for time.
Contest next contest will be towards the end of this month.
So we can do the same thing we can do on weekends as well.
All right.
Let me share my screen and can start.
All right.
Can you guys see my screen?
Can everyone see this recursion?
## [01:30]
Let me just present it.
Oh, just a second.
All right.
Yes.
Visible.
Great.
So let's discuss what we have learned already in the previous class.
So in the previous class, what we have done, we started with the recursion.
Right?
What was recursion?
What was recursion?
Recursion was function calling itself.
A function was calling itself.
Right?
So a function used to call it itself infinite times or for some finite times.
Infinite or finite days?
Finite times.
Right?
## [02:00]
So this is a Google example.
So it is not the complete definition.
Complete definition is function calling itself with a smaller input till a stopping point.
It kept on getting smaller and smaller.
And eventually we stopped.
Eventually we stopped there.
Correct?
Okay.
Then we discussed three golden rules to solve any recursive problem.
Okay?
So just quickly go through these three rules.
What are the three rules?
What are the rules?
Once we have given the responsibility, second step is that you break the bigger problem into smaller problem recursively.
So break it down recursively.
And we have to believe, trust, have a leap of faith that it will work in smaller input.
## [02:30]
What do we mean by smaller input here?
We mean n minus 1, n by 2, n minus 2.
The value of n is decreasing.
And last step, you have to figure out the basic scheme.
Then we have solved some problems also.
We have solved print decreasing end to one, print increasing, print zigzag, print number and reverse.
So these are the printing problems.
Yes.
Then we have solved some problems on returning answers.
Let's say we have used recursion to find factorial, sum 1 to n, x raised to par n, sum of digits and Fibonacci as well.
So we have solved few problems on recursion.
Has everyone completed this assignment on code forces?
## [03:00]
Yes or no?
Done?
Amazing guys.
Amazing.
Okay.
So we will be moving forward formally.
We will be learning new things around.
So today's plan is that we will see how we can apply recursion on array-based problems.
How we can combine arrays with recursion.
And we will solve a miscellaneous problem that is tower of noise.
Super interesting.
You will see the real power of recursion in this problem.
Alright.
So let's start with our first problem guys.
Let's start with our first problem.
First problem is that given an array, given an array, our task is to write a function that will print this array in reverse order.
## [03:30]
Print this array in reverse order.
I know we can do this with loops very, very easily.
I know you can take input and then you can just write a loop starting from n minus 1 till 0.
But guys, our goal is to learn recursion.
Our goal is to master recursion.
So the challenge is that we have to solve this recursively without using any loop.
So where we can use loops?
So first step is you will take input of this.
You will take input of this array.
So what you can do in the main function, you can create, you can take input.
Then you can write C in C plus plus, I think, but most of you guys understand what I'm trying to write.
## [04:00]
Then you're creating an array of size n.
Then you will take the input.
Now once the input part is done, after this part, you are not allowed to use any loop.
You have to write a function, let's say print, print array in reverse.
So this is a very verbose name.
I'll just call it F for now.
I'll just call it F so that we understand better.
So we'll have to write a function F that will take this array as a parameter and n as the parameter.
And this function must be recursive.
## [04:30]
This must be recursive.
And this task kya hooga?
To print the array in reverse order.
In reverse order.
Thick in?
Chalo.
Is every event created here kya hameh ab karna kya hai?
Is it gonna find all the initial steps?
Kya hameh n eo rameh array input lhe liya.
Now next task is we have to write a function F
joh ki recursive hooga and has to print the array in reverse order.
Print the array in reverse order.
Thick in?
Chalo.
Let's start with those three rules ki how we can solve a recursive problem.
Thick in?
So we have to write a function F.
So this function ka kya?
## [05:00]
Kya hameh is to print, work is to print right.
So the function ka return type hai.
Voh kya hoana chahi?
Agar yas ira printing krayega.
What should be the return type of this function?
Can you tell me?
Yes it should be void.
Perfect.
It should be void.
So function will be of type void.
So void F.
Chik hai?
So we will receive an array and its size.
And its size.
Achcha.
Ab is ke responsibility kya?
Ye function ek array input me lhe ta hai.
Of size N.
Array A.
Of size N.
And print that in reverse order.
## [05:30]
Yeh is ka responsibility hai.
Okay.
Let's take an example and then we will try to write this function.
Okay.
Let's say we have an array like this.
We have an array like 10, 20, 30, 40 and 50.
Let's say we have an array like this.
Abhi is array ka size kitna hai?
Size is 5.
Size of this array is 5.
Right?
Perfect.
Okay.
Yes.
If we have to print this array in reverse order.
Sab se phehle.
Kon se term print honi chahi hai?
At the first place.
Which term should get printed?
Is it 10 or is it 50?
Pahle kon print hona chahi hai.
50 right?
50.
So if I say you have an array given.
You have an array.
## [06:00]
And you have N.
So where this last term will be located?
Where this last term will be located?
At which index?
Kaan par ho ga last index is ka?
Yes.
It will be at N minus 1.
So kenya say, jo hamko ye given hai.
First line should be that you should print, you should print A of N minus 1.
You should print A of N minus 1.
This is the first step that we should do.
Ki aap jo last element hai.
Usko as it is print gara hai.
Thik hai?
Everyone agrees to this point?
Because you print this in reverse order.
Thik hai.
Now, once we print this.
## [06:30]
Once we print this 50.
Uske baad problem kya bache ki?
Uske baad problem kya bache ki?
I think this part is already done.
Ye part already covered ho chuk hai.
Already covered, right?
Now remaining problem is.
Remaining problem is.
This array, right?
Remaining problem is this array.
Now we have to print this white box.
This white box in reverse order.
Now we have to print this white part in reverse order.
Say ye.
So, can we say it is the same array?
It is the same array A.
But now it is of size N minus 1.
Pehle size 5 tha.
Ab size kya ho jayega?
Size now will be 4.
## [07:00]
New size will be 4.
So, I will say recursion do what?
I will call the recursion kiya array same.
But egg size kam ho gai.
Now what this line will do guys?
What this single line will do?
Ye line kya karegi?
This line will print the array.
Deku, phir se call ho ga.
So, it will print the array of size.
Size kitna ya hape?
N minus 1.
In reverse order.
So, yehaan par 40 print ho jayega apne ya.
Then 30.
Then 20.
Then 10.
So, this single function call will do the remaining job for us.
It will do the remaining job for us.
Thik hai?
And guys, when should we stop the recursion?
At which point we should stop the recursion?
Kya lakta hai?
## [07:30]
Yes, we can stop.
As soon as the size becomes 0.
As soon as the size of this array becomes 0.
So, if n becomes 0.
We'll just return.
We'll just return ki aur kuch karne ki nahi nahi.
Aur kuch karne ki nahi nahi nahi.
Thik hai?
Is everyone getting a bit of idea that what we are trying to do here?
Ki yaam ne kya kya?
Yeh first step kya ta?
That we print the last element.
50 print ho gaya.
Now, the same problem is there.
But for this input.
But for this input.
Tham nek is input daily face a function call get diya.
And recursively, this will get printed.
This will print.
Then through this function call,
yeh wala part we reverse my print ho gaya.
## [08:00]
So, 40, 30, 20, 10.
And eventually, n 0 ho gaya, we return.
So, this part is done.
This part is done.
Ki kya?
So, I'll do a quick dry run for you guys.
Let's do a small demo on Python Tutor as well.
Just for more clarity.
Okay.
So, we will create an array here.
That's, let's say, 10, 20, 30, 40, and 50.
Right?
Ki kya?
Then I'll say, I'll call the function if I'll pass this array.
And pass value 5T.
Abhi, this array may 5 elements.
Great.
Let's hash and include.
So, some of the bits also we can add.
## [08:30]
We have standard stuff.
Then we write the function, that is the main learning thing here, that we receive an array
A and N.
So, task of this function is to print array A of size N in reverse order.
All right.
So, first step is that we print the last element.
As it is completed, next part would be to call the same function for the remaining array.
That is A of N minus 1.
And we stop when N becomes 0.
When N becomes 0.
## [09:00]
All right.
Ki kya?
Let's try to execute this.
Let's try to execute this.
Okay.
So, we start from here.
So, this is the array in the main function.
Perfect.
Then we call function F.
Ki kya?
So, in function F, abhi N initially 5.
That means we are working on this complete array.
Sahi?
Very nice.
Then, we print last element A of N minus 1.
Who kitna hai?
That is 50 right now.
So, 50 gets printed on the screen.
Amazing.
Ki kya?
Yeah, but sab badi hai.
Next step pe kya ho ga?
Ab same function koa ho jai ga phir se.
But for this input.
## [09:30]
But for this input.
Chik hai.
Great.
Now, N has become 4.
Ab in this case me kya ho ga?
Abhi 4 is not 0.
We come here.
We print this last element.
That is 40.
So, 40 gets printed.
Amazing.
Now, again we call the same function.
But for the smaller array.
So, array kya ho jai ga?
Array will become this.
This part.
Till 30.
Then we print this 30.
Great.
Now, we call function for the smaller input.
So, array kya ho jai ga ma na?
Till 1020.
Now, this will print 20.
Great.
Now, it will call function for size 1.
Abh, that is just 10.
Abh, that is just 10.
## [10:00]
Chik hai?
We come here.
We print this 10 here.
Amazing.
Now, we call f again for size 0.
So, the point n 0 ho chuka last night.
That means array has become empty.
Array has become empty.
Jaha pa yam abhi game khele ra hai.
Jaha pa yam play kar ra hai na.
The area of concern.
N 0 hai.
So, we return from here.
We come back to N equal to 1.
So, vaha pe I think side less execute ho chuk hi hai.
We return from here.
Chik hai?
Then, 2k lia bhi sub kus execute ho chuk hi.
We return from here.
3k lia all done, we return.
4k lia all done, we return.
5k lia bhi all done, we return.
We come back to main function.
And the array has been printed for us in the reverse order.
## [10:30]
In the reverse order.
Chik hai?
Is this somewhat making sense to everyone?
That how this code is working?
That how this code is working?
Yes?
So, chachi, you can think it like this.
Actually, may, kabhi bhi deko.
Aap this code.
Just look at this code, right?
Chik hai, the array created ho hai.
Woh kabhi bhi change nha ho hai.
Array remains exactly the same.
Hum kya bol rahein?
Initially,
our area that we are playing on,
that we are concerned on this,
ki pehle 5 elements ka hum viye maan rahein.
Chik hai?
Here we are just printing first of all the last element.
## [11:00]
Chik hai?
Next call pe,
array change nha hi ho ga.
But, we will be playing on this area.
Tell these 4 elements.
Yaha pe n ki value ka ma ho rehi hai.
So, n pehle 4 tha.
n then 3 ban jayega.
n 2 ban jayega.
Sorry, n will start from 5.
Ki pehle 5 elements tha.
Then 4 elements tha.
Then 3 elements ba cha hai.
Then 2 elements ba cha hai.
Then 1 element ba cha hai.
And eventually we have 0 elements.
Chik hai?
Array is not changing.
This array in the code is not changing.
But in our brain logically what we are saying,
kiya pehle humvara array ye tha.
Full array.
Then what we did,
we are focusing on this part.
Then we are focusing upon this part.
So, eventually,
because of this n,
## [11:30]
it is kind of getting smaller.
It is kind of getting smaller.
And eventually it becomes of size 0.
It becomes of size 0.
Chik hai?
So, which line of code is the faith or trust part?
So, okay.
Let's see.
We have 3 lines in this code, right?
So, this n equal to 0.
What is this?
This is the stopping point or the base case.
So, yaya maara stopping point yaya base case hai, right?
So, I'll just write.
This thing is the stopping condition yafir.
Base case we can say.
## [12:00]
Chik hai?
What is this line?
What is the next line?
It is printing ourself, right?
This is the work we are doing.
This is the work done by us.
Chik hai?
And the last line is the work done by recursion.
Chik hai?
So, out of these 3 lines guys,
humvara faith kaha pehona chahi hai?
Pehle toh bhi surely no kiya here toh return kar jayega.
This ho toh bhi surely no kiya print ho jayega last element.
Doh yeh nahi last line hai bari.
## [12:30]
Humvara faith yaha pehona chahi hai.
Khi yaar yeh function call work karegi.
Do not imagine it like here pehle n equal to 5k leh call hua.
Thir over 4 o call karega.
Then 4, 3 o call karega.
Then 3, 2 go.
Actually yaya base step hooga.
That is the fact.
But how to think it is,
Khi pehle aap nai isko print kia.
You print the last element.
You just print the last element.
Kik hai?
Khi yaap yeh function call kare hooghe.
Just think of it like one single step.
Ki ek single step me.
Humvara liye black.
Matlab humvara liye kya honi wala hai maapad.
Ki aray melega.
Off size n minus 1.
Ye function na kaam kai hai?
Toh print elements in reverse order.
So it will get this input.
So woha apna kaam yewala kar deega.
Woha apna kaam yewala kar deega.
## [13:00]
Right?
We have to have a faith here.
We have to have a faith here.
At this particular point.
Okay?
Do not worry.
Agar sense ni bada hain.
Do not worry.
We will solve more problems.
It will become clear with time.
But what about some of that intuition ki how this is working?
Yes?
So you are saying it is unnecessary.
Yes, I agree.
It is unnecessary.
But to move to the hard problems.
But we should know na some easy problems also.
Right?
We should know na some easy problems also.
Should the bringing condition be n equal to 0 or n less than 0?
So Harish, if you look in this code carefully.
## [13:30]
I am not playing on indices.
This n is not the index.
This n is the size of the array.
So pahele ka size n tha.
Pahele it was 5.
Size 5 tha.
Then size 4 ho gaya.
Then size 3 ho gaya.
Size became 2.
Size became 1.
Size became 0.
We stopped.
I am not playing on the last index.
I am playing on the size.
Wo size zire zire kam ra hai.
Size zire zire kam ra hai.
That's why it is equal to 0 not less than 0.
Agar I would have kept index here.
Toh I agree then yahan par less than 0 aata.
Okay?
Cool.
Okay?
This is kind of tricky.
But with get clear and more easy bit time.
## [14:00]
Okay?
It will get clear and easier bit time.
Do not worry.
Chalo.
Let's move ahead.
This next question is that now we have to print this array.
In the actual order.
Jiasa array given me bese hi print karna hai.
But with recursion.
But with recursion.
Chik hai.
Chalo.
Let's discuss how we can solve this problem recursively.
So I think step muster ko clear ho ga.
That first we have to take input like this.
Aap input loge hai.
Right?
And then you will call this function f.
Is bar.
The function we have to write.
Us ki responsibility kya rhegi.
Us ki responsibility rhegi.
Here we receive an array.
## [14:30]
A of size n.
And if function kya garega.
It will print.
The array elements in order.
Jo bhi normal order.
Elements print ho jayengi.
Woh print ho jayengi.
Okay.
Chik hai.
Now let's take the same array.
Let's take the same array.
Alright.
Let's say we have this array.
Yes.
Initially n is 5.
Initially n is 5.
N 0 mein 5 ho ga.
Okay.
Now.
N is 5.
Right?
So what we have to print guys.
We have to print 10, 20, 30, 40 and eventually 50.
## [15:00]
Yeh mara output hoana chahiye.
Yeh mara output hoana chahiye.
Correct?
Correct?
So this should be the output of the full array.
Yes.
If I ask you.
Ke rather array ka size ek kam hota.
If it was 4.
Until this point.
Is case mein kyaan sar aata?
Let's say even if we had 50 here.
But we can ignore that.
This element can be ignored for now.
Ki hai bhi tabhi varhani padata.
Okay.
In this case if n is 4.
How many elements should get printed?
4 elements.
In which order?
This.
10, 20, 30, 40.
Yes.
Now if you focus on this part.
If you focus on this part.
## [15:30]
Yeh part kya hai?
This is same as this part.
Yes.
So can I say this red box is same as singh f a n minus 1.
Ki print n minus 1 elements of the array in the normal order.
Can we say first you have to print the array elements.
First n minus 1 elements of the array in the normal order.
Jab wo print ho jate hai.
Jab wo print ho jayenge.
Then you just have to print the last element that is 50.
That is 50.
That's it.
Did everyone understood this idea?
Ki mene f of n tha maare paas.
## [16:00]
F of a o n tha.
How did I convert this to f of a n minus 1?
If it was this.
Then the result would have been this part.
Result us case mein yeh hota maara.
So you can replace this part with just one call that is f of a n minus 1.
So agar yeh print ho jayega.
Then I just have to print the last element at the end.
And again we can stop as soon as the n becomes 0.
We can stop as soon as n becomes 0.
Ki thoda both samaj jah rahe ki what we are trying to do here.
Again puth similar kaam hi kar rahe hain.
We are trying to break down the bigger problem into the smaller problem of the same type.
Chi kai?
We are having a leap of faith kiya.
## [16:30]
Yeh toh kaa work karega.
Yeh apna work karega sahi say.
Then we just have to print this last element and we are done.
And we are done.
Chi kai?
Okay.
Let's dry run this as well.
What we have changed?
Only this.
We have just swapped these two lines.
We have just swapped these two lines.
Yes.
So let's just make this change here.
Guys, if you are able to relate.
This is very similar to the problems we have already solved.
Like print n to 1, print 1 to 1.
Am ko similar game hi haa par khilhna cha rahe hain.
But now with arrays.
Now with arrays.
Chi kai?
All right.
So I'll just move this line up.
## [17:00]
It's a task here to print array in the given order.
In the given order.
Let's dry run this.
Let's visualize this.
So now we have this array of size 5.
But here.
Toh function ispe call hua, fpe call hua.
Of a size 5.
Great.
Ach, abhi n ki value 5 hai 0 nahi hai.
So under ae ga here haa par.
Okay.
Ab.
Call hua ne wala hai.
F of kind of 4 pe.
F of 4 pe.
Yes.
And yeh 5 wait karayega until this call gets completed.
Until this call gets completed.
Thik hai.
So let's see ya haa par kya hooga.
## [17:30]
So bina isco call karekin just.
How I can imagine it is kya.
E call hooghi.
Iska task kya function ka.
Jo bhi array milega.
Jo bhi size milega.
Aap us array ko print kya.
You can just imagine yeh kya karega.
It will just print all these elements.
Thik hai.
And eventually we'll print 50.
Eventually we'll print 50 here.
But dhekhte actually meh kya hoora hooga.
So we call.
Make a call to this 4.
Aamne 4 call kiya.
Thik hai.
Aap humara array yeh ban to ga.
Thik hai bolega aap call karo f of 3 ko.
f of 2 toh mazda haaari focus aap kis array pere.
On this part.
On this part.
Yaha focus hai humara.
Then it will say call f of 2.
3 pa raya haa.
## [18:00]
Yaha pe call karega f of 2 ko bo.
So humara focus kis region pere.
Focus on this region.
Great.
Now.
Yeh call karega 1 ko.
Thumara focus kaha par hooga.
Only on this one single element.
Only on this single element.
This will now call.
So 1 tak pohunch kaya.
This will now call f of 0.
Thik hai.
0 pa r kya hooga eventually.
0 pa you return.
0 pa you return.
Great.
You come back to 1.
Now finally.
Jho element index 0 pa hooga.
Woh print ho jayega.
So 10 gets printed.
10 gets printed.
## [18:30]
Sahih hai?
Now again.
The array of size.
Size of the array is 2.
10 print ho chuk hai.
Now we'll print 20.
Now we'll print 20.
20 gets printed.
Great.
Now again we go back to 3.
3 where pohunch kaya.
3 nne ga bol achcha.
You don't have print ho chuk hai.
Now we can finally print this 30.
You can finally print this 30.
30 gets printed.
We again go back to 4 now.
Pehle element ho chuk hai.
Now you can print 40.
Now you can print 40.
Great.
You go back.
N5 ho ga baapis.
You have printed 4 elements.
Guys.
Kaya isne same kaam ki.
Jho man imagine kiya tha.
This will take these 4 elements in the input.
And print that.
Hamara fits.
Achya sa hakam gar rahe.
It is working perfectly fine.
We finally now print the last element.
## [19:00]
And we are done.
Is this code making sense to everyone.
That how this is working.
That how this is working.
It's kind of similar to print n to 1, print n to n.
But tho ta samasla pa mne array invalve ardiyavas.
Yes.
Sahiyeh?
All good.
So playing with arrays.
Using recursion is very simple.
Life will become very easy.
Abhi shura mas ho ta flak sata.
But trust me.
Eventually this will become easy.
And you will thank your future self.
Ki bai achsa ho mani kiya tha ye.
Thik hai.
So let's move forward.
We have printed array in reverse.
We have printed array normally.
## [19:30]
Now.
This next task.
Is to find the minimum element of the array.
So you will receive an array.
This case mein the minimum element is minus 3.
Minimum element is minus 3.
You have to find the minimum element of the array.
Ye task camera.
Thik hai.
So let's see.
How we can find the minimum element of the array.
Ab.
Yaha par ab minimum element ko
So print karo ge in the function.
Or aap ek value return karo ge.
What would you do?
What will you do?
So let's see.
Ye maara main function same hai.
Now you will say.
Ye f function.
Is given array mein minimum find karo.
## [20:00]
So jo bhi minimum hae ga.
We will print that.
We will print that.
We will print that minimum.
We will print that minimum.
Thik hai.
So iska kuch return type ho na chahi.
Minimum ka.
So iska return type kya ho guys.
In this case.
Return type would be.
Integer.
Return type would be integer.
Thik hai.
Thik hai.
So we will say int f.
Thik hai.
Okay.
All right.
So let's start giving the responsibility.
Ye function ka kam ka hai.
So the task.
Aar responsibility to this function is to.
Yeh aap ko ek array mile ga.
A of size n.
And you have to find the minimum element.
You have to find the minimum element.
## [20:30]
Thik hai.
To find the minimum element.
Okay.
Let's take an array for an example.
Let's say the array is.
10, 20,
minus 4,
7,
15.
Thik hai.
In this case
n is 5.
Initially n is 5.
Right.
Thik hai.
Now.
His simplest step is.
Try to relate the problem with n minus 1.
Try to relate the problem with n minus 1.
So agar hainko maal loo.
Is array ka minimum chahiye.
Agar hainko is array ka minimum chahiye.
What else say?
I'll ask recursion.
Ki aap e kaam karo ya?
Aap mojhe na.
Is part ka minimum la ke de to.
## [21:00]
I'll ask recursion.
I'll ask recursion.
And small answer.
Ki aap mojhe.
Pahalye n minus 1 elements ka minimum lagar ke de to.
So.
Is part ka minimum kitna hooga?
## [21:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [22:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [22:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [23:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [23:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [24:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [24:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [25:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [25:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [26:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [26:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [27:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [27:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [28:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [28:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [29:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [29:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [30:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [30:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [31:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [31:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [32:00]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
## [32:30]
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Is part ka minimum kitna hooga?
Okay, let's take an array for an example.
Let's say the array is 10, 20, -4, 7, 15.
Okay?
In this case, n is 5.
## [33:00]
Initially, n is 5.
Right?
Okay?
Now, the simplest tip is try to relate the problem with n-1.
Try to relate the problem with n-1.
So, agar angko maal lo,
is array ka minimum chahiye.
Agar angko is array ka minimum chahiye.
What I'll say?
I'll ask recursion.
I'll ask recursion.
I'll ask recursion.
I'll ask recursion.
In small answer.
I'll ask recursion.
I'll ask recursion.
I'll ask recursion.
And small answer.
I'll ask recursion.
I'll ask recursion.
And small answer.
So, this part ka minimum kitna hooga?
Will be minus 4?
It will be minus 4.
## [33:30]
I have to keep a faith,
that your line work karegi.
I have to keep a faith,
that your line work karegi.
I'll ask recursion.
And small answer.
You will get this small answer.
Okay?
It's provided that you have this part ka minimum chukai hai.
You already have the minimum of this part.
Then how you can find the overall minimum of the given array?
How can you find the overall minimum of the given array?
Yaha pya kya check kare hoogay?
So, can I just return the small answer?
Kya hamesha small answer?
## [34:00]
Here mahaar answer hooga?
It is possible na ki rates se yaha pya agar.
For example, if we had minus 100 air.
So we should compare ki yaha kya minimum mila versus yaha kya limit pada hooga?
Jho donohon se chota hooga,
woh jjeet jaega, right?
That will be the overall minimum.
So, can I say?
My answer?
My answer will be minimum of
jho humko yahaan se mila true recursion.
This is the minimum of
first n minus 1 elements.
Is part minimum hae mil jaega.
Just compare it with the last element.
This is minus 100.
And jho bhi donohon se chota hooga,
that will be returned.
That will be returned.
How many people are clear with this?
How many people are clear with this?
That how this will be working?
## [34:30]
Yes or no?
I will do a quick poll.
Let me know if it is clear or not.
Okay.
Great, I think.
Okay.
Amazing.
Most of it are clear already.
90 minutes clear.
That's good.
Okay.
How will you, how to use minimum?
Okay.
So repeat please.
How will you sing minimum?
I will not sing it.
Why would I sing it?
Bad audio.
Okay.
I will take a pause for a minute.
Guys, is everything fine?
Audio, video, screen sharing.
Yes, everything fine.
Okay.
That's good.
That's good.
Okay.
So I will repeat quickly once again.
So we have to find minimum of the entire array.
## [35:00]
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
So we have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
We have to find minimum of the entire array.
Please give us the minimum of this first part.
Till n-1 part.
If we already have minimum of the entire array.
If we already have minimum of the entire array.
Then we just have to compare this last element.
With this whole minimum.
So what?
Out of these two.
That will be our answer.
That will be our answer.
That will be our answer.
That will be written here.
## [35:30]
You find the small answer.
Recursion.
Once you have that.
Just compare.
The small answer.
It will be minus four.
You have minus four with you.
By leap of faith.
Recursion.
Once you have that.
Now just compare.
This minus four with this last element.
The small answer.
And we are done.
And we are done.
Last step.
Last step.
Last step is to write the base case.
Last step is to write the base case.
Okay.
Guys.
When do we stop here?
When do we stop here?
We have seen generally we are stopping when n becomes 0.
When n becomes 0.
When n becomes 0.
Okay.
## [36:00]
Guys tell me.
If the array is empty.
Then what will be the minimum?
What will be the minimum?
What will you return in this case?
If the array is empty.
If the array is empty.
Then what will be the minimum?
What will you return in this case?
If the array is empty.
Then what will be our minimum?
You will return none.
Nothing.
You have to return an integer.
So return an integer.
First way is that you do not stop at 0.
Let's stop at 1.
Let's stop at 1.
If the array is empty.
If the array is empty.
Then what will be the minimum?
If the array is empty.
Then what will be the minimum?
Then what will be the minimum?
What will you return in this case?
If the array is empty?
Then what will be our minimum?
## [36:30]
You will return none.
Nothing.
If the array just has only one element.
Then what is the minimum element?
The number itself.
The number itself.
If the array is empty.
If the array is empty.
If the array is empty.
If the array is empty.
If the array is empty.
Then what will be the minimum?
If the array is empty.
If the array is empty.
If the array is empty.
Then what will be the minimum?
If the array is empty.
Then what will be the minimum?
The number itself.
If the array is empty.
If the array is empty.
If the array is empty.
If the array is empty.
If the array is empty.
If the array is empty.
Then what will be the minimum?
If the array is empty.
## [37:00]
If the array is empty.
Stop at zero.
If you want to stop at zero only.
Then.
Now the challenging part is.
What will your return here?
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
You will return here.
Think about it.
Should I return here?
Should I return here?
So I will discuss here.
Can we return here?
Can we return here?
Can we return here?
Can we return int max?
Can we return int minimum?
What do you think?
Yes.
If we are finding the minimum.
The most accurate would be int max.
It would be int max.
## [37:30]
It would be int max.
Now the question is.
Why int max?
Can anyone explain?
Int max accurate.
And zero int min.
Me kya dikka to hoi.
Let's see.
How many of you.
If you have.
Clarity on this.
Yes.
Cause you want to find minimum.
Right?
Okay.
Imagine.
Guys.
Like we have an array like this.
Array is minus 1, minus 2, minus 3.
Okay.
If you return 0 from here.
So.
Correct.
Sorry.
Let's take all positives.
Okay.
Let's say we have an array like this.
Okay.
Let's say we have an array like this.
Okay.
## [38:00]
Let's say we have an array like this.
Okay.
Let's say we have an array like this.
Okay.
Let's say we have an array like this.
Okay.
Okay.
Let's say we have an array like this.
Okay.
Okay.
Let's say we have an array like this.
Okay.
Okay.
Let's say we have an array like this.
Okay.
Let's say we have an array like this.
Okay.
So we have an array like this.
Okay.
So we have an array like this.
So we have an array like this.
Okay.
So we have an array like this.
So we have an array like this.
Okay.
So we have an array like this.
So we have an array like this.
Okay.
So we have an array like this.
Okay.
## [38:30]
So we have an array like this.
Okay.
So we have an array like this.
Okay.
So we have an array like this.
Okay.
So we have an array like this.
Okay.
So we have an array like this.
Okay.
So we have an array like this.
So we have an array like this.
Okay.
So we have an array like this.
Okay.
Similarly, if you return int minimum.
If you return int minimum.
So it is the smallest element we can take.
So what if we return int max?
What if we return int max?
Good thing about int max is.
Let's say number x.
## [39:00]
Okay.
If we take minimum of that number with int max.
Who will win?
Who will win?
Always x will win.
But if you take let's say.
Minimum of x with 0.
Here.
We are not sure who will win.
Depends on the value of x.
If we take minimum of x with int min.
Here always int min will win.
Okay.
Here.
So out of these three.
The most accurate is.
Most accurate is this third part.
You return int max.
You return int max from here.
Okay.
Do not worry.
You can just use this method also.
Here we say.
There is no problem with this method.
Okay.
But that's also good.
## [39:30]
Alright.
Is everyone here with the first part?
Yes.
The first part.
Yes.
Small answer part.
I'll explain.
Again.
But that's also good. All right. Is everyone care about the first part? The first part. Yes.
Small answer part. I'll explain. Again explain. So, last part. Let's see. So, this time we're finding minimum. So, we will receive an array of size n.
## [40:00]
Then, this person's task. To return or to find the minimum element. Now, we have to find minimum of the entire array. Yes.
So, we'll ask recursion. You can do this part. You can do this part. So, I'll say my small answer is f of a n-1.
So, we have the minimum of this blue part already. Now, what will be the minimum of the entire array?
## [40:30]
That will be the new minimum. So, I'll say my answer will be the minimum of this small answer.
And this last element. That is. That is yet to be considered. So, a of n-1. Okay. Last element a of n-1.
So, we say this is the answer. This is the answer. And when do we stop? We say, agar array me a k element bachay.
That number itself is the answer. That itself is the answer. Okay. Chala. Let's quickly drive on this.
Let's take a different example. Let's take 10, 4, minus 3, 2, and 1. Let's take this example.
## [41:00]
So, in this example, the minimum element is negative 3, negative 3. So, let's see, ki woh milta hai, nahi milta hai. Let's run this.
Okay. So, initially, abhi n ki value 5 hai. n is 5. So, abhi bantou nahi hai. We are not on base case. So, necce move karo.
So, what do we say here? We ask recursion ki, aap kya karo? In, sabka minimum leker kya a jao. Okay. So, if I wait karo ga until you have this minimum.
Okay. Now, your n becomes 4. That means, hum kya karo raha hai, abhi is array pe work karo raha hai. Okay. Recursion will say, yaha par kya hooga?
## [41:30]
We will say, acha aphe kya karo. You find the minimum of this part. Of the first three elements. Aap iska minimum leker kya a jao. Okay. So, we again make a call.
Now, we are working upon three elements. Yaha par kya hooga, we will say ki, aap kya karo? Jho first two elements hain. Aap uska minimum leker kya a jao.
Great. Now, n has become two. Two part kya hooga? Hoog aega, aap jho, aek element bacha hooga, aap is paart ka minimum leker kya a jao.
Aap is paart ka minimum leker kya a jao. Aap n ki value one ho chukhi hai. n is one, n is one. So, agar ek hi element array me hai. So, that itself is the minimum element. Great. So, return that.
## [42:00]
So, we return that. So, abh dikho, kya hooga yaha hain. For this two, small answer 10 already a chuka hai.
Is paart ka minimum 10 hai. Just compare, so, is paure ka minimum kya hooga? Is orange paart ka. 10 and 4 ka minimum, that will be 4.
So, we return from 4 from here. We return 4 from here. Now, we are working upon the array of size 3.
Us ke liye small answer 4 a chuka hai. It is 4 already. Now, we compare. Acha, yaan tak 4 aya. Compare it with minus 3.
Wohh puray answer hooga. In this case, minus 3 is smaller. So, that's minus 3 will win. And this array 4 ke liye. Small answer negative 3 a chuka hai. Now, we compare. This negative 3 with this 2.
## [42:30]
This case, this negative 3 is smaller. So, we return negative 3 to this array. So, when we return negative 3 to this array. Small answer is minimum of this part, minimum of this part, because negative 3 already a chuka hai. Just compare this with this one.
We compare this and overall return the answer.
Overall return the answer.
So, if we have to find minimum of the entire array, we will see regression.
## [43:00]
You will find minimum of first n minus 1 elements.
So, minimum a play hao.
So, minimum a play hao. Just compare it with the last element.
And, jho bhi chota hooga, wohh jit chahe ka. That will be our answer.
Chik.
Is everyone clear with this? That how this small answer is working? That how this small answer is working?
Yes, Abhishek.
You can avoid this small answer variable. I am just writing it for clarity.
Like clarity re ki, kya kar rahe hai? You can write the code like this also.
You can just write this part.
## [43:30]
Or even if you can remove this answer variable also, you can just write return also.
Like this.
So, minimum of first n minus 1 elements, comma, the last element.
Chik.
I am just writing it for clarity purposes.
Like clear re ki, yam karna kha chaare.
Okay.
You can adjust accordingly.
Okay.
Chik.
Yes, but I can relate why.
It is very hard to digest by looking until we do a drive-in.
So, in recursion, the most important thing is the test.
You have to think abstractly.
## [44:00]
You have to think abstractly.
You have to think in an abstract way.
Kya agar hamko pure array ka minimum chahiye.
So, what if?
I have to say that this minimum is already made of n minus 1 elements.
Using this, how will we find the overall answer?
Just compare this last element with this value, with this value.
And we are done.
Chik hai.
Chimindirali.
If I would have asked you.
If I would have asked you to find maximum element of the array.
If I would have asked you to find the maximum element of the array.
So, what will you change in this code?
## [44:30]
You have to find the maximum element.
You will say, "Achcha, small answer.
This will give us the maximum element of the first n minus 1 elements."
We will compare this max value with this last element.
And we get this thing from this small answer.
From this small answer.
So, we just say, small answer will be the max of the small answer, a of n minus 1.
Looks good?
Just change this min to max and we are done.
And we are done.
Similarly, if I would have asked you to find the sum of the array.
## [45:00]
If I would have asked you to find the sum of the array.
In that case,
You find the sum of first n minus 1 elements.
Yes.
If this sum has come, then we just have to add this last value into that.
So, we will say, our answer will be the small answer plus a of n minus 1.
## [45:30]
Correct?
And we are done.
Just change it.
So, you will break down.
Breakdown how to do this?
If we get it, using that value, how can we find the actual complete answer?
Why, why would you like it?
Okay.
Alright.
Is everyone clear with this?
Any doubts?
Up till this point?
You want to ask anything?
No doubt?
Okay.
Great.
## [46:00]
No doubt.
Amazing.
So, till now, we have covered the first set of problems.
We have covered the first set of problems.
We have covered the first set of problems.
Now, we know how we can print array in reverse.
How we can print array in the normal order.
How we can find min max sum of the array.
Okay?
We have done the first category of problems.
Now, let's work together on the next category of problems.
Okay?
So, now, the next problem is, next problem is, we will do this in the last.
Let's do this occurrences once first.
Okay.
First, in this problem, we are given two things.
First of all, the array and a target value x.
And a target value x.
So, for example, in this example, we have the array given is, the array given is, the
10, 20, 30, 20, 10.
Let's say we have this, right?
And the value of x, or the target, is equal to, 10, 20, 30, 20, 10.
Okay?
## [46:30]
We will do this in the last.
Let's do this occurrences once first.
Okay.
First, in this problem, we are given two things.
First of all, the array.
And a target value x.
And a target value x.
So, for example, in this example, we have, the array given is, 10, 20, 30, 20, 10.
Let's say we have this, right?
And the value of x, or the target, is equal to, 20.
Okay?
So, the problem says that, find the first occurrence of x.
## [47:00]
If x is the first position, or the index.
So, in this case, we know this index is 0.
Index 0, index 1, index 2, index 3, index 4.
So, in this case, what will be our answer?
20, on which index?
Index 1, right?
So, in this case, we know this index is 0.
Index 0, index 1, index 2, index 3, index 4.
So, in this case, what will be our answer?
20, on which index?
Index 1, right?
Okay?
It is also possible, ki 20.
Let's say this value was 2.
This value was 5.
## [47:30]
In this case, 20 was not found.
So, in this case, you return minus 1.
Here, we were not able to find 20 anywhere in the array.
We were not able to find 20 anywhere in the array.
Okay?
Is everyone clear with the problem statement?
Ki, what we have to solve now?
And what we have to solve?
Yes?
Okay.
Now, imagine recursion like your servant.
Here, we have to find first occurrence of x in this array.
Okay?
So, let's take this array itself.
So, we have to find the first occurrence of 20 in this array.
So, we have to find the first occurrence of 20 in this array.
So, we have to find the first occurrence of 20 in this array.
So, we have to find the first occurrence of 20 in this array.
So, we have to find the first occurrence of 20 in this array.
## [48:00]
So, we can ask recursion ki, yaaap e kaam kare yaar, aap 20 ki first occurrence leker ke aajau, in this n minus 1 elements, in the smaller portion of the array.
Okay.
Now, we trust recursion ki, yaap dekho, ki aap is part mein, us ki first occurrence leker ke aajau.
So, we can say, our small answer would be f a n minus 1.
So, wo kya karega?
It will bring this 20 ka index ki aajaga, 1.
So, it will bring this 1 for us.
First, aagar recursion, humara liye answer leke already a chuka hai.
## [48:30]
That is 1.
Kya, vahi yemara answer hooga?
Will that be our final answer yasur no?
Kya, 1 yasur no?
Yes.
So, we will say, in this case, return small answer.
But, kya, aysa hamesha hooga?
Let's verify.
What if, this value was 40 and we were trying to find the first occurrence of 40.
Hame yeh karna chaare hai.
Ab, basic recursion, aap kya karo, is first n minus 1 elements mein haap, first occurrence of 40 leker ke aajau.
To, guys, do we have 40 in this first part?
Kya 40 exist karta hai, yahan par?
Nahi karta hai.
To, is case me, small answer kitana aayaga humara paas?
## [49:00]
Minus 1 aayaga.
Ki, yahan toh kus mila hi nahi.
To, guys, agar wahan par kuch nahi mila.
Humari last hope kya bach hooghi?
What will be our last hope, agar yahan toh kus nahi mila toh?
Last hope will be this, final element of the array.
Ki, yeh match karra hai, nahi karra hai?
Agar yeh match karra hai.
Okay, yeh mahar answer ho jae ga.
Yes or no?
Agar yahan mil gaya.
Well and good.
Vah yahan answer hai.
But, agar yahan nahi mila, then our last hope would be this element at the last of the array.
Agar yeh match kar gaya, toh our answer will be index n minus 1.
Agar match nahi kiya, then answer is again minus 1.
Answer is again minus 1.
## [49:30]
Kya, sahi lagar idea?
So, what we are doing is, we are writing a function f, okay?
We are writing a function f, okay?
We will array receive karrega, n receive karrega.
Task karrega.
Array aega, a of size n.
Task is to find, achay, x b toh aega, sathma, x b toh aega.
Find first occurrence of x in array of size n.
What we will say?
We will say small answer equal to f of a n minus 1 x.
Tho we will say ki, aap is x ki first occurrence lekar ke a jao, in this part.
## [50:00]
So, agar yahan already mil jati hai.
If we already find an occurrence, in the first part.
We will say, if small answer is not minus 1.
Iska matlab kiya, my answer min chukha already.
Can we say, if it is not minus 1, then it is the answer itself.
It is the answer itself.
Verses, agar nahi mila hai.
So, humari last hope kya hai?
The current element, this element 40.
So, we will say, if this a of n minus 1, matches x.
In that case, index kya ho ga?
N minus 1 itself, index vahi ho ga.
Agar abhiy match nahi karta hai.
## [50:30]
Still doesn't match.
Then, answer will be minus 1.
Ki, mila nahi.
Ki nahi mila.
Pehle half mein bhi nahi mila.
Pehle half mein bhi nahi mila.
And yeh bhi equal nahi hai.
So, it is not available in the array.
It is not available in the array.
And when do we stop?
When do we stop here?
Either we stop at n equal to 0, n equal to 1.
Simple or simple would be, you stop at n equal to 0.
Ki, agar array empty ho ga?
We know ki, here empty array vah x kese hi mile ga.
So, return minus 1.
So, return minus 1.
Thik hai?
Yes, everyone gave us a breakdown.
Can we break down here?
## [51:00]
I will do a dry run.
Yes, let's run this code.
Let's run this code.
And we will discuss again there eventually.
So, we will get an array a of size n.
Also, we will get an x.
We have to find.
First occurrence of x in the array of size.
Okay.
So, I will make it 10, 20, minus 3, 20 and 10 again.
Okay.
Let's say x is 20.
We want to find the first occurrence of x in the array of size.
Okay.
So, I will make it 10, 20, minus 3, 20 and 10 again.
Thik hai?
## [51:30]
Let's say x is 20.
We want to find the first occurrence of 20.
Thik hai?
So, we will say.
We will ask recursion.
We want to find the first occurrence of x in the given array.
So, we have this array with us.
We have to find the first occurrence of x in this array.
So, we will say small answer is f of a n minus 1.
So, we can say.
If small answer is not minus 1.
That means.
If small answer is not minus 1.
That means.
So, we can say.
If small answer is not minus 1.
That means.
The answer is not minus 1.
The answer is not minus 1.
That means.
The answer is not minus 1.
That means.
The answer is not minus 1.
That means.
## [52:00]
The answer is not minus 1.
That means.
The answer is not minus 1.
That means.
The answer is not minus 1.
That means.
The answer is not minus 1.
The answer is not minus 1.
That means.
The answer is not minus 1.
That means.
The answer is not minus 1.
The answer is not minus 1.
The answer is not minus 1.
That means.
The answer is not minus 1.
The answer is not minus 1.
Correct.
But let's say.
Agar this part may nahi mila hai ho.
This part may x kahi mila hai nahi hai.
Our last hope.
Our last hope.
Our last hope is.
This last place.
Ki kya pata yaan par x pada ho.
So we match.
This with.
## [52:30]
Given value of x.
So we say.
If a of n minus 1.
This element.
If it is equal to x.
Great.
In that case.
The index at which.
This x is present will be.
n minus 1.
n minus 1.
So return n minus 1 from here.
Agar yeh bhi match nahi karta hai.
Agar yeh bhi match nahi karta hai.
Then we return minus 1.
So return minus 1.
And when do we stop.
We stop at.
Size 0 ki.
Agar n 0 ho ke.
That means.
Array is now empty.
We cannot find x.
X doon na.
Possibly.
So return minus 1.
So return minus 1.
All right.
Let's do a try run.
## [53:00]
Let's do a try run.
Let's see how this works.
How this works.
Okay.
I will write a comment also.
Before we proceed.
So what we are saying.
Find.
First occurrence in.
Array of size n minus 1.
We will say.
If found already.
To y answer ho ga.
Otherwise.
Not found hai.
And check.
With the.
Last element.
Or the current element.
We can say.
If o max karta hai.
To y answer hai.
Varna minus 1 answer hai.
Aab eck bat visualize karta hai.
Aab eck bat visualize karta hai.
Alright.
Okay.
So we have to find the first occurrence of 20.
In this array of size 5.
So pahla say.
We will ask recursion ki ya.
Aab ke 20 ki first occurrence.
## [53:30]
Lekar ke ajo.
Is part mein.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
Is part.
I will ask.
I will ask recursion ki ya.
I will ask.
I will ask recursion ki ya.
Is part.
Is part.
Okay.
So now.
The array size will become 4.
Achcha.
4 wala kya bolega.
Aap 20 ki first occurrence.
Lekar ke ajo.
## [54:00]
Is part mein.
Till this minus 3.
Okay.
Aab eck blue wala kya bolega.
Ki yaap 20 ki first occurrence.
Lekar ke ajo.
Is part.
Till this 20.
20 wala ye part kya bolega.
Ki yaap.
20 ki first occurrence.
Lekar ke ajo.
In this part.
In this part.
Okay.
What this will say.
Ki yaap.
Array o empty kar du.
And find the first occurrence of 20.
In this empty array.
Okay.
So now.
If the array is empty.
We know lahkar.
Array empty he.
So how we find 20 in that.
So return minus 1.
## [54:30]
Ki vaha par nahi mila.
Vaha par nahi mila.
Thik hai.
So.
For this part.
For this 10.
Small answer.
Minus 1 aya.
Here is skip.
Pishle part me to nahi mila.
Acha.
Ab hoop kya hai maari.
Kya ye 10.
Equal hai 20 ke.
Is this value equal to 20.
No it is not.
So we return minus 1.
We return minus 1.
Thik hai.
Tho ab kya hua.
So this 20.
This 10 20 had called kiya.
Is part ka first occurrence lekar gaya jow.
Ab haa pe mila hi nahi hai.
That means.
This small answer is minus 1.
So condition false hoog he.
Tho ab yaha par move kar hooghe.
So if it is not minus 1.
That is the answer itself.
Return that.
## [55:00]
Return that.
Return that.
So if it is not minus 1.
That is the answer itself.
Return that.
Return that.
That means small answer is 1.
So if it is not minus 1.
That is the answer itself.
Return that.
Return that.
Return that.
Return that.
That means small answer is 1.
So if it is not minus 1.
That is the answer itself.
Return that.
Return that.
Returned.
So if it is not minus 1.
That is the answer itself.
Return that.
Return that.
Ab this 4 ke liye.
To go like a small answer.
This first part me.
Have you already found first occurrence?
Yes.
At index 1.
So that is the answer itself.
Return that.
Returned.
## [55:30]
So if it is not minus 1.
That is the answer itself.
Return that.
It is 4 ke liye.
To go like a small answer.
This first part me.
Have you already found first occurrence?
Yes.
At index 1.
So that is my answer.
Returned.
Now this original area me.
We are saying.
This part me first occurrence.
Yes.
So that is our answer.
And we return one term.
We return one term.
Does this make sense now?
Is everyone clear with this?
Yes or no?
Yes.
The good part is the.
## [56:00]
Most important crucial part is that.
We trust this function.
This function is a small answer.
This function is a small answer.
This is a small answer.
This function is a small answer.
This function is a small answer.
This function is a small answer.
This function is a small answer.
If this function is a small answer.
This function is a small answer.
Okay.
Sir.
Is there any need.
For else as base case.
Already included.
That now.
Sir.
Is there any need.
For else as base case.
Sir.
Else.
So.
You can remove this else also.
You can just return minus one also.
This will also work fine.
## [56:30]
This will also work fine.
This will also work fine.
This will also work fine.
This will also work fine.
This will also work fine.
Okay.
So.
We have solved for the first occurrence.
We have solved for the first occurrence.
Guys.
What if.
The question was.
To find the last occurrence of x.
To find the last occurrence of x.
Whose case may.
Whose case may.
In that case.
Now the question is.
To find the.
Last occurrence of x.
To find the last occurrence of x.
So let's say in this case.
Our x is 20.
Our x is 20.
Right.
Whose in this case.
What will be the last occurrence for 20.
## [57:00]
What will be the last occurrence for 20.
Index 3.
Index 3.
Right.
So we return 3 from it.
We return 3 from it.
Okay.
Now.
How do we solve for last occurrence.
How do we solve for last occurrence.
How do we solve for last occurrence.
How do we solve for last occurrence.
How do we solve for last occurrence.
How do we solve for last occurrence.
How do we solve for last occurrence.
Any ideas anymore.
Start from bigger.
Now.
No need to start from beginning.
By beginning you mean ki.
Towards the end.
To the right most element you are saying that.
Start with the limit and go.
Until 5.
Start from the end.
Okay.
Let's discuss.
## [57:30]
Guys.
We are given this entire array.
We are working on this array.
Okay.
Okay.
If we are trying to find.
Last occurrence of something.
I think you should check.
At the last element itself.
Yes or no.
Yes or no.
How do we solve for last occurrence.
How do we solve for last occurrence.
Any ideas anymore.
Any ideas anymore.
Start from beginning.
No need to start from beginning.
No need to start from beginning.
No need to start from beginning.
By beginning you mean towards the end.
Yes or no.
We have already 20.
Passed from beginning.
Yes or no.
If you are finding the last occurrence.
We should check first.
At the last.
Capital 20.
Yes or no.
## [58:00]
So can we say.
Already.
This X is present.
So we will say.
If.
A of N minus 1.
Already has X.
Guys.
Will that be our answer itself.
Can we say return.
N minus 1 itself.
Here is present.
This is the last occurrence.
That means.
That means.
We have to find.
The last occurrence.
Of X.
In which part.
In this part.
Of the array.
Yes or no.
No.
Then we have to find.
The last occurrence.
Of X.
In this part.
In this part.
## [58:30]
Of X.
In which part.
In this part.
Of the array.
Yes or no.
If we have to find.
The last occurrence.
Of X.
In this green part.
Is this problem.
Same as.
F of N minus 1.
Yes.
So we can just say.
Return.
F of N minus 1.
X.
That's it.
So.
Return.
So.
Return.
Minus.
Is this.
That's how this will work.
And.
When do we stop here.
When do we stop here.
We stop.
When N becomes 0.
## [59:00]
When N becomes 0.
When N becomes 0.
So.
Return minus.
So.
Return minus.
Is this late to everyone.
That's how this will work.
How this will work.
Looks fine.
Yes.
If it was already last.
Then.
No.
No.
No.
Then.
Then.
Check.
Again.
Call.
And.
Depend upon that.
And.
Have a faith upon that.
That.
That.
Looks good.
So.
Now.
## [59:30]
We have solved.
First.
And.
Last.
Of the array.
What if.
We have to find.
All.
Occurrences.
Of x.
Is present.
We want to find their indices.
So.
In this case.
The question is to find.
You have to find.
All.
Occurrences.
Of x.
So.
In this case.
X is present.
At.
Index.
1.
2.
3.
4.
In this case.
X.
Is present.
At.
## [60:00]
Index.
1.
And.
Index.
3.
We have to print.
These two indices.
We have to print.
These two indices.
How can you solve this.
To find all occurrences.
Let's say.
If I put.
20.
Here also.
At these three places.
We have.
20.
At these three places.
We have.
20.
Any ideas.
How we can solve.
All occurrences of x.
Yes.
Instead we return.
Instead we return.
We will store index.
In the array.
Right.
Perfect.
Amazing.
I think.
## [60:30]
You guys are thinking.
In the right direction.
Okay.
So I am giving this.
As a homework.
Try to solve this one.
Not that hard.
So.
What simple.
I just give you a hint.
What you will do.
You can maintain one.
Result vector here.
Or list here.
Right.
Let's say answer.
List something like this.
Okay.
Whenever.
You say.
First of all.
Put all the.
Accurrences of x.
In the answer.
Now.
Just check.
When you come back.
Last element.
Then.
Put this index.
Also in your answer.
## [61:00]
Answer.
Push back.
This n minus.
That's it.
Okay.
And in the main function.
You can.
Print this array.
You can print this array.
In the main function.
This function.
Will put.
All occurrences.
Of x.
In the answer.
What?
This function.
Will put.
All occurrences.
Of x.
In the answer.
What?
Put her.
First part.
This function.
Call.
It will put.
All occurrences of x.
From this part.
In this answer.
## [61:30]
Of last part.
Okay.
That's it.
Say.
Okay.
Looks good.
Looks good.
We have to handle.
One more case.
If.
Let's say.
The element.
Was not found.
In the assignment.
I'll open the assignment.
Okay.
So.
If.
Let's say.
The element.
Is not.
Present in the array.
Itself.
Then.
You must print.
Minus one.
You must print.
## [62:00]
Minus one.
You must print.
Minus one.
So.
How will you handle.
This case.
How will you handle.
This case.
Yes.
Can handle.
In main.
If.
This remains.
Minus one.
You can just.
Under it.
Here.
If.
Answer.
Dot.
Size is zero.
Then.
Minus one.
Something like this.
Okay.
Great.
And then.
We will solve.
The amazing problem.
Tower of Noe.
## [62:30]
This last problem is.
That.
We are given an array.
And we have to check.
Whether the given array.
Is sorted or not.
Sorted means.
In ascending order.
In ascending order.
So.
Let's take.
Few examples.
Check sorted.
15.
20.
27.
30.
Is this.
Is this.
Given.
Yes or no.
Yes.
The array is sorted.
So.
Answer is.
Yes.
In this case.
The array is sorted.
Okay.
That's it.
## [63:00]
We have some different array.
So.
If I put.
50.
Here.
Yes.
Is this array sorted.
Is this array sorted.
No.
It is not sorted.
So.
We say.
Answer is no.
For us.
Okay.
Now.
When we think.
We have to write a function.
Boolean function.
Here.
Is sorted.
So.
We receive an array.
Of size in.
We have to check.
Whether this array.
Is sorted.
Or not.
When we will say.
## [63:30]
For the full array.
To be sorted.
Can I say.
Is this first part.
That is till.
N minus 1.
This must also be sorted.
Yes or no.
For the full array.
To be sorted.
I will write it.
For the full array.
To be sorted.
Array till.
Index.
Or array till.
Size.
N minus 1.
Should also be sorted.
Yes or no.
To be sorted.
For the full array.
## [64:00]
To be sorted.
First thing is.
Ye array bhi sorted.
Hona chahiye.
Acha.
Agar ye array sorted hai.
Can we blindly say.
Ki pura array bhi sorted hooga.
Can we blindly say.
No.
We have to check with the.
Last element also.
Yaar ye sorted hoona chahiye.
And.
Do ye last element hai.
This must be bigger.
Than this.
Previous element.
Than this.
Previous element.
For the full array.
To be sorted.
Array till.
N minus 1.
Should be sorted right.
Array till.
Index.
Or size.
N minus 1.
Should be sorted.
## [64:30]
And.
The last element.
Should be.
Greater than equal to.
Second last element.
Does everyone agree with this.
Yes.
So how do we know.
Here ye part.
Sorted hai nahi hai.
By recursion.
Can we say.
We can say small answer.
Check kero.
Just check.
Can array till.
N minus 1.
Is already sorted or not.
That it is sorted or not.
That it is sorted or not.
Can you say.
If I make a function call to this part.
So is this array sorted.
## [65:00]
Can you array sorted hai.
No.
This array is not sorted.
This array is not sorted.
So can we directly say.
Agar yehans answer false haiya.
If small answer.
Is already false.
Then the overall answer.
Will be false only.
Then the overall answer.
Will be false only.
Jab yeh part.
Sorted.
So pura array sorted.
Yasa ben jayega.
Right.
So return false from.
Directly false from here.
But.
Agar yeh part sorted hai.
But.
Agar yeh part sorted hai.
Then the last step.
To check is.
With the.
Last and second last element.
## [65:30]
What we must check.
Que our.
Last element.
That is.
Must be.
Greater than equal to.
Second last element.
A of.
N minus.
A of.
N minus.
That's it.
And when do we stop here.
When do we stop here.
Can we stop at.
N equal to zero.
In this case.
Empty array sorted.
So we can return true from.
We can return true from.
Yes.
Can we stop at zero.
Or.
We must.
Stop at one.
Question to ask is.
Can we stop at zero.
## [66:00]
Or.
We must.
Stop at one.
Stop at one.
What do you think.
Anything is fine.
We must check.
Check.
Let's say.
We just have.
One element.
In the area.
Let's stand.
N zero.
N to one.
We call small answer.
Is true.
Small answer true.
Amazing.
Here is true.
Small answer true.
True.
Small answer true.
False.
Now we compare.
N one.
## [66:30]
Now we compare.
A of zero.
With.
A of minus one.
Can you see a problem here.
Can you see a problem here.
When you stop at zero.
We must stop at zero.
So.
Can we say.
We must stop at one.
We must stop at one.
We must stop at one.
So.
We must stop at one.
This will be incorrect.
This can cause problem.
This can give run time error.
How to fix it.
You stop at.
N equal to one.
We must stop at one.
This will be incorrect.
This can cause problem.
This can give run time error.
How to fix it.
You stop at.
N equal to one.
## [67:00]
Cheek.
Ab here.
Issue.
Issue.
Issue.
Issue.
So.
Let's take an example.
So.
N key value two.
Here.
Small answer.
Call.
True.
Now.
Just compare.
The previous.
Exist.
Except for the first element.
That's why we have to handle it like this.
That's why this.
N equal to.
N stopping is important.
Does this make sense everyone?
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why this N equal to N stopping is important.
Does this make sense everyone?
## [67:30]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why this N equal to N stopping is important.
Does this make sense everyone?
That's why we have to handle it like this.
That's why we have to handle it like this.
Does this make sense everyone?
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [68:00]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [68:30]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [69:00]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [69:30]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [70:00]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [70:30]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [71:00]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [71:30]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [72:00]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [72:30]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
We have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
## [73:00]
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why we have to handle it like this.
That's why this n equal to n stopping is important.
Does this make sense everyone?
Ki yaha par yya dikkata jayegi.
Yaha par sab badiya chalega.
Yes, but sir.
Correct.
Yes.
Okay.
Yes, we know.
Your code looks right.
Good.
Your code looks good.
## [73:30]
Great.
So we have completed the array problems.
We have completed the array problems.
So are you guys able to handle it like this?
Yes.
The code looks good.
Your code looks good.
If you want to find the answer for the entire array.
If you want to find the answer for the entire array.
You find the answer for the first part.
If you find the answer for the first part.
If you bring the answer for this part.
Then we just compare.
We just use that answer.
And combine it with the last element.
We just have to combine this answer.
This small answer with the current value.
Now we want to find minimum.
Maximum.
Based on that one single line will change.
But that small answer equal to.
F of a and minus one will do the job for us.
You have to keep a faith.
That is work correct.
This works.
This works.
Okay.
Then we have solved occurrence also.
First occurrence.
First.
Last.
## [74:00]
All occurrences.
Right.
Now we just use that answer.
And combine it with the last element.
We just have to combine this answer.
This small answer.
With the current value.
Now we want to find minimum.
Maximum.
Sum.
Based on that.
One single line will change.
But that small answer equal to.
F of a and minus one will do the job for us.
We have to keep a faith.
That is work correct.
This works.
Okay.
Then we have solved occurrence also.
First occurrence.
First.
Last.
All occurrences.
So again relying on this function call.
Depending upon this.
## [74:30]
We can solve the remaining part.
We have solved.
Is solved.
Is solved also.
We have solved printing also.
Print array.
Reverse.
Print array in normal order.
In normal order.
Okay.
Okay.
So these problems are already present.
On code forces.
So you can open by cf.kirath.def.
Okay.
We have created a new URL for you guys.
We have created a new URL for you guys.
We have created a new URL for you guys.
Recursion.
You can already find.
These problems.
Print array.
Reverse.
Print array.
Maximum.
Minimum.
Sum.
## [75:00]
Sorted.
All that.
Till this point.
So we have covered till this point.
Okay.
Now only one last problem is left.
That is tower of anui.
That is super interesting.
So before we start that.
I will take a quick five minutes break.
And then we will eventually move to this.
Okay.
You guys can have some water.
We will start in five minutes.
We will continue in five minutes.
Okay.
So this is.
These are the slides.
As well.
Okay.
So we will continue in five minutes.
So there is a small break.
Break till 10:05.
Okay.
See you guys in five minutes.
Okay.
Okay.
So we will continue in five minutes.
So there is a small break.
Break till 10:05.
Okay.
## [75:30]
See you guys in five minutes.
Okay.
So we will continue in five minutes.
So there is a small break.
Break till 10:05.
Okay.
See you guys in five minutes.
Bye.
Bye.
## [76:00]
Bye.
## [76:30]
Bye.
## [77:00]
Bye.
## [77:30]
Bye.
## [78:00]
Bye.
## [78:30]
Bye.
## [79:00]
Bye.
## [79:30]
Bye.
## [80:00]
Bye.
## [80:30]
Bye.
Bye.
Bye.
## [81:00]
all right so let's continue is everyone back all good you guys can hear me see me screen is visible
## [81:30]
yes cool great now time to play a game guys let's play a game let's learn a new game if you haven't
solved if you haven't played this before this game is tower of annoying so if you open this problem
tower of annoying you can you will see a link here visualizer you can open this and you can play a
game now let's understand here what is this game so this game says we are given these three towers
we have these three towers with us and we have to move these disc disc one disc two disc three so
## [82:00]
here we have to move this this is this this is tower a tower b tower c right from tower a we have to move
these discs to tower c let's try to move it try to move it
i'm not able to place it i'm not able to place this disc on top of this as a q as a q because
there is a constraint you cannot place a larger disc onto a smaller disc that means
that means we can not put a larger disc on top of this here but let's see if i move this here
## [82:30]
then i move this here what we can do can we move this here move this here yes i think now
we're finally able to complete we are able to move these discs from tower a to tower c
let's write what we have learned so first observation that
## [83:00]
we have first of all three towers let's call them a b and c we have three towers a b and c
okay we have these three towers with us okay now what is our goal what is our goal our goal is to
let's call them this is tower a this is a this is b
## [83:30]
this is c right our goal is to move all disc from a to c from a to c with one limit with one condition
okay we cannot place place a larger disc
on top of a smaller disc
this is not allowed it is not allowed
## [84:00]
okay okay is everyone clear the problem statement
key what we have to solve
here we have to solve this one and we cannot place a larger disc on top of a smaller disc
so this is the problem is given to us this is given to us this is given to us number of towers i am going to be trying to say in this if i go back to visualizer
they will always remain three i can increase the value of n and n can increase
## [84:30]
and four and five and six seven and so on they can increase but number of towers will remain
we will remain
so they will remain so our task is to print all the moves
we have to print every step so we have to move from a to c
## [85:00]
okay guys one condition
i can only move the topmost disc
i cannot directly pick this pink one
i cannot drag and drop i can just select the topmost one
i can just pick the topmost one
i would have just moved this here move this here move this here
but it is not allowed
so one constraint one rule
we can only move the topmost disc of any tower
okay now this case
## [85:30]
when we say move from a to c so it is obvious
that we can only move from a to c so it is obvious
that we can only move from a to c so it is like this configuration
okay so we have to print all these moves
## [86:00]
is everyone clear with the problem statement
is everyone able to understand the problem statement
## [86:30]
yes clear great
now do interesting things i will ask you very trivial
trivial motions let's start with the smallest possible case
please tell me if in this case
imagine we just had only one disc
but if we have to do this
we can only be able to do this
but if we have to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
so we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
## [87:00]
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
## [87:30]
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
## [88:00]
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
and we can only be able to do this
we can only be able to do this
and we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
we can only be able to do this
## [88:30]
we can only be able to do this
we can only be able to do this
we can only be able to do this
so should we move this green one here
green one here
yes and then can we move this one here
this pink one
correct remove ho gahe
last step kya hai
aap is ko yahaan legao
and we are done
yes
kya say lega rahe wala part
kya how do we solve for two
first step kya tha
## [89:00]
we said isko aap move kya ho
yahaan per
move kya ho hi maari
a2 bhi move ho gahe
then you do a2 c
then b2 c
the element of the a2 b
then you do a2 c
then you do b2 c
kya sab kus samaj hi haan tak baat
kya how do we solve for n equal to 2
yes or no
2 ke liye bhi sahi hai
correct
to one ke liye we can solve
two ke liye we can solve
kya hai
three ke liye bhi kuch na kuch
## [89:30]
jubhaar karke we solve kya lenge
right now how do we solve for bigger numbers
because as the disk will increase
as the number will increase
this can become very messy
this can become very messy
if you see here
to move all disk
from a to c
minimum moves required is 255
that's a huge number
correct
so how do we dial for this
it is a lot of steps
correct
so as this disk will increase
this number will go
up exponentially
up exponentially
what
jati jati number
bade dae wala
## [90:00]
thik hai
so if you see here
if you observe a pattern here
let's say number of disk
yaha likti hai
agar humare paas
siraf 8 disk
if n was 1
number of moves
required what
required only 1
if n was 2
we require how many moves
3 moves
to shift from a to c
ab n agar 3 hai
n agar 3 hai
so it is 7
achcha
so 1 ke liye 1
2 ke liye 3
3 ke liye 7
ok
then if i make it 4
4 ke liye 15
is can you see a pattern here
## [90:30]
can you observe a pattern here
agar n5 hai moves we need is 31
ke aakku kus pattern dikha ra hai yaha upar
can you maintain
yes perfect yes perfect
it is 2 raise to power n
it is n ke liye
the minimum moves required is
2 raise to power n minus 1
agar n5 hai toh 32 minus 1 sahi hai
n4 hai toh 16 minus 1 15 sahi hai
and so on right
ok
so as n will increase
this number will grow exponentially
this number will grow exponentially
this number will grow exponentially
## [91:00]
so it is ko matlab kuch
simple hai ho sa na baut muskhil hai
thik hai
now let's make some observations
let's make some observations
ok
thik hai
so we know
there are 3 tables
there are 3 tables
thik hai
there are 3 tables
so first let's focus upon
the top n minus 1 disk
okay
okay
guys
guys
kya humko
largest disk
kya
should be at the bottom of c
## [91:30]
kya
kya
kya
kya
kya
kya
kya
and if I am going to go there,
so, this is the whole part.
This is the whole part.
This is the whole part of the part.
This is the whole part of the part.
That means,
this is the whole part of the part of the part.
This is the whole part of the part of the part of the part.
## [92:00]
The whole part of the part of the part is the whole part of the part of the part.
If I am going to go there,
then I am going to go there.
Does everyone agree with this?
If I am going to move there eventually,
then I should go there.
Then I should go there.
That means,
whatever I have to go there,
we have to move it on this middle tower.
Yes or no?
Is this the point?
Should I repeat again?
Is it clear?
Got it?
Repeat, I repeat.
## [92:30]
So, largest disk at A
should eventually go to the bottom of C.
If you want to move the largest disk from A,
that means,
C must be empty.
Then you can have to move the bottom of C.
Plus,
if you want to move the largest disk from A,
then it should be the top most disk.
## [93:00]
It should be the top most disk.
Yes or no?
Then you can move the largest disk from A.
This means,
this means,
this means,
this means,
this means,
this means,
this means,
this means,
they will not randomly roam in the space.
They will present at this tower.
this tower, that sabhi loog yahaan jayenge, tabhi to inko move kare pahonga, ya so this implies, this implies, this implies, jho top ki n minus 1 disk hai, should be moved, to be first, ya so no, ki inko be pe jana padega, then eventually we can move the largest disk here,
## [93:30]
we can move that to be, so that's a and we can do this movement, next step, we can move that to be, so that's a and, we can do this movement,
## [94:00]
next step kya hai, ap a to c wali movement keralo, thik hai, pher last step kya rheega,
## [94:30]
kya hai, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
## [95:00]
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
## [95:30]
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
## [96:00]
kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega, pher last step kya rheega.
we have to eventually move with the same rules. So I will again break down. So first step
is tower A. Tower A is where we can move that to B. So that's A and we can do this movement. Next step
## [96:30]
next step, you can move that to C, move that to C, move that to C.
Are these 3 steps making sense to everyone? But extract the idea?
## [97:00]
Yes? Great. Now life is super simple. So let's write a function F, which will maintain
how many disks we have right now? That is the number N. Let's pass. Initially
what will happen? We will call A, that is the source tower. We have to move all
## [97:30]
disks from our source to destination. We will move from source to destination using this auxiliary
tower. Using this temporary tower. So we will maintain 4 variables. N
source tower, auxiliary and destination.
Okay? So now, first step kya hai? First step kya hai? Ki joh top ki N minus 1 disk
present hai? So we will say, joh top ki aap ki disk kya N minus 1. So I will say F of N minus 1.
Uusko, aapko kya garna hai? Aapko, uusko A se pohuchana hai B per using C. So I can say
## [98:00]
aapko uusko source se pohuchana hai kaha pa? Towards destination destination kya ho ga this
bar? That is the auxiliary using this destination. Chik hai?
What we are doing here is ki yam kya rahe hai, ek kaam kya hoa, joh top ki N minus 1 disk kya na?
Uusko aap pohuchana do, source se kaha pa?
Auxiliary pa? Using destination as a temporary tower. Badiya, jab aap ye step karloge, jab aap ye step karloge, next step kya rhega?
## [98:30]
That you can simply move from A to C, that is from source to destination. Yes? Now we can move.
Now we can move. Move the largest disk to destination. So we'll say, see out a move from source to destination. Amazing.
Ab ye step bhi complete ho chuk hai. Ye step bhi complete ho chuk hai. That means, hum khadha hai is picture pe. Great.
Ab, joh ye disk ye maare paas, top ki N minus 1, woh kaha padhi hoi hai?
## [99:00]
Woh kaha padhi hoi hai? Woh padhi hoi hai aux pe. So we have to move those disks from auxiliary to destination
using this source. Using this source. That's it. And when do we stop this recursion? When there are no more disks left, when N is zero, to simply return.
Kya sab ko throa bhoa idea samajh jha rhe, hum karna kya cha rhe hai ha ha? I'll repeat once again, but
## [99:30]
kya probably intuition samajh jha rhe ki what we're trying to do here? Humne jo bhi kiya, ho kyun kiya?
Somewhat clear. Aswane, don't do swapping, don't do swapping. Chinta mat karo. I'll do a dry run, usse cheeza aur clear ho daihenge.
Thik hai? So I'll copy this code. Deekh te hama how things will work. Let's go to python tutor. Let's remove this.
Let's remove this. Let's write it. So hum kya maintain kar rahe? First of all, how many data
disk bhi hap? That is N. Initially humara source tower kya hai? Source kya hai? Auxiliary kya hai?
## [100:00]
And humara destination kya hai? Thik hai? Okay. I'm saying, yaan dhekhta hai. So what we're saying here is,
ki agar humko top ki, so if we want to move all these disks from A to C, pahla step kya rahe ga?
That joh top ki N-1 disk hai, unko abh yaha pahuncha ho. So we'll say, joh aap ki top ki N-1 disk hai, unko from source, you move to auxiliary.
To auxiliary, so agli kya that will become a destination. You move that to auxiliary using this destination tower.
They're saying, move from source to auxiliary using destination. So this function will print all the moves.
## [100:30]
Aap ispere bharosah rakhou ki yaar, yeh sab kus move karke aagya ho.
Ispere sab move kar diya. Next step kya hai ga? That we can ourselves move this largest disk to destination.
We can say, Cout, now move the largest disk from source to destination.
Okay, wou doonho free hain, pilkul. So Cout kar dhu aap, move from source to destination entry.
## [101:00]
And when do we stop? As soon as N becomes 0.
N becomes 0.
Okay?
So we'll say, move from aux to destination using source.
And when do we stop? As soon as N becomes 0.
Okay?
So we'll say, move from aux to destination using source.
And when do we stop? As soon as N becomes 0.
N becomes 0.
Okay?
Let's start with the simplest input that is 1.
Ki eek disk hai, source hain, auxiliary b hai, destination c hai.
## [101:30]
Let's start from here.
Dekhate, kya 1 ke liya work kar raha hai hai?
Let's see.
So we reach here, N1 hai, source a hai, auxiliary b hai, destination c hai.
Badiya.
So we reach here, N1 hai, source a hai, auxiliary b hai, destination c hai.
Let's start from here.
Dekhate, kya 1 ke liya work kar raha hai?
Let's see.
So we reach here, N1 hai, source a hai, auxiliary b hai, destination c hai.
Dekhate, kya 1 ke liya work kar raha hai hai?
Let's see.
So we reach here, N1 hai, source a hai, auxiliary b hai, destination c hai.
Badiya.
Voh call kar raha hai, 0 pe, f of 0 pe.
So 0 toh, khali hai, mzlap disk basi ni, return ho jayega.
We come back.
Then we say, kyunki A ki disk thi hai maanre paas.
## [102:00]
We just had only one disk.
Toh, mzlap, iske opa, us rakhahi nahi hoa, sab khali hai.
We can simply move this one disk from source to destination.
We print that move.
We print that move.
Move from A to C.
Toh, yye haan pehunt ghe.
Amazing.
Next step call hooga.
Again 0 ke liye.
Toh, 0 return ho kuch ho ga hi nahi.
That means, kya yye 1 ke liye sahi work kar raha hai?
Is this code working correctly for N equal to 1?
Yes or no?
Yes?
Okay.
Great.
It works.
Sahi.
Now, let's verify for 2.
Let's verify for N equal to 2.
## [102:30]
Us ke liye work kar raha.
So, we have 3 towers.
Largest one here.
Smallest one here.
Smallest one here.
So, Pahle i'm kya bool rhen?
Step 1 kya ki, joh top ki N minus 1 disk hai.
In ko ap yye haan pehuncha ho.
Chik hai.
Dekhme kya move kar taha ho.
So, 2 aur ABC haemara hai.
So, we say joh top ki eek disk hai.
Us ko ap pehuncha ho ka haan peh?
From source to ox.
Using destination.
So guys, we have seen kya N equal to 1 ke liye,
To 1 ke liye,
Hemara function sahi kama kata hai.
Kya, wohh sahi kama kata hai n equal to 1 ke liye?
Kya, wohh sahi kama kata hai n equal to 1 ke liye?
## [103:00]
So, hum nne dekha bhi.
Wohh pohuncha dekhanes ko yahaan peh.
Let's just quickly verify.
N1.
But, ab yahaan peh bola ki source haemara a hai.
Destination b hai.
And ox c hai is call ke liye.
Eventually kya hooga?
Movement ho jayegi yamari a to b.
So, yeh disk pahunch chukhi hai.
Yahaan peh.
Next is.
Ab, kyunki iska top khali ho chuka hai.
Now we can safely move from a to c.
Print ho ga a to c.
Ham yaan move pah chukhi hai.
So, yahaan se bach chukhi hai.
So, haem kya bol rahe hai?
Ki joh N minus 1 disk bachi hai.
## [103:30]
Ox dari peh.
Unko aap kahaan pehuncha do.
Destination per.
Using what?
Using this source tower.
Using this source tower.
So, a ki disk hai.
Haem yaan pehuncha nahi hai.
Simple si move.
Thini ko return ho jayega.
We come back.
## [104:00]
Then we say.
Cunki a ki disk thi hai maare paas.
We just had only one disk.
So, mazlab iska ho paus rukha hi nahi hoa.
Sab khali hai.
We can simply move this one disk.
From source to destination.
We print that move.
We print that move.
Say ye.
Move from a to c.
To yahaan pehuncha.
Amazing.
Next a call ho ga.
Again 0 ke liye.
So, 0 return ho kuch ho ga hi nahi.
That means.
Kya ye 1 ke liye sa hi work kar rahe?
Is this code working correctly for n equal to 1?
Yes or no?
Yes.
Okay.
It works.
Say ye.
Now, let's verify for 2.
Let's verify for n equal to 2.
## [104:30]
Let's verify for n equal to 2.
So, we have three towers.
Largest one here.
Smallest one here.
Smallest one here.
So, we have three towers.
Largest one here.
Smallest one here.
So, we have three towers.
Largest one here.
So, we have three towers.
Largest one here.
So, we have three towers.
Largest one here.
So, we have three towers.
Largest one here.
Smallest one here.
So, we have three towers.
So, we have three towers.
Largest one here.
So, we have three towers.
Largest one here.
Smallest one here.
So, we have three towers.
Largest one here.
So, we have three towers.
So, we have three towers.
So, we have three towers.
Largest one here.
So, we have three towers.
So, we have three towers.
## [105:00]
So, we have three towers.
Largest one here.
So, we have three towers.
So, we have three towers.
We have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [105:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
This prints B to C.
And this works as well.
This works as well.
Hence, we are able to move these two discs as well.
We are able to move these two discs as well.
## [106:00]
How are we doing here?
Take n equal to 9.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
## [106:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
## [107:00]
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [107:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [108:00]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
## [108:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
## [109:00]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [109:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [110:00]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have two towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [110:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have two towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have two towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
## [111:00]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have two towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [111:30]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
## [112:00]
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have two towers.
So, we have three towers.
So, we have three towers.
So, idea is how we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers here.
So, we have three towers here.
## [112:30]
So, we have three towers here.
So, we have three towers here.
So, we have three towers here.
So, we have three towers here.
So, we have three towers.
So, we have three towers here.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have three towers.
So, we have four towers.
## [113:00]
Now last step, which is auxiliary to the disk, we will move them from auxiliary to destination. Using the source tower.
First step, move from source to aux using destination tower.
You move them from source to aux using destination. Then you simply move the largest one here.
## [113:30]
Then you move them from aux to destination using this source.
Now, if you have 3 disks, you can see the 2 disks.
Next step, the largest disk is here.
Now, the 2 disks are here.
If you have 3 disks, then you can see the 2 disks.
## [114:00]
Yes, or?
Yes, freedom.
We can do using loops also, but it's tricky.
It's really quite tricky.
The third, fourth phase is tricky.
Trust me.
If you have a regression part, the hardest part is the course.
## [114:30]
If you have a regression part, then you can do this.
Then you can do this.
Then you can do this.
You can do this.
You can do this.
Then you can do this.
You can do this.
You can do this.
You can do this.
You can do this.
To understand regression, you must understand regression.
Code is exactly the same.
Code is exactly the same.
Code is exactly the same.
I can open code from here as well.
I can open code from here as well.
## [115:00]
Something for CPR, CPLN for time.
So, tell me one thing.
Next Thursday, I'm a little busy.
I'm traveling next Thursday.
Next Thursday class.
We can plan the next class either on Sunday or Tuesday.
Upcoming.
Sunday Tuesday, we can plan.
I'll write it.
So, I'm traveling next Thursday.
Next Thursday.
So, it is 14th May.
There will be no class.
## [115:30]
Life class new.
I can provide a recording of you guys want.
Okay.
Recording such I think life class better.
So, we can do a class on Sunday or on Tuesday.
Okay.
Sunday we can do on from 12 to 2.
Okay.
Tuesday we know the same time from 8:30 till this 10:30 or 11.
Okay.
So, I'll do a quick poll with you guys.
What will you guys prefer.
Next class gap kare.
Sunday ho kare.
Tuesday ho kare.
Poll kare.
Let's start backtracking.
Now, we have to start backtracking.
We have to start backtracking.
## [116:00]
In the next class.
Okay.
It is like you can think of it like advanced recursion.
It is advanced recursion.
Okay.
So, if I think Sunday ho kare.
So, I would want you guys to be here Thursday.
You take time.
And you complete assignments till Sunday.
And preferably let's do a class on Tuesday.
Is everyone aligned on this?
Let's start backtracking next week.
Tuesday.
We are fine with that.
We will start backtracking next class.
That we will learn in the next class.
Okay.
So, we will start backtracking next class.
Okay.
So, if I think Sunday ho kare.
So, if I think Sunday ho kare.
So, I would want you guys to be here.
Aaj Thursday.
You take time.
And you complete assignments till Sunday.
And preferably let's do a class on Tuesday.
## [116:30]
Is everyone aligned on this?
Let's start backtracking next week.
Tuesday.
So, we will start backtracking next week.
We will start backtracking next week.
That we will learn in the next class.
Okay.
So, we will start backtracking next week.
Contest we have discussed.
We have decided.
There will be no biweekly contest.
Okay.
We have shifted to monthly contest.
At the end of this month.
That is around 31st.
So, if I check the exact date.
So, 31st or Sunday.
Best day.
31st or Sunday.
31st may be a contest.
I guess next topic is backtracking.
## [117:00]
It is super interesting.
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
What?
Yes.
Correct.
Contest on Wednesday, please. We are going to study Web3 on that day. Sunday work, I think, class, in the evening time also. So, we may do this contest maybe in the evening time also. So, let's do one thing. Either 31st or 30. We'll decide one day. We'll do one day. Time is 3 school. So, we'll decide, let's say, one week before the contest.
## [117:30]
We will decide in the upcoming classes.
Is it fine with this guys? Next class Tuesday go on the next Thursday class. Next class will be on Tuesday.
## [118:00]
And we will start with backtracking. Only thing we need to revise is recursion.
So, we need to know the assignment.
We will get stuck there.
I am seeing people are solving this. That's great.
So, we will do that.
I can take two classes but the problem is that the content is more likely.
So, let's go step-by-step.
## [118:30]
So, take your time. Sunday you will complete.
And Tuesday we will learn the next battery concept.
If I do two classes, Sunday to use the two heavy classes.
So, we want you guys to take time.
So, we want you guys to take time.
When we move to easier topics, let's say linked list.
Then we can do two classes, let's say in a span of two days.
But hard regression in the first go.
## [119:00]
So, it's fine. We should take some time. We should go slow.
Additional questions on lead code.
Additional, we will share, let's say in the upcoming one or two weeks more.
If you don't know, you can just find that on dsa.kirath.def.
Like, share, you can find that.
Alright, I think we can now call it.
Good night. See you guys next week on Tuesday.
Make sure your assignments are solved.
And if you need any help, just let us know on discord.
## [119:30]
Okay.
Alright guys. Bye-bye. Good night.
Bye-bye.
## [120:00]
Bye-bye.
## [120:30]
Bye-bye.
## [121:00]
Bye-bye.
## [121:30]
Bye-bye.
## [122:00]
Bye-bye.
## [122:30]
Bye-bye.
## [123:00]
Bye-bye.
## [123:30]
Bye-bye.
## [124:00]
Bye-bye.
## [124:30]
Bye-bye.
## [125:00]
Bye-bye.
## [125:30]
Bye-bye.
## [126:00]
Bye-bye.
Bye-bye.
## [126:30]
Bye-bye.
Bye-bye.
## [127:00]
Bye-bye.
Bye-bye.
Bye-bye.
## [127:30]
Bye-bye.
Bye-bye.
## [128:00]
Bye-bye.
Bye-bye.
## [128:30]
Bye-bye.
Bye-bye.
## [129:00]
Bye-bye.
Bye-bye.
## [129:30]
Bye-bye.
Bye-bye.
Bye-bye.
Bye-bye.
## [130:00]
Bye-bye.
Bye-bye.
## [130:30]
Bye-bye.
Bye-bye.
## [131:00]
Bye-bye.
Bye-bye.
## [131:30]
Bye-bye.
Bye-bye.
## [132:00]
Bye-bye.
Bye-bye.
## [132:30]
Bye-bye.
Bye-bye.
## [133:00]
Bye-bye.
Bye-bye.
## [133:30]
Bye-bye.
Bye-bye.
## [134:00]
Hello, hello. Good evening everyone. How's everyone doing? Hi Shubham. Hi Nurag. We were saying, sir, can we have classes twice a week? Yes, sir. So this Sunday we'll have a class. We'll start with backpacking from Sunday. So can you please send some more problems on previous topic?
## [134:30]
Sorry, have you completed additional problems? We already have additional problems on dsi.kira.dev. If you have solved that as well, then let me know.
Can you please send last class notes? So you can find everything at this link. We have shared a link in the chat. You can always use that.
## [135:00]
Friday coming, yes. Finally, weekend is there guys. One more day to go. Great. Can anyone hear me properly? Is everything fine?
Yes. Shall we start? Yes. I'm using the standing desk. I'm standing. Congrats, sir. Congrats. Contest on weekend, please. So the contest will be towards the end of this month. So we can do more weekends as well.
## [135:30]
Okay. All right. Great. Let me share my screen. And we can start. Hmm. All right. Can you guys see my screen? Can everyone see this recursion?
Let me just present it. Just a second. All right. Hmm? Yes? Visible? Great. So let's discuss what we have learned already in the previous class. So in the previous class, what we have done? We started with recursion. Right?
## [136:00]
We started with recursion. Right? Because what was recursion? What was recursion? Recursion was function calling itself. A function was calling itself. Right?
So a function used to call it itself infinite times or for some finite times. Infinite or finite days? Finite times. Right?
So this is a Google example. So it is not the complete definition. Complete definition is function calling itself with a smaller input till a stopping point.
Then it kept on getting smaller and smaller. And eventually we stopped. Eventually we stopped there. Correct? Okay.
## [136:30]
Then we discussed three golden rules to solve any recursive problem. Okay? So just quickly go through these three rules.
What are the three rules? First rule is that we have a clear responsibility to define function. Okay?
Once we have given the responsibility, second step is that you break the bigger problem into smaller problem recursively.
So break it down recursively. And you have to believe, trust, have a leap of faith that it will always work on the smaller input.
What do we mean by smaller input here? We mean n-1, n-2, n-2 as a good user. Right?
The value of n is decreasing. And last step you have to figure out the basic is that we have to stop recursion.
## [137:00]
Then we have solved some problems also. We have solved print decreasing n to 1, print increasing, print zigzag, print number and reverse.
So the printing problems, yes. Then we have solved some problems on returning answers. Let's say we have used recursion to find factorial, sum 1 to n, x raise to power n, sum of digits and Fibonacci as well. Right?
So we have solved few problems on recursion. Has everyone completed this assignment on code forces?
Can everyone try to solve code forces? Yes or no? Done? Amazing guys, amazing. Okay?
So we will be moving forward from here. We will be learning new things from here. Okay? So today's plan is that we will see how we can apply recursion on array based problems.
## [137:30]
How we can combine arrays with recursion and we will solve one miscellaneous problem that is tower of row. It's super interesting.
You will see the real power of recursion in this problem. All right? So let's start with our first problem guys.
Let's start with our first problem. First problem is that given an array, given an array, our task is to write a function that will print this array in reverse order.
Print this array in reverse order. I know we can do this with loops very very easily. I know you can take input and then you can just write a loop starting from n-1 till 0 and positively reverse.
## [138:00]
But guys, our goal is to learn recursion. Our goal is to master recursion. Okay?
So the challenge is that we have to solve this recursively without using any loop. So where we can use loops?
So first step is to take input of this. We will take input of this array.
You can run loops. So what you can do? In the main function, you can create, you can take input.
You can write in C++ I think, but most of you guys can understand what I am trying to write.
Then you are creating an array of size n. Then you will take the input.
Okay? Now once the input part is done. After this part, you are not allowed to use any loop. Okay?
## [138:30]
You have to write a function. Let's say print. Print array in reverse.
So this is a very verbose name. I'll just call it F for now. I'll just call it F so that we understand better.
So we'll have to write a function F that will take this array as a parameter and n as the parameter. Right?
And this function must be recursive. This must be recursive.
And this task what will be to print the array? In reverse order. In reverse order. Okay?
## [139:00]
Is every event created here that we can do? Is it fine until the initial steps?
We have to write a function F which is recursive and has to print the array in reverse order.
Print the array in reverse order. Okay? Let's start with 2-3 rules. How we can solve recursive problems. Okay?
So we have to write a function F. So this function is to print, work is to print right.
So the function is a return type. What should be the return type of this function? Can you tell me?
Yes, it should be void. Perfect. It should be void. So function will be of type void. So void F. Okay?
## [139:30]
So we will receive an array and its size. And its size. Okay.
Now, what is responsibility? What is responsibility?
This function is a function of size n. Array a of size n. And print that in reverse order.
This is the responsibility. Okay? Let's take an example and then we will try to write this function. Okay?
Let's say we have an array like this. We have an array like 10, 20, 30, 40 and 50. Let's say we have an array like this.
## [140:00]
Now, how much is this array? Size is 5. Size of this array is 5. Right? Perfect. Okay?
Yes, if we have to print this array in reverse order.
First, which term should be printed? At the first place, which term should be printed?
Is it 10 or 50? First, which term should be printed?
50, right? 50. So if I say you have an array given, you have an array and you have n.
So, where this last term will be located? Where this last term will be located? At which index?
Where is the last index? Yes. It will be at n-1. So, when I say you have an array given,
## [140:30]
first line should be that you should print, you should print a of n-1.
You should print a of n-1. This is the first step that we should do.
That we should do, that the last element is as it is printed. Okay? Everyone agrees with this point?
Because you have to print this in reverse order. Okay? Now, once we print this, once we print this 50,
is 50. Uske baad problem kya bache ghi? Uske baad problem kya bache ghi?
I think this part is already done. Yeh part already covered ho chuk hai. Already covered, right?
Now, remaining problem is, remaining problem is this array, right? Remaining problem is this array.
## [141:00]
Remaining problem is this array. Now, we have to print this white box, this white box in reverse order.
Now, we have to print this white part in reverse order. Say yeh? So, can we say it is the same array?
It is the same array A, but now it is of size n-1. Pahle size 5 tha.
Ab size kya ho jayega? Size now will be 4. New size will be 4. So, I will say, recursion do what?
I will call the recursion kya array same, but eek size kam ho ghe. Now, what this line will do guys?
What this single line will do? Ye line kya garegi? This line will print the array.
## [141:30]
Deku, phir se call ho gha, it will print the array of size. Size kitna hiha pe? n-1, in reverse order.
So, yehaan per 40 print ho jayega apne ya, then 30, then 20, then 10. So, this single function call will do the remaining job for us.
It will do the remaining job for us. Kik hai? And guys, when should we stop the recursion?
At which point we should stop the recursion? Kya lakta hai? Yes, we can stop. As soon as the size become 0. As soon as the size of this array become 0.
So, if n becomes 0, we will just return. We will just return ki aur kuchh karne ki need nahi.
Aur kuchh karne ki need nahi. Kik hai? Is everyone getting a bit of idea that what we are trying to do here?
## [142:00]
Kyaan ne kya kya? Yeh first step kya tha? That we print the last element. 50 print ho gaya. Now, the same problem is there, but for this input.
But for this input. Tho am ne this input ke liye face a function call kar diya. And recursively, this will get printed. This will print the 50 print over.
Then, through this function call, yeh wala part will repulse me print ho gaya. So, 40, 30, 20, 10. And eventually, n zero ho gaya, we return. So, this part is done. This part is done. Kik hai?
So, I will do a quick dry run for you guys. Let's do a small demo on python tutor as well, just for more clarity.
## [142:30]
Okay. So, we will create an array here. That's, let's say, 10, 20, 30, 40 and 50. Right? Kik hai?
Then, I will say, I will call the function f, I will pass this array and pass value 5t. Abhi is array with 5 elements.
Great. Let's hash include.
Some bits also we can add.
We have standard stuff.
When we write the function f, that is the main learning thing here, that we receive an array a and n.
## [143:00]
So, task of this function is to print array a of size n in reverse order.
Alright. So, first step is that we print the last element.
As it is completed, next part would be, to call the same function for the remaining array, that is a of n minus 2.
And we stop when n becomes 0. Then n becomes 0.
Alright. Kik hai?
Let's try to execute this. Let's try to execute this.
Okay. So, we start from here.
So, this is the array in the main function. Perfect.
## [143:30]
Then we call function f. Kik hai?
So, in function f, abhi n initially 5a. That means, we are working on this complete array.
Sahi hai? Very nice.
Then, we print last element a of n minus 1.
Who kitna hai? That is 50 right now.
So, 50 gets printed on the screen. Amazing.
Chik hai.
Yaan dak sab badi hai.
Next step pe kya ho ga?
Ab same function kya ho ga, krisi.
But for this input. But for this input.
Chik hai. Great.
Now, n has become 4.
Ab this case mein kya ga, abhi 4 is not 0.
We come here.
we come here we print this last element that is 40 so 40 gets printed amazing now again we call
## [144:00]
the same function but for the smaller area will become this this part till 30. then we print this
30. great now we call function for the smaller input till 10 20. till 10 20. amazing now this
will print 20 great now it will call function for size 1. that is just 10. we come here we
print this 10 here amazing now we call f again for size 0. that means array has become empty
array has become empty the area of concern n 0 so we return from here
## [144:30]
we come back to n equal to 1 so i think side has execute we return from here
then we return from here 3k all done we return 4k all done we return 5k all done we return we
come back to main function and the array has been predicted for us in the reverse order in the reverse
order okay is this somewhat making sense to everyone that how this code is working that
how this code is working yes so uh you can think it like this actually mean
## [145:00]
just look at this code right because you are created where you can't change
array remains exactly the same how can we initially
our area that we are playing one that we are concerned on this here we are just printing first of all the
all the last element next call we will be playing on this area
## [145:30]
in the code in the code is not changing but in our brain logically what we are saying
full array then what we did we are focusing on this part
then we are focusing upon this part so eventually because of this n it is kind of getting smaller
it is kind of getting smaller and eventually it becomes of size 0 it becomes of size c
so which line of code is the faith or trust part so okay let's see we have three lines in this code
## [146:00]
we have three lines in this code right so this n equals zero what is this this is the stopping
point or the base case here we are stopping point a base case right so i'll just write
this thing this thing is the stopping condition yeah first base case we can see what is this line
what is the next line this is printing this is the work we are doing this is the work
## [146:30]
done by us okay and the last line is the work done by recursion
okay so out of these three lines guys how much how much how much how much how much how to think it is
## [147:00]
is the last element you just print the last element you just print the last element okay just think of it
so it will get this input so we have to have a faith here we have to have a faith here at this particular
point okay do not worry we'll solve more problems it will become clear with time but some of our intuition
## [147:30]
how this is working yes so uh you're saying it is unnecessary yes i agree it is unnecessary but to
move to the hard problems but we should know some easy problems also right should the bringing condition
be n equals zero or n less than zero so harsh if you look uh in this code carefully i am not playing on
indices this n is not the index is this n is the size of the array so pahle ka size n tha pahle it was five
size five tham then size four ho gaya then size three ho gaya size became two size became one size
## [148:00]
became zero we stopped i'm not playing on the last index i'm playing on the size that's why it is
equal to zero not less than zero i would have kept index here then you have less than zero okay cool
this is kind of tricky but with get cleared and more easy with time it will get clear and easier with time do not
worry okay let's move ahead this next question is that now we have to print this array in the actual order
just give me the same print but with recursion but with recursion let's discuss how we can solve this
## [148:30]
problem recursively so i think step must have clear that first we have to take input like this
aap input log right and then you will call this function f this bar the function we have to write
uski responsibility kya rhegi
uski responsibility rhegi
here we receive an array a of size m and if function kya garega it will print the array elements in order
okay now let's take the same array let's take the same array
## [149:00]
all right let's say we have this array let's initially n is 5
initially n is 5 okay now n is 5 right so what we have to print guys we have to print 10 20 30 40 and
eventually 50. so this should be the output of the full array yes if i ask you if it was 4
## [149:30]
until this point let's say even if we had 50 here but we can ignore that this element can be ignored for
now okay in this case if n is 4 how many elements should get rented 4 elements in which order this 10 20 30 40
yes now if you focus on this part if you focus on this part this is same as this part yes so can i see
this red box is same as saying f a n minus one we print n minus one elements of the array in the normal
## [150:00]
order can we say first you have to print the array elements first n minus one elements of the array in
the normal order jab wo print ho jate in jab wo print ho jayenge then you just have to print the
last element that is 50 that is 50 that's it
and again we can stop as soon as the n becomes zero we can stop as soon as n becomes zero
so you can replace this part with just one call that is f of a and minus one
## [150:30]
so again i just have to print the last element at the end and again we can stop as soon as the n becomes
zero we can stop as soon as n becomes zero
again we are trying to break down the bigger problem into the smaller problem of the same type
we are having a leap of faith
then we just have to print this last element and we are done and we are done
okay let's direct this as well what we have changed only this we have just swapped these two lines we
## [151:00]
have just swapped these two lines yes so let's just make this change here
yes if you're able to relate this is very similar to the problems we have already solved
like print n to one print one to one i'm similar gaming but now with arrays now with arrays
all right so i'll just move this line up this task is to print array in the given order in the given order
let's try this let's visualize this
so now we have this array of size 5 but here so function
## [151:30]
is this call of a size 5 great now now we have this value of 5 is 0 so now we have this call of 4
of 4 yes and here 5 wait until this call gets completed until this call gets completed so let's see
here so let's see how i can call it just how i can imagine it is that a call
all these elements and eventually we will print 50 and eventually we print 50
## [152:00]
but actually we call so we call we make a call to this 4 we call
so we have a focus on this on this part on this part here focus on our
then we'll say call f of 2
three per hour you have to call the f of 2
so our focus this reason for focus on this region
great now
yeah you call it one go our focus power only on this one single element only on this
## [152:30]
single element this will now call one that one yeah this will now call f of zero
chik hai zero per kya ho ga eventually zero per you return zero per you return great you come back
to one up finally the element index zero per ho ga ho print ho jayega so 10 gets printed 10 gets printed
now again the array of size size of the array is 2 10 print ho chuk hai now we'll print 20 now we'll
print 20 20 gets printed great now again we go back to three three per pa honch kai three
now we can finally print this 30 you can finally print this 30 30 gets printed we again go back to four
## [153:00]
now now you can print 40 now you can print 40 great you go back
n5 you have printed four elements guys this will take these four elements in the input and print
that it is working perfectly fine we finally now print the last element and we are done
is this code making sense to everyone that how this is working that how this is working
## [153:30]
it's kind of similar to print n to one print one to one but
that's all good so playing with arrays using recursion is very simple life will become very
easy but trust me eventually this will become easy and you will thank your future self
so let's move forward we have printed array in reverse we have printed array normally now this next task is
to find the minimum element of the array so you will receive an array this case
the minimum element is minus three minimum element is minus three you have to find the minimum element of
## [154:00]
the array here task camera okay so let's see how we can find the minimum element of the array
up here up minimum element print in the function what would you do what will you do so let's see
your main function same now you will see f function is given array
minimum find so we will print that we will print that we will print that we will print that minimum
we will print that minimum okay so this is the return type of minimum in this case
return type would be integer return type would be integer so we'll say int f
## [154:30]
then okay so let's start giving the responsibility the function so the task
or responsible to this function is to get a of size n and you have to find the minimum element
you have to find the minimum element to find the minimum element okay let's take an array for an
example let's say the array is 10 20 minus 4 7 15 okay in this case n is 5 initially n is 5 right
## [155:00]
now this simple step is try to relate the problem with n minus 1 try to relate the problem with
n minus 1 so agar anko mahalo this array ka minimum chahiyeh agar anko this array ka minimum chahiyeh
what i'll say i'll ask recursion i'll ask recursion i'll ask recursion and small answer
so this part ka minimum it will be minus 4 it will be minus 4 i have to keep a faith
## [155:30]
i have to keep a faith ki a line work karegi i have to keep a faith ki a line aap work karegi
you will get this small answer okay this provided ki you already have the minimum of this part then
how you can find the overall minimum of the given array how can you find the overall minimum of the given array
so can i just return the small answer
so can i just return the small answer
## [156:00]
so can i just return the small answer
so can i just return the small answer
so can i just return the small answer
so can i say my answer my answer will be minimum of
this is the minimum of just compare it with the last element this is minus 100
and that will be returned that will be returned
## [156:30]
how many people are clear with this that how this will be working
yes or no i'll do a quick poll let me know if it is clear or not
okay great i think okay amazing most of the clear already 19 is clear that's good
okay how will you uh how to use minimum okay so repeat this how how will you sing minimum i will not
sing it why would i sing it bad audio okay take a pause for a minute guys is everything fine audio video
## [157:00]
screen sharing yes everything fine okay that's good that's good okay so i'll repeat quickly once again
so we have to find minimum of the entire area we have to find minimum of the entire area
please give us the minimum of this first part till n minus one part
if we already have this minimum by our recursion then we just have to compare this last element with
this minimum so what out of these two joe bhi chota hooga that will be our answer that will be
## [157:30]
our answer i have to return it okay you find the small answer recursion apne app this part
ka minimum laya ga once you have that just compare this case the small answer
kitna aya ga this case will be minus 4 you have minus 4 with you by leap of faith
recursion apne app isko laya ga once you have that now just compare this minus 4 with this last
element joe bhi chota hooga wo jita ga and we are done and we are done last step last step is to
write the base case last step is to write the base case okay this what when do we stop here when do
## [158:00]
we stop here we have seen generally we are stopping when n becomes zero when n becomes zero when n becomes
zero okay guys tell me again if the array is empty then what will be the minimum
up here can return what will return in this case another empty then what will be our minimum
you return none nothing because you have to return an integer
so i'll tell you two ways let's do this first way is that you do not stop at zero let's stop at one
## [158:30]
let's stop at one ki agar array me a ki element bacha hai agar array me a ki element bacha hai if array just has
only one element then what is the minimum element the number itself the number itself the number itself
is that is return a of zero okay so that is a of zero okay so that is a of zero okay so that is a of zero
right so that is a of zero okay so that is a of zero okay so that is a of zero right otherwise if you want to stop at zero
## [159:00]
if you want to stop at zero only then now the challenging part is what do you return here
so that is a of zero okay so that is a of zero okay so that is a of zero okay so that is a of zero
