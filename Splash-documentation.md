# General info
* Git repo: https://github.com/zirri/splash
* Heroku: academy-splash
* Nettside: [https://academy-splash.herokuapp.com](https://academy-splash.herokuapp.com)
* Database: postgres (satt opp fra Heroku)
* Testing framwork: JEST

# API
* Requests which results in errors will return statuscode >=400 and an object with key 'error'. 
Example:
``fetch(`${API_URL}/user/aaaa => {"error":"Validation of user id failed: \"userid\" must be a number"}``

## Valid API endpoints:

| ENDPOINT| METHOD| HEADER | REQUEST BODY|REPLY|
| --- | --- | --- | --- | --- |
| /api/user/ | GET | x-auth-token=<json_web_token> | | JSON with information on spesific user |
| /api/user/ | POST| | JSON with information on new user | JSON WEB TOKEN |
| /api/user/ | PUT |x-auth-token=<json_web_token>  | JSON with information on user to be updated | JSON with updated user  |
| /api/waterusage/all | GET |x-auth-token=<json_web_token>  | | JSON with information on water consumption per user per room per source all time |
| /api/waterusage/thisweek | GET |x-auth-token=<json_web_token>  | | JSON with information on water consumption per user per room per source this week |
| /api/waterusage/today | GET |x-auth-token=<json_web_token>  | | JSON with information on water consumption per user per room per source today |
| /api/waterusage/metering/<meter_id> | POST | | JSON with water_meter_id, amount and timestamp | statuscode |
| /api/watermeters/ (not implemented yet) | GET | x-auth-token=<json_web_token>| JSON with all watermeters for user |
| /api/watermeters/ (not implemented yet) | POST | x-auth-token=<json_web_token>| Connect watermeter to user/room/source |
| /api/session | POST | | email, password | new token |
| /api/session | GET | x-auth-token=<json_web_token> | | reply are/are not authenticated |
| /api/session (not implemented yet) | DELETE |x-auth-token=<json_web_token> | | |
| /api/facts/ (not implemented yet) | GET | x-auth-token=<json_web_token> | |

