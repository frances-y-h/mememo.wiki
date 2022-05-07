
<img width="787" alt="Screen Shot 2022-05-06 at 6 26 18 PM" src="https://user-images.githubusercontent.com/97005157/167232504-44eab3a0-9c4f-4e7a-b872-03c7b14bf156.png">

```
table Users {
  id serial
  email varcharacter(255) [not null, unique]
  hashedPassword varbinary [not null]
  name varcharacter(100) [not null]
  avatarUrl text
  scratchPad text
  favorite array
}
```
```
table Tags {
  id serial
  userId integer
  name varcharacter(50) [not null]
  color varcharacter(6)
}
Ref: "Users"."id" < "Tags"."userId"
```
```
table Notebooks {
  id serial
  name varcharacter(255) [not null]
  userId integer
}
Ref: "Users"."id" < "Notebooks"."userId"
```
```
table Notes {
  id serial
  title varcharacter(255) [not null]
  content text
  notebookId integer
  trash boolean
}
Ref: "Notebooks"."id" < "Notes"."notebookId"
```
```
table JoinNoteTags {
  id serial
  noteId integer
  tagId integer
}
Ref: "Notes"."id" < "JoinNoteTags"."noteId"
Ref: "Tags"."id" < "JoinNoteTags"."tagId"
```
