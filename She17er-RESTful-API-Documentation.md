## Data Endpoints

Users
* GET `https://she17er.herokuapp.com/api/users/getUsers`
* POST `https://she17er.herokuapp.com/api/users/newUsers`
> password should be encrypted. 
> check this https://www.npmjs.com/package/bcrypt
* GET `https://she17er.herokuapp.com/api/users/searchKeyword`
> the query is "keyword"
* POST `https://she17er.herokuapp.com/api/users/login`
> the req.body is username and password
* POST `https://she17er.herokuapp.com/api/updatePassword/users/:_id`
> the body is "password"
* POST `https://she17er.herokuapp.com/api/users/getUserName`
> the body is "username"


Shelters
* GET `https://she17er.herokuapp.com/api/shelter/getLocations`
* GET `https://she17er.herokuapp.com/api/shelter/shelter/:_id`
* POST `https://she17er.herokuapp.com/api/shelter/newShelters`
* POST `https://she17er.herokuapp.com/api/shelter/updateCapacity/:_id`
* GET `https://she17er.herokuapp.com/api/shelter/getShelters`

> The Database is hosted on mLab
> The Database has been hosted on Heroku @ https://she17er.herokuapp.com/

