# EBD: Database Specification Component

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

## A4: Conceptual Data Model

The goal of this artifact is to identify and describe the entities of our domain and the relationships between them in a UML Class Diagram.

### 1. Class diagram

![UML_A4](uploads/898e4065548c91284ff71db2d61bebe7/UML_A4.png)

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

All other business rules are presented in the UML class diagram as UML notes.

---


## A5: Relational Schema, validation and schema refinement

This artifact specifies the Relational Schema derived from the UML Class Diagram and validates the schema, checking that every relation is, as long as possible, in BCNF (Boyce-Codd Normal Form).

### 1. Relational Schema

Relation schemas are specified in the compact notation in the following table:

| Relation Identifier | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | post(<ins>id</ins>, title NN, thumbnail NN, content NN, is_spoiler NN DF false, created_at NN, n_views NN DF 0, id_type->type NN, id_category->category NN)           |
| R02                | authenticated_user(<ins>id</ins>, username UK NN, name NN, email UK NN, password NN, birthdate NN CK (Today - birthdate)>13, instagram, twitter, facebook, linkedin, show_people_i_follow NN DF false,  show_tags_i_follow NN DF false, is_moderator NN DF false, is_system_manager NN DF false, id_photo->photo)            |
| R03                | category(<ins>id</ins>, name UK NN CK name in CategoryTypes)   |
| R04                | tag(<ins>id</ins>, name UK NN) |
| R05                | type(<ins>id</ins>, name UK NN CK name in PostTypes) |
| R06                | photo(<ins>id</ins>, path NN, id_post -> post NN) |
| R07                | comment(<ins>id</ins>, content NN, comment_date NN, id_post -> post NN) |
| R08                | notification(<ins>id</ins>,message_text NN ,received_date NN)  |
| R09                | support(<ins>id</ins>, problem NN, browser NN, frequency NN, impact NN, contact NN) |
| R10                | faq(<ins>id</ins>,question NN, answer NN) |
| R11                | report_motive(<ins>id</ins>, motive NN)  |
| R12                | post_tag(<ins>id_post</ins>->post, <ins>id_tag</ins>->tag) |
| R13                | authors(<ins>id_user</ins>->authenticated_user, <ins>id_post</ins>->post) |
| R14                | saves(<ins>id_user</ins>->authenticated_user, <ins>id_post</ins>->post) |
| R15                | block_user(<ins>id_user</ins>->authenticated_user, <ins>id_user</ins>->authenticated_user) |
| R16                | follow_user(<ins>id_user</ins>->authenticated_user, <ins>id_user</ins>->authenticated_user) |
| R17                | assign_report(<ins>id_user</ins> -> authenticated_user, <ins>id_report</ins> -> report) |
| R18                | vote_post(<ins>id_user</ins>->authenticated_user, <ins>id_post</ins>->post, like) |
| R19                | follow_tag(<ins>id_user</ins>->authenticated_user, <ins>id_tag</ins>->tag) |
| R20                | follow_category(<ins>id_user</ins>->authenticated_user, <ins>id_category</ins>->category) |
| R21                | follow_type(<ins>id_user</ins>->authenticated_user, <ins>id_type</ins>->type) |
| R22                | thread_comment(<ins>id_comment</ins>->comment, id_initial_comment->comment NN) |
| R23                | vote_comment(<ins>id_user</ins>->authenticated_user, <ins>id_comment</ins>->comment, like) |
| R24                | post_report(<ins>id</ins>,reported_date NN, id_motive -> report_motive NN, closed NN, closed_date, id_post->post NN) |
| R25                | comment_report(<ins>id</ins>, reported_date NN, id_motive -> report_motive NN, closed NN, closed_date, id_comment->comment NN) |
| R26                | publish_notification(<ins>id</ins>,id_user->authenticated_user NN, message NN, received_date NN, id_post->post NN) |
| R27                | follow_notification(<ins>id</ins>, id_receiver_user->authenticated_user NN, message NN, received_date NN, id_follower->authenticated_user NN) |
| R28                | vote_notification(<ins>id</ins>, message NN, received_date NN, id_user->authenticated_user NN, id_post->post NN) |
| R29                | comment_notification(<ins>id</ins>,id_user->authenticated_user NN, message NN, received_date NN,  id_comment->comment NN) |
| R30                | post_report_notification(<ins>id</ins>, id_user->authenticated_user NN, message NN, received_date NN, id_post_report->post_report NN) |
| R31                | comment_report_notification(<ins>id</ins>, id_user->authenticated_user NN, message NN, received_date NN, id_comment_report->comment_report NN) |

