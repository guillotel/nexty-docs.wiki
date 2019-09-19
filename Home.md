Authentication
Navigation
Introduction
Introduction
For the most part of the NEXTY API, requests need to be authenticate by supplying an user_token, a thirdparty_token, a nexty_token or an access_token argument.

Get an authentication token
If you don't have an authentication token, you need to get one by requesting POST /auth/connect. For security reasons, this token has a limited lifetime (see expiration_time field provided by the response).

Refresh your authentication token
If your authentication token is still valid, you can get another by providing your current token. Simply request POST /auth/refresh.