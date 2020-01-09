# General info
* Git repo: https://github.com/zirri/splash
* Heroku: academy-splash
* Nettside: [https://academy-splash.herokuapp.com](https://academy-splash.herokuapp.com)
* Database: postgres (satt opp fra Heroku)

# API
* Requests which results in errors will return statuscode >=400 and an object with key 'error'. 
Example:
``fetch(`${API_URL}/user/aaaa => {"error":"Validation of user id failed: \"userid\" must be a number"}``

## Valid API endpoints:

| ENDPOINT| METHOD| HEADER | REQUEST BODY|REPLY|
| --- | --- | --- | --- | --- |
| /api/user/<user_id> | GET | | | JSON with information on spesific user |
| /api/user/ | POST| | JSON with information on new user | JSON with information and user_id new user  |
| /api/user/<user_id>  | PUT | | JSON with all information incl. updated information on user  | JSON with updated user  |
| /api/waterusage/user/<user_id> | GET | | | JSON with information on water consumption per user per room per source |
| /api/waterusage/metering/<meter_id> | POST | | JSON with water_meter_id, amount and timestamp | statuscode |
| /api/session | POST | | email, password | new token |
| /api/session | GET | x-auth-token=<json_web_token> | | reply are/are not authenticated |
| /api/session (not implemented yet) | DELETE | | | |
| /api/watermeters/user/<user_id> (not implemented yet) | | | |
| /api/facts/ (not implemented yet) | | | |

