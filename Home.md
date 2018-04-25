We provide a social network designed to effectively support people with important information and allow them to know about their friends and family in case of natural disasters like earthquake, tsunami, tornado, wildfire, etc.  
## [Technical Constraints](https://github.com/zihanyu1995/chatroom/wiki/Technical-Constraints)
# Technical Constraints
App server is deployed on a cloud platform, Heroku.  
Clients connect to the app server via their computer or mobile phone browsers.  
Use Angular for the front-end, Node.js with express and PostgreSQL database for the back-end. 
System has a RESTful API - should function with and without UI. 
System supports real-time dynamic updates. 
 
# High-Level Functional Requirements  
A Citizen can join the community by providing a username and password, or other optional information. The Citizen is added to the ESN directory. He can see himself listed in the directory, along with other citizens.  
A Citizen can share her status.  
A Citizen can post a message on a public wall (visible to everyone in the community).  
A Citizen can chat privately with another Citizen.  
A Citizen can search for any information stored in the system.   
The Coordinator can post a public announcement.  
The Administrator can change the profile information related to a user.  

# Responsibilities of Main Components  
**Models:** encapsulate data and behavior for entities of the system, main models are node.js.  
**Controllers:**  accepts user interaction and control flow by send it to corresponding components.  
**Views: **subscribe to model and update front-end layout according to information received.  

# Modules Design  
## Join Community  
### ➢Analysis Classes  
➢Entity Classes  
      ○	User  
➢Boundary Classes  
      ○	JoinCommunityInterface  
➢Control Classes  
      ○	JoinCommunityController  
➢Mapping  
**Analysis Class:**	Implementation element  
**JoinCommunityInterface:**	public/javascripts/joinCommunity.js  
**JoinCommunityController:**	routes/JoinCommunityController.js  
**User:**	models/Users.js  

## Chat Publicly  
###➢	Analysis Classes  
➢Entity Classes  
     ○ Message  
➢	Boundary Classes  
     ○ ChatPubliclyInterface  
➢	Control Classes  
     ○ ChatPubliclyController  

### ➢	Mapping  
**Analysis Class:**   Implementation element  
**ChatPubliclyInterface:**	public/javascripts/chatPublicly.js   
**ChatPubliclyController:**	ChatPubliclyController.js  
**Message:**	models/Messages.js  
 
# Database:  
CREATE TABLE users (  
  id SERIAL PRIMARY KEY,  
  username TEXT NOT NULL UNIQUE,  
  password TEXT NOT NULL,  
  status INTEGER DEFAULT 4, -- 1:ok, 2: help, 3: emergency, 4:undefined  
  privilege INTEGER DEFAULT 0, -- 0:Citizen, 1: Coordinator, 2:Administrator  
  active BOOLEAN DEFAULT true  
);  
  
CREATE TABLE messages (  
  id SERIAL PRIMARY KEY,  
  sendtime TEXT,  
  message TEXT,  
  fromuser INTEGER NOT NULL,  
  touser INTEGER NOT NULL,  
  status INTEGER DEFAULT 4,  
  vote INTEGER DEFAULT 0  
);  
  
CREATE TABLE announcements (  
  id SERIAL PRIMARY KEY,  
  userid INTEGER,  
  sendtime TEXT,  
  announcement TEXT  
);  
  
CREATE TABLE friends (  
  id SERIAL PRIMARY KEY,  
  uid1 INTEGER,  
  uid2 INTEGER  
);  
  
CREATE TABLE requests (  
  fromuser INTEGER,  
  touser INTEGER,  
  PRIMARY KEY(fromuser,touser)  
);  
  
CREATE TABLE statusChangeHistory (  
  id SERIAL PRIMARY KEY,  
  userid INTEGER,  
  status INTEGER,  
  sendtime TEXT  
);  
  
# Milestone (15/02 ~ 13/04)
First week: Designed the title and technology of the project.  
  
Second week: Learn about related framework and languages.
  
Third week: Design backend part of login, register.  
  
Fourth week: Design backend part of chating and annoucement, frontend part of login and chating.  
  
Fifth week: Design frontend.  
  
Sixth week: Design database.  
  
Seventh week: Add new function like private chating and friend status.  
  
Before: We have implemented the features regarding public chatting, making friends and show friend status for each user. And design databases for all the functions.   
  
This week: Deploy it on the heroku. Add foreign key and some other constraints to database. Bug fix. Draw squence diagram and class diagram.   
    

   
Next week: Test and prepare for presentation.  
  
![](https://github.com/zihanyu1995/chatroom/blob/master/doc/WX20180413-130312@2x.png?raw=true)
![](https://github.com/zihanyu1995/chatroom/blob/master/doc/1.png?raw=true)
![](https://github.com/zihanyu1995/chatroom/blob/master/doc/2.png?raw=true)
![](https://github.com/zihanyu1995/chatroom/blob/master/doc/3.png?raw=true)
![](https://github.com/zihanyu1995/chatroom/blob/master/doc/4.png?raw=true)