# INTRODUCTION SECTION

## What, Why, How, When and Where?

**What?**    

Formally, the most popular definition of machine learning is given by computer scientist [Tom M. Mitchell](https://en.wikipedia.org/wiki/Tom_M._Mitchell) -     
    
![Tom M. Mitchell](http://www.cs.cmu.edu/afs/cs.cmu.edu/user/mitchell/ftp/Tom-8-03.jpg)     

> "A computer program is said to learn from experience E with respect to some class of task T and performance P, if its performance at tasks T improves with experience E."           

This definition does not make much sense to the uninitiated in machine learning but it really captures the soul of machine learning practices being carried out today. In the subsequent sections we will try to understand this definition more intuitively.       
But before that we need to understand the Why of machine learning. In the section below we will ask and give answers to questions such as, why do we need machine learning when we already have programming languages? Why did machine learning even come into the big picture of the information age? And above all why should we even care to learn machine learning? These questions seem to too trivial but these questions are really going to help us deeply understand machine learning.      

**The Why?**     

Since its inception, a computer has been a machine which is described as a dumb box which 'always' needs instructions 'every time'  from the user to accomplish a particular task. The user has to explicitly define each instruction for the computer to perform any task. Previously these instructions were written in low level languages such as assembly language and nowadays these instructions are written in high level languages such as python, java, etc. These instructions are nothing but mathematical statements written in a language which can be understood by the computer.          

However, these instructions are very static in nature. Once we define these instructions and run them, we get some results which may or may not be what we intended. We cannot expect the computer to refine and improve on these results unless we again define the improved instructions for the computer. Every Time we need the improved results, we have to define the improved instructions.       

But not anymore. With the advent of machine learning, we can now define the correct instructions once and the computer will improve and add to the accuracy of the results overtime all by its own, just like a normal human being who with practice improves his/her performance at some task.       

### Analogy     

We take the analogy of a 5 year old child who is learning the english alphabets.     

Before machine learning, let's assume that the 5 year old child is a computer. We used to define instructions for the child to recognize the letter 'A' every time the child encountered the letter 'A' anywhere in his text. The letter 'A' can be in a neat printed form or a rough handwritten format. Every Time the child came across the letter 'A', he used to ask his Dad, what is this? And the Dad told him it's 'A'. Even when the child grew up to be an adult, every time he saw an 'A', he had to be told that what he saw was the letter 'A' and this continued till the end of his life. This used to be the state of computers before machine learning.       

But now, just like we normally teach a 5 year old child to read 'A' as 'A', anywhere he sees it and he learns to recognize it with practice and hard work and he remembers it for his whole lifetime, we define instructions for the computer to learn the letter 'A' and the previously dumb computer now learns to recognize the letter 'A' with practice and hard work, in any form it encounters, be  it handwritten, colored font, small size, big size, etc. The computer has now learned to recognize the shape of 'A' just like a 	human child. We do not need to explicitly define instructions every time the computer sees a differently written 'A'.       

So, what changed? Previously, we were writing instructions for the computer to recognize 'A' but now we are writing instructions for the computer to 'learn' to recognize 'A'. In a very basic sense, we are now teaching the computer to learn, how to learn. We are now writing instructions for 'how to learn' for the computer.         

So the next question is why now? Why wasn't this done previously? The answer lies in data. Just like a child needs to practice by writing and reading the letters a lot of times to learn a letter, the computer in order to learn a letter needs to practice seeing the same data many times in many formats. This practice requires massive amounts of data for the computer. This was not possible before because previously we did not have enough digitised data for the computer to see and practice. As the humans produced more and more data in the recent years, we had enormous amounts of ata for the computers to practice from. Also, the computer did not have enough computing power to process this huge amounts of data. Here processing means doing the hard work as in case of a child.       

Recent advancements in GPU computing has given computers enough power to leverage a lot of potential in this human generated data.      

### How?     

After understanding the what and why of machine learning, we can now concern ourselves with the how of machine learning. How do we do machine learning or what does the how of machine learning involve?      

In the most basic sense, machine learning is nothing but some mathematical techniques which are applied on enormous amounts of data.      

These techniques are derived from the statistical branch of mathematics, genetics, evolution theory, etc. Many of the machine learning techniques are derived and inspired from statistics. Rightly so, these methods are called as Statistical learning methods. Therefore, a study statistics is also recommended alongside studying machine learning.       

By writing instructions of 'how to learn' for the computer, using statistical learning methods we enable the computer to learn anything we desire.        

**When?**    

Now, if given a particular problem, we ask the question when do we apply machine learning on that problem or on what kinds of problems do we apply machine learning?      

In a very abstract way, the problems which are so massive that we cannot anticipate all the parameters and cases in it and we cannot write a program of all the possible scenarios of that problem and we require a computer to learn itself everything about the problem's solutions is where we apply machine learning.      

However, this is a very abstract way of stating the 'when'. To really understand exactly where, when and on what problems we apply machine learning, we will have to study machine learning in a little more detail.        

In the further sections of the app, we will exactly see this and learn the machine learning techniques and algorithms in detail.        

## Types of machine learning     

So now we know machine learning is nothing but “teaching computers how to learn” but there are many ways in which we can “teach”. This ways of teaching is actually the types of machine learning which can be broadly classified into two groups.     

- Supervised Learning    
- Unsupervised Learning    

### Supervised Learning    

**Analogy**    
We come back to our child analogy for this. Imagine a 5 year old child learning the alphabet ‘A’. Lets breakdown how does he learn the letter ‘A’. First the parent shows the child an image of the letter ‘A’ and tells him that its A. The parent keeps doing this - ‘showing’ and ‘telling’ to the child until the child starts recognising the letter ‘A’ everywhere he sees it.       

This is somewhat what we do in the case of Supervised Learning, hence the name Supervised. While the computer is learning we supervise and assist the computer. We show the computer many forms of the same letter ‘A’ so that the computer can start recognising it after sometime.       

Formally, in supervised learning we give the computer a dataset and the what the correct output should look like, having the idea that there is a relationship between the input and output. The computer through supervised learning techniques tries to find this relationship between the input and the output.       

Supervised Learning problems can be categorised into -     
- Regression
- Classification     

**Regression**   
Literally, the word regression means finding relationship between two things. In this case these two things are - input and output. In regression we are trying to predict results within a continuous output, meaning that we are trying to map input variables to some continuous function.  For example - given data about the size of the house, try to find their price. Here the size of the house is the independent variable (X) and the price of the house is a dependent variable (Y). The value of Y which we will get here will be continuous in nature. Another example of regression is - given a picture of a person, try to guess the age of the person. Here picture of the person is input and we are mapping this to a continuous function and getting the output, age of the person.       

**Classification**    
Classification problems are closely related to the regression problems. Contrarily, in classification we are trying to predict the result in a discrete output. For example, in the house example, given the size of the house, predict if the house sells for more or less than the asking price.  Here we are classifying the houses based on price into two discrete categories - more or less. Another example is of cancer detection. Given a patient with a tumor, we have to predict whether the tumor is malignant or benign. The input in this case will be the size of the tumor and the output will be malignant or benign.       

To sum up, in supervised learning we know what output we desire i.e. tumor is malignant or benign, the price of the house, etc.     

### Unsupervised Learning    

**Analogy**    
The 5 year old child has now grown up and is now a teenager. He now understands the world a little better. One day his mom gave him a jar full of different colored chocolates. Inside the jar, some chocolates were of color 1 and some of color 2. Mom told him to separate the color 1 chocolates from the color 2 chocolates and only then he can eat them. So the child started separating them one by one. Whenever he saw the color 1 chocolate he kept it in another jar and whenever he saw color 2 chocolates, he left them in the same jar. After 15 minutes, the task was done, the color 1 chocolates were in Jar A and the color 2 chocolates were in Jar B.      

Let's breakdown how the teenager’s mind would have worked while separating the chocolates. Firstly, the teenager did not need to be told what is color 1 and what is color 2. He picked up the first chocolate and compared it with the chocolates inside the jar. Then he recognised the different colors. He put the first chocolate in jar A and picked up the second chocolate. He again compared the second chocolate with the first chocolate in jar A and found they are different and kept the second chocolate in jar B. He kept doing this until all the chocolates were separated.       

This is similar to what we do in Unsupervised learning. Unsupervised learning allows us to approach problems with little or no idea what our results look like. We can derive structure from data where we don’t necessarily know the effect of the variables.       

We can derive this structure by clustering the data based on relationships among the variables in the data. With unsupervised learning there is no feedback based on prediction results.      

**Example** -     

**Clustering** - take a collection of 1000000 different genes and find a way to automatically group these genes into groups that are somehow similar or related by different variables such as lifespans, locations, roles and so on.      

**Non-clustering** - The ‘Cocktail party’ algorithm allows you to find structure in a chaotic environment (i.e. finding individual voices and music from a mesh of sounds captured by different mics in a cocktail party). This has applications in active noise cancelling microphones in smartphones. Check on your phone, if your phone has 2 microphones then your phone supports active noise cancelling. This means even if you are in a noisy environment your caller will only listen to your voice and your phone will cancel out the background noise.              



# RESOURCES SECTION      

## Blogs           
- KDNuggets
- Machine learning mastery     


## Online Courses           
- Stanford Machine learning course on Coursera by Andrew NG     
- Caltech Learning from data course on edX by Yaser Abu-Mostafa      
- Machine Learning lectures on videolectures.net     

## Online Competitions         
- Kaggle      
- Hackerearth        

## Notable Scientists      
- Andrew NG     
- Tom M. Mitchell    
- Sebastian Thrun      
  

## Twitter Accounts to follow    

## Facebook and Google Groups to join     

## Softwares/Packages/Frameworks/Programming Languages        
- Languages - R, Python, Java     
- Scikit Learn - ML library for Python      
- Octave and Matlab for fast prototyping      
- BigML     
- Weka for Java    
- Tensorflow by Google      

## Where to get help?     

## Videos to watch     

## Notable Conferences       
- International Conference on Machine Learning (ICML)      
- Conference on Neural Information Processing (NIPS)       
- Annual Conference on Learning theory (COLT)       

## Books to read         
- Introduction to statistical learning     
- Elements of statistical learning      
- Pattern Recognition      



   


   