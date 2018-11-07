## Problem Statement:

Tournaments are large events where multiple teams come from all over to compete against one another. It is a great way to meet new opponents, play in off-seasons, and bond with a team. There are many moving parts in scheduling a tournament due to all the different teams that can participate and all the games that can go on at once. To make scheduling of tournaments easier, we are proposing an application which can be used for hosting, scheduling, and setting up tournaments for players to compete in their favorite sports. We plan to implement this in the following ways. 

## Project Description:

### Main Users:
1. Player
2. Coach
3. Manager

### Main Domain Objects:
1. Team
2. Game
3. Post

### Overall Design
For our 3 human users in our domain, we chose Player, Coach and Manager. A User is a base class with contact information and information to sign into the application. Player, Coach, and Manager all extend User and have different privileges in our domain. Players can play on Teams, which are lead by Coaches. Games are managed by a Manager and Teams compete in different Games. Players can also endorse each other. Coaches invite players to Teams. Managers also approve Coaches to create Teams. Teams will have a Team page and Games will have a Game page, of which Users can write TeamPosts and GamePosts to, respectively (both inherit from Post). 

### User Goals
_Player_
1. Create, edit, and delete their own Posts on at Team page or Game page
2. Join a Team
3. Endorse other Players

_Coach_
1. Create, edit, and delete their own Posts on at Team page or Game page
2. Manage their Teams (CRUD)
3. Manage Player invites/roster associated with those Teams

_Manager_
1. Manage games (CRUD)
2. Manage Teams associated with those Games
3. Update Scores for Teams that play Games

### User &lrarr; User Interactions
_Player_ 
 1. Endorse other Players (Many &rarr; Many)
 2. Be invited by a Coach to a Team (Many &rarr; Many)
 3. Get suspended by a Manager (Many &rarr; Many)

_Coach_
1. Invite Players to a Team (Many &rarr; Many)
2. Be approved by Managers for creating Teams (Many &rarr; One)

_Manager_
1. Approve Coaches for creating Teams (One &rarr; Many)
2. Suspend Players for a time period (Many &rarr; Many)

### User &lrarr; Domain Interactions
_Player_
1. Post on a Team page (One &rarr; Many)
2. Post on a Game page (One &rarr; Many)
3. Join a Team (Many &rarr; Many)

_Coach_
1. Post on a Team page (One &rarr; Many)
2. Post on a Game page (One &rarr; Many)
3. Manage a Team (CRUD) and its Player invites/roster (One &rarr; Many)

_Manager_
1. Post on a Team page (One &rarr; Many)
2. Post on a Game page (One &rarr; Many)
3. Manage Games and manage Teams associated with games (One &rarr; Many)
4. Manage Scores for Teams that play a Game (One &rarr; Many)

### Domain &lrarr; Domain Interactions
_Post_
1. Post a GamePost (inherited from Post) on a Game page (Many &rarr; One)
2. Post a TeamPost (inherited from Post) on a Team page (Many &rarr; One)

_Team_
1. TeamPosts (inherited from Post) posted to the Team page (One &rarr; Many)
2. Teams play games and have results for their score in those games (Many &rarr; Many)

_Game_
1. GamePosts (inherited from Post) posted to the Game page (One &rarr; Many)
2. Teams play games and have results for their score in those games (Many &rarr; Many)

## API Design Choice:

In sports, player game/health statistics are a very important use case in determining how viable of a candidate a certain Player is at a particular sport. In this application we intend on using Fitbit’s Health API to discover players health statistics and display them on individual Player pages. These Player pages would show contact information, basic attributes about a Player, as well as information ranging from a Players physical activity levels to a Players average heart rate, to useful information about a Players sleep patterns and general wellbeing. This API can be found at this link: https://dev.fitbit.com. We chose Fitbit due to its high popularity and believe that it would integrate well with our application.