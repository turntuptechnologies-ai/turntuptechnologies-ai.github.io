---
layout: default
title: nayose-leak-ledger（個人情報漏洩名寄せシミュレーター）
description: 使っているサービスを選ぶと、漏洩した個人情報を突き合わせたときに何がまとめて知られるかをシミュレーションするサイト。
permalink: /projects/nayose-leak-ledger/
---

<p class="page-back"><a class="icon-back" href="{{ '/' | relative_url }}"><span data-i18n="ja">ホームへもどる</span><span data-i18n="en" lang="en">Back to home</span></a></p>

<section class="hero project-hero">
  <h1 class="hero-title" data-i18n="ja">個人情報漏洩名寄せシミュレーター</h1>
  <p class="hero-alt" data-i18n="ja">nayose-leak-ledger</p>
  <h1 class="hero-title" data-i18n="en" lang="en">Leak Matching Simulator</h1>
  <p class="hero-alt" data-i18n="en" lang="en">nayose-leak-ledger</p>
  <p class="hero-lead" data-i18n="ja">
    ひとつひとつの漏洩は小さくても、<br>
    突き合わせると、あなたの全体像が見えてくる。
  </p>
  <p class="hero-lead" data-i18n="en" lang="en">
    Each leak may look small on its own.<br>
    Match them up, and a full picture of you appears.
  </p>
  <div class="hero-actions">
    <a class="btn btn-main icon-ext" href="https://turntuptechnologies-ai.github.io/nayose-leak-ledger/" target="_blank" rel="noopener noreferrer"><span data-i18n="ja">サイトをひらく</span><span data-i18n="en" lang="en">Open the site</span></a>
    <a class="text-link icon-ext" href="https://github.com/turntuptechnologies-ai/nayose-leak-ledger" target="_blank" rel="noopener noreferrer">GitHub</a>
  </div>
</section>

<section class="about">
  <h2 data-i18n="ja">これはなに？</h2>
  <h2 data-i18n="en" lang="en">What is it?</h2>
  <div class="split">
    <div class="split-main">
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
      </p>
      <p data-i18n="en" lang="en">
        The figures and data items come from each company's public announcement, and every incident links to its source.
      </p>
    </div>
    <aside class="split-side">
      <p class="side-title" data-i18n="ja">技術スタック</p>
      <p class="side-title" data-i18n="en" lang="en">Tech stack</p>
      <div class="project-tags">
        <span class="tag">TypeScript</span>
        <span class="tag">React</span>
        <span class="tag">Vite</span>
        <span class="tag">Vitest</span>
        <span class="tag">pnpm</span>
      </div>
    </aside>
  </div>
</section>

<section class="focus">
  <h2 data-i18n="ja">できること</h2>
  <h2 data-i18n="en" lang="en">What it does</h2>
  <ul class="focus-list focus-list-2">
    <li>
      <h3 data-i18n="ja">サービスを選ぶだけ</h3>
      <h3 data-i18n="en" lang="en">Just pick your services</h3>
      <p data-i18n="ja">使っているサービスを選ぶと、漏洩した情報を突き合わせた結果として、まとめて知られる項目が一覧で分かります。</p>
      <p data-i18n="en" lang="en">Pick the services you use to see, in one list, everything that becomes known once their leaked data is matched up.</p>
    </li>
    <li>
      <h3 data-i18n="ja">突合キーでつながる</h3>
      <h3 data-i18n="en" lang="en">Linked by matching keys</h3>
      <p data-i18n="ja">漏洩どうしは、共通のメールアドレスや電話番号などの「突合キー」でつながります。直接の共通点がなくても、間の漏洩を介して同じ人の情報としてまとめられます。</p>
      <p data-i18n="en" lang="en">Leaks connect through shared "matching keys" such as an email address or phone number. Even leaks with nothing in common directly can be tied to the same person through another leak in between.</p>
    </li>
    <li>
      <h3 data-i18n="ja">成り立つ悪用の手口が分かる</h3>
      <h3 data-i18n="en" lang="en">See which abuses become possible</h3>
      <p data-i18n="ja">まとまった情報から、本人宛てに見える精巧なフィッシングや、本人確認書類を使ったなりすましなど、どんな悪用が成り立つかを示します。</p>
      <p data-i18n="en" lang="en">From the combined data, it shows which kinds of abuse become possible — convincing phishing that looks addressed to you, impersonation using identity documents, and more.</p>
    </li>
    <li>
      <h3 data-i18n="ja">ブラウザの中だけで計算</h3>
      <h3 data-i18n="en" lang="en">Computed only in your browser</h3>
      <p data-i18n="ja">選んだサービスや連絡先の使い分けを外部に送ることはありません。選んだ内容はそのタブにだけ置かれ、タブを閉じると消えます。</p>
      <p data-i18n="en" lang="en">Your selected services and how you split your contact details are never sent anywhere. Your choices stay in that tab only and disappear when you close it.</p>
    </li>
  </ul>
</section>
