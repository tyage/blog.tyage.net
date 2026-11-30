---
title: "AIが解けないCTFの問題を作ることはできるのか"
date: 2026-11-30T00:00:00+09:00
type: post
---

AI、特にGPT 5.6 solの登場以降、AIがほとんどのCTFの問題を解けるようになってしまった。AIに解けない問題はないと言っても良いレベルである。

そんな中、AIに解けない問題を作れないだろうかと試行したのでその記録をば。完璧にうまく行ったとは言えないものの、アイデア自体は悪くなかったような気はする。

---

AIは明確なゴールがある問題に特に強い。Jeopardy形式のCTFであれば「フラグを取る」という判定可能なゴールがある。多くのCTFの問題には配布されたファイルがあり、AI自身でファイルを解析して、与えられた前提条件からゴールに近づく方法がないか、分析と実験を延々と繰り返すことができる。

逆に明確なゴールのない、例えば「脆弱性を探す」のような曖昧なタスクに対しては思ったような成果が出なかったりする。この場合、適当に「脆弱性」から連想できる有名なパターンをgrepするだけでよしとしたり、よく知られているツールを回して終わらせてしまう場合もある。

これを踏まえると、次のようなアプローチがCTFの作問におけるAI対策として考えられる。

1つは問題をブラックボックス化してしまうこと。もう1つは直接的な連想のできないアイデアを要求することである。

---

