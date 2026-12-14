# Skills_Ja-Tune

`ja-tune` スキルのソース管理用リポジトリ。

日本語の文章を書く・推敲するときの LLM 特有の癖を矯正するスキル。

## 構成

```
ja-tune/
  SKILL.md   # スキル本体
```

## 更新と配布

1. `ja-tune/SKILL.md` を編集する。
2. 修正版は毎回、Claude Desktop と Claude Code の両方にインストールする。次の2か所へ `SKILL.md` をコピーする。
   - Claude Desktop: `~/Library/Application Support/Claude/local-agent-mode-sessions/<account>/<org>/rpm/plugin_017pWCMzU1VXnFv6DAsUqcep/skills/ja-tune/`
   - Claude Code: `~/.claude/skills/synced/<org>_<account>/ja-tune/`
3. この2か所は、アカウントのアップロード（My Uploads）から同期されたコピー。同期で元に戻ることがあるので、反映を確認する。

このリポジトリを正とする。
