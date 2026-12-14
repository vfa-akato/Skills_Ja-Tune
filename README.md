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
2. `cd ja-tune && zip -r ../ja-tune.zip .` で zip を作る。
3. Claude Desktop の Settings > Capabilities > Skills からアップロードして差し替える。

インストール先のコピーを直接編集しない。このリポジトリを正とする。
