# PA: Product and Presentation

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

## A9: Product

We developed a collaborative news website, where a user can create a post with one of five categories: Music, Cinema, TV show, Theatre and Literature and one of three types: news, article and reviews. A user can also see in the home page the top, hot and new posts, which is order by number of likes, number of views and date descendent, respectively. Whenever a user wants to read a post later or just remind it, he can save the post. User can like/dislike, comment and report posts as well as comments. Users with an account can also personalize their home page feed. When viewing posts, users are provided with a search/filter tool to best find the post they desire. Posts contain tags, so user can follow them or search by it. Beyond that there is the user settings and, the moderation and administration of the site.


### 1. Installation

Link to the release with the final version of the source code in the group's git repository: https://git.fe.up.pt/lbaw/lbaw2021/lbaw2123

To run the project image locally, must run the following command:
```
docker run -it -p 8000:80 lbaw2123/lbaw2123
```
**Run PostgresSQL local server**: ```docker-compose up```

**Run Database** : ```php artisan db::seed ```

**Run laravel php local server**: ```php artisan serve```


### 2. Usage

URL to the product: ``` http://lbaw2123.lbaw-prod.fe.up.pt/ ```


#### 2.1. Administration Credentials

Administration URL: ```http://lbaw2123.lbaw-prod.fe.up.pt/administration/roles```  

| Username | Password |
| -------- | -------- |
| nellicombeg | 123456 |

#### 2.2. User Credentials

| Type          | Username  | Password |
| ------------- | --------- | -------- |
| moderator | styrere    | 123456 |
| regular | ssmoote1      | 123456 |



#### 2.3. Mailtrap Credentials

Email: lbaw2123@gmail.com

Password: lbaw2123!$%

### 3. Application Help

A user is always presented with feedback of its actions. For example, when saving a post, beyond the visual change of a plus sign to a check sign, is always presented with a notification in the bottom right corner. Every time the user tries to access something for which has no permissions a corresponding page is shown and in the cases that the reason is the lack of authentication there is a button to open the login modal. Actions like delete ask for additional confirmation with a confirmation modal.

### 4. Input Validation

Our product uses client side and server side validation. On the client side it is used with the intent of giving feedback on the adequacy of the input. On the server side, we guarantee all requests are valid and are not meant to exploit our product.

The first one can be seen in the comment form:

![image](uploads/686290871c94317f6b809972c2d82ae8/image.png)

 The second exists in all our forms. Here is an example in the edit account:

![image](uploads/b8d6266296d3e00841dd1136e08f42b6/image.png)


> Describe how input data was validated, and provide examples to scenarios using HTML validation and server-side validation.  

### 5. Check Accessibility and Usability

This section contains the results of accessibility and usability tests: 

> Provide the results  (as PDF files included in the submitted ZIP file on Moodle), using respectively the following checklists:  
> https://ux.sapo.pt/checklists/acessibilidade/  
> https://ux.sapo.pt/checklists/usabilidade/  

### 6. HTML & CSS Validation

This section contains the results of the validation of the HTML and CSS code: 

> Provide the results (as PDF files included in the submitted ZIP file on Moodle) of the validation of the HTML and CSS code using the following tools:  
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/  

### 7. Revisions to the Project

Since the requierements specification stage there weren't any major changes to our projects. The main revisions done to the project were some pages design and the addition of some logic user stories. 

### 8. Implementation Details

#### 8.1. Libraries Used

In our project  the extra things used are the following:

* FontAwesome

Font Awesome is a font and icon toolkit. It was used in most of our web app icons.

Link to example of use: ```http://lbaw2123.lbaw-prod.fe.up.pt/```

* Mailtrap:

Mailtrap is a testing tool and is not designed to deliver emails to real addresses. It was used to test the recovery of passwords.

Link to example of use: ```http://lbaw2123.lbaw-prod.fe.up.pt/forgot_password```

* TinyMCE

TinyMCE is an online rich-text editor. It was used in the creation and edition of posts. 

Link to example of use: ```http://lbaw2123.lbaw-prod.fe.up.pt/addpost```


#### 8.2 User Stories

The following table describes the implementation status of each user story.

