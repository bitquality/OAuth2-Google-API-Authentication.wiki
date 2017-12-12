**Welcome to the OAuth2-Google-API-Authentication wiki!**


OAuth is an open standard for access delegation, commonly used as a way for Internet users to grant websites or applications access to their information on other websites but without giving them the passwords.

This mechanism is used by companies such as Google, Facebook, Microsoft and Twitter to permit the users to share information about their accounts with third party applications or websites.

Generally, OAuth provides to clients a "secure delegated access" to server resources on behalf of a resource owner. It specifies a process for resource owners to authorize third-party access to their server resources without sharing their credentials. Designed specifically to work with Hypertext Transfer Protocol (HTTP), OAuth essentially allows access tokens to be issued to third-party clients by an authorization server, with the approval of the resource owner. The third party then uses the access token to access the protected resources hosted by the resource server.

1. Open and create google sheet

https://docs.google.com/spreadsheets/d/1bkAvy4Zi3UspexRci5oKuyfodLZwqCZTq7A1mZwR5oA/edit#gid=0

2. Open Developer portal of google and create project: https://console.developers.google.com/apis/dashboard?project=bitquality-188816

3. Enable your library to access from Library link in developer page.

Steps to Program:

1. Send a request to google authorization server with what you want to access along with Client Id and Client Access Id.

e.g.
`https://www.googleapis.com/auth/spreadsheets.readonly`

 `"client_id”:”abc123adfbadfmnb.apps.googleusercontent.com",`

      `"project_id":"project-11234”,`

      `"auth_uri":"https://accounts.google.com/o/oauth2/auth",`

      `"token_uri":"https://accounts.google.com/o/oauth2/token",`

      `"auth_provider_x509_cert_url":"https://www.googleapis.com/oauth2/v1/certs",`

      `"client_secret”:”5gfgdf4tfdgsdgf4hhhxvbv”, `


2.  User will be prompted with a login page. User will enter username and password to authorize access to the given scope and returns a code.


3. Send this code to the server and read accessToken and refreshToken.

4. Access Token is returned valid for approx an hour and then get refreshToken the token later after access Token expires.

5.https://www.youtube.com/watch?v=VWcTf4PLQ2E