<html>
<body>
<!--StartFragment--><html><head></head><body><hr>
<h2>title: "GitHubマイルストーン自動生成ツール - クロスプラットフォーム対応"
emoji: "📅"
type: "tech"
topics: ["github", "bash", "cli", "milestone", "スクラム"]
published: true</h2>
<h1>GitHubマイルストーン自動生成ツール</h1>
<p>GitHubのマイルストーンを簡単に一括生成・管理するためのBashスクリプトです。MacとLinux（WSL含む）の両方で動作するクロスプラットフォーム対応スクリプトで、スプリント計画などのアジャイル開発に最適です。</p>
<p><img src="https://claude.ai/images/milestone-image.png" alt="マイルストーンのイメージ"></p>
<h2>機能概要</h2>
<ul>
<li>指定した期間内の特定曜日に終了するマイルストーンを自動生成</li>
<li>マイルストーン一覧の表示</li>
<li>マイルストーンの選択削除</li>
<li>マイルストーンの一括削除</li>
<li>Mac・Linux（WSL含む）のクロスプラットフォーム対応</li>
</ul>
<h2>環境要件</h2>
<ul>
<li>GitHub CLI (<code>gh</code>)</li>
<li>jq（JSONパーサー）</li>
<li>Bash 4.0以上</li>
</ul>
<h2>インストール方法</h2>
<h3>1. 依存ツールのインストール</h3>
<p><strong>GitHub CLI</strong></p>
<pre><code class="language-bash"># MacOS
brew install gh

# Ubuntu/Debian
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list &gt; /dev/null
sudo apt update
sudo apt install gh
</code></pre>
<p><strong>jq</strong></p>
<pre><code class="language-bash"># MacOS
brew install jq

# Ubuntu/Debian
sudo apt install jq
</code></pre>
<h3>2. GitHub CLIの認証設定</h3>
<pre><code class="language-bash">gh auth login
</code></pre>
<p>画面の指示に従ってGitHubアカウントの認証を完了させてください。</p>
<h3>3. スクリプトのダウンロードと設定</h3>
<pre><code class="language-bash"># リポジトリのクローン（または単一ファイルのダウンロード）
git clone https://github.com/your-username/milestone-generator.git
cd milestone-generator

# 実行権限の付与
chmod +x milestone.sh
</code></pre>
<h2>使い方</h2>
<h3>基本的な使い方</h3>
<pre><code class="language-bash">./milestone.sh
</code></pre>
<p>スクリプトを実行すると、以下のメニューが表示されます：</p>
<pre><code>操作を選択してください:
1) マイルストーン生成
2) マイルストーン一覧表示
3) マイルストーン選択削除
4) 全マイルストーン削除
q) 終了
</code></pre>
<h3>1. マイルストーン生成</h3>
<p>このオプションを選択すると、以下の情報を順に入力するよう求められます：</p>
<pre><code>開始日 (YYYY-MM-DD):
2025-01-01
終了日 (YYYY-MM-DD):
2025-03-31
スプリントの終了曜日を選択してください (月=1, 火=2, 水=3, 木=4, 金=5, 土=6, 日=7):
5
スプリントサイクルを週単位で入力してください (例: 1 または 2):
2
開始日が指定曜日と同じ場合、その日を含めますか？ (y/n, デフォルトはy):
y
マイルストーンの時間を入力してください (HH:MM 形式, デフォルトは17:00):
17:00
</code></pre>
<p>入力が完了すると、指定した期間内の指定曜日（この例では金曜日）ごとにマイルストーンが自動生成されます。</p>
<p><strong>入力項目の説明：</strong></p>

項目 | 説明
-- | --
開始日 | マイルストーン生成の開始日（例：2025-01-01）
終了日 | マイルストーン生成の終了日（例：2025-03-31）
スプリント終了曜日 | 曜日を数字で指定（月=1, 火=2, 水=3, 木=4, 金=5, 土=6, 日=7）
スプリントサイクル | 1週間、2週間などスプリントの期間（週単位）
開始日を含めるか | 開始日が指定曜日と同じ場合、その日をマイルストーンに含めるか
マイルストーンの時間 | マイルストーンの終了時刻（HH:MM形式）


<p>生成される各マイルストーンには以下の情報が含まれます：</p>
<ul>
<li><strong>タイトル</strong>: YY-MM-DD W週番号（例：25-01-03 W01）</li>
<li><strong>説明</strong>: 期間: YYYY-MM-DD から YYYY-MM-DD (X曜日)</li>
<li><strong>期限</strong>: 指定した日付と時間</li>
</ul>
<h3>2. マイルストーン一覧表示</h3>
<p>現在のリポジトリに設定されているマイルストーンの一覧を表示します：</p>
<pre><code>マイルストーン一覧:
番号  | リリース日 週番号
----------------------------------------
001   | 25-01-03 W01 (2025-01-03)
002   | 25-01-17 W03 (2025-01-17)
003   | 25-01-31 W05 (2025-01-31)
...
</code></pre>
<p>連番、タイトル、日付の形式で表示されます。</p>
<h3>3. マイルストーン選択削除</h3>
<p>特定のマイルストーンを選択して削除します：</p>
<pre><code>削除するマイルストーンを選択してください（複数選択可、スペース区切り）:
161: 25-01-03 W01
162: 25-01-17 W03
163: 25-01-31 W05
...
</code></pre>
<p>削除したいマイルストーンの番号をスペース区切りで入力すると、選択したマイルストーンが削除されます。</p>
<h3>4. 全マイルストーン削除</h3>
<p>リポジトリ内のすべてのマイルストーンを削除します。確認プロンプトが表示されるので、<code>y</code>で確定します。</p>
<h2>よくある質問</h2>
<h3>Q: マイルストーンのタイトル形式を変更できますか？</h3>
<p>A: 現在のバージョンでは直接UIからは変更できません。カスタマイズが必要な場合はスクリプト内の <code>create_or_update_milestone</code> 関数内の以下の部分を編集してください：</p>
<pre><code class="language-bash">title="$formatted_date W$week_number"
</code></pre>
<h3>Q: GitHub Enterpriseでも使えますか？</h3>
<p>A: はい。GitHub CLIがGitHub Enterpriseに接続できるよう設定されていれば利用可能です。</p>
<h3>Q: 特定のマイルストーンだけを更新するには？</h3>
<p>A: マイルストーン生成時に上書きの確認が表示されます。既存マイルストーンの更新のみを行いたい場合は、期間を限定して実行し、上書き確認で「y」を選択してください。</p>
<h3>Q: エラーが発生した場合はどうすればいいですか？</h3>
<p>A: 以下の点を確認してください：</p>
<ul>
<li>GitHub CLIが正しく認証されているか</li>
<li>jqがインストールされているか</li>
<li>現在のディレクトリがGitHubリポジトリであるか</li>
</ul>
<h2>技術的な詳細</h2>
<p>このスクリプトはOS検出機能を持ち、MacとLinuxの日付コマンドの違いを自動的に吸収します。<code>uname -s</code>コマンドを使用してOS種別を判定し、適切な日付処理コマンドを選択します。</p>
<p>GitHub APIへのアクセスには<code>gh</code>コマンドを使用し、JSONの処理には<code>jq</code>を使用しています。</p>
<h2>ライセンス</h2>
<p>MITライセンスの下で公開されています。詳細はLICENSEファイルをご覧ください。</p>
<h2>貢献</h2>
<p>バグ報告や機能追加のリクエストは、GitHubのIssuesまたはPull Requestsでお待ちしております。</p></body></html><!--EndFragment-->
</body>
</html>