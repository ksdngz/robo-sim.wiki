Welcome to the robo-sim wiki!
## 初期設定
### wsl2環境でのmujoco立ち上げ
1. [リンク](https://qiita.com/momomo_rimoto/items/2841f1f15d364c2377a1)
を参考に、mujocoをダウンロードし、`.mujoco`に展開する。
```
mkdir exp-mujoco && cd exp-mujoco
wget https://www.roboti.us/download/mujoco200_linux.zip
unzip mujoco.zip -d /home/{username}/.mujoco
mv ~/.mujoco/mujoco200_linux/ ~/.mujoco/mujoco200
rm mujoco200_linux.zip 
```
2. 環境変数を追加
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/.mujoco/mujoco200/bin

3. その他ソフトウェアの導入
ビルドに必要そうな下記の導入。`libosmesa6`が何者かは不明。。
```
sudo apt update
sudo apt install gcc
sudo apt install libosmesa6-dev
```

