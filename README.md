# PAS_django

Django 4.2 プロジェクト (apps: `accounts`, `homepage`, `system_main`) をローカルで素早く起動するための手順まとめです。

## クイックスタート

```bash
# 1. 仮想環境
python3.11 -m venv .venv
source .venv/bin/activate

# 2. 依存関係
pip install --upgrade pip
pip install -r requirements.txt

# 3. 開発用環境変数 (SQLite & DEBUG)
export LOCAL_DEV=1
export DJANGO_DEBUG=1
# OpenAI 機能を使うなら (任意)
# export OPENAI_API_KEY="sk-xxxx"

# 4. マイグレーション
python manage.py migrate

# 5. 管理ユーザー (必要なら)
python manage.py createsuperuser

# 6. 開発サーバ
python manage.py runserver
# => http://127.0.0.1:8000/
```

## 環境要件

- Python 3.11.x (`runtime.txt` は 3.11.8)
- pip / virtualenv
- (本番相当で MySQL を使う場合) MySQL クライアントライブラリ

## データベース構成

`settings.py` には以下の優先順位があります:

1. `LOCAL_DEV` 環境変数が定義されている場合: SQLite (`db.sqlite3`).
2. `JAWSDB_TEAL_URL` が存在する場合: その URL から MySQL 設定を `dj_database_url` で生成し SSL オプション付与。
3. それ以外: ハードコードされた MySQL (JawsDB) 設定。

開発では MySQL を用意せず `export LOCAL_DEV=1` で SQLite を推奨。

### MySQL をローカルで使いたい場合 (任意)

```bash
# 例: JAWSDB 接続文字列を使う
export JAWSDB_TEAL_URL="mysql://USER:PASSWORD@HOST:3306/DBNAME"
unset LOCAL_DEV  # SQLite を無効化
python manage.py migrate
```

## OpenAI 連携 (`system_main/API_OpenAI.py`)

- `OPENAI_API_KEY` を設定すると Chat Completions API を使用。
- 未設定で該当機能を叩くと認証エラーになります。

例 (.env に記述し direnv などで読み込むことを推奨):

```
OPENAI_API_KEY=sk-xxxx
DJANGO_DEBUG=1
LOCAL_DEV=1
```

`.env` を Git 追跡から除外するには `.gitignore` に追記してください。

## 静的ファイル

- 開発: `STATICFILES_DIRS` の `static/` をそのまま参照。
- 本番 (例: Heroku 等): `python manage.py collectstatic` 実行で `staticfiles/` へ収集し、`whitenoise` が配信。

収集テスト:

```bash
python manage.py collectstatic --noinput
```

## Gunicorn での起動 (本番風テスト)

```bash
gunicorn PAS_django.wsgi:application --bind 0.0.0.0:8000
```

`Procfile` では `web: gunicorn PAS_django.wsgi` を指定。

## 管理画面

- URL: `http://127.0.0.1:8000/admin/`
- 先に `createsuperuser` で作成。

## 動作確認コマンド

```bash
python manage.py check
python manage.py shell -c "from django.contrib.auth import get_user_model; print(get_user_model().objects.count())"
```

## トラブルシュート

| 症状                   | 原因/対処                                                                               |
| ---------------------- | --------------------------------------------------------------------------------------- |
| mysqlclient ビルド失敗 | `LOCAL_DEV=1` で SQLite を使う or MySQL ヘッダを Homebrew で導入 (`brew install mysql`) |
| OpenAI 認証エラー      | `echo $OPENAI_API_KEY` を確認し再設定                                                   |
| 変更が反映されない     | サーバ再起動 / DEBUG=1 を確認                                                           |
| SSL 関連エラー (MySQL) | `global-bundle.pem` パスが正しいか確認                                                  |

## セキュリティ / 運用メモ

- `SECRET_KEY` は環境変数化推奨 (例: `export DJANGO_SECRET_KEY=...` にし `settings.py` 側で読む)。
- 本番では `ALLOWED_HOSTS` を絞る。
- OpenAI キーは共有リポジトリに置かない。

## 今後の改善候補

- `.env` 読み込み用に `python-dotenv` 導入
- `docker-compose` で MySQL + App のローカル再現
- GitHub Actions で CI (migrate + run check)

---

何か追加したい項目があれば Issue / PR で提案してください。
