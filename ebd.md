# EBD: Database Specification Component

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

## A4: Conceptual Data Model

The goal of this artefact is to identify and describe the entities of our domain and the relationships between them in a UML Class Diagram.

### 1. Class diagram

![UML_A4](uploads/63e5c0385d953339fc1ddd2d192db542/UML_A4.png)

Figure 1: UML Class Diagram for the representation of the entities and their attributes and the relationships between them

### 2. Additional Business Rules
 
* A user can not save their own post.
* A user cannot vote on their own post. True means like and false dislike.
* A user cannot comment on its own post, they can only answer in a thread.
* There can only be 2 levels of comments (comments and thread comments), thread comments in a thread comment is not allowed.
* A user cannot vote on their own post. 
* In the like attribute of the vote class, true means like and false dislike.
* A user can not report their own post/comment and cannot assign themselves to a report regarding their post/comment.
* birthdate.year < actualyear-13
* reported_date < closed_date
* 1 <= impact <= 5
* In the comment class, the id_comment references the main comment of the thread, if the comment is not a thread comment, this attribute is null.
* The message of the notification is generated automatically according to what is being notified.

All other business rules are presented in the UML class diagram as UML notes.

---


## A5: Relational Schema, validation and schema refinement

This artefact specifies the Relational Schema derived from the UML Class Diagram and validates the schema, checking that every relation is, as long as possible, in BCNF (Boyce-Codd Normal Form).

### 1. Relational Schema

Relation schemas are specified in the compact notation in the following table:

