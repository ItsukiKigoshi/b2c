# Born to Contribute
- The Podcast for learning software/network from Scratch with Itsuki Kigoshi &amp; Eisuke Sema

# 要旨

* 瀬間と技術Podcastがやりたい！  
* アイデアと学んだことを共有する場  
  * 硬派な「[ゆるコンピュータ科学ラジオ](https://podcasts.apple.com/jp/podcast/id1604353315)」であり「[ムーザルのプログラミング絶望ラジオ](https://podcasts.apple.com/jp/podcast/id1859071496)」  
* とりあえず木越がテーマを持ってくるから，好き勝手喋ろう  
  * 流行りのセキュリティ情報などは主題にせず，雑談とタイトルに時事ネタを取り込みつつ何年後かに聞いても良い内容にしよう  
  * 瀬間はネタ作るのがキツかったら聞いてくれるだけでもいいよ  
  * 木越が瀬間のキャンパスに出向きましょう  
* コメント欄, 訂正はGitHub Issuesへ

## **形式**

* ビデオPodcast  
* 10回分くらいはネタ切れないくらい用意した状態で開始し，最低でも10回は撮ってシーズンを切る  
  * Podcastでシーズン作れる？  
  * 1エピソード10分くらいで3本取りとか  
  * 収録は紙のスクリプトとペンで（台本テンプレはTypstで用意）  
* 毎回何か問いを提示して，それに答える形にしよう？  
  * 例: なぜJavaScriptは長らくWebブラウザで唯一実行可能な形式であり続けたか?  
* 台本はペライチにしてスライド大変だから用意しない  
* 短期間で集中して撮りきっちゃう，だらだらしない．（大学1学期で2シーズンくらい）
* 高レイヤー（シミュレーション，統計，動画編集，Webアプリ）の興味からはじまる木越と，低レイヤー（自宅サーバ，C，マイコン）の興味から始まる瀬間のコントラストが良い感じに面白さに繋がると良い

## **TODOs**

- [ ] どこで収録するか？  
  - [ ] ICU monodukuri Lab  
  - [ ] 瀬間の大学  
- [ ] カメラ用意する  
- [ ] マイクどうする？  
- [ ] RSSフィードとエピソードの音声情報はセルフホストする  
  - [ ] ソースはOpenに公開してネタもそこ (git) で保管  
  - [ ] Cloudflare  
    - [ ] R2: 動画/音声/写真/RSS  
    - [ ] Workers: APIとドキュメント（Static Assetsとして配信）  
    - [ ] D1: エピソード情報  
  - [ ] 公開済みエピソードとその参考文献一覧もAstro Starlightなどで誰でもWebで読める  
- [ ] アートワーク作る
  - [ ] 各回のカバーはミーム？

## **タイトル案**

1. "Open Source Capricci"  
2. **"Born to Contribute" (b2c)**: 決定！
3. “From Scratch”

## **シーズン案**

高レイヤーから低いところへ．

### **Season 1: Languages**

Goal: 世の中にあるプログラミング言語に"Hello World"しよう

| \# | Title | Goal | Topics | Exercise |
| ----- | ----- | ----- | ----- | ----- |
| 1 | **JavaScript** | Webブラウザで唯一実行可能な（だった）言語で何が出来るか，そしてそれをどのように拡張しようとしてきたか歴史を知ろう | Engine: V8, SpiderMonkey, JavaScriptCore ES2015 CommonJS vs. ES Modules AltJS: CoffeeScript, TypeScript DOM操作とは jQuery React, Vue, (Svelte, Solid) | Vanilla JavaScriptでフォームを作ってみよう 作ったフォームが動くブラウザをRustで作ろう |
| 2 | **HTML/CSS** | 素のHTML/CSSで美しいWebサイトを作ろう | \- 進化したCSSの機能を見よう \- ProgrammingではなくMarkup言語だけどね \- Markdown | Vanilla HTML/CSSで最高のブログサイトを作ろう |
| 3 | **Python**(/R) | Python(/R)でデータ解析をしてみよう | \- Pythonの嬉しさを語ろう \- Pythonがなぜここまで重いのか考えよう \- Pythonの型 \- 静的型付け vs. 動的型付け | いまこそ手書きKaggleやってみよう |
| 4 | **C, C++, Rust, Assembly** | 機械語やそれに近い高水準言語の嬉しさを感じよう | \- メモリ管理とガーベージコレクション \- C++ 	\- Unreal \- 競技プログラミング（瀬間?） | \- メモリーリークを起こして，それを解決しよう \- ArduinoでLチカしよう |
| 5 | **Fortran，BASIC，COBOL, Perl** | 歴史的な言語を概観しよう | \- フォートラン，BASIC，Perl，COBOL 		\- ウォズニアックのBASIC interpreter |  |
| 6 | **Kotlin & Java, C\#** | オブジェクト指向の嬉しさを理解しよう | \- Objective-C, Swift \- オブジェクト指向 \- .NETとは? vs. JVM \- C\# 	\- Unity | Kotlin, Javaで動作するWebバックエンドを書いてみよう |
| 7 | **Ruby, PHP, Go** | （かつての）Webバックエンドを感じよう | \- Ruby on Railsの時代 \- DHH, Matz \- PHPの時代 \- Wordpress \- Laravel | PHP, Ruby, GoでTODOアプリを作ってみよう |
| 8 | **SQL** | データ操作しよう | \- 読書回: 『達人DB』（全3回とか？: 一回の収録で撮りきれる範囲で） \- SQLite, MySQL, PostgreSQL \- NoSQL | SQLデータベースをセルフホストして連絡帳を構築しよう |
| 9 | **おまけ: WASM** |  | \- ブラウザ史 \- Flash \- OpenGL \- WASMの中身 | WASMでゲームを作ろう |

### **Season 2: Network**

Goal: Cloudflareに俺はなる！

| \# | Title | Qs | Topics | Exercise |
| ----- | ----- | ----- | ----- | ----- |
| 1 | **World Wide WebとHTTP** | どこまでがWWW？ | \- TCP/IP \- TLS (SSH) \- ティムバーナーズリーとCERN \- どこまでがWWW？ 		\- iMessageの通信やApp Store, ネイティブアプリの内部通信もWWW? 		\- HTTPS通信でプロバイダ経由の通信をすれば全てWWW?それともWebブラウザで見られるものがWWW? 		\- メールはプロトコルが違うよね？でもパケットの通り道はWWWと一緒？ |  |
| 2 | **DNS** | WWWにどうやって接続するか？ | \- 権威DNSサーバ \- DNSレコード \- whois | DNSサーバをセルフホストしよう |
| 3 | **Server** | WWWにどうやってファイルを公開するか？ | \- Edge Function Runtime \- nginx | ファイルサーバをセルフホストしよう |
| 4 | **CDN** | WWWからのリクエストにスケーラブルに応答する | \- Akamai \- Anycast \- Cloudflare \- [Netflix](https://openconnect.netflix.com/ja_jp/) | CDNをセルフホストしよう |
| 5 | **Email** | インターネットでメッセージをやりとりしよう | \- SMTP/IMAP \- WWWとの違い | メールサーバをセルフホストしよう |
| 6 | **VPN, Reverse Proxy** | WWWを使うとどんな情報が送信されているのか？ | \- WWWをセキュアに利用しよう \- ipconfig (?), dig, traceroute等々 | Wiresharkでパケット解析して，相方の通信を傍受しよう VPNサーバをセルフホストしよう |
| 7 | Human Verification | 人間とは何か？（インターネットにおいて） | \- reCAPTCHA, CAPTCHA, Turnstrail, メガネを持っている帽子のキャラクター | 初期のCAPTCHAを突破してみよう，突破できないように改良する方法を考えて実装してみよう |
|  |  |  |  |  |

* ロードバランサ: どうやって映画予約サイトの待合室で順番に入れて再読み込みを減らすか？

### **Season 3: Operating System**

Goal: 「OS完全に理解した」にしよう

| \# | Title | Qs | Topics | Exercise |
| ----- | ----- | ----- | ----- | ----- |
| 1 | **Linux** | なぜLinuxは世界で一番使われる\*OSなのか | \- kernel \- 推しDistroを愛でよう 	\- Red Hat, Fedoraの美しさを語りたい 	\- Nix 	\- Ubuntu | \- Linux Kernelをコンパイルしよう |
| 2 | **Android** | 世界一ユーザが多いUNIX-likeとしてのAndroidの理想と限界は？ |  | カスタムROMやADBでAndroidのLinux層を覗いてみよう |
| 3 | **macOSとUNIX** | macOSがUNIXである嬉しさとは？ | \- UNIX哲学 \- Apple I: もともとmacOSはUNIX系統ではなかった (\<= MacOS 9 ) \- NeXT STEP 	\- Darwin \- openBSD/freeBSD |  |
| 4 | **仮想化** | 仮想化すると何が嬉しいのか？ | \- proxmox \- Docker \- Kubernetes? \- WSL |  |

### **Season 4: Open Source Software**

Goal: 歴史と文化を知った上で「俺，そのOSSにコントリビュートしたことあるよ」になろう

| \# | Title | Qs | Topics | Exercise |
| ----- | ----- | ----- | ----- | ----- |
| 1 | **Browser** | なぜあなたがChromeを使うべきではないか？ | \- Chrome, Webkit, Gecko \- Opera |  |
| 2 | **IDE/Editor** | エディタの良さは何で決まるのか？ | \- JetBrains \- .NET Visual Studio \- Xcode \- Zed 	\- Atom \- VSCode \- Vi/Vim/Neovim \- nano \- おまけ: Note Taking \- Evernote \- Obsidian \- txtファイル |  |
| 3 | **バージョン管理システム** | なぜエンジニアはGitが好きなのか？ | \- Subversionとか \- Git \- jujutsu |  |
| 4 | **パッケージマネージャ** | なぜインストーラでソフトウェアをインストールしてはいけないのか？ | \- dnf, homebrew, nix, winget |  |
| 5 | **GNOMEとKDE** | GNOME?KDE?なにそれ美味しいの？ いいえ，フリーソフトウェアの行き着く2つの理想郷です | \- [KDE: The Documentary](https://www.youtube.com/watch?v=1Vyzla9mx4g) | GNOMEにコントリビュートしてみよう |
| 6 | **Wikipedia** | 世界最大の百科事典がOSSである必然性とは | \- Wikipediaの理念 | \- Wikipediaを編集しよう 	\- [ボブアイガー](https://ja.wikipedia.org/wiki/%E3%83%9C%E3%83%96%E3%83%BB%E3%82%A2%E3%82%A4%E3%82%AC%E3%83%BC)のWikipedia日本語版を拡充したい 	\- Wikipediaの編集ポリシーを理解しよう |
| 7 | **おまけ: OpenStreetMap** |  |  | 近所をOSMで編集してみよう |
| 8 | **おまけ: Computer Simulation/Renderer** |  | \- レンダラーの世界 	\- DreamWorks, Disney, Pixar, Sony Animation Studio, Illumination 	\- CGアニメの不気味の谷 	 \- 近年でも Snow White. 	 \- Image Movers 	 \- 少年マイロの火星冒険 	 クリスマス・キャロル 	 \- ポーラー・エクスプレス 	\- ルック（フォトリアルvsコミック） 	\- レンダラー作る \- Blender \- Pixar/Disneyの論文 	\- OpenUSD 	\- Fazt 	\- ジョブズと映画 \- シミュレーション天文学 | Renderを作ってみようBlenderでモデリング/シェーディング→自作レンダラで書き出し，2人の成果物を比べる, AI使用可だがコピーペースト禁止で模写 |

### **その他のアイディア**

* 哲学  
  * OSSライセンスの種類と歴史  
  * Single Source of Truth  
  * DRY原則  
* 演習  
  * "OSSのbugをfixする回: コードよりも人間同士のコミュニケーションやマナー，イシューのテンプレの方が大切だろう  
* 雑談  
  * スマホの話  
  * 音楽プレイヤー  
  * Messaging Apps  
    * あなたが今すぐLINEを辞めるべき理由  
      * LINEヤフーとプライバシー（metaと対応させながら）  
      * 技術的に遅れている点: 広告配信，データ主権  
    * 世界のMessengerアプリ: Telegram, Discord, RCS/SMS/iMessage, WhatsApp  
    * Signal  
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