This is a sample database configuration file required to run PostIT. The file is located in ```server/config/config.js```. It contains the following:

```
require('dotenv').config();

module.exports = {
  production: {
    use_env_variable: 'DATABASE_URL',
    dialect: 'postgres'
  },
  test: {
    use_env_variable: 'DATABASE_URL_TEST',
    dialect: 'postgres'
  },
  development: {
    username: 'databasr-user',
    password: 'database-password',
    database: 'database-name',
    host: '127.0.0.1',
    port: 5432,
    dialect: 'postgres'
  }
};
```
Ensure to replace the credentials in the file with the accurate yours.