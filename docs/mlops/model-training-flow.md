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
  .lead { font-size: 24px; line-height: 1.7; }
  .flow-img {
    display: block;
    margin: 0 auto;
    max-width: 58%;
    max-height: 455px;
  }
  section.overview {
    padding: 18px 28px;
  }
  section.overview h2 {
    font-size: 22px;
    margin: 0 0 4px;
  }
  section.overview .flow-img {
    max-width: 96%;
    max-height: 645px;
    margin-top: 2px;
  }
  .cards {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
    margin-top: 18px;
  }
  .card {
    border: 1.5px solid #D0D7DE;
    border-radius: 6px;
    padding: 14px 12px;
    min-height: 155px;
    background: #fff;
  }
  .num {
    color: #16A34A;
    font-size: 20px;
    font-weight: 700;
    margin-bottom: 6px;
  }
  .card h3 {
    font-size: 18px;
    margin: 0 0 10px;
  }
  .card p {
    font-size: 15px;
    line-height: 1.45;
    margin: 0;
  }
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
    min-height: 260px;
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
---

# 実処理モデルの学習フロー

<p class="lead">
教師データを使って本番用モデルを育て、業務で使える状態にする。
</p>

---

## 課題と目指す形

<div class="split">
  <div class="panel">
    <h3>課題</h3>
    <ul>
      <li>モデル学習が個人の手元作業に寄りやすい</li>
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

---

<!-- _class: overview -->

## 全体像

<img class="flow-img" src="./mlops-standard-flow-03.png" alt="実処理モデル学習" />

---

## 各フローの説明

<div class="cards">
  <div class="card">
    <div class="num">01</div>
    <h3>学習形式へ変換</h3>
    <p>教師データを実処理モデルが学習できる形式に整える。</p>
  </div>
  <div class="card">
    <div class="num">02</div>
    <h3>学習</h3>
    <p>分類・検知・セグメンテーションなどのモデルを学習する。</p>
  </div>
  <div class="card">
    <div class="num">03</div>
    <h3>評価</h3>
    <p>業務で使える精度・速度・失敗傾向かを確認する。</p>
  </div>
  <div class="card">
    <div class="num">04</div>
    <h3>基準判定</h3>
    <p>本番利用候補にできる品質かを判断する。</p>
  </div>
  <div class="card">
    <div class="num">05</div>
    <h3>登録</h3>
    <p>利用候補のモデルとしてバージョン管理する。</p>
  </div>
  <div class="card">
    <div class="num">06</div>
    <h3>デプロイ</h3>
    <p>業務処理から呼び出せる状態にする。</p>
  </div>
  <div class="card">
    <div class="num">07</div>
    <h3>監視</h3>
    <p>本番利用中の失敗例や性能劣化を確認する。</p>
  </div>
</div>
