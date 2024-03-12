# Requirements Document
Here is the link to the requirements document: [View the document](https://docs.google.com/document/d/1FudhDkXf_F1h-CT16cUiqi5pYlVrJ0xCiEJxwOafRdQ/edit?usp=sharing)

# Important Questions About the Requirements
These questions have been discussed and this section shows the output of those discussions.

### 1. Why can't we just integrate **Data management for Pre-populated data (Feature 6)** into the **Projectile Point creation page (Feature 2)**?
Conflicts with Stakeholder requirements - They want a separate page to manage the pre-created data that user can just select from while creating a new projectile point. 
Delete conflict - If any pre-created data (ex: Period) is deleted, it will delete it from the Projectile Points that exists in the catalog as well because they use foreign key references. (Period -> Culture -> Material  ---> Projectile Points)

**Possible Solution** is a checklist, where admin can select if they want that pre-existing values to be displayed while creating a new Projectile Point or not by using the Data management page. 

### 2. What is the Data management for Pre-populated data (Feature 6) is used for? 
As mentioned above, the Data management page will be used by admin, to determine if they want to show specific values that exists in the database or not. They can 'check' (select) the values they want 'Visible' while they are adding new Projectile points in the system.
- ##TODO##: Update the database, such that Period, Culture, Material have a new column 'Visibility' (Boolean field) which should be by default set to **true**, but can be changed using the Data Management page to make it 'invisible'.

- Problem with this: User might forget that they created a specific value already (for lets say Period) but they set its visibility to false. Now if they create a new Period but with the same value - we will have duplication of data. 
  - Possible Solution: Checks for duplicated data - check the database first if there exists a value already or not to reduce data duplication. (These checks can be made such that the casing of the string doesn't matter - check for the lower case of both of these values)


### 3. Name of the projectile point?
Each projectile point should be named as "<Site_Name> <Id_of_Projectile_Point>"


### 4. 