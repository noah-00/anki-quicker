<p align="center">
  <img src="public/icons/icon-header.png" width="160" alt="Anki Quicker" />
</p>

<h1 align="center">Anki Quicker</h1>

<p align="center">
  A Chrome extension for creating Anki flashcards from English sentences in a few steps<br />
  <a href="https://chromewebstore.google.com/detail/anki-quicker/bkffcipebmidpcbhipmblnpmoaofdinh">Chrome Web Store</a>
</p>

<p align="center">
  <a href="README.md">日本語</a> | <b>English</b>
</p>

![Sample cards](images/cards.jpg)

## Overview

A Chrome extension for learning English vocabulary with the flashcard app [Anki](https://apps.ankiweb.net/). Enter a sentence, pick the words you don't know, add their meanings, and the card is added to Anki. I planned, built, and published it on my own (August 2023 – February 2024).

## Why I built it

While studying English in the Philippines, adding new words to Anki took too many steps: paste the sentence, mark the word, look up the meaning, and type it in, every time. I built this tool to shorten that process.

## How it works

<table>
  <tr>
    <th>1. Choose a deck and enter a sentence</th>
    <th>2. Pick the words you don't know</th>
    <th>3. Enter the meanings and add</th>
  </tr>
  <tr>
    <td><img src="images/step1.jpg" width="260" alt="Sentence input" /></td>
    <td><img src="images/step2.jpg" width="260" alt="Word selection" /></td>
    <td><img src="images/step3.jpg" width="260" alt="Meaning input" /></td>
  </tr>
</table>

You can choose from two card types:

- **Underlined card**: the sentence on the front with the chosen words underlined, and their meanings on the back
- **Fill-in-the-blank card**: the sentence with the words replaced by their meanings on the front, and the original sentence on the back

## Tech

Next.js 13 (static export), TypeScript, Tailwind CSS, Chrome Extensions API (Manifest V3), AnkiConnect
