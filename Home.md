# Welcome to the JavaSeminar wiki!
システム開発技術勉強会へようこそ。

## 留意事項です。

**1. 業務外ということで、あくまでもオフです。**<br>
**2. 個人名はなしで。**

## SpringToolSuite IDE環境作成
すみません。ググってください。

## codeanywhere Web環境作成

アカウント
`mit.seminars.ac@gmail.com`

インスタンス作成は自力で。

# 日本語環境整備
> sudo yum -y groupinstall "Japanese Support"

> sudo vi /etc/sysconfig/i18n

編集内容
LANG="ja_JP.utf8"
SYSFONT="latarcyrheb-sun16"

locale -a

sudo reboot

yum search jdk
最新を指定1.8以上が必要
sudo yum -y install java-1.8.0-openjdk-devel.x86_64
java -version

sudo yum -y install zip
sudo yum -y install unzip

sudo wget http://repos.fedorapeople.org/repos/dchen/apache-maven/epel-apache-maven.repo -O /etc/yum.repos.d/epel-apache-maven.repo
sudo sed -i s/\$releasever/6/g /etc/yum.repos.d/epel-apache-maven.repo
sudo yum install -y apache-maven
mvn --version

curl -s "https://get.sdkman.io" | bash

source "$HOME/.sdkman/bin/sdkman-init.sh"

sdk install springboot
spring --version

cd
mkdir git

cd .ssh
cat id_rsa.pub
公開鍵を登録
vim config
編集内容
Host bitbucket.org
 StrictHostKeyChecking no
Host github.com
 StrictHostKeyChecking no
 HostName github.com
 User git
 IdentityFile "~cabox/.ssh/id_rsa"
Host heroku.com
 StrictHostKeyChecking no

git clone git@github.com:practiceSDT/JavaTestTool.git
cd JavaTestTool/
cd mit-javaseminar-oo-lesson1
vim pom.xml
git commit -a -m "Add exec:java to pom."
git push

親POMはローカルリポジトリにインストール
mvn clean install
mvn clean install exec:java

curl -O https://repo.spring.io/release/org/springframework/boot/spring-boot-cli/2.0.3.RELEASE/spring-boot-cli-2.0.3.RELEASE-bin.zip
unzip spring-boot-cli-2.0.3.RELEASE-bin.zip
cd /home/cabox/spring-2.0.3.RELEASE
sudo ln -s ./shell-completion/bash/spring /etc/bash_completion.d/spring

sdk ls springboot

javac -encoding UTF-8 -d mit/javaseminar/oo/lesson1/. mit/javaseminar/oo/lesson1/SimpleJanken.java
java -classpath mit/javaseminar/oo/lesson1/. mit.javaseminar.oo.lesson1.SimpleJanken

