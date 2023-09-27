### High-Level Context Diagram

<a href="https://ibb.co/7nLQ7dH"><img src="https://i.ibb.co/tqFzyTS/High-Level-Analysis-Context-Diagram.jpg" alt="High-Level-Analysis-Context-Diagram" border="0"></a>

# User Personas
## User
In our application, users are travelers who use SoloConnect to find one another. They use our platform to enter a destination and match with others who are traveling to the same destination on the same dates. Users will be able to create an account with a .edu email address. They will be able to set and alter their profile, set default match pool filters, and adjust their match pool filters for each trip they take. Beyond this, users will be able to direct-message matches, manage their match list, and opt in and out of appearing in the match pool. Users will also have the ability to create group chats (MLP) and indicate their interest in local events, thus pairing them with others who have indicated the same.
## Administrators
SoloConnect's administrators will have privileges beyond those of users. Their primary role will allow them to perform manual overrides for many of the user features, thus allowing them to act as support and moderation of the app. They will be able to perform manual authentication for users, update and delete profiles that violate ToS, and manually alter events at a certain destination. Though much of the functionality of the Admin user persona will start off manually, the eventual goal is to automate the verification and moderation processes that this user type will conduct.
# Epics
## User Account Management
Users can register on our website by providing an .edu email and password. They can reset their accounts if they forget their password. They can log in to our website with the accounts they created. They can also edit their profile and set their filter preferences
* As a user, I want to be able to create an account by providing an .edu email, username and password.
* As a user, I want to be able to log in/log out my account using my username and password.
* As a user, I want to be able to reset my account via email if I forget my password or username.
* As a user, I want to add an extra layer of security by adding security questions to the log-in process.
* As a user, I want to be able to create, edit, and update my account profile.
* As a user, I want to submit supporting documentation to verify my student or alumni status for the sake of safety
* As a user, I want to be able to set, edit and update my default filter preferences on my account profile.

## User Trip Management
Users can upload information regarding their upcoming trip, ie. Days, destination. They can also review uploaded information and can edit them if necessary. Users can opt in/out to be matched for a trip

* As a user, I want to be able to create a trip for a given destination, mention the dates I want to travel within, type of travel
* As a user, I want to be able to set my matching preferences for each trip that I go on
* Beyond that, I want to be able to opt in and out of the match pool
* As a user, I want to be able to get event suggestions
* As a user, I want to be able to create custom events for impromptu hangs and whatnot (MLP)

## User Matching
Users should be able to view an ordered list of potential matches based on their filter preferences. Users should then be able to send a matching request to anyone in the potential matches list. Users should be able to match/unmatch with other users at any point.

* As a user, I want to be able to see an ordered list of possible matches
* As a user, I want to be able to send a matching request to a user.
* As a user, I want to be able to unmatch with a user I've already matched with.
* As a user, I want to be able to see pending matching requests.
* As a user, I want to be able to either match or decline a pending match request

## User Authentication - Administration
Administrators should to be able to manually verify a user’s uploaded id. They should also be able to enable an account reset should a user ask for it.

* As an administrator, I want to verify a user’s profile based on their .edu email and manually uploaded student id
* As an administrator, I want to enable the option to reset account through email verification

## User Management - Administration
Administrators should have the ability to manage a user’s profile, trip itineraries, matching preferences and moderate conversations. Administrators should have the ability to override/ restrict a user’s account if they see fit

* As an administrator, I want to be able to edit or update a user’s profile and preferences
* As an administrator, I want to be able to delete a user’s profile
* As an administrator, I want to be able edit/update trip details created by a user (in case manual override is required)
* As an administrator, I want to be able to update/modify the matching preferences set by a user (in case manual override is required)
* As an administrator, I want to be able to unmatch users for a specific account (in case manual override is required)
* As an administrator, I want to be able to moderate conversations between users

## Event & Destination Management - Administration
Administrators should be able to curate destinations and events happening in a particular location.

* As an administrator, I want to be able to create/update/delete destinations manually
* As an administrator, I want to be able to create/update/delete an event at a particular destination

