# Story Points

## Table of Contents

1. [Story Point Values](#story-point-values)
2. [What is a Story Point?](#what-is-a-story-point)
3. [Steps to Assign Story Points](#steps-to-assign-story-points)

## Story Point Values

Aquametric uses the Fibonacci sequence as the values for story points which is the sequence of numbers where every value is the sum of the previous two numbers in the sequence. The actual Fibonacci sequence starts with `0, 1, 1, ...` but for the sake of simplicity we exclude the first two numbers to get `1, 2, 3, 5, 8, ...`. Story points are called 'Weights' on Gitlab.

## What is a Story Point?

- Story points are a way to measure the overall effort to complete a task, this includes a combination of:
   - Amount of work
   - Technical complexity
   - Risk and uncertainty. (E.g. Using a new and unfamiliar technology)
- Story points are not the same as time estimates because they scale **relative to the other tasks**, there is no universal story point value. 
   - A story point with a value 5 in one sprint may be a value 8 in other.
   - Do not equate them to hours or days.
- Story points scores are assigned relative to other tasks. If Task A is given a score of 2 and Task B is 4x the amount effort, then Task B should be given a score of 2 x 4 = 8.
- You can think of each story point score as roughly 60% more work than the previous because each number in the Fibonacci sequence (except the first few) is ~60% bigger than the one before it.

## Steps to Assign Story Points

1. Determine the task that will take the least amount of effort and assign it a story point score of 1.
2. Determine the task that will take the most effort and figure out how much more work it is relative to the task with a score of 1. Assign it an appropriate story point score.
3. You now have the two ends of the scale, go through every other tasks and place each somewhere in-between relative to the highest and lowest.

