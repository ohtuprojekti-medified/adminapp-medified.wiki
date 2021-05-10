## Authentication

The service uses [Amazon Cognito](https://aws.amazon.com/cognito/) for authenticating HTTP requests. All endpoints require authentication. User role is read from aws-token in backend.

## API endpoints

| Endpoint        | Method | Description                       |
|-----------------|--------|-----------------------------------|
| /api/caregivers | GET    | Returns the number of caregivers. |
| /api/users      | GET    | Returns the number of users.      |
| /api/newusers  | GET    | Returns new app users within last week. |
| /api/cumulative | GET   | Returns all new users, cumulative, week by week. |
| /api/activeusers | GET   | Returns all active users |
| /api/organisations | GET | Returns all organisations. (returns null for non-admin users) |
| /api/activitytoday | GET | Returns user activities today. |
| /api/retention | GET | Returns retention rate / usage periods |
| /api/avgretention | GET | average retention rate |
| /api/weeklyvalues | GET | Returns weekly mood values|
| /api/weeklyimprovement | GET | Returns weekly mood improvement |
| /api/totalimprovement | GET | Returns total mood improvement |
| /api/ping | GET | Returns secure ping |