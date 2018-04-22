# Schema Information
## Users
column name | details
-|-
id | not null, primary key
username | not null
imageUrl | not null
firstName | not null
lastName | not null
auth columns | not null
activeBranches | object { branchId, projectId }


## Commits
column name | details
-|-
id | not null, primary key
userId | not null, foreign key (references users table)
previousCommitId | not null, foreign key (references commits table)
comment | not null
projectId | not null, foreign key (references projects table)
branchId | not null, foreign key (references branches table)
createdAt | not null
isAuto | notNull, boolean

## Revisions
column name | details
-|-
id | not null, primary key
body | not null (object from draftJS)
documentId | not null, foreign key (references documents table)
userId | not null, foreign key (references users table)
commitId | not null, foreign key (references commits table), indexed
createdAt | not null

## Documents
column name | details
-|-
id | not null, primary key
name | not null

## Branches
column name | details
-|-
id | not null, primary key
name | not null
projectId | not null, foreign key (references projects table) **indexed**
commits | array of ids (references commits table)

## Projects
column name | details
-|-
id | not null, primary key
name | not null
owner | not null, foreign key (references users table)
canEdit | array of ids (references users table)
canView | array of ids (references users table)
