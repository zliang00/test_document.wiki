# ＊ VMware Player に Ubuntu Server を入れたメモ

## ＊＊ 下ごしらえ
### ＊＊＊ OSイメージを入手
ubuntu-12.04.2-server-amd64.iso とか

### ＊＊＊ VMware Player をインストール

### ＊＊＊ 新規仮想マシンの作成

## ＊＊ 一般的な設定
### ＊＊＊ proxy 設定

> $ sudo vi ~/.profile  

```
export http_proxy=http://user:pw@IP:port/
```

> $ sudo vi /etc/apt/apt.conf.d/00proxy

以下を追記  
最後のセミコロンを忘れないように  
```
Acquire::http::Proxy 'http://user:pw@IP:port';
Acquire::ftp::Proxy 'ftp://user:pw@IP:port';
```

> $ sudo vi /etc/apt/apt.conf

以下も書く（jubatusインストールに必須）  
最後のセミコロンを忘れないように  
```
Acquire::http::Proxy 'http:://user:pw@IP:port/';
```

まだ英語キーボードなので、がんばって入力  

### ＊＊＊ 日本語キーボードにする

> $ sudo apt-get update  
> $ sudo aptitude install console-data  
> $ sudo cp /usr/share/zoneinfo/Asia/Tokyo /etc/localtime  
> $ date  
> ※表示時刻が JST なのを確認してから  
> $ sudo dpkg-reconfigure keyboard-configuration  

以下でもいいみたい  

> $ sudo apt-get install keyboard-configuration

以下の２コマンドだと、次回ログインすると元に戻ってしまう

> $ sudo dpkg-reconfigure console-data  
> $ sudo dpkg-reconfigure console-setup


### ＊＊＊ fbterm でコンソールに日本語表示
フォントリストを見る  

> $ sudo apt-get install fontconfig

日本語フォントがなければ、梅フォントを入れる  

> $ sudo apt-get install ttf-umefont

UTF8 をコンソールに表示したい  

> $ sudo apt-get install fbterm

fbtermをユーザみんなで使う  

> $ sudo chmod u+s /usr/bin/fbterm  
> $ vi ~/.fbtermrc

以下を追記  
```
font-names=Ume Gothic
font-size=16
```

設定できる解像度を見る  

> $ fbterm --vesa-mode=list | grep 1024

解像度を設定する(1024x768-32bpp)  

> $ fbterm --vesa-mode=321

※ fbterm は exit で抜けられる  

### ＊＊＊ 解像度変更

> $ sudo vi /etc/initramfs-tools/modules

以下の２行を追加  
```
uvesafb
fbcon
```

> $ sudo vi /etc/modprobe.d/uvesafb.conf

以下を追記  
```
options uvesafb mode_option=1024x768-32
```

> $ sudo vi /etc/default/grub

以下を書き換え  
```
GRUB_CMDLINE_LINUX_DEFAULT='quiet splash video=uvesafb'
```

> $ sudo apt-get install v86d  
> $ sudo update-initramfs -u  
> $ sudo update-grub

追記：UbuntuServer14は以下で解像度が変更できた  
日本語は表示できない  

> $ sudo vi /etc/default/grub

以下を追記  
```
GRUB_CMDLINE_LINUX="vga=793"  # 1024x768-32bit
```

### ＊＊＊ 色を変える
ls したときのディレクトリが  
黒背景＋紺色文字で、超見づらいので変える。  

> $ dircolors -p .dircolors

書き換え（紺色文字のまま背景を白にする）  
```
DIR 01;34
↓
DIR 01;34;47
```

即反映  

> $ eval $(dircolors -b .dircolors)

Ubuntu では $HOME に .dircolors があれば自動的に読み込まれる  

## ＊＊ 個人的趣味
### ＊＊＊ 日本語系パッケージを設定
Ubuntu Server のバージョンが 12.04.2 なので、こんな感じ。  

> $ wget -q https&#58;//www.ubuntulinux.jp/ubuntu-ja-archive-keyring.gpg -O- | sudo apt-key add -  
> $ wget -q https&#58;//www.ubuntulinux.jp/ubuntu-jp-ppa-keyring.gpg -O- | sudo apt-key add -  
> $ sudo wget https&#58;//www.ubuntulinux.jp/sources.list.d/precise.list -O /etc/apt/sources.list.d/ubuntu-ja.list  
> $ sudo apt-get update  
> $ sudo apt-get upgrade  
> ※ ↓日本語用DVD相当の設定を入れる  
> $ sudo apt-get install ubuntu-defaults-ja  

wget が通らなかった（プロクシがめんどくさいLANにいるので）ので、  
windows 側で DL して、ubuntu に渡して apt-key した。  

ついでに emacs を入れる  

> $ sudo apt-get install emacs  
> $ sudo apt-get install emacs-env-ja

emacs から iBus と Mozc を使えるようにする。  

> $ sudo apt-get intall ibus-mozc  
> $ sudo apt-get intall emacs-mozc-bin

.emacs に以下を入れる  
```
(setq mozc-leim-title "[Mozc]")
(require 'mozc nil t)
(setq default-input-method "japanese-mozc")
;; ウィンドウシステム入れてないので、カナ漢変換候補をエコーエリアに出す
(setq mozc-candidate-style 'echo-area)
```
language-environment とか 各種の coding-system なんかは、  
あちこちに載っているので、  
そちらを参照しつつ、全部記入。  

emacs を起動して  
Ctrl-\ をするとカナ漢が動く！  
ちょっと感激。  
KKC でカナ漢ができず、  
ソース中のコメントが全部ひらがなだから、  
「ぼうけんのしょはきえてしまいました」みたいになってた昨日におさらばだぜ！  
（英語で書けば良かったのか？）  

### ＊＊＊ ウィンドウマネージャを入れたい
探し中

### ＊＊＊ Jubatus を入れる

> $ sudo vi /etc/apt/sources.list.d/jubatus.list

以下を追記  

```
deb http://download.jubat.us/apt binary/
```

> $ sudo apt-get update  
> $ sudo apt-get upgrade  
> $ sudo apt-get install jubatus

ruby のクライアントは 1.9 以上  
$ ruby -v とやってみて、1.9未満であればバージョンアップ  

> $ sudo apt-get install ruby1.9.3  
> $ sudo apt-get install rubygems  
> $ sudo gem install jubatus  
> ↑これでダメなら明示的にproxy指定する  
> $ sudo gem install jubatus -p http&#58;//user:pw@IP:port/  

### ＊＊＊ Ubuntu Server 12.04  のログイン時のコンソール画面を大きくする

uvesafb とか fbcon とかの設定をすると良いらしい。  
以下参照  
https://forums.ubuntulinux.jp/viewtopic.php?pid=44052

ログイン後、日本語を表示するために、fbterm を使っている。  
.fbtermrc に設定すれば、色々変えられる。  

### ＊＊＊ シンプルなインストール手順
#### ＊＊＊＊ apt-get install したもの  
build-essential  
ruby  
ruby-dev  
python-pip  
python-scipy  
jubatus 要プロクシ  
↓  
sudo apt-get -o Acquire::http::proxy="http&#58;//ユーザ名:パスワード@プロキシサーバIPアドレス:プロキシサーバポート" install hogehoge  

#### ＊＊＊＊ そのた  
gem update --http-proxy http&#58;//hogehoge:xxxx/  
gem install jubatus --http-proxy http&#58;//hogehoge:xxxx/  
pip install google-apputils --proxy=http&#58;//... ← chainer に必要  
pip install chainer --proxy=http&#58;//user@proxy.example.jp:80  
