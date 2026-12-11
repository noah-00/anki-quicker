<p align="center">
  <img src="public/icons/icon-header.png" width="160" alt="Anki Quicker" />
</p>

<h1 align="center">Anki Quicker</h1>

<p align="center">
  英文から Anki のカードをすばやく作れる Chrome 拡張機能<br />
  <a href="https://chromewebstore.google.com/detail/anki-quicker/bkffcipebmidpcbhipmblnpmoaofdinh">Chrome ウェブストア</a>
</p>

<p align="center">
  <b>日本語</b> | <a href="README.en.md">English</a>
</p>

![できあがるカードの例](images/cards.jpg)

## 概要

暗記アプリ [Anki](https://apps.ankiweb.net/) で英単語を覚えるための Chrome 拡張機能です。英文を入れて、分からない単語を選び、意味を入れるだけで、カードが Anki に追加されます。企画から開発、ストアへの公開まで一人で行いました（2023年8月〜2024年2月）。

## 作った理由

フィリピンで英語を勉強していたとき、Anki に英単語を登録するのが手間でした。英文を貼り、単語に印を付け、意味を調べて入れる、という作業を毎回くり返す必要があったため、その手順を短くする道具を作りました。

## 使い方

<table>
  <tr>
    <th>1. デッキを選んで英文を入れる</th>
    <th>2. 分からない単語を選ぶ</th>
    <th>3. 意味を入れて追加</th>
  </tr>
  <tr>
    <td><img src="images/step1.jpg" width="260" alt="英文の入力画面" /></td>
    <td><img src="images/step2.jpg" width="260" alt="単語の選択画面" /></td>
    <td><img src="images/step3.jpg" width="260" alt="意味の入力画面" /></td>
  </tr>
</table>

カードは2種類から選べます。

- **下線カード**：表に英文（選んだ単語に下線）、裏に単語の意味
- **穴埋めカード**：表に意味が穴になった英文、裏に元の英文

## 技術

Next.js 13（静的書き出し）, TypeScript, Tailwind CSS, Chrome Extensions API（Manifest V3）, AnkiConnect
