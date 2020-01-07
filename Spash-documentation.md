# General info
* Git repo: https://github.com/zirri/splash
* Heroku: academy-splash
* Nettside: [link til app page](https://academy-splash.herokuapp.com)
* Database: postgres (satt opp fra Heroku)

# API
* 
## Valid API endpoints:
* /api/user/<user_id> 
    method: GET 
    reply: JSON with information on spesific user 
* /api/user
    method: POST
    body: JSON with information on new user 
    reply: JSON with information and user_id new user 
* /api/user/<user_id> PUT
    method: PUT
    body: JSON with all information incl. updated information on user 
    reply: JSON with updated user 
* /api/waterusage/user/<user_id>
    method: GET 
    reply: JSON with information on water consumption per user per room per source
* /api/waterusage/user/<user_id>
    method: POST
    body: JSON with water_meter_id, amount and timestamp
    reply: statuscode
* /api/session - not implemented yet
