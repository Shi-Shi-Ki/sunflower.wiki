### 参考資料と使ったものについて

* Laravel 7.0

* Laravel passport 9.3.2

[Laravel Passportの使い方まとめ by.Qiita](https://qiita.com/zaburo/items/65de44194a2e67b59061)

### インストール

```
$ composer require laravel/passport "9.3.2"

$ php artisan migrate
```
＊最新版だとエラーが出たのでバージョン指定してpassportをインストールしている。

＊Laravel6.x以降、"php artisann make:auth"コマンドはなくなっている。

### ソース修正

以下のソースを修正、基本的には参考資料を元にした。
試験導入で期待した通りに動いた時点の修正方法を記載。

* app/User.php
```
 use Illuminate\Notifications\Notifiable;
+use Laravel\Passport\HasApiTokens;
 
 class User extends Authenticatable
 {
     use Notifiable;
+    use HasApiTokens;
```

* config/auth.php
```
         'api' => [
-            'driver' => 'token',
+            'driver' => 'passport',
             'provider' => 'users',
```

* routes/api.php
```
-Route::group(['middleware' => ['api']], function() {
+Route::group(['middleware' => ['auth:api']], function() {
     // memos
     Route::resource('memos', 'Api\MemosController', ['except' => ['create','edit']]);
        Route::namespace('Api')->group(function() {
```
"auth:api"で囲まれた範囲はトークン認証必須扱いになる。

* app/Http/Middleware/Authenticate.php
```
     protected function redirectTo($request)
     {
-        if (! $request->expectsJson()) {
-            return route('login');
-        }
+        //if (! $request->expectsJson()) {
+        //    return route('login');
+        //}
     }
 }
```
未認証時のリダイレクトのハンドラーになる。

純粋なAPIではLoginページというものは用意しないので、ここでコメントアウトしないと"Route [login] not defined."というエラーが発生する。

そのため、ハンドリングは"app/Exceptions/Handler.php"で行う。

* app/Exceptions/Handler.php
```
+use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
+use Illuminate\Http\JsonResponse;
+use Illuminate\Auth\AuthenticationException;
 
 class Handler extends ExceptionHandler
 {
     public function render($request, Throwable $exception)
     {
-        return parent::render($request, $exception);
+        $status = 500;
+        $message = $exception->getMessage();
+        if ($exception instanceof AuthenticationException) {
+            // oauth error
+            $status = 401;
+        } else if ($this->isHttpException($exception)) {
+            // apis error
+            $status = $exception->getStatusCode();
+        }
+        return new JsonResponse([
+            'errors' => [
+                'message' => $message
+            ]
+        ], $status);
+        //return parent::render($request, $exception);
     }
```
未認証時のExceptionは"AuthenticationException"なので、ここで判定して401エラーを返すようにしている。

参考資料では"unauthenticated"をオーバーライドすることが書かれているが、Laravel5.7以降ではこの方法ではない模様。

[【Laravel】Laravel 5.7以降の未認証ユーザーのリダイレクト実装方法](https://blog.websandbag.com/entry/2019/06/12/211354)

### トークン発行について

初めにキーを発行する。（この例ではコンテナ内に入って実行している）
```
# php artisan passport:install
Encryption keys generated successfully.
Personal access client created successfully.
Client ID: 1
Client secret: xxxxxxxxxx
Password grant client created successfully.
Client ID: 2
Client secret: yyyyyyyyyy
```
"Personal access"はパスワード不要の開発用キー、"Password grant"は文字通りパスワード認証が必要なキーになる。

キーを発行すると、以下のテーブルに保存される。
```
oauth_clients
```

**パラメータに渡している"username"と"password"は、予めusersテーブルに登録済みであること。**

```
INSERT INTO `users` (`id`, `name`, `email`, `email_verified_at`, `password`, `remember_token`, `created_at`, `updated_at`) VALUES
(1, 'tester', 'tester01@tester.com', NOW(), '$2y$10$XOpROv3mvrPYgS5erPjzW.tuhHtJk4BG1Tw6S.NxfkUgFo2u6PH76', NULL, NOW(), NOW()),
(2, 'dummyuser', 'user2@test.com', NOW(), '$2y$10$XOpROv3mvrPYgS5erPjzW.tuhHtJk4BG1Tw6S.NxfkUgFo2u6PH76', NULL, NOW(), NOW())
;
```

"oauth"APIはインストール時に追加されるもので、トークン発行などはそこから行う。

トークン発行のリクエスト内容は以下の通り。
```
url: http://localhost/oauth/token
method: POST
parameter:
{
    "grant_type":"password",
    "client_id":"2",
    "client_secret":"yyyyyyyyyy",
    "username":"user2@test.com",
    "password":"testtest",
    "scope":"*"
}
```

以下のレスポンスが返ってくれば成功。

```
{
    "token_type": "Bearer",
    "expires_in": 31536000,
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiIyIiwianRpIjoiMjI4ZTljNTM1ZmQ5NGM0YTZkODhmNzBmNGYzN2Y4ZDYwMDYxODE0NjQzNzJlNTc5Yzc0MmJhMGI4OGFhNWM3NmExMDkxZGJhMTViOTgwNDIiLCJpYXQiOjE2MDQzODgxMjAsIm5iZiI6MTYwNDM4ODEyMCwiZXhwIjoxNjM1OTI0MTIwLCJzdWIiOiIyIiwic2NvcGVzIjpbIioiXX0.o3PPtVGYwxiDZCDbT9VZbZ5VV6OiIN2oFKeXN30711HNmoGOnM6t069lSgZZssTtE9KdfY4QQKS7ywGkV2f0LyjjaE9ls7LIhOlLPbikPbgegOQSibGJVSGduepknRBkQK_a5LUKZQbScM8oqh9cIVOmMRHxsUb9-UvBxY5DKegAzm1tVmVnfWl02YPh84WxzkAeVZEKpE-p5zLAtcCEmCQhu3FK6k5xiquV_7IjCwjx79dzc7zvVyS08Tl-QQIF5o99PL_aG0Z5xEG6_Fb6UB_e1X375iUZ63p1E2qguIKk0tv1Y-RivRKkV1Xmhbqmz9y7P41axmf7kOwvXfJQ0m_hBAexid0Q6fEQuA7A4rS4NVX4cF1DSFNt7iQekIvqbErxYHwkdeBLlVvbZYlMMUYqHpaTtDig6mJ0Nwy69vvO_nWCs7NmJi4sV7CL5RjSW_-eMyF0UWKP421QX2dhq2ZTaNJmI2GOYwrfGIGtzrj9lem1aPP0OiOVnRtccPlO85HJW3sVMEIMwGGgmqrSa7gKNQ0f-HzEQWbXVhCNhXIcY4S4iiahhkMu6DPp7VNyBNPJIerjO_jR8yU8Wx7YLGwNIlkq38EWn-UosztpIw8vrXd4Ac4g9LtHU5dSG9ZdlMlWVxQns1lS8LzLKoAmmkpXNrfBRAzAFu0ocgrvlRc",
    "refresh_token": "def50200047b9d5c1899d0e2d4d68606b0296d6eb2e9859d34985872885dabc2aa3f487b2f4b9bb2df55b7736de76b242d94c0f97aba32728ada84c4940972d51fd52b7f1fce19efe1041afc0d5d02128b28ec29c576893303d2917532bd5cab7fc71c1bc58083cc1bc4b8cc4d3c728b9e2c13abcf89fdea5f10578c1f39d41a209c747fad50b2e0f6002bdb8132ed8a882cd56b39794f4822668b137c3034cbf78c2a8e876dfd54d0f7ecc8914d134a28c474aec54d9a7d01b365199b9cabeae39e0226ca6eecd5e5f7a94cf0e2fa234a98264b3e16d69895220d84a815a62549311bf077a3bd11318405f03e3da45cab38ceac506a95a65459cfb2935ead7acb89f4a52862ed8f00c534333fe9771b092f2192ccfbb4db2e7c094c701564d74945679c5ca1d49833472c53b096fafae0876ad6740836bd2f3f6de79a70372fb82daed30cfac707fd4988d7a59b1dc220fa2f3c06ccf7ee2e8f8c2ade0aacfb9a3e5421"
}
```

### トークンを用いてAPIを実行

先ほど発行したアクセストークンを使ってAPIを実行する。

実行するAPIが"auth:api"内に定義されていること。（[参考](#ソース修正)）

Postmanでは以下のようにアクセストークンを設定をする。

```
Authorization
Type: OAuth 2.0
Access Token: (先ほどのレスポンスにある"access_token"と同値)
Header Prefix: Bearer
```
これでレスポンスが返ってくればOK!

### リフレッシュトークンを行う

先ほどトークン発行したURLと同じで、パラメータを変えることでトークンのリフレッシュを行える。

```
url: http://localhost/oauth/token
method: POST
parameter:
{
    "grant_type":"refresh_token",
    "client_id":"2",
    "client_secret":"yyyyyyyyyy",
    "scope":"*"
    "refresh_token":(トークン発行APIのレスポンスに含まれる"refresh_token")
}
```

実行後は前のアクセストークンは使えなくなり、レスポンスの新しいトークンでアクセスできるようになる。

Postmanならスクリプトを組んでおくと再設定の面倒がなくなる。

```
var jsonData = JSON.parse(responseBody);
pm.collectionVariables.set("accessToken", jsonData.access_token);
pm.collectionVariables.set("refreshToken", jsonData.refresh_token);
```

### ユーザの追加について

シークレットキーは共通なので、usersテーブルにレコードを追加してリクエストを投げればOK

```
INSERT INTO `users` (`id`, `name`, `email`, `email_verified_at`, `password`, `remember_token`, `created_at`, `updated_at`) VALUES
(3, 'tester3', 'user3@test.com', NOW(), '$2y$10$XOpROv3mvrPYgS5erPjzW.tuhHtJk4BG1Tw6S.NxfkUgFo2u6PH76', null, NOW(), NOW())
;
```

```
url: http://localhost/oauth/token
method: POST
parameter:
{
    "grant_type":"password",
    "client_id":"2",
    "client_secret":"yyyyyyyyyy",
    "username":"user3@test.com",
    "password":"testtest",
    "scope":"*"
}
```