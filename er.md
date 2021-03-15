# ER: Requirements Specification Component

> Project vision

## A1: Collaborative News

This project aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

These days, there are large amounts of opinions and news about art scattered all over the internet. However, this information is most likely found in a very formal and it is not so accessible for discussion way. We provide a community website where people can connect and talk to one another about their favorite art-related topics, keeping everything organized and open to everyone.

The website will have an intuitive and appealing design. When authenticated, each user will be able to write news’ posts, opinion articles, and reviews on topics of their choice with the corresponding tags and categories to be easily found. It will be possible to interact with others’ posts by adding and rating comments, liking/disliking, sharing, and saving the posts to be viewed later. When coming across any fake information or hate speech, users will also have the option to report it. Additionally, users can follow each other and receive notifications whenever that user posts something new. Readers can perform advanced searches using text and filter posts by criteria such as topic, category, date, popularity, or author, for instance, people they follow. Finally, each user will define a set of topics they are interested in, which can be changed at any time and will be used to enhance their experience on the website.

The website complies with five user roles: system manager, moderator, author, authenticated user (reader), and unauthenticated user (visitor). The system manager is the only one who can make any changes to the system, manage roles and access privileged information (for example, which moderator deleted a specific comment). The moderator manages information, being responsible for searching for inappropriate content, evaluating the reports made and acting accordingly and deleting any abusive content and hate speech. The author is the user that produces content for the website. The unauthenticated user can only navigate the website, seeing all posts, articles and suggestions. The user must authenticate to interact in any way on the website, this includes liking/disliking, adding a post/article, following people, and much more.

## A2: Actors and User stories

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

The goal of this artifact is to specify the system's actors, user stories and other project requirements.

### 1. Actors

For the AltArt system, the actors are represented in Figure 1 and described in Table 1.

![actors_diagram](uploads/be03b1ae5df63a001a207ad0fe870e17/Diagram_2021-03-09_11-35-06.png)

Figure 1: System's actors

| Identifier | Description | Examples |
| ---------- | ----------- | -------- |
|    User    | Generic user that has access to public information | n/a |
|   Visitor  | Unauthenticated user that can register itself, sign-in in the system and consult information | n/a |
| Authenticated User | Generic authenticated user that can sign out, delete and edit account, consult information and interact with it by voting on it or leaving comments | ana_sousa |
| Author | Authenticated user that produces content | ana_sousa |
| Moderator | Authenticated user that is responsible for managing and supervising all content | ana_sousa |
| System Manager | Actor that makes changes to the system, manages roles and accesses privileged information | admin |
| Google API | External API that can be used to register or authenticate into the system | n/a |

Table 1: Actor's description

### 2. User Stories

For the AltArt system, consider the user stories that are presented in the following sections.

#### 2.1. User

| Identifier | Name | Priority | Description |  
| ---------- | ---- | -------- | ------------ |
| US001 | Homepage | High | As a user, I want to access the home page, so that I can see the most popular posts.|  
| US002 | Search by text | High | As a user, I want to search for specific words on a search bar, so that I can easily find the information I need. |  
| US003 | Filter Posts | High | As a user, I want to filter the posts on a filter bar, so that I can easily find the type of posts that I am interested in.|  
| US004 | Read Post | High | As a user, I want to read a post, so I can see its detailed information. |
| US005 | Support Page | Low | As a user, I want to be able to access the support page, so that I can fill a form specifying the support that I need.  |  
| US006 | About Page | Low | As a user, I want to access an information page, so that I can see the description of the website.|  
| US007 | FAQ Page | Low | As a user, I want to access the FAQ, so that I can see Frequently Asked Questions.|  

Table 2: User's user stories

#### 2.2. Visitor

| Identifier | Name | Priority | Description |  
| ---------- | ---- | -------- | ----------- |
| US101 | Sign In | High | As a visitor, I want to authenticate into the system, so that I can access privileged information. |
| US102 | Sign Up | High | As a visitor, I want to register myself into the system, so that I can authenticate myself into the system. |
| US103 | Sign In using Google API | Low | As a visitor, I want to authenticate into the system using a Google account, so that I can access privileged information. |
| US104 | Sign Up using Google API | Low | As a visitor, I want to register myself into the system using a Google account, so that I can authenticate myself into the system. |
| US105 | Recover password | Low | As a visitor, I want to be able to recover my password, so that I can sign-in. |

Table 3: Visitor's user stories


#### 2.3. Authenticated User