| Relation Identifier | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | post(<ins>id</ins>, title NN, thumbnail NN, content NN, is_spoiler NN DF false, created_at NN DF NOW(), n_views NN DF 0, type NN CK type in PostTypes , category NN CK category in CategoryTypes, user_id->authenticated_user NN)           |
| R02                | authenticated_user(<ins>id</ins>, username UK NN, name NN, email UK NN, password NN, birthdate NN CK (NOW() - birthdate)>13, bio NN DF "Welcome to my profile!", instagram, twitter, facebook, linkedin, show_people_i_follow NN DF false,  show_tags_i_follow NN DF false, user_type NN CK user_type in UserType, profile_photo)            |
| R03                | tag(<ins>id</ins>, name UK NN) |
| R04                | post_tag(<ins>post_id</ins>->post, <ins>tag_id </ins>->tag) |
| R05                | photo(<ins>id</ins>, path NN, post_id -> post NN) |
| R06                | comment(<ins>id</ins>, content NN, user_id->authenticated_user NN, comment_date NN DF NOW(), comment_id-> comment, post_id -> post NN) |
| R07                | saves(<ins>user_id</ins>->authenticated_user, <ins>post_id</ins>->post) |
| R08                | support(<ins>id</ins>, problem NN, browser NN, frequency NN CK frequency in  Frequency, impact NN CK impact >= 1 AND impact <= 5, email UK NN) | 
| R09                | faq(<ins>id</ins>, question NN, answer NN) |
| R10                | follow_tag(<ins>user_id</ins>->authenticated_user, <ins>tag_id</ins>->tag) |
| R11                | vote_post(<ins>user_id</ins>->authenticated_user, <ins>post_id</ins>->post, like NN) | 
| R12                | vote_comment(<ins>user_id</ins>->authenticated_user, <ins>comment_id</ins>->comment, like NN) |
| R13                | block_user(<ins>blocking_user</ins>->authenticated_user, <ins>blocked_user</ins>->authenticated_user) |
| R14                | follow_user(<ins>following_user</ins>->authenticated_user, <ins>followed_user</ins>->authenticated_user) |
| R15 | report(<ins>id</ins>, reported_date NN DF NOW(), accepted, closed_date CK (reported_date < closed_date, motive NN CK motive in ReportMotive, user_reporting-> authenticated->user, user_assigned->authenticated_user DF NULL CK user_reporting != user_assigned, post_reported->post, comment_reported->comment CK (post_reported is NULL OR comment_reported is NULL) AND NOT(post_reported is NULL AND comment_reported is NULL)) | 
| R16                | notification(<ins>id</ins>, created_date NN, notificated_user->authenticated_user NN), read NN DF false, type in NotificationType NN, post_id->post, follower_id->authenticated_user, comment_id->comment, (voted_user, voted_post)-> vote_post, (voted_user,voted_comment)-> vote_comment, reported_id, CK((type = 'publish' AND post_id is not null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> publish notification OR (type = 'follow' AND post_id is null AND follower_id is not null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> follow notification OR (type = 'vote' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is not null AND voted_post is null AND voted_user is not null AND report_id is null) --> vote comment notification OR (type = 'vote' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is not null AND voted_user is not null AND report_id is null) --> vote post notification OR (type = 'comment' AND post_id is null AND follower_id is null AND comment_id is not null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> comment notification OR (type = 'report' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is not null) --> report notification) |


---
Note: UK means UNIQUE KEY, NN means NOT NULL, DF means DEFAULT and CK means CHECK.

### 2. Domains

The Relational Schema requires the following additional domains: 

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| CategoryTypes    | Enum(‘Music’,’ Tv Show’, ‘Cinema’, ‘Theatre’, ‘Literature’) |
| PostTypes    | Enum(‘News’, ‘Article’, ’Review’) |
| ReportMotive    | Enum(‘Fake news’, 'Inappropriate content', ’Abusive content’, ’Hate speech’, ’Other’) |
| UserType | Enum('Regular', 'Moderator', 'System Manager') | 
| Frequency | Enum('Rarely', 'Often', 'Very Often') |
| NotificationType| ENUM ('publish', 'follow', 'vote', 'comment', 'report')|

### 3. Functional Dependencies and schema validation

Validation of the relational schema: 

| **TABLE R01**   | post               |
| --------------  | ---                |
| **Keys**        | {id}  |
| **Functional Dependencies:** |       |
| FD0101          | id → {title, thumbnail, content, is_spoiler, created_at, n_views, type, category, user_id->authenticated_user} |
| **NORMAL FORM** | BCNF               |

| **TABLE R02**   | authenticated_user               |
| --------------  | ---                |
| **Keys**        | {id}, {username}, {email}  |
| **Functional Dependencies:** |       |
| FD0201          | id → {username, name, email, password, birthdate, bio, instagram, twitter, facebook, linkedin, show_people_i_follow, show_tags_i_follow,user_type, profile_photo} |
| FD0202          | username → {id, name, email, password, birthdate, bio, instagram, twitter, facebook, linkedin, show_people_i_follow, show_tags_i_follow, user_type, profile_photo} |
| FD0203          | email → {id, username, name, password, birthdate, bio, instagram, twitter, facebook, linkedin, show_people_i_follow, show_tags_i_follow, user_type, profile_photo} |
| **NORMAL FORM** | BCNF               |


| **TABLE R03**   | tag               |
| --------------  | ---                |
| **Keys**        | { id }, { name }  |
| **Functional Dependencies:** |       |
| FD0301          | id → {name} |
| FD0302          | name → {id} |
| **NORMAL FORM** | BCNF               | 

| **TABLE R04**   | post_tag               |
| --------------  | ---                |
| **Keys**        | {post_id, tag_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |

| **TABLE R05**   | photo               |
| --------------  | ---                |
| **Keys**        | {id}  |
| **Functional Dependencies:** |       |    
| FD0501          | id → {path, post_id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R06**   | comment               |
| --------------  | ---                |
| **Keys**        | {id}  |
| **Functional Dependencies:** |       |
| FD0601          | id → {content, user_id, comment_date, post_id, comment_id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R07**   | saves             |
| --------------  | ---                |
| **Keys**        | {user_id, post_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R08**   | support                |
| --------------  | ---                |
| **Keys**        | { id, email }  |
| **Functional Dependencies:** |       |
| FD0801          | id → {problem, browser, frequency, impact, email} |
| FD0802 | email → {id, problem, browser, frequency, impact} |
| **NORMAL FORM** | BCNF               |

| **TABLE R09**   | faq               |
| --------------  | ---                |
| **Keys**        | {id},{question},{answer}    |
| **Functional Dependencies:** |       |
| FD0901          | id → {question, answer}|
| FD0902          | question → {id, answer} |
| FD0903          | answer → {id, question} |
| **NORMAL FORM** | BCNF               |


| **TABLE R10**   | follow_tag            |
| --------------  | ---                |
| **Keys**        | {user_id,tag_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R11**   | vote_post             |
| --------------  | ---                |
| **Keys**        | {user_id, post_id}  |
| **Functional Dependencies:** |       |
| FD1101          | user_id, post_id → {like} |
| **NORMAL FORM** | BCNF               |


| **TABLE R12**   | vote_comment               |
| --------------  | ---                |
| **Keys**        | {user_id, comment_id} |
| **Functional Dependencies:** |       |
| FD1201          | user_id, comment_id → {like} |
| **NORMAL FORM** | BCNF               |


| **TABLE R13**   | block_user             |
| --------------  | ---                |
| **Keys**        | {blocking_user, blocked_user}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R14**   | follow_user             |
| --------------  | ---                |
| **Keys**        | {following_user , followed_user}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R15**   | report             |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD1501          | id → {reported_date, motive, accepted, closed_date, user_reporting, user_assigned, post_reported, comment_reported} |
| **NORMAL FORM** | BCNF               |


| **TABLE R16**   | notification                |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD1601          | id → {created_date, notificated_user, read, type, post_id, follower_id, comment_id, voted_comment, voted_post, voted_user, report_id } |
| **NORMAL FORM** | BCNF               |


As it has been proved, all relation schemas are in Boyce–Codd Normal Form and therefore there is no need to do any normalization.



### 4. SQL Code

The SQL code needed to build the database of the presented Relational Schema:

```sql

DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS authenticated_user CASCADE;
DROP TABLE IF EXISTS tag CASCADE;
DROP TABLE IF EXISTS post_tag CASCADE;
DROP TABLE IF EXISTS photo CASCADE;
DROP TABLE IF EXISTS "comment" CASCADE;
DROP TABLE IF EXISTS saves CASCADE;
DROP TABLE IF EXISTS support CASCADE;
DROP TABLE IF EXISTS faq CASCADE;
DROP TABLE IF EXISTS follow_tag CASCADE;
DROP TABLE IF EXISTS vote_post CASCADE;
DROP TABLE IF EXISTS vote_comment CASCADE;
DROP TABLE IF EXISTS block_user CASCADE;
DROP TABLE IF EXISTS follow_user CASCADE;
DROP TABLE IF EXISTS report CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS publish_notification CASCADE;
DROP TABLE IF EXISTS follow_notification CASCADE;
DROP TABLE IF EXISTS vote_notification CASCADE;
DROP TABLE IF EXISTS comment_notification CASCADE;
DROP TABLE IF EXISTS report_notification CASCADE;

DROP TYPE IF EXISTS category_types;
DROP TYPE IF EXISTS post_types;
DROP TYPE IF EXISTS report_motives;
DROP TYPE IF EXISTS user_types;
DROP TYPE IF EXISTS frequency_types;
DROP TYPE IF EXISTS notification_types;

CREATE TYPE category_types AS ENUM ('music', 'tv show', 'cinema', 'theatre', 'literature');
CREATE TYPE post_types AS ENUM ('news', 'article','review');
CREATE TYPE report_motives AS ENUM ('Fake news', 'Innapropriate content', 'Abusive content', 'Hate speech', 'Other');
CREATE TYPE user_types AS ENUM ('System Manager', 'Moderator', 'Regular');
CREATE TYPE frequency_types AS ENUM ('Rarely', 'Often', 'Very Often');
CREATE TYPE notification_types AS ENUM ('publish', 'follow', 'vote', 'comment', 'report');

CREATE TABLE tag(
    id SERIAL PRIMARY KEY,
    name text UNIQUE NOT NULL
);

CREATE TABLE authenticated_user (
    id SERIAL PRIMARY KEY,
    username text UNIQUE NOT NULL,
    name text NOT NULL,
    email text UNIQUE NOT NULL ,
    password text NOT NULL,
    birthdate DATE NOT NULL,
    bio TEXT NOT NULL DEFAULT 'Welcome to my profile',
    instagram text,
    twitter text,
    facebook text,
    linkedin text,
    show_people_i_follow boolean DEFAULT FALSE NOT NULL,
    show_tags_i_follow boolean DEFAULT FALSE NOT NULL,
    authenticated_user_type user_types NOT NULL DEFAULT 'Regular',
    profile_photo BYTEA,
    CONSTRAINT min_age CHECK (birthdate <= (CURRENT_DATE - interval '13' year ))
);

CREATE TABLE post(
    id SERIAL PRIMARY KEY,
    title text NOT NULL,
    thumbnail BYTEA NOT NULL,
    content text NOT NULL,
    is_spoiler boolean DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW() NOT NULL,
    n_views integer NOT NULL DEFAULT 0,
    type post_types NOT NULL,
    category category_types NOT NULL,
    user_id integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE
);

CREATE TABLE photo(
    id SERIAL PRIMARY KEY,
    photo BYTEA NOT NULL,
    post_id integer NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE post_tag(
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    tag_id integer REFERENCES tag(id) ON DELETE CASCADE,
    CONSTRAINT pk_post_tag PRIMARY KEY (post_id, tag_id)
);

CREATE TABLE "comment"(
    id SERIAL PRIMARY KEY,
    content text NOT NULL,
    user_id integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    comment_date TIMESTAMP DEFAULT NOW() NOT NULL,
    post_id integer NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE
);


CREATE TABLE saves(
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    CONSTRAINT pk_save_post PRIMARY KEY (user_id, post_id)
);

CREATE TABLE support(
    id SERIAL PRIMARY KEY,
    problem text NOT NULL,
    browser text NOT NULL,
    frequency frequency_types NOT NULL,
    impact integer NOT NULL CHECK (impact > 0 AND impact < 6),
    email text UNIQUE NOT NULL
);

CREATE TABLE faq(
    id SERIAL PRIMARY KEY,
    question text NOT NULL,
    answer text NOT NULL
);

CREATE TABLE follow_tag (
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    tag_id integer REFERENCES tag(id) ON DELETE CASCADE,
    CONSTRAINT pk_user_tag PRIMARY KEY (user_id, tag_id)
);

CREATE TABLE vote_post (
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    "like" boolean NOT NULL,
    CONSTRAINT pk_user_post PRIMARY KEY (user_id, post_id)
);

CREATE TABLE vote_comment (
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE,
    "like" boolean NOT NULL,
    CONSTRAINT pk_vote_comment PRIMARY KEY (user_id, comment_id)
);

CREATE TABLE block_user(
    blocking_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    blocked_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_blocking_blocked PRIMARY KEY (blocking_user, blocked_user),
    CHECK (blocking_user  IS DISTINCT FROM blocked_user)
);

CREATE TABLE follow_user(
    following_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    followed_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_following_followed PRIMARY KEY (following_user, followed_user), 
    CHECK (following_user IS DISTINCT FROM followed_user)
);

CREATE TABLE report(
    id SERIAL PRIMARY KEY,
    reported_date DATE NOT NULL DEFAULT NOW(),
    accepted BOOLEAN,
    closed_date DATE,
    motive report_motives NOT NULL,
    user_reporting integer REFERENCES authenticated_user(id),
    user_assigned integer REFERENCES authenticated_user(id),
    comment_reported integer REFERENCES "comment"(id) ON DELETE CASCADE,
    post_reported integer  REFERENCES post(id) ON DELETE CASCADE,
    CHECK(user_reporting IS DISTINCT FROM user_assigned), 
    CHECK((comment_reported IS NULL AND post_reported IS NOT NULL) OR (comment_reported IS NOT NULL AND post_reported IS NULL)),
    CHECK(reported_date < closed_date)
);

CREATE TABLE notification(
    id SERIAL PRIMARY KEY,
    created_date TIMESTAMP DEFAULT NOW() NOT NULL,
    notificated_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    read BOOLEAN DEFAULT FALSE NOT NULL,
    type notification_types NOT NULL,
    post_id integer REFERENCES post(id) ON DELETE CASCADE, --> publish notification
    follower_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE, --> follow notification
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE, --> comment notification
    voted_comment integer, --> vote comment notification
    voted_post integer, --> vote post notification
    voted_user integer, --> vote notification
    CONSTRAINT pk_vote_post_not FOREIGN KEY (voted_user, voted_post) REFERENCES vote_post(user_id, post_id) ON DELETE CASCADE, --> vote post notification
    CONSTRAINT pk_vote_comment_not FOREIGN KEY (voted_user, voted_comment) REFERENCES vote_comment(user_id, comment_id) ON DELETE CASCADE, --> vote comment notification
    report_id integer REFERENCES report(id) ON DELETE CASCADE, --> report notification
    CHECK(
        (type = 'publish' AND post_id is not null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> publish notification
        OR
        (type = 'follow' AND post_id is null AND follower_id is not null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> follow notification
        OR
        (type = 'vote' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is not null AND voted_post is null AND voted_user is not null AND report_id is null) --> vote comment notification
        OR
        (type = 'vote' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is not null AND voted_user is not null AND report_id is null) --> vote post notification
        OR
        (type = 'comment' AND post_id is null AND follower_id is null AND comment_id is not null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> comment notification
        OR
        (type = 'report' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is not null) --> report notification
    )

);


```

Link to the above script can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2123/-/blob/master/database/create.sql).

---


## A6: Indexes, triggers, user functions, transactions and population

This artefact contains the physical schema of the database, specifying the estimated growth of all relations. It also specifies the most frequent queries and updates, the identification and characterisations of the indexes, the triggers and the transactions necessary to ensure the data's integrity, and the scripts needed to create and populate the database.  

### 1. Database Workload
 
A study of the predicted system load, including the estimated growth of all relations, most import queries and updates.
 
#### 1.1. Tuple Estimation
 

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01 | post | tens of thousands| dozens per week |
| R02 | authenticated_user | tens of thousands | dozens per week |
| R03 | tag | tens of thousands | dozens per week |
| R04 | post_tag | tens of thousands | dozens per week |
| R05 | photo | tens of thousands | dozens per week|
| R06 | comment | tens of thousands | dozens per week |
| R07 | saves | tens of thousands | dozens per week |
| R08 | support | dozens | no growth |
| R09 | faq | units | no growth |
| R10 | follow_tag | tens of thousands | dozens per week |
| R11 | vote_post | hundreds of thousands | hundreds per week |
| R12 | vote_comment | tens of thousands | dozens per week |
| R13 | block_user | hundreds | units per week |
| R14 | follow_user | tens of thousands | dozens per week |
| R15 | report | dozens | no growth |
| R16 | notification | hundreds of thousands| thousands per week|


#### 1.2. Frequent Queries
 
Most important SELECT queries and their frequency.  

|Query|SELECT01|
| --- | ------ |
|Description| Posts order by publication date as a visitor |
|Frequency| Tens of thousands per day |
##### SQL Code
```sql 
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id
ORDER BY created_at DESC; 
```
Note: Queries for posts order by the number of likes and number of views are similar to this one.

|Query|SELECT02|
| --- | ------ |
|Description| Posts order by publication date as an authenticated user |
|Frequency| Tens of thousands per day |
##### SQL Code
```sql
SELECT DISTINCT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, block_user, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post WHERE vote_post.like GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND post.user_id NOT IN (SELECT blocked_user FROM block_user WHERE blocking_user = 3) AND post.user_id NOT IN (SELECT blocking_user FROM block_user WHERE blocked_user = 3)
ORDER BY created_at DESC; 
```
Note: Queries for posts order by the number of likes and number of views are similar to this one.

|Query|SELECT03|
| --- | ------ |
|Description| Category's posts |
|Frequency| Tens of thousands per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND category = $category
ORDER BY created_at DESC; 
```

|Query|SELECT04|
| --- | ------ |
|Description| User's posts |
|Frequency| Thousands per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND post.user_id = $user_id
ORDER BY created_at DESC; 
```

|Query|SELECT05|
| --- | ------ |
|Description| Single comments of post |
|Frequency| Tens of thousands per day |
##### SQL Code
```sql
SELECT content, comment_date 
FROM comment
WHERE post_id = $post_id and comment_id is null
ORDER BY comment_date DESC;
```

|Query|SELECT06|
| --- | ------ |
|Description| Comments of comment |
|Frequency| Tens of thousands per day |
##### SQL Code
```sql
SELECT content, comment_date 
FROM comment
WHERE comment_id = $comment_id
ORDER BY comment_date DESC;
```

|Query|SELECT07|
| --- | ------ |
|Description| User's info for profile |
|Frequency| Thousands per day |
##### SQL Code
```sql
SELECT username, name, instagram, twitter, facebook, linkedin, profile_photo
FROM authenticated_user
WHERE id = $id;
```

|Query|SELECT08|
| --- | ------ |
|Description| All user's info for settings page |
|Frequency| Hundreds per day |
##### SQL Code
```sql
SELECT *
FROM authenticated_user
WHERE id = $id;
```

|Query|SELECT09|
| --- | ------ |
|Description| Get type of all users |
|Frequency| Hundreds per week |
##### SQL Code
```sql
SELECT username, authenticated_user_type
FROM authenticated_user
ORDER BY authenticated_user_type;
```

|Query|SELECT10|
| --- | ------ |
|Description| All posts with tags followed by a given user |
|Frequency| Thousands per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, follow_tag, post_tag, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND follow_tag.user_id = $user_id AND post_tag.post_id = post.id AND post_tag.tag_id = follow_tag.tag_id
ORDER BY created_at DESC; 
```

|Query|SELECT11|
| --- | ------ |
|Description| All posts from users followed by a certain user |
|Frequency| Thousands per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, follow_user, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND follow_user.following_user = $id AND follow_user.followed_user = post.user_id
ORDER BY created_at DESC;
```

|Query|SELECT12|
| --- | ------ |
|Description| Get all saved posts |
|Frequency| Thousands per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, saves, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND saves.user_id = $user_id AND saves.post_id = post.id
ORDER BY created_at DESC; 
```

|Query|SELECT13|
| --- | ------ |
|Description| Get all tags followed |
|Frequency| Hundreds per day |
##### SQL Code
```sql
SELECT tag.id, tag.name
FROM tag, follow_tag
WHERE follow_tag.user_id = $id AND tag.id = follow_tag.tag_id;
```

|Query|SELECT14|
| --- | ------ |
|Description| Get all posts from a certain tag |
|Frequency| Hundreds per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, tag, post_tag, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND tag.name = $tag_name AND post_tag.tag_id = tag.id AND post_tag.post_id = post.id 
ORDER BY created_at DESC;
```

|Query|SELECT15|
| --- | ------ |
|Description| Get all posts from a certain time interval |
|Frequency| Hundreds per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND created_at >= $start_date AND created_at <= $end_date
ORDER BY created_at DESC;
```

|Query|SELECT16|
| --- | ------ |
|Description| All reports main info |
|Frequency| Hundreds per day |
##### SQL Code
```sql
(SELECT post.id, title, user_id AS content_author, count(user_reporting) AS n_reports, most_frequent_motive.motive
FROM report, post, (SELECT post_reported, motive, count(motive) AS motive_freq FROM report WHERE comment_reported is null AND closed_date is null GROUP BY post_reported, motive) AS most_frequent_motive
WHERE closed_date is null AND most_frequent_motive.post_reported = post.id AND most_frequent_motive.motive in (SELECT motive FROM report WHERE post_reported = post.id AND closed_date is null GROUP BY motive, post_reported ORDER BY COUNT(motive) DESC LIMIT 1) AND report.post_reported = post.id AND user_reporting <> $user_id AND (user_assigned = $user_id OR user_assigned is null)
GROUP BY post.id, title, user_id, most_frequent_motive.motive)
union
(SELECT post.id, title, comment.user_id AS content_author, count(user_reporting) AS n_reports, most_frequent_motive.motive
FROM report, post, "comment", (SELECT post_reported, motive, count(motive) AS motive_freq FROM report WHERE comment_reported is null AND closed_date is null GROUP BY post_reported, motive) AS most_frequent_motive
WHERE closed_date is null AND most_frequent_motive.post_reported = post.id AND most_frequent_motive.motive in (SELECT motive FROM report WHERE post_reported = post.id AND closed_date is null GROUP BY motive, post_reported ORDER BY COUNT(motive) DESC LIMIT 1) AND report.comment_reported = comment.id AND post.id = comment.post_id AND user_reporting <> $user_id AND (user_assigned = $user_id OR user_assigned is null)
GROUP BY post.id, title, comment.user_id, most_frequent_motive.motive)
ORDER BY n_reports DESC
```

|Query|SELECT17|
| --- | ------ |
|Description| Search content/title of post |
|Frequency| Thousands per day |
##### SQL Code
```sql
SELECT DISTINCT title, thumbnail, content, is_spoiler, created_at, n_views, category, post.user_id, n_likes
FROM post, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post
WHERE likes_post.post_id = post.id AND (to_tsvector('english', title || ' ' || content)) @@ plainto_tsquery('english',$input);
ORDER BY created_at DESC;
```

|Query|SELECT18|
| --- | ------ |
|Description| All user's notifications  |
|Frequency| Tens of thousands per day |
##### SQL Code
```sql
SELECT *
FROM notification
WHERE notificated_user = $user_id AND read = false
ORDER BY created_date;
```

|Query|SELECT19|
| --- | ------ |
|Description| Information of post |
|Frequency| Ten of thousands per day |
##### SQL Code
```sql
SELECT title, thumbnail, content, is_spoiler, created_at, n_views, type, category, user_id, n_likes, n_dislikes, n_comments
FROM post, (SELECT post_id, COUNT(user_id) AS n_likes
FROM vote_post
WHERE vote_post.like
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_likes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = true AND vote_post.post_id = post.id)) AS likes_post,
(SELECT post_id, COUNT(user_id) AS n_dislikes
FROM vote_post
WHERE vote_post.like = false
GROUP BY post_id
union
SELECT id AS post_id, 0 AS n_dislikes
FROM post
WHERE not exists (SELECT DISTINCT post_id from vote_post WHERE vote_post.like = false AND vote_post.post_id = post.id)) AS dislikes_post,
(SELECT post_id, (number_comments + number_single_comments) AS n_comments 
FROM 
( SELECT C1.post_id AS post_id, count(C2.comment_id) AS number_comments
FROM comment C1, comment C2
WHERE C2.comment_id = C1.id AND C1.post_id IS NOT null
GROUP BY C1.post_id
 union
 SELECT id AS post_id, 0 AS number_comments
 FROM post
 WHERE NOT EXISTS (SELECT * FROM comment C1, comment C2 WHERE C2.comment_id = C1.id AND C1.post_id = post.id)
) AS t1 NATURAL JOIN
(SELECT post_id, COUNT(id) AS number_single_comments
FROM comment
WHERE post_id IS NOT null
GROUP BY post_id
 union
SELECT id AS post_id, 0 AS n_comments 
FROM post
WHERE NOT EXISTS (SELECT * from comment WHERE post.id = comment.post_id)
) AS t2) AS comments_post
WHERE post.id = likes_post.post_id AND post.id = dislikes_post.post_id AND post.id = comments_post.post_id  AND post.id = $post_id;
```

|Query|SELECT20|
| --- | ------ |
|Description| Search users by username  |
|Frequency| Hundreds per day |
##### SQL Code
```sql
SELECT id, username, authenticated_user_type
FROM authenticated_user
WHERE username ILIKE '_username%';
```

#### 1.3. Frequent Updates

Most important updates (INSERT, UPDATE, DELETE) and their frequency.  

|Query|INSERT01|
| --- | ------ |
|Description| New user registered |
|Frequency| Dozens per week |
##### SQL Code
```sql 
INSERT INTO authenticated_user(username, name, email, password, birthdate)
VALUES ($username, $name, $email, $password, $birthdate); 
```

|Query|INSERT02|
| --- | ------ |
|Description| New Post |
|Frequency| Dozens per week |
##### SQL Code
```sql 
INSERT INTO post(title, thumbnail, content, is_spoiler, type, category, user_id)
VALUES ($title, $thumbnail, $content, $is_spoiler, $type, $category, $user_id);
```

|Query|INSERT03|
| --- | ------ |
|Description| New Report |
|Frequency| Units per week |
##### SQL Code
```sql 
INSERT INTO report(motive, user_reporting, comment_reported, post_reported)
VALUES ($motive, $user_reporting, $comment_reported, $post_reported);
```

|Query|INSERT04|
| --- | ------ |
|Description| New Post Comment |
|Frequency| Dozens per week |
##### SQL Code
```sql 
INSERT INTO "comment"(content, user_id, post_id)
VALUES ($content, $user_id, $post_id);
```

|Query|INSERT05|
| --- | ------ |
|Description| New Comment Comment |
|Frequency| Dozens per week |
##### SQL Code
```sql 
INSERT INTO "comment"(content, user_id, comment_id)
VALUES ($content, $user_id, $comment_id);
```

|Query|INSERT06|
| --- | ------ |
|Description| New Post Vote |
|Frequency| Hundreds per week |
##### SQL Code
```sql
INSERT INTO vote_post(user_id, post_id, "like")
VALUES ($user_id, $post_id, $vote);
```

|Query|INSERT07|
| --- | ------ |
|Description| New Comment Vote |
|Frequency| Dozens per week |
##### SQL Code
```sql
INSERT INTO vote_comment(user_id, comment_id, "like")
VALUES ($user_id, $post_id, $vote);
```

|Query|INSERT08|
| --- | ------ |
|Description| New Tag |
|Frequency| Dozens per week |
##### SQL Code
```sql
INSERT INTO tag(name)
VALUES ($name);
```

|Query|INSERT09|
| --- | ------ |
|Description| New block user |
|Frequency| Units per week |
##### SQL Code
```sql
INSERT INTO block_user(blocking_user, blocked_user)
VALUES ($bloking, $blocked);
```

|Query|INSERT10|
| --- | ------ |
|Description| New follow user |
|Frequency| Dozens per week |
##### SQL Code
```sql
INSERT INTO follow_user(following_user, followed_user)
VALUES ($following_user, $followed_user);
```

|Query|UPDATE01|
| --- | ------ |
|Description| Update type of user |
|Frequency| Dozens per month |
##### SQL Code
```sql
UPDATE authenticated_user
SET authenticated_user_type = $type
WHERE id = $id;
```

|Query|UPDATE02|
| --- | ------ |
|Description| Update social media |
|Frequency| Dozens per month |
##### SQL Code
```sql
UPDATE authenticated_user
SET instagram = $instagram, twitter = $twitter, facebook = $facebook, linkedin = $linkedin
WHERE id = $id;
```

|Query|UPDATE03|
| --- | ------ |
|Description| Update post content |
|Frequency| Dozens per month |
##### SQL Code
```sql
UPDATE post
SET content = $content
WHERE id = $id;
```

|Query|DELETE01|
| --- | ------ |
|Description| Remove user |
|Frequency| Thousands per year |

##### SQL Code
```sql
DELETE FROM authenticated_user
WHERE id = $id;
```

|Query|DELETE02|
| --- | ------ |
|Description| Remove post |
|Frequency| Thousands per year |
##### SQL Code
```sql
DELETE FROM post
WHERE id = $id;
```

|Query|DELETE03|
| --- | ------ |
|Description| Remove post comment |
|Frequency| Thousands per year |
##### SQL Code
```sql
DELETE FROM "comment"
WHERE id = $id;
```

|Query|DELETE04|
| --- | ------ |
|Description| Remove post vote |
|Frequency| Thousands per week |
##### SQL Code
```sql
DELETE FROM vote_post
WHERE id = $id;
```

|Query|DELETE05|
| --- | ------ |
|Description| Remove comment vote |
|Frequency| Hundreds per week |
##### SQL Code
```sql
DELETE FROM vote_comment
where id = $id;
```

|Query|DELETE06|
| --- | ------ |
|Description| Remove tag |
|Frequency| Hundreds per month |
##### SQL Code
```sql
DELETE FROM tag
WHERE id = $id;
```

|Query|DELETE07|
| --- | ------ |
|Description| Remove block user |
|Frequency| Dozens per month  |
##### SQL Code
```sql
DELETE FROM block_user 
WHERE id = $id;
```

|Query|DELETE08|
| --- | ------ |
|Description| Remove follow user |
|Frequency| Hundreds per week  |
##### SQL Code
```sql
DELETE FROM follow_user
WHERE id = $id;
```

### 2. Proposed Indices

Indices proposed to allow faster server access.

#### 2.1. Performance Indices

 Indices proposed to improve the performance of the identified queries.  
 
| **INDEX**  | INDEX01 |
| ----- | ----- |
| **Related Queries** | SELECT04 |
| **Index Relation** | post |
| **Index attribute** | user_id |
| **Index type** | Hash |
| **Cardinality** | Medium |
| **Clustering** | No |
| **Justification** | Cardinality is medium:not a good candidate for clustering. The query doesn’t need support for range search nor sorting. The query is executed frequently. |  

##### SQL Code  
```sql
    CREATE INDEX author_post ON post USING HASH(user_id);
```

| **INDEX**  | INDEX02 |
| ----- | ----- |
| **Related Queries** | SELECT15 |
| **Index Relation** | post |
| **Index attribute** | created_at |
| **Index type** | Btree |
| **Cardinality** | low |
| **Clustering** | No |
| **Justification** | Cardinality is low(a lot of posts can be published at the same date). There is no need for clustering. The query must support sorting by the index attribute. The query is executed many times. |  

###### SQL Code  
```sql
    CREATE INDEX post_date ON post USING BTREE(created_at);
```

| **INDEX**  | INDEX03 |
| ----- | ----- |
| **Related Queries** | SELECT10 |
| **Index Relation** | follow_tag |
| **Index attribute** | user_id |
| **Index type** | Hash |
| **Cardinality** | low |
| **Clustering** | No |
| **Justification** | Cardinality is low(a user can follow a lot of tags). There is no need for clustering. The query doesn’t need support for range search nor sorting by the index attribute. The query is executed many times.|  
 
##### SQL Code  
```sql
    CREATE INDEX user_tags ON follow_tag USING HASH(user_id);
```

| **INDEX**  | INDEX04 |
| ----- | ----- |
| **Related Queries** | SELECT05 |
| **Index Relation** | comment |
| **Index attribute** | post_id |
| **Index type** | Hash |
| **Cardinality** | low |
| **Clustering** | No |
| **Justification** | Cardinality is low(a post can have many comments). The query doesn’t need support for range search. The query is executed many times. |  

##### SQL Code  
```sql
    CREATE INDEX post_comments ON comment USING HASH(post_id);
```  

| **INDEX**  | INDEX05 |
| ----- | ----- |
| **Related Queries** | SELECT06 |
| **Index Relation** | comment |
| **Index attribute** | comment_id |
| **Index type** | Hash |
| **Cardinality** | low |
| **Clustering** | No |
| **Justification** | Cardinality is low(a comment can have many replies). The query doesn’t need support for range search. The query is executed many times. |  

##### SQL Code  
```sql
    CREATE INDEX comment_threads ON comment USING HASH(comment_id);
```  


#### 2.2. Full-text Search Indices 

Indices created to implement full-text search 

| **INDEX**  | INDEX06 |
| ----- | ----- |
| **Related Queries** | SELECT17 |
| **Index Relation** | post |
| **Index attribute** | title,content |
| **Index type** | GIN |
| **Clustering** | No |
| **Justification** | Even though post data is dynamic, updates to the index attributes will be rare.GIN's lookup time is lower than GISTs. |  

##### SQL Code  
```sql
    CREATE INDEX search_post ON post USING GIN( 
        (setweight(to_tsvector('english',title),'A') ||  setweight(to_tsvector('english',content),'B')));
```


### 3. Triggers
 
User-defined functions and triggers to maintain the system's overall data integrity.
| TRIGGER REFERENCE | TRIGGER01 |
| ----- | ----- |
| TRIGGER DESCRIPTION | A blocked authenticated_user cannot follow or be followed by the authenticated_user who blocked them. |
##### SQL Code
```sql
CREATE FUNCTION block_user() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
   DELETE
   FROM follow_user
   WHERE 
      NEW.blocked_user = following_user AND NEW.blocking_user = followed_user
      OR 
      NEW.blocking_user = following_user AND NEW.blocked_user = followed_user;

   RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER block_user 
	AFTER INSERT ON block_user 
	FOR EACH ROW 
	EXECUTE PROCEDURE block_user();
```   


| TRIGGER REFERENCE | TRIGGER02 |
| ----- | ----- |
| TRIGGER DESCRIPTION | An authenticated_user cannot vote on their own post. |
##### SQL Code
```sql
CREATE FUNCTION check_vote_post() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
      SELECT *
      FROM post
      WHERE NEW.post_id = id AND NEW.user_id = user_id)
   THEN
      RAISE EXCEPTION 'The author of a post cant like/dislike their own post.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_vote_post
   AFTER INSERT ON vote_post
   FOR EACH ROW
   EXECUTE PROCEDURE check_vote_post();
```   


| TRIGGER REFERENCE | TRIGGER03 |
| ----- | ----- |
| TRIGGER DESCRIPTION | An authenticated_user cannot vote on their own comment. |
##### SQL Code
```sql
CREATE FUNCTION check_vote_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
      SELECT *
      FROM comment 
      WHERE NEW.comment_id = comment.id AND NEW.user_id = comment.user_id)
   THEN
      RAISE EXCEPTION 'The author of a comment cant like/dislike their own comment.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_vote_comment
    AFTER INSERT ON vote_comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_vote_comment();
```   


| TRIGGER REFERENCE | TRIGGER04 |
| ----- | ----- |
| TRIGGER DESCRIPTION | An author cannot comment on their own post, only in thread comments. |
##### SQL Code
```sql
CREATE FUNCTION check_post_comment_author() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
      SELECT NEW.id
      FROM post
      WHERE NEW.post_id = post.id AND NEW.user_id = post.user_id)
   THEN
      RAISE EXCEPTION 'The author cannot comment on their own post.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_comment_author
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_post_comment_author();
```   


| TRIGGER REFERENCE | TRIGGER05 |
| ----- | ----- |
| TRIGGER DESCRIPTION | A comment timestamp has to be more recent than its post timestamp. |
##### SQL Code
```sql
CREATE FUNCTION check_comment_date() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
      SELECT *
      FROM post
      WHERE NEW.post_id = id 
      AND NEW.comment_date::timestamp < created_at::timestamp)
   THEN
      RAISE EXCEPTION 'The comment has to be made more recently than the post.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_comment_date
   AFTER INSERT ON comment
   FOR EACH ROW
   EXECUTE PROCEDURE check_comment_date();
```   


| TRIGGER REFERENCE | TRIGGER06 |
| ----- | ----- |
| TRIGGER DESCRIPTION | A thread comment's timestamp has to be more recent than the main comment's timestamp. |
##### SQL Code
```sql
CREATE FUNCTION check_thread_comment_date() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
      SELECT *
      FROM comment
      WHERE NEW.comment_id = id AND NEW.comment_date::timestamp < comment_date::timestamp)
   THEN
      RAISE EXCEPTION 'The threaded comment has to be made more recently than the main comment.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_thread_comment_date
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_thread_comment_date();
```

| TRIGGER REFERENCE | TRIGGER07 |
| ----- | ----- |
| TRIGGER DESCRIPTION | There can only be 2 levels of comments (comments and thread comments), a thread comment to a thread comment is not allowed. |
##### SQL Code
```sql
CREATE FUNCTION check_thread_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
      SELECT *
      FROM comment c1
      WHERE NEW.comment_id = c1.id AND c1.comment_id IS NOT NULL) 
   THEN
      RAISE EXCEPTION 'Comments can only have 2 levels.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_thread_comment
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_thread_comment();
```   


| TRIGGER REFERENCE | TRIGGER08 |
| ----- | ----- |
| TRIGGER DESCRIPTION | An authenticated_user cannot report their own post. |
##### SQL Code
```sql
CREATE FUNCTION check_post_report_author() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF NEW.post_reported IS NOT NULL AND EXISTS (
      SELECT *
      FROM post
      WHERE NEW.post_reported = post.id AND NEW.user_reporting = post.user_id) 
   THEN
      RAISE EXCEPTION 'An authenticated user cannot report their own post.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_report_author
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_post_report_author();
```   


| TRIGGER REFERENCE | TRIGGER09 |
| ----- | ----- |
| TRIGGER DESCRIPTION | An authenticated_user cannot report their own comment. |
##### SQL Code
```sql
CREATE FUNCTION check_comment_report_author() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF NEW.comment_reported IS NOT NULL AND EXISTS (
      SELECT *
      FROM comment
      WHERE NEW.comment_reported = comment.id AND NEW.user_reporting = comment.user_id) 
   THEN
      RAISE EXCEPTION 'An authenticated user cannot report their own comment.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_comment_report_author
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_comment_report_author();
```   


| TRIGGER REFERENCE | TRIGGER10 |
| ----- | ----- |
| TRIGGER DESCRIPTION | A moderator/system manager cannot be assigned to their own post. |
##### SQL Code
```sql
CREATE FUNCTION check_post_report_assignment() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF NEW.post_reported IS NOT NULL AND EXISTS (
      SELECT * 
      FROM post
      WHERE NEW.post_reported = post.id AND NEW.user_assigned = post.user_id) 
   THEN
      RAISE EXCEPTION 'A moderator/system manager cannot be assigned to their own post.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_report_assignment
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_post_report_assignment();
```   


| TRIGGER REFERENCE | TRIGGER11 |
| ----- | ----- |
| TRIGGER DESCRIPTION | A moderator/system manager cannot be assigned to their own comment. |
##### SQL Code
```sql
CREATE FUNCTION check_comment_report_assignment() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF NEW.comment_reported IS NOT NULL AND EXISTS (
      SELECT *
      FROM comment
      WHERE NEW.comment_reported = comment.id
      AND NEW.user_assigned = comment.user_id) 
   THEN
      RAISE EXCEPTION 'A moderator/system manager cannot be assigned to their own comment.';
   END IF;
	
   RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_comment_report_assignment
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_comment_report_assignment();
```   


| TRIGGER REFERENCE | TRIGGER12 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a follow notification every time an authenticated_user follows another authenticated_user. |
##### SQL Code
```sql
CREATE FUNCTION generate_follow_notification() RETURNS TRIGGER AS
$BODY$
BEGIN
   INSERT INTO notification (notificated_user, type, follower_id) 
   VALUES (NEW.followed_user, 'follow', NEW.following_user);

   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_follow_notification
   AFTER INSERT ON follow_user
   FOR EACH ROW
   EXECUTE PROCEDURE generate_follow_notification();
```     


| TRIGGER REFERENCE | TRIGGER13 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a vote notification every time an authenticated_user votes on another authenticated_user's post. |
##### SQL Code
```sql
CREATE FUNCTION generate_vote_post_notification() RETURNS TRIGGER AS
$BODY$
declare
   notification_receiver_id integer;
BEGIN
   IF NEW.like = true THEN
      SELECT user_id INTO notification_receiver_id
      FROM post
      WHERE NEW.post_id = post.id;

      INSERT INTO notification (notificated_user, type, voted_post, voted_user) 
      VALUES (notification_receiver_id, 'vote', NEW.post_id, NEW.user_id);
   END IF;
	
   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_vote_post_notification
   AFTER INSERT ON vote_post
   FOR EACH ROW
   EXECUTE PROCEDURE generate_vote_post_notification();
```   


| TRIGGER REFERENCE | TRIGGER14 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a vote notification every time an authenticated_user votes on another authenticated_user's comment. |
##### SQL Code
```sql
CREATE FUNCTION generate_vote_comment_notification() RETURNS TRIGGER AS
$BODY$
declare
   notification_receiver_id integer;
BEGIN
   IF NEW.like = true THEN
      SELECT user_id INTO notification_receiver_id
      FROM comment
      WHERE NEW.comment_id = comment.id;

      INSERT INTO notification (notificated_user, type, voted_comment, voted_user)
      VALUES (notification_receiver_id, 'vote', NEW.comment_id, NEW.user_id);
   END IF;
	
   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_vote_comment_notification
   AFTER INSERT ON vote_comment
   FOR EACH ROW
   EXECUTE PROCEDURE generate_vote_comment_notification();
```    


| TRIGGER REFERENCE | TRIGGER15 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a report notification every time an authenticated_user reports another authenticated_user's post or comment. |
##### SQL Code
```sql
CREATE FUNCTION generate_report_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
BEGIN
   IF New.post_reported IS NOT NULL THEN
      SELECT post.user_id INTO notification_user_id
      FROM post
      WHERE new.post_reported = post.id;

      INSERT INTO notification (notificated_user, type, report_id)
      VALUES (notification_user_id, 'report', NEW.id);
   END IF;

   IF New.comment_reported IS NOT NULL THEN
      SELECT comment.user_id INTO notification_user_id
      FROM comment 
      WHERE new.comment_reported = comment.id;

      INSERT INTO notification (notificated_user, type, report_id)
      VALUES (notification_user_id, 'report', NEW.id);
   END IF;

   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_report_notification
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE generate_report_notification();
```   


| TRIGGER REFERENCE | TRIGGER16 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a comment notification every time an authenticated_user comments on another authenticated_user's post. |
##### SQL Code
```sql
CREATE FUNCTION generate_comment_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
BEGIN
   IF New.comment_id IS NULL THEN
      SELECT post.user_id INTO notification_user_id
      FROM "comment" INNER JOIN post 
      ON "comment".post_id = post.id
      WHERE post.id = NEW.post_id;
      
      INSERT INTO notification (notificated_user, type, comment_id) 
      VALUES (notification_user_id, 'comment', NEW.id);
   END IF;

   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_comment_notification
   AFTER INSERT ON "comment"
   FOR EACH ROW
   EXECUTE PROCEDURE generate_comment_notification();
```   


| TRIGGER REFERENCE | TRIGGER17 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a comment notification every time an authenticated_user leaves a comment in thread. |
##### SQL Code
```sql
CREATE FUNCTION generate_thread_comment_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
BEGIN
   IF New.comment_id IS NOT NULL THEN
      SELECT comment.user_id INTO notification_user_id
      FROM comment 
      WHERE NEW.comment_id = comment.id;
      
      INSERT INTO notification (notificated_user, type, comment_id) 
      VALUES (notification_user_id, 'comment', NEW.id);
   END IF;

   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_thread_comment_notification
   AFTER INSERT ON "comment"
   FOR EACH ROW
   EXECUTE PROCEDURE generate_thread_comment_notification();
```


| TRIGGER REFERENCE | TRIGGER18 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Generates a publish notification every time an author an authenticated_user follows makes a new post. |
##### SQL Code
```sql
CREATE FUNCTION generate_publish_notification() RETURNS TRIGGER AS
$BODY$
declare     
   to_notify record;
BEGIN
   for to_notify IN
      SELECT following_user AS user_to_notify
      FROM follow_user
      WHERE new.user_id = follow_user.followed_user
   loop
      INSERT INTO notification (notificated_user, type, post_id)
      VALUES (to_notify.user_to_notify, 'publish', NEW.id);
   end loop;

   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_publish_notification
   AFTER INSERT ON post
   FOR EACH ROW
   EXECUTE PROCEDURE generate_publish_notification();
```   


| TRIGGER REFERENCE | TRIGGER19 |
| ----- | ----- |
| TRIGGER DESCRIPTION | Checks if, upon being removed from a post, a tag is still being used in other posts. If not, it deleted the tag. |
##### SQL Code
```sql
CREATE FUNCTION delete_unused_tag() RETURNS TRIGGER AS 
$BODY$ 
DECLARE
    post_tag_count integer;
BEGIN 
    SELECT COUNT(*) INTO post_tag_count
    FROM tag INNER JOIN post_tag ON tag.id = post_tag.tag_id
    WHERE OLD.tag_id = tag.id;
    
    IF (post_tag_count = 0) THEN
        DELETE FROM tag
        WHERE tag.id = OLD.tag_id;
    END IF;
    
    RETURN NULL; 
END 
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER delete_unused_tag
    AFTER DELETE ON post_tag 
    FOR EACH ROW 
    EXECUTE PROCEDURE delete_unused_tag();
```



### 4. Transactions
 
 Transactions needed to assure the integrity of the data.  

| T01   | Create Post                   |
| --------------- | ----------------------------------- |
| Justification   | When creating a post, all related tables must also be inserted correctly. Read committed(default isolation level) is enough to guarantee these constraints.  |
| Isolation level | Read Committed |

##### SQL Code
```sql
BEGIN;
  INSERT INTO 
    post(title, thumbnail, content, is_spoiler, created_at, n_views, type, category, user_id)
    VALUES($title, $thumbnail, $content, $is_spoiler, $created_at, $n_views, $type, $category,  
 $user_id);
  INSERT INTO post_tag(post_id, tag_id) VALUES(currval('post_id_seq'), $tag_id);
  INSERT INTO photo(photo, post_id) VALUES($photo, currval('post_id_seq'));
COMMIT;
```  


| T02   | Update Post                   |
| --------------- | ----------------------------------- |
| Justification   | When updating a post, all related tables must also be updated correctly. Read committed(default isolation level) is enough to guarantee these constraints.  |
| Isolation level | Read Committed |

##### SQL Code
```sql
BEGIN;
  UPDATE post 
  SET title=$title,thumbnail=$thum, content=$content, is_spoiler=$spoiler, 
  type=$type, category=$category 
  WHERE id = $id;
--Tags
--(
DELETE FROM post_tag WHERE id = $pt_id;
--OR
INSERT INTO post_tag(post_id, tag_id) VALUES($id, $tag_id);
--)* -> Zero or more
--Photos
--(
DELETE FROM photo WHERE id = $photo_id;
--OR
INSERT INTO photo(photo, post_id) VALUES($photo, $id);
--)* -> Zero or more
COMMIT;
```
### Annex A. SQL Code
 
#### A.1. Database schema

See the datatase creation script [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2123/-/blob/master/database/create.sql).

```sql
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS authenticated_user CASCADE;
DROP TABLE IF EXISTS tag CASCADE;
DROP TABLE IF EXISTS post_tag CASCADE;
DROP TABLE IF EXISTS photo CASCADE;
DROP TABLE IF EXISTS "comment" CASCADE;
DROP TABLE IF EXISTS saves CASCADE;
DROP TABLE IF EXISTS support CASCADE;
DROP TABLE IF EXISTS faq CASCADE;
DROP TABLE IF EXISTS follow_tag CASCADE;
DROP TABLE IF EXISTS vote_post CASCADE;
DROP TABLE IF EXISTS vote_comment CASCADE;
DROP TABLE IF EXISTS block_user CASCADE;
DROP TABLE IF EXISTS follow_user CASCADE;
DROP TABLE IF EXISTS report CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS publish_notification CASCADE;
DROP TABLE IF EXISTS follow_notification CASCADE;
DROP TABLE IF EXISTS vote_notification CASCADE;
DROP TABLE IF EXISTS comment_notification CASCADE;
DROP TABLE IF EXISTS report_notification CASCADE;

DROP TYPE IF EXISTS category_types;
DROP TYPE IF EXISTS post_types;
DROP TYPE IF EXISTS report_motives;
DROP TYPE IF EXISTS user_types;
DROP TYPE IF EXISTS frequency_types;
DROP TYPE IF EXISTS notification_types;

CREATE TYPE category_types AS ENUM ('music', 'tv show', 'cinema', 'theatre', 'literature');
CREATE TYPE post_types AS ENUM ('news', 'article','review');
CREATE TYPE report_motives AS ENUM ('Fake news', 'Innapropriate content', 'Abusive content', 'Hate speech', 'Other');
CREATE TYPE user_types AS ENUM ('System Manager', 'Moderator', 'Regular');
CREATE TYPE frequency_types AS ENUM ('Rarely', 'Often', 'Very Often');
CREATE TYPE notification_types AS ENUM ('publish', 'follow', 'vote', 'comment', 'report');

CREATE TABLE tag(
    id SERIAL PRIMARY KEY,
    name text UNIQUE NOT NULL
);

CREATE TABLE authenticated_user (
    id SERIAL PRIMARY KEY,
    username text UNIQUE NOT NULL,
    name text NOT NULL,
    email text UNIQUE NOT NULL ,
    password text NOT NULL,
    birthdate DATE NOT NULL,
    bio TEXT NOT NULL DEFAULT 'Welcome to my profile',
    instagram text,
    twitter text,
    facebook text,
    linkedin text,
    show_people_i_follow boolean DEFAULT FALSE NOT NULL,
    show_tags_i_follow boolean DEFAULT FALSE NOT NULL,
    authenticated_user_type user_types NOT NULL DEFAULT 'Regular',
    profile_photo BYTEA,
    CONSTRAINT min_age CHECK (birthdate <= (CURRENT_DATE - interval '13' year ))
);

CREATE TABLE post(
    id SERIAL PRIMARY KEY,
    title text NOT NULL,
    thumbnail BYTEA NOT NULL,
    content text NOT NULL,
    is_spoiler boolean DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT NOW() NOT NULL,
    n_views integer NOT NULL DEFAULT 0,
    type post_types NOT NULL,
    category category_types NOT NULL,
    user_id integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE
);

CREATE TABLE photo(
    id SERIAL PRIMARY KEY,
    photo BYTEA NOT NULL,
    post_id integer NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE post_tag(
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    tag_id integer REFERENCES tag(id) ON DELETE CASCADE,
    CONSTRAINT pk_post_tag PRIMARY KEY (post_id, tag_id)
);

CREATE TABLE "comment"(
    id SERIAL PRIMARY KEY,
    content text NOT NULL,
    user_id integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    comment_date TIMESTAMP DEFAULT NOW() NOT NULL,
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE,
    CHECK ((post_id is not null and comment_id is null) or (comment_id is not null and post_id is null))
);


CREATE TABLE saves(
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    CONSTRAINT pk_save_post PRIMARY KEY (user_id, post_id)
);

CREATE TABLE support(
    id SERIAL PRIMARY KEY,
    problem text NOT NULL,
    browser text NOT NULL,
    frequency frequency_types NOT NULL,
    impact integer NOT NULL CHECK (impact > 0 AND impact < 6),
    email text UNIQUE NOT NULL
);

CREATE TABLE faq(
    id SERIAL PRIMARY KEY,
    question text NOT NULL,
    answer text NOT NULL
);

CREATE TABLE follow_tag (
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    tag_id integer REFERENCES tag(id) ON DELETE CASCADE,
    CONSTRAINT pk_user_tag PRIMARY KEY (user_id, tag_id)
);

CREATE TABLE vote_post (
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    post_id integer REFERENCES post(id) ON DELETE CASCADE,
    "like" boolean NOT NULL,
    CONSTRAINT pk_user_post PRIMARY KEY (user_id, post_id)
);

CREATE TABLE vote_comment (
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE,
    "like" boolean NOT NULL,
    CONSTRAINT pk_vote_comment PRIMARY KEY (user_id, comment_id)
);

CREATE TABLE block_user(
    blocking_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    blocked_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_blocking_blocked PRIMARY KEY (blocking_user, blocked_user),
    CHECK (blocking_user  IS DISTINCT FROM blocked_user)
);

CREATE TABLE follow_user(
    following_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    followed_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_following_followed PRIMARY KEY (following_user, followed_user), 
    CHECK (following_user IS DISTINCT FROM followed_user)
);

CREATE TABLE report(
    id SERIAL PRIMARY KEY,
    reported_date DATE NOT NULL DEFAULT NOW(),
    accepted BOOLEAN,
    closed_date DATE,
    motive report_motives NOT NULL,
    user_reporting integer REFERENCES authenticated_user(id),
    user_assigned integer REFERENCES authenticated_user(id),
    comment_reported integer REFERENCES "comment"(id) ON DELETE CASCADE,
    post_reported integer  REFERENCES post(id) ON DELETE CASCADE,
    CHECK(user_reporting IS DISTINCT FROM user_assigned), 
    CHECK((comment_reported IS NULL AND post_reported IS NOT NULL) OR (comment_reported IS NOT NULL AND post_reported IS NULL)),
    CHECK(reported_date < closed_date)
);

CREATE TABLE notification(
    id SERIAL PRIMARY KEY,
    created_date TIMESTAMP DEFAULT NOW() NOT NULL,
    notificated_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    read BOOLEAN DEFAULT FALSE NOT NULL,
    type notification_types NOT NULL,
    post_id integer REFERENCES post(id) ON DELETE CASCADE, --> publish notification
    follower_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE, --> follow notification
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE, --> comment notification
    voted_comment integer, --> vote comment notification
    voted_post integer, --> vote post notification
    voted_user integer, --> vote notification
    CONSTRAINT pk_vote_post_not FOREIGN KEY (voted_user, voted_post) REFERENCES vote_post(user_id, post_id) ON DELETE CASCADE, --> vote post notification
    CONSTRAINT pk_vote_comment_not FOREIGN KEY (voted_user, voted_comment) REFERENCES vote_comment(user_id, comment_id) ON DELETE CASCADE, --> vote comment notification
    report_id integer REFERENCES report(id) ON DELETE CASCADE, --> report notification
    CHECK(
        (type = 'publish' AND post_id is not null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> publish notification
        OR
        (type = 'follow' AND post_id is null AND follower_id is not null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> follow notification
        OR
        (type = 'vote' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is not null AND voted_post is null AND voted_user is not null AND report_id is null) --> vote comment notification
        OR
        (type = 'vote' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is not null AND voted_user is not null AND report_id is null) --> vote post notification
        OR
        (type = 'comment' AND post_id is null AND follower_id is null AND comment_id is not null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is null) --> comment notification
        OR
        (type = 'report' AND post_id is null AND follower_id is null AND comment_id is null AND voted_comment is null AND voted_post is null AND voted_user is null AND report_id is not null) --> report notification
    )

);


---------------> INDEXES
CREATE INDEX author_post ON post USING HASH(user_id);
CREATE INDEX post_date ON post USING BTREE(created_at);
CREATE INDEX user_tags ON follow_tag USING HASH(user_id);
CREATE INDEX post_comments ON comment USING HASH(post_id);
CREATE INDEX search_post ON post USING GIN(
    (setweight(to_tsvector('english',title),'A') ||  setweight(to_tsvector('english',content),'B')));


---------------> TRIGGERS
DROP FUNCTION IF EXISTS block_user() CASCADE;
DROP FUNCTION IF EXISTS check_comment_date() CASCADE;
DROP FUNCTION IF EXISTS check_comment_report_assignment() CASCADE;
DROP FUNCTION IF EXISTS check_comment_report_author() CASCADE;
DROP FUNCTION IF EXISTS check_post_comment_author() CASCADE;
DROP FUNCTION IF EXISTS check_post_report_assignment() CASCADE;
DROP FUNCTION IF EXISTS check_post_report_author() CASCADE;
DROP FUNCTION IF EXISTS check_thread_comment() CASCADE;
DROP FUNCTION IF EXISTS check_thread_comment_date() CASCADE;
DROP FUNCTION IF EXISTS check_vote_comment() CASCADE;
DROP FUNCTION IF EXISTS check_vote_post() CASCADE;
DROP FUNCTION IF EXISTS generate_comment_notification() CASCADE;
DROP FUNCTION IF EXISTS generate_follow_notification() CASCADE;
DROP FUNCTION IF EXISTS generate_publish_notification() CASCADE;
DROP FUNCTION IF EXISTS generate_report_notification() CASCADE;
DROP FUNCTION IF EXISTS generate_thread_comment_notification() CASCADE;
DROP FUNCTION IF EXISTS generate_vote_comment_notification() CASCADE;
DROP FUNCTION IF EXISTS generate_vote_post_notification() CASCADE;
DROP FUNCTION IF EXISTS delete_unused_tag() CASCADE; 

DROP TRIGGER IF EXISTS block_user ON block_user;
DROP TRIGGER IF EXISTS check_vote_post ON vote_post;
DROP TRIGGER IF EXISTS check_vote_comment ON vote_comment;
DROP TRIGGER IF EXISTS check_post_comment_author ON comment;
DROP TRIGGER IF EXISTS check_comment_date ON comment;
DROP TRIGGER IF EXISTS check_thread_comment_date ON comment;
DROP TRIGGER IF EXISTS check_thread_comment ON comment;
DROP TRIGGER IF EXISTS check_post_report_author ON report;
DROP TRIGGER IF EXISTS check_comment_report_author ON report;
DROP TRIGGER IF EXISTS check_post_report_assignment ON report;
DROP TRIGGER IF EXISTS check_comment_report_assignment ON report;
DROP TRIGGER IF EXISTS generate_follow_notification ON follow_user;
DROP TRIGGER IF EXISTS generate_vote_post_notification ON vote_post;
DROP TRIGGER IF EXISTS generate_vote_comment_notification ON vote_comment;
DROP TRIGGER IF EXISTS generate_report_notification ON report;
DROP TRIGGER IF EXISTS generate_comment_notification ON comment;
DROP TRIGGER IF EXISTS generate_thread_comment_notification ON comment;
DROP TRIGGER IF EXISTS generate_publish_notification ON post;
DROP TRIGGER IF EXISTS delete_unused_tag ON post_tag;

-- BLOCK USER
CREATE FUNCTION block_user() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
	DELETE
	FROM follow_user
	WHERE NEW.blocked_user = following_user AND NEW.blocking_user = followed_user
    OR NEW.blocking_user = following_user AND NEW.blocked_user = followed_user;

	RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER block_user 
	AFTER INSERT ON block_user 
	FOR EACH ROW 
	EXECUTE PROCEDURE block_user();



-- CHECK VOTE POST AUTHOR
CREATE FUNCTION check_vote_post() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
		    SELECT *
			FROM post
			WHERE NEW.post_id = id AND NEW.user_id = user_id
        )
		THEN
			RAISE EXCEPTION 'The author of a post cant like/dislike their own post.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_vote_post
    AFTER INSERT ON vote_post
    FOR EACH ROW
    EXECUTE PROCEDURE check_vote_post();



-- CHECK VOTE COMMENT AUTHOR
CREATE FUNCTION check_vote_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
            SELECT *
            FROM comment 
            WHERE NEW.comment_id = comment.id AND NEW.user_id = comment.user_id
        )
		THEN
			RAISE EXCEPTION 'The author of a comment cant like/dislike their own comment.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_vote_comment
    AFTER INSERT ON vote_comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_vote_comment();



-- CHECK COMMENT AUTHOR
CREATE FUNCTION check_post_comment_author() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
            SELECT NEW.id
            FROM post
            WHERE NEW.post_id = post.id AND NEW.user_id = post.user_id
        )
		THEN
			RAISE EXCEPTION 'The author cannot comment on their own post.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_comment_author
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_post_comment_author();



-- CHECK COMMENT DATE
CREATE FUNCTION check_comment_date() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
            SELECT *
            FROM post
            WHERE NEW.post_id = id 
            AND NEW.comment_date::timestamp < created_at::timestamp
        )
	    THEN
		   RAISE EXCEPTION 'The comment has to be made more recently than the post.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_comment_date
   AFTER INSERT ON comment
   FOR EACH ROW
   EXECUTE PROCEDURE check_comment_date();



