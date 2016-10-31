# Project description

This project aims to develop a language which can help users express their schedule.

## Motivation

I came up with the idea when I needed to fill out many of these schedules for all the different organizations whose meetings I attend.

At least for my schedule, I found that there were many patterns which would have been easier to describe than painting the same pattern of boxes over several different days. There are also some relationships that are not just difficult, but actually impossible to currently express, such as variability preference of how well a certain time fits, or the "I can make any of these hours work, but not all of them at the same time." situation.

I am excited about trying to make the language integrate with existing calendar formats, since this would involve finding a clever abstraction for all the information which could serve as a medium between the natural / intuitive language with which users would describe their schedule, and the highly structured data of an exported Google Calendar or iCal instance.

## Language domain

The essential gap I am trying to bridge is that of language. I hope to provide users with a better way of expressing their schedules, to satisfy two specific goals:

    Less redundancy: No need to paint the same pattern over multiple weeks.
    More detailed information: Can specify a range of availability rather than a binary variable for each time slot.

A simple calendar or WhenIsGood does not allow for this level of expressiveness. An user actually writing text (such as in the email scenario) does allow for arbitrarily high expressivenes, but would then shift the burden of interpreting users' availability onto another user (the organizer). My language hopes to reach in the middle, allowing greater expressiveness than other common scheduling tools, without shifting the burden of interpreting this extra information onto the user.

## Language design

The users should write their schedule in a text file or provide an .ical file (generated from Google calendar or apple calendar, for users who do not want or need the increased expressiveness and concision provided by my DSL, but would still like to schedule with others who do use the DSL).

It should be easy to describe when are the great, good, bad, and terrible times to meet (likely default values of great and terrible respectively). It should also be possible to express more complicated dependencies, such as a preference for a meeting time that coincides or avoids another group member, or a freedom in a 3 hour block where only 1 block can be scheduled at a time.

It should be very difficult to do perform functions unrelated to scheduling, such as arithmetic, nested control flow, or see implementation details.
