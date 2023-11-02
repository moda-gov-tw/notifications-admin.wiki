# GOV.UK Notify

本次專案需要翻譯的軟體為 `alphagov/notifications-admin`，但因為還需要搭配 `alphagov/notifications-api` 才可以在測試流程中運作，因此需要同時建立兩個專案才可以使用。

## alphagov/notifications-api

使用 git 下載專案到本地端。

```bash
git clone git@github.com:alphagov/notifications-api.git
cd notifications-api
```

建立環境設定檔

```bash
echo "
export NOTIFY_ENVIRONMENT='development'

export MMG_API_KEY='MMG_API_KEY'
export FIRETEXT_API_KEY='FIRETEXT_ACTUAL_KEY'
export NOTIFICATION_QUEUE_PREFIX='local_dev_'

export FLASK_APP=application.py
export FLASK_ENV=development
export WERKZEUG_DEBUG_PIN=off
"> environment.sh
```

使用 docker container 建立一個測試用 Postgres 資料庫

```bash
docker run -it --rm --name=notifications_api_db \
                    -e POSTGRES_HOST_AUTH_METHOD=trust \
                    -e POSTGRES_USER=ubuntu \
                    -e POSTGRES_DB=notification_api \
                    -p 127.0.0.1:5432:5432 \
                    postgres:alpine
```

初始化與建立本地端的 notifications-api

```bash
make bootstrap
make run-flask
```

## alphagov/notifications-admin

建立本專案需要翻譯的 notifications-admin，使用 git 下載專案到本地端。

```bash
git clone [git@github.com](mailto:git@github.com):alphagov/notifications-admin.git
cd notifications-admin
```

建立環境設定檔

```bash
echo "
export NOTIFY_ENVIRONMENT='development'
export FLASK_APP=application.py
export FLASK_ENV=development
export WERKZEUG_DEBUG_PIN=off
"> environment.sh
```

初始化本地端

```bash
make bootstrap
make run-flask
```

登入並註冊帳號，登入到 127.0.0.1:6012，在註冊帳號頁面輸入以下資訊。

```plain
全名：Test 01
電子郵件地址：test01@digital.cabinet-office.gov.uk
手機號碼：+4407777666666
密碼：{請自行設定}
```

修正部分原始碼方便測試帳號使用。使用 git apply 接受修正以下程式碼。

```diff
diff --git a/app/main/views/sign_in.py b/app/main/views/sign_in.py
index e105cc2fa..756e12d81 100644
--- a/app/main/views/sign_in.py
+++ b/app/main/views/sign_in.py
@@ -42,15 +42,16 @@ def sign_in():
         	if user.state == "pending":
             	return redirect(url_for("main.resend_email_verification", next=redirect_url))
 
+        	lost = _("You cannot accept an invite for another person.")
         	if user.is_active:
-            	if session.get("invited_user_id"):
-                	invited_user = InvitedUser.from_session()
-                	if user.email_address.lower() != invited_user.email_address.lower():
-                    	flash(_("You cannot accept an invite for another person."))
-                    	session.pop("invited_user_id", None)
-                    	abort(403)
-                	else:
-                    	invited_user.accept_invite()
+            	# if session.get("invited_user_id"):
+            	#	invited_user = InvitedUser.from_session()
+            	#	if user.email_address.lower() != invited_user.email_address.lower():
+            	#    	flash(_("You cannot accept an invite for another person."))
+            	#    	session.pop("invited_user_id", None)
+            	#    	abort(403)
+            	#	else:
+            	#    	invited_user.accept_invite()
 
             	user.send_login_code()
 
diff --git a/app/main/views/two_factor.py b/app/main/views/two_factor.py
index b6a094cd0..2c6ba3611 100644
--- a/app/main/views/two_factor.py
+++ b/app/main/views/two_factor.py
@@ -72,17 +72,19 @@ def two_factor_sms():
 	user = User.from_id(user_id)
 
 	def _check_code(code):
-    	return user_api_client.check_verify_code(user_id, code, "sms")
+    	#return user_api_client.check_verify_code(user_id, code, "sms")
+    	return True, ''
 
 	form = TwoFactorForm(_check_code)
 	redirect_url = request.args.get("next")
 
 	if form.validate_on_submit():
-    	if email_needs_revalidating(user):
-        	user_api_client.send_verify_code(user.id, "email", None, redirect_url)
-        	return redirect(url_for(".revalidate_email_sent", next=redirect_url))
-    	else:
-        	return log_in_user(user_id)
+    	return log_in_user(user_id)
+    	#if email_needs_revalidating(user):
+    	#	user_api_client.send_verify_code(user.id, "email", None, redirect_url)
+    	#	return redirect(url_for(".revalidate_email_sent", next=redirect_url))
+    	#else:
+    	#	return log_in_user(user_id)
 
 	return render_template("views/two-factor-sms.html", form=form, redirect_url=redirect_url)
 
diff --git a/app/models/user.py b/app/models/user.py
index d40f38ccb..f12bb1ece 100644
--- a/app/models/user.py
+++ b/app/models/user.py
@@ -162,10 +162,11 @@ class User(BaseUser, UserMixin):
     	session["user_id"] = self.id
 
 	def send_login_code(self):
-    	if self.email_auth:
-        	user_api_client.send_verify_code(self.id, "email", None, request.args.get("next"))
-    	if self.sms_auth:
-        	user_api_client.send_verify_code(self.id, "sms", self.mobile_number)
+    	return None
+    	#if self.email_auth:
+    	#	user_api_client.send_verify_code(self.id, "email", None, request.args.get("next"))
+    	#if self.sms_auth:
+    	#	user_api_client.send_verify_code(self.id, "sms", self.mobile_number)
 
 	def sign_out(self):
     	session.clear()
```

修改 notifications-api 資料庫中 test01 帳號權限，啟用一個臨時的 container 與資料庫連線。

```bash
docker run -it --rm --link notifications_api_db alpine:3.16.3 sh
```

在臨時的 container 內安裝與連線 postgresql。

```bash
apk update; apk add  postgresql14-client
psql -h notifications_api_db -U ubuntu notification_api
```

更新指令

```sql
update users set platform_admin = true where email_address = 'test01@digital.cabinet-office.gov.uk';
update users set state = 'active' where email_address = 'test01@digital.cabinet-office.gov.uk';
```

回到 notifications-admin 頁面登入。

```plain
帳號：test01@digital.cabinet-office.gov.uk
密碼：{輸入自行設定}
```

簡訊驗證碼請輸入：`12345`（長度五任意字串即可），後即可登入。