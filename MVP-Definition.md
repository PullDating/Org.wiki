The goal of the Minimum Viable Product is to provide a functional replacement to the basic elements of a dating application, without the for-profit motive. This will consist of a relatively similar frontend, with a backend matching algorithm that isn't designed to hook users. All we need to do is remove the intentional manipulation on the backend. 

We don't have to reinvent the wheel here, existing apps have the majority of the desired functionality, so it makes sense to start with a decent one as a base. Start by copying Hinge UI and then remove/add elements. Then make our own design and backend. 

User Journey
- person signs up for application
- goes to profile creation, and makes their profile
- sets their filters
- goes to the home page, and starts swiping on people they find attractive
- get match
- chats with match
- leaves app

Overall Structure: 

Flutter
Postgres
server? Not javascript hopefullly. Java maybe? Springboot? Ideally one with Types and Threads. 
REST api between them. 


# Features (with reasoning):


Profile Elements: Consider referencing apps that do a good job ex Hinge/OkCupid. 
- Gender? Sex? 



## Matching Algorithm:

- do we push people that liked you higher in the stack? Or put them in another stack so that they are visible? 
- what is the best database engine for distance queries and filtering. 

- each person is in a grid square of NxN, then there are 8 grids around theirs. So when you do the distance calc, you simply match based on the Union of your grid and the 8 surrounding grids


# Routes:


## Visual Design:
