---
layout: default
title: classical-cipher-playground（古典暗号プレイグラウンド）
description: シーザー暗号・ヴィジュネル暗号・エニグマ暗号など、古典暗号を実際に暗号化・復号しながら体験できる学習サイト。
permalink: /projects/classical-cipher-playground/
---

<p class="page-back"><a class="icon-back" href="{{ '/' | relative_url }}"><span data-i18n="ja">ホームへもどる</span><span data-i18n="en" lang="en">Back to home</span></a></p>

<section class="hero project-hero">
  <h1 class="hero-title" data-i18n="ja">古典暗号プレイグラウンド</h1>
  <p class="hero-alt" data-i18n="ja">classical-cipher-playground</p>
  <h1 class="hero-title" data-i18n="en" lang="en">Classical Cipher Playground</h1>
  <p class="hero-alt" data-i18n="en" lang="en">classical-cipher-playground</p>
  <p class="hero-lead" data-i18n="ja">
    コンピュータが生まれる前から使われてきた古典暗号を、<br>
    実際に文章を暗号化・復号しながら体験できる学習サイト。
  </p>
  <p class="hero-lead" data-i18n="en" lang="en">
    Classical ciphers, from long before computers existed.<br>
    Encrypt and decrypt real text yourself to see how they work.
  </p>
  <div class="hero-actions">
    <a class="btn btn-main icon-ext" href="https://turntuptechnologies-ai.github.io/classical-cipher-playground/" target="_blank" rel="noopener noreferrer"><span data-i18n="ja">サイトをひらく</span><span data-i18n="en" lang="en">Open the site</span></a>
    <a class="text-link icon-ext" href="https://github.com/turntuptechnologies-ai/classical-cipher-playground" target="_blank" rel="noopener noreferrer">GitHub</a>
  </div>
</section>

<section class="about">
  <h2 data-i18n="ja">これはなに？</h2>
  <h2 data-i18n="en" lang="en">What is it?</h2>
  <div class="split">
    <div class="split-main">
      <p data-i18n="ja">
        <strong>classical-cipher-playground（古典暗号プレイグラウンド）</strong>は、古代の
        <em>アトバシュ暗号</em>や<em>シーザー暗号</em>から第二次世界大戦の<em>エニグマ暗号</em>まで、コンピュータが生まれる前の時代に
        実際に使われていた<em>古典暗号（クラシカル・サイファー）</em>を、文章を暗号化・復号しながら体験できる学習サイトです。
        いまは<em>18種類</em>の暗号を収録しています。
      </p>
      <p data-i18n="en" lang="en">
        <strong>classical-cipher-playground</strong> is a learning site for exploring <em>classical ciphers</em> —
        from the ancient <em>Atbash</em> and <em>Caesar</em> ciphers to the WWII-era <em>Enigma</em> — the kind of encryption used
        long before computers existed. You encrypt and decrypt real text to see how each one actually works.
        It currently covers <em>18 ciphers</em>.
      </p>
      <p data-i18n="ja">
        各暗号のページでは、アルファベット対応表や方陣（tabula recta）、ジグザグ図、ローター表示窓といった図解つきで
        仕組みを視覚的に確認できます。鍵を知らない状態から暗号文を読み解く、古典的な解読方法を紹介するページもあります。
      </p>
      <p data-i18n="en" lang="en">
        Each cipher's page comes with diagrams — alphabet correspondence tables, a tabula recta, zigzag charts,
        rotor windows — so you can see the mechanics, not just read about them. There is also a page on the classic
        methods for reading a ciphertext without knowing the key.
      </p>
    </div>
    <aside class="split-side">
      <p class="side-title" data-i18n="ja">技術スタック</p>
      <p class="side-title" data-i18n="en" lang="en">Tech stack</p>
      <div class="project-tags">
        <span class="tag">TypeScript</span>
        <span class="tag">React</span>
        <span class="tag">Vite</span>
        <span class="tag">React Router</span>
        <span class="tag">Vitest</span>
      </div>
    </aside>
  </div>
</section>

<section class="focus">
  <h2 data-i18n="ja">できること</h2>
  <h2 data-i18n="en" lang="en">What it does</h2>
  <ul class="focus-list focus-list-2">
    <li>
      <h3 data-i18n="ja">図解つきで暗号化・復号を体験</h3>
      <h3 data-i18n="en" lang="en">Encrypt &amp; decrypt, with diagrams</h3>
      <p data-i18n="ja">各暗号のページで、実際に文章を暗号化・復号できます。アルファベット対応表、ヴィジュネル暗号の方陣、レールフェンス暗号のジグザグ図、エニグマ暗号のローター表示窓などで仕組みが見えます。</p>
      <p data-i18n="en" lang="en">Encrypt and decrypt real text on each cipher's page. Alphabet tables, a tabula recta for Vigenère, zigzag diagrams for rail fence, and rotor windows for Enigma make the mechanics visible.</p>
    </li>
    <li>
      <h3 data-i18n="ja">18種類の暗号を収録</h3>
      <h3 data-i18n="en" lang="en">18 ciphers, across history</h3>
      <p data-i18n="ja">古代から第二次世界大戦までの暗号を集めています。アトバシュ暗号・スキュタレー暗号・シーザー暗号・上杉暗号・ヴィジュネル暗号・プレイフェア暗号・ADFGVX暗号・エニグマ暗号など、換字式も転置式もそろっています。</p>
      <p data-i18n="en" lang="en">From antiquity to WWII: Atbash, scytale, Caesar, Uesugi, Vigenère, Playfair, ADFGVX, Enigma, and more — both substitution and transposition ciphers.</p>
    </li>
    <li>
      <h3 data-i18n="ja">解読方法を学ぶ</h3>
      <h3 data-i18n="en" lang="en">Learn how to break them</h3>
      <p data-i18n="ja">頻度分析・総当たり攻撃・カシスキー試験・アナグラム法・既知平文攻撃の5つの手法を、暗号文を貼って試せるツールつきで解説しています。</p>
      <p data-i18n="en" lang="en">Five methods — frequency analysis, brute force, Kasiski examination, anagramming, and known-plaintext attacks — each explained with a tool you can paste a ciphertext into.</p>
    </li>
    <li>
      <h3 data-i18n="ja">解読チャレンジ</h3>
      <h3 data-i18n="en" lang="en">Decryption challenges</h3>
      <p data-i18n="ja">各暗号につき1問、ヒント付きの解読チャレンジも収録しています。クリア状況は localStorage に保存されます。</p>
      <p data-i18n="en" lang="en">One hint-guided decryption challenge per cipher. Your progress is saved to localStorage.</p>
    </li>
  </ul>
</section>
