- POST /auth/login - log in to your account, receiving a session token
  - body: { username: String, password: String }
  - responses:
    - 200 { message: String, token: String }
    - 400 { error: String }

- POST /auth/logout - log out of your account, giving up your session token
  - body: { token: String }
  - responses:
    - 200 { message: String }
    - 400 { error: String }

- POST /auth/account - create a new account, receiving a session token
  - body: { username: String, password: String }
  - responses:
    - 201 { message: String, token: String }
    - 400 { error: String }

- DELETE /auth/account - delete an account, giving up the session token
  - body: { token: String, password: String }
  - responses:
    - 200 { message: String }
    - 400 { error: String }