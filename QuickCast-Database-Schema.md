All of the tables will have createdAt and updatedAt attributes containing timestamps as well

**Users**
|Users|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|Username|string(20)|not null|
|email|string(50)|unique not null|
|hashed password| string| not null|


**Actor Portfolios**
|Actor Portfolios|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|userId|integer|FK not null|
|firstName|string|not null|
|lastName|string|not null|
|age|integer|not null|
|phoneNumber|string|not null|
|birthday|date|not null|
|biography|text||
|workHistory|integer|FK|

**Acting Gigs**
|Gigs|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|


**Company Portfolios**
|Company Portfolios |Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|phoneNumber|string|not null|
|companyProfile|text||
|gigHistory|integer|FK|


**Gig Roles**
|Gig Roles|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|title|string|not null|
|gender|integer|FK not null|
|age range|integer|not null|
|description|text||


**Gender**
|Gender|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|male|string|not null|
|female|string|not null|
|male/female|string|not null|


**Gig Types**
|Gig Types|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|Actor|string|unique not null|
|Voiceover Artist|string|unique not null|
|Model|string|unique not null|
|Influencer|string|unique not null|
|Other|string|unique not null|


**Tags**
Can generate tags that will be associated with roles, actors, companies etc.
|Tags|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|name|string|unique not null|
