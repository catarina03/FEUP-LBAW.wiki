# EAP: Architecture Specification and Prototype

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

## A7: High-level architecture. Privileges. Web resources specification

> Brief presentation of the artefact goals.

### 1. Overview

Identification and description of the modules.

| Modules | Description |
| ------- | ----------- |
| **M01: Authentication and Individual Profile** | Web resources associated with user authentication and individual profile management, includes features such as: login/logout, register, password recovery, view and edit personal profile information, eliminate account, edit account, edit saved posts, remove followed tags and preferences. |
| **M02: Post**   | Web resources associated with posts. Includes the following features: create post, edit post, delete post, report post, view post, like/dislike post as well as removing like/dislike.  |
| **M03: Comment**   | Web resources associated with comments. Includes features such as adding comment, editing a comment, deleting a comment, comment a comment, like/dislike a comment as well as removing like/dislike, report a comment |
| **M04: Notification**   | Web resources associated with notifications. Includes features as viewing and mark as viewed. |
| **M05: Search**   | Web resource associated with the search of the websites' content. |
| **M06: Static pages**   | Web resources associated with static content. This includes features such as submitting a support request and viewing the About us and FAQ pages.  |
| **M07: Administration**   | Web resources associated with managing user roles, reports, and support requests. This includes features such as:  view role, edit role, delete the post/comment, or ignoring the report and view support requests.|

### 2. Permissions

Definition of the existing permissions necessary to access data and features.

|         | Permission     | Description    |
| ------- | -------------- | -------------- |
| **PUB** | Public         |  Unathenticated user (visitors)|
| **USR** | User           |  Authenticated user |
| **OWN** | Owner          |  Users that are owners of information (e.g. own profile, own post, own coment, ...) |
| **MOD** | Moderator      |  Authenticated user with moderator privileges |
| **SM**  | System Manager | Administrator | 


### 3. Modules

OpenAPI specification in YAML format to describe the web application's web resources.

Link to the `.yaml` file in the group's repository.

Link to the Swagger generated documentation (e.g. `https://app.swaggerhub.com/apis-docs/...`).

```
openapi: 3.0.0

...
```

---


## A8: Vertical prototype

> Brief presentation of the artefact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Name of the user story | Priority of the user story | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Module Name  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name  

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.  
> Link to the prototype source code in the group's git repository.  


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP21gg, DD/MM/2021
 
* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...