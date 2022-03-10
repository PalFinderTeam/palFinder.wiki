# Summary

Each member (in alphabetical order) writes a few sentences about any problems they encountered in terms of process, what they should have done instead, and how they will improve in the future. No low-level details.

## Antoine

I had to spend a lot of time understanding how kotlin is different from java, so I was only able to finish half of my tasks.
I also had some problems because I started with a copy/paste of xml code found on stackoverflow, which didn't work and I spent much time understanding where I failed.
But in the end I was still able to achieve my main task and provide a usable list of Meetups

## Christian

I worked on the Meetup Class and the Meetup creation Activity. I added Fragments to ask the user a date and time. I have a few issue with what time class to use due to the API level of the project, but this is solved know since we can change the min API.

Later on, I fixed my problem with the Date and finished the Meetup Creation & Meetup View. But there are missing a lot a feature due to the dependency to other modules.

## Daniel

I worked on the class that will hold information on a user, and injected this information in a profile page that I’ve design. I had specific trouble with finding the right class for dates, because the min API didn’t allow advanced time classes. So I had to use a deprecated one

I was completely new to android development and kotlin, so I had to take some time to look at a few tutorials. Also I want to spend more time on learning more of the basics for the future.

I finished what I was planning to do, but will continue this user related feature by fetching and adding the user’s profile picture to the activity. I will also change the deprecated date class

## Louca (Scrum Master)

I managed to implement the google login, even though some functions used are marked as deprecated. This could be part of a futur sprint. Both the firebase setup and google login took more time than I thought, and I couldn't complete the tests for thoses tasks. This will be reported onto the next sprint.

Globally, I underestimated the time needed for the tasks I chose, and I will be more careful in the next sprints to evaluate the amount of worked needed.

## Patrick
I had to spend some time at the beginning to learn some Kotlin basics because it was the first time I used it. I also had to learn how work the Google Map API. I managed to implement it but I spent lot of time trying to understand how to test with the API without really managing to do it. Creating the Map Activity took very little time because it is automated. Completing the test for the map will be reported onto the next sprint. Next time I will start first by reading the docs then trying to implement it and not to try to do both at the same time.

## Zacharie
I tried to follow android's best practice in term of app structure, which forces me to read quite a lot of documentation but I still ended up implementing the features in a reasonable amount of time, and learned some useful things along the way.
Following this architecture also made testing much harder (impossible) which lead most of my code in an untested state.
Unfortunately I also encountered a nasty bug in Jacoco that broke the whole ci pipeline, and I had to spend quite some time fixing it since it could not be postponed to the next sprint. This made me exceed the time estimates, but these kind of bugs should be quite extraordinary and should not be too much present during next sprints.
Overall I will try to keep the same workflow for the next sprint and hopefully won't have weird bug along the way.

## Overall team

Concerning the attributed tasks at the beginning of the sprint, all but 1 task (filtering list) could be implemented. The team struggled with the testing part and we had too postpone some test implementation for the next sprint. Overall, the team underestimated the test/architecture challenges. The communication could be improved, especially during the early phase of the sprint, when attributing tasks and reviewing the code (make earlier draft even if incomplete).