-- CHECK THREAD COMMENT DATE
CREATE FUNCTION check_thread_comment_date() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
		SELECT *
			FROM comment
			WHERE NEW.comment_id = id AND NEW.comment_date::timestamp < comment_date::timestamp
        )
		THEN
			RAISE EXCEPTION 'The thread comment % has to be made more recently than the main comment % .', NEW.id, NEW.comment_id;
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_thread_comment_date
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_thread_comment_date();



-- CHECK THERE ARE ONLY 2 LEVELS OF COMMENTS
CREATE FUNCTION check_thread_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
            SELECT *
            FROM comment c1
            WHERE NEW.comment_id = c1.id AND c1.comment_id IS NOT NULL
        ) 
		THEN
			RAISE EXCEPTION 'Comments can only have 2 levels.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_thread_comment
    AFTER INSERT ON comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_thread_comment();



-- CHECK POST REPORT AUTHOR
CREATE FUNCTION check_post_report_author() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.post_reported IS NOT NULL AND EXISTS (
        SELECT *
        FROM post
        WHERE NEW.post_reported = post.id AND NEW.user_reporting = post.user_id
        ) 
		THEN
			RAISE EXCEPTION 'An authenticated user cannot report their own post.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_report_author
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_post_report_author();



-- CHECK COMMENT REPORT AUTHOR
CREATE FUNCTION check_comment_report_author() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.comment_reported IS NOT NULL AND EXISTS (
            SELECT *
            FROM comment
            WHERE NEW.comment_reported = comment.id AND NEW.user_reporting = comment.user_id
        ) 
        THEN
            RAISE EXCEPTION 'An authenticated user cannot report their own comment.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_comment_report_author
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_comment_report_author();



