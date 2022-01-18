![](https://cdn.discordapp.com/attachments/858135958729392152/933134909181145158/Capture.PNG)

```
Table users {
  id int [pk, increment] 
  username varchar [unique, not null]
  email varchar [unique, not null]
  hashed_password varchar [not null]
  image varchar [not null]
  city varchar
  country varchar
  created_at datetime [default: `now()`]
  edited_at datetime [default: `now()`]
}

Table songs {
  id int [pk, increment]
  user_id int [ref: > users.id]
  title varchar [not null]
  image varchar [not null]
  audio varchar [not null]
  created_at datetime [default: `now()`, not null]
  edited_at datetime [default: `now()`, not null]
}  
 
Table comments {
  id int [pk]
  user_id int [ref: > users.id]
  song_id int [ref: > songs.id]
  content varchar [not null]
  created_at datetime [default: `now()`, not null]
}
```

