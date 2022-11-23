# ・Backupの動作について
現在の仕様として、２つ前までのバージョンに戻れる仕様となっています。<br>
Mod用フォルダと同列にBackupフォルダを作成しています。<br>

Ex）Mod:"C:\Program Files (x86)\Steam\steamapps\common\Among Us NOS Mod"<br>
　　Backup:"C:\Program Files (x86)\Steam\steamapps\common\Among Us Backup"<br>
<br>
Scriptを初回動かしたときに、現行最新のBackupをZIPにして配置する（Steam/Epic 共通）<br>
Ex）Among Us-20220905-014120-v2022.8.24.zip<br>
<br>
Scriptを都度動かしたときに、インストールで選択したModを退避する（Steam/Epic 共通）<br>
BackupされたModのZIPから生成する機能は現時点では実装予定はない<br>
<br>
Steamの場合、戻りたいバージョンのバックアップがない場合に、SteamからDLさせ、ZIPにして配置する<br>
<br>
Epicの場合、バックアップがない場合は、戻りたいバージョンのManifestファイルがないとDLできません<br>
Scriptを動かしたバージョンのManifestファイルは、Backupフォルダ内にストアされます。<br>
<br>
Backupフォルダには、BackupのZIPとその他Parameter保存用ファイルがある。<br>
ファイルは消しても良いが、その場合再度Backupが作成されたり、<br>
初回/月初めのみインストールされる関連モジュール（VC/PS7/.NetFramework)<br>
が次回Script動作時に選択されインストール動作がはいります<br>
<br>
過去に古いVerのScriptを動作していた場合、ファイル名にバージョンが入っていない<br>
ZIPが存在している場合がある。<br>
このZIPは仕様変更によりもはや利用価値はないため手動削除推奨。<br>
<br>
# ・Restore動作について
メニューに本体Version選択できる項目を追加している<br>
<br>