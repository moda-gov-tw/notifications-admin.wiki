# Localization

## 翻譯流程

在提供給譯者所需的翻譯文檔字串前，需將程式碼中來源語系（英語）字串萃取出來（extract strings, extraction）。

alphagov/notifications-admin 的網頁架構是使用 flask 建立，可使用 Flask-Babel 來萃取字串轉出 POT 檔案。

* Flask: python 常用的網頁框架。 https://flask.palletsprojects.com/
* Flask-Babel: 為 Flask 的套件，與 Babel 整合在翻譯字串上使用。 https://python-babel.github.io/flask-babel/

### 框選翻譯字串

Flask-Babel 提供 `_` 函式可以使用，將需要翻譯的字串放入函式中。

框選前

```html
<div class="govuk-grid-column-three-quarters">
  {{ form.search(param_extensions={
      "label": {"text": "Find users by email, or by partial email"}
  })
}}
</div>

<p class="browse-list-hint">No users found.</p>
```

框選後

```html
<div class="govuk-grid-column-three-quarters">
  {{ form.search(param_extensions={
      "label": {"text": _("Find users by email, or by partial email")}
  })
}}
</div>

<p class="browse-list-hint">{{_('No users found.')}}</p>
```

部分翻譯字串會因為在地化或是上下文有所差異，在程式中框選字串時可以使用 pgettext 函式來標注上下文情境，在轉成 POT 時會分離出相同的 msgid 但不同的翻譯結果需求。

```html+jinja
{{pgettext('in table list', 'Name')}}
{{pgettext('at user profile', 'Name')}}
```

app/locales/zh_Hant_TW/LC_MESSAGES/messages.po

```po
msgctxt "in table list"
msgid "Name"
msgstr "名稱"

msgctxt "at user profile"
msgid "Name"
msgstr "姓名"
```

### POT 檔案建立

POT 檔為 portable object template，是轉換其他語系的基本參考範本，因為本專案主要來源語系為英語，因此會以英語為 POT 檔建立。

建立設定檔，讓 pybabel 知道如何與在哪裡取翻譯字串。

```
[python: **.py]
[jinja2: **.html]
keywords=_,pgettext
```

萃取翻譯字串並產生 messages.pot 檔案

```bash
pybabel extract -F babel.cfg -o messages.pot .
```

第一次建立各語系檔案時使用 init 來建立，正體中文語系代碼則使用 zh_Hant_TW。

```bash
pybabel init -l zh_hant_TW -d ./locales -i messages.pot
pybabel init -l en -d ./locales -i messages.pot
```

後續如有新增字串則可以使用以下指令完成新字串增修。

```bash
pybabel extract -F babel.cfg -o messages.pot .
pybabel update --no-fuzzy-matching -l zh_hant_TW -d ./locales -i messages.pot
pybabel update --no-fuzzy-matching -l en -d ./locales -i messages.pot
```

### 建立 Weblate 翻譯專案

在自行搭建的 weblate 中建立新的翻譯專案。

建立翻譯專案

* 專案名稱：GOV.UK Notify
* 專案網站：https://github.com/alphagov/notifications-admin
* 版本控制器：git
* 源始碼儲存庫：{請輸入建立的位置}
* 儲存庫分支：main
* 儲存庫推送 URL：{與源始碼儲存庫相同}
* 推送分支：main
* 檔案遮罩：app/locales/*/LC_MESSAGES/messages.po
* 語言篩選：^(?!(en)$).+$
* 來源語言：英語

建立完成後需展開正體中文的翻譯元件，按下建立新元件來完成。

### 推送與更新

在翻譯專案的管理 -> 儲存庫維護，可以進行版本控制，推送翻譯後的字串或是擷取新的待翻譯的字串。

    提交：將已翻譯好的字串建立新的提交。（git commit）
    更新：將在本地端的提交推送到遠端儲存庫。（git push）

### Peer Review 2 協作流程

本次專案翻譯流程進入到 Peer Review 2 階段時，會請校閱委員到建立的 Demo 網站作逐頁的檢查，針對網站整體一致性、內文前後文脈絡、按鈕功能或事件觸發時的文字作校閱。

如檢視到錯誤或是需要拆解翻譯字句時，會在本次專案作業用 Github Repo 建立修正 Issues，待請工程師作在地化程式架構上的修正，並持續與校閱委員確認是否符合預期的修正。

## Let’s Encrypt 建立

翻譯平台上的連線與資料傳遞都會經過 HTTPS 的方式溝通，憑證則使用免費和開放的憑證頒發機構 Let’s Encrypt。https://letsencrypt.org/zh-tw/

### nginx 設定

第一次建立憑證需先在 port 80 狀態下驗證網域所有權（範例）

```nginx
server {
	listen 80 default_server;
	listen [::]:80 default_server;
	root /var/www/html;
	server_name example.com www.example.com;
}
```

憑證取得後，調整 nginx 設定檔走 HTTPS Port 443 通道並強制轉址 HTTP 到 HTTPS 確保全程安全連線（範例）。

```nginx
server {
	listen 80 default_server;
	listen [::]:80 default_server;
	root /var/www/html;
	server_name  example.com www.example.com;

	listen 443 ssl; # managed by Certbot

	# RSA certificate
	ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem; # managed by Certbot
	ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem; # managed by Certbot

	include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot

	# Redirect non-https traffic to https
	if ($scheme != "https") {
    	return 301 https://$host$request_uri;
	} # managed by Certbot
}
```

由於憑證只有 90 天有效期限，但是在到期前 30 天可以進行憑證更新（renew），可以設定 cron job 來自動完成更新。（範例）

```cron
0 12 * * * /usr/bin/certbot renew --quiet
```