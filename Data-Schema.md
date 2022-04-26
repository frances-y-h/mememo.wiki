<img width="927" alt="Screen Shot 2022-04-25 at 8 57 04 PM" src="https://user-images.githubusercontent.com/97005157/165218088-048965a1-954e-4492-a1bb-020541fe1a49.png">

```
table Users {
  id serial
  email varcharacter(255) [not null, unique]
  hashedPassword varbinary [not null]
  name varcharacter(100) [not null]
  photoUrl text
  scratchPad text
}
```
```
table Tags {
  id serial
  userId integer
  name varcharacter(50) [not null]
  color varcharacter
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
  text text
  notebookId integer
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
```
// Bonus
table Favorites {
  id serial
  userId integer
  num integer
  noteId integer
}
Ref: "Users"."id" < "Favorites"."userId"
Ref: "Notes"."id" < "Favorites"."noteId"
```