-- CHECK POST REPORT ASSIGNMENT
CREATE FUNCTION check_post_report_assignment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.post_reported IS NOT NULL AND EXISTS (
            SELECT * 
            FROM post
            WHERE NEW.post_reported = post.id AND NEW.user_assigned = post.user_id
        ) 
        THEN
            RAISE EXCEPTION 'A moderator/system manager cannot be assigned to their own post.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_report_assignment
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_post_report_assignment();



-- CHECK COMMENT REPORT ASSIGNMENT
CREATE FUNCTION check_comment_report_assignment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.comment_reported IS NOT NULL AND EXISTS (
            SELECT *
            FROM comment
            WHERE NEW.comment_reported = comment.id
            AND NEW.user_assigned = comment.user_id
        ) 
        THEN
            RAISE EXCEPTION 'A moderator/system manager cannot be assigned to their own comment.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_comment_report_assignment
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE check_comment_report_assignment();



-- GENERATES FOLLOW NOTIFICATION
CREATE FUNCTION generate_follow_notification() RETURNS TRIGGER AS
$BODY$
BEGIN
   INSERT INTO notification (notificated_user, type, follower_id) 
   VALUES (NEW.followed_user, 'follow', NEW.following_user);

   RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_follow_notification
   AFTER INSERT ON follow_user
   FOR EACH ROW
   EXECUTE PROCEDURE generate_follow_notification();



