# Design notebook entry

## Last week's critique

Sam's critique was super useful.  It helped point out various points in my design
which I had originally fixated on, but with the feedback of Sam we reached the conclusion
that the situations in which a user would actually use this feature (the
`free_subset_of(range, duration)` call) are actually quite rare.  Thus I was convinced
to forego the implementation of this call for this week, opting instead to focus on
the more minimal subset of the language, specifying certain days for which a pattern
of times is true.

Sam also provided some really great ideas for how to reduce the workload on the path to my
stretch goals while still providing some of the functionality to the end user, such as the
plan to report the scheduling assassin to the organizer so they may be removed and the
program run again.

I ended up taking all of the feedback to heart, postponing the implementations of
several features and incorporated the alternative plan to my "next steps" in the
meantime.

## Description

I finally made the final decision to stick with Rust as the host language for
the external DSL.  This meant a lot more research into the
[nom](http://rust.unhandledexpression.com/nom/) Rust parser library.

Open questions which remain are which internal data structure I should use
to hold the various `enum`s and `struct`ures (though I think some kind of
map would be appropriate).  I also am not sure how to incorporate the
eventual `free_subset_of` function into my internal representation; I think
it would require a rewrite.  However, as per my peer review group's advice
I've decided to go ahead with the basic `free(range)` syntax and implement
this basic parsing.

I also provided a read eval print loop at the file `repl.rs` which is
a binary which takes input and parses an `Entry` struct or fails.

The input `Monday:free(2pm-3pm)` is currently successfully parsed into the
following output:
```
Entry { days: [Monday], displacements: [Displacement { start: Time { hour: 2, meridiem: pm }, end: Time { hour: 4, meridiem: pm }, badness: 0 }] }
```

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

I also need to figure out how to best present the schedule input by the user,
hopefully with some sort of ascii printout.  Currently the debug output of the
structures is not the most useful for the user.

**What questions do you have for your critique partners? How can they best help
you?**

I definitely need to improve my error reporting when parsing.  Does anyone have
idea or references on how to best provide errors for parsing combinator languages?
(Does not need to be rust specific).

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

I spent 9 hours on the DSL this week!