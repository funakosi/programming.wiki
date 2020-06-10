## インストール
- VirtualBox と Vagrantのインストールは事前に済ませておく
- 適当なフォルダ作成
  - vagrant init bento/amazonlinux-2
  - ファイルのIP箇所のコメントを外し、IPを適当に変更
- `vagrant up`
- https://app.vagrantup.com/bento/boxes/amazonlinux-2 
- https://techblog.recochoku.jp/5048

## デスクトップ環境構築
- https://urashita.com/archives/31409
- 上のサイトの内容を実行する
  - vns-pass:password

## seleniumお試しは以下とフォントインストール,Chromeインストールも以下
- https://qiita.com/onorioriori/items/371d2cc790f9d7bec505
- 日本語化はされているのでFONTSの設定は不要
- Webドライバはバージョンを確認してDLすること

## java/jdk
- sudo yum install -y java-1.8.0-openjdk
- sudo yum install -y java-1.8.0-openjdk-devel

## maven
- https://weblabo.oscasierra.net/install-maven-35-centos7/
- →この手順でいける

## git
- yum install git