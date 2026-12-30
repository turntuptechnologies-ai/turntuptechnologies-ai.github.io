---
layout: default
title: ano-oka（あの丘の向こうへ）
description: 3D の草原をひつじが好きな方向へ走り続ける、ブラウザで遊べるゲーム。
permalink: /projects/ano-oka/
---

<p class="page-back"><a class="icon-back" href="{{ '/' | relative_url }}"><span data-i18n="ja">ホームへもどる</span><span data-i18n="en" lang="en">Back to home</span></a></p>

<section class="hero project-hero">
  <h1 class="hero-title" data-i18n="ja">あの丘の向こうへ</h1>
  <p class="hero-alt" data-i18n="ja">ano-oka</p>
  <h1 class="hero-title" data-i18n="en" lang="en">Beyond That Hill</h1>
  <p class="hero-alt" data-i18n="en" lang="en">ano-oka</p>
  <p class="hero-lead" data-i18n="ja">
    青空と緑の丘がどこまでも続く 3D の草原を、<br>
    ひつじが好きな方向へ走り続けるブラウザゲーム。
  </p>
  <p class="hero-lead" data-i18n="en" lang="en">
    A browser game where a sheep keeps running, in any direction it likes,<br>
    across a 3D meadow of blue sky and endless green hills.
  </p>
  <div class="hero-actions">
    <a class="btn btn-main icon-ext" href="https://turntuptechnologies-ai.github.io/ano-oka/" target="_blank" rel="noopener noreferrer"><span data-i18n="ja">あそんでみる</span><span data-i18n="en" lang="en">Play now</span></a>
    <a class="text-link icon-ext" href="https://github.com/turntuptechnologies-ai/ano-oka" target="_blank" rel="noopener noreferrer">GitHub</a>
  </div>
</section>

<section class="about">
  <h2 data-i18n="ja">これはなに？</h2>
  <h2 data-i18n="en" lang="en">What is it?</h2>
  <div class="split">
    <div class="split-main">
      <p data-i18n="ja">
        <strong>ano-oka（あの丘の向こうへ）</strong>は、<em>3D の草原</em>をひつじが走り続けるブラウザゲームです。
        決まったコースはなく、好きな方向へ曲がりながら進みます。
        転がってくる干し草ロールや歩き回るうしを、よけたり<em>ジャンプ</em>で飛び越えたりします。
      </p>
      <p data-i18n="en" lang="en">
        <strong>ano-oka (Beyond That Hill)</strong> is a browser game where a sheep keeps running across a <em>3D meadow</em>.
        There is no fixed course; you steer wherever you like.
        Dodge rolling hay bales and wandering cows, or <em>jump</em> right over them.
      </p>
      <p data-i18n="ja">
        障害物は最初ほとんどなく、走った距離に応じて増えていきます。
        キーボードでもタッチでも操作でき、PC でもスマホでも遊べます。
      </p>
      <p data-i18n="en" lang="en">
        There are hardly any obstacles at first, and more appear the farther you run.
        It works with a keyboard or with touch, so you can play on a PC or a phone.
      </p>
    </div>
    <aside class="split-side">
      <p class="side-title" data-i18n="ja">技術スタック</p>
      <p class="side-title" data-i18n="en" lang="en">Tech stack</p>
      <div class="project-tags">
        <span class="tag">HTML / CSS / JavaScript</span>
        <span class="tag">three.js</span>
        <span class="tag">GitHub Pages</span>
      </div>
    </aside>
  </div>
</section>

<section class="focus">
  <h2 data-i18n="ja">できること</h2>
  <h2 data-i18n="en" lang="en">What it does</h2>
  <ul class="focus-list focus-list-2">
    <li>
      <h3 data-i18n="ja">2つのモード</h3>
      <h3 data-i18n="en" lang="en">Two modes</h3>
      <p data-i18n="ja">「のんびり」はぶつかっても終わらず、好きなだけ走れます。「チャレンジ」は干し草・うし・岩にぶつかったら終わりで、だんだん速くなります。</p>
      <p data-i18n="en" lang="en">In Relaxed mode, bumping into things doesn't end the run, so you can go as far as you like. In Challenge mode, hitting hay, a cow, or a rock ends it, and the pace keeps picking up.</p>
    </li>
    <li>
      <h3 data-i18n="ja">動物ごとによけ方がちがう</h3>
      <h3 data-i18n="en" lang="en">Each animal needs its own dodge</h3>
      <p data-i18n="ja">小さなブタは1段ジャンプで越えられます。草原を一直線に駆け抜けるウマは背が高いので、2段ジャンプか横によけます。</p>
      <p data-i18n="en" lang="en">A small pig can be cleared with a single jump. A horse gallops straight across the meadow and stands tall, so you need a double jump or a step to the side.</p>
    </li>
    <li>
      <h3 data-i18n="ja">オオカミが追いかけてくる</h3>
      <h3 data-i18n="en" lang="en">Wolves give chase</h3>
      <p data-i18n="ja">しばらく走るとオオカミが出て、近づくと追いかけてきます。ひつじより速いものの数秒で疲れてあきらめるので、飛び越えるか、早めに曲がって振り切ります。</p>
      <p data-i18n="en" lang="en">Run far enough and wolves appear, chasing you when you get close. They are faster than the sheep but tire and give up after a few seconds, so jump over them or turn early to shake them off.</p>
    </li>
    <li>
      <h3 data-i18n="ja">走った距離を残す</h3>
      <h3 data-i18n="en" lang="en">Keep your distance record</h3>
      <p data-i18n="ja">ベスト記録はブラウザ（localStorage）に保存されます。走った距離は X にポストでき、画面上部の矢印がスタート地点の方向を教えてくれます。</p>
      <p data-i18n="en" lang="en">Your best record is saved in the browser (localStorage). You can post your distance to X, and an arrow at the top of the screen points back to where you started.</p>
    </li>
  </ul>
</section>
