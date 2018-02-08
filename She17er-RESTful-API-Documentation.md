## Data Endpoints

Users
* GET `/api/getUsers`
* POST `/api/newUsers`
* GET `/api/searchKeyword`
> the query is "keyword"
* GET `/api/userStatus/:_id`
* POST `/api/updatePassword/:_id`
> the query is "password"

Shelters
* GET `/api/getLocations`
* GET `/api/shelter/:_id`
* POST `/api/newShelters`
* POST `/api/updateCapacity/:_id`

> In addition to all these things,
> 1. An index.js file needs to be written to act as a **master router** and **handle authentication**. 
> 2. The database needs to be hosted on a server.


