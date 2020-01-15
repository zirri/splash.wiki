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
* JWT payload: userId, fullName

## Valid API endpoints:

| ENDPOINT| METHOD| HEADER | REQUEST BODY|REPLY|
| --- | --- | --- | ------ | ------ |
| /api/user/ | GET | x-auth-token=<json_web_token> | | JSON {userId, email, fullName, location, noInHoushold} |
| /api/user/ | POST| | JSON {email, password, fullName, location, noInHoushold} | JSON {userId, email, password, fullName, location, noInHoushold} |
| /api/user/ (NOT IMPLEMENTED)| PUT |x-auth-token=<json_web_token>  | JSON with information on user to be updated | JSON with updated user  |
| /api/waterusage/all | GET |x-auth-token=<json_web_token>  | | JSON [{userId, room, source, meterId, timestamp, amount}] array with water consumption per user per room per source all time |
| /api/waterusage/thisweek | GET |x-auth-token=<json_web_token>  | | JSON [{userId, room, source, meterId, timestamp, amount}] array with water consumption per user per room per source since last monday|
| /api/waterusage/today | GET |x-auth-token=<json_web_token>  | | JSON [{userId, room, source, meterId, timestamp, amount}] array with water consumption per user per room per source today |
| /api/waterusage/metering/<meter_id> | POST | | JSON {amount, timestamp} | statuscode |
| /api/watermeters/ | GET | x-auth-token=<json_web_token>| | [{meterId, room, source, userId}] array of objects |
| /api/watermeters/ | POST | x-auth-token=<json_web_token>| JSON {meterId, timestamp, amount} | JSON { meterId, timestamp, amount } |
| /api/session | POST | | {email, password} | new token |
| /api/session | GET | x-auth-token=<json_web_token> | | reply are/are not authenticated (status 200 if ok)|
| /api/session (not implemented yet) | DELETE |x-auth-token=<json_web_token> | | |
| /api/facts/ | GET | x-auth-token=<json_web_token> | {id, fact, sourceDisplayName, sourceUrl}|

