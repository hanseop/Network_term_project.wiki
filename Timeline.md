### 2017/10/10
**First team meeting**
- Project outline meeting, adopting mafia game idea.
- decided to make an online Mafia game based on socket programming.
<hr/>

### 2017/10/14
- "Network_term_project - Who is the mafia" Github page creation.
<hr/>

### 2017/10/17
**First proposal presentation**
<hr/>

### 2017/10/19
**Second team meeting**
- Based on the feedback from the presentation, we modified the project direction as follows.

![](https://github.com/hanseop/Network_term_project/blob/master/Modified_1.jpg)
![](https://github.com/hanseop/Network_term_project/blob/master/Modified_2.jpg)
![](https://github.com/hanseop/Network_term_project/blob/master/Modified_3.jpg)
<hr/>

### 2017/10/27
**Second proposal with assistant**
<hr/>

### 2017/10/28
- Main scenario(=story) designed of game
- Overall game logic designed
<hr/>

### 2017/10/31
- Project wiki page creation
<hr/>

### 2017/11/3
**third team meeting**
- designed the Java classes and methods necessary for the game.
- implemented the base code for the server and class.
<hr/>

### 2017/11/4
**Implemented on the server:**
User's job random assignment function, user's own job confirmation function, ability to confirm that seven users are connected.
<hr/>

### 2017/11/9
**Implemented on the Client:**
Game main screen GUI.

![](https://github.com/hanseop/Network_term_project/blob/master/main.png)
<hr/>

### 2017/11/10
**Implemented on the Client:**
pop-up function by clicking object on in-game.

![](https://github.com/hanseop/Network_term_project/blob/master/pop_1.png)
![](https://github.com/hanseop/Network_term_project/blob/master/pop_2.png)
<hr/>

### 2017/11/11
**Implemented on the Client:**
voting pop-up window.
![](https://github.com/hanseop/Network_term_project/blob/master/votingPop.JPG)
<hr/>

### 2017/11/15
**Implemented on the Client and Server:**
- add a voting function to pick whom each player wants to execute and calculate the voted number of each one.
- player who is picked most will just be exited from game.
<hr/>

### 2017/11/16
**Implemented on the Client:**
In combining room GUI and chatting window, there was a problem about deadlock.
<hr/>


### 2017/11/17
**Implemented on the server:**
add timer function to limit the time for one game in chatting.
If there are so much time, chatting will be last long.
If there are so little time, voting can be difficult for players.
So we decided the time limit is about 5 minutes for finding clues and discussions.
![](https://github.com/hanseop/Network_term_project/blob/master/timerPop.JPG)
<hr/>

### 2017/11/20
**Implemented on the Client:**
add a clue button to room GUI.
<hr/>

### 2017/11/25
**Implemented on the Server:**
add a job function for mafia, police and doctor.
<hr/>

### 2017/11/26
**Implemented on the Client:**
solving a problem about deadlock in combining between room GUI and chatting room.
<hr/>

### 2017/11/27
**Implemented on the Server:**
correcting errors in job function.
<hr/>

### 2017/11/30
**Implemented on the Server and Client:**
combine functions to one file.
if the player clicks the object, open a pop-up window about clues and start timer.
![](https://github.com/hanseop/Network_term_project/blob/master/objectSelection.JPG)
![](https://github.com/hanseop/Network_term_project/blob/master/pickedObject.JPG)
![](https://github.com/hanseop/Network_term_project/blob/master/notObjectSelect.JPG)
<hr/>

### 2017/12/6
**Implemented on the Server and Client:**
add broadcasting line for object, timer and job to alert to what players have to do.
![](https://github.com/hanseop/Network_term_project/blob/master/policePop.JPG)
![](https://github.com/hanseop/Network_term_project/blob/master/mafiaPop.JPG)
![](https://github.com/hanseop/Network_term_project/blob/master/doctorPop.JPG)

<hr/>

### 2017/12/7
**Implemented on the Server:**
- add a random allocating function to get clues for players.
not first come, first served => collision can be executed.
So, server pick 3 players randomly and picked-player choose clue step by step. 
<hr/>

### 2017/12/8
**Implemented on the Server:**
- adjust stories about object called clues for finding mafia.
- correcting errors in timer function, closing after 5 minutes.
- correcting functions about clues about that it will be just chatting after all objects are found.
<hr/>

### 2017/12/9
**Implemented on the Client:**
- add a function for help(about story) and alerting job and role to each player.
![](https://github.com/hanseop/Network_term_project/blob/master/gameStory.JPG)
![](https://github.com/hanseop/Network_term_project/blob/master/alertJob.JPG)
- finishing GUI-map which is clue-window.
<hr/>

### 2017/12/13
**GUI update:**
![](https://github.com/hanseop/Network_term_project/blob/master/up_open.png)
![](https://github.com/hanseop/Network_term_project/blob/master/dupnick.png)
![](https://github.com/hanseop/Network_term_project/blob/master/clue.png)
<hr/>

### 2017/12/19
**Implemented on the Server and Client:**
- Fixed a bug where jobs were reallocated when a user left the game.
- Fixed a bug where the game did not progress when the object was exhausted.
- Added a popup to show other users' job when watching a game.
<hr/>