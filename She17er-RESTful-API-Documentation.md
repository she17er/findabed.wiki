## Data Endpoints

Users
* GET `she17er.herokuapp.com/api/users/getUsers`
* POST `she17er.herokuapp.com/api/users/newUsers`
* GET `she17er.herokuapp.com/api/users/searchKeyword`
> the query is "keyword"
* GET `she17er.herokuapp.com/api/users/userStatus/:_id`
> it will return user.role 
* POST `/api/updatePassword/users/:_id`
> the body is "password"

Shelters
* GET `/api/shelter/getLocations`
* GET `/api/shelter/shelter/:_id`
* POST `/api/shelter/newShelters`
* POST `/api/shelter/updateCapacity/:_id`

> The Database is hosted on mLab
> The Database has been hosted on Heroku @ https://she17er.herokuapp.com/

