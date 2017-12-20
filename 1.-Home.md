# **Who is the MAFIA?**
## **Goal**
* To provide interesting mysterious game for users based on client-server application
<hr/>

## **Project description**
### **1. Scenario**
* There were 8 people in the pension to enjoy their vacation. One of the person was mafia and the mafia murdered one of the client whose social status was very high. So all of the people in pension gathered in the room where the murder was committed, and they have to find out the mafia with the clue to survive in the pension.

### **2. Room map**
* Inside the room, there is a dead body and the items are messed up. Each turn, 7 users survey up to 4 items. The server will provide the explanation or the description of the selected item to the user (Only to the user who selected the item).

### **3. Voting through discussion**
* Users can chat each other. Users can chat about who they suspect with the given information (description of item). And finally, they can vote who is the mafia.
And mafia can also choose the user to murder.
<hr/>

## **Modified**
1. We reduced the rate of psychological factor and introduced logical reasoning into the game.
2. We added "map & clue finding" content to existing mafia game.
<hr/>

## **Contents**
### **1. Room Map**
* If users choose item, the server provides information about the object
* Many objects are messed up in the room

### **2. Voting**
* Users can vote who they think the mafia is.
* Mafia can also choose the user to murder
* Doctor can choose one user to save.

### **3. Logical reasoning**
* Each item in the map has a close relationship.
* For example, if the clues coming from three items are A, B, and C, and each clue has the following logical associations If A -> B and B -> C, then A -> C.
* The mafia is inferred through the collection of these clues and logical reasoning.
* The mafia disguises as a citizen and finds clues(=items). The mafia can hide their position by lying about the clue they have found. Likewise, citizens can disseminate false information about clues.
<hr/>

## **Key Features**
### **1. No need to gather in specific space**
* Users can simply enjoy game in online.
### **2. No need for chairperson (server will act as a host)**
* In offline mafia game, the host must exist to progress the game, but online mafia game does not need the host 
### **3. Add Reasoning point in the game**
* Traditional mafia game only rely on psychological factor, but this game add many items that can infer "who is the mafia". The user gets a clue as he examines the item(=object). Based on this, we can imply who is mafia.
<hr/>

## **Operation Manual**
1. Wait until 7 users gather.
1. Each user takes one position within citizen, mafia, doctor, etc... (This is specified by the server at random)
1. 7 users survey up to 4 items per day time, and they can discuss with each other  
(with clue that they have found).
1. They can vote who is the mafia, and the user who has chosen to be a mafia is chat banned.
1. In night times, mafia kill one person or not.
1. In night times, doctor can save  one person(even if the person who mafia has picked).
1. Repeat 1~6
1. When all mafia is dead, or just two citizen left then game ends.
<hr/>

## **Time Line**
![](https://github.com/hanseop/Network_term_project/blob/master/plan.png?raw=true)
<hr/>

## **Role of each member**
**임석빈**
-	3 minutes proposal
-	Client programming
-	GUI

**신한섭**
-	Provide mafia game idea, Idea Planning
-	Manage github 
-	Server programming

**양한진**
-	Final proposal
-	Client programming
-	Prepare middle proposal 

**이슬이**
-	Prepare powerpoint slides
-	Provide scenario idea & map idea
-	Server programming
<hr/>

## **Approximate configuration**
![](https://github.com/hanseop/Network_term_project/blob/master/configuration1.png?raw=true)

(The map (x, y), the divided 7 * 7 grid. Objects are placed on the grid.)

![](https://github.com/hanseop/Network_term_project/blob/master/configuration2.png?raw=true)
![](https://github.com/hanseop/Network_term_project/blob/master/configuration3.png?raw=true)
![](https://github.com/hanseop/Network_term_project/blob/master/configuration4.png?raw=true)