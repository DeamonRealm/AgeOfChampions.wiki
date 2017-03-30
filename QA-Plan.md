# **Control**
### Release bughunt
Every time a release is made the team will have a QA testing session to ensure that everything new in the release is well
implemented and (almost) free of bugs.    
The team members participating and the duration of the QA session will vary depending on the elements implemented in the
new release.  

During the Release of an important version such as and Alpha, Beta... all members of the team will take part on take part on the QA session, and spent 2-3 days fixing the bugs found until only low priority bugs remain.


### Weekly test
Every week the head of QA will perform a quick test session of about 30 minutes to search for critical and major bugs.   
If the QA head thinks that an exhaustive test is needed more team members will be added to the weekly test.


### External test
During the release of an important version of the game several external test will be done not only to help with bug finding but also to ensure that the game is fun to play to other people.  



# **Workflow** 
![QA_workflow1](http://i.imgur.com/riYRVVA.jpg)

When the development team makes a release the team will  start a release bug-hunt to find all the bugs we can, in the case that we find a critical bug it will be communicated to the QA head, when the QA head confirms that it is indeed a critical bug he will call the code head in order to fix the bug as quickly has possible and make a new release to act as a patch of the previous one.  
If the bug found is considered as non-critical the bug will be send to the issues backlog where the QA head will make sure that is not a duplicate or a false report and then mark it as ready to be fixed, the development team will then fix it for the next release or leave it depending on its priority.

In the case that an external test is made the procedure when handling bugs will be the same as the one for the release bug-hunt.

![QA_workflow2](http://i.imgur.com/5gLKigy.jpg)

The workflow on the weekly test will be a little different from the other ones, since it won't usually match with the release date.  
The weekly test will be used as a tool to ensure that the progress made during development phases has as less bugs as possible, so it will be done in parallel with de development. During the time of the weekly test the QA head and another team member if it is necessary will be testing the current state of the project, when a non-critical bug is found they will make sure that is not a duplicate, mark it as ready ti fix and send it back to the development team to handle it depending on its priority. When the bug found is considered critical the QA head will contact the code head to stop current development and focus their efforts on fixing the bug.

# **Classification**

Alongside with github issues we will be using waffle.io tool to help us organize how the issues are fixed.   
If you want to help us find bugs you can enter on out [Waffle.io board](https://waffle.io/DeamonRealm/Age_of_Empires_II/join).

### Title
Brief description of the bug


### Build
The build in which the bug was found.


### Type
Which area the bug affects.  
Art, code, UI... 

### Severity    
The impact the bug has on the game.    
* **Critical:** The bug causes the game to crash or makes game progress impossible.
* **Major:** The bug has heavy impact on the gameplay, makeing proression a hard task or partially blocking it.
* **Minor:** The bug has little to non effect on the gameplay.

### Priority   
The priority defines how important is to fix the bug.  
* **Urgent:** Has to be fixed right now, further advance in the code is forbidden until this bug has been fixed. The next build cannot be released with this type of bug.
* **High:** Must be fixed as early as possible.
* **Normal:** Sould be fixed as soon as possible but it may be at the next release.
* **Low:** Fixing this should be done after all the other proprity bugs are fixed.

### Steps to reproduce   
Brief despcription on how to reproduce the bug.

### Frequency
How often the bug happens when doing the steps to reproduce.    
Written in a  fraction format (X/Y).

### Screenshot
A screenshot of the bug. Optional but it will be really apreciated.

## [Previous](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/Tech-Document) [Next](https://github.com/DeamonRealm/Age_of_Empires_II/wiki/Production-Plan)