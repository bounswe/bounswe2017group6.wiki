#  1. FUNCTIONAL REQUIREMENTS
 * 1.1. Admin Requirements
  * 1.1.1. Admin shall be able to ban users permanently or temporarily.
  * 1.1.2. Admin shall be able to delete contents.
  * 1.1.3. Admin shall be able to edit contents.
  * 1.1.4. Admin shall be able to delete groups.
  * 1.1.5. Admin shall be able to see user’s informations without following.
 *  1.2. Tag Requirements
  * 1.2.1. Users shall be able to add tags to their contents.
  * 1.2.2. Users shall be able to use tags to search contents.
  * 1.2.3. Users should be able to see the most popular tags at any time.
  * 1.2.4. System shall be able to deduce relation between tags.
  * 1.2.5. System shall be able to offer contents and groups to users with considering tags.
 * 1.3. Content Requirements
  * 1.3.1. Users shall be able to share content under groups that they are part of.
  * 1.3.2. Users may share content with text, videos, pictures, GIFs or any combination thereof.
  * 1.3.3. Users shall be able to view the content of the groups that they are a part of.
  * 1.3.4. Users shall be able to comment on the content in groups that they are a part of.
  * 1.3.5. Users shall be able to view the content of other users that they follow.
  * 1.3.6. The system shall order the content in order of recent activity.
  * 1.3.7. Events
    * 1.3.7.1 Users may create special content called “events”.
    * 1.3.7.2. Users must specify the time for the event up to the exact day or days, and hours.
    * 1.3.7.3. Users must specify the place for the event via a Google maps interface.
  * 1.3.8. Users shall be able to edit the content that they share.
  * 1.3.9. Users shall be able to delete the content that they share.
 * 1.4. Recommendation Requirements
  * 1.4.1. The recommendation system shall be able to relate similar tags and offer content based on tags.
  * 1.4.2. The recommendation system shall be able analyze people based on the groups they are part of and suggest similar groups accordingly.
  * 1.4.3. The recommendation system shall be able to suggest similar people to follow each other based on their groups, the  content they share and the events they attend.
  * 1.4.4. The recommendation system shall be able to offer events to users based on their past activities and profile.
  * 1.4.5. The recommendation system shall be able to offer users other users, events and groups based on their location (e.g., most of the participants of a group might live in the same city).
 * 1.5. Search Requirements
  * 1.5.1. Users shall be able to search for users, topics and tags.
  * 1.5.2. The search system shall work semantically over topics, tags and content.
  * 1.5.3. Users shall be able to do advanced search by filtering some specific conditions in terms of time, category(topic, member etc.), content type (video, photo) and according to who started the topic or posted the content. 
 * 1.6. User Requirements
  * 1.6.1. Sign-up and Login
    * 1.6.1.1. People who want to be a member of application shall be able to create new account by providing their username, e-mail and password.
    * 1.6.1.2. Users with an account shall be able to log in by entering their usernames/e-mails and their passwords.ı
    * 1.6.1.3. Users forgetting their passwords or usernames shall be able to reset their passwords or to learn their usernames via their e-mail addresses.
  * 1.6.2. Users
    * 1.6.2.1. Users shall be able to edit their personal pages.
    * 1.6.2.2. Users shall be able to upload, view and like posts if it is allowed by user or group.
    * 1.6.2.3. Users shall be able to follow other users(with their permission)
    * 1.6.2.4. Users shall be able to create and join interest groups.
    * 1.6.2.5. Users shall be able to seek for information, members and groups.
    * 1.6.2.6. Users shall be able to comment on posts uploaded by others.
    * 1.6.2.7. Users shall be able to provide semantic tags for community items.
    * 1.6.2.8. Users shall be able to describe what information is visible to others.

 * 1.7. Group Requirements
  * 1.7.1. Group members shall have hierarchy levels
    * 1.7.1.1. Groups shall have admins.
    * 1.7.1.2. Admins shall be able to ban ill behaving users from group.
  * 1.7.2. Groups shall have privacy levels.
    * 1.7.2.1. Admins of a group shall be able to set privacy option.
    * 1.7.2.2. Admins shall be able to invite other users to private groups.
  * 1.7.3. Groups shall have specifications.
    * 1.7.3.1. Groups shall have a name.
    * 1.7.3.2. Groups should have a short description.
    * 1.7.3.3. Groups should have foundation date.
    * 1.7.3.4. Groups shall have an admin.
    * 1.7.3.5. Groups shall have an image.
  * 1.7.4. Users shall be able to see the content of the group they signed. 
  * 1.7.5. Users shall be able to create events in group.
    * 1.7.5.1. Events shall have time and place.
  * 1.7.6. Groups shall have posts.
    * 1.7.6.1. Users shall be able to post messages in a group.
    * 1.7.6.2. Groups should have Q/A section.
    * 1.7.6.3. Users should be able to create polls in a group.
    * 1.7.6.4. Users should be able to attach content to their posts.
    * 1.7.6.5. Posts shall contain post date and name of the owner of the post.
    * 1.7.6.6. Users shall be able to report posts with ill content.
  * 1.7.7. A user in a group shall see some information about other users in a group.
     * 1.7.7.1. A user shall have limited access to that information if is not a friend with other   user.
  * 1.7.8. A user in a group should send personal message to other users in a group.
     * 1.7.8.1. Users shall be able to change their privacy settings for message.


# 2. NON-FUNCTIONAL REQUIREMENTS
 * 2.1. Availability
  * 2.1.1. The system should involve android application and website that allows users to enter the system from pc, smart phones and tablets.
  * 2.1.2. The Android application should be available for smartphones and tablets.
  * 2.1.3. A Firefox plugin should be created that enables users to create visual annotations.
 * 2.2. Security
  * 2.2.1. The system should protect user information, passwords and database.
  * 2.2.2. The system should create Google Captcha to users occasionally to prevent the website from spams and abuses
  * 2.2.3. The system shall be able to support Hypertext Transfer Protocol 
 * 2.3. Reliability and Back-ups
  * 2.3.1. The system can recover itself to its last status as soon as it crashes.
  * 2.3.2. Database should be stored in a period of time in order to prevent data loss.
  * 2.3.3. There should be a maximum amount of users that can log-in simultaneously 
 * 2.4. Performance
  * 2.4.1. The system shall respond users in at most 5 seconds.
  * 2.4.2. The system shall have high throughput(rate of processing work)
  * 2.4.3. The system shall have high bandwidth
  * 2.4.4. The system shall response in a short time for data transferring
 * 2.5. Maintainability
  * 2.5.1. The system shall support previous version for 6 months.
  * 2.5.2. The system shall prevent unexpected breakdowns
  * 2.5.3. The system shall meet new requirements
  * 2.5.4. The system make future maintenance easier.
 * 2.6. Database
  * 2.6.1. The database system shall have administrators
  * 2.6.2. Database tables shall be able to change any time without no error

  
