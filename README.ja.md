# BILAB Agent Skills

[English](README.md) | 日本語

BILAB / 東京大学大学院 農学生命科学研究科 生物情報工学研究室（寺田研究室）

このリポジトリは、生物情報工学研究室のメンバーが公開したskillsを一括管理するmarketplaceです。以下のコマンドでmarketplaceを追加し、各skillをインストールできます。

Claude Code:

```bash
claude plugin marketplace add BILAB/agent-skills
claude plugin install <skill>@bilab
```

Codex:

```bash
codex plugin marketplace add BILAB/agent-skills
codex plugin add <skill>@bilab
```

## skillの追加方法（メンバー向け）

メンバーが自作のskillを登録する場合は、以下の手順でPull Requestを送ってください（とAIに依頼してください）。

1. 自分のGitHubリポジトリをplugin形式にします。skillを `skills/<skill>/SKILL.md` に配置し、リポジトリ直下に `.claude-plugin/plugin.json`（Claude Code用）と `plugin.json`（Codex用）を追加します（構成例: [reaction-draw](https://github.com/t-0hmura/reaction-draw)）。作成後、`claude plugin validate .` で形式を検証できます。
2. このリポジトリをforkし、作業用branchを作成します。

   ```bash
   gh repo fork BILAB/agent-skills --clone
   cd agent-skills
   git switch -c add-<skill>
   ```

3. 以下の2つのカタログファイルの `plugins` に、自分のskillを追加します。

   `.claude-plugin/marketplace.json`（Claude Code用）:

   ```json
   {
     "name": "<skill>",
     "source": {"source": "github", "repo": "<owner>/<repo>"},
     "description": "<skillの説明（1文）>"
   }
   ```

   `.agents/plugins/marketplace.json`（Codex用）:

   ```json
   {
     "name": "<skill>",
     "source": {"source": "url", "url": "https://github.com/<owner>/<repo>.git"},
     "policy": {"installation": "AVAILABLE", "authentication": "ON_INSTALL"},
     "category": "Productivity"
   }
   ```

4. 変更をcommit・pushし、Pull Requestを作成します。

   ```bash
   git commit -am "Add <skill>"
   git push -u origin add-<skill>
   gh pr create --repo BILAB/agent-skills --fill
   ```

Pull Requestがmergeされると、`<skill>@bilab` でインストールできるようになります。
