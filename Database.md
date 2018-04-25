![](https://github.com/zihanyu1995/chatroom/blob/master/doc/WX20180413-130312@2x.png?raw=true)
  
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