# 活動内容について

<details markdown="1">
<summary>目次</summary>

- [活動内容について](#活動内容について)
  - [概要](#概要)
  - [主な製作物・活動歴](#主な製作物活動歴)
  - [VRChatの更新情報の非公式翻訳、サポート等](#vrchatの更新情報の非公式翻訳サポート等)
  - [詳細](#詳細)
    - [VRChat用ギミック](#vrchat用ギミック)
      - [アニメーション同期システム](#アニメーション同期システム)
      - [アニメーション操作盤](#アニメーション操作盤)
      - [動画プレイヤー連携 BGM自動停止ギミック](#動画プレイヤー連携-bgm自動停止ギミック)
      - [アナログ時計](#アナログ時計)
      - [スイッチ数種類【説明付きUdon配布】](#スイッチ数種類説明付きudon配布)
      - [テレポーター【説明付きUdon配布】](#テレポーター説明付きudon配布)
      - [デジタル時計【Udon配布】](#デジタル時計udon配布)
      - [AreaBGMSwitcher](#areabgmswitcher)
      - [AreaBGMVolumeAdjuster](#areabgmvolumeadjuster)
    - [VRChat向けUnityエディタ拡張](#vrchat向けunityエディタ拡張)
      - [キセテネ for MA](#キセテネ-for-ma)
      - [VRCPhysBone-Relocator](#vrcphysbone-relocator)
      - [Upload without pre-check](#upload-without-pre-check)
    - [既存プロジェクトへの協力](#既存プロジェクトへの協力)
      - [ALCOM/vrc-get](#alcomvrc-get)
      - [Avatar Optimizer](#avatar-optimizer)
      - [Modular Avatar](#modular-avatar)
      - [QuoteBot](#quotebot)
      - [MisskeyEmojiBot](#misskeyemojibot)
    - [ギミック製作等でご協力したワールド/アセット等](#ギミック製作等でご協力したワールドアセット等)
    - [Misskey](#misskey)
    - [Qiita](#qiita)
    - [Zenn](#zenn)
    - [その他ツール・Bot](#その他ツールbot)
      - [AFK時に自動でミュートするOSCツール](#afk時に自動でミュートするoscツール)
      - [VRCLogDataCollector](#vrclogdatacollector)
      - [Discord to Misskey](#discord-to-misskey)
      - [mi-reminder](#mi-reminder)
      - [Server Controller](#server-controller)

</details>

## 概要
主にVRChatやMisskeyに関する活動を行っています。
- ギミックやツールの開発・配布
- バグ報告や機能提案、UX改善提案
- OSS活動
- VRChatの更新情報等の非公式翻訳
- ALCOM・AAO等のユーザーサポート、日本語翻訳、ドキュメント調整
- Misskeyサーバーの運営(副管理人・モデレーター)

特定の分野を専門としているというよりは、プロジェクトの状況やユーザーの需要に応じ、不足している機能や役割を補う形で活動していることが多いです。\
自身でツールを製作することもありますが、既存のプロジェクトにおいては、機能やUXの改善、ドキュメントの整備、issueの整理などを通じて他の開発者の活動を支援することが多いです。

このページでは、これまでの主な活動や製作物などについて記載します。\
製作物は[Booth](https://sayamame-beans.booth.pm/)や[GitHub](https://github.com/Sayamame-beans)、[VPMリポジトリ](https://sayabeans.github.io/vpm/)などで公開しています。(基本的に無料)

## 主な製作物・活動歴
- [アニメーション同期システム](#アニメーション同期システム)\
  SDK2からSDK3への移行に伴う需要から、Animatorの状態やパラメーターを同期するUdonGraph製ギミックを製作しました。\
  [黄金楽園](https://vrchat.com/home/world/wrld_2ebe7a5f-a0b0-4459-9452-1583480d9b43)や[ぽこピーランド](https://vrchat.com/home/world/wrld_6f55a286-b851-4d3e-8933-e7a31138edd7)などでご利用いただいています。
- [キセテネ for MA](#キセテネ-for-ma)\
  既存の着せ替え支援ツール「[キセテネ](https://shivi.booth.pm/items/2332420)」を、Modular Avatarとの併用を想定した衣装調整用のツールとして改変し、Undo/Redoへの対応や調整値の保存・読み込み機能などを追加しています。
- [ALCOM/vrc-get](#alcomvrc-get)、[Avatar Optimizer](#avatar-optimizer)\
  ユーザーサポート、日本語翻訳、ドキュメントの調整、UIレビューなどの開発協力を行っています。
- [Misskey](#misskey)、[にりらみすきー部](#misskey)\
  Misskey本家の改善(issue/PR)やissue整理、fork独自の機能改善等を行っているほか、中規模サーバーの副管理人・モデレーターとして活動しています。

## VRChatの更新情報の非公式翻訳、サポート等
VRChat本体やSDK、VCCのリリースアナウンス、Developer Update、ブログ投稿等の非公式翻訳をX/TwitterやMisskeyで発信しています。\
X/TwitterやMisskeyで使用している主なハッシュタグは以下の通りです。
- #VRChat更新速報\
VRChat(Live)のリリースアナウンスの非公式翻訳が主な対象となるタグです。
- #VRChatベータ情報\
VRChat(OpenBeta)のリリースアナウンスの非公式翻訳が主な対象となるタグです。
- #VRChat関連翻訳\
Developer UpdateやVRChatのブログ投稿等の非公式翻訳が主な対象となるタグです。
- #VRChat_Canny情報\
作成したCannyや重要度が高そうなCanny等を共有する際に使用しているタグです。
- #VRChatCreatorCompanion更新\
VCCの更新情報の非公式翻訳が主な対象となるタグです。

また、VRChatや関連ツールのユーザーのサポート対応等もしています。\
参加しているサポートコミュニティ(Discord)は以下の通りです。
- VRCβフォース
- VRCUnity勉強会
- Modular Avatar & NDMF
- もち家の実家サーバー
- にりらみすきー部 (相談用のチャンネルがあります)

他には、VRChat本体を[コミュニティ主導で翻訳](https://docs.vrchat.com/docs/suggesting-localization-changes)するためのサーバーで活動を行っていた時期もありましたが、最近は忙しくて殆ど眺めるだけになっています。

また、MainMenu 2.0 OpenBetaの時期には、(Cannyの検索性が悪いため)[gistにCannyを全て列挙](https://gist.github.com/Sayamame-beans/df362b6f9e526920a046f78aca2463d6)し、重複を纏め、日本語で概要を記載したりしていました。\
現在は[VRChatのCannyを横断的に検索出来るWebサイト](https://vrchat-canny.hackebein.dev/)があるので、こういうことをする必要はなくなりました！

## 詳細
### VRChat用ギミック
#### アニメーション同期システム
アニメーションを自動で同期するUdonGraph製のギミックです。\
付属のPrefabをHierarchyに置いて、同期したいAnimatorをセットするだけで利用出来ます。\
フレンドが、SDK2の時は公式のComponentで簡単に同期出来たのに、SDK3だと出来ない…と言っていたことから、製作しました。

以下の機能を備えています。
- 自動同期の周期を変更可能
- 同期完了時に他のUdon向けにイベントを発火可能
- 他のUdonから手動同期の指示が可能

また、Prefabは2つあり、
- Light版\
  各Animatorの全レイヤーについて、Animation1つに対して時間を同期可能
- Full版\
  各Animatorの全レイヤーについて、パラメーター、再生中のステート、時間が同期可能(各ステートにMultiplier Parameterを設定することで、速度も同期可能)

こちらは、[黄金楽園](https://vrchat.com/home/world/wrld_2ebe7a5f-a0b0-4459-9452-1583480d9b43)や[ぽこピーランド](https://vrchat.com/home/world/wrld_6f55a286-b851-4d3e-8933-e7a31138edd7)などでご利用いただいています。(ありがとうございます！)

[Booth](https://sayamame-beans.booth.pm/items/3645740)

---
#### アニメーション操作盤
「[アニメーション同期システム](#アニメーション同期システム)」と連携して、アニメーションを操作することが出来るUdonGraph製のギミックです。\
付属のPrefabを置き、Inspectorでアニメーション同期システムのGameObjectをセットすることで使用出来ます。

以下の機能を備えています。
- 操作対象のAnimatorの切り替え(アニメーション同期システムに登録されているもののみ)
- 操作対象のレイヤーの切り替え
- 操作対象のAnimator名、レイヤー名の表示
- アニメーション同期システムに手動同期を指示
- 時間の操作(再生中のstateの再生時間を操作可能)
  - スライダー操作
- 速度の操作
  - スライダー操作
  - ボタン操作(-2.0, -1.5, -1.0, -0.5, 0.0, 0.5, 1.0, 1.5, 2.0)

[Booth](https://sayamame-beans.booth.pm/items/4727851)

---
#### 動画プレイヤー連携 BGM自動停止ギミック
動画プレイヤーの再生状態に応じて、ワールドBGMのオンオフを自動で切り替えるためのUdonSharp製ギミックです。\
現在はGameObjectのアクティブ/非アクティブを切り替えることによって実現されています。\
(要望があればAudioSourceに対する切り替え等にも対応いたします。)

現在対応している動画プレイヤーは以下の通りです。
- [iwaSync3](https://hoshinolabs.booth.pm/items/2666275)
- [KineL式ビデオプレイヤー](https://kinel.booth.pm/items/2758684) v2
- [YamaPlayer](https://yamadev.booth.pm/items/4768863) v1/v2

あっと様のご要望に応じて製作しました。\
[澄夏町学校 プール開放日 -School Swimming Pool in Summer-](https://vrchat.com/home/world/wrld_1051d8dc-7caf-4a1b-ba98-5e6a60f489ca)にてご利用いただいています。(ありがとうございます！)

[Booth](https://sayamame-beans.booth.pm/items/5037614)

---
#### アナログ時計
UdonGraph製のアナログ時計で、秒針が動くと分針が少しずつ動くところがこだわりポイントです。\
また、秒針の音を鳴らすことが出来ます。\
Udonを配布するのが主目的だったので、付属のPrefabはサンプル用ですが、マテリアル等を付けたらそれっぽくなったので、そのままでもご利用いただけます。\
おまけ版を買うと卓上時計も付いてきます。

[Q's Library](https://vrchat.com/home/world/wrld_16008b3b-0802-475d-b58c-39faeb624fef)など幾つかのワールドでご利用いただいています。(ありがとうございます！)

[Booth](https://sayamame-beans.booth.pm/items/3321518)

---
#### スイッチ数種類【説明付きUdon配布】
UdonGraph製のスイッチです。\
Interactしてオンオフを切り替えるタイプと、オブジェクトを入れ替えるタイプがあります。(それぞれ、ローカル版とグローバル版あり)\
ただし、3Dモデルは付属していません(ただの小さなCube)

UdonGraphの中身を覗くと説明がついているので、Udonの勉強にも使えるかもしれません。

[Booth](https://sayamame-beans.booth.pm/items/3343488)

---
#### テレポーター【説明付きUdon配布】
UdonGraph製のテレポーターで、Interactするとテレポート出来ます。\
ただし、3Dモデルは付属していません(ただの小さなCube)

UdonGraphの中身を覗くと説明がついているので、Udonの勉強にも使えるかもしれません。

[Booth](https://sayamame-beans.booth.pm/items/3519012)

---
#### デジタル時計【Udon配布】
UdonGraph製のデジタル時計です。\
とてもシンプルな見た目のサンプルしか付いていませんし、UdonGraphの説明も付属していませんが、あまり複雑ではないのでUdonの勉強にも使えるかもしれません。

[Booth](https://sayamame-beans.booth.pm/items/4681986)

---
#### AreaBGMSwitcher
予め設定した空間に応じてBGMを滑らかに切り替えるためのUdonGraph製ギミックです。\
説明書などの準備が出来ていないため配布を開始出来ていません。

こいくち様のご要望に応じて製作しました。\
[誰もいないセカイ～Empty_SEKAI](https://vrchat.com/home/world/wrld_1137ab2b-ed4d-4ae4-8610-03ec32dd4829)にてご利用いただいています。(ありがとうございます！)

---
#### AreaBGMVolumeAdjuster
予め設定した空間に応じて、特定のBGMの音量を滑らかに調整するためのUdonGraph製ギミックです。\
説明書などの準備が出来ていないため配布を開始出来ていません。

あっと様のご要望に応じて製作しました。\
[超懐郷の秋澄む夜 -Nostalgic Autumn Night 2024-](https://vrchat.com/home/world/wrld_a347c49d-e9d7-49d6-bccc-fce77b8aee03)にてご利用いただいています。(ありがとうございます！)

### VRChat向けUnityエディタ拡張
#### キセテネ for MA
着せ替え支援ツール「[キセテネ](https://shivi.booth.pm/items/2332420)」をPrefab状態の衣装にも利用可能なように改変したものです。 (キセテネはMIT Licenseの下で改変/再配布が認められています)\
Modular Avatar等との併用を前提として、"着せる"機能を無くして着せ替え時の衣装の調整に特化させています。\
独自機能としてUndo/Redoへの対応と調整値の保存/読み込み機能があります。

[Booth](https://sayamame-beans.booth.pm/items/5057270) / [GitHub](https://github.com/Sayamame-beans/KiseteNe-for-MA) / [VPM](https://sayabeans.github.io/vpm/)

---
#### VRCPhysBone-Relocator
PhysBoneの"Root Transform"設定を確認して、そのGameObjectの位置にPBコンポーネントを移動させるUnityエディタ拡張です。\
VRM Converter for VRChatでVRoidから変換したアバターなどでよく見られる、「1つのGameObjectに大量のPBコンポーネントが含まれていて、どのコンポーネントがどのボーンと対応するか分からない」ような場合などで役立ちます！

他の移動操作も可能にする更新や、自身のVPMリポジトリへの追加も検討していますが、手を付けられずにしばらく更新が止まっています…

[Booth](https://sayamame-beans.booth.pm/items/3872837) / [GitHub](https://github.com/Sayamame-beans/VRCPhysBone-Relocator)

---
#### Upload without pre-check
> [!WARNING]
> VRChat SDK 3.8.1以降、アバターがビルド前チェックの時点でHard Limitに引っ掛かっていても、そのままアップロードを試みることが出来るようになりました。\
> また、SDK 3.9.0未満からの新規アバターのアップロードは制限されました。(2025/12/13時点)\
> そのため、このツールはもはやメンテナンスされておらず、利用は非推奨です。\
> (Upload without pre-check v1.1.0ではアップロード機能が削除されています)

VRCSDKのビルド前チェックをスキップしてアバターをアップロードするためのメニュー項目を追加するツールです。\
AAO等の非破壊改変ツールによって、ビルド後にはPB等のHard Limitを下回るにも関わらず、ビルド前チェックでHard Limitに引っ掛かってしまいアップロードが行えない問題を解決します。\
(※VRCSDKにはビルド後チェック(アップロード直前のチェック)の仕組みもあるため、制限を超過している場合にはアップロードに失敗します)

[GitHub](https://github.com/Sayamame-beans/Upload-without-preCheck) / [VPM](https://sayabeans.github.io/vpm/)

### 既存プロジェクトへの協力
#### ALCOM/vrc-get
ALCOM(アルコム)はVRChat Creator Companion(VCC)のオープンソースな非公式代替ツールです。\
主にSNSでのサポート対応や日本語対応、原文(英語)の調整、一部機能の実装を行っています。

[公式ページ](https://vrc-get.anatawa12.com/ja/alcom/) / [GitHub](https://github.com/vrc-get/vrc-get)

---
#### Avatar Optimizer
VRChat向けの非破壊式アバター最適化ツールです。(VPM対応)\
anatawa12さんのリポジトリで、私はCollaboratorです。\
主にドキュメントの調整や日本語対応、PRのレビューを行っています。\
初期の日本語ドキュメントの整備や、開発者向けページの改訂なども行いました。

[公式ドキュメント](https://vpm.anatawa12.com/avatar-optimizer/ja/) / [GitHub](https://github.com/anatawa12/AvatarOptimizer)

---
#### Modular Avatar
bd_さんのリポジトリです。\
時々、issueを整理したり、細かな機能改善のPRを行ったりしています。\
Setup Outfitにおけるボーンの自動認識の改善や、Merge ArmatureへのA/Tポーズ変換オプションの追加なども行いました。

[公式ドキュメント](https://modular-avatar.nadena.dev/ja) / [GitHub](https://github.com/bdunderscore/modular-avatar)

---
#### QuoteBot
Discordのメッセージリンクが貼られた際に、その内容を送信するKotlin製のDiscord Botです。\
kobi32768さんのリポジトリで、私はCollaboratorです。

[GitHub](https://github.com/kobi32768/quotebot)

---
#### MisskeyEmojiBot
Misskeyの絵文字登録と承認を簡略化するためのGo製のDiscord Botです。\
りらさんのリポジトリですが、本人が最近リソース不足になっているので、そのうち自分で書いたissueを消化しようと思っています。

[GitHub](https://github.com/niwaniwa/MisskeyEmojiBot)

### ギミック製作等でご協力したワールド/アセット等
- [誰もいないセカイ～Empty_SEKAI](https://vrchat.com/home/world/wrld_1137ab2b-ed4d-4ae4-8610-03ec32dd4829)\
  一部ギミックの製作、調整にてご協力させていただきました。
- [PRESENT DAY](https://vrchat.com/home/world/wrld_82bcab7f-8ae2-4f9d-a74d-d71f4ec02f08)\
  謎解きワールドです。一部ギミックの製作にてご協力させていただきました。
- [VRミュージカルwish ～Generalprobe～](https://sites.google.com/view/vrwishgeneralprobe)\
  VRChat公演の開催に際し、Clusterからのギミック移植時にご協力させていただきました。<https://note.com/matoia/n/nea1e1553d8a7>
- [【quest対応】Mute-Detect Headset【Modular Avatar対応】](https://shibatenn.booth.pm/items/4713869)\
  ギミック製作にてご協力させていただきました。

### Misskey
KineL式ビデオプレイヤーの製作者である[りら](https://misskey.niri.la/@ni_rilana)さんが運営している、主にVRChatter向けなサーバー「[にりらみすきー部](https://misskey.niri.la/)」にて、副管理人とモデレーターを担当しています。\
もちろん、VRChat以外の話題も歓迎されています！

また、にりらみすきー部で使用している[forkリポジトリ](https://github.com/niri-la/misskey.niri.la)や、misskey-devとして本家[Misskey](https://github.com/misskey-dev/misskey)の開発にも参加し、issue整理や一部の機能改善のPRなどを行っています。\
実際に中規模サーバーを運営・モデレーションしている経験から来る機能要望のissueを投稿することも多いです。

Misskey本体以外では、Misskeyプラグインの製作も行っています。
- nyaizeを無効化/有効化するプラグイン
- 行頭の>で空白無しの場合に引用表示になるのを阻止するプラグイン
- 特定のノートのリノートをTLで非表示にするプラグイン
- 特定のノートをTLで非表示にするプラグイン
- 特定ワードを含むノートの背景色を変更するためのプラグイン(カスタムCSS併用)

など。詳細は私の[Misskey Pages](https://misskey.niri.la/@Sayabeans/pages)をご覧ください。

### Qiita
UdonGraphの入門記事などを掲載しています！\
現在は[UdonGraphの基礎に関連するもの](https://qiita.com/Sayamame/items/c36a1a87d4189d51099c)、[Udon自体についてのもの](https://qiita.com/Sayamame/items/69ba9e25390f8068d5a6)、[プレイヤー関連のUdonGraphノードの抜粋・説明](https://qiita.com/Sayamame/items/10ea6dc48ebb6d3e8655)の記事があります。\
(既存の記事の更新は必要に応じて行っていますが、新しい内容の投稿は最近出来ていません)

### Zenn
[Udon関連の私的メモ](https://zenn.dev/sayamame/scraps/90f95397828250)を掲載しています。
あまり活動していません。

### その他ツール・Bot
#### AFK時に自動でミュートするOSCツール
OSCを使用して、VRChatでAFKしている時に自動的にミュートするPython製のソフトです。\
(Windows想定ですが、他の環境でも動くかもしれません)\
AFKに移行した時のパラメーターの変化を検知して、VRCのマイクをミュートします。\
利用には、OSCが有効になっていることと、AFK検知が有効になっていること、ミュートが切り替え式の設定であることが必要です。

OSCQueryには非対応です。(実行時にポートを変更することは出来ます)

[Booth](https://sayamame-beans.booth.pm/items/3696828) / [GitHub](https://github.com/Sayamame-beans/VRC_AFK_AutoMuter)

---
#### VRCLogDataCollector
とあるCannyの調査のために作った、VRChatのログファイルからインスタンスjoinに掛かっている時間を抽出するPython製のソフトです。\
非常に雑な作りで、並列処理もしていないので動作は遅いのですが、目的は達成出来ています。\
あれからしばらく経ち、VRChatのログ出力内容に変更があったはずなので、正常に動作しなくなっている可能性があります。

[GitHub](https://github.com/Sayamame-beans/VRCLogDataCollector)

---
#### Discord to Misskey
Discordに流れてきたメッセージをMisskeyに転送するためのPython製のDiscord Bot/Misskey Botです。\
開発中で、Misskeyへの送信処理は出来ていて、Discord Bot部分が未完成だったはず…手を付けられていません。

[GitHub](https://github.com/Sayamame-beans/Discord-to-Misskey)

---
#### mi-reminder
ユーザーがメンションして呼び出すことで利用出来る、リマインド用のRust製Misskey Botです。\
開発途中です。

[GitHub](https://github.com/niri-la/mi-reminder)

---
#### Server Controller
Minecraftサーバーの起動管理、ホワイトリスト登録等を行うためのPython製のDiscord Botです。\
コマンドを叩くとWoLやTCP通信を使用して別PCのMinecraftサーバーを(電源ごと)起動したりします。\
しばらく前に雑に作ったため、ソースが公開出来る状態ではありません。\
公開していないのを良いことに、WoLで他のPCも起動出来るおまけ機能を付けています。(管理者限定)
