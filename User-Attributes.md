Each user stored and retrieved by Thunder will have the following attributes.

## Exposed Attributes
- `email` The email for the user, represented as a string. This is always required, as it is the unique identifier for a user.

- `password` The user's password as a string. This is always required, and will always be passed around as a hashed version of the actual password. The only time the password should be plain text is when the user types it in right before it gets hashed.

- `dropboxAccessToken` A string representing the access token for the user's Dropbox account. This can be null if the user has not authorized the client application to use their Dropbox account.

- `facebookAccessToken` A string representing the access token for the user's Facebook account. This can be null if the user has not authorized the client application to use their Facebook account.

- `twitterAccessToken` A string representing the the access token for the user's Twitter account. This can be null if the user has not authorized the client application to use their Twitter account.

- `twitterAccessSecret` A string representing the access secret for the user's Twitter account. Twitter requires both the access token and the access secret when making API calls on the user's behalf. This can be null if the user has not authorized the client application to use their Twitter account.

## Extra Attributes
In addition, Thunder stores metadata informational attributes about each user.

- `id` A unique identifier for the user. This will be created when the new user is created, and never updated after that.

- `version` A unique string that determines the current version of the user. This is used to verify updates to a user, in the case where two updates to the same user happen simultaneously.

- `creation_time` A long representing the time that this user was created in the database.

- `update_time` A long representing the time that this user was last updated in the database.