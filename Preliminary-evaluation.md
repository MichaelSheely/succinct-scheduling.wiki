# Preliminary Evaluation

Provide some analysis of the work you've done so far. Place your evaluation in the appropriate wiki page. Be sure to address the following issues:

During the studio session during which we could gather feedback from peers, I asked the other members of my group to attempt to input their own schedules (into a text file) for the upcoming week and showed them my example syntax slide so that they would know the structure of the language.  It helped me learn that something a little more structured than an example slide would be helpful (one member asked for the grammar).  I think the actual grammar of the language would be a bit obtuse for most users, but it helped remind me that providing high quality documentation would be essential for first time users.

I was definitely pleased with the way users sometimes forgot to leave spaces around their times.  Although I have not implemented it yet, I planned to implement whitespace insensitivity from the start, so I was happy to see that it would be useful.

Some of the great feedback I received from the November 14 studio class:
 * Specifying a day required too many keypresses
 * Make sure you handle partially overlapping times (such as the conflicting free(11:30am - 12:30pm) and busy(12:00pm - 1pm) )
 * Want a shorthand for if you are busy for an entire day
 * Importance of whitespace insensitivity

Outside of the studio class, the primary complaint was that the requirement to use parenthesis with a function call-like syntax was annoying, they shouldn't be needed or at least they should be optional.

Of of the big changes from my initial plan was that I hoped to make use of a constraint satisfaction engine, but at this point I am planning to forgo that attempt in favor of simply writing a simple, brute force algorithm to search for a good time to meet.  This was mainly a time and complexity issue, in that I didn't want to learn a whole new set of tools or another DSL just to implement mine.  The key feature I am providing is the language, a new back-end system to actually find the optimal meeting time could be plugged in in place of my toy version.

Still remaining are three major points:
 * Implementation of a tiny "organizer language" to describe the total window of possible meeting times
 * Improved error reporting to help users see where the parser failed
 * Tweaks to existing syntax to make it more intuitive and less repetitive