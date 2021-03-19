# EBD: Database Specification Component

AltArt aims to provide an aesthetically pleasing collaborative news website, without information explosion, that allows people who have the same interests in music, literature and the arts to come together to connect and share opinions.

## A4: Conceptual Data Model

The goal of this artifact is to identify and describe the entities of our domain and the relationships between them in a UML Class Diagram.

### 1. Class diagram

![UML_A4](uploads/898e4065548c91284ff71db2d61bebe7/UML_A4.png)

Figure 1: UML Class Diagram for the representation of the entities and their attributes and the relationships between them

### 2. Additional Business Rules
 
* A user can not  save their own post.
* A user cannot vote on their own post. True means like and  false dislike.
* A user cannot  comment its own post, they can only answer in thread.
* There can only be 2 levels of comments (comments and thread comments), thread comments in a thread comment is not allowed.
* A user cannot vote on their own post. 
* In the like attribute of the vote class, true means like and false dislike.
* A user can not report their own post/comment and cannot assign themselves to a report regarding their post/comment.
* birthdate.year < actualyear-13

All other business rules are presented on the UML class diagram as UML notes.

---


## A5: Relational Schema, validation and schema refinement

This artifact specifies the Relational Schema derived from the UML Class Diagram and validates the schema, checking that every relation is, as long as possible, in BCNF (Boyce-Codd Normal Form).

### 1. Relational Schema

Relation schemas are specified in the compact notation in the following table:

| Relation Identifier | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | post(id, title NN, thumbnail NN, content NN, is_spoiler NN DF false, created_at NN, n_views NN DF 0, id_type->type NN, id_category->category NN)           |
| R02                | authenticated_user(id, username UK NN, name NN, email UK NN, password NN, birthdate NN CK (Today - birthdate)>13, instagram, twitter, facebook, linkedin, show_people_i_follow NN DF false,  show_tags_i_follow NN DF false, is_moderator NN DF false, is_system_manager NN DF false, id_photo->photo)            |
| R03                | category(id, name UK NN CK name in CategoryTypes)   |
| R04                | tag(id, name UK NN) |
| R05                | type(id, name UK NN CK name in PostTypes) |
| R06                | photo(id, path NN, id_post -> post NN) |
| R07                | comment(id, content NN, comment_date NN, id_post -> post NN) |
| R08                | notification(id,message_text NN ,received_date NN)  |
| R09                | support(id, problem NN, browser NN, frequency NN, impact NN, contact NN) |
| R10                | faq(id,question NN, answer NN) |
| R11                | report_motive(id, motive NN)  |
| R12                | post_tag(id_post->post, id_tag->tag) |
| R13                | authors(id_user->authenticated_user, id_post->post) |
| R14                | saves(id_user->authenticated_user, id_post->post) |
| R15                | block_user(id_user->authenticated_user, id_user->authenticated_user) |
| R16                | follow_user(id_user->authenticated_user, id_user->authenticated_user) |
| R17                | assign_report(id_user -> authenticated_user, id_report -> report) |
| R18                | vote_post(id_user->authenticated_user, id_post->post, like) |
| R19                | follow_tag(id_user->authenticated_user, id_tag->tag) |
| R20                | follow_category(id_user->authenticated_usert, id_category->category) |
| R21                | follow_type(id_user->authenticated_user, id_type->type) |
| R22                | thread_comment(id_comment->comment, id_initial_comment->comment NN) |
| R23                | vote_comment(id_user->authenticated_user, id_comment->comment, like) |
| R24                | post_report(id,reported_date NN, id_motive -> report_motive NN, closed NN, closed_date, id_post->post NN) |
| R25                | comment_report(id, reported_date NN, id_motive -> report_motive NN, closed NN, closed_date, id_comment->comment NN) |
| R26                | publish_notification(id,id_user->authenticated_user NN, message NN, received_date NN, id_post->post NN) |
| R27                | follow_notification(id, id_receiver_user->authenticated_user NN, message NN, received_date NN, id_follower->authenticated_user NN) |
| R28                | vote_notification(id, message NN, received_date NN, id_user->authenticated_user NN, id_post->post NN) |
| R29                | comment_notification(id,id_user->authenticated_user NN, message NN, received_date NN,  id_comment->comment NN) |
| R30                | post_report_notification(id, id_user->authenticated_user NN, message NN, received_date NN, id_post_report->post_report NN) |
| R31                | comment_report_notification(id, id_user->authenticated_user NN, message NN, received_date NN, id_comment_report->comment_report NN) |

Note: UK means UNIQUE KEY, NN means NOT NULL, DF means DEFAULT and CK means CHECK.

### 2. Domains

The Relational Schema requires the following additional domains: 

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| CategoryTypes    | Enum(‘Music’,’ Tv Show’, ‘Cinema’, ‘Theatre’, ‘Literature’) |
| PostTypes    | Enum(‘News’, ‘Article’,’Review’) |
| ReportMotive    | Enum(‘Fake news’,Inappropriate content,’Abusive content’,’Hate speech’,’Other’) |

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

> SQL code necessary to build (and rebuild) the database.  
> This code should also be included in the group's git repository as an SQL script, and a link include here.  

The SQL code needed to build the database of the presented Relational Schema:

```
```

Link to the above script can be found here.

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

> Indices proposed to improve performance of the identified queries.  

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
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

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
GROUP21gg, DD/MM/2021
 
* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...