-- GENERATE VOTE POST NOTIFICATION
CREATE FUNCTION generate_vote_post_notification() RETURNS TRIGGER AS
$BODY$
declare
   notification_receiver_id integer;
BEGIN
    IF NEW.like = true THEN
        SELECT user_id INTO notification_receiver_id
        FROM post
        WHERE NEW.post_id = post.id;

        INSERT INTO notification (notificated_user, type, voted_post, voted_user) 
        VALUES (notification_receiver_id, 'vote', NEW.post_id, NEW.user_id);
    END IF;
	
	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_vote_post_notification
   AFTER INSERT ON vote_post
   FOR EACH ROW
   EXECUTE PROCEDURE generate_vote_post_notification();



-- GENERATES VOTE COMMENT NOTIFICATION
CREATE FUNCTION generate_vote_comment_notification() RETURNS TRIGGER AS
$BODY$
declare
   notification_receiver_id integer;
BEGIN
    IF NEW.like = true THEN
        SELECT user_id INTO notification_receiver_id
        FROM comment
        WHERE NEW.comment_id = comment.id;

        INSERT INTO notification (notificated_user, type, voted_comment, voted_user)
        VALUES (notification_receiver_id, 'vote', NEW.comment_id, NEW.user_id);
    END IF;
	
	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_vote_comment_notification
   AFTER INSERT ON vote_comment
   FOR EACH ROW
   EXECUTE PROCEDURE generate_vote_comment_notification();



