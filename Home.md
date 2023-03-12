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
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/.mujoco/mujoco200/bin
```

3. 依存ソフトウェアの導入  
`libosmesa6`が何者か不明だが、リンク手順にしたがって導入する。ついでに、pip, mujoco-pyも導入する。
```
sudo apt update
sudo apt install gcc
sudo apt install libosmesa6-dev
sudo apt install python3-pip
pip install mujoco-py
sudo apt install libgl1-mesa-dev xorg-dev
```

4. アクティベーションキーの導入
キーが無いと後述の手順でエラーとなる。  
mujocoインストールディレクトリ`~/.mujoco/mujoco200/bin`以下に`mjkey.txt`格納する。
[リンク](https://qiita.com/momomo_rimoto/items/2841f1f15d364c2377a1)先
記載のディレクトリは間違っているようである。
```
curl -O https://www.roboti.us/file/mjkey.txt
```

5. simulationを起動
```
cd ~/.mujoco/mujoco200/bin
./simulate ../model/humanoid.xml
```
下記エラーが発生した。
```
MuJoCo Pro version 2.00
ERROR: could not initialize GLFW
```



