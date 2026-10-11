# このScriptでやってること

0. Script (ps1) をダウンロードして実行 (Bat は ps1 を取得して起動するためだけに使います)

1. **Steam / Epic の自動判定** (両方ある場合は画面上のラジオボタンで選択できます)
   - インストールパスがカスタムされているときは、フォルダ選択画面を出します

2. **オリジナルフォルダをバックアップする**
   - すでにバックアップ済みの場合はスキップされます (同じバージョンのバックアップが既にあれば作り直しません)

3. **(クリーンインストール選択時) 本体を最新へ更新する**
   - オリジナルフォルダを削除し、Steam / Epic (Legendary) から再インストールします
   - Steam はダウンロード進捗 (%) を監視し、止まった場合は自動で再送・Steam 再起動を行います

4. **オリジナルフォルダをコピーして MOD 用フォルダの作成**
   - 作成される場所はオリジナルフォルダと同じ階層です
   - (再作成の際は Hat と Config を自動でバックアップしてリストアします)

5. **ZIP をダウンロードして MOD 用フォルダに解凍**
   - GitHub の Releases から取得します。API が制限された場合は、MOD ごとの最小対応バージョンへフォールバックします

6. 必要に応じて元の MOD DLL を削除して、追加の DLL をダウンロード

7. **デスクトップに MOD を適用した Among Us へのショートカットを作成** するか、作成した MOD 入りフォルダを Explorer で表示して終了 (ユーザー選択)
   - Epic の場合はショートカットから PowerShell を呼び出し、そこから MOD 入りで起動するようにしています

8. **選択したツールの展開**
   - BetterCrewLink: Latest をダウンロードしてインストール (https://github.com/OhMyGuus/BetterCrewLink)
   - AmongUsCapture: Latest をダウンロードして Documents に展開 (https://github.com/automuteus/amonguscapture)
   - VC Redist (MOD の動作に必要)
   - .NET Framework (Capture の動作に必要)
   - PowerShell 7 (chocolatey)
   - GMH Webhook

## 一括インストールのとき

- 選んだ MOD を **順番に子プロセスで1つずつ** 導入します (NOS → SNR → ER → ER+ES → SRA → LM → TOH)
- WPF GUI 上で「現在処理中の MOD の個別進捗バー」と「全体の完了率バー」がリアルタイムに連動表示されます
- 各子プロセスの実行ログは `C:\Temp\AUM_Deploy` に MOD ごとに保存され、メイン画面のコンソール欄にもリアルタイム同期されます
- 全 MOD の導入後に、導入済み MOD の一覧 (Among Us.exe / BepInEx の有無) をログおよび完了画面（ViewComplete）へ出力します
- 1 MOD あたり約 1.1GB のゲーム本体コピーが作られるため、**C ドライブに 20GB 以上（推奨 25GB〜30GB）の空き** を確保してください