-- GENERATES REPORT NOTIFICATION
CREATE FUNCTION generate_report_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
BEGIN
    IF New.post_reported IS NOT NULL THEN
        SELECT post.user_id INTO notification_user_id
        FROM post
        WHERE new.post_reported = post.id;

        INSERT INTO notification (notificated_user, type, report_id)
        VALUES (notification_user_id, 'report', NEW.id);
    END IF;

    IF New.comment_reported IS NOT NULL THEN
        SELECT comment.user_id INTO notification_user_id
        FROM comment 
        WHERE new.comment_reported = comment.id;

        INSERT INTO notification (notificated_user, type, report_id)
        VALUES (notification_user_id, 'report', NEW.id);
    END IF;

	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_report_notification
   AFTER INSERT ON report
   FOR EACH ROW
   EXECUTE PROCEDURE generate_report_notification();



-- GENERATES COMMENT COMMENT NOTIFICATION
CREATE FUNCTION generate_comment_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
BEGIN
    IF New.comment_id IS NULL THEN
        SELECT post.user_id INTO notification_user_id
        FROM "comment" INNER JOIN post 
        ON "comment".post_id = post.id
        WHERE post.id = NEW.post_id;
        
        INSERT INTO notification (notificated_user, type, comment_id) 
        VALUES (notification_user_id, 'comment', NEW.id);
    END IF;

	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_comment_notification
   AFTER INSERT ON "comment"
   FOR EACH ROW
   EXECUTE PROCEDURE generate_comment_notification();



