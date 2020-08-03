Golang server api:
* `viewHandler: /radio` main page
* `playHandler: /radio/play` set state "play" on engine, redirect to main page
* `stopHandler: /radio/stop` set state "stop" on engine, redirect to main page
* `setHandler: /radio/set` set station as checked, redirect to main page
* `submitHandler: /radio/submit` play checked station, redirect to main page
* `deleteHandler: /radio/delete` delete checked station, redirect to main page
* `addHandler: /radio/add` add new station, redirect to main page