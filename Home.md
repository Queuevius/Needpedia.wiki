(Also available on Google docs here: https://docs.google.com/document/d/1kq4VJY5M5-9v9bMLPVxFY1mWpkf6AUgRDpRBEUBGAz8/edit?usp=sharing)

## Needpedia Documentation Overview


	 	 	 	
Table of Contents:

Module 1: Homepage	2 <br>
Module 2: Nav Bar	2 <br>
Module 3: Search Page	2 <br>
Module 4: Wiki Posts (Subject, Problem, Idea, and Proposal)	3 <br>
Module 5: User Accounts	4 <br>
Module 6: Admin Accounts	4 <br>
Module 7: Token system	4 <br>
Module 9: Time Bank	5 <br>
Module 10: Messages	5 <br>
Module 11: Notifications	6 <br>
Module 12: Connections and Friend Requests	6 <br>
Module 13: Comments and Replies                6 <br>
Other Important Gems used:	6 <br>
Deployment Details	6 <br>






















NeedPedia Documentation

Module 1: Homepage <br> <br>
	The home page of needpedia contains a search for posts and users, an intro video and a “how to section”. <br>
The template file can be found here and its controller action is here <br>

Managing video: <br>
The links for video are saved in Database, so if in future needs to be changed just need to create a record or update the existing from Admin dashboard.
The model for videos is home_video.rb
Managing “How To” section: <br>
The model for “How To” is how_to.rb
There are two fields question and answer containing the text for question and answer. Both question and answer also can have an image attached.
Search: <br>
For search the ransack gem is used. The search form is submitted to search_result action. The template for the search on Homepage is _search.html.erb. <br>
The search function would find both the posts and users based on the provided query parameters. Service classes are used to lift the heavy weight of finding records in DB. for users filtering user_search_service.rb and for filtering posts records the post_search_service.rb is used.


Module 2: Nav Bar

The navbar template is _navbar.html.erb.

Module 3: Search Page

For search the ransack gem is used. The search form is submitted to search_result action. The template for the search on Homepage is _search.html.erb. <br>
The search function would find both the posts and users based on the provided query parameters. Service classes are used to lift the heavy weight of finding records in DB. for users filtering user_search_service.rb and for filtering posts records the post_search_service.rb is used.


Module 4: Wiki Posts (Subject, Problem, Idea, and Proposal)

Posts are the fundamental part of Needpedia, there are 4 primary types of post and 2 secondary types of posts. The Primary post are: <br>
Subject (or Area)
Problem
Proposal
Idea
The secondary types are:
Social media
Layer
There is only one database table used for all types of posts, for differentiating different types, a field named post_type is used, which must be populated with the post type (Area/Problem/Proposal/Idea/Layer/Social Media). All the types are managed in the post.rb model.

Area is the root of the hierarchy
Area has two immediate childrens 1) Problem 2) Proposal. Problem and proposal can’t exist without an Area post.
and then Problem has one immediate child “Idea”. Idea can’t exists without Problem post
All posts can have many layers. 
Social media posts can exist without any parent.

For Area-Problem/Proposal relationship a field named area_id is used containing the id of parent Area post and then we can figure out if a post is Problem or Proposal based on the post_type field.

For Problem-Idea relationship a field named problem_id is used containing the id of parent Problem post.

For Any post-Layer relationship a field named post_id is used containing the id of parent Problem post.

There are also Private posts and Curated posts, Private posts are as its name explains are private and only people given the access can view these posts, while curated posts are the ones where only people given access can edit. Its related code is here.

Further, posts can have many likes, flags, shares, comments, ratings

Here is the link for the post_controller.rb and its related views can be found here 


Module 5: User Accounts

The model for users is user.rb. We use the devise gem for authentication. Any profile info is saved on this table.
profile_controller.rb is used to update user profile related data, and to navigate through different pages on the wall page.

Module 6: Admin Accounts