| Identifier | Name | Priority | Description |  
| ---------- | ---- | -------- | ----------- |
| US201 | Sign out | High | As an authenticated user, I want to sign out of the system, so that I can disconnect my account. |
| US202 | Edit profile | High | As an authenticated user, I want to edit my profile, so that I can update my account information. |
| US203 | View profile | High | As an authenticated user, I want to view my profile, so that I can see what other users see when visiting my profile. |
| US204 | Follow user | High | As an authenticated user, I want to follow users, so that their posts always appear on my timeline. |
| US205 | Unfollow user | High | As an authenticated user, I want to unfollow users, so that their posts no longer appear on my timeline. |
| US206 | Report content | Medium | As an authenticated user, I want to report content, so that the website does not contain any abusive/offensive, or false content (posts or comments). |
| US207 | Vote | Medium | As an authenticated user, I want to vote (+1 or -1) in another user’s post or comment, so that I can make my appreciation or depreciation visible. |
| US208 | Remove vote | Medium | As an authenticated user, I want to remove my vote in another user’s post or comment, so that my appreciation or depreciation is no longer visible. |
| US209 | Change vote | Medium | As an authenticated user, I want to change my vote in another user’s post or comment, so that I update my appreciation or depreciation of a post. |
| US210 | Personalized Homepage | Medium | As an authenticated user, I want to see my homepage personalized, so the posts I see match the things I chose as my interests. |
| US211 | Follow tag | Medium | As an authenticated user, I want to be able to follow a tag, so that my homepage always matches my taste. |
| US212 | Save post | Medium | As an authenticated user, I want to be able to save an interesting publication in a section of my profile, so that I can easily access them later on. |
| US213 | Remove saved post | Medium | As an authenticated user, I want to remove a post from my “saved posts” section on my profile, so they are no longer saved. |
| US214 | Edit account | Medium | As an authenticated user, I want to edit my account, so that I can edit my sign-in information. |
| US215 | Delete account | Medium |  As an authenticated user, I want to delete my account, so that the website no longer keeps my information. |
| US216 | Visit another profile | Medium | As an authenticated user, I want to be able to visit another user's profile, so that I can keep track of their activity. |
| US217 | Notification on publication | Low | As an authenticated user, I want to receive a notification when a user that I follow publishes something new, so that I can stay up to date with their activity. |
| US218 | Block user | Low | As an authenticated user, I want to block a user, so that I do not ever see their posts on my timeline. |
| US219 | Unblock user | Low | As an authenticated user, I want to unblock a user, so that I see their posts again on my timeline. |

Table 5: Authenticated's user stories


#### 2.4. Author

| Identifier | Name | Priority | Description |  
| ---------- | ---- | -------- | ------------ |
| US301 | Publish Post | High | As an author, I want to publish a post indicating its category (news, opinion articles, reviews) and tag (for example, movie, book, album), so that I can share information with other people.|  
| US302 | Edit Post | High | As an author, I want to be able to edit a post of my own, so that I can add/remove information or correct errors.|  
| US303 | Remove Post | High | As an author, I want to remove a post of my own, so that it is no longer available.|  
| US304 | Comment Post | High | As an author, I want to leave a comment on a post, so that I can add some information that I think is relevant.|
| US305 | Edit my comment | High | As an author, I want to edit my comment, so its content is as I wish.|
| US306 | Delete my comment | High | As an author, I want to delete my comment, so that it’s no longer visible by other users.|  
| US307 | Answer Comment | High | As an author, I want to answer other people’s comments, so I can express my opinion regarding the comment made by them.|  
| US308 | View my posts | High | As an author, I want to be able to see my own posts on my profile page, so that I can access my previous activity.| 

Table 4: Author's user stories



#### 2.5. Moderator

| Identifier | Name | Priority | Description |  
| ---------- | ---- | -------- | ----------- |  
| US401 | Dashboard | High | As a moderator, I want to be able to access a Dashboard with reported content, so that I can keep track of all reported content. |  
| US402 | Assign report | Medium | As a moderator, I want to be able to assign myself to a report, so that other moderators don't work on the same reported post as me. |  
| US403 | Filter reports | Medium | As a moderator, I want to filter reports, so that I can decide on what reports to work. |  
| US404 | Ban posts | Medium | As a moderator, I want to be able to archive/delete inappropriate posts, so that I stop the spread of fake news and hate speech publications on the platform. |  
| US405 | Ban comments | Medium | As a moderator, I want to be able to archive/delete inappropriate comments, so that I stop hate speech on the platform. |  


Table 6: Moderator's user stories

#### 2.6. System Manager

