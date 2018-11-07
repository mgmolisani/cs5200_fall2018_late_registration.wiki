### Notes
1. There are multiple Many &rarr; Many relationships/association tables that were reified in our implementation. These include the addition of Endorsements, Suspension, TeamMember classes.
2. Coaches invite Players to Teams but because Coaches are already in a One &rarr; Many relationship with Teams, we known who invited the Player from the TeamMember class. Additional relationships would be redundant hence the reason it appears they are not linked.

![UML](https://github.com/mgmolisani/cs5200_fall2018_late_registration/blob/master/wiki_static_files/UML.png)