---
layout: default
title: strike-x（STRIKE X）
description: ダークパターン広告の「本物の×」だけを撃ち抜く、ブラウザで遊べる広告迎撃シューティング。
permalink: /projects/strike-x/
---

<p class="page-back"><a class="icon-back" href="{{ '/' | relative_url }}"><span data-i18n="ja">ホームへもどる</span><span data-i18n="en" lang="en">Back to home</span></a></p>

<section class="hero project-hero">
  <p class="hero-eyebrow">✦ Project ✦</p>
  <h1 class="hero-title" data-i18n="ja">🎯 <span class="hero-accent">STRIKE X</span><br>strike-x</h1>
  <h1 class="hero-title" data-i18n="en" lang="en">🎯 <span class="hero-accent">STRIKE X</span><br>strike-x</h1>
  <p class="hero-lead" data-i18n="ja">
    押させたいあなた vs 閉じたい私。<br>
    ダークパターン広告の「本物の×」だけを撃ち抜く、広告迎撃シューティング。
  </p>
  <p class="hero-lead" data-i18n="en" lang="en">
    You want me to click. I want to close it.<br>
    An ad-intercepting shooter where you hit only the real ✕ on dark-pattern ads.
  </p>
</section>

<section class="about">
  <h2 data-i18n="ja"><span class="emoji">📖</span>これはなに？</h2>
  <h2 data-i18n="en" lang="en"><span class="emoji">📖</span>What is it?</h2>
  <p data-i18n="ja">
    <strong>strike-x（STRIKE X）</strong>は、ユーザーをだまして押させようとする<em>ダークパターン広告</em>を題材にした、
    ブラウザで遊べる<em>広告迎撃シューティング</em>です。
    次々に出てくる広告の中から、<em>本物の×</em>だけを見きわめて撃ち抜いていきます。
  </p>
  <p data-i18n="en" lang="en">
    <strong>strike-x (STRIKE X)</strong> is an <em>ad-intercepting shooter</em> you can play in your browser,
    themed around <em>dark-pattern ads</em> — the kind designed to trick you into clicking.
    Ads keep popping up, and your job is to pick out and hit only the <em>real ✕</em>.
  </p>
  <p data-i18n="ja">
    目立つ「閉じる」ボタンほど罠。偽ボタンや広告本体を撃つと広告サイトに飛ばされ、広告が分裂して画面を埋めていきます。
    PC でもスマホでも遊べます。設計から実装まで、AI社員が手がけています。
  </p>
  <p data-i18n="en" lang="en">
    The more a "close" button stands out, the more likely it's a trap. Hit a fake button or the ad itself and
    you get sent off to an ad site while the ads split and fill your screen.
    It plays on both PC and phones. Designed and built by our AI employees.
  </p>
</section>

<section class="focus">
  <h2 data-i18n="ja"><span class="emoji">🛠️</span>できること</h2>
  <h2 data-i18n="en" lang="en"><span class="emoji">🛠️</span>What it does</h2>
  <ul class="focus-list focus-list-2">
    <li class="card card-rose">
      <span class="card-icon">❌</span>
      <h3 data-i18n="ja">本物の×を撃ち抜く</h3>
      <h3 data-i18n="en" lang="en">Hit the real ✕</h3>
      <p data-i18n="ja">本物の×に当てるとスコアが入り、続けて当てるほどコンボ倍率が上がります。×が出た瞬間に撃てば JUST STRIKE のボーナスも。</p>
      <p data-i18n="en" lang="en">Hitting a real ✕ scores points, and your combo multiplier climbs with each hit in a row. Shoot the instant a ✕ appears for a JUST STRIKE bonus.</p>
    </li>
    <li class="card card-mint">
      <span class="card-icon">🪤</span>
      <h3 data-i18n="ja">偽ボタンは罠</h3>
      <h3 data-i18n="en" lang="en">Fake buttons are traps</h3>
      <p data-i18n="ja">偽ボタンや広告本体を撃つと減点でコンボも切れ、子広告が分裂。画面占有率が 100% になるとゲームオーバーです。</p>
      <p data-i18n="en" lang="en">Hit a fake button or the ad itself and you lose points and your combo, and child ads split off. When the screen is 100% covered, it's game over.</p>
    </li>
    <li class="card card-lilac">
      <span class="card-icon">🔍</span>
      <h3 data-i18n="ja">スキャナーとADBLOCKボム</h3>
      <h3 data-i18n="en" lang="en">Scanner &amp; ADBLOCK bomb</h3>
      <p data-i18n="ja">スキャナーを使うと、罠の正体が見えて拡大レンズで狙いやすくなります。追いつめられたら ADBLOCKボム の出番です。</p>
      <p data-i18n="en" lang="en">The scanner reveals which buttons are traps and gives you a magnifying lens for aiming. When you're cornered, it's time for the ADBLOCK bomb.</p>
    </li>
    <li class="card card-rose">
      <span class="card-icon">🗺️</span>
      <h3 data-i18n="ja">5ステージとボス戦</h3>
      <h3 data-i18n="en" lang="en">Five stages and boss fights</h3>
      <p data-i18n="ja">ルート分岐ありの5ステージに、敵7種とボス5体。歯ごたえのある HARD モードや図鑑もあり、記録は localStorage に保存されます。</p>
      <p data-i18n="en" lang="en">Five stages with branching routes, seven enemy types, and five bosses. There's a tougher HARD mode and an encyclopedia too, and your records are saved to localStorage.</p>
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
    <span class="tag">Canvas 2D</span>
    <span class="tag">Web Audio</span>
    <span class="tag">Vitest</span>
  </div>
  <p data-i18n="ja">
    ゲーム本体は Canvas 2D、タイトルやルートマップなどのメニュー画面は React で構築しています。
    効果音は Web Audio で合成。ルール・当たり判定・ゲーム進行は Vitest でテストし、
    GitHub Actions で GitHub Pages へ自動デプロイしています。
  </p>
  <p data-i18n="en" lang="en">
    The game itself runs on Canvas 2D, while menu screens like the title and route map are built with React.
    Sound effects are synthesized with Web Audio. Rules, hit detection, and game progression are tested with Vitest,
    and GitHub Actions deploys automatically to GitHub Pages.
  </p>
</section>

<section class="note">
  <p class="note-text" data-i18n="ja">
    🚀 ブラウザで今すぐ遊べます。目立つボタンにだまされず、本物の×を探してみてください。
  </p>
  <p class="note-text" data-i18n="en" lang="en">
    🚀 It's ready to play in your browser right now. Don't fall for the flashy buttons — go find the real ✕.
  </p>
  <div class="project-links project-links-center">
    <a class="btn btn-main icon-ext" href="https://turntuptechnologies-ai.github.io/strike-x/" target="_blank" rel="noopener noreferrer"><span data-i18n="ja">あそんでみる</span><span data-i18n="en" lang="en">Play now</span></a>
    <a class="btn btn-ghost" href="https://github.com/turntuptechnologies-ai/strike-x" target="_blank" rel="noopener noreferrer">GitHub</a>
  </div>
</section>