| Identifier | Name | Priority | Description |  
| ---------- | ---- | -------- | ----------- |
| US501 | Remove Role | High | As an administrator, I want to remove a role, so that the user no longer has that role. |
| US502 | Add Role | High | As an administrator, I want to add a role, so that the user has a new role. |

Table 7: System Manager's user stories

### 3. Supplementary Requirements

This section contains business rules, technical requirements and restrictions on the project.

#### 3.1. Business rules

| Identifier | Name | Description |
| ---------- | ---- | ----------- |  
| BR01 | Vote | An authenticated user cannot vote its own post or comment and can only vote once at each individual thing. |
| BR02 | Follow | An authenticated user cannot follow himself. |
| BR03 | Comment | An authenticated user cannot comment on their own post unless they are replying to someone. |
| BR04 | Moderator | Moderators cannot respond to reports about themselves. |
| BR05 | Report | An authenticated user cannot report their own account, posts or comments. |
| BR06 | Privacy | When an authenticated user deletes their account, all the content associated with it is deleted as well. |
| BR07 | Birthday | Users must be older than 13 when creating the account. |

Table 8: System's business rules

#### 3.2. Technical requirements

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| TR01 | Availability | The system must be available 99 percent of the time in each 24-hour period.|
| TR02 | Accessibility | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use. |
| TR03 | Usability* |  One of the main goals of the system is to present its content in an aesthetically pleasing format. A feature greatly enhanced by an intuitive and user-friendly design.|
| TR04 | Performance* |  With text as its main content, it's crucial to ensure a fast response speed (<3s), to maintain the user's attention in the system and its pages. |
| TR05 | Web application |  The system should be implemented as a Web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). |
| TR06 | Portability |  The server-side system should work across multiple platforms (Linux, Mac OS, etc.). |
| TR07 | Database |      The PostgreSQL 9.4 database management system must be used. |
| TR08 | Security |      The system shall protect information from unauthorised access through the use of an authentication and verification system. |
| TR09 | Robustness |      The system must be prepared to handle and continue operating when runtime errors occur. |
| TR010 | Scalability* |  In order to support a high number of users, the database structure must ensure a fast query response time, for many tables and high quantities of data(posts). |
| TR011 | Ethics |      The system must respect the ethical principles in software development (for example, the password must be stored encrypted to ensure that only the owner knows it). |

Table 9: System's technical requirements

#### 3.3. Restrictions

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| C01 | Deadline |  The system should be ready to use at the end of the semester. |

Table 10: System's restrictions

## A3: User Interface Prototype

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

This artifact aims to identify and describe the user requirements, show the main interactions with the system and preview a draft of the user interface. It consists of 3 sections: an overview of the interface elements and the common features to all pages, a sitemap and the main interaction with the system organized as wire flows.

### 1. Interface and common features

AltArt is a web application developed using HTML, CSS and JavaScript. The user interface also used the Bootstrap framework.

