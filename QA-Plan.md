#**Control**
###Release bughunt
Every time a release is made the team will have a QA testing session to ensure that everything new in the release is well
implemented and (almost) free of bugs.    
The team members participating and the duration of the QA session will vary depending on the elements implemented in the
new release.  

During the Release of an important version such as and Alpha, Beta... all members of the team will take part on take part on the QA session, and spent 2-3 days fixing the bugs found until only low priority bugs remain.


###Weekly test
Every week the head of QA will perform a quick test session of about 30 minutes to search for critical and major bugs.   
If the QA head thinks that an exhaustive test is needed more team members will be added to the weekly test.


###External test
During the release of an important version of the game several external test will be done not only to help with bug finding but also to ensure that the game is fun to play to other people.  



#**Workflow** 
![QA_workflow1](http://i.imgur.com/riYRVVA.jpg)



![QA_workflow2](http://i.imgur.com/5gLKigy.jpg)

#**Classification**

Alongside with github issues we will be using waffle.io tool to help us organize how the issues are fixed.   
If you want to help us find bugs you can enter on out [Waffle.io board](https://waffle.io/DeamonRealm/Age_of_Empires_II/join).

###Title
Brief description of the bug


###Build
The build in which the bug was found.


###Type
Which area the bug affects.  
Art, code, UI... 

###Severity    
The impact the bug has on the game.    
* **Critical:** The bug causes the game to crash or makes game progress impossible.
* **Major:** The bug has heavy impact on the gameplay, makeing proression a hard task or partially blocking it.
* **Minor:** The bug has little to non effect on the gameplay.

###Priority   
The priority defines how important is to fix the bug.  
* **Urgent:** Has to be fixed right now, further advance in the code is forbidden until this bug has been fixed. The next build cannot be released with this type of bug.
* **High:** Must be fixed as early as possible.
* **Normal:** Sould be fixed as soon as possible but it may be at the next release.
* **Low:** Fixing this should be done after all the other proprity bugs are fixed.

###Steps to reproduce   
Brief despcription on how to reproduce the bug.

###Frequency
How often the bug happens when doing the steps to reproduce.    
Written in a  fraction format (X/Y).

###Screenshot
A screenshot of the bug. Optional but it will be really apreciated.

## [Previous](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/Tech-Document) [Next](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/Production-Plan)