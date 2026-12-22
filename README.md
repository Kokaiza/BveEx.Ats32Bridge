ダウンロードいただきありがとうございます！！

ーーーーーーーーーーー重要！！！ーーーーーーーーーーーーーーーー

・2026年12月21日17時以前にダウンロードした方は、”BveEx.Ats32Bridge.Proxy64.dll”　を削除してから導入してください！！！！！

ーーーーーーーーーーー規約ーーーーーーーーーーーーーーーーーーー

①このデータは私（こかいざ）＆AI（Gemini）が製作したものとなります。そのため、このデータに関して各鉄道会社様や、他データ作者様への問い合わせは迷惑になるので絶対におやめください。

②SNSの投稿について、
・他作者の規約に反してないこと
・視聴者、他作者を不愉快にさせないこと
これらを守って投稿してください。（ちなみにクレジット表記に自分を載せていただくとめっちゃうれしい）

③改造、転載は自由ですが、配布する際には@KokaizaTukuyomiに一言添えてから公開をお願いします。

④本データの使用によって生じたPCの不具合や損害について作者（こかいざ）は一切の責任を負いません。ご了承ください。


ーーーーーーーーーーー動作ーーーーーーーーーーーーーーーーーーー

このプラグインを動作させるにはBVEEXが必要です。岡オカ営業所様より公開されているのでダウンロードお願いします。
https://www.okaoka-depot.com/

また、路線がロードできない・エラーが出たなどが起きたら

こかいざ　@いろいろ（サブ垢）
@Ig7RWP9AWJ26989

こかいざ　（本垢）
@KokaizaTukuyomi

に連絡してくだされば可能な範囲で対応します。（基本的に本垢のほうが早く反応すると思います。）

ーーーーーーーーーー導入方法ーーーーーーーーーーーーーーーーー

■ 方法①：自動インストール
BveEx.Ats32Bridge.Setup.exe を使うと、BveEX 2.0（通常モード）と BveEX レガシーモード（AtsEX 1.0）の両方へ自動で導入されます。旧バージョンの不要ファイル削除やバックアップも自動で行われます。

1. BveEx.Ats32Bridge.Setup.exe をダブルクリックして起動します。
   ※「Windows によって PC が保護されました」と表示された場合は、「詳細情報」→「実行」を押してください。
2. 画面の案内にそって進めます。
   ・① ようこそ：BveEX フォルダが自動検出されていることを確認して「次へ」
   ・② 利用規約：内容を確認し、「上記の利用規約に同意します」にチェックを入れて「次へ」
   ・③ インストール設定：通常はそのままで OK（2.0 と Legacy の両方にチェックが入った状態）で「次へ」
   ・④ 確認：内容を確認して「インストール開始」
   ・⑤ 完了：「完了」を押して終了します。
3. BVE Trainsim 6 を起動すれば、すぐに利用できます。

※ 自動インストーラーで自動処理されること
  ・2.0\Extensions と Legacy\Extensions の両方へ対応ファイルを配置
  ・旧バージョンの BveEx.Ats32Bridge.Proxy64.dll を自動削除（BVE5 起動時のエラー防止）
  ・既存ファイルは BveEx\_Ats32BridgeBackup に自動バックアップ（設定ファイル .ini は保持）

■ 方法②：手動インストール（ZIP 等から自分でコピーする場合）
手動で導入する場合は、「2.0 用」と「Legacy 用」で入れるファイルが異なりますので、フォルダを間違えないようご注意ください。

【1：旧ファイルの削除（以前導入していた方のみ）】
以下のフォルダに古い BveEx.Ats32Bridge.Proxy64.dll が残っている場合は、先に削除してください（残っていると BVE5 起動時にエラーになります）。
  ・C:\Users\Public\Documents\BveEx\2.0\Extensions
  ・C:\Users\Public\Documents\BveEx\Legacy\Extensions

【2：ZIP のブロック解除（重要）】
ダウンロードした ZIP ファイルを解凍する前に、以下の操作を行ってください（これを行わないと 0x80131515 エラーで読み込めないことがあります）。
  1. ZIP ファイルを右クリック →「プロパティ」
  2. 下部にある「許可する」にチェック →「OK」
  3. そのあとで ZIP を解凍します。

【3：それぞれのフォルダへ 4 ファイルをコピー】

[BveEX 2.0（通常モード）用(BveEx.Ats32Bridge.normal.zip)]
2.0 用の以下 4 ファイルをコピーします。
  ・BveEx.Ats32Bridge.dll
  ・BveEx.Ats32Bridge.Protocol.dll
  ・BveEx.Ats32Bridge.Host32.exe
  ・BveEx.Ats32Bridge.Host32.exe.config
コピー先：
  C:\Users\Public\Documents\BveEx\2.0\Extensions
（日本語表示：PC → ローカルディスク (C:) → ユーザー → パブリック → パブリックのドキュメント → BveEx → 2.0 → Extensions）

[BveEX レガシーモード（AtsEX 1.0）用(BveEx.Ats32Bridge.Legacy.zip)]
Legacy 用の以下 4 ファイルをコピーします。
  ・BveEx.Ats32Bridge.dll
  ・BveEx.Ats32Bridge.Protocol.dll
  ・BveEx.Ats32Bridge.Host32.exe
  ・BveEx.Ats32Bridge.Host32.exe.config
コピー先：
  C:\Users\Public\Documents\BveEx\Legacy\Extensions
（日本語表示：PC → ローカルディスク (C:) → ユーザー → パブリック → パブリックのドキュメント → BveEx → Legacy → Extensions）

※ 2.0 用の BveEx.Ats32Bridge.dll と Legacy 用の BveEx.Ats32Bridge.dll は中身が別物です。必ずそれぞれのフォルダに対応するファイルを入れてください。

■ アンインストール方法
・自動：BveEx.Ats32Bridge.Setup.exe を再度実行し、最初の画面の「既存の BveEx.Ats32Bridge をアンインストール...」から削除できます。
・手動：2.0\Extensions と Legacy\Extensions の両方から BveEx.Ats32Bridge.* ファイルを削除してください。

ーーーーーーーーーーさいごに（自己紹介）ーーーーーーーーーーー

正直なんだこいつと思う方がほとんどだと思います。こかいざという名前で主にTwitter（新X）とインスタで活動？しています。
Twitter（新X）@KokaizaTukuyomi
インスタ　https://www.instagram.com/iroha_saiko?psln=NTg1MGgwMDk5dDdy
bveは７月あたりからとあるデータを個人的にいじり始めて、ある程度の知識はあるつもりだったので最近AIが発達し始め、なにかしら作りたいなと思いふと思いついて制作し始めたのがこのプラグインです。最近Claude、ChatGPT等様々なプラグインが登場していたのですが未成年でも使えるのがChatGPT、Geminiぐらいしかなかったので強制的にGeminiで作成する形になってしまいました。
自分は１５歳、高校１年生ですが、良ければ仲良くしたいです！

これらを守って楽しんでいただければなと思います！　<2026 12/22>
