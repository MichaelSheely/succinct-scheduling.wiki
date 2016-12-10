Your write-up should describe your domain, your language, and your design and implementation processes. Specifically, it should have the following format:

Note: Your writeup should be clear, cohesive, and well-written. A list of bullets that addresses the following questions is not sufficient.

---

# Succinct Scheduling

## Introduction

The domain of my language is one of scheduling.  The particular task at hand is coordinating a group of people to find a time when they can all schedule a recurring meeting time.  The reason this task is a good candidate for a DSL is because coordinating schedules is in part a problem of expressibility.  Those who are actively involved in scheduling will immediately recognize the need for such a DSL.  Currently, the state of the art options are either a human individual collecting schedules and determining the best time to meet or using a software such as [WhenIsGood](http://whenisgood.net/).

The first option places an undue burden on the organizer; they must sift through many different schedules to mechanically find the time which works for the most people.  While WhenIsGood and other sites allow this computation to occur by a machine it comes at the expense of expressibility.  The WhenIsGood would simply provide a grid of times and the user must manually toggle all the boxes which are not accurate.

Perhaps this is a decent method of data entry for a randomly generated schedule, but our schedules are not random, they have much more structure, similarity between days and patterns of freedom and occupation.  From this conception the idea for my DSL was born, that users should still be able express themselves easily while a computer can still do the manual work of looking over every time to see how many people are available.

<!---
Introduction: Describe your domain and motivate the need for a DSL (i.e., how could domain-experts use and benefit from a DSL?). What is the essence of your language, and why is it a good language for this domain?


Note: Your project description can serve as a good first draft of the introduction.
-->

## Language design details

The design of the language allows two distinct methods of input.  One of these is strictly text based, entering one's schedule into a text document according to a fairly lenient grammar and (for the organizer) typing answers into the terminal for several parameters when prompted.  The other form of input is through a user's existing calendar entry method.  This is possible because I wrote a simple parser for the `.ics` calendar format (which is used by Google Calendar and iCal.  These two methods of data entry can be used interchangeably and even in conjunction (some users could export their calendar and others could type it into a text file, and they each need only to send the file to the organizer).  That organizer will then run the program in a directory containing all the files they have been sent.

The essential computation performed by my language is parsing.  It parses times and dates from the user in various different formats, it parses the `.ics` calendar format to determine the time.  It then stores this information in a database and outputs the results to the organizer (and also to those doing the data entry if they want to verify that they entered the correct information).

The syntax used by my user is one of the high points of the language.  It allows the users to write as if a list, and it is immediately clear what a program in the language means even to someone who does not know the language.  Furthermore, the language provides quite flexible syntax so a small deviation in syntax may still be syntactically and semantically correct (which the user can verify).

There are no control structures in my DSL, only data structures.  We can see in my `ir.rs` the internal representation of these many different kinds of data, such as `Day`s, `Time`s, `Displacement`s, many of which are composed of one another.

The most lacking part of my language is certainly the error handling.  The parser combinators I used have a lot of difficulty providing a useful error message (especially because they are byte oriented parsers and my flexible grammar means many optional clauses for whitespace or annotations, meaning the `position` markers returned by the parsing combinator framework are all but useless).  Rather than give the user this very noisy data, I simply return an error in parsing.  I tried to compensate for this weakness by trying to ensure that the grammar was flexible so that hopefully errors would be noticeable by the user.

I spent much of the last chunk of my time working on successfully integrating my language with the `.ics` calendar format, at the [suggestion of the final critique](https://github.com/MichaelSheely/succinct-scheduling/wiki/Critique-5) of my work, so I prioritized that over getting a better error reporting mechanism for my parser.

As I mentioned before, WhenIsGood is a DSL in the same domain as my language.  WhenIsGood is certainly easier to pick up.  However, I think that with practice, it may be faster to fill out a text file in my language than it is to paint over the specific set of squares in a WhenIsGood grid, and certainly less mind numbing.

## Example program

Provide one or more examples that give the casual reader a good sense of your language. Include inputs and outputs. Think of this section as "Tutorial By Example". You might combine this section with the previous one, i.e., use examples to help describe your language.

Here is an example program written in the language which highlights some of syntactic variation in the language:
`schedule.txt`:

```
Monday, Tuesday:
  free 10am, 1pm
  free(2pm, 3pm)
Monday:
  free 1pm - 5pm
```

The output of running the verifier program on this would be:
```
Read data from schedule.txt.
Parsed Schedule.
Free 10:00am - 1:00pm on Monday.
From 2:00pm - 3:00pm on Monday.
From 10:00am - 1:00pm on Tuesday.
From 2:00pm - 3:00pm on Tuesday.
From 1:00pm - 5:00pm on Monday.
```

Below we have three different schedules and
Which allow the user to ensure that they entered the correct data:

`schedule.txt`:
```
Monday, Tuesday:
  free 10am, 1pm
  free(2pm, 3pm)
Monday:
  free 1pm - 5pm
```

`schedule2.txt`:
```
Mon, Tues:
  free  1pm - 2pm
  free 4pm, 5pm except 12/5/16
Wednesday:
  free 11am - 2pm
```
`calendar.ics`: Not shown, but linked to [here](https://raw.githubusercontent.com/MichaelSheely/succinct-scheduling/master/calendar.ics).

This results in the following output:
```
Please enter the range of times (for example "9am - 5pm") over which we will try to find overlapping avalability.
>> 11am 6pm
How many individuals must be present for you to want to see that timeslot?
>> 2
Reading calendar.ics
Reading schedule2.txt
Reading schedule.txt
Monday at 1:00pm has 3 people free!
Monday at 12:00am has 2 people free!
Monday at 2:00pm has 2 people free!
Monday at 4:00pm has 2 people free!
Tuesday at 2:00pm has 2 people free!
Wednesday at 12:00am has 2 people free!
Wednesday at 1:00pm has 2 people free!
```

## Language implementation: 

<!---
Describe your implementation. In particular, answer the following questions:
-->

What host language did you use (i.e., in what language did you implement your DSL)? Why did you choose this host language (i.e., why is it well-suited for your language design)?
Is yours an external or an internal DSL (or some combination thereof)? Why is that the right design?
Provide an overview of the architecture of your language: front, middle, and back-end, along with any technologies used to implement these components.
"Parsing": How does your DSL take a user program and turn it into something that can be executed? How do the data and control structures of your DSL connect to the underlying semantic model?
Intermediate representation: What data structure(s) in the host language do you use to represent a program in your DSL?
Execution: How did you implement the computational model? Describe the structure of your code and any special programming techniques you used to implement your language. In particular, how do the semantics of your host language differ from the semantics of your DSL?
