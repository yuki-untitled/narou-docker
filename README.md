# narou.rb Docker イメージ (公式版ベース・カスタムビルド)

「小説家になろう」の小説をダウンロード・変換するツール narou.rb の Docker イメージです。

公式 [whiteleaf7/narou](https://github.com/whiteleaf7/narou) をベースにビルドしています。

> 技術的な方針（narou.rb の入手元、パッチの適用要否など）は [docs/spec/official-narou-policy.md](docs/spec/official-narou-policy.md) を参照してください。

## 概要

セルフホスティング環境での運用を想定し、公式 narou.rb（[whiteleaf7/narou](https://github.com/whiteleaf7/narou), rubygems.org 配信の最新リリース）をそのまま利用したカスタムビルド版です。

> **謝辞**: narou.rb を開発された [whiteleaf7](https://github.com/whiteleaf7) 氏、改造版 AozoraEpub3 を開発された [kyukyunyorituryo](https://github.com/kyukyunyorituryo) 氏に深く感謝いたします。

## 特徴

- **Ruby 3.4** - 3.4系の最新パッチバージョンを自動取得
- **Oracle JDK 25（LTS）** - 現行の LTS 版 JDK を利用
- **[改造版 AozoraEpub3](https://github.com/kyukyunyorituryo/AozoraEpub3) 最新版** - GitHub から最新リリースを自動取得
- **公式 narou.rb** - rubygems.org から `gem install narou` で最新リリースを取得
  - WebSocket のポートは `server-port + 1` が自動的に使われる仕様のため、http で使う分には追加のパッチは不要（詳細は [docs/spec/official-narou-policy.md](docs/spec/official-narou-policy.md)）
- **https のリバースプロキシ対応** - https で開いたときだけ、WebSocket を同じホストの `/ws` に `wss://` でつなぐ（[リバースプロキシ（https）で使う](#リバースプロキシhttpsで使う)）
- **サイト構造変更への自動追従** - 本家未マージの [PR #456](https://github.com/whiteleaf7/narou/pull/456)（小説家になろう・ハーメルン・カクヨム・暁等のページ構造修正）をビルド時に最新差分で取得・適用
- **Linux/Docker 環境の403 Forbidden対策** - Rumia 版の `wget` ベース取得方式（MIT License）を移植し、User-Agent反映・ハーメルン403問題を解消
- **サイトごとのダウンロード間隔**（[PR #458](https://github.com/whiteleaf7/narou/pull/458)）- `narou s download.interval-by-domain=ncode.syosetu.com=4.0` のように、サイトごとに各話の待ち時間を決められる
- **分けて変換したときの章見出しの修正**（[PR #454](https://github.com/whiteleaf7/narou/pull/454) を元に直したもの）- `slice_size` で分けた 2 冊目以降にも、章見出しが出る
- **kindlegen 統合** - Kindle (MOBI) 形式への変換対応

> **注意**: narou.rb 本体は [whiteleaf7/narou](https://github.com/whiteleaf7/narou)（公式・rubygems.org 配信版）を使用しています。gem リリース自体は更新が止まっていますが、サイト構造変更への追従とLinux環境の403対策はこのリポジトリで別途対応しています（詳細は [docs/spec/official-narou-policy.md](docs/spec/official-narou-policy.md)）。

## 構成

```
narou-docker/
├── dockerfile                        # イメージ定義
├── docker-compose.yml                # 起動設定
├── init.sh                           # 初期化スクリプト
├── overlay/                          # narou.rb本体に上書き・書き換えするファイル（403対策、https の WebSocket 対応、未マージの PR のパッチ）
├── docs/spec/official-narou-policy.md # narou.rb の入手元とパッチの方針（仕様）
├── LICENSE                           # MIT License
└── README.md                         # このファイル
```

## 使用方法

### 基本的な使い方

```bash
# ビルド
docker compose build

# 起動（バックグラウンド）
docker compose up -d

# 停止
docker compose down
```

### アクセス

ブラウザで http://localhost:9200 にアクセス

### リバースプロキシ（https）で使う

IP アドレスとポートを覚えずに、`https://narou.example.com` のような名前で開くこともできます。https で開いたときは、ブラウザが WebSocket を同じホストの `/ws` に `wss://` でつなぐので、リバースプロキシで `/ws` をコンテナの 33001 へ、それ以外を 33000 へ中継します（`/ws` は `/` に書き換えて渡す）。http（`http://<IP>:9200`）で開いたときは、これまでどおり 9201 につながります。

Caddy の例（リバースプロキシとコンテナが同じ Docker ネットワークにいる場合）:

```
narou.example.com {
	handle /ws {
		uri strip_prefix /ws
		reverse_proxy narou:33001
	}
	handle {
		reverse_proxy narou:33000 {
			flush_interval -1
		}
	}
}
```

- Web UI には認証が無いので、インターネットには公開せず、家の中や VPN（Tailscale など）の内側だけで使ってください
- 変更前のイメージの JS がブラウザに残っていると、作品一覧が出ないことがあります。強制再読み込みしてください

### PR #456 の最新の差分を取り込む

サイト構造変更への追従（PR #456）は、ビルドのときに最新の差分を取ってきます。ただし Docker はその結果をキャッシュするので、普通に `docker compose build` しても取り直しません。PR #456 が更新されたら（例: ハーメルンの目次の修正）、次のようにビルドし直します。

```bash
docker compose build --build-arg PR456_REF=$(date +%Y%m%d)
docker compose up -d
```

### 定期実行（cron など）

起動中のコンテナで `narou update` を定期実行する場合は、`-T` を付けたうえで標準入力を `/dev/null` にしてください。

```bash
docker compose exec -T narou narou update </dev/null
```

narou.rb は標準入力が端末でないとき、パイプで作品 ID の一覧が渡されたとみなして入力を待ちます。`-T` だけで標準入力を閉じないと、何も表示されないまま止まることがあります。

### 表紙を付ける（narou-cover）

[narou-cover](https://github.com/yuki-untitled/narou-cover) を一緒に動かすと、小説に書籍版の書影で表紙を付けられます。表紙を選ぶと、小説のフォルダに `cover.jpg` を置いて変換し直すので、EPUB・Kindle（MOBI）に表紙が入ります。

- Google Books（API キー）・Open Library・openBD から書影を探す。ブラウザで見つけた画像を貼り付けて使うこともできる
- 番外編に本編の表紙を使う、巻数の順に並べる、作者の名前の変更などで重なった作品の一覧、なども
- narou の Web UI の変換の API を使うので、Docker のソケットは渡さない

narou-cover は、この narou と同じ Docker ネットワークに入って `http://narou:33000` につなぎ、このフォルダ（小説データのある場所）を読み書きします。narou-cover の `.env` は次のようにします（このリポジトリを `narou-docker` というフォルダに clone した場合）。

```sh
NAROU_DIR=/path/to/narou-docker      # このフォルダ（.narou と 小説データ がある場所）
NAROU_NETWORK=narou-docker_default   # <このフォルダの名前>_default
NAROU_URL=http://narou:33000
```

詳しくは [narou-cover の README](https://github.com/yuki-untitled/narou-cover) を見てください。

## 設定

### ポート

| ポート | 用途 |
|--------|------|
| 9200 | Web UI |
| 9201 | WebSocket（server-port + 1 が自動的に使われる） |

### ボリューム

カレントディレクトリが `/home/narou/novel` にマウントされます。
小説データ、設定ファイル（`.narou`, `.narousetting`）はここに保存されます。

### UID/GID のカスタマイズ

デフォルトは `1000:1000` です。変更する場合は `docker-compose.yml` を編集：

```yaml
args:
  UID: 1001
  GID: 1001
```

## TrueNAS Scale での使用

### 1. Docker Hub へのプッシュ（推奨）

```bash
docker tag narou:official your-username/narou:official
docker push your-username/narou:official
```

### 2. Custom Apps での設定

- **Image**: `your-username/narou:official`
- **Port Forwarding**:
  - Host: 9200 → Container: 33000
  - Host: 9201 → Container: 33001
- **Storage**: Host Path を指定（小説データの保存先）

## トラブルシューティング

### 権限エラー

```bash
docker compose down
sudo rm -rf .narou .narousetting
docker compose up
```

### 403 Forbidden エラー

このリポジトリでは Rumia 版と同様の `wget` ベース取得方式を導入済みのため、Linux/Docker 環境特有の403エラーは解消されているはずです。それでも発生する場合はサイト側のアクセス制限の可能性があるため、Web UI の設定からダウンロード間隔を長くしてください。

### kindlegen について

**重要**: kindlegen は Amazon が配布を終了しています。

現在は **Web Archive** から取得していますが、以下のリスクがあります：

- Web Archive のポリシー変更によりアクセス不可になる可能性
- 将来的にビルドが失敗する可能性

**ビルドが失敗した場合の対応**:
- EPUB 形式のみでの利用を検討してください
- Kindle への転送は、Kindle の「Send to Kindle」機能で EPUB を直接送信できます（最近の Kindle は EPUB をサポート）

## これまでの経緯

以前は、ベースにする narou.rb ごとにブランチを分けていました。2026-12-13 に、公式版ベースの `official-narou` ブランチを `main` に集約しました。

| 以前のブランチ | 今 |
|---|---|
| `official-narou`（公式版ベース） | `main` に集約した（このリポジトリの内容）。古いブランチの名前で取得している場合は、`git fetch && git checkout main` で切り替えてください |
| `rumia-narou`（[Rumia-Channel/narou](https://github.com/Rumia-Channel/narou) ベース） | 廃止。Rumia-Channel/narou が 2026-04-21 以降の更新を停止したため。過去の内容は [`archive/rumia-narou` タグ](https://github.com/yuki-untitled/narou-docker/tree/archive/rumia-narou) に残しています |

## ライセンス

MIT License - 詳細は [LICENSE](LICENSE) を参照

## 謝辞・参考

このプロジェクトは以下を参考・使用して作成されました：

- **[whiteleaf7/narou](https://github.com/whiteleaf7/narou)** (MIT License) - narou.rb 本体
- **[Rumia-Channel/narou (docker ブランチ)](https://github.com/Rumia-Channel/narou/tree/docker)** (MIT License) - `wget` ベース取得方式（403対策, `overlay/wget.rb` / `overlay/extension.rb`）の移植元
- **[etg-lt/narou (PR #456)](https://github.com/whiteleaf7/narou/pull/456)** - サイト構造変更への追従パッチ
- **[kokotaro/narou-docker](https://github.com/kokotaro/narou)** - Docker 実装のベース
- **[kyukyunyorituryo/AozoraEpub3](https://github.com/kyukyunyorituryo/AozoraEpub3)** - EPUB 変換ツール
- **[参考記事](https://qiita.com/kokotaro@github/items/5c8da7281407b7484507)** - Docker 化の参考
