Your write-up should describe your domain, your language, and your design and implementation processes. Specifically, it should have the following format:

Note: Your writeup should be clear, cohesive, and well-written. A list of bullets that addresses the following questions is not sufficient.

---

# Succinct Scheduling

## Introduction

The domain of my language is one of scheduling.  The particular task at hand is coordinating a group of people to find a time when they can all schedule a recurring meeting time.  The reason this task is a good candidate for a DSL is because coordinating schedules is in part a problem of expressibility.  Those who are actively involved in scheduling will immediately recognize the need for such a DSL.  Currently, the state of the art options are either a human individual collecting schedules and determining the best time to meet or using a software such as [WhenIsGood](http://whenisgood.net/).

The first option places an undue burden on the organizer; they must sift through many different schedules to mechanically find the time which works for the most people.  While WhenIsGood and other sites allow this computation to occur by a machine it comes at the expense of expressibility.  The WhenIsGood would simply provide a grid of times and the user must manually toggle all the boxes which are not accurate.

Perhaps this is a decent method of data entry for a randomly generated schedule, but our schedules are not random, they have much more structure, similarity between days and patterns of freedom and occupation.  From this conception the idea for my DSL was born, that users should still be able express themselves easily while a computer can still do the manual work of looking over every time to see how many people are available.

[//]: # (This may be the most platform independent comment) Introduction: Describe your domain and motivate the need for a DSL (i.e., how could domain-experts use and benefit from a DSL?). What is the essence of your language, and why is it a good language for this domain?

Note: Your project description can serve as a good first draft of the introduction.

Language design details: Give a high-level overview of your language's design. Be sure to answer the following questions:

How does a user write programs in your language (e.g., do they type in commands, use a visual/graphical tool, speak, etc.)?
How does the syntax of your language help users write programmers more easily than the syntax of a general-purpose language?
What is the basic computation that your language performs (i.e., what is the computational model)?
What are the basic data structures in your DSL, if any? How does a the user create and manipulate data?
What are the basic control structures in your DSL, if any? How does the user specify or manipulate control flow?
What kind(s) of input does a program in your DSL require? What kind(s) of output does a program produce?
Error handling: How can programs go wrong, and how does your language communicate those errors to the user?
What tool support (e.g., error-checking, development environments) does your project provide?
Are there any other DSLs for this domain? If so, what are they, and how does your language compare to these other languages?
Note: Your language design overview can serve as a good first draft of the language design details section.

Example program(s): Provide one or more examples that give the casual reader a good sense of your language. Include inputs and outputs. Think of this section as "Tutorial By Example". You might combine this section with the previous one, i.e., use examples to help describe your language.

Language implementation: Describe your implementation. In particular, answer the following questions:

What host language did you use (i.e., in what language did you implement your DSL)? Why did you choose this host language (i.e., why is it well-suited for your language design)?
Is yours an external or an internal DSL (or some combination thereof)? Why is that the right design?
Provide an overview of the architecture of your language: front, middle, and back-end, along with any technologies used to implement these components.
"Parsing": How does your DSL take a user program and turn it into something that can be executed? How do the data and control structures of your DSL connect to the underlying semantic model?
Intermediate representation: What data structure(s) in the host language do you use to represent a program in your DSL?
Execution: How did you implement the computational model? Describe the structure of your code and any special programming techniques you used to implement your language. In particular, how do the semantics of your host language differ from the semantics of your DSL?
