---
marp: true
lang: ja
theme: default
paginate: true
size: 16:9
---

<style>
section.top, section.crosshead, section.end {
  justify-content: center;
  text-align: center;
}
.src {
  position: absolute;
  right: 80px;
  bottom: 22px;
  font-size: 16px;
  color: #8a8f98;
}
.refs { margin-top: 40px; }
.refs li { font-size: 24px; }
.refs li + li { margin-top: 10px; }
.refs a { font-size: 18px; color: #1f5fbf; }
.more {
  margin-top: 48px;
  font-size: 20px;
  color: #5b6370;
}
.more a { color: #1f5fbf; }
.box.alt strong { color: #e8590c; }
.hl {
  color: #e8590c;
  font-weight: 700;
}
section.act {
  justify-content: center;
  text-align: center;
  background: #eef4fc;
}
section.act h1 { font-size: 2em; }
section.agenda li { font-size: 38px; font-weight: 700; margin-top: 14px; }
section.act p { color: #5b6370; font-size: 30px; }
section.crosshead h1, section.end h1 {
  font-size: 2.2em;
  line-height: 1.35;
}
section p:has(> img) {
  margin-top: 36px;
}
section blockquote p {
  margin: 0;
}
section blockquote p + p {
  margin-top: 12px;
  color: #5b6370;
}
section blockquote {
  font-size: 24px;
  margin: 48px 0;
  padding: 18px 28px;
  border: 2px solid #c9d6ea;
  border-radius: 14px;
  background: #f3f7fd;
  color: #2b2f36;
}
.cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 28px;
  margin: 48px 0;
}
section > .box {
  margin-top: 48px;
}
.box {
  padding: 18px 28px;
  border: 2px solid #2b2f36;
  border-radius: 18px;
  font-size: 26px;
}
.box p, .box ul {
  margin: 0;
}
.box p + ul, .box p + p {
  margin-top: 8px;
}
.box strong {
  color: #1f5fbf;
}
.box.dark {
  background: #2b2f36;
  color: #fff;
}
.box.dark strong {
  color: #ffb547;
}
.box .big {
  font-size: 64px;
  font-weight: 700;
  line-height: 1.2;
}
</style>

<!-- _class: top -->
<!-- _paginate: false -->

# Opsしかやってこなかった私が<br>Devに染み出してみたら

〜 You build it, you run it. を実感するまで 〜

### 2026/12/16 Ops-JAWS Meetup44

濱野悠介

<!--
（台本）
よろしくお願いします。
「Opsしかやってこなかった私が、Devに染み出してみたら　You build it, you run it. を実感するまで」というタイトルで発表させていただきます。よろしくお願いします。

re:invent 直後なので新サービスの紹介とかも考えたのですが、ともぞん様や他の OpsJAWS の運営メンバーが私なんかより分かりやすく説明してくれるはずと思ったので、今回の話にしてみました。若干ポエム気味なのと AWS 要素が薄めですが許してください。現状 Ops をメインでやられていて Dev 側にも挑戦したいと思っている方には参考になるかなと思います。

-->

---

# 自己紹介

濱野悠介（ソフトウェアエンジニア）

- X：@yhamano0312
- 2年ぶりの登壇で緊張してます！

![bg right:38% 62%](./images/profile.jpg)

<!--
（台本）
濱野といいます。ソフトウェアエンジニアをしています。
直近育休とかで長期で休んでおり、2年ぶりくらいの登壇で緊張していますが温かい目で見ていただければと思います。
-->

---

<!-- _class: crosshead -->
<!-- _paginate: false -->

# みなさんは<br>Dev と Ops<br>どちらですか？

<!--
（台本）
さっそくですが、会場のみなさんに質問です。
普段のお仕事、Dev と Ops、どちらがメインですか？
OpsJAWS Meetup なので Ops が多いのかなと思うんですが、Ops だよっていう方、、Dev だよって方、、いや DevとOps 両方やってるぜって方、、ありがとうございます

-->

---

# Ops から始めたキャリア

エンジニアキャリアのスタートは Ops

- Dev に染み出して、やれることが増えた
- Dev と Ops の両方の観点で見られるように
- 今日の話をみなさんが Dev へ一歩踏み出すきっかけに

<!--
（台本）
私はというとエンジニアのキャリアを Ops から始めています。
そこから少しずつ Dev に染み出していって、やれることも、見れる領域も増えてきました。
振り返ると Dev に染み出してよかったことが多かったように思います。
OpsJAWS の運営をしていて多くの参加者の方とコミュニケーションさせて頂く機会があるのですが、Ops 専任でやられている方もまだまだ多くいる印象があります。Dev を経験すると見える景色が変わるという実体験があるので今日はその一端を紹介してみなさんが Dev に一歩踏み出すきっかけになればうれしいです。
-->

---

<!-- _class: agenda -->

# アジェンダ

- 第1部　SIer で Ops 一筋
- 第2部　Dev と Ops の壁が無いチームへ
- 第3部　全社横断のガバナンス
- 第4部　プロダクト開発チームへ

<!--
（台本）
今日は、この4部の流れでお話しします。
-->

---

<!-- _class: act -->
<!-- _paginate: false -->

# 第1部　SIer で Ops 一筋

2015〜2020

<!--
（台本）
まずは第1部、2015年からの SIer 時代の話です。
-->

---

# Ops!Ops!Ops!!!

来る日も来る日も Ops 漬けの日々

- システム運用に関する定義書・設計書・手順書をこしらえる日々
- Dev と Ops がくっきり分離

<!--
（台本）
ops!ops!ops!!!
ということでこの時は来る日も来る日も運用関連業務を多くやってました。
システム運用に関する各種定義書、設計書、手順書をこしらえることが中心でしたかね。
当時の環境だとDev と Ops がくっきり分かれていて、Dev は AWS に対する権限が付与されていなかったり、Ops もアプリケーションコードを見にいくことさえ無かったと思います。

-->

---

<!-- _class: crosshead -->
<!-- _paginate: false -->

# それで、<br>何か困ったの？

<!--
（台本）
じゃあ、Ops だけやっていて何に困っていたのか。
-->

---

# インフラしか見ていなかった

監視も可用性も、アプリケーションの中身を知らないまま設計

<div class="cols">
<div class="box alt">

**監視**

インフラメトリクス中心の監視設定

</div>
<div class="box">

**可用性**

クラウドサービスが公表する数値の羅列

</div>
</div>

ユーザーやアプリケーションに沿った測定や監視は考えられていなかった

<!--
（台本）
一言でいうと、アプリケーションのことを把握しないまま、インフラだけを見て仕事していました。
たとえば監視。CloudWatch で監視回りを設計/運用することが多かったのですが、対象としてはインフラのメトリクスが中心でした。
インフラメトリクスのみだとユーザーに影響が出ているか判別できず、アラートが鳴っても、すぐ対応すべきか様子見でいいのかを判断できません。
可用性に関しても、例えば非機能要件定義では AWS が公表している数値を並べているだけでした。
アプリケーションがどう動いていて、どんな特性があるのか。アプリケーションのことをを踏まえた可用性の定義も観測も、まったくできていませんでした。
-->

---

# Dev と Ops のあいだの壁

Amazon CTO の Werner Vogels、2006年のインタビューより

> The traditional model is that you take your software to the wall
> that separates development and operations, and throw it over and then forget about it.
>
> 従来のやり方では、開発と運用を隔てる壁までソフトウェアを持っていき、
> 壁の向こうへ放り投げて、あとは忘れてしまう。（拙訳）

<div class="src">https://queue.acm.org/doi/10.1145/1142055.1142065</div>

当時の自分の立ち位置は、まさにこの壁の運用側

<!--
（台本）
ここで Amazon CTO のワーナーの、2006年のインタビューを紹介させてください。
従来のやり方では、開発と運用を隔てる壁まで、ソフトウェアを持っていって、壁の向こうへ放り投げて、あとは忘れてしまう。とワーナーは言っています。
当時の私は、まさにこの壁の運用側にいた状態ですね。
-->

---

<!-- _class: crosshead -->
<!-- _paginate: false -->

# 壁の無いチームって、<br>どんな感じ？

<!--
（台本）
壁の無いチーム、つまり DevOps 文化が根付いたチームと言えると思いますが、どういったメリットがあってどう嬉しいのか当時の自分は知識として持っていたと思いますが、体験してはいなかったので解像度が低い状態だったと思います。

-->

---

<!-- _class: act -->
<!-- _paginate: false -->

# 第2部　Dev と Ops の壁が無いチームへ

2021〜2022

<!--
（台本）
そんな私が、転職して DevOps 文化が根付いたチームに join することになります
-->

---

# 全員がコードで会話するチーム

Ops も含めて全員がコードを読み書きするチーム

- やり取りは基本的にコードベース
- Dev と Ops は緩い役割分担で、必要なら越境
- ドキュメント中心でやってきた身には大きなカルチャーギャップ

<!--
（台本）
入ったチームは、Ops の人も含めて全員がコードを読み書きできるチームでした。
コミュニケーションも基本的にコードベースです。
Dev と Ops という緩い境界はあったんですが、あくまで役割分担で、Ops の人でも必要なら越境して Dev の仕事をしていました。
ずっとドキュメント中心でやってきた私は、カルチャーギャップをすごく感じました。
-->

---

# 何も分からない！

チームの会話に飛び交う技術用語

![w:1120](./images/confused-terms.svg)

<!--
（台本）
ここに出てきているような今までほぼ扱ってこなかった技術やプラクティスを前提としたチームで、正直何も分からない、という状態でした。
そんな私が join してすぐにパフォーマンスを出せるわけもなく、他のメンバーなら数時間で終わるタスクに、数日かかる状態でした。当時はめちゃめちゃ焦ってストレスもかなりかかっていた記憶です。
-->

---

# 分からないことを地道に1つずつ理解していく

近道は無く、分からないことを1つずつ時間をかけて理解

- コードの読み書きに慣れ、Dev 側の機能開発にも参加
- オンコールも担当し、作ったものを自分で運用する立場に

<!--
（台本）
じゃあ何か秘訣があったかというと、正直ありません。
何か1つで劇的に改善した、ということはなくて、分からないことを1つずつ、Why も含めて時間をかけて理解していった記憶があります。
そうやってコードがある程度読み書きできるようになってきて、Dev 側にも入って機能開発をするようになりました。
オンコールも担当するようになって、自分で作ったものを自分で運用する、という立場になってきました
-->

---

<!-- _class: crosshead -->
<!-- _paginate: false -->

# それって、<br>何が嬉しいの？

<!--
（台本）
作る人が運用もする。それって何が嬉しいのか。
-->

---

# You build it, you run it.

> Not at Amazon. You build it, you run it.
> This brings developers into contact with the day-to-day operation of their software.
> It also brings them into day-to-day contact with the customer.
>
> Amazon では違う。作った人が運用する。それによって開発者は、
> 自分のソフトウェアの日々の運用にも、お客さんにも日々触れるようになる。（拙訳）

<div class="src">https://queue.acm.org/doi/10.1145/1142055.1142065</div>

作った人が日々の運用とお客さんに触れることで、<strong class="hl">サービスの質が上がる</strong>、という話

<!--
（台本）
先程紹介したワーナーのインタビューで You build it, you run it.（ゆーびるでぃっ、ゆーらにっ）が紹介されています。
これは知っている方も多いと思いますが、開発者が運用も行う  という Amazon の文化です。
開発者が日々の運用に触れて、お客さんにも日々触れることで、サービスの質が上がる、という話です。
この文化が表していることを当時のチームで認識できたことがいくつかありますが、そのうちのひとつとして監視改善周りがあります。
-->

---

# アプリケーションのエラーをアラートに

アプリケーションの中身から「すぐ対処すべきエラー」を判断してアラートに

![w:960](./images/monitor-1.svg)

<!--
（台本）
アプリケーションのコードを書いていると、このエラーは即座に気づいてハンドリングしないといけない、だからアラートを設定するという動きができていました。
インフラのメトリクスのみを監視していた時よりもよりユーザー影響が発生する部分に注力した監視ができるようになりました。
-->

---

# ランブックで手順を残す

ユーザーへの影響と、確認・実行すべきことをランブックに

![w:960](./images/monitor-2.svg)

<!--
（台本）
次に、アラートを受け取っても、何をすればいいか分からないと意味がありません。
ユーザーにどういう影響が出ていて、何を確認して、何を実行すればいいのか。それをランブックとして整備して、アラートに紐づけることで知識や経験が無いメンバーであってもアラート対応ができる文化を作り上げることに注力していました。
-->

---

# 毎回同じ対応なら自動化しちまおう

アラートの元になるイベントを起点に動く job で、対応を自動化

![w:960](./images/monitor-3.svg)

<!--
（台本）
そうやって運用していると、あれ、このアラート毎回同じ対応してるな、と気づいてきます。
だったら、アラートの元になるイベントをトリガーにして動く job を作って、自動化しちまおう。
このように Dev と Ops の両方を自分でやっているから、ここまで一貫して改善することができます。
-->

---
<!-- _class: crosshead -->
<!-- _paginate: false -->

# その経験、<br>Ops でも効くの？

<!--
（台本）
こういった Dev と Ops の両方の経験が Ops メインの仕事にも活用できた話があるので紹介します。
-->

---

<!-- _class: act -->
<!-- _paginate: false -->

# 第3部　全社横断のガバナンス

2023

<!--
（台本）
プロダクトにおける開発運用とは打って変わって全社横断で関わるシステム運用を担当していた時の話です。
-->

---

# 100以上の AWS アカウントの権限管理

全社横断のガバナンス担当として

- 複数の事業部やプロダクトが使う AWS Organizations（100+ アカウント）
- IAM Identity Center で、人に紐づく権限を一元管理

<!--
（台本）
複数の事業部やプロダクトが使っている、100以上のアカウントがある AWS Organizations に IAM Identity Center を入れて、人に紐づく権限を一元管理する仕組みを設計/実装/運用する立場でした。IAM Identity Center はざっくり説明すると Organization 内のアカウントアクセス権限を一元管理するサービスです。
-->

---

# 利便性とセキュリティの塩梅

両方の経験があったからこそ、両者の視点を取り入れた仕組みにできた

- Dev として、依頼を待たずに自分達で権限を設定したい
- Ops として、統制を効かせて運用したい
- 統制を効かせたまま利用者が自分達で設定できるセルフサービスの形で提供した

<div class="more">

詳細は Zenn「[AWS IAM Identity Center の権限設定をセルフサービス化しました](https://zenn.dev/mixi/articles/6b9df672ffc17e)」

</div>

<!--
（台本）
ここで悩んだのが、権限設定の利便性と統制のバランスをどうするかでした。
使う側、Dev としては、都度管理者に依頼して待つのは面倒で、自分達で権限を設定したい。
守る側、Ops としては、統制を保って関係ないアカウントの権限は触れないようにしたい。
アプローチとしては統制を効かせたまま Dev が自分達で設定できるセルフサービスの形にしました。
このプロジェクトでは Dev を担っている時に培ったエンジニアリングの考えを Ops にも適用できたから成功できたと思っています。
私はもうこの基盤の運用からは離れたんですが、当時の仕組みからほぼ変わらず、問題なく運用できていると聞いています。
仕組みの詳細はブログにまとめているので、よければ読んでみてください。
-->

---

<!-- _class: crosshead -->
<!-- _paginate: false -->

# じゃあ、今のチームは<br>壁ゼロなの？

<!--
（台本）
じゃあ、今の自分のチームはどうか。Dev と Ops の壁はゼロなのか。
-->

---

<!-- _class: act -->
<!-- _paginate: false -->

# 第4部　プロダクト開発チームへ

2024〜

<!--
（台本）
最後は今所属しているプロダクト開発チームの話です。
-->

---

# 見えない壁

2024年に今のチームへ Join、2026年から10名規模のチームのリーダー

- 組織として Dev と Ops の区別は無し
- それでも Ops の仕事は得意な人に集まりがち
- なんとなくロールで分かれた状態

<!--
（台本）
今は10名規模のエンジニアチームで、プロダクト開発をメインにしつつ、Dev も Ops もやる立場です。2026年からはエンジニアが10名規模のチームでリーダーをしています。
組織として Dev と Ops が分かれているわけではありません。
ただ、正直に言うと、Ops は得意な人がやりがちな状況です。みんな Dev はやっているけれど、Ops は特定のできる人がやっている。
組織上は分かれていないのに、雰囲気として Dev と Ops がロールで分かれてしまっている。見えない壁がある気がしています。
-->

---

# チーム全員で run it するために

Werner の同じインタビューより

> Each service has a team associated with it, and that team is completely responsible
> for the service—from scoping out the functionality, to architecting it,
> to building it, and operating it.
>
> 各サービスにはチームが付いていて、そのチームが機能の検討から設計、開発、
> 運用までサービスに全責任を持つ。（拙訳）

<div class="src">https://queue.acm.org/doi/10.1145/1142055.1142065</div>

個人ではなくチームに、Ops のケイパビリティを

<!--
（台本）
再度 Werner からの引用になりますがサービスごとのチームが、機能の検討から設計、開発、運用まで全部に責任を持つ、とも話しています。
今のチームでも、特定の人だけじゃなく、プロダクトを作ったメンバー自身がオーナーシップを持って運用までやれる状態にしたい。
個人ではなく、チームとして Ops のケイパビリティを持ちたいと考えています。
-->

---

# Dev のみんなを Ops へ

自分が Dev へ染み出した経験を、今度はチームが Ops へ染み出すきっかけに

- 私は Dev の現場に飛び込んで手を動かしながら身につけた
- 次はリーダーとして、メンバーが Ops に触れる機会を作る番
- どんな働きかけが効くのかはまだ模索中

<!--
（台本）
私は Ops から Dev へ染み出したことで、見れる観点がどんどん増えていきました。
今度は自分が今までやってきたことの逆、Dev が得意なメンバーに今度は Ops へ染み出してもらう。そのために、メンバーが Ops に触れるきっかけをどう作るか、リーダーとしてどう働きかけて、どういった文化を醸成していけば良いかを考えています。
正直、まだ模索中ですが、ここが今後の重要なテーマと考えています。
-->

---

<!-- _class: crosshead -->
<!-- _paginate: false -->

# とはいえ、<br>Dev って大変でしょ？

<!--
（台本）
ここまで聞いて、とはいえ Dev に染み出すのは大変でしょ、と思った方もいると思います。
-->

---

# 今は AI がいます！

自分は多くの時間をかけて分からないことを1つずつ解消

今は自然言語で何度でも質問でき、分かりやすい解説つき

Dev へ越境するハードルは、当時より低い

<!--
（台本）
私のときは、分からないことを多くの時間をかけて調査/学習して1つずつ潰していきました。
でも今は AI がいます。
自然言語で、分からない所を何度聞いても、分かりやすく解説してくれます。
Dev に越境するハードルは、当時より一定下がったと思っています。
-->

---
<!-- _class: crosshead -->
<!-- _paginate: false -->

# やれる所から<br>Devに染み出して<br>みませんか？

<!--
（台本）
Dev に染み出すと、Ops と Dev 両方の経験から課題解決にアプローチすることができます。
Ops しかやってこなかった私でも、染み出して本当に良かったと思っています。
みなさんも、やれる所から Dev に染み出してみませんか？
-->

---

<!-- _class: end -->
<!-- _paginate: false -->

# ありがとうございました！

<!--
（台本）
以上です、ありがとうございました。

-->

---

# 参考資料

発表で触れた資料

<div class="refs">

- "A Conversation with Werner Vogels", ACM Queue, May 2006
  https://queue.acm.org/doi/10.1145/1142055.1142065
- Ops JAWS Meetup#21 の発表資料（2022）
  https://speakerdeck.com/yhamano/speakerdeckyong-ops-jaws-meetup-21
- IAM Identity Center のセルフサービス化（Zenn）
  https://zenn.dev/mixi/articles/6b9df672ffc17e
- IAM Identity Center のセルフサービス化（JAWS PANKRATION 2024）
  https://speakerdeck.com/yhamano/self-service-implementation-of-aws-iam-identity-center-permissions

</div>