| ![homepage_desktop](uploads/68551af74308a9338d1026edac4fba93/homepage_desktop.png)| ![homepage_mobile](uploads/d25ad85bddab12b2f3fe011435ee0c5c/homepage_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figure 1: Homepage 


![homepage_desktop_sections](uploads/4317d24f3a38462c084ca33d96a0bce9/homepage_desktop_sections.png)

Figure 2: Homepage with common features signaled


The homepage contains the common elements throughout the web application:

1. Logo
 
2. Navbar

3. Content

4. Aside Menu

5. Search and Filter Menu 

6. Footer

### 2. Sitemap

Figure 3 portrays a sitemap, which is a visual representation of the relationship between the pages of a website that shows how all the information fits together.

![sitemap](uploads/9cb16e8c9ced56f32b23a707b0271938/sitemap.png)

Figure 3: Sitemap

### 3. Storyboards

In this first storyboard, we have the main pages of the website: the homepage, category page, advanced search; the footer pages: about us, support and frequently asked questions; and the create post page. The last one is only accessible if the user is authenticated.

![main_pages_wireflow](uploads/039c2b41a0ab37b3f326a3c3b4646f50/main_pages_wireflow.png)

Figure 4: Website homepage storyboard

In this second storyboard, there is the profile pages, account settings, 'My Post' page and the edit and delete the post.

![profile_post_wireflow](uploads/e0b49542e4e71570088b7042ce4dba56/profile_post_wireflow.png)

Figure 5: Website authenticated user storyboard

The third storyboard is the moderator storyboard, describing how moderation is made.

![moderator_wireflow](uploads/8d52b0d1b7a7ca38c33ba626e776ee9e/moderator_wireflow.png)

Figure 6: Website moderator storyboard

The fourth storyboard describes the login with the different user accounts, register and the manage roles page accessible from the system managers' navbar.

![login_wireflow](uploads/43f506f5c87c26a11dd59df794862dc3/login_wireflow.png)

Figure 7: Website authentication and system manager storyboard

Link to Invision project: https://projects.invisionapp.com/freehand/document/rcowiK46S


### 4. Interfaces

> Screenshots, structured in subsections, including a reference, a description and a URL to the working version.

* [UI01: HomePage](#UI01-Homepage)

* [UI02: Advanced Search](#UI02-Advanced-Search)

* [UI03: Category Page](#UI03-Category-Page)

* [UI04: Manage Users](#UI04-Manage-User)

* [UI05: Moderator Dashboard](#UI05-Moderator-Dashboard)

* [UI06: User's Profile](#UI06-User's-Profile)

* [UI07: My profile](#UI07-My-Profile)

* [UI08: Settings](#UI08-Settings)

* [UI09: Login](#UI09-Login)

* [UI10: Register](#UI10-Register)

* [UI11: About Us](#UI11-About-us)

* [UI12: FAQ](#UI12-FAQ)

* [UI13: Support page](#UI13-Support-page)

* [UI14: Post page](#UI14-Post-page)

* [UI15: Create post](#UI15-Create-post)

* [UI16: Edit post](#UI16-Edit-post)

* [UI17: My post](#UI17-My-post)


#### UI01: HomePage
 
This is the page that displays all posts, where all posts appear in an infinite scroll and the user can search and filter them.


| ![homepage_desktop](uploads/68551af74308a9338d1026edac4fba93/homepage_desktop.png)| ![homepage_mobile](uploads/d25ad85bddab12b2f3fe011435ee0c5c/homepage_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 


Figura 8: [Homepage](http://lbaw2123-piu.lbaw-prod.fe.up.pt/) 

#### UI02: Advanced Search

This is the page where the user can do an advanced search and filter the posts.

| ![advanced_search_desktop](uploads/f33ec7d7313066f6b518a1dd71ad465d/advanced_search_desktop.png) | ![advanced_search_mobile](uploads/df928f5cc613503cf586daf1f6f4880d/advanced_search_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 9: [Advanced Search](http://lbaw2123-piu.lbaw-prod.fe.up.pt/advanced_search.php)

#### UI03: Category Page

A page only containing post of a certain category of the website posts.

| ![category_desktop](uploads/36f2ba410af5cffa900b28ece624777d/category_desktop.png) | ![category_mobile](uploads/75348caae4c51aac174385ed3d62bedb/category_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 10: [Category Page](http://lbaw2123-piu.lbaw-prod.fe.up.pt/category_page.php) 


#### UI04: Manage Moderators

This is the page where the system manager can add or remove the moderator role to the users.

| ![manage_moderators_desktop](uploads/2662e7d3d240bf0526876f4805e097b3/manage_moderators_desktop.png) | ![manage_moderators_mobile](uploads/a42e2141cdbb9a88d89f6b12fbaf18d7/manage_moderators_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 11: [Manage Users](http://lbaw2123-piu.lbaw-prod.fe.up.pt/manage_moderators.php)

#### UI05: Moderator Dashboard

This is the page that contains the reports made, either on posts or comments. Moderators can assign reports to them and act on the reports that are assigned to them.

| ![moderatordashboard_desktop](uploads/b4e241e110bf48cdb50b8996bf6e591a/moderatordashboard_desktop.png) | ![moderatordashboard_mobile](uploads/6b75d982135f14e28f60b920255ce3e2/moderatordashboard_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 12: [Moderator Dashboard](http://lbaw2123-piu.lbaw-prod.fe.up.pt/moderator_dashboard.php)

#### UI06: User's Profile

On this page, the user can see other user's profile, like their info and bio and posts, can also follow/unfollow, block/unblock them.

| ![usersprofile_desktop](uploads/cb54d18e098b6ce63e24d85b6e46e814/usersprofile_desktop.png) | ![usersprofile_mobile](uploads/f06cab2ddf5a8c3da7e045fc9e71d0a4/usersprofile_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 13: [User's Profile](http://lbaw2123-piu.lbaw-prod.fe.up.pt/userprofile.php)

#### UI07: My profile

This page represents the user profile, where they can edit their information, see the posts saved by them and the posts they made.

| ![myprofile_desktop](uploads/c580d24b26fc85a9a8de2c00870d4e8e/myprofile_desktop.png) | ![myprofile_mobile](uploads/bf512e5486cd89373d59168a9b30cee7/myprofile_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 14: [My profile](http://lbaw2123-piu.lbaw-prod.fe.up.pt/myprofile.php)

#### UI08: Settings

This is the page where the user can edit their account, add/update their social media and set their preferences.

| ![settings_desktop](uploads/ff69a818bd30e94e67749580a0df0951/settings_desktop.png) | ![settings_mobile](uploads/7259f878d22b2c7d1890442dfb8c98e1/settings_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 15: [Settings](http://lbaw2123-piu.lbaw-prod.fe.up.pt/settings.php)

#### UI09: Login

The page where the user can authenticate themself into the system.

| ![login_desktop](uploads/faaea855a2cf551d4c1e567fe7b043d6/login_desktop.png) | ![login_mobile](uploads/f89f00048785133ecdc499f4eb291610/login_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 16: [Login](http://lbaw2123-piu.lbaw-prod.fe.up.pt/login.php)

#### UI10: Register

The page where the user can create an account and register themself in the website.

| ![register_desktop](uploads/e2363c72b2966a08502d36944211af47/register_desktop.png) | ![register_mobile](uploads/6650b45f37bafd6445abbe04ae4f1bfd/register_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile|

Figura 17: [Register](http://lbaw2123-piu.lbaw-prod.fe.up.pt/register.php)

#### UI11: About Us

The page where the user can find the aim of the website, the website rules and the team.

| ![about-us_desktop](uploads/e7f8f5b9269901638e4c5925209e72b4/about-us_desktop.png) | ![about-us-mobile](uploads/90ea02155900c3f147b38d3b2260dd61/about-us-mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 18: [About Us](http://lbaw2123-piu.lbaw-prod.fe.up.pt/about.php)

#### UI12: FAQ

On this page the most common questions.

| ![faq_desktop](uploads/e206eb82673c2f267ab3dcc55962aaca/faq_desktop.png) | ![faq_mobile](uploads/cbfbbd87e75cf68bf2a808e1cdedaa83/faq_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 19: [FAQ](http://lbaw2123-piu.lbaw-prod.fe.up.pt/faq.php)

#### UI13: Support page

The page where the user can report any problem that has experienced with the website.

| ![support_desktop](uploads/83840f6ac0d3248b4ace4f3eb3423bac/support_desktop.png) | ![support_mobile](uploads/6aec917121dbbe0442f55561dcf99893/support_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 


Figura 20: [Support page](http://lbaw2123-piu.lbaw-prod.fe.up.pt/support.php)

#### UI14: Post page

The page contains the full post content and its comments.

![post_desktop](uploads/3c1aeeb8651eb16abe01a835894f6793/post_desktop.png)

![post_mobile](uploads/eb8f58448ab643496ab5fc044d247a8d/post_mobile.png)

Figura 21: [Post page](http://lbaw2123-piu.lbaw-prod.fe.up.pt/post.php)

#### UI15: Create post

The page where the user can create their own post.

| ![createpost_desktop](uploads/c192120563a93d11a5dc37660e0edf12/createpost_desktop.png) | ![createpost_mobile](uploads/75713e2d76049787b04e27e917e43090/createpost_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 22: [Create post](http://lbaw2123-piu.lbaw-prod.fe.up.pt/createpost.php)

#### UI16: Edit post

The page where the user can edit their own post.

| ![editpost_desktop](uploads/95b03e2562e284c4ec3cff7a2f7ea275/editpost_desktop.png) | ![editpost_mobile](uploads/ca668b19adf139b30c08d0f83ff983b1/editpost_mobile.png)  |
|:-----------------:|:-------------:|
| Desktop | Mobile| 

Figura 23: [Edit post](http://lbaw2123-piu.lbaw-prod.fe.up.pt/editpost.php)          


#### UI17: My post

The page where the user can see their post.

![my_post_desktop](uploads/6dd81f52d9727bc0108d81e4b0affd99/my_post_desktop.png)

![my_post_mobile](uploads/170bf737404d3b08436553241353eaa0/my_post_mobile.png)

Figura 24: [My post](http://lbaw2123-piu.lbaw-prod.fe.up.pt/mypost.php)       

### Revision history

Changes made to the first submission:

1. ...

---

GROUP2123, DD/MM/2021

* Allan Sousa, up201800149@fe.up.pt
* Catarina Fernandes, up201806610@fe.up.pt
* Mariana Truta, up201806543@fe.up.pt
* Rita Peixoto, up201806257@fe.up.pt
