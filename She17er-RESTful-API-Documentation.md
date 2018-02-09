## Data Endpoints

Users
* GET `/api/getUsers`
* POST `/api/newUsers`
* GET `/api/searchKeyword`
> the query is "keyword"
* GET `/api/userStatus/:_id`
> it will return user.role 
* POST `/api/updatePassword/:_id`
> the body is "password"

Shelters
* GET `/api/getLocations`
* GET `/api/shelter/:_id`
* POST `/api/newShelters`
* POST `/api/updateCapacity/:_id`

> The Database is hosted on mLab
> The Database has been hosted on Heroku @ https://she17er.herokuapp.com/

