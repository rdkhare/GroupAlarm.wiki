## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
My app will let users share alarms with others. Once the alarm is triggered the alarm will ring for the users that do not dismiss the alarm. All users will be notified once all alarms have been dismissed(also a realtime viewer of who has dismissed and who hasn't). Also depending on if your group needs to be somewhere at a certain time, the alarm will trigger at different times according to how much time it takes you to go to your destination.

#### Audience
The audience of this app is anyone who is late because of other people. I think that anyone from high schoolers to middle aged people could use my app(so around 14 to 60).

#### Experience
As a normal user, I want to be able to share alarms with others so I will not have to be late because of them.

As a power user, when carpooling with my co-workers everyday, instead of being late, I would like to share an alarm with others and update my schedule accordingly so that we do not have to be late to work every time.

[Back to top ^](#)

---

### Technical

#### Screens
* Main Screen - Screen that displays all alarms(has a navbar for adding alarms, groups, etc)
* Add Alarm Screen - lets you add an alarm to share with others(lets you select which contacts, use calendar data maybe)
* Edit Alarm Screen - lets you edit/delete your alarms
* Configuration Screen - lets you configure what and what not to use in alarms
* Groups Screen - lets you view your groups to share your alarms with in the future.
* Add Group Screen - lets you add groups
* Edit Groups Screen - lets you edit/delete groups.

#### External services
* MapKit - data about how long it takes to go to your destination(optional)
* Contacts - data about contacts(MOST IMPORTANT OUT OF ALL)
* Facebook API - Share alarm with your friends on Facebook
* WhatsApp API - share alarm with your contacts on WhatsApp

#### Views, View Controllers, and other Classes
* Views
  * Table view for all Alarms
* View Controllers
  * Table View controller for all Alarms with a Navigation Bar
  * Table View Controller for Groups
* Other Classes
  * Class to manage the alarms, tableviewcontrollers, etc

#### Data models
* Firebase

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* Add all Views that will be present in the app to the storyboard. - 2 days
      * Add the Screens for when the app is first launched - Getting Started - 0.5 day
      * Add table view controller for Alarm Screen, table view controller for Groups, Table View Controller for Configuration. - 1 day
      * Add classes corresponding with each Screen - 0.5 day
* Watch a tutorial on making an Alarm App and create a basic alarm app with editing features to start with - 2.5 days
      * Watching tutorial and understanding the code - 0.5 day
      * Creating a Table View with the alarms - 0.5 day
      * Adding the Editing features to the alarm - 1 day
      * Adding additional features that the reg alarm app has - 0.5 day
* Adding the group features(using contacts api) - 0.5 day(half this week and the rest next week)
      * Creating groups using contacts available on the phone - 0.5 day

#### Week 2
_finishing a usable build_
* Adding the group features(using contacts api - continued) - 2.5 days
      * Creating groups using contacts available on the phone - 0.5 day
      * Editing groups - 1 day
      * Actually implementing the contacts API and learning how to use it - 1 day
* Using Firebase to store Alarm IDs - 2.5 days
      * Giving the Alarms IDs by tagging them(Makestagram has some clues for this) - 1 day
      * Sending the Alarm IDs to Firebase to handle(again... Makestagram) - 1.5 day



#### Week 3
* Sending the Alarm IDs to the Groups you have Created - 2.5 days
      * Getting the data from Firebase of the Alarm ID - 1.5 days
      * Sending over the ID via some connection to your Groups - 1 day
* Adding features to the Configuration Screen that work - 2.5(the rest next week) days
      * Favorite Groups and sort by favorite - 1.5 days
      * Using MapKit to get time to destination and edit Alarm accordingly - 1 day
#### Week 4
* Adding features to the Configuration Screen that work - 2.5 days
      * Let the user choose a destination in maps and obtain the time to the destination from MapKit or Google Maps API - 1.5 days
      * Editing the Alarms using the time obtained from the user's destination - 1 day
#### Week 5
_finishing the app_
* Create a better UI

[Back to top ^](#)