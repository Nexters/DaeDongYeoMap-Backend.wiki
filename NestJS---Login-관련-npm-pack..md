### Use Passport with NestJS

```bash
$ npm i passport @nestjs/passport passport-jwt jwks-rsa
```

- [`passport`](https://www.npmjs.com/package/passport): Express-compatible authentication middleware for Node.js.
- [`@nestjs/passport`](https://www.npmjs.com/package/@nestjs/passport): The Passport utility module for Nest.
- [`passport-jwt`](https://www.npmjs.com/package/passport-jwt): Passport Strategy for authenticating with a JSON Web Token (JWT).
- [`jwks-rsa`](https://www.npmjs.com/package/jwks-rsa): A library to retrieve RSA signing keys from a JWKS (JSON Web Key Set) endpoint.



### Login with Google in Nest JS

```bash
$ npm install --save @nestjs/passport passport passport-google-oauth20 dotenv
$ npm install -D @types/passport-google-oauth20
```



------

- `Query` — for querying data (`SELECT` operations)
- `Mutation` — for creating new and updating/deleting existing data (`INSERT`, `UPDATE`, `DELETE`)