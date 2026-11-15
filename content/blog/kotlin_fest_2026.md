---
title: "Kotlin Fest 2026に参加・登壇した話"
date: 2026-11-16T00:44:12+09:00
draft: false
tags: [ "技術" ]
---

今年で三回目

[2024](/blog/kotlin_fest_2024/)<br>
[2025](/blog/kotlin_fest_2025/)

2026年11月14日に開催されたKotlin Fest 2026に参加・登壇してきました。

## Kotlin Fest

https://2026.kotlinfest.dev/

言わずもがな。Kotlinを愛でましょう

## 登壇内容

[「将来の標準フォーマッター？ktfmtを深堀る」](https://2026.kotlinfest.dev/sessions/session-16)というタイトルで登壇してきました。

<iframe class="speakerdeck-iframe" frameborder="0" src="https://speakerdeck.com/player/4f63f29427ad4cb5a0aa752ca8cfbf78" title="将来の標準フォーマッター？ktfmtを深堀る" allowfullscreen="true" allow="web-share" style="border: 0px; background: padding-box padding-box rgba(0, 0, 0, 0.1); margin: 0px; padding: 0px; border-radius: 6px; box-shadow: rgba(0, 0, 0, 0.2) 0px 5px 40px; width: 100%; height: auto; aspect-ratio: 560 / 315;" data-ratio="1.7777777777777777"></iframe>

Kotlin Conf 2026でktfmtがKotlinの標準になると発表されたので、気になって調査したことを発表しました。

ありがたいことに、ask the speakerセッションに聴講していただいた方が来てくださったり、懇親会でktfmtについて議論する機会があったりと、発表して良かったな、と思えました。

今年も当日までにスライドを完成させておらず、発表2時間前に全てのスライドが揃い、登壇直前まで壇上でスクリプトを書いていました（が、間に合いませんでした）。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">スライド完成してませんが寝て明日の5時からやります！</p>&mdash; task (@getupmax) <a href="https://x.com/getupmax/status/2121268262524858516?ref_src=twsrc%5Etfw">November 13, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

また、プロポーザルを投げた段階ではktfmtの移行はしておらず、通ってから急いで移行して知見を溜めた、という裏話もあります。

## 聴講したセッション

### [Tales from Kotlin](https://2026.kotlinfest.dev/sessions/invited-talk)

おなじみ、JetBrainsのヤンさんのセッションです。

Kotlinの言語開発チームがどのように考えながら機能追加を行なっているかを聞けました。

現在設計中のいくつかの機能についても話を聞け、とくに`immutable value class`と`copy val`は興味があるので、早く使えるようになってほしいです。

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">immutable value class !? #KotlinFest</p>&mdash; task (@getupmax) <a href="https://x.com/getupmax/status/2121433720339276032?ref_src=twsrc%5Etfw">November 14, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

また、ask the speakerのあとに一緒に昼食をとる機会があり、セッションの内容に関係ない話も聞けたのは良い体験でした。

### [FIR Checkerで始めるAI時代のガードレール設計](https://2026.kotlinfest.dev/sessions/session-07)

こちらもおなじみのkitakkunさんの発表です。

FIRを拡張して、コンパイル時にルール違反をコンパイルエラーで落とす、という内容だったという記憶です。

メンテが辛そうなことを除けば、実行時間や強制力といった観点から特に有効そうだと感じたので、簡単にルールを追加できるフレームワークの出現が望まれますね。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">FIRいじいじエージェントほしいなぁと思ったけど、どんぴしゃなskillが公開されてた
#KotlinFest #fun</p>&mdash; task (@getupmax) <a href="https://x.com/getupmax/status/2121491388823228494?ref_src=twsrc%5Etfw">November 14, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

### [Arrowで学ぶ、関数型っぽくない関数型プログラミング](https://2026.kotlinfest.dev/sessions/session-20)

前回までKotlin Festの代表を務めていたたろうさんの発表でした。

Arrowで見られるdo記法的な書き方にDirect Styleという名前がついていることを初めて知りました。

僕自身もあの記法が好きなので、Kotlinの構文として採用されることを切に願っています。

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">Kotlin側でdo記法をご用意してほしい #KotlinFest #val</p>&mdash; task (@getupmax) <a href="https://x.com/getupmax/status/2121538353669845342?ref_src=twsrc%5Etfw">November 14, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

## 最後に

今年はスライド準備とスポンサーブースの対応で、多くのセッションを見ることはできませんでしたが、運営の方が爆速で録画をアップしていただいたおかげで、あとから確認できそうです。

Kotlin Festに参加した全ての方にお礼申し上げます。
特に、運営の方々はありがとうございました。

来年の開催は厳しい（28年の頭くらいになりそう）という話でしたが、無事開催されることを祈っています。
