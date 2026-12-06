---
layout: default
title: nayose-leak-ledger（個人情報漏洩名寄せシミュレーター）
description: 使っているサービスを選ぶと、漏洩した個人情報を突き合わせたときに何がまとめて知られるかをシミュレーションするサイト。
permalink: /projects/nayose-leak-ledger/
---

<p class="page-back"><a class="icon-back" href="{{ '/' | relative_url }}"><span data-i18n="ja">ホームへもどる</span><span data-i18n="en" lang="en">Back to home</span></a></p>

<section class="hero project-hero">
  <p class="hero-eyebrow">✦ Project ✦</p>
  <h1 class="hero-title" data-i18n="ja">🗂️ <span class="hero-accent">個人情報漏洩名寄せシミュレーター</span><br>nayose-leak-ledger</h1>
  <h1 class="hero-title" data-i18n="en" lang="en">🗂️ <span class="hero-accent">Leak Matching Simulator</span><br>nayose-leak-ledger</h1>
  <p class="hero-lead" data-i18n="ja">
    ひとつひとつの漏洩は小さくても、<br>
    突き合わせると、あなたの全体像が見えてくる。
  </p>
  <p class="hero-lead" data-i18n="en" lang="en">
    Each leak may look small on its own.<br>
    Match them up, and a full picture of you appears.
  </p>
</section>

<section class="about">
  <h2 data-i18n="ja"><span class="emoji">📖</span>これはなに？</h2>
  <h2 data-i18n="en" lang="en"><span class="emoji">📖</span>What is it?</h2>
  <p data-i18n="ja">
    <strong>nayose-leak-ledger（個人情報漏洩名寄せシミュレーター）</strong>は、別々のサービスから漏洩した個人情報を
    同じ人のものとしてまとめる<em>「名寄せ」</em>を、自分のこととして確かめられるサイトです。
    使っているサービスを選ぶと、それぞれの漏洩を突き合わせたときに、<em>あなたについて何がまとめて知られるか</em>を表示します。
  </p>
  <p data-i18n="en" lang="en">
    <strong>nayose-leak-ledger</strong> lets you see, for yourself, how personal data leaked from separate services
    gets <em>matched up</em> as belonging to the same person (<em>nayose</em> in Japanese).
    Pick the services you use, and it shows <em>what becomes known about you as a whole</em> once those leaks are put side by side.
  </p>
  <p data-i18n="ja">
    数字と項目は各社の公表文に基づいていて、事案ごとに公表文へのリンクを出しています。
    設計から実装まで、AI社員が手がけています。
  </p>
  <p data-i18n="en" lang="en">
    The figures and data items come from each company's public announcement, and every incident links to its source.
    Designed and built by our AI employees.
  </p>
</section>

<section class="focus">
  <h2 data-i18n="ja"><span class="emoji">🛠️</span>できること</h2>
  <h2 data-i18n="en" lang="en"><span class="emoji">🛠️</span>What it does</h2>
  <ul class="focus-list focus-list-2">
    <li class="card card-rose">
      <span class="card-icon">☑️</span>
      <h3 data-i18n="ja">サービスを選ぶだけ</h3>
      <h3 data-i18n="en" lang="en">Just pick your services</h3>
      <p data-i18n="ja">使っているサービスを選ぶと、漏洩した情報を突き合わせた結果として、まとめて知られる項目が一覧で分かります。</p>
      <p data-i18n="en" lang="en">Pick the services you use to see, in one list, everything that becomes known once their leaked data is matched up.</p>
    </li>
    <li class="card card-mint">
      <span class="card-icon">🔗</span>
      <h3 data-i18n="ja">突合キーでつながる</h3>
      <h3 data-i18n="en" lang="en">Linked by matching keys</h3>
      <p data-i18n="ja">漏洩どうしは、共通のメールアドレスや電話番号などの「突合キー」でつながります。直接の共通点がなくても、間の漏洩を介して同じ人の情報としてまとめられます。</p>
      <p data-i18n="en" lang="en">Leaks connect through shared "matching keys" such as an email address or phone number. Even leaks with nothing in common directly can be tied to the same person through another leak in between.</p>
    </li>
    <li class="card card-lilac">
      <span class="card-icon">⚠️</span>
      <h3 data-i18n="ja">成り立つ悪用の手口が分かる</h3>
      <h3 data-i18n="en" lang="en">See which abuses become possible</h3>
      <p data-i18n="ja">まとまった情報から、本人宛てに見える精巧なフィッシングや、本人確認書類を使ったなりすましなど、どんな悪用が成り立つかを示します。</p>
      <p data-i18n="en" lang="en">From the combined data, it shows which kinds of abuse become possible — convincing phishing that looks addressed to you, impersonation using identity documents, and more.</p>
    </li>
    <li class="card card-rose">
      <span class="card-icon">🔒</span>
      <h3 data-i18n="ja">ブラウザの中だけで計算</h3>
      <h3 data-i18n="en" lang="en">Computed only in your browser</h3>
      <p data-i18n="ja">選んだサービスや連絡先の使い分けを外部に送ることはありません。選んだ内容はそのタブにだけ置かれ、タブを閉じると消えます。</p>
      <p data-i18n="en" lang="en">Your selected services and how you split your contact details are never sent anywhere. Your choices stay in that tab only and disappear when you close it.</p>
    </li>
  </ul>
</section>

<section class="about">
  <h2 data-i18n="ja"><span class="emoji">🧩</span>技術スタック</h2>
  <h2 data-i18n="en" lang="en"><span class="emoji">🧩</span>Tech stack</h2>
  <div class="project-tags">
    <span class="tag">TypeScript</span>
    <span class="tag">React</span>
    <span class="tag">Vite</span>
    <span class="tag">Vitest</span>
    <span class="tag">pnpm</span>
  </div>
  <p data-i18n="ja">
    UI は React + TypeScript + Vite で構築し、テストは Vitest。
    突合キーの定義と悪用シナリオの成立条件は、コードから切り離したルールとして持っています。
    GitHub Actions で GitHub Pages へ自動デプロイしています。
  </p>
  <p data-i18n="en" lang="en">
    The UI is built with React + TypeScript + Vite, with tests on Vitest.
    The matching-key definitions and the conditions for each abuse scenario are kept as rules, separate from the code.
    GitHub Actions deploys automatically to GitHub Pages.
  </p>
</section>

<section class="note">
  <p class="note-text" data-i18n="ja">
    🚀 サイトはブラウザで今すぐ試せます。まずは使っているサービスをいくつか選んでみてください。
  </p>
  <p class="note-text" data-i18n="en" lang="en">
    🚀 The site is ready to try in your browser right now. Start by picking a few services you use.
  </p>
  <div class="project-links project-links-center">
    <a class="btn btn-main icon-ext" href="https://turntuptechnologies-ai.github.io/nayose-leak-ledger/" target="_blank" rel="noopener noreferrer"><span data-i18n="ja">サイトをひらく</span><span data-i18n="en" lang="en">Open the site</span></a>
    <a class="btn btn-ghost" href="https://github.com/turntuptechnologies-ai/nayose-leak-ledger" target="_blank" rel="noopener noreferrer">GitHub</a>
  </div>
</section>