Note: UK means UNIQUE KEY, NN means NOT NULL, DF means DEFAULT and CK means CHECK.

### 2. Domains

The Relational Schema requires the following additional domains: 

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| CategoryTypes    | Enum(‘Music’,’ Tv Show’, ‘Cinema’, ‘Theatre’, ‘Literature’) |
| PostTypes    | Enum(‘News’, ‘Article’, ’Review’) |
| ReportMotive    | Enum(‘Fake news’, 'Inappropriate content', ’Abusive content’, ’Hate speech’, ’Other’) |

### 3. Functional Dependencies and schema validation

Validation of the relational schema: 

| **TABLE R01**   | post               |
| --------------  | ---                |
| **Keys**        | {id}  |
| **Functional Dependencies:** |       |
| FD0101          | id → {title, thumbnail, content, is_spoiler, created_at, n_views, id_type->type, id_category->category} |
| **NORMAL FORM** | BCNF               |


| **TABLE R02**   | authenticated_user               |
| --------------  | ---                |
| **Keys**        | {id}, {username}, {email}  |
| **Functional Dependencies:** |       |
| FD0201          | id → {username, name, email, password, birthdate, instagram, twitter, facebook, linkedin, show_people_i_follow, show_tags_i_follow, is_moderator, is_system_manager} |
| FD0202          | username → {id, name, email, password, birthdate, instagram, twitter, facebook, linkedin, show_people_i_follow, show_tags_i_follow, is_moderator, is_system_manager} |
| FD0203          | email → {id, username, name, password, birthdate, instagram, twitter, facebook, linkedin, show_people_i_follow, show_tags_i_follow, is_moderator, is_system_manager} |
| **NORMAL FORM** | BCNF               |


| **TABLE R03**   | category               |
| --------------  | ---                |
| **Keys**        | {id}, {name} |
| **Functional Dependencies:** |       |
| FD0301          | id → {name} |
| FD0302          | name → {id} |
| **NORMAL FORM** | BCNF               |


| **TABLE R04**   | tag               |
| --------------  | ---                |
| **Keys**        | { id }, { name }  |
| **Functional Dependencies:** |       |
| FD0401          | id → {name} |
| FD0402          | name → {id} |
| **NORMAL FORM** | BCNF               | 

| **TABLE R05**   | type               |
| --------------  | ---                |
| **Keys**        | { id },{name}      |
| **Functional Dependencies:** |       |
| FD0501          | id → {name} |
| FD0502          | name → {id} |
| **NORMAL FORM** | BCNF               | 


| **TABLE R06**   | photo               |
| --------------  | ---                |
| **Keys**        | {id}  |
| **Functional Dependencies:** |       |
| FD0601          | id → {path, id_post} |
| **NORMAL FORM** | BCNF               |


| **TABLE R07**   | comment               |
| --------------  | ---                |
| **Keys**        | {id}  |
| **Functional Dependencies:** |       |
| FD0701          | id → {content, comment_date, id_post} |
| **NORMAL FORM** | BCNF               |


| **TABLE R08**   | notification                |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0801          | id → {message_text, received_date} |
| **NORMAL FORM** | BCNF               |


| **TABLE R09**   | support                |
| --------------  | ---                |
| **Keys**        | { id }  |
| **Functional Dependencies:** |       |
| FD0901          | id → {problem, browser, frequency, impact, contact} |
| **NORMAL FORM** | BCNF               |


| **TABLE R10**   | faq               |
| --------------  | ---                |
| **Keys**        | {id},{question},{answer}    |
| **Functional Dependencies:** |       |
| FD1001          | id → {question, answer}|
| FD1002          | question → {id, answer} |
| FD1003          | answer → {id, question} |
| **NORMAL FORM** | BCNF               |


| **TABLE R11**   | report_motive               |
| --------------  | ---                |
| **Keys**        | { id }, { motive }  |
| **Functional Dependencies:** |       |
| FD1101          | id → {motive} |
| FD1102          | motive → {id} |
| **NORMAL FORM** | BCNF               | 



