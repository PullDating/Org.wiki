User Journey
- person signs up for application
- goes to profile creation, and makes their profile
- sets their filters
- goes to the home page, and starts swiping on people they find attractive
- get match
- chats with match
- leaves app

start by copying Hinge UI and then remove/add elements. Then make our own design and backend. 


Overall Structure: 

Flutter
Postgres
server? Not javascript hopefullly. Java maybe? Springboot? Ideally one with Types and Threads. 
REST api between them. 


# Features (with reasoning):




- constructive anonymous feedback? 
- comment system like hinge.
- limiting number of concurrent matches? 

In a typical dating app, the user is allowed to match with an infinite number of users at once. They are not required to unmatch an existing person in order to match with another. In Pull, the number of concurrent users will be limited to ( X TBD between 3-10). This means that at any given time, each user on Pull will only be able to be talking to X people at a time. Once they have filled up X spots, they will be taken out of the potential dating pool, and not be shown to any new people. In order to match with new people, they will have to unmatch one of their existing matches, this is expanded on later.

While being able to match with more people seems intuitive like it would result in the best outcomes, science shows that an overwhelm of choices actually makes it harder to make a decision. The result of this is that people invest very little effort and time in any given conversation, which results in ghosting, low message counts, and very few actual connections.
By limiting the number of people that another person can talk to at a given time, they are likely to invest more time talking to those people and give them a real shot, leading to a higher conversion rate from the app into real life.
Since the number of people that your match is also talking to is limited, you can get a much better indication that the people you are talking to you are actually considering you to date/hookup etc and are not talking to many other people.
The number X will be determined by science with further research and survey.
The reason they are taken out of the dating pool is to ensure that other people on the platform are only swiping on people that are viable candidates and are open to finding new people to date at the time.
Another benefit of only allowing a smaller number of concurrent matches is that it siloes negative actors and makes it easier to contain their impacts.
Forcing people to unmatch explicitly also prevents ghosting, since there will be a clear termination of dying conversations. This also gives the ability to collect user feedback.

- extensive filters ?

On almost all paid dating apps, they either entirely or partially restrict the filters that you are allowed to use behind a paywall. Additionally, some, do not collect enough information to make good pairings. The result of this is that people that are obviously incompatible are shown to each other, which simply instigates negative interactions. On Pull, the user will have access to a wide number of filters and properties to select from so that they have the maximum freedom over their dating choices.

People should have the control over who they want to see as potential matches, even if it reduces the total number of options they have
They should then be informed using statistics of how their decisions are limiting their options.
Sorting through users, especially in a large city, without filters is an annoying and ineffective way to look at dating options. All users should have the ability to apply as many filters as they want.
In order to support filtering, people will need to add more to their profiles. This will give potential matches more knowledge about the person and give rise to easier conversations.

- Extensive reporting system / user moderation? 

"Red Flag" system where it shows problems that they have been reported for. 

also things like all phhotos are group photos, face is hard to see etc. 

Unmatching people will be far more common on this platform than in other apps because it is required in order to match with new people. This gives the opportunity for some very valuable feedback. When unmatching, there will of course be the option to report a person for really negative behaviour. However, on our app, there will also be options that are softer and allow more nuance. There will be a feedback mechanism to report things that are not "reportable", but still negative, such as ghosting, gaslighting, being pushy, etc. There will also be ways to give constructive criticism from a preset list so that the person being unmatched has some way to learn and improve their behaviour. Additionally, when unmatched, there must be a feedback system for that person to respond in kind, otherwise, it would result in a race to be the first to report in some situations. All this feedback will be invaluable for the algorithm to determine which users are good fits for others, and to remove bad actors from the system.

Bots are prevalent throughout online dating platforms and damage the user experience, and try to scam.
People marketing Only-fans and other adult content are prevalent and trick people into thinking they have a real chance at a connection.
Some users on the platform are rude, insult others, ghost, or otherwise take actions that harm others, without any recourse from the other party.
The profit incentive of regular apps makes them hesitant to remove bad users, since these users can become some of their most profitable, but it harms the experience for their victims.
removing bad men from the platform is especially important for women's safety and will hopefully attract women to the platform.

- aggregate statistics? 


Within the app there will be a page where you can see your personal statistics including things such as:
how many people you have liked
how many people have liked you
average number of times people like your profile per day
what percentage of the people in your area meet your filters
what percentage of people's filters in the area you qualify for
how many matches you've had
The most common feedback your matches have given you
Users will also be able to view overall statistics:
average number of times a profile gets liked per day
how different characteristics of a profile impact the chance of being liked
how many people are in a given area
the gender ratio on the app, and within a local regionetc.

People should have the ability to see what is happening, both with their profile and in general. This allows people to determine if the issues they are facing are due to their profile, or due to the general demographics. This promotes transparency and helps show that we are not trying to manipulate the numbers in favour of profit.

- hiding inactive profile? 
> After a certain amount of time without a user logging into the application, their profile is hidden from the general population. This means they will no longer be on the swiping queue of the app. Additionally, their current matches will see an indicator that they are inactive.
- Read receipts, last online indicators? 
> some kind of indicator if the other person has seen your message. Additionally on all profiles there would be some indication if they're online, and for how long. Read receipts are important for reducing ghosting, because you can tell if someone has read it and chosen not to respond. Last online indicators allow you to detect a stale match, as well as avoid matching with people that are not actively using app. 



Profile Elements: Consider referencing apps that do a good job ex Hinge/OkCupid. 
- Gender? Sex? 



## Matching Algorithm: 

- do we push people that liked you higher in the stack? Or put them in another stack so that they are visible? 
- what is the best database engine for distance queries and filtering. 

- each person is in a grid square of NxN, then there are 8 grids around theirs. So when you do the distance calc, you simply match based on the Union of your grid and the 8 surrounding grids


# Routes:


## Visual Design:
