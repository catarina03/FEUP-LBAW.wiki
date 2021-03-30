# EBD: Database Specification Component

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

## A4: Conceptual Data Model

The goal of this artifact is to identify and describe the entities of our domain and the relationships between them in a UML Class Diagram.

### 1. Class diagram

![UML_A4](uploads/4130c50207e99ab2c36a4c158fcfd02f/UML_A4.png)

Figure 1: UML Class Diagram for the representation of the entities and their attributes and the relationships between them

### 2. Additional Business Rules
 
* A user can not save their own post.
* A user cannot vote on their own post. True means like and false dislike.
* A user cannot comment its own post, they can only answer in thread.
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

This artifact specifies the Relational Schema derived from the UML Class Diagram and validates the schema, checking that every relation is, as long as possible, in BCNF (Boyce-Codd Normal Form).

### 1. Relational Schema

Relation schemas are specified in the compact notation in the following table:

| Relation Identifier | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | post(<ins>id</ins>, title NN, thumbnail NN, content NN, is_spoiler NN DF false, created_at NN DF NOW(), n_views NN DF 0, type NN CK type in PostTypes , category NN CK category in CategoryTypes, user_id->authenticated_user NN)           |
| R02                | authenticated_user(<ins>id</ins>, username UK NN, name NN, email UK NN, password NN, birthdate NN CK (NOW() - birthdate)>13, bio NN DF "Welcome to my profile!", instagram, twitter, facebook, linkedin, show_people_i_follow NN DF false,  show_tags_i_follow NN DF false, user_type NN CK user_type in UserType, profile_photo)            |
| R03                | tag(<ins>id</ins>, name UK NN) |
| R04                | post_tag(<ins>post_id</ins>->post, <ins>tag_id </ins>->tag) |
| R05                | photo(<ins>id</ins>, path NN, post_id -> post NN) |
| R06                | comment(<ins>id</ins>, content NN, comment_date NN DF NOW(), comment_id-> comment, post_id -> post NN) |
| R07                | user_comment(<ins>comment_id</ins>->comment, <ins>user_id</ins>->authenticated_user)| 
| R08                | saves(<ins>user_id</ins>->authenticated_user, <ins>post_id</ins>->post) |
| R09                | support(<ins>id</ins>, problem NN, browser NN, frequency NN CK frequency in  Frequency, impact NN CK impact >= 1 AND impact <= 5, email UK NN) | 
| R10                | faq(<ins>id</ins>, question NN, answer NN) |
| R11                | follow_tag(<ins>user_id</ins>->authenticated_user, <ins>tag_id</ins>->tag) |
| R12                | vote_post(<ins>user_id</ins>->authenticated_user, <ins>post_id</ins>->post, like NN) | 
| R13                | vote_comment(<ins>user_id</ins>->authenticated_user, <ins>comment_id</ins>->comment, like NN) |
| R14                | block_user(<ins>blocking_user</ins>->authenticated_user, <ins>blocked_user</ins>->authenticated_user) |
| R15                | follow_user(<ins>following_user</ins>->authenticated_user, <ins>followed_user</ins>->authenticated_user) |
| R16 | report(<ins>id</ins>, reported_date NN DF NOW(), closed NN DF false, closed_date, motive NN CK motive in ReportMotive, user_reporting-> authenticated->user, user_assigned->authenticated_user DF NULL CK user_reporting != user_assigned, post_reported->post, comment_reported->comment CK (post_reported is NULL OR comment_reported is NULL) AND NOT(post_reported is NULL AND comment_reported is NULL)) | 
| R17                | notification(<ins>id</ins>, created_date NN, user_id->authenticated_user NN)  |
| R18                | publish_notification(<ins>id</ins>, notification_id->notification NN, post_id->post NN) |
| R19                | follow_notification(<ins>id</ins>, notification_id->notification NN, follower_id->authenticated_user NN) |
| R20                | vote_notification(<ins>id</ins>, notification_id->notification NN, post_vote_id->vote _post, comment_vote_id->vote_comment CK (post_vote_id is NULL OR comment_vote_id is NULL) AND NOT(post_vote_id is NULL AND comment_vote_id is NULL))  |
| R21                | comment_notification(<ins>id</ins>, notification_id->notification NN, comment_id->comment NN) |
| R22                | report_notification(<ins>id</ins>, notification_id->notification NN, reported_id->report NN) |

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
| User Type | Enum('Regular', 'Moderator', 'System Manager') | 
| Frequency | Enum('Rarely', 'Often', 'Very Often') |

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
| FD0601          | id → {content, comment_date, post_id, comment_id} |
| **NORMAL FORM** | BCNF               |

| **TABLE R07**   | user_comment               |
| --------------  | ---                |
| **Keys**        | {comment_id, user_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |

| **TABLE R08**   | saves             |
| --------------  | ---                |
| **Keys**        | {user_id, post_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R09**   | support                |
| --------------  | ---                |
| **Keys**        | { id, email }  |
| **Functional Dependencies:** |       |
| FD0901          | id → {problem, browser, frequency, impact, email} |
| FD0902 | email → {id, problem, browser, frequency, impact} |
| **NORMAL FORM** | BCNF               |

| **TABLE R10**   | faq               |
| --------------  | ---                |
| **Keys**        | {id},{question},{answer}    |
| **Functional Dependencies:** |       |
| FD1001          | id → {question, answer}|
| FD1002          | question → {id, answer} |
| FD1003          | answer → {id, question} |
| **NORMAL FORM** | BCNF               |


| **TABLE R11**   | follow_tag            |
| --------------  | ---                |
| **Keys**        | {user_id,tag_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R12**   | vote_post             |
| --------------  | ---                |
| **Keys**        | {user_id, post_id}  |
| **Functional Dependencies:** |       |
| FD1201          | user_id, post_id → {like} |
| **NORMAL FORM** | BCNF               |


| **TABLE R13**   | vote_comment               |
| --------------  | ---                |
| **Keys**        | {user_id, comment_id} |
| **Functional Dependencies:** |       |
| FD1301          | user_id, comment_id → {like} |
| **NORMAL FORM** | BCNF               |


| **TABLE R14**   | block_user             |
| --------------  | ---                |
| **Keys**        | {blocking_user, blocked_user}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R15**   | follow_user             |
| --------------  | ---                |
| **Keys**        | {following_user , followed_user}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R16**   | report             |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD1601          | id → {reported_date, motive, closed, closed_date, user_reporting, user_assigned, post_reported, comment_reported} |
| **NORMAL FORM** | BCNF               |


| **TABLE R17**   | notification                |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD1701          | id → {created_date, user_id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R18**   | publish_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD1801          | id → {notification_id, post_id} |
| **NORMAL FORM** | BCNF               |



| **TABLE R19**   | follow_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD1901          | id → {notification_id, follower_id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R20**   | vote_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2001          | id → {notification_id, post_vote_id, comment_vote_id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R21**   | comment_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2101          | id → {notification_id, comment_id} |
| **NORMAL FORM** | BCNF               |



| **TABLE R22**   | report_notification         |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2201          | id → {notification_id, reported_id} |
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
DROP TABLE IF EXISTS user_comment CASCADE;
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

CREATE TYPE category_types AS ENUM ('music', 'tv show', 'cinema', 'theatre', 'literature');
CREATE TYPE post_types AS ENUM ('news', 'article','review');
CREATE TYPE report_motives AS ENUM ('Fake news', 'Innapropriate content', 'Abusive content', 'Hate speech', 'Other');
CREATE TYPE user_types AS ENUM ('Regular' , 'Moderator', 'System Manager');
CREATE TYPE frequency_types AS ENUM ('Rarely', 'Often', 'Very Often');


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
    comment_date TIMESTAMP DEFAULT NOW() NOT NULL,
    post_id integer NOT NULL REFERENCES post(id) ON DELETE CASCADE,
    comment_id integer  REFERENCES "comment"(id) ON DELETE CASCADE
);

CREATE TABLE user_comment(  
    comment_id integer REFERENCES "comment"(id) ON DELETE CASCADE,
    user_id integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_user_comment PRIMARY KEY (comment_id, user_id)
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
    closed BOOLEAN NOT NULL DEFAULT false,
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
    user_id integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE
);


CREATE TABLE publish_notification(
    id SERIAL PRIMARY KEY,
    notification_id integer NOT NULL REFERENCES notification(id) ON DELETE CASCADE,
    post_id integer NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE follow_notification(
    id SERIAL PRIMARY KEY,
    notification_id integer NOT NULL REFERENCES notification(id) ON DELETE CASCADE,
    follower_id integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE
);

CREATE TABLE vote_notification(
    id SERIAL PRIMARY KEY,
    notification_id integer NOT NULL REFERENCES notification(id) ON DELETE CASCADE,
    comment_id integer,
    post_id integer,
    user_id integer NOT NULL,
    CONSTRAINT pk_vote_post_not FOREIGN KEY (user_id, post_id) REFERENCES vote_post(user_id, post_id) ON DELETE CASCADE,
    CONSTRAINT pk_vote_comment_not FOREIGN KEY (user_id, comment_id) REFERENCES vote_comment(user_id, comment_id) ON DELETE CASCADE,
    CHECK((comment_id IS NULL AND post_id IS NOT NULL) OR (comment_id IS NOT NULL AND post_id IS NULL))
);

CREATE TABLE comment_notification(
    id SERIAL PRIMARY KEY,
    notification_id integer NOT NULL REFERENCES notification(id) ON DELETE CASCADE,
    comment_id integer NOT NULL REFERENCES "comment"(id) ON DELETE CASCADE
);

CREATE TABLE report_notification(
    id SERIAL PRIMARY KEY,
    notification_id integer NOT NULL REFERENCES notification(id) ON DELETE CASCADE,
    reported integer NOT NULL REFERENCES report(id) ON DELETE CASCADE
);


```

Link to the above script can be found [here](https://git.fe.up.pt/lbaw/lbaw2021/lbaw2123/-/blob/master/database/create.sql).

---


## A6: Indexes, triggers, user functions, transactions and population

This artifact contains the physical schema of the database, specifying the estimated growth of all relations. It also specifies the most frequent queries and updates, the identification and characterisations of the indexes, the triggers and the transactions necessary to ensure the data's integrity, and the scripts needed to create and populate the database.  

### 1. Database Workload
 
A study of the predicted system load, including the estimated growth of all relations, most import queries and updates.
 
#### 1.1. Tuple Estimation
 

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01 | post | thousands | dozens per week |
| R02 | authenticated_user | tens of thousands | dozens per week |
| R03 | tag | hundreds | dozens per week |
| R04 | post_tag | thousands | dozens per week |
| R05 | photo | tens of thousands | dozens per week|
| R06 | comment | thousands | dozens per week |
| R07 | user_comment | thousands | dozens per week |
| R08 | saves | thousands | dozens per week |
| R09 | support | dozens | units |
| R10 | faq | units | no growth |
| R11 | follow_tag | hundreds of thousands | dozens per week |
| R12 | vote_post | tens of thousands | hundreds per week |
| R13 | vote_comment | tens of thousands | dozens per week |
| R14 | block_user | hundreds | units per week |
| R15 | follow_user | thousands | dozens per week |
| R16 | report | units | no growth |
| R17 | notification | thousands | thousands per week|
| R18 | publish_notification | hundreds | dozens per week |
| R19 | follow_notification | hundreds | dozens per week |
| R20 | vote_notification | tens of thousands | hundreds per week |
| R21 | comment_notification | tens of thousands | hundreds per week|
| R22 | report_notification | tens | no growth |

#### 1.2. Frequent Queries
 
> Most important queries (SELECT) and their frequency.  

| **Query**       | SELECT01                               |
| ---             | ---                                    |
| **Description** | One sentence describing the query goal |
| **Frequency**   | magnitude per time                     |
| `SQL code`                                              ||

#### 1.3. Frequent Updates

> Most important updates (INSERT, UPDATE, DELETE) and their frequency.  

| **Query**       | UPDATE01                               |
| ---             | ---                                    |
| **Description** | One sentence describing the query goal |
| **Frequency**   | magnitude per time                     |
| `SQL code`                                              ||

### 2. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve the performance of the identified queries.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Related queries** | SELECT01, ...                          |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||
 
#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Related queries** | SELECT01, ...                          |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||

### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  


|  **Trigger**  | TRIGGER01 |
| ----- | ----- |
|  **Description** | A blocked authenticated_user cannot follow or be followed by the authenticated_user who blocked them. |
| `SQL code` | [TRIGGER01](#trigger01) |

| **Trigger**  | TRIGGER02 |
| ----- | ----- |
| **Description** | An authenticated_user cannot vote on their own post. |
| `SQL code` | [TRIGGER02](#trigger02) |

| **Trigger**  | TRIGGER03 |
| ----- | ----- |
| **Description** | An authenticated_user cannot vote on their own comment. |
| `SQL code` | [TRIGGER03](#trigger03) |

| **Trigger**  | TRIGGER04 |
| ----- | ----- |
| **Description** | An author cannot comment on their own post, only in thread comments. |
| `SQL code` | [TRIGGER04](#trigger04) |

| **Trigger**  | TRIGGER05 |
| ----- | ----- |
| **Description** | A comment timestamp has to be more recent than its post timestamp. |
| `SQL code` | [TRIGGER05](#trigger05) |

| **Trigger**  | TRIGGER06 |
| ----- | ----- |
| **Description** | A thread comment timestamp has to be more recent than the timestamp of the main comment. |
| `SQL code` | [TRIGGER06](#trigger06) |

| **Trigger**  | TRIGGER07 |
| ----- | ----- |
| **Description** | There can only be 2 levels of comments (comments and thread comments), a thread comment to a thread comment is not allowed. |
| `SQL code` | [TRIGGER07](#trigger07) |

| **Trigger**  | TRIGGER08 |
| ----- | ----- |
| **Description** | An authenticated_user cannot report their own post. |
| `SQL code` | [TRIGGER08](#trigger08) |

| **Trigger**  | TRIGGER09 |
| ----- | ----- |
| **Description** | An authenticated_user cannot report their own comment. |
| `SQL code` | [TRIGGER09](#trigger09) |

| **Trigger**  | TRIGGER10 |
| ----- | ----- |
| **Description** | A moderator/system manager cannot be assigned to their own post. |
| `SQL code` | [TRIGGER10](#trigger10) |

| **Trigger**  | TRIGGER11 |
| ----- | ----- |
| **Description** | A moderator/system manager cannot be assigned to their own comment. |
| `SQL code` | [TRIGGER11](#trigger11) |

| **Trigger**  | TRIGGER12 |
| ----- | ----- |
| **Description** | Generates a follow notification every time an authenticated_user follows another authenticated_user. |
| `SQL code` | [TRIGGER12](#trigger12) |

| **Trigger**  | TRIGGER13 |
| ----- | ----- |
| **Description** | Generates a vote notification every time an authenticated_user votes on another authenticated_user's post. |
| `SQL code` | [TRIGGER13](#trigger13) |

| **Trigger**  | TRIGGER14 |
| ----- | ----- |
| **Description** | Generates a vote notification every time an authenticated_user votes on another authenticated_user's comment. |
| `SQL code` | [TRIGGER14](#trigger14) |

| **Trigger**  | TRIGGER15 |
| ----- | ----- |
| **Description** | Generates a report notification every time an authenticated_user reports another authenticated_user's post or comment. |
| `SQL code` | [TRIGGER15](#trigger15) |

| **Trigger**  | TRIGGER16 |
| ----- | ----- |
| **Description** | Generates a comment notification every time an authenticated_user comments on another authenticated_user's post. |
| `SQL code` | [TRIGGER16](#trigger16) |

| **Trigger**  | TRIGGER17 |
| ----- | ----- |
| **Description** | Generates a comment notification every time an authenticated_user leaves a comment in thread. |
| `SQL code` | [TRIGGER17](#trigger17) |


## TRIGGER01
```sql 
CREATE FUNCTION block_user() RETURNS TRIGGER AS 
$BODY$ 
BEGIN 
	IF EXISTS (
		SELECT *
			FROM follow_user 
			WHERE NEW.blocked_user = following_user AND NEW.blocking_user = followed_user
         )  
		THEN
			DELETE
				FROM follow_user
				WHERE NEW.blocked_user = following_user AND NEW.blocking_user = followed_user; 
	END IF;
	
	IF EXISTS (
			SELECT *
			FROM follow_user 
	 		WHERE NEW.blocking_user = following_user AND NEW.blocked_user = followed_user
          )  
		THEN 
			DELETE
				FROM follow_user
				WHERE NEW.blocking_user = following_user AND NEW.blocked_user = followed_user;
	END IF;

	RETURN NEW; 
END 
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER block_user 
	AFTER INSERT ON block_user 
	FOR EACH ROW 
	EXECUTE PROCEDURE block_user();
```


## TRIGGER02
```sql
CREATE FUNCTION check_vote_post() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
		SELECT *
			FROM post
			WHERE NEW.post_id = id AND NEW.user_id = user_id)
		THEN
			RAISE EXCEPTION 'An authenticated_user cannot vote on their own post.';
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

## TRIGGER03
```sql
CREATE FUNCTION check_vote_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
		SELECT *
			FROM comment INNER JOIN user_comment ON comment.id = user_comment.comment_id 
			WHERE NEW.comment_id = comment.id AND NEW.user_id = user_comment.user_id)
		THEN
			RAISE EXCEPTION 'An authenticated_user cannot vote on their own comment.';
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


## TRIGGER04
```sql
CREATE FUNCTION check_post_comment_author() RETURNS TRIGGER AS
$BODY$
BEGIN
   IF EXISTS (
		SELECT comment.id
		FROM comment INNER JOIN post
        ON comment.post_id = post.id
        WHERE NEW.user_id = post.user_id
        )
	THEN
		RAISE EXCEPTION 'The author cannot comment on their own post, only in thread comments.';
	END IF;
	
	RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER check_post_comment_author
    AFTER INSERT ON user_comment
    FOR EACH ROW
    EXECUTE PROCEDURE check_post_comment_author();
```

## TRIGGER05
```sql
CREATE FUNCTION check_comment_date() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
		SELECT *
		FROM post
		WHERE NEW.post_id = id AND NEW.comment_date::timestamp < created_at::timestamp
    )
		THEN
			RAISE EXCEPTION 'A comment timestamp has to be more recent than the its post timestamp.';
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

## TRIGGER06
```sql
CREATE FUNCTION check_thread_comment_date() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
		SELECT *
		FROM comment
		WHERE NEW.comment_id = id AND NEW.comment_date::timestamp < comment_date::timestamp
        )
	THEN
		RAISE EXCEPTION 'A thread comment timestamp has to be more recent than the its comment timestamp.';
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

## TRIGGER07
```sql
CREATE FUNCTION check_thread_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (
		SELECT *
		FROM comment c1 INNER JOIN comment c2
        ON (c1.comment_id = c2.id)
        WHERE NEW.comment_id = c1.id AND c2.comment_id IS NOT NULL
        ) 
	THEN
		RAISE EXCEPTION 'There can only be 2 levels of comments (comments and thread comments), a thread comment to a thread comment is not allowed.';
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


## TRIGGER08
```sql
CREATE FUNCTION check_post_report_author() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.post_reported IS NOT NULL AND EXISTS (
		SELECT *
		FROM report INNER JOIN post
        ON NEW.post_reported = post.id
        WHERE NEW.user_reporting = post.user_id
        ) 
	THEN
		RAISE EXCEPTION 'An authenticated_user cannot report their own post.';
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


## TRIGGER09
```sql
CREATE FUNCTION check_comment_report_author() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.comment_reported IS NOT NULL AND EXISTS (
		SELECT *
		FROM report INNER JOIN user_comment
        ON NEW.comment_reported = user_comment.comment_id
        WHERE NEW.user_reporting = user_comment.user_id
        ) 
	THEN
		RAISE EXCEPTION 'An authenticated_user cannot report their own comment.';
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


## TRIGGER10
```sql
CREATE FUNCTION check_post_report_assignment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.post_reported IS NOT NULL AND EXISTS (
		SELECT *
		FROM report INNER JOIN post
        ON NEW.post_reported = post.id
        WHERE NEW.user_assigned = post.user_id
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
```


## TRIGGER11
```sql
CREATE FUNCTION check_comment_report_assignment() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.comment_reported IS NOT NULL AND EXISTS (
		SELECT *
		FROM report INNER JOIN user_comment
        ON NEW.comment_reported = user_comment.comment_id
        WHERE NEW.user_assigned = user_comment.user_id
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
```

## TRIGGER12
```sql
CREATE FUNCTION generate_follow_notification() RETURNS TRIGGER AS
$BODY$
declare
   new_notification_id integer;
BEGIN
   WITH temp_table AS (
      INSERT INTO notification (user_id) VALUES (NEW.followed_user) RETURNING *
   )

   SELECT id INTO new_notification_id
   FROM temp_table;

   INSERT INTO follow_notification (notification_id, follower_id) 
      VALUES ( new_notification_id, NEW.following_user);
	
	RETURN NULL;
END
$BODY$
LANGUAGE plpgsql;
 
CREATE TRIGGER generate_follow_notification
   AFTER INSERT ON follow_user
   FOR EACH ROW
   EXECUTE PROCEDURE generate_follow_notification();
```

## TRIGGER13
```sql
CREATE FUNCTION generate_vote_post_notification() RETURNS TRIGGER AS
$BODY$
declare
   notification_receiver_id integer;
   new_notification_id integer;
BEGIN
   IF NEW.like = true THEN
      SELECT user_id INTO notification_receiver_id
      FROM post
      WHERE NEW.post_id = post.id;

      WITH temp_table AS (
         INSERT INTO notification (user_id) VALUES (notification_receiver_id) RETURNING *
      )

      SELECT id INTO new_notification_id
      FROM temp_table;

      INSERT INTO vote_notification (notification_id, user_id, post_id) 
         VALUES (new_notification_id, NEW.user_id, NEW.post_id);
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


## TRIGGER14
```sql
CREATE FUNCTION generate_vote_comment_notification() RETURNS TRIGGER AS
$BODY$
declare
   notification_receiver_id integer;
   new_notification_id integer;
BEGIN
   IF NEW.like = true THEN
      SELECT user_comment.user_id INTO notification_receiver_id
      FROM comment INNER JOIN user_comment 
      ON comment.id = user_comment.comment_id
      WHERE NEW.comment_id = comment.id;

      WITH temp_table AS (
         INSERT INTO notification (user_id) VALUES (notification_receiver_id) RETURNING *
      )

      SELECT id INTO new_notification_id
      FROM temp_table;

      INSERT INTO vote_notification (notification_id, user_id, comment_id) 
         VALUES (new_notification_id, NEW.user_id, NEW.comment_id);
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


## TRIGGER15
```sql
CREATE FUNCTION generate_report_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
   new_notification_id integer;
BEGIN
   IF New.post_reported IS NOT NULL THEN

      SELECT post.user_id INTO notification_user_id
      FROM post INNER JOIN authenticated_user
      ON post.user_id = authenticated_user.id
      WHERE new.post_reported = post.id;

      with temp_table as (
         INSERT INTO notification (user_id) VALUES (notification_user_id) RETURNING *
      )

      SELECT id INTO new_notification_id
      FROM temp_table;

      INSERT INTO report_notification (notification_id, reported) 
         VALUES (new_notification_id, NEW.id);
   END IF;

   
   IF New.comment_reported IS NOT NULL THEN

      SELECT user_comment.user_id INTO notification_user_id
      FROM comment INNER JOIN user_comment
      ON comment.id = user_comment.comment_id
      WHERE new.comment_reported = comment.id;

      with temp_table as (
         INSERT INTO notification (user_id) VALUES (notification_user_id) RETURNING *
      )

      SELECT id INTO new_notification_id
      FROM temp_table;

      INSERT INTO report_notification (notification_id, reported) 
         VALUES (new_notification_id, NEW.id);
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


## TRIGGER16
```sql
CREATE FUNCTION generate_comment_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
   new_notification_id integer;
BEGIN
   IF New.comment_id IS NULL THEN

      SELECT user_id INTO notification_user_id
      FROM "comment" INNER JOIN post ON ("comment".post_id = post.id)
      WHERE post.id = NEW.post_id;
      
      with temp_table as (
         INSERT INTO notification (user_id) VALUES (notification_user_id) RETURNING *
      )

      SELECT id INTO new_notification_id
      FROM temp_table;

      INSERT INTO comment_notification (notification_id, comment_id) 
         VALUES (new_notification_id, NEW.id);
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


## TRIGGER17
```sql
CREATE FUNCTION generate_thread_comment_notification() RETURNS TRIGGER AS
$BODY$
declare                  
   notification_user_id integer;
   new_notification_id integer;
BEGIN
   IF New.comment_id IS NOT NULL THEN

      SELECT user_comment.user_id INTO notification_user_id
      FROM user_comment 
      WHERE NEW.comment_id = user_comment.comment_id;
      
      with temp_table as (
         INSERT INTO notification (user_id) VALUES (notification_user_id) RETURNING *
      )

      SELECT id INTO new_notification_id
      FROM temp_table;

      INSERT INTO comment_notification (notification_id, comment_id) 
         VALUES (new_notification_id, NEW.id);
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


### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Justification   | Justification for the transaction.  |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code`                                   ||

### 5. Complete SQL Code
 
> The database script must also include the SQL to populate a database with test data with an amount of tuples suitable for testing and with plausible values for the fields of the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  

#### 5.1. Database schema

#### 5.2. Database population


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUP2123, DD/MM/2021
 
* Allan Sousa, [up201800149@fe.up.pt](mailto:up201800149@fe.up.pt) (Editor)
* Catarina Fernandes, [up201806610@fe.up.pt](mailto:up201806610@fe.up.pt)
* Mariana Truta, [up201806543@fe.up.pt](mailto:up201806543@fe.up.pt)
* Rita Peixoto, [up201806257@fe.up.pt](mailto:up201806257@fe.up.pt)