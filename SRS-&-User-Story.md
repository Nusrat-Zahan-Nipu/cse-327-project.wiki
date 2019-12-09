
        1. Introduction
•	Purpose

•	Intended audience

•	Intended use

•	Product scope

•	Risk Definition 

      2. Overall Description

•	User Classes and Characteristics 

•	User needs

•	Operation Environment

•	Constraints

•	Assumptions

       3. Requirements
•	Functional requirements

•	Non-Functional requirements

       4. User story


1. **Introduction:**

•       Purpose: This is a proposal of development of Video Gallery. This document contains high requirements, product vision and user stories, service provider stories, phase wise development outline and expectation. This document will remain as a living document to be shared online collaboration.

•	Intended Audience: Admin will have access to SRS. Administrators/owner, who are responsible for the maintenance and managing the system, upload contents and any kind of technical developments are done by their consent. User can view owner posts, give reviews and comment on owner posts.

•	Intended Use:  For owners, the main purpose of using this web site is they can post details about their companies, can share offers, items etc. Its kind off free of advertisings about a company. For Viewers, they can sign up the web site for free, can login, can view the posts of owners, can search their nearby places, also can comment of posts and can give reviews.

•	Product scope: Administrators who are responsible for the maintenance and managing the system and any kind of technical development is done by their consent. Without User Sign Up no one will be able to access the application and mess up with it. It’s basically a free of advertisement type web sites where a user can view about any companies. Owners can post details with videos about their company and company products.

•	Risk Definition:  A user can only view the posts, but they can’t order or book or make payments through the websites. 


2. **Overall Description:**
User Classes and characteristics:
Admin: Administrators who have to sign up and then can log in the web page and responsible for the maintenance and managing the system and any kind of technical development is done by their consent.

General Users: They can register their account and log into the site. They can know about places through this web site, can add reviews and comments.

User Need: Viewer needs a web page where he/she can search for places nearby, he can get details about the places and can add comments to know more and also can give reviews.

Constraints: we have two constrains. 1. We will not add booking/reservation and payment system for viewers. If they want that then they have to contact with the owner or company, web page will have options to add company details but web page will not be the communicator. 2. Owner can’t directly contact with viewers, they can just replay the comments.

Operating Environment:  This system will use MySQL database. This database will keep information about user accounts, service provider’s accounts and also Keep track   of the services.                                                           

  

Figure 1: Architecture Plan
Credential information will use a MySQL DB and the rest of the info like job, profile, employer and location data etc.
To facilitate rapid development, PHP will be used for server side programming.
The first phases will focus only on minimum viable product (MVP) with basic and initial UX and meeting acceptable performance benchmarks as set by Google and open source benchmarking tools available in the industry.
We will use MYSQL database PHP, HTML for front end and back end Development. For better responsive web server we will use bootstrap. CSS for better design JS for Scripting and PHP for Web development.
    


3. **Requirement:**
a. Functional Requirement:
Admin Panel:
	Login
	User Profile management
	Notification Management
	Can delete any false news and fake users
	Have access in main database
User:
	Registration
	log in
	comment
	view
	review

b.	Nonfunctional Requirements
Performance – Our website will be available to the user 99% of the time and its loading speed will be fast so that users do not face any delay.

Security - Sensitive data like password will be encrypted. We will also have an authentication system where if the user enters wrong password or unregistered email, then invalid or unregistered message will be displayed.


#  User story:
### VIEWERS’ #Done by AFIFA ALAMGIR

We are going to create a website for video sharing. There are some important functions in our project. Two of them are dash function and rating function.
User story for dash function and rating function

Story #1: As a user, I want to enjoy a dish/food so that I can refresh my mind.

Sub-story #1: As a user, I want to eat Indian foods.

Sub-story #2: As a user, I want to search a open roof top restaurant.

Story #2: As a user, I want to watch a movie so that I can get some entertain.

Sub-story #1: As a user, I want to view an action movie.

Sub-story #2: As a user, I want to watch a Hollywood movie.

Story #3: As a user, I want to see the comments of the viewers.

Sub-story #1: As a user, I want to see the comments of the people who are living in Dhaka.

Sub-story #2: As a user, I want to comment so that new people will know about this website.

Story #4: As a user, I want to see the rating of this website.

Sub-story #1: As a user, I want to see the rating of young people so that I will know the services of this website.

Sub-story #2: As a user, I want to rate this website.


**Confirmation (Dash function)**

1. Success :  Valid user refer to dash page

      a. “Suggested list for  you”