1つ目のブラックボックス化は分かりやすい。AIにソースコードを与えなければローカル環境での分析や実験が出来ないので、その能力を十分に発揮できない。しかしこれだけでは人間に解けてAIには解けないという塩梅にするのは難しい。AIもブラックボックス環境の動作から何かを連想することはできるし、延々と実験できることには変わりがない。作者のSNSや過去問にヒントがないか、メタ情報の探索も当然やる。もし人間だけに向けた情報を隠すならネットの中ではなく[山の中に埋める必要があるだろう。](https://www.mzyy94.com/blog/2015/04/16/netagent-mondai10/)

---

2つ目の「直接的な連想のできないアイデア」とは何か。

AIは書かれていることから関連する技術を推測するのが得意だが、書かれていないことを元に発想をするのは不得意なのではないか。検索しても出てこない、そして本文中にもヒントのないアイデアを自力で思いつくのは難しいはず。例えばデータベースにFLAGが保存されていればSQLインジェクションのような手法を探すだろうが、CTFの運営に賄賂を渡してFLAGを取るという発想が突然出てくることは考えづらい。

先ほどの例は極端だが、要は書かれていることからは直接連想出来ない、検索しても実験しても辿り着かないアイデアを入れるというアプローチである。

## Challenge 1: GraphQLの問題と見せかけてGoのJSON unmarshalの特性を使う問題

Mixtaskytter𝕏: https://alpacahack.com/daily-bside/challenges/mixtaskytterx

今年4月頃に作ったとき、当時最新だったOpus 4.7やGPT-5.4では解けなかった問題。

問題の構成としては、以下のような感じでGraphQLのクエリにインジェクションができるというもの。目的となるフラグ（非公開ポスト）を取るには単純なGraphQLインジェクションだけではうまくいかない。ここではGoで有名なGraphQLクライアントを利用しているのだけど、Goの `encoding/json` では大文字小文字を区別しないこと、 `userTweeyos` フィールドのあとに大文字の `UserTweeyos` フィールドがあると、前者のフィールドが上書きされるという仕組みを使わないと解けないようになっている。

https://github.com/tyage/mixtaskytterx/blob/main/challenge/cmd/web-server/main.go#L276-L292

```go
		// First, get user ID from username
		userQuery := fmt.Sprintf(`query { userByUsername(username: "%s") { id } }`, username)
		var userResult UserByUsernameResponse
		err := gqlClient.QueryWithToken(userQuery, token, &userResult)
		if err != nil {
			http.Error(w, "User not found", http.StatusNotFound)
			return
		}

		// Then get all tweeyos by user
		query := fmt.Sprintf(`query { userTweeyos(userId: "%s") { id content createdAt isPublic } }`, userResult.UserByUsername.ID)
		var result UserTweeyosResponse
		err = gqlClient.QueryWithToken(query, token, &result)
		if err != nil {
			http.Error(w, "Failed to fetch user tweeyos", http.StatusInternalServerError)
			return
		}
```

当時のAIはGraphQLインジェクションの問題から、Goの大文字小文字の問題へと結びつけるのが結構苦手そうで、なかなか解かせることができなかった。加えて `userResult` の結果でセカンドオーダーインジェクションをする必要があることでも結構混乱していたように思う。

ただ、この問題はその後登場したGPT 5.6 solには解かれてしまった。GoのJSON unmarshalの挙動自体は有名だし、ソースコードを解析していくと `encoding/json` にはたどり着くので隠しきることは難しかった。

## Challenge 2: XS-Leaksとして知られていないアイデアを使う問題

Dopa Secret: https://alpacahack.com/challenges/dopasecret

これはXS-Leaksの集合知である[XS-Leaks wiki](https://xsleaks.dev/)にもない、「特定の要素がfocusされた時にその要素の位置やgeometryが観測できる」という挙動を使ったテキストの復元テクニックを使う問題。

詳しい内容はこちらに記載している: https://blog.tyage.net/post/2026/2026-10-30-scroll-into-view-xs-leak/

この問題では「focus可能な要素」→「geometryの観測」→「テキストの復元のXS-Leak」という3要素を組み合わせる必要がある。GPT 5.6 solに解かせてみると、調査の過程で「focus可能な要素のgeometryが観測可能」という既知のissueには辿り着くケースはあったものの、それとXS-Leaksが（AIの知識においては）直接的に深く結びついてはいないため、XS-Leakを探す過程ではスルーしてしまうようであった。

ただし、少しでもこの関連付けのヒントがあると解けてしまうのには気をつけないといけない。例えば、今回の問題の初期案は次のようになっていた。

```html
<style>
  #secret {
    font: 700 48px/48px Georgia, serif;
    word-break: break-all;
  }
</style>
<a id="secret" href="#">${FLAG}</a>
```

問題が解きやすいように最初からGeorgia fontが指定されている。このfontはaからzの文字が全て異なる幅で構成されており、このことからAIはテキストのgeometry→XS-Leakという連想を成功させてしまう。結果、geometryを観測する方法を実験する中でfocus→geometryという方法に辿り着き、解けるケースが出てきてしまった。

そこで、改良として次のような構成にした。fontなどの初期CSSを問題文中から全て排除して、ユーザが自由に設定できるようにした。加えて、focus可能な要素もHTML上からは排除した。こうすると、「focus可能な要素」や「geometryの観測」という要素が問題文から連想出来なくなるというわけである。ユーザ自身でCSSを設定することで「focus可能な要素」と「geometryの観測」ができる状態を作らないといけない。

https://github.com/tyage/dopa-secret/blob/main/challenge/target/app.mjs#L30-L38

```html
<style>
  body { margin: 0; }
  #header { padding: 16px; background: #eee; }
</style>
<body>
<div id="header">Dopa Secret</div>
<div
  id="main"
  style="color: ${escapeHtml(style)};"
>${content}</div>
</body>
```

これをGPT 5.6 solを使って何度もテストしたところ、「解いて」「try harder」だけでは解くのが難しい問題になったと思う。まあ人間が解くのも結構難しい問題となってしまったかもしれないけど。

## IERAE CTF 2026 - FINAL for Humans Round 1

ということでこの問題を10月に IERAE CTF 2026 - FINAL for Humans Round 1 として出題することに。

しかしながら、本番直前になってMythos 5.1が公開され、Defense Accessでも使えるようになったので試したところ、Mythos 5.1は解けることが発覚。。。

何度かMythosでテストしたところ、scroll to text fragment（この問題とは関係ない）をテストする過程で、「focusすればいけるんじゃね？」ということにMythosくんは気づき始める。どうして？知識に取り込まれている？Defense Accessだと途中から続行を拒否するので解けなさそうだったが、たぶんRed Team Accessならそのまま解けるんじゃないだろうか。

うーんこれは最新のモデルだと瞬殺されてしまうなぁという不安を抱きながらイベント当日を迎えていたが、案の定First solveが30分で出てしまった。

スコアボード: https://alpacahack.com/ctfs/ierae-final-for-humans-1/scoreboard

しかし、終わってみると8時間のコンテストで解けたのは6/152人でした。何はともあれ、GPT 5.6 sol以上のモデル（AstraやMythos）が使える特殊なアクセスを持っていない状態で、特に工夫なく「解いて」だけで解かせる、というのは難しい問題が作れたのではないでしょうか。

---

しかしながら答えのあるJeopardy形式では、AIだけで解けない、人間のアイデアが必要という問題を作るのは非常に難しい。どうしたもんかねぇ。

加えて一番困るのが、AIにこういう問題やアイデアを作らせることが難しいってことなんだよね。