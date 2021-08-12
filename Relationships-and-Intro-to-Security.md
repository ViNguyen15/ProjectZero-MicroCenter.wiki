What kinds of relationships can be modeled in Salesforce?
- One to many
- Many to many
What kinds of relationships exist in Salesforce using Relationship Fields?
- Lookup relationship
- Master-Detail 
- Self-relationship (uses lookup-relationship)
- Hierarchy- User relationship used to represent the hierarchy between users[used in the manager field]

What relationship is tightly coupled, and what are some limitations to it?
- Master-Detail [ 3details deep max, detail cannot be a standard object, 
if the master is deleted so is the detail, security inherited from the master, 
the owner of the master is the owner of the detail, max 2 masters ]

What relationship is loosely coupled, and what are some limitations to it?
- Lookup relationship [ No security is inherited by default, 
no access to roll-up summaries,
40 max parents,
deleting the parent does not delete the children]

How is org-level security controlled?
- Where users can access [ Profile IP ranges ]
- When users can access [ Profile login hours ]
- How users can access features [ Licenses assigned to the user ]

What levels of access can be set for object-level security?
- Create - CRUD
- Read - CRUD
- Update - CRUD
- Delete - CRUD
- View all - Administrative privileges
- Modify all - Administrative privileges

*** NOTE ***
View all data/ Modify all data are PROFILE permissions which refers to all objects
while View all/modify all are set on object to object basis

What is a permission set and when would you use it?
It is an additional form of accessing features, objects, and fields. 
We use it to extend access to a profile that normally won't have that level of access