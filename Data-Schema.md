<img width="709" alt="Screen Shot 2022-04-29 at 9 29 09 AM" src="https://user-images.githubusercontent.com/97005157/165985634-29e6dcd1-2ae3-4068-a738-e7ad4680d0ef.png">

```
table Users {
  id serial
  email varcharacter(255) [not null, unique]
  hashedPassword varbinary [not null]
  name varcharacter(100) [not null]
  avatarUrl text
  scratchPad text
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