| **TABLE R12**   | post_tag               |
| --------------  | ---                |
| **Keys**        | {post_id, tag_id}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R13**   | authors             |
| --------------  | ---                |
| **Keys**        | {id_user,id_post}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R14**   | saves             |
| --------------  | ---                |
| **Keys**        | {id_user,id_post}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R15**   | block             |
| --------------  | ---                |
| **Keys**        | {id_user,id_user}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R16**   | follow_user             |
| --------------  | ---                |
| **Keys**        | {id_user,id_user}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R17**   | assign_report             |
| --------------  | ---                |
| **Keys**        | {id_user,id_report}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |



| **TABLE R18**   | vote_post             |
| --------------  | ---                |
| **Keys**        | {id_user,id_post}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R19**   | follow_tag            |
| --------------  | ---                |
| **Keys**        | {id_user,id_tag}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |



| **TABLE R20**   | follow_category            |
| --------------  | ---                |
| **Keys**        | {id_user,id_category}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |



| **TABLE R21**   | follow_type            |
| --------------  | ---                |
| **Keys**        | {id_user,id_type}  |
| **Functional Dependencies:** |       |
| NONE          |  |
| **NORMAL FORM** | BCNF               |


| **TABLE R22**   | thread_comment               |
| --------------  | ---                |
| **Keys**        | {id_comment} |
| **Functional Dependencies:** |       |
| FD2201          | id_comment → {id_initial_comment} |
| **NORMAL FORM** | BCNF               |


| **TABLE R23**   | vote_comment               |
| --------------  | ---                |
| **Keys**        | {id_user, id_comment} |
| **Functional Dependencies:** |       |
| FD2301          | id_user, id_comment → {like} |
| **NORMAL FORM** | BCNF               |


| **TABLE R24**   | post_report             |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2401          | id → {reported_date, id_motive, closed, closed_date, id_post} |
| **NORMAL FORM** | BCNF               |


| **TABLE R25**   | comment_report             |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2501          | id → {reported_date, id_motive, closed, closed_date, id_comment} |
| **NORMAL FORM** | BCNF               |


| **TABLE R26**   | publish_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2601          | id → {id_user, message, received_date, id_post} |
| **NORMAL FORM** | BCNF               |



| **TABLE R27**   | follow_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2701          | id → {id_receiver_use, message, received_date, id_follower} |
| **NORMAL FORM** | BCNF               |



| **TABLE R28**   | vote_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2801          | id → {message, received_date, id_user, id_post} |
| **NORMAL FORM** | BCNF               |


| **TABLE R29**   | comment_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD2901          | id → {id_user, message, received_date,  id_comment} |
| **NORMAL FORM** | BCNF               |



| **TABLE R30**   | post_report_notification         |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD3001          | id → {message, received_date, id_post_report} |
| **NORMAL FORM** | BCNF               |


| **TABLE R31**   | comment_report_notification            |
| --------------  | ---                |
| **Keys**        | {id} |
| **Functional Dependencies:** |       |
| FD3101          | id → {message, received_date, id_comment_report} |
| **NORMAL FORM** | BCNF               |


As it has been proved, all relation schemas are in Boyce–Codd Normal Form and therefore there is no need to do any normalization.


### 4. SQL Code

The SQL code needed to build the database of the presented Relational Schema:

