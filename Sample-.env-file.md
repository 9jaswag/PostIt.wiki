This is a sample ```.env``` file required to run PostIT. The ```.env``` file should be located in your root directory and should contain the following:

```
  TOKEN_SECRET=SecretToken
  EMAIL_ADDRESS=email@email.com
  PASSWORD=emailpassword
  API_KEY=nexmo-api-key
  API_SECRET=nexmo-api-secret
  DATABASE_URL_TEST=test-database-url
  DATABASE_URL_DEV=development-database-url
  DATABASE_URL=production-database-url
```

* TOKEN_SECRET: The secret token for signing JWT token.
* EMAIL_ADDRESS: The email address which will be used to send the email notification to users.
* PASSWORD: The password to the email address provided above.
* API_KEY: Your Nexmo API key. You can find it on your Nexmo [dashboard](https://dashboard.nexmo.com/).
* API_SECRET: Your Nexmo API secret. This can also be found on your Nexmo dashboard and should not be shared with anyone.
* DATABASE_URL_TEST: Your test database URL
* DATABASE_URL_DEV: Your development database URL
* DATABASE_URL: Your production database URL