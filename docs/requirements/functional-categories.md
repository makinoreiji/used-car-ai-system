---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
    color: #111827;
    padding: 44px 56px;
  }
  h1 { font-size: 42px; line-height: 1.22; margin-bottom: 18px; }
  h2 { font-size: 30px; margin-bottom: 18px; }
  h3 { font-size: 21px; margin: 0 0 10px; }
  p, li { font-size: 20px; line-height: 1.55; }
  ul { padding-left: 1.2em; }
  .lead { font-size: 25px; line-height: 1.65; max-width: 980px; }
  .note {
    margin-top: 18px;
    padding: 14px 18px;
    border-left: 5px solid #2563EB;
    background: #EFF6FF;
    font-size: 19px;
    line-height: 1.55;
  }
  .split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-top: 20px;
  }
  .panel {
    border: 1.5px solid #D0D7DE;
    border-radius: 8px;
    padding: 18px 20px;
    background: #fff;
    min-height: 250px;
  }
  .panel.blue {
    border-color: #93C5FD;
    background: #EFF6FF;
  }
  .panel.green {
    border-color: #86EFAC;
    background: #F0FDF4;
  }
  .cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-top: 16px;
  }
  .card {
    border: 1.5px solid #D0D7DE;
    border-radius: 8px;
    padding: 14px;
    min-height: 150px;
    background: #fff;
  }
  .card h3 { font-size: 18px; margin-bottom: 7px; }
  .card h4 {
    font-size: 13px;
    margin: 9px 0 3px;
    color: #2563EB;
  }
  .card p { font-size: 15px; line-height: 1.45; margin: 0; }
  .card .meta {
    margin-top: 5px;
    padding-top: 0;
    font-size: 13px;
    line-height: 1.45;
  }
  .overview-cards {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
    margin-top: 12px;
  }
  .overview-cards .card {
    min-height: 122px;
    padding: 10px;
  }
  .overview-cards .card h3 {
    font-size: 14px;
    margin-bottom: 5px;
  }
  .overview-cards .card h4 {
    font-size: 11px;
    margin: 6px 0 2px;
  }
  .overview-cards .card p {
    font-size: 11.5px;
    line-height: 1.35;
  }
  .category-lead {
    font-size: 19px;
    line-height: 1.55;
    margin: 0 0 14px;
  }
  .flow {
    display: grid;
    grid-template-columns: 1fr 42px 1fr 42px 1fr 42px 1fr;
    align-items: center;
    gap: 8px;
    margin-top: 22px;
  }
  .step {
    border: 1.5px solid #D0D7DE;
    border-radius: 8px;
    padding: 16px;
    background: #fff;
    min-height: 120px;
  }
  .step h3 { font-size: 17px; margin: 0 0 7px; }
  .step p { font-size: 14px; line-height: 1.45; margin: 0; }
  .arrow {
    text-align: center;
    font-size: 28px;
    color: #64748B;
  }
  .api-tree {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px;
    margin-top: 16px;
  }
  .api-box {
    border: 1.5px solid #D0D7DE;
    border-radius: 8px;
    padding: 15px 18px;
    background: #fff;
    min-height: 315px;
  }
  .api-box h3 { font-size: 19px; margin-bottom: 8px; }
  .api-box pre {
    font-size: 15px;
    line-height: 1.55;
    margin: 0;
    background: transparent;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 14px;
    font-size: 15px;
  }
  th, td {
    border: 1px solid #D0D7DE;
    padding: 8px 9px;
    vertical-align: top;
  }
  th {
    background: #F3F4F6;
    font-weight: 700;
  }
  table.compact { font-size: 14px; }
  table.compact th, table.compact td { padding: 7px 8px; }
  .small { font-size: 17px; line-height: 1.5; }
---

# 機能要件カテゴリ整理

<p class="lead">
機能要件を洗い出し、やりたいこと単位で機能候補を整理した叩き台。
</p>

---

## 整理方針

利用者が扱いたい対象と、その対象に対して実現したい操作を起点に整理する。

<div class="note">
今回の整理では、プロダクト上で扱う対象を明確にし、その対象に対して何をしたいのかをもとに機能候補を作る。
</div>

---

## やりたいこと一覧

機能要件から見えたやりたいことを、機能を考えやすい単位にカテゴリ化する。

| カテゴリ | 主なやりたいこと |
| --- | --- |
| 画像・書類の取込 | 画像や書類を取り込む / 画像種別に応じて自動処理する |
| 書類・展開図の読取 | 車検証を読み取る / 出品票を読み取る / 展開図を読み取る |
| 車両画像の加工・生成 | 車両画像を出品に使える状態へ整える / 画像キャプションを作る |
| 広告文・出品データ作成 | 広告文を作る / 出品用データとしてまとめる |
| 確認・管理 | AIの処理結果を人間が確認・修正する / 車両データを管理する / 外部出力や画像処理の履歴を確認する |
| 外部連携 | 出品データを外部出力する / 連携設定を管理する |
| 共通UI・画面操作 | 画面を移動する / 画面内の表示・選択状態を操作する / 処理結果を通知する |

