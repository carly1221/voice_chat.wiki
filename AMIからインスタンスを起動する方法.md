この手順に従えば、AMI（イメージ）から起動して数分でチャットを再開できます。



## 1. インスタンスの作成 (AWSコンソール)

1. **AMIから起動**: 作成したAMIを選択し「AMIからインスタンスを起動」。

2. **インスタンスタイプ**: 必ず `g4dn.xlarge` を選択（GPUがないとVOICEVOXが動作しません）。

3. **キーペア**: 手元に .pem ファイルがあるもの（例: `hidaka-tsui.pem`）を選択。

4. **ネットワーク (重要)**:

 * **セキュリティグループ**: 既存のグループ（80, 8001, 22番ポートが開いているもの）（例: `launch-wizard-2`）を選択。

5. **IAM ロール (最重要)**:

 * 「高度な詳細」の中にある** 「IAM インスタンスプロフィール」** で、S3アクセス権限のあるロール（例: `EC2-S3FullAccess-Role`）を必ず選択。



## 2. IPとセキュリティの更新

1. Elastic IPの付け替え:

 * 以前のインスタンスからIPを解放し、新しいインスタンスに関連付け直す。

2. SSH接続のリフレッシュ:

 * 手元のPCのターミナルで ssh-keygen -R [ElasticIP] を実行。
 * VSCodeで再接続し、yes を入力してホストキーを更新。


## 3. 動作確認（SSH接続後）

接続できたら、以下の4つを順に確認してください。

1. **GPUの生存確認**:

```
Bash

nvidia-smi
```
→ 表が表示されればOK。


2. **エンジンの起動確認**:

```
Bash

sudo systemctl status voicevox zundamon-api
```
→ 両方 active (running) ならOK。

3. **APIキーの生存確認**:

```
Bash

sudo cat /etc/systemd/system/zundamon-api.service
```
→ Environment の行に正しい sk-... が入っているか確認。

4. **ログのリアルタイム監視 (テスト用)**:

 * ブラウザでチャットを送る際に、以下のコマンドを打っておくと安心です。

```
Bash

sudo journalctl -u zundamon-api -f
```