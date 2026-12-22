# Terraform の共有キャッシュ

chezmoi は `~/.terraformrc` で共有キャッシュを有効にし、置き場の `~/.terraform.d/plugin-cache` を作成します。`terraform init` がキャッシュを再利用すると、新しい作業フォルダの `.terraform/providers` にはキャッシュへのシンボリックリンクが作られます。provider の実体を作業フォルダごとに複製せずに済み、init も速くなります。

## 同時実行

Terraform の共有キャッシュは並行実行の安全性が保証されていません。[Terraform CLI の公式ドキュメント](https://developer.hashicorp.com/terraform/cli/config/config-file#provider-plugin-cache)

次の場合は provider を取得し、共有キャッシュに書き込みます。同じ版がすでにキャッシュにある場合は、その実体がその場で上書きされることがあります。

- キャッシュにない版を初めて取得する場合
- ロックファイルに `darwin_arm64` の `h1` がない場合
- ロックファイルがない場合
- `terraform init -upgrade` を実行する場合

これらの init は、同じ版を使う別の作業フォルダの `terraform init`、`terraform plan`、`terraform apply` と重ねないでください。

## 復旧

checksum の不一致などで失敗したら `terraform init` をやり直します。キャッシュが壊れていれば、Terraform が provider を取り直します。それでも直らない場合は、該当する版の `~/.terraform.d/plugin-cache/<host>/<namespace>/<name>/<version>/darwin_arm64` を削除してから、もう一度 init します。

## ロックファイル

Mac 用の `h1` がロックファイルにない場合は、次のコマンドで追加します。指定するプラットフォームはリポジトリの CI に合わせてください。

```sh
terraform providers lock -platform=darwin_arm64 -platform=linux_amd64
```

## 既存の作業フォルダと掃除

`.terraform/providers` にすでに provider の実体がある場合、init をやり直してもシンボリックリンクには変わりません。共有キャッシュに切り替える場合は `.terraform/providers` を削除してから init します。

Terraform はキャッシュの古い版を自動削除しません。どの作業フォルダからも使わなくなった版は手動で削除してください。
