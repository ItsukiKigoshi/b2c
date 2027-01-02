# Born to Contribute (b2c)
- The Podcast for learning software/network from Scratch with Itsuki Kigoshi & Eisuke Sema

# 要旨

* 瀬間と技術Podcastがやりたい！  
* アイデアと学んだことを共有する場  
	* 硬派な「[ゆるコンピュータ科学ラジオ](https://podcasts.apple.com/jp/podcast/id1604353315)」であり「[ムーザルのプログラミング絶望ラジオ](https://podcasts.apple.com/jp/podcast/id1859071496)」   
* コメント欄, 訂正はGitHub Issuesへ

## **形式**

* ビデオPodcast  
* 収録は紙のスクリプトとペンで
* 台本はペライチにしてスライド大変だから用意しない  
* 短期間で集中して撮りきっちゃう，だらだらしない．（大学1学期で2シーズンくらい）
* 高レイヤー（シミュレーション，統計，動画編集，Webアプリ）の興味からはじまる木越と，低レイヤー（自宅サーバ，C，マイコン）の興味から始まる瀬間のコントラストが良い感じに面白さに繋がると良い

## **TODOs**

- [ ] RSSフィードとエピソードの音声情報はセルフホストする  
	- [ ] ソースはOpenに公開してネタもそこ (git) で保管  
	- [ ] Cloudflare  
		- [ ] R2: 動画/音声/写真/RSS  
		- [ ] Workers: APIとドキュメント（Static Assetsとして配信）  
		- [ ] D1: エピソード情報  
- [ ] 公開済みエピソードとその参考文献一覧もAstro Starlightなどで誰でもWebで読める  
- [ ] アートワーク作る
	- [ ] 各回のカバーはミーム？

## Episodes

- メモリ管理とガーベージコレクション
- 自作DNS
- 自作CDN
	- Akamai
	- Anycast
	- Cloudflare
	- [Netflix](https://openconnect.netflix.com/ja_jp/)
- 自作DNS
- 自作メールサーバ
- 自作VPN
- 自作Edge Function Runtime: V8, SpiderMonkey, JavaScriptCore
* ロードバランサ: どうやって映画予約サイトの待合室で順番に入れて再読み込みを減らすか？
- Computer Simulation/Renderer
	- レンダラーの世界
		- DreamWorks, Disney, Pixar, Sony Animation Studio, Illumination\
	- CGアニメの不気味の谷
		- 近年でも Snow White.
		- Image Movers
			- 少年マイロの火星冒険
			- クリスマス・キャロル
			- ポーラー・エクスプレス
		- ルック（フォトリアルvsコミック）
	- レンダラー作る
		- Blender
		- Pixar/Disneyの論文
		- OpenUSD 
	- Fazt
	- ジョブズと映画
	- シミュレーション天文学
	- Renderを作ってみよう
		- Blenderでモデリング/シェーディング→自作レンダラで書き出し
		- 2人の成果物を比べる
		- AI使用可だがコピーペースト禁止で模写
* 哲学  
	* OSSライセンスの種類と歴史  
	* Single Source of Truth  
	* DRY原則  
* 演習  
	* "OSSのbugをfixする回: コードよりも人間同士のコミュニケーションやマナー，イシューのテンプレの方が大切だろう  
* デザイン言語  
	* Apple HIG  
	* Material Design  
	* "Accessibility"  
* 「PATHを通す」とは？  
* Lean  
* 暗号  
* みさを呼ぶ  
* 海底ケーブル  
* Appleの映像/音声圧縮技術: なぜFaceTimeは画質が綺麗なのか（論文読む）  
* ○○を読もうの回  
	* Zenn/GIGAZINE記事  
	* HackerNewsを深掘り  
	* StackExchange  
	* ArXiV論文  
	* SIGGRAPH論文  
	* RFC  
	* "誰のためのデザイン？"  
	* "Nudge"  
	* パターソン&ヘネシー "コンピュータの構成と設計"  
	* ヘネシー&パターソン "コンピュータアーキテクチャ 定量的アプローチ"