2. Failure : Display message

      a. “Service unavailable – please try again later”

      b. “Account has some problem -  refer to account renewal page”

      c. “Site can not be reached”

      d. “Unavailable internet connection” 


**Confirmation(Rating function)**

1. Success :  Valid user refer to comment section

      a. “You can hold the top fan badge by comment here”

      b. “You can hold the top fan badge by rate here”

2. Failure :  Display message

      a. “You have to subscribe to rate this site”

      b. “You have to subscribe to comment”

      c. “Service unavailable – please try again later”

      d. “Site can not be reached”

      e. “Unavailable internet connection” 


**Summary**
_Dash Function_: It is the most important function of this website. Without this function we cannot even think about our website. In this function, the viewers will see the video. There will have many kinds of videos like songs, movies, dramas, dance etc. As our website is completely an entertaining website, so our purpose is to give people entertainment. Although people's attention is held by different things, because individuals have different preferences in entertainment. This website will be designed to be easy to navigate and frequently updated in order to keep users coming back for more information. We will make more engaging them by using dynamic content, such as videos, podcasts, slideshows, etc. People will also see all the details regarding a video like video type, published date, publisher’s name, runtime etc. We will create a recommended video list for them. It is not easy to create such kind of website but we will do our best to keep people entertained.
_Rating and comment Function_: It is another most important feature of our website. People can comment here about the website and the content. This will be public. So, all the registered people will be able to show it. It will give people an idea about the quality of the website. People will also be able to send some opinion and instruction for developing our website. It will help us to expand our website a lot. We will see viewer’s opinion and it will inspire us to make our work even better. People will also be able to rate this website and it will also be public. For that reason, people who don’t want to comment they can also give their opinion here. In a word, people’s opinion is very important for a website to move forward. That’s why; we are adding this essential function here.


### SIGN UP & UPLOAD VIDEO #DONE BY NUSRAT ZAHAN
 USER STORY
Our project is about Video gallery. Here owner and viewer both can sign up. Owner can upload and view videos, There are some important functions in our project. Two of them are registration and Video Upload.

Story # 5: As a user, I want to log in and enter into the web page.

Sub-Story # 1: As a user, I have to choose owner/viewer sign up.

Sub-Story # 2: As a user, I want to log in with proper id and password.

Story # 6: As a user, I want to upload the video.

Sub-Story # 1: As a user, I want to upload that kind of videos which content is best. 

Sub-Story # 2: As a user, I want to upload videos about my company/place.


In this function, customers and owners will register their Id as a member and admin. Then they can log in easily. To register their Id they must give their personal information. Like: 1st name, last name, date of birth, city, country, email address or phone number etc. After that, compiler will ask them to give a password. For confirmation compiler will ask them again to give the password. By giving all this information they become the member. Then they can log in by using their email address or phone number or id and password.

Video Upload:

Here admins can upload their company/place’s videos. Customers will see the video.
They could press like or dislike button and say how the video quality and the services was. They will also be able to share their opinion by doing comment. It will help to upgrade the video quality and the service. They can see that kind of video, which they want to see. Like: food, technology, beauty tips or fashion world etc. They can choose anything. They also can choose country. Like: Bangladesh, India, Pakistan, Pakistan, China, Korea, America etc.


### OWNER ACTIVITY #DONE BY ZUBAER RAHMAN
 USER STORY
Our project is about Video gallery. Here owner can upload videos about their company/place. They can change, edit their posts, can replay on viewer’s comments. There are some important functions in our project.

Story # 7: As a user, I want to give advertisement.

Sub-Story # 1: As a user, I want to give details about my company and place.

Story # 8: As a user, I want to edit all the videos and details which is uploaded.

Sub-Story: As a user, I want to change older details and update which content is best.

Story # 9: As a user, I want to replay viewer’s comments.

Sub-story: for knowing viewers can add comments, owners have to answers those comments to clarify viewer’s questions or problems.  

This is a video gallery based website, an open source system for sharing videos. Easily accessible because it's a website based system. It's free & copyrighted by the developers. An owner can sign up, create his or her profile and upload videos. There is also an option for the viewers whom can create account and view the videos following the categories. Here what we actually tried is to make the communication between social media and user. We will use MYSQL database PHP, HTML for front end and back end Development. For better responsive web server we will use bootstrap. CSS for better design JS for Scripting and PHP for Web development. Owner will have the power of modify and create content, upload videos; delete videos and can replay the viewer’s comment.