---

## 機能カテゴリの全体像

カテゴリごとに、対応する機能候補を整理する。

<div class="overview-cards">
  <div class="card">
    <h3>画像・書類の取込</h3>
    <p>画像や書類を取り込み、画像種別に応じて後続処理へつなげる。</p>
    <h4>対応する機能</h4>
    <p>画像取込機能<br>画像自動処理機能</p>
  </div>
  <div class="card">
    <h3>書類・展開図の読取</h3>
    <p>車検証、出品票、展開図から出品に必要な情報を読み取る。</p>
    <h4>対応する機能</h4>
    <p>車検証読取機能<br>出品票読取機能<br>展開図読取機能</p>
  </div>
  <div class="card">
    <h3>車両画像の加工・生成</h3>
    <p>車両画像を出品に使える状態へ整え、画像説明文を作る。</p>
    <h4>対応する機能</h4>
    <p>車両画像加工機能<br>画像キャプション生成機能</p>
  </div>
  <div class="card">
    <h3>広告文・出品データ作成</h3>
    <p>販売に使う文章と、外部出力に使う出品データを作る。</p>
    <h4>対応する機能</h4>
    <p>広告文生成機能<br>出品データ作成機能</p>
  </div>
  <div class="card">
    <h3>確認・管理</h3>
    <p>AIの処理結果を人間が確認・修正し、車両データや処理履歴を管理する。</p>
    <h4>対応する機能</h4>
    <p>AI処理結果の確認・修正機能<br>車両データ管理機能<br>履歴確認機能</p>
  </div>
  <div class="card">
    <h3>外部連携</h3>
    <p>出品データを外部システムやCSVへ出力し、連携先を管理する。</p>
    <h4>対応する機能</h4>
    <p>出品データ出力機能<br>連携設定管理機能</p>
  </div>
  <div class="card">
    <h3>共通UI・画面操作</h3>
    <p>画面遷移、タブ切替、選択状態、通知などの画面内操作を扱う。</p>
    <h4>対応する機能</h4>
    <p>画面ナビゲーション機能<br>画面内操作機能<br>通知表示機能</p>
  </div>
</div>

---

## 画像・書類の取込

画像や書類をシステムに取り込み、後続処理へつなげる機能を整理する。

<div class="cards">
  <div class="card">
    <h3>画像取込機能</h3>
    <h4>やりたいこと</h4>
    <p>画像や書類を取り込む</p>
    <h4>概要</h4>
    <p>画像をアップロードし、取込画像として管理する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 画像ファイル<br>出力: アップロード済み画像、画像URL</div>
  </div>
  <div class="card">
    <h3>画像自動処理機能</h3>
    <h4>やりたいこと</h4>
    <p>画像種別に応じて自動処理する</p>
    <h4>概要</h4>
    <p>画像種別を判定し、必要な後続処理まで実行する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: アップロード済み画像<br>出力: 画像種別、処理結果</div>
  </div>
</div>

---

## 書類・展開図の読取

車検証、出品票、展開図から必要な情報を読み取る機能を整理する。

<div class="cards">
  <div class="card">
    <h3>車検証読取機能</h3>
    <h4>やりたいこと</h4>
    <p>車検証を読み取る</p>
    <h4>概要</h4>
    <p>車検証画像から車両特定・基本情報を読み取る。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: アップロード済みの車検証画像<br>出力: 車検証読取結果</div>
  </div>
  <div class="card">
    <h3>出品票読取機能</h3>
    <h4>やりたいこと</h4>
    <p>出品票を読み取る</p>
    <h4>概要</h4>
    <p>出品票画像から出品・状態・装備情報を読み取る。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: アップロード済みの出品票画像<br>出力: 出品票読取結果</div>
  </div>
  <div class="card">
    <h3>展開図読取機能</h3>
    <h4>やりたいこと</h4>
    <p>展開図を読み取る</p>
    <h4>概要</h4>
    <p>展開図画像から損傷の位置・種類を読み取る。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: アップロード済みの展開図画像<br>出力: 損傷情報</div>
  </div>
</div>

---

## 車両画像の加工・生成

車両画像を出品に使える状態へ整え、画像説明文を作る機能を整理する。

<div class="cards">
  <div class="card">
    <h3>車両画像加工機能</h3>
    <h4>やりたいこと</h4>
    <p>車両画像を出品に使える状態へ整える</p>
    <h4>概要</h4>
    <p>ナンバー、バナー、他店舗ロゴなどを処理する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: アップロード済みの車両画像<br>出力: 加工済み画像、画像解析結果</div>
  </div>
  <div class="card">
    <h3>画像キャプション生成機能</h3>
    <h4>やりたいこと</h4>
    <p>画像キャプションを作成する</p>
    <h4>概要</h4>
    <p>車両画像ごとの説明文を生成する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 車両画像、画像解析結果<br>出力: 画像キャプション</div>
  </div>
</div>

---

## 広告文・出品データ作成

販売に使う文章と、外部出力に使う出品データを作る機能を整理する。

<div class="cards">
  <div class="card">
    <h3>広告文生成機能</h3>
    <h4>やりたいこと</h4>
    <p>広告文を作成する</p>
    <h4>概要</h4>
    <p>車両データをもとに広告タイトル・本文を生成する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 車両データ<br>出力: 広告文</div>
  </div>
  <div class="card">
    <h3>出品データ作成機能</h3>
    <h4>やりたいこと</h4>
    <p>出品用データとしてまとめる</p>
    <h4>概要</h4>
    <p>車両基本情報、画像、損傷情報、広告文などを出品用データとしてまとめる。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 車両データ<br>出力: 出品データ</div>
  </div>
</div>

---

## 確認・管理

AIの処理結果の確認・修正、車両データ管理、処理履歴確認の機能を整理する。

<div class="cards">
  <div class="card">
    <h3>AI処理結果の確認・修正機能</h3>
    <h4>やりたいこと</h4>
    <p>AIの処理結果を人間が確認・修正する</p>
    <h4>概要</h4>
    <p>AIが出した読取結果・加工結果・生成結果を人間が確認し、必要に応じて修正する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: AIの処理結果、修正内容<br>出力: 人間が確認・修正した結果</div>
  </div>
  <div class="card">
    <h3>車両データ管理機能</h3>
    <h4>やりたいこと</h4>
    <p>車両データを管理する</p>
    <h4>概要</h4>
    <p>車両データの一覧・詳細・ステータスを扱う。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 検索条件、対象の車両データ<br>出力: 車両データ</div>
  </div>
  <div class="card">
    <h3>履歴確認機能</h3>
    <h4>やりたいこと</h4>
    <p>処理履歴を確認する</p>
    <h4>概要</h4>
    <p>外部出力の実行結果や、画像読取・加工などの処理結果を確認する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 確認したい対象、検索条件<br>出力: 履歴一覧</div>
  </div>
</div>

---

## 外部連携

出品データの外部出力と、外部連携に必要な設定管理の機能を整理する。

<div class="cards">
  <div class="card">
    <h3>出品データ出力機能</h3>
    <h4>やりたいこと</h4>
    <p>出品データを外部出力する</p>
    <h4>概要</h4>
    <p>出品データを外部システムやCSVへ出力する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 出品データ、連携先設定<br>出力: 出力処理、出力結果</div>
  </div>
  <div class="card">
    <h3>連携設定管理機能</h3>
    <h4>やりたいこと</h4>
    <p>連携設定を管理する</p>
    <h4>概要</h4>
    <p>外部連携先や接続キーなどの接続設定を管理する。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 連携設定<br>出力: 連携設定、接続確認結果</div>
  </div>
</div>

---

## 共通UI・画面操作

画面遷移、画面内操作、通知表示など、画面上の操作性に関わる機能を整理する。

<div class="cards">
  <div class="card">
    <h3>画面ナビゲーション機能</h3>
    <h4>やりたいこと</h4>
    <p>必要な画面へ移動できる</p>
    <h4>概要</h4>
    <p>サイドメニュー、ヘッダー、画面遷移などを扱う。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: ユーザー操作<br>出力: 表示画面の切り替え</div>
  </div>
  <div class="card">
    <h3>画面内操作機能</h3>
    <h4>やりたいこと</h4>
    <p>画面内の表示・選択状態を操作できる</p>
    <h4>概要</h4>
    <p>タブ切替、モーダル表示、画像選択、並び替え、選択解除などを扱う。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: ユーザー操作<br>出力: 画面内の表示状態</div>
  </div>
  <div class="card">
    <h3>通知表示機能</h3>
    <h4>やりたいこと</h4>
    <p>処理開始・完了・エラーを画面上で把握できる</p>
    <h4>概要</h4>
    <p>処理開始、出力完了、エラーなどの通知表示を扱う。</p>
    <h4>入力と出力</h4>
    <div class="meta">入力: 処理状態<br>出力: 画面上の通知</div>
  </div>
</div>

---

## この後の進め方

今回整理した機能候補を起点に、各項目の実現方式を検討する。

その検討結果をもとに、機能の切り方が適切かを確認する。

必要に応じて、機能の統合・分割を行う。
