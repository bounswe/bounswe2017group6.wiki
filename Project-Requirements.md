# Glossary

* **System:** The software that can be used via the web and mobile applications.
* **Guest:** A user of the system that has not authenticated themselves via logging in.
* **User:** A registered user of the system that has logged in (for short notation, **user** refers to registered users, and **guest** refers to unauthenticated users).
* **Profile Page:** A **user** page that contains general information about them, depending on how much they want to share. Has fields for name, occupation, company/school, date of birth, interested **tag**s, and additional personal information.
* **Personal Feed Page:** A **user** page that the system provides to the **user** so that they can see recent activity of their **groups** and other **user**s that they **follow**.
* **Follow:** To track other **user**s' activities.
* **Group:** The interest group that users create and join to share content about a relevant interest.
* **Post:** Any content shared in the group.
* **Poll:** A special kind of **post** that contains a question and multiple choices. This can be interacted with by using one (or more, if allowed) of the choices.
* **Event:** A special kind of **post**, referring to a real-world event, that has a specified time and place:
* **Comment:** **User** responses to posts, or other previous **comment**s.
* **Upvote/Downvote:** **User** feedback on **post**s that measure whether they like the content (upvote), or think it is irrelevant (downvote).
* **Admin:** The general moderator of a group. The first **admin** is the founder of the group, who can share this right with other **user**s.
* **Flag:** The activity that a **user** undertakes when they feel a **post** or **comment** constitutes ill behaviour or is against the group rules.
* **FAQ/Rules Section:** A part of the **group**, which is always displayed, that contains general rules regarding **post**s, and/or frequently asked questions.
* **Tag:** A keyword that is assigned to content, so that content may be matched.
* **Recommendation:** The **system**'s way of identifying relevant content that a certain **user** might find interesting.
* **Video:**  A recording of moving pictures and sound, especially as a digital file, DVD, etc.
* **Semantic:**  Semantics is the study of the meanings of words and phrases in a language.
# Requirements

##  1. Functional Requirements
* 1.1. User Requirements
  * 1.1.1. Sign-up and Login
    * 1.1.1.1. People who want to be a member of application shall be able to create new account by providing their username, e-mail and password.
    * 1.1.1.2. People who want to be a member of application shall be able to create new accountby using their Google accounts or Facebook accounts.
    * 1.1.1.3. Users with an account shall be able to log in by entering their usernames/e-mails and their passwords.
    * 1.1.1.4. Users forgetting their passwords or usernames shall be able to reset their passwords or to learn their usernames via their e-mail addresses.
  * 1.1.2. User Activity
    * 1.1.2.1. Users shall be able to edit their personal pages.
    * 1.1.2.2. Users shall be able to view other users' personal pages.
    * 1.1.2.3. Users shall be able to create and join interest groups.
    * 1.1.2.4. Users shall be able to search for information, members and groups.
    * 1.1.2.5. Users shall be able to follow other users.
      * 1.1.2.5.1. Users shall be able to see the public content shared by other users they follow, if the content is in a public group.
    * 1.1.2.6. Users shall be able to provide semantic tags for community items.
    * 1.1.2.7. Users shall be able to specify what information is visible to others via privacy settings.
    * 1.1.2.8. Users shall be able to send private messages to other users, if the other user allows it in their privacy settings.
       * 1.1.2.8.1. Users shall be able to specify their privacy settings to be able to receive private messages from all users, users in certain groups, or none at all.
    * 1.1.2.9. The system shall provide a personal feed page for users, containing recent activity of their groups and followed users.
  * 1.1.3. Guest Activity
    * 1.1.3.1. Guests shall be able to use the search functionality for groups and people.
    * 1.1.3.2. Guests shall be able to view public groups.
    * 1.1.3.3. Guests shall be able to view public user profiles.
* 1.2. Group Requirements
  * 1.2.1. Group members shall have hierarchy levels.
    * 1.2.1.1. Groups shall have admins (see Admin Requirements below for details).
  * 1.2.2. Groups shall have privacy levels.
    * 1.2.2.1. Admins of a group shall be able to set privacy option.
    * 1.2.2.2. Admins shall be able to invite other users to private groups.
  * 1.2.3. Groups shall have specifications.
    * 1.2.3.1. Groups shall have a name.
    * 1.2.3.2. Groups should have a short description.
    * 1.2.3.3. Groups should have foundation date.
    * 1.2.3.4. Groups shall have an image, of the .jpg, .bmp or .png formats.
  * 1.2.4. Users shall be able to see the content of the group they are a part of.
  * 1.2.5. Groups shall have posts.
   * 1.2.5.1. Users shall be able to post messages in a group.
     * 1.2.5.1.1. Posts shall contain the post date and name of the owner of the post.
     * 1.2.5.1.2. Users shall be able to supplement their posts via videos linked from YouTube.
     * 1.2.5.1.3. Users shall be able to supplement their posts via images of .jpeg, .png, .gif, .bmp formats.
     * 1.2.5.1.4. Users shall be able to supplement their posts via documents of .txt, .doc or .pdf formats.
   * 1.2.5.2. Users shall be able to delete or edit the posts that they have shared.
   * 1.2.5.3. Users shall be able to create events in group.
     * 1.2.5.3.1. Users shall be able to specify the time of the event up to the dates, and hour(s) if necessary.
     * 1.2.5.3.2. Users shall be able to specify the place of the event via a Google Maps interface.
     * 1.2.5.3.3. Users shall be able to create their own templates in order to spesify the event they created.
   * 1.2.5.4. Users shall be able to post polls.
     * 1.2.5.4.1. Users shall be able to vote on polls.
     * 1.2.5.4.2. Users shall be able to view the current results of the poll after they have voted.
   * 1.2.5.5. Users shall be able to interact with posts in groups.
     * 1.2.5.5.1. Users shall be able to upvote/downvote (or equivalent) posts.
     * 1.2.5.5.2. Users shall be able to comment on posts.
     * 1.2.5.5.3. Users shall be able to delete or edit their comments.
     * 1.2.5.5.4. Users shall be able to flag posts with ill content.
  * 1.2.6. The system shall list posts in groups in order of recent activity.
  * 1.2.7. Groups shall have a Rules/FAQ section.
  * 1.2.8. The system shall be able to merge two groups if the admins agree to it.
