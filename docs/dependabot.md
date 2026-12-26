# Dependabot の旧設定(停止中)

毎日の自動実行を止めるため、2026-12-26 に `.github/dependabot.yml` を削除しました。
削除時点の設定内容をここに保存しています。

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: daily
    ignore:
      - dependency-name: actions/upload-artifact
        versions:
          - 4.3.0
          - 4.3.1
      - dependency-name: 'actions/*'
        update-types:
          - version-update: semver-major
```

## 設定の意味

- GitHub Actions の依存(`uses:` のバージョン)を毎日チェックし、更新があれば PR を作成する
- `actions/upload-artifact` の 4.3.0 と 4.3.1 は対象外
- `actions/*` のメジャーバージョン更新は対象外

## 再開するには

上の YAML を `.github/dependabot.yml` として `main` に置くと再開します。
実行回数を減らしたい場合は、`interval: daily` を `weekly` か `monthly` に変更してください。
