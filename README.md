# Python & FastAPI 速習ロードマップ

Java経験者がPythonとWebフレームワークFastAPIを最速で学び、簡単なWebアプリケーションを構築するための学習リポジトリです。

## 🎯 このプロジェクトの目的

バックエンド開発に必要な以下のサイクルを実践的に学びます。
- Pythonの基本的なデータ構造を理解する。
- FastAPIでAPIサーバーを構築する。
- GET/POSTリクエストを処理する。
- Jinja2テンプレートエンジンを使い、動的にHTMLを生成する。

---

## 🚀 セットアップと実行方法

1.  **リポジトリをクローン**
    ```bash
    git clone <このリポジトリのURL>
    cd <リポジトリ名>
    ```

2.  **仮想環境の作成と有効化**
    ```bash
    # 仮想環境を作成
    python -m venv .venv
    # 仮想環境を有効化 (Windows)
    .venv\Scripts\activate
    # 仮想環境を有効化 (macOS/Linux)
    source .venv/bin/activate
    ```

3.  **依存ライブラリのインストール**
    ```bash
    pip install -r requirements.txt
    ```

4.  **アプリケーションの実行**
    ```bash
    python main.py
    ```

5.  **ブラウザでアクセス**
    Webブラウザを開き、 `http://127.0.0.1:8000` にアクセスしてください。

---

## 📚 学習ステップの概要

このプロジェクトは、以下のステップで構成されています。詳細はソースコード内のコメントも参照してください。

### Step 1: Pythonのデータ構造
FastAPIで多用するJSON形式と親和性の高い、Pythonの**辞書(dict)**と**リスト(list)**の扱いに慣れます。

### Step 2: FastAPI入門 & Step 3: API通信
FastAPIで最もシンプルなAPIサーバーを起動し、`/api/users` というエンドポイントからJSONデータを返す方法を学びました。CORSの設定もここで行います。

### Step 4: テンプレートエンジン
Jinja2を使い、PythonのデータをHTMLテンプレートに埋め込んで、サーバーサイドで動的なWebページを生成する方法を学びました。

### Step 5: 実践プロジェクト（簡易掲示板）
GET（ページ表示）とPOST（データ送信）の両方を処理する、インタラクティブな掲示板アプリケーションを構築しました。これにより、Webアプリケーションの基本的なデータフローを完結させています。
