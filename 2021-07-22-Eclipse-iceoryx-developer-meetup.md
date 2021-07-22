# Eclipse iceoryx developer meetup
**Date:**  2021/07/22

**Time:** 17:00 CET

**Link:** https://eclipse.zoom.us/j/95918504483?pwd=RWM5Y1pkeStKVDZsU09EY1hnclREUT09

## Attendees

* Michael Pöhnl, Apex.AI
* Dietrich Krönke, Apex.AI
* Vamsi, Lear Corp. 
* Mathias "Bob" Kraus, Apex.AI
* Marika Lehmann, Apex.AI


## Agenda
1. General: Are there other agenda points?, 2 mins
2. ROS 2 with Cyclone + iceoryx, Matthias had an Eclipse talk, [video](https://www.youtube.com/watch?v=gwx7yL2EVxA&list=PLy7t4z5SYNaSr5Bo3Ty1Te5f8YyBLmKBs&index=1)
3. Data processing chain with modification of received data
4. Discovery use case

## Minutes

1. No
3. There are different possibilities to implement this
   * Having the option to try to get the ownership on subscriber side with the possibility that this can fail and the user can decide hoe to deal with this
   * Enforce by configuration and discovery checks that a subscriber that needs to modify the received data is the only one and the publisher does not store the last chunk  
4. Notifying subscribers when subscription state changes
   * It would be good to extend the events for Listeners and Waitset to allow to get notified if the subscription state of a subscriber changes
   * The refactoring of the service discovery has to ensure that it is possible to wait with Listener or Waitset on changes of the service registry
