vscode-language-hsp3拡張機能単体では、デバッグ実行ができません。

エディタからhspファイルを簡単にデバッグ実行するには、[Cmptage](https://github.com/skymonsters-Ks/Cmptage)などの外部ツールを設定します。

Windows以外のOSの場合、[Wine](https://www.winehq.org/)が必要になります。hspcがWineをサポートしていないことに留意してください。

ここでは、既定の外部ツール [hspc](https://dev.onionsoft.net/seed/info.ax?id=1392) で設定していきます。

1. hspcをreadme.pdfに従って既存のHSPへ導入します。**runtimeフォルダにhsprtファイルをコピーするのを忘れないでください。**
2. hspc.exeのファイルパスを拡張機能に設定します。VSCodeの設定から`language-hsp3.compiler`を検索して、hspc.exeファイルの**絶対パス**で設定してください。
3. 拡張子hspファイルを作成して保存して、エディタ上にある「Run HSP program」ボタンをクリックして実行されれば完了です。

本格的にVSCodeでHSPプログラミングする場合、gitやeditorconfig拡張機能も併せて導入してみてください。

gitを導入すれば、バージョン管理がVSCodeからできるようになります。

editorconfigは、ファイルのコードページをプロジェクトごとに設定することができます。Shift_JISで書かれたhspファイルが、安定して読み書きできるようになります。