```sql
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS authenticated_user CASCADE;
DROP TABLE IF EXISTS category CASCADE;
DROP TABLE IF EXISTS "type" CASCADE; 
DROP TABLE IF EXISTS tag CASCADE;
DROP TABLE IF EXISTS photo CASCADE;
DROP TABLE IF EXISTS comment CASCADE;
DROP TABLE IF EXISTS notification CASCADE;
DROP TABLE IF EXISTS support CASCADE;
DROP TABLE IF EXISTS faq CASCADE;
DROP TABLE IF EXISTS report_motive CASCADE;
DROP TABLE IF EXISTS post_tag CASCADE;
DROP TABLE IF EXISTS authors CASCADE;
DROP TABLE IF EXISTS saves CASCADE;
DROP TABLE IF EXISTS block_user CASCADE;
DROP TABLE IF EXISTS follow_user CASCADE;
DROP TABLE IF EXISTS assign_report CASCADE;
DROP TABLE IF EXISTS vote_post CASCADE;
DROP TABLE IF EXISTS follow_category CASCADE;
DROP TABLE IF EXISTS follow_tag CASCADE;
DROP TABLE IF EXISTS follow_type CASCADE;
DROP TABLE IF EXISTS thread_comment CASCADE;
DROP TABLE IF EXISTS vote_comment CASCADE;
DROP TABLE IF EXISTS post_report CASCADE;
DROP TABLE IF EXISTS comment_report CASCADE;
DROP TABLE IF EXISTS publish_notification CASCADE;
DROP TABLE IF EXISTS follow_notification CASCADE;
DROP TABLE IF EXISTS vote_notification CASCADE;
DROP TABLE IF EXISTS comment_notification CASCADE;
DROP TABLE IF EXISTS post_report_notification CASCADE;
DROP TABLE IF EXISTS comment_report_notification CASCADE;


DROP TYPE IF EXISTS category_types;
DROP TYPE IF EXISTS post_types;
DROP TYPE IF EXISTS report_motives;

CREATE TYPE category_types AS ENUM ('music', 'tv show', 'cinema', 'theatre', 'literature');
CREATE TYPE post_types AS ENUM ('news', 'article','review');
CREATE TYPE report_motives AS ENUM ('Fake news', 'Innapropriate content', 'Abusive content', 'Hate speech', 'Other');

CREATE TABLE "type"(
    id SERIAL PRIMARY KEY,
    name post_types UNIQUE NOT NULL
);
CREATE TABLE category(
    id SERIAL PRIMARY KEY,
    name category_types UNIQUE NOT NULL
);



CREATE TABLE tag(
    id SERIAL PRIMARY KEY,
    name text UNIQUE NOT NULL
);

CREATE TABLE photo(
    id SERIAL PRIMARY KEY,
    path text NOT NULL,
    id_post integer NOT NULL REFERENCES photo(id) ON DELETE CASCADE
);

CREATE TABLE post(
    id SERIAL PRIMARY KEY,
    title text NOT NULL,
    thumbnail text NOT NULL,
    content text NOT NULL,
    is_spoiler boolean DEFAULT FALSE,
    created_at DATE NOT NULL,
    n_views integer NOT NULL DEFAULT 0,
    id_type integer NOT NULL REFERENCES "type"(id) ON DELETE CASCADE,
    id_category integer NOT NULL REFERENCES category(id) ON DELETE CASCADE
);

CREATE TABLE authenticated_user (
    id SERIAL PRIMARY KEY,
    username text UNIQUE NOT NULL,
    name text NOT NULL,
    email text UNIQUE NOT NULL ,
    password text NOT NULL,
    birthdate DATE NOT NULL,
    instagram text,
    twitter text,
    facebook text,
    linkedin text,
    show_people_i_follow boolean DEFAULT FALSE NOT NULL,
    show_tags_i_follow boolean DEFAULT FALSE NOT NULL,
    is_moderator boolean DEFAULT FALSE NOT NULL,
    is_system_manager boolean DEFAULT FALSE NOT NULL,
    id_photo integer NOT NULL REFERENCES photo(id) ON DELETE CASCADE,
    CONSTRAINT min_age CHECK (birthdate <= (CURRENT_DATE - interval '13' year ))
);



CREATE TABLE comment(
    id SERIAL PRIMARY KEY,
    content text NOT NULL,
    comment_date DATE NOT NULL,
    id_post integer NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE notification(
    id SERIAL PRIMARY KEY,
    message_text text NOT NULL,
    received_date DATE NOT NULL
);

CREATE TABLE support(
    id SERIAL PRIMARY KEY,
    problem text NOT NULL,
    browser text NOT NULL,
    frequency text NOT NULL,
    impact integer NOT NULL,
    contact text NOT NULL
);

CREATE TABLE faq(
    id SERIAL PRIMARY KEY,
    question text NOT NULL,
    answer text NOT NULL
);

CREATE TABLE report_motive(
    id SERIAL PRIMARY KEY,
    motive report_motives NOT NULL
);

CREATE TABLE post_tag(
    id_post integer REFERENCES post(id) ON DELETE CASCADE,
    id_tag integer REFERENCES tag(id) ON DELETE CASCADE,
    CONSTRAINT pk_post_tag PRIMARY KEY (id_post, id_tag)
);

CREATE TABLE authors(
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_post integer REFERENCES post(id) ON DELETE CASCADE,
    CONSTRAINT pk_author_post PRIMARY KEY (id_user, id_post)
);

CREATE TABLE saves(
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_post integer REFERENCES post(id) ON DELETE CASCADE,
    CONSTRAINT pk_save_post PRIMARY KEY (id_user, id_post)
);

CREATE TABLE block_user(
    blocking_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    blocked_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_blocking_blocked PRIMARY KEY (blocking_user, blocked_user)
);

CREATE TABLE follow_user(
    following_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    followed_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    CONSTRAINT pk_following_followed PRIMARY KEY (following_user, followed_user)
);


CREATE TABLE vote_post (
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_post integer REFERENCES post(id) ON DELETE CASCADE,
    "like" boolean NOT NULL,
    CONSTRAINT pk_user_post PRIMARY KEY (id_user, id_post)
);

CREATE TABLE follow_category (
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_category integer REFERENCES category(id) ON DELETE CASCADE,
    CONSTRAINT pk_user_category PRIMARY KEY (id_user, id_category)
);

CREATE TABLE follow_tag (
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_tag integer REFERENCES tag(id) ON DELETE CASCADE,
    CONSTRAINT pk_user_tag PRIMARY KEY (id_user, id_tag)
);

CREATE TABLE follow_type (
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_type integer REFERENCES "type"(id) ON DELETE CASCADE,
    CONSTRAINT pk_user_type PRIMARY KEY (id_user, id_type)
);

CREATE TABLE thread_comment (
    id_comment integer PRIMARY KEY REFERENCES comment(id) ON DELETE CASCADE,
    id_initial_comment integer NOT NULL REFERENCES comment(id) ON DELETE CASCADE
);

CREATE TABLE vote_comment (
    id_user integer REFERENCES authenticated_user(id) ON DELETE CASCADE,
    id_comment integer REFERENCES comment(id) ON DELETE CASCADE,
    "like" boolean NOT NULL,
    CONSTRAINT pk_user_comment PRIMARY KEY (id_user, id_comment)
);

CREATE TABLE post_report(
    id SERIAL PRIMARY KEY,
    reported_date DATE NOT NULL,
    id_motive int NOT NULL REFERENCES report_motive(id) ON DELETE CASCADE,
    closed boolean NOT NULL,
    closed_date DATE,
    id_post integer NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE comment_report(
    id SERIAL PRIMARY KEY,
    reported_date DATE NOT NULL,
    id_motive int NOT NULL REFERENCES report_motive(id) ON DELETE CASCADE,
    closed BOOLEAN NOT NULL,
    closed_date DATE,
    id_comment integer NOT NULL REFERENCES comment(id) ON DELETE CASCADE
);

CREATE TABLE publish_notification(
    id SERIAL PRIMARY KEY,
    id_user integer NOT NULL REFERENCES authenticated_user(id),
    message text NOT NULL,
    received_date DATE NOT NULL,
    id_post integer NOT NULL REFERENCES post(id) ON DELETE CASCADE
);

CREATE TABLE follow_notification(
    id SERIAL PRIMARY KEY,
    id_user integer NOT NULL REFERENCES authenticated_user(id),
    message text NOT NULL,
    received_date date NOT NULL,
    id_follower integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE
);

CREATE TABLE vote_notification(
    id SERIAL PRIMARY KEY,
    id_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    message text NOT NULL,
    received_date date NOT NULL,
    id_post integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE
);

CREATE TABLE comment_notification(
    id SERIAL PRIMARY KEY,
    id_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    message text NOT NULL,
    received_date date NOT NULL,
    id_comment integer NOT NULL REFERENCES comment(id) ON DELETE CASCADE
);

CREATE TABLE post_report_notification(
    id SERIAL PRIMARY KEY,
    id_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    message text NOT NULL,
    received_date date NOT NULL,
    id_post_report integer NOT NULL REFERENCES post_report(id) ON DELETE CASCADE
);

CREATE TABLE comment_report_notification(
    id SERIAL PRIMARY KEY,
    id_user integer NOT NULL REFERENCES authenticated_user(id) ON DELETE CASCADE,
    message text NOT NULL,
    received_date date NOT NULL,
    id_comment_report integer NOT NULL REFERENCES comment_report(id) ON DELETE CASCADE
);
```

Link to the above script can be found [here]().

---


## A6: Indexes, triggers, user functions, transactions and population

> Brief presentation of the artefact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load), organized in subsections.  
 
#### 1.1. Tuple Estimation
 
> Estimate of tuples at each relation.  

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |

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

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | Trigger description, including reference to the business rules involved |
| `SQL code`                                             ||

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