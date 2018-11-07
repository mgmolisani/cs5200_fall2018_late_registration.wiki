### Problem Statement:

* In this application, we see a use case in hosting, scheduling, and setting up tournaments for players to compete in their favorite sports. 

### Project Description:

* Main Users: Player, Coach, Manager
* Main Domain Objects: Team, Game, Post

* For our 3 human users in our domain, we chose Player, Coach and Manager. A User is a base class with contact information and information to sign into the application. Player, Coach, and Manager all extend User and have different privileges in our domain. Players can play on Teams, which are lead by Coaches. Coaches and Games are lead by a Manager. Teams compete in different Games and Games are scheduled by the Manager. Team team will have a TeamPage, games will have a GamePage, of which team members and players can write Posts to any TeamPage or GamePage. 

* As for goals, a Player should be able to post on at TeamPage or GamePage, join a Team, and endorse other Players. Coaches should be able to post on at TeamPage or GamePage, manage Teams, and manage Players associated with those Teams. Lastly, Managers manage games, mange Teams associated with those Games, and update Scores,

* For user-to-user interactions, Players can endorse other Players, be invited by a Coach, and suspended by a Manager. Coaches can manager Players, invite Players to a Team, and be endorsed by Managers. Managers can endorse Coaches and suspend Players. As for user-to-domain-object interactions, Players can post on a Team page, can post on a Game page, can and join a Team. Coaches can post on a TeamPage, can post on a GamePage, and can manage a Team. Managers can manage Games and manage Teams associated with games. Lastly for domain-object-to-domain-object interactions we have some relationships between these. A Post has relations with Team and Game because each can have either GamePosts or TeamPosts. Teams have TeamPosts which inherit from Post, as well as Game has a relationship with having Teams. For Game, Teams have TeamPosts which inherit from Post, and Teams have a relationship with Games by playing in Games.

### API Design Choice:

* In sports, player game/health statistics are a very important use case in determining how viable of a candidate a certain Player is at a particular sport. In this application we intend on using Fitbit’s Health API to discover players health statistics and display them on individual Player pages. These Player pages would show contact information, basic attributes about a Player, as well as information ranging from a Players physical activity levels to a Players average heart rate, to useful information about a Players sleep patterns and general wellbeing. This API can be found at this link: https://dev.fitbit.com. We chose Fitbit due to its high popularity and believe that it would integrate well with our application.