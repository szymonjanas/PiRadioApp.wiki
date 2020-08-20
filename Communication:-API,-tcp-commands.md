### Golang server api:
* `viewHandler: /radio` main page
* `playHandler: /radio/api/play` set state "play" on engine, redirect to main page
* `stopHandler: /radio/api/stop` set state "stop" on engine, redirect to main page
* `setHandler: /radio/api/set` set station as checked, redirect to main page
* `submitHandler: /radio/api/submit` play checked station, redirect to main page
* `deleteHandler: /radio/api/delete` delete checked station, redirect to main page
* `addHandler: /radio/api/add` add new station, redirect to main page

### Server to engine commands:
* `station get all` -> reply: stations [name] divided with space 
* `station get current` -> reply: [name] [title] [uri]
* `station remove [name]` 
* `station set [name]` -> marked as checked
* `station new [name] [uri]`
* `engine state set [state]` -> play, stop
* `engine state get` -> reply: `[state]`