In the users table, there is a field named admin, when this is true, the user is thought to be admin. We use administrate gem for handling the admin section. Admin can see/manage everything on this Needpedia. Please go through the documentation of administrate gem to know more about the gem.

The controllers for handling actions on the Admin panel are here, mainly this section is used when custom functions are required, otherwise everything else can be achieved by the gem’s configurations for models. dashboards are used for handling CRUD operations on models.

Module 7: Token system

Tokens are clickable links that can be added to any post text when editing it. The model used for the tokens is post_token.rb. As a common practise a post_token_type field is used to differentiate between tokens while using a common table/model for the tokens.There are three types of tokens:


Note Token <br>
 Note token just a simple note, it just a simple text <br>
Question Token <br>
Question token is a question, users are able to add question tokens and then can be answered by other users. <br>
Debate Token <br>
Debate token an argument where users can provide three kinds of answers for it. In favour of the main argument, against the argument and a neutral for neither supporting nor opposing the argument. <br>
The three types of keywords used for argument types are: <br>
against <br>
for <br>
neutral <br>

The model used for the debate arguments is here.
The controller used for tokens is post_tokens_controller.rb, and for debate argument the controller used is here.

We use summernote as our WYSIWYG editor.

Module 9: Time Bank

The related models used for Time banks are:


Gig <br>
The model for gigs is gig.rb, gigs have fields like a title, tags, body amount. A Gig goes through different states, which are: <br>
Pending <br>
Active <br>
Progress <br>
Awarded <br>
Disabled <br>
	Gigs have by default a “Pending” state. <br>
	The controller for gigs is gigs_controller.rb and its related templates are in the gigs folder.
 
Transaction <br>
The transaction.rb model is responsible for keeping track of the credits each user has. Every time a gig is offered or rewarded, the credits are calculated and saved in DB in this transactions table.  By default every user has 1 credit hour and they can further increase or decrease this amount by offering gigs or completing gigs. The default credits are assigned here in the user.rb model.
transaction_service.rb is used for lifting the heavy weight of creating transactions.

The transactions_controller.rb is responsible for CRUD operation of the transactions.

Module 10: Messages <br>
Users can use the chat system to communicate and engage with each other on the platform. The related models are:
conversation.rb and message.rb, usually a conversation record is created for two users and then messages are associated with that conversation record.

To provide real time messaging experience, action cable is used for it, which uses redis.

The conversations_controller.rb is used for CRUD on conversations and for handling messages, the messages_controller.rb is used.

Module 11: Notifications <br>
Different types of notifications are shown on different events, for example when a user receives a new message, when their post is edited and so on. The model for notifications is notification.rb, its related view files are in the notifications folder.

Module 12: Connections and Friend Requests <br>
Users can connect with each other via the “Friends” feature of the platform, the related models are connection.rb and connection_request.rb, the controller can be found here.

Module 13: Comments and Replies <br>
Users will be able to add comments on other user posts for that he must be login. Each comment can have multiple replies and if the comment is changed all their repliers will be notified regarding that comment change. By this way each replier can know is the comment still related to on which they replied. Also users are able to Edit and delete their comments and replies and they can also mark other audience comments and replies as flagged. Admin will have all access to view which user flag which comment and the reason for flagging. On each comment and reply a user will be notified that his comment is being replied by user. Also if a user try to delete comment it will be soft deleted from system for which we are mainlining status column in table **comments**. For replies we are using self relation with comments and parent_id for referencing. Comment that have parent_id is replies to comment with that parent_id. <br>

Other Important Gems used: <br>
Public_activity: it is used to track the activity that is shown on the feed page <br>
Kaminari: used for pagination <br>
Capistrano:   for deployments <br>
Letter_opener: for emails of development

Deployment Details

The server used for Needpedia production is on AWS, you need to be authorized and must have a .pem file to access the production server. We use passengers with ngnix on production.

We use Capistrano gem for deployments, please go through its documentation to understand further. We have only one environment i.e production.

Deploying command is:

cap deploy production

This will do everything (bundle install, run migrations, versioning deployed and assets compiling etc) for you.
