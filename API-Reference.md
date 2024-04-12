* `GET` [/api/health](https://github.com/SupaschaiPh/Norwor/blob/main/server/api/health.ts)
  * payload
    `-`
  * Response
    ```json
    {
      "status": 200,
      "mss": "ok"
    }
    ```

* `GET` [/api/signin](https://github.com/SupaschaiPh/Norwor/blob/main/server/api/signin.ts)
  * payload
    ```ts
    {
      "username": String, //บังคับ
      "password": String
    }
    ```
  * Response
    ```ts
    {
      "status": 200 | 400 | 404,
      "mss": "found user" | "not found user" | "fail : ****"
    }
    ```