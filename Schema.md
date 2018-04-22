# Schema Information
## Users
column name | details
-|-
id | not null, primary key
username | not null
imageUrl |
firstName |
lastName |
auth columns |

## Commits
column name | details
-|-
id | not null, primary key
userId | not null, foreign key (references users table)
revisions | not null, array of ids (references revisions table)
previousCommitId | not null, foreign key (references commits table)
comment | not null
projectId | not null, foreign key (references projects table)
branchId | not null, foreign key (references branches table)
createdAt | not null

## Revisions
column name | details
-|-
id | not null, primary key
body | not null (object from draftJS)
documentId | not null, foreign key (references documents table)
userId | not null, foreign key (references users table)
commitId | not null, foreign key (references commits table)
createdAt | not null

## Documents
column name | details
-|-
id | not null, primary key
documentName | not null
revisions | not null, array of ids (references revisions table)
branchId | not null, foreign key (references branches table)

## Branches
column name | details
-|-
id | not null, primary key
branchName |
projectId | not null, foreign key (references projects table)
documents | array of ids (references documents table)

## Projects
column name | details
-|-
id | not null, primary key
projectName | not null
projectOwner | not null, foreign key (references users table)
canEdit | array of ids (references users table)
canView | array of ids (references users table)
branches | array of ids (references branches table)
