# Welcome to the JavaSeminar wiki!
システム開発技術勉強会へようこそ。

## 留意事項です。

**1. 業務外ということで、あくまでもオフです。**<br>
**2. 個人名はなしで。**

## SpringToolSuite IDE環境作成
すみません。ググってください。

## codeanywhere Web環境作成

freeのインスタンスが作成できます。
個人PCにLinuxインストールする必要ありません。
https://codeanywhere.com/

共用アカウントを作成しました。
`mit.seminars.ac@gmail.com`
パスワードは個別に。

### 構築方法
上記サイトで個人アカウントを作成すれば、自分個人の環境が利用できます。
以下に作成した手順を記載しておきます。

まずはインスタンスの作成です。
なんとかこんな感じの画面にたどり着いて下さい。最初の最初は画面とっていませんでした。
![codeanywhere](https://user-images.githubusercontent.com/9310683/43684250-ab1d771a-98d7-11e8-9eb2-41d725b6233b.png)

CentOSを選択してください。
![instance](https://user-images.githubusercontent.com/9310683/43682541-bdac83dc-98b2-11e8-876f-04b61710511d.png)

#### 日本語環境整備

日本語パッケージの適用と文字コード設定
```
sudo yum -y groupinstall "Japanese Support"
sudo vi /etc/sysconfig/i18n
```

編集内容
```
LANG="ja_JP.utf8"
SYSFONT="latarcyrheb-sun16"
```

ロケールの確認

```
locale -a
```

リブートじゃなくてもいけると思うが、調べてない。

```
sudo reboot
```
#### 必要ソフトのインストール
JDKのインストールで最新を指定する。1.8以上が必要です。
```
yum search jdk
sudo yum -y install java-1.8.0-openjdk-devel.x86_64
java -version
```
zipのインストール
```
sudo yum -y install zip
sudo yum -y install unzip
```
mavenのインストール
```
sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
sudo yum install -y apache-maven
mvn --version
```
springのインストールで、公式と同じです。
```
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install springboot
spring --version
```

### セミナコンテンツの作成
フォルダを作成します。
```
cd
mkdir git
```

***
### コンテンツにpushする時が来たら。。。の手順です。

公開鍵の確認とsshの設定
```
cd .ssh
```
作成したインスタンスには、公開鍵が作成されています。
内容を送ってもらえれば、githubのセミナサイトに登録します。
登録するとgitプロトコルで通信できるようになり、ユーザ名とパスワードを入力せずpushできます。
わかる人は、どうぞ連絡してください。
まずは参照のみで、後ほど。
```
cat id_rsa.pub
```
![catpub](https://user-images.githubusercontent.com/9310683/43682544-d5fe96b4-98b2-11e8-8929-d5983c6584fa.png)
gitプロトコルは`git clone git@github.com:practiceSDT/JavaSeminar.git`な感じ。
```
vim config
```
編集内容
```
Host bitbucket.org
 StrictHostKeyChecking no
Host github.com
 StrictHostKeyChecking no
 HostName github.com
 User git
 IdentityFile "~cabox/.ssh/id_rsa"
Host heroku.com
 StrictHostKeyChecking no
```
***

### セミナのgithubからクローンしましょう。
```
cd
cd git/
git clone https://github.com/practiceSDT/JavaSeminar.git
```

親pomをインストールし、必要なレッスンを試してみます。
```
cd JavaSeminar/
cd mit-javaseminar-oo-parent/
mvn install
cd ..
cd mit-javaseminar-oo-lesson1/
mvn clean compile exec:java
```
一旦この辺りで。

springbootの一次貼り付け
```
cd
curl -O https://repo.spring.io/release/org/springframework/boot/spring-boot-cli/2.0.3.RELEASE/spring-boot-cli-2.0.3.RELEASE-bin.zip
unzip spring-boot-cli-2.0.3.RELEASE-bin.zip
cd /home/cabox/spring-2.0.3.RELEASE
sudo ln -s ./shell-completion/bash/spring /etc/bash_completion.d/spring
sdk ls springboot
```

```
javac -encoding UTF-8 -d mit/javaseminar/oo/lesson1/. mit/javaseminar/oo/lesson1/SimpleJanken.java
java -classpath mit/javaseminar/oo/lesson1/. mit.javaseminar.oo.lesson1.SimpleJanken
```