1. secretsからUSER_NAME(接続ユーザ名), HOST_ADDRESS(IPv4アドレス), SSH_KEY(秘密鍵の中身)を更新する
    - https://github.com/opt-tech-rd/isucon2020-wkktmtos/settings/secrets/actions
1. 一度ログインしてホームディレクトリにこのリポジトリをクローンする
    - `git clone https://github.com/opt-tech-rd/isucon2020-wkktmtos.git $USER`
1. deploy.sh, build.shをうまいこと書き換えて、これらを実行するだけでアプリのビルドとデプロイ（再起動）ができるようにする
1. deployワークフロー実行
    - https://github.com/opt-tech-rd/isucon2020-wkktmtos/actions?query=workflow%3Adeploy

ここまで1時間以内にやっておきたい。