-- GENERATES THREAD COMMENT NOTIFICATION
CREATE FUNCTION generate_thread_comment_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
BEGIN
    IF New.comment_id IS NOT NULL THEN
        SELECT comment.user_id INTO notification_user_id
        FROM comment 
        WHERE NEW.comment_id = comment.id;
        
        INSERT INTO notification (notificated_user, type, comment_id) 
        VALUES (notification_user_id, 'comment', NEW.id);
    END IF;

	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_thread_comment_notification
   AFTER INSERT ON "comment"
   FOR EACH ROW
   EXECUTE PROCEDURE generate_thread_comment_notification();



-- GENERATES PUBLISH NOTIFICATION
CREATE FUNCTION generate_publish_notification() RETURNS TRIGGER AS
$BODY$
declare     
   to_notify record;
BEGIN
    for to_notify IN
        SELECT following_user AS user_to_notify
        FROM follow_user
        WHERE new.user_id = follow_user.followed_user
        loop
            INSERT INTO notification (notificated_user, type, post_id)
        VALUES (to_notify.user_to_notify, 'publish', NEW.id);
	end loop;

	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_publish_notification
   AFTER INSERT ON post
   FOR EACH ROW
   EXECUTE PROCEDURE generate_publish_notification();
  


-- CHECKS IF TAG IS USED, IF NOT DELETES IT
CREATE FUNCTION delete_unused_tag() RETURNS TRIGGER AS 
$BODY$ 
DECLARE
    post_tag_count integer;
BEGIN 
    SELECT COUNT(*) INTO post_tag_count
    FROM tag INNER JOIN post_tag ON tag.id = post_tag.tag_id
    WHERE OLD.tag_id = tag.id;
    
    IF (post_tag_count = 0) THEN
        DELETE FROM tag
        WHERE tag.id = OLD.tag_id;
    END IF;
    
    RETURN NULL; 
END 
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER delete_unused_tag
    AFTER DELETE ON post_tag 
    FOR EACH ROW 
    EXECUTE PROCEDURE delete_unused_tag();

```

#### A.2. Database population

See the database population script [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2123/-/blob/master/database/populate.sql).

[populate.sql](uploads/782fd4c9870f73b45109d1d1194deeb3/populate.sql)


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP2123, 19/04/2021
 
* Allan Sousa, [up201800149@fe.up.pt](mailto:up201800149@fe.up.pt) (Editor)
* Catarina Fernandes, [up201806610@fe.up.pt](mailto:up201806610@fe.up.pt)
* Mariana Truta, [up201806543@fe.up.pt](mailto:up201806543@fe.up.pt)
* Rita Peixoto, [up201806257@fe.up.pt](mailto:up201806257@fe.up.pt)