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

"oauth"APIはインストール時に追加されるもので、トークン発行などはそこから行う。

**なお、パラメータに渡している"username"と"password"は、予めusersテーブルに登録済みであること。**

```
INSERT INTO `users` (`id`, `name`, `email`, `email_verified_at`, `password`, `remember_token`, `created_at`, `updated_at`) VALUES
(1, 'tester', 'tester01@tester.com', '2020-05-24 16:40:23', '$2y$10$XOpROv3mvrPYgS5erPjzW.tuhHtJk4BG1Tw6S.NxfkUgFo2u6PH76', 'dummytoken', '2020-05-24 16:40:23', '2020-05-24 16:40:23'),
(2, 'dummyuser', 'user2@test.com', '2020-11-02 07:01:04', '$2y$10$XOpROv3mvrPYgS5erPjzW.tuhHtJk4BG1Tw6S.NxfkUgFo2u6PH76', 'testtoken', '2020-11-02 07:01:04', '2020-11-02 07:01:04');
```

リクエスト内容は以下の通り。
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
