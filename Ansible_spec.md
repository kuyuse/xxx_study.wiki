# Ansible_specについて
Ansibleの設定ファイルをもとにSeverspecのテスト先とその内容(ロール)を決め、テストを実行します。

<br>

 - Ansibleの設定ファイルを使ってServerspecを実行するテンプレート作成用Gem(ansible_spec)を作りました。
https://qiita.com/volanja/items/5e97432d6b231dbb31c1

 - githubのリポジトリ
https://github.com/volanja/ansible_spec

<br>

## serverspecではなく、Ansible_specを使う利点
 - 複数ホスト・複数Roleのテストを実行できる。

 - Serverspec用の設定ファイルとAnsibleの設定ファイルの二重管理を解消できる。

 - Ansibleのディレクトリ構成をもとにテストを実行できる。(roles/nginx/spec/nginx_spec.rb)

<br>

# テストを実行するための3つの設定ファイル
 - Rakefile
 - spec_helper.rb
 - .ansiblespec

## Rakefile

 - テスト実行の起点となるRakefileでは、hostsファイルの設定情報を取得し、テスト実行対象のホスト名の指定と、そのホストにどの役割に対するテストを実
行するかを定義します。

 - 取得した各ホスト名をTARGET_HOSTという環境変数に格納し、「spec/指定し
た役割のディレクトリ/*_spec.rb」のファイルを実行するようにタスクが定義さ
れています。

## spec_helper.rb

 - 各テストコードの実行時にどのホストに対して実行すべきかをspec_helper.rbにて設定する。

 - テストで利用できるように変数の設定も行っている。



## 簡単にまとめると
1. rakeコマンド実行

1. Rakefileを読み込む
　→対象ホストとタスクを設定する
　　→load_ansible.rbのget_properties()を使用して、ホストの情報を取得する
　　　→.ansiblespecを読み込む
　→実行するテストソースを設定する

1. spec_helper.rbを読み込む
　→load_ansible.rbのget_variables()を使用して、変数の情報を取得する

1. 個々のテストを実行する
　→Rakefileで指定した「spec/指定した役割のディレクトリ/*_spec.rb」を実行する

のような流れになる。


## 実行コマンド
 - テスト対象の確認

```
rake -T
```

 - テスト実行

```
rake serverspec:all    # テスト対象をすべて実行

rake serverspec:test1  # - name: test1 のみ実行
```

<br>

.ansiblespecの設定を指定して実行することもできる
```
PLAYBOOK=site.yml INVENTORY=hosts rake serverspec:Ansible-Sample-TDD

PLAYBOOK=site.yml rake serverspec:Ansible-Sample-TDD

INVENTORY=hosts rake serverspec:Ansible-Sample-TDD

VARS_DIRS_PATH=inventories/staging rake serverspec:Ansible-Sample-TDD

HASH_BEHAVIOUR=merge rake serverspec:Ansible-Sample-TDD