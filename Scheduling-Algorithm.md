# Scheduling Algorithm
This will go a bit more into specifics of what exactly our scheduling algorithm needs to do, and some resources + different approaches we can take for it.


## Background
This is actually a pretty common problem/algorithm in the CS world, and as such there are a bunch of resources we can use to solve the problem. It is a form of a [constraint-satisfaction problem](https://en.wikipedia.org/wiki/Constraint_satisfaction_problem) and is [NP-Complete](https://en.wikipedia.org/wiki/NP-completeness).

Some common approaches include dynamic programming, genetic algorithms, and neural networks.

I'd rather avoid using overly-complex techniques like genetic algorithms and neural networks, but they're something to keep in mind.

## Goals for our Algorithm
We would like to be able to add priorities to schedules, including:
- Minimize time between courses
- Maximize average overall instructor GPA distribution
  - If an instructor doesn't have a GPA distribution for the course(first time teaching it), what GPA distribution should we set for them? How does a instructor with a GPA distribution of 2.0 compare with someone who hasn't taught the course before?
- Minimize distance between courses

Likewise, we'd also like each schedule to have a certain score, with a score of 100 being the most optimal possible course.

## Inputs
- List of courses(CSCE 221, CSCE 222, MATH 152, ENGL 104)
- Each course may only have a subset of sections that the user decided out of.
- Start/Stop times
- Break times

## Approach
Basic approach we can take

1) Retrieve all of the sections for courses that don't have particular sections specified.
2) Remove all of the sections whose times intersect with start/stop or break times.
3) ?