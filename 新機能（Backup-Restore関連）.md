# ・Backupの動作について

Mod用フォルダと同列にBackupフォルダを作成しています

Ex）Mod:"C:\Program Files (x86)\Steam\steamapps\common\Among Us TOR GMH Mod"
　　Backup:"C:\Program Files (x86)\Steam\steamapps\common\Among Us Backup"

Scriptを初回動かしたときに、現行最新のBackupをZIPにして配置する（Steam/Epic 共通）
Ex）Among Us-20220905-014120-v2022.8.24.zip

また、Steamの場合、１つ前のバージョンのバックアップがない場合に、SteamからDLさせ、
ZIPにして配置する
Ex）Among Us-20220905-040001-v2022.7.12.zip

Backupフォルダには、BackupのZIPとその他Parameter保存用ファイルがある。
ファイルは消しても良いが、その場合再度Backupが作成されたり、
初回/月初めのみインストールされる関連モジュール（VC/PS7/.NetFramework)
が次回Script動作時に選択されインストール動作がはいります

過去に古いVerのScriptを動作していた場合、ファイル名にバージョンが入っていない
ZIPが存在している場合がある。
このZIPは仕様変更によりもはや利用価値はないため手動削除推奨。

# ・Restore動作について
メニューに本体Version選択できる項目を追加している
基本的には１世代以上戻る必要性を感じていないため、
現行最新OR１世代前の選択肢となっている
１世代前の選択肢を選択し、かつ過去にScriptが動作しておりBackupに１世代前のZIPが
存在する場合、１世代前のZIPからMODフォルダを生成する動作になる

※次回本体Update時に仕様変更する可能性あり


