## Audit Trail

### Background

Imagine that we capture the census information at the "ABC shelter" on March 1, 2017. We capture the census information about 8pm, 10pm, midnight, and 2am.   We come up with the following numbers; 20, 22, 24, 25.

All fine, right?  Here comes the problem.  We learn two days later that the 2am census was ACTUALLY 27.

How do we model that? Does each census entry have an audit trail that tracks changes to the census entry?  Is it important to know that it used to be 25 but now is 27?  What if the mayor had a report from back when it was 25 and we give them a new report and it doesn't match?

This is where software development gets fun.   But we have to deal with this.   I think it could be ok if we have an audit trail, as long as we can ask the question with a "knowledge date" so we could say:  what was the census information that we thought was correct as of march 2?
 
then we could reproduce the report the mayor has.  We could explain why the new reports look different. 

### Links

https://martinfowler.com/eaaDev/timeNarrative.html

http://www.step-10.com/SoftwareDesign/ModellingInColour/Moment-Interval.html

