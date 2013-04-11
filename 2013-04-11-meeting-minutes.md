# 11:25 AM
* Shane B.  I am convinced static typing must die. It is just premature optimization
* Shane B.  at least -required- static typing
* Jason S.  **i believe programming should be like star trek**
* Shane B.  ?
* Jason S.  when they tell the computer to do something, they describe the broad logic and then refine their program based upon feedback from the computer
* Shane B.  yes! in principle that is exactly the goal; I am thinking a lot about a "**postpone everything**" methodology. Put off everything until it absolutely must be added. This is a bit like lazy evaluation generalized to all aspects of development.
* Jason S.  yeah; btw, **i am enamored with promises and lazy evaluation**, in general
* Shane B.  What is the absolute minimum you have to tell the computer to get your logic executing. Then refine where needed. Any you can do it all at runtime - so you can write meta-code to further simplify your "minimum logic". I think lazy eval is great - like the new Active-Record query builder
* Jason S.  yeah
* Shane B.  I think it is 99% a library design issue, though there may be a few key language-level features that are key
* Jason S.  its worth articulating that the actions in programming fall into a few different camps; there's getting the logic right, handing error cases, worrying about speed/efficiency, and probably just a couple others
* Shane B.  yes! and a lot of the time is spent just iterating on the logic; you shouldn't worry about anything else until that is right; and you should be able to go back to the logic even if you started handling error cases & speed without having to worry about the error and speed code. It should be easy to either remove or ignore (if it is still relevent)