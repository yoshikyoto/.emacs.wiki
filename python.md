python2とpython3の共通ページです

### python3コマンドを使いたい

Mac等、一部環境では `python` でpython2が、 `python3` でpython3が実行されるようになっている場合がある。
このときemacsのシンタックスチェックは `python` コマンドを見に行くので `python3` を見に行かせたい。

多分やり方はあるんだろうけど、正直これはバイナリを入れ替えて python2/python3 を変更した方が早そう...（自己責任でお願いします）
（aliasを定義したりelispに定義する方法もあるのだが、どのシェルにエイリアスを定義すればいいのか、elispのどの変数をsetすれば良いのかよくわからなかった）

```
$ python --version
Python 2.7.10

$ which python
/usr/bin/python

$ which python3
/usr/local/bin/python3

$ sudo mv /usr/bin/python /usr/local/bin/python2

$ sudo ln -s /usr/local/bin/python3 /usr/local/bin/python

$ python --version
Python 3.7.1
```

### pep8規約チェック

`flake8`をpipで入れる。

```
sudo pip3 install flake8
```

`flake8` を入れている状態で flycheck をオンにしつつ python のファイルを開くと、pep8による規約違反が出るようになる。