* 1.3. Admin Requirements
  * 1.3.1. The system shall make the founder of a group the Admin.
  * 1.3.2. The system shall provide admins with a special "Control Panel" page.
    * 1.3.2.1. The Control Panel page shall include flagged posts for ill behaviour.
    * 1.3.2.2. The Control Panel page shall allow admins to appoint other admins.
    * 1.3.2.3. The Control Panel page shall include a list of banned users.
    * 1.3.2.4. The Control Panel page shall allow admins to edit the Rules/FAQ section of the groups.
    * 1.3.2.5. The Control Panel page shall include merge requests from other groups' admins.
  * 1.3.3. Admins shall be able to ban users permanently or temporarily from their respective groups.
  * 1.3.4. Admins shall be able to delete contents of other users.
  * 1.3.5. Admins shall be able to edit contents of other users.
  * 1.3.6. Admins shall be able to merge their groups with other groups.
* 1.4. Tag Requirements
  * 1.4.1. Users shall be able to add tags to their contents.
  * 1.4.2. Users shall be able to use tags to search contents.
  * 1.4.3. Users should be able to see the most popular tags at any time.
* 1.5. Recommendation Requirements
  * 1.5.1. The recommendation system shall be able to relate similar tags and offer content based on tags.
  * 1.5.2. The recommendation system shall be able analyze people based on the groups they are part of and suggest similar groups accordingly.
  * 1.5.3. The recommendation system shall be able to suggest similar people to follow each other based on their groups, the content they share and the events they attend.
  * 1.5.4. The recommendation system shall be able to offer events to users based on their past activities and profile.
  * 1.5.5. The recommendation system shall be able to offer users other users, events and groups based on their location (e.g., most of the participants of a group might live in the same city).
* 1.6. Search Requirements
  * 1.6.1. Users shall be able to search for users, groups and tags.
  * 1.6.2. The search system shall work semantically over groups, posts and tags.
  * 1.6.3. Users shall be able to do advanced search.
    * 1.6.3.1. Users may specify the group they are searching in, or choose to search the whole (public parts of) the system.
    * 1.6.3.2. Users may filter results for a specific time interval (last hour, 8 hours, last day, last week, last month) in their search.
    * 1.6.3.3. Users may filter results by whether the content they search for contained videos, photos, documents, or none.
    * 1.6.3.4. Users may filter results by other user names (whether that user shared or commented on the content).
    * 1.6.3.5. Users may filter results by type (event or poll).

## 2. Non-functional Requirements
* 2.1. Availability
  * 2.1.1. The system should have a Web application which supports the latest version of Firefox (currently 53.0.0).
  * 2.1.2. The system should have an Android application which supports the latest version of Android operating system (currently Android 7 Nougat).
  * 2.1.3. A Firefox plugin should be created that enables users to create visual annotations.
    * 2.1.3.1 The annotations should follow the W3C Web Annotation Model standard.
* 2.2. Security
  * 2.2.1. The system should protect user information and passwords in the database via SHA-256 encryption.
  * 2.2.2. The system should use Google Captcha to verify users occasionally to prevent the website from spams and abuses.
  * 2.2.3. The system shall be able to support Hypertext Transfer Protocol. 
* 2.3. Reliability and Back-ups
  * 2.3.1. The system shall be able to recover itself to its last known status after a crash within 5 minutes of coming online.
  * 2.3.2. The system shall do weekly full back-ups, and daily differential back-ups.
  * 2.3.3. The system shall support up to 1500 simultaneous users.
* 2.4. Performance
  * 2.4.1. The system shall respond to users in at most 5 seconds.
* 2.5. Maintainability
  * 2.5.1. The system shall support previous version for 6 months.
* 2.6. Database
  * 2.6.1. The database system shall have administrators.
  * 2.6.2. Database tables shall be able to change any time with error-checking to prevent error.

  
