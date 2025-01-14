## rfriends3のインストール手順(LXD編）  
  
　LXDでrfriends3の環境を作ってみました。    
　LXDに関しては初心者ですので、突っ込みどころ満載だと思います。  
   
> [!CAUTION]
> ホスト側とコンテナ側を混同しやすいので注意が必要です。  
  
## １．ホスト側の設定  
    
　ホストはUbuntu 24.04.1 LTSで行いました。  
  
１）LXDインストールと初期化  
    
lxd導入済みの場合は飛ばしてください。  
  
初期化(init)に関しては、基本的に省略時設定で進めます。  
すべてリターンでOK.  
```
$ sudo snap install lxd  
$ sudo lxd init   
```  
２）コンテナ作成  
    
rfriends3というubuntu 24.04のコンテナを作成します。  
```  
$ sudo lxc launch ubuntu/24.04 rfriends3  
Creating rfriends3
Starting rfriends3
```  
## ２．ユーザradioの作成  
    
rfriends3コンテナを起動し、ユーザradioを作成します。    
    
ホスト側で以下のコマンドを実行（rootでログイン）  
```  
$ sudo lxc exec rfriends3 -- /bin/bash  
```  
    
コンテナ側で以下のコマンドを実行  
ユーザはradio、パスワードはpassと仮定します。    
```  
# adduser radio  
# gpasswd -a radio sudo  
# exit  
```  
## ３．rfriendsのインストール  
    
ホスト側で以下のコマンドを実行し、ユーザradioでログインします。  
```  
$ sudo lxc exec rfriends3 -- su radio  
```  
  
コンテナ側で以下のコマンドを実行し、rfriends3をインストールします。  
```  
$ cd ~/  
$ rm -rf rfriends3_ubuntu
# sudo apt-get install git -y  
$ git clone https://github.com/rfriends/rfriends_ubuntu.git
$ cd rfriends_ubuntu  
$ sh rfriends_ubuntu.sh  
finished  
```
$ hostname -i  
```
IPアドレスが表示されます。  
```
$ exit  
```  
exitしてもコンテナは動作したままです。
    
## ４．rfriends3の起動
  
ホストのWEBブラウザから  
  
IPアドレス:8000  
  
でrfriends3が使えるようになります。  
使用法については  
[チュートリアル](https://github.com/rfriends/rfriends3/wiki/%EF%BC%90%EF%BC%90%EF%BC%8E%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB)   
を参照してください。
  
なお、コンテナを停止する場合は、ホスト側で  
```
$ sudo lxc stop rfriends3
```
です。  
  
以上  
  