| US Identifier | Name    | Priority                       | Team members               | State  |
| ------------- | ------- | ------------------------------ | -------------------------- | ------ |
| US101 | Sign In | Mandatory | Mariana Truta | 80% |
| US102 | Sign Up | Mandatory | Mariana Truta | 80% |
| US001 | Homepage | Mandatory | Rita Peixoto | 100% |
| US004 | Read Post | Mandatory | Allan Sousa | 100% |
| US308 | View my posts | Mandatory | Allan Sousa | 100% |  
| US201 | Sign out | Mandatory | Mariana Truta | 100% |
| US301 | Publish Post | Mandatory | Catarina Fernandes | 80% |
| US302 | Edit Post | Mandatory | Catarina Fernandes | 80% |
| US303 | Remove Post | Mandatory | Allan Sousa | 100% |
| US006 | About Page | Mandatory | Allan Sousa | 100% |  
| US007 | FAQ Page | Mandatory | Allan Sousa | 100% |  
| US304 | Comment Post | Mandatory | Allan Sousa | 100% |  
| US305 | Edit my comment | Mandatory | Allan Sousa | 100% |  
| US306 | Delete my comment | Mandatory | Allan Sousa | 100% |  
| US307 | Answer Comment | Mandatory | Allan Sousa | 100%  |  
| US002 | Search by text | Mandatory | Rita Peixoto | 100% |  
| US003 | Filter Posts | Mandatory | Rita Peixoto | 100% |    
| US202 | Edit profile | Mandatory | Catarina Fernandes | 50% |  
| US203 | View profile | Mandatory | Catarina Fernandes | 80% | 
| US220| Visit another profile | Important | Catarina Fernandes | 50% |   
| US501 | Remove Role|  Mandatory | Mariana Truta | 100% |   
| US502 | Add Role | Mandatory | Mariana Truta | 100% |  
| US401 | Dashboard | Mandatory | Mariana Truta | 0% |   
| US204 | Follow user | Mandatory | Catarina Fernandes | 100% |   
| US205 | Unfollow user | Mandatory | Catarina Fernandes | 100% | 
| US213 | Personalized Homepage | Important |  Rita Peixoto | 100% |  
| US207 | Vote Post | Important | Rita Peixoto | 100% | 
| US208 | Remove vote post | Important | Rita Peixoto | 100% | 
| US209 | Change vote post| Important | Rita Peixoto | 100% | 
| US309 | Preview post| Important | Catarina Fernandes |  | 
| US218 | Edit account | Important | Rita Peixoto | 100% |
| US219 | Delete account | Important | Rita Peixoto | 100% |
| US210 | Vote comment| Important | Rita Peixoto | 100% | 
| US211 | Remove vote comment| Important | Rita Peixoto | 100% | 
| US212 | Change vote comment| Important | Rita Peixoto | 100% |   
| US402 | Assign report | Important | Mariana Truta | 100% | 
| US403 | Filter reports | Important | Mariana Truta |  |
| US206 | Report content | Important | Allan Sousa | 100% |
| US214 | Follow tag | Important | Allan Sousa | 100% |  
| US215 | Unfollow tag | Important | Allan Sousa | 100% |  
| US216 | Save post | Important | Allan Sousa | 100% |  
| US217 | Remove saved post | Important | Allan Sousa | 100% |   
| US404 | Ban posts | Important | Mariana Truta | 100% |
| US405 | Ban comments | Important | Mariana Truta | 100% |
| US105 | Recover password | Optional | Rita Peixoto | 100% |
| US222 | Block user | Optional | Rita Peixoto |  |
| US223 | Unblock user | Optional | Rita Peixoto |  |
| US221 | Notifications | Optional | Allan Sousa |  | 
| US005 | Support Page | Optional | --- |  |
| US103 | Sign In using Google API | Optional | --- |  |
| US104 | Sign Up using Google API | Optional | --- |  |
---


## A10: Presentation
 
> This artefact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).  

> URL to the product: http://lbaw21gg.lbaw-prod.fe.up.pt  

> Slides used during the presentation should be added, as a PDF file, to the group's repository and linked to here.

### 2. Video presentation

> Screenshot of the video plus the link to the lbaw20gg.mp4 file  

> - Upload the lbaw20gg.mp4 file to the video uploads' [Google folder](https://drive.google.com/open?id=1C8ZAcqh6HRPsQEVpTRDeNNPwzKWXLPh4 "Videos folder"). You need to use a Google U.Porto account to upload the video.  
> - The video must not exceed 2 minutes.  
> - Include a link to the video on the Google Drive folder.

---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP2123, 08/06/2021

* Allan Sousa, up201800149@fe.up.pt
* Catarina Fernandes, up201806610@fe.up.pt
* Mariana Truta, up201806543@fe.up.pt
* Rita Peixoto, up201806257@fe.up.pt (Editor)