# ・Backupの動作について

Mod用フォルダと同列にBackupフォルダを作成しています

Ex）Mod:"C:\Program Files (x86)\Steam\steamapps\common\Among Us TOR GMH Mod"<br>　　Backup:"C:\Program Files (x86)\Steam\steamapps\common\Among Us Backup"

Scriptを初回動かしたときに、現行最新のBackupをZIPにして配置する（Steam/Epic 共通）<br>Ex）Among Us-20220905-014120-v2022.8.24.zip

また、Steamの場合、１つ前のバージョンのバックアップがない場合に、SteamからDLさせ、ZIPにして配置する<br>Ex）Among Us-20220905-040001-v2022.7.12.zip

Backupフォルダには、BackupのZIPとその他Parameter保存用ファイルがある。<br>
ファイルは消しても良いが、その場合再度Backupが作成されたり、<br>
初回/月初めのみインストールされる関連モジュール（VC/PS7/.NetFramework)<br>
が次回Script動作時に選択されインストール動作がはいります<br>

過去に古いVerのScriptを動作していた場合、ファイル名にバージョンが入っていない<br>
ZIPが存在している場合がある。<br>
このZIPは仕様変更によりもはや利用価値はないため手動削除推奨。<br>

# ・Restore動作について
メニューに本体Version選択できる項目を追加している<br>
基本的には１世代以上戻る必要性を感じていないため、現行最新OR１世代前の選択肢となっている<br>
１世代前の選択肢を選択し、かつ過去にScriptが動作しておりBackupに１世代前のZIPが<br>
存在する場合、１世代前のZIPからMODフォルダを生成する動作になる<br>

つまり、初回Script動作時は現行最新でしか作れないので、２回動かす必要あり

※次回本体Update時に仕様変更する可能性あり


