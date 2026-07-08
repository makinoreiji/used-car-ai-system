---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
    color: #111827;
    padding: 46px 56px;
  }
  h1 { font-size: 38px; margin-bottom: 18px; }
  h2 { font-size: 28px; margin-bottom: 18px; }
  ul { font-size: 22px; line-height: 1.65; }
  p { font-size: 22px; line-height: 1.6; }
  table { font-size: 20px; width: 100%; border-collapse: collapse; }
  th, td { border: 1px solid #CBD5E1; padding: 12px 14px; vertical-align: top; }
  th { background: #F3F4F6; }
  .lead { font-size: 24px; line-height: 1.7; }
  .split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 22px;
    margin-top: 24px;
  }
  .panel {
    border: 1.5px solid #D0D7DE;
    border-radius: 6px;
    padding: 20px 22px;
    min-height: 220px;
  }
  .panel h3 {
    font-size: 24px;
    margin: 0 0 16px;
  }
  .panel ul {
    font-size: 20px;
    line-height: 1.6;
    padding-left: 1.2em;
  }
  .summary-box {
    margin-top: 22px;
    border-left: 5px solid #2563EB;
    background: #F8FAFC;
    padding: 14px 18px;
  }
  .summary-box.green {
    border-left-color: #16A34A;
  }
  .summary-box.green p {
    color: #111827;
  }
  .summary-box p {
    font-size: 18px;
    line-height: 1.55;
    margin: 0;
  }
  .flow-img {
    display: block;
    margin: 8px auto 0;
    max-width: 96%;
    max-height: 645px;
  }
  section.overview {
    padding: 18px 28px;
  }
  section.overview h2 {
    font-size: 22px;
    margin: 0 0 4px;
  }
  .cards {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
    margin-top: 18px;
  }
  .cards.three {
    grid-template-columns: repeat(3, 1fr);
  }
  .card {
    border: 1.5px solid #D0D7DE;
    border-radius: 6px;
    padding: 14px 12px;
    min-height: 150px;
    background: #fff;
  }
  .num {
    color: #2563EB;
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 6px;
  }
  .purple { color: #7C3AED; }
  .green { color: #16A34A; }
  .card h3 {
    font-size: 18px;
    margin: 0 0 10px;
  }
  .card p {
    font-size: 15px;
    line-height: 1.45;
    margin: 0;
  }
---

# MLOps の標準フロー整理

<p class="lead">
モデルを継続的に改善・運用できる状態を作るために、教師データ作成とモデル学習の標準フローを整理する。
</p>

---

## 2つの標準フロー

MLOpsで目指す形は、教師データを継続的に作り、その教師データを使ってモデルを継続的に改善できる状態である。

そのためには、以下の2つの標準フローを考える必要がある。

| フロー | 目的 |
| --- | --- |
| 生データ取得 〜 教師データ作成までのフロー | アノテーション補助AI（汎用 LLM）による仮アノテーションと人間レビューを使い、学習に使える教師データを作る |
| モデルの学習・継続改善のための標準フロー | 業務で使う分類・検知・セグメンテーション・インペイント・文章生成などのモデルを学習・評価・改善する |

---

## 1. 生データ取得 〜 教師データ作成までのフロー

<div class="split">
  <div class="panel">
    <h3>課題</h3>
    <ul>
      <li>教師データ作成が人手に依存している</li>
      <li>継続的にデータを増やす流れが未整理</li>
    </ul>
  </div>
  <div class="panel">
    <h3>目指す形</h3>
    <ul>
      <li>画像取得から教師データ化までを標準化する</li>
      <li>アノテーション補助AI（汎用 LLM）で仮アノテーションする</li>
      <li>人間レビューが必要な場合のみ人間が確認し、それ以外はAIの仮アノテーションを教師データ化する</li>
    </ul>
  </div>
</div>

<div class="summary-box">
  <p>このフローでは、生データを取得し、アノテーション補助AI（汎用 LLM）で仮判定したうえで、必要に応じて人間がレビューし、モデル学習に使える教師データとして確定する。</p>
</div>

---

<!-- _class: overview -->

## 全体像: 生データ取得 〜 教師データ作成までのフロー

<img class="flow-img" src="./mlops-standard-flow-01.png" alt="生データ取得 〜 教師データ作成までのフロー" />

---

## 各工程: 生データ取得 〜 教師データ作成までのフロー

<div class="cards three">
  <div class="card">
    <div class="num">01</div>
    <h3>生データ取得</h3>
    <p>学習候補となる画像データを取得する。</p>
  </div>
  <div class="card">
    <div class="num">02</div>
    <h3>アノテーション補助AI（汎用 LLM）によるアノテーション</h3>
    <p>アノテーション補助AI（汎用 LLM）で仮判定を行う。</p>
  </div>
  <div class="card">
    <div class="num">03</div>
    <h3>人間レビューが必要？</h3>
    <p>人間レビューが必要なデータかを振り分ける。</p>
  </div>
  <div class="card">
    <div class="num">04</div>
    <h3>人間レビュー / 修正</h3>
    <p>必要なものだけ作業チームが確認・修正する。</p>
  </div>
  <div class="card">
    <div class="num">05</div>
    <h3>教師データ化</h3>
    <p>学習に使えるデータとして確定する。</p>
  </div>
  <div class="card">
    <div class="num">06</div>
    <h3>レビュー結果 / ズレログ保存</h3>
    <p>仮ラベルとレビュー結果の差分を改善材料として残す。</p>
  </div>
</div>

---

## 2. モデルの学習・継続改善のための標準フロー

<div class="split">
  <div class="panel">
    <h3>課題</h3>
    <ul>
      <li>モデル学習が個人の手元作業に寄っている</li>
      <li>評価・登録・デプロイの基準が未整理</li>
      <li>本番利用後の失敗例を改善に戻す流れが必要</li>
    </ul>
  </div>
  <div class="panel">
    <h3>目指す形</h3>
    <ul>
      <li>教師データから学習・評価までを標準化する</li>
      <li>評価を通過したモデルだけを登録・デプロイする</li>
      <li>監視結果を再学習につなげる</li>
    </ul>
  </div>
</div>

<div class="summary-box green">
  <p>このフローでは、確定した教師データを使ってモデルを学習し、評価基準を満たしたものだけを登録・デプロイする。運用後の監視結果は、次の改善サイクルに戻す。本フローは、AWS SageMaker でオーケストレーションするのが良いと考えている。</p>
</div>

---

<!-- _class: overview -->

## 全体像: モデルの学習・継続改善のための標準フロー

<img class="flow-img" src="./mlops-standard-flow-03.png" alt="モデルの学習・継続改善のための標準フロー" />

---

## 各工程: モデルの学習・継続改善のための標準フロー

<div class="cards">
  <div class="card">
    <div class="num green">01</div>
    <h3>教師データを学習形式に変換</h3>
    <p>教師データをモデルが学習できる形式に整える。</p>
  </div>
  <div class="card">
    <div class="num green">02</div>
    <h3>学習</h3>
    <p>分類・検知・セグメンテーション・インペイント・文章生成などのモデルを学習する。</p>
  </div>
  <div class="card">
    <div class="num green">03</div>
    <h3>評価</h3>
    <p>業務で使える精度・速度・失敗傾向かを確認する。</p>
  </div>
  <div class="card">
    <div class="num green">04</div>
    <h3>基準を満たす？</h3>
    <p>本番利用候補にできる品質かを判断する。</p>
  </div>
  <div class="card">
    <div class="num green">05</div>
    <h3>本番利用候補として登録</h3>
    <p>利用候補のモデルとしてバージョン管理する。</p>
  </div>
  <div class="card">
    <div class="num green">06</div>
    <h3>デプロイ</h3>
    <p>業務処理から呼び出せる状態にする。</p>
  </div>
  <div class="card">
    <div class="num green">07</div>
    <h3>監視</h3>
    <p>本番利用中の失敗例や性能劣化を確認する。</p>
  </div>
</div>
