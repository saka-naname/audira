# Audira

手元の音楽ファイルを取り込み、ライブラリとして一覧・再生するデスクトップアプリです。Tauri 2（Rust）と React + TypeScript で作っています。

> **開発中（WIP）です。** 一覧表示と再生は動きます。現在はDBアクセスの移行と、ライブラリスキャンの再設計を進めています。詳しくは[開発状況](#開発状況)を参照してください。

<!-- TODO(さか): 作った動機を1〜2文で -->

<!-- TODO(さか): スクリーンショットを docs/images/ に置いて差し替え -->
| 曲一覧 | アルバム一覧 |
| --- | --- |
| ![曲一覧](docs/images/songs.png) | ![アルバム一覧](docs/images/albums.png) |

## できること

- 指定フォルダ以下の音楽ファイルを走査し、タグ情報を SQLite に取り込む
- 曲一覧・アルバム一覧の表示（タイトル / アーティスト順の並び替え、無限スクロール）
- 曲の再生・停止・一時停止・再開、再生中の曲名とアーティストの表示

## 技術構成

| 領域 | 使用技術 |
| --- | --- |
| フロントエンド | React 19, TypeScript, TanStack Router / Query / Virtual, Jotai, Tailwind CSS v4, shadcn/ui |
| バックエンド | Rust, Tauri 2, SQLx (SQLite), lofty（タグ読み取り）, blake3 + rayon（ハッシュ）, rodio（再生） |
| 開発 | Biome, Vitest, cargo test, mise |

## アーキテクチャ

```mermaid
flowchart LR
  subgraph FE["フロントエンド（React + TypeScript）"]
    UI["画面<br/>routes / features"]
    Q["TanStack Query<br/>一覧のページング取得"]
    A["Jotai atoms<br/>再生状態"]
    B["PlayerEventBridge<br/>listen()"]
  end

  subgraph BE["バックエンド（Rust + Tauri）"]
    C["commands<br/>Tauri command の境界"]
    S["services<br/>ユースケース"]
    R["repository<br/>SQL"]
    P["PlayerService<br/>rodio"]
    EL["イベントループ<br/>broadcast → emit"]
  end

  DB[("SQLite<br/>WAL")]
  FS[["音楽ファイル"]]

  UI --> Q -- "invoke()" --> C
  UI -- "invoke(play_track)" --> C
  C --> S --> R --> DB
  S -- "走査・タグ読み取り・ハッシュ" --> FS
  C --> P -- "デコード・再生" --> FS
  P -- "PlayerEvent" --> EL -- "player://state, player://track" --> B --> A --> UI
```

- バックエンドは `commands → services → repository` の3層に分けています。command は引数の受け取りとエラー文言への変換だけを担当し、処理本体は service に置いています（[AGENTS.md](AGENTS.md) に規約をまとめています）。
- 再生状態は、Rust 側からイベントで通知します。フロントエンドはそれを Jotai の atom に反映するだけなので、再生の状態を持つのは Rust 側の1か所です。

DB スキーマは [docs/schema.md](docs/schema.md) にあります。

## こだわった点

- **再生終了イベントの取り違え防止**: rodio のキューに「再生終了時のコールバック」を積み、曲ごとに世代番号を持たせています。曲を切り替えたあとに前の曲のコールバックが発火しても、世代が違えば終了イベントを送りません。
  [`PlayerService::play_track`](src-tauri/src/services/player_service.rs#L87-L130)
- **Rust → フロントエンドへの状態通知**: `tokio::sync::broadcast` で受けた再生イベントを、Tauri のイベントとしてフロントエンドに送ります。
  [`lib.rs` のイベントループ](src-tauri/src/lib.rs#L106-L160) / [`PlayerEventBridge`](src/features/player/components/player-event-bridge.tsx)
- **ファイルの同一性をハッシュで判定**: blake3 を rayon で並列に計算し、同じ内容のファイルは取り込みをスキップします。
  [`LibraryService::hash_files`](src-tauri/src/services/library_service.rs#L128-L151)
- **大量の曲でも重くならない一覧**: TanStack Virtual で表示中の行だけを描画し、末尾に近づいたら次のページを取得します。
  [`SongsList`](src/features/library/components/songs-list/index.tsx)

## 開発状況

開発は GitHub の Issue で、Epic → User Story の単位で管理しています（[運用ルール](docs/development/issue-workflow.md)）。

### 進行中: SQLx から Diesel への移行（[#28](https://github.com/saka-naname/audira/issues/28)）

SQL と Rust のモデルを手で照合する手間を減らすため、型付きクエリを使える Diesel へ移行しています。動いている機能を止めずに移すため、SQLx と Diesel を同じ SQLite ファイルに同時接続し、機能ごとに切り替える方針にしました。

- [#47](https://github.com/saka-naname/audira/pull/47)（未マージ）: Diesel の接続基盤を追加。同期処理を `spawn_blocking` で実行する境界を作り、SQLx で作ったテーブルを Diesel から読み書きできること、WAL 下で両者が同時に接続できることをテストで確認しています。
- 次: 曲一覧 → アルバム一覧 → スキャンの順に切り替え、最後に SQLx を撤去

### 設計中: ライブラリスキャンの再設計（[#29](https://github.com/saka-naname/audira/issues/29)）

今のスキャンは仮実装で、毎回すべてのファイルのハッシュを計算します。再設計では次のようにする予定です。

```mermaid
flowchart TD
  start(["起動時 / 手動で高速スキャン"]) --> walk["ライブラリフォルダを走査"]
  walk --> cmp{"ファイルサイズと更新日時が<br/>前回と同じ？"}
  cmp -- 同じ --> skip["変更なしとして扱う"]
  cmp -- 違う / 新規 --> hash["ハッシュを計算"]
  hash --> known{"同じパスの曲が<br/>登録済み？"}
  known -- はい --> upd["song ID を保ったまま更新"]
  known -- いいえ --> add["新しい曲として登録"]
  walk --> gone["見つからなかった曲"]
  gone --> keep["削除せず「消失」として保持<br/>通常の一覧からは隠す"]
```

- ファイルはライブラリフォルダからの相対パスで管理し、フォルダを移動しても再指定すれば登録済みの曲を引き継げるようにします。
- 未決の論点（リネーム時の ID の引き継ぎ、部分的な読み取り失敗の扱いなど）は Research Issue（[#30](https://github.com/saka-naname/audira/issues/30)〜[#33](https://github.com/saka-naname/audira/issues/33)）に分けて検討しています。

### 今後

- アーティスト表示、ジャケット表示、再生位置の表示
- Windows / macOS 向けのビルド

## 開発環境

Node と Rust のバージョンは [mise.toml](mise.toml) で管理しています。

```sh
npm install
npm run tauri dev
```

テスト:

```sh
cd src-tauri && cargo test
```
