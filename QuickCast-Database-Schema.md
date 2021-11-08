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
|photo|string||
|website|string||

**Acting Gigs**
|Gigs|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|userId| integer| FK not null|
|companyId|integer| FK not null|
|description|text|not null|
|rehearselProductionDates|date|not null|
|compensationDetails|text|not null|
|location|string|not null|
|gigTypeId|int|FK not null|
|tags|array||


**Company Portfolios**
|Company Portfolios |Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|userId|integer|FK not null|
|phoneNumber|string|not null|
|companyProfile|text||
|image|string||
|website|string||

**Company Gig History**
|Gig History |Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|companyId|integer|FK not null|
|gigId|integer|FK not null|

**Actor Role History**
|Gig History |Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|userId|integer|FK not null|
|roleId|integer|FK not null|

**Gig Roles**
|Gig Roles|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|gigId|integer|FK not null|
|title|string|not null|
|genderId|integer|FK not null|
|ageRange|integer|not null|
|description|text||


**Gender**
|Gender|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|gender|string|not null|


**Gig Types**
|Gig Types|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|name|string|unique not null|



**Tags**
Can generate tags that will be associated with roles, actors, companies etc.
|Tags|Data Type|Details|
|-|-|-|
|ID|integer|PK not null|
|name|string|unique not null|

