Welcome to the CS690-Project-GardenTracker wiki!

### Scenario: A Day in the Life of Hana
* Morning - 
Hana steps into her backyard to check on her vegetable garden. The tomato plants look healthy, but the basil seems to be struggling. “Did I water it yesterday?” she wonders, touching the dry soil.
She grabs her notebook but finds it’s filled with random gardening notes that aren’t helpful for today.
* Late Morning - 
At the garden center, Hana buys a few new pots and some fertilizer. While browsing, she sees a sign about pruning schedules for roses. “I think I’m supposed to prune mine soon, but I’ll have to double-check,” she thinks.
Hana tries to recall when she last pruned her plants but realizes she didn’t write it down.
* Lunch - 
Over lunch, Hana chats with her friend Luca, who is also a gardening enthusiast. “I log everything—watering, pruning, planting dates—in an app,” Luca says. “It keeps me from guessing all the time.”
Hana nods, thinking it would be helpful to track her garden tasks, but she worries it might be too much work.
* Afternoon - 
Back home, Hana notices that her zucchini plant has new flowers. She wants to remember the date so she can estimate when the vegetables will be ready, but she doesn’t know where to write it down.
“I wish I had an organized way to track everything,” she mutters, reaching for another sticky note that will probably get lost.
* Evening - 
As she sits down to relax, Hana reflects on her garden. “It’s so rewarding, but it’s hard to keep track of what needs to be done and when,” she thinks. She resolves to find a better way to manage her garden care.

### Business Requirement
We create a software that helps the user to track their regular garden activities and set reminders.
The software should also allow user to view their reminders and past activity history.

### Use Cases
* [UC1: User has options to select logging, checking reminders, manage plants or viewing history of activities.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/23) 
  * [FR1 - Display welcome messages to the user.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/6)
  * [FR2 - User can choose to enter activity log, view reminders, manage plants and view history of activities.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/7)
  * [FR3 – The system can display options to user and receive the user input.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/8)
  * [FR4 - User can exit application.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/9)
  * [FR5 - User registers to the application.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/28)
* [UC2: User can log and set reminders for planting, pruning, watering, harvesting, fertilizing.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/24)
  * [FR1 – User can select the plant. ](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/1) 
  * [FR2 - User can select the activity to be logged / set reminder for.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/2)
  * [FR3 – User can set a reminder for the activity.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/3)
  * [FR4 – The system shall save the activity details in the persistent datastore.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/4)
  * [FR5 - User can choose to do other available actions in tracker or close tracker.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/5)
  * [FR6 - User can add a custom note for each activity.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/29)
* [UC3: User can view the reminders.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/25)
  * [FR1 – User shall view the reminders for the selected period.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/10)
  * [FR2 – The system shall retrieve and display the plant name, activity name, and reminder date.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/11)
  * [FR3 - User can choose to do other actions or exit application.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/12)
  * [NFR1 – The application should display reminders in the ascending order of the date.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/13)
* [UC4: User can view the history of activities logged.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/26)
  * [FR1 – User shall select the plant and number of days to view the history of activities.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/14)
  * [FR2 - The system shall retrieve and display the plant name, activity name, date of activity and the reminder date details from datastore.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/15)
  * [FR3 - User can choose to do other available actions in tracker or exit application.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/16)
  * [NFR1 – The application should display history in the descending order of the activity date.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/17)
* [UC5: Add / remove plants. ](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/27)
  * [FR1 – User shall add a new plant to tracker.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/18)
  * [FR2 – User shall remove a plant from the tracker.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/19)
  * [FR3 – The system should add or delete the plant from datastore based on user input.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/20)
  * [FR4 - User can choose to do other actions or exit application.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/21)

These non-functional requirement are applicable for all use cases:
  * [NFR - The user interface should be easy for the user.](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/22)
  * [NFR - Security ](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/33)
  * [NFR - Portability](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/32)
  * [NFR - Performance](https://github.com/manju-thangavel/CS690-Project-GardenTracker/issues/31)
