# Rails環境構築
```
# zshをデフォルトに設定
$ chsh -s /bin/zsh

# ログインシェルを表示
$ echo $SHELL
# 以下のように表示されれば成功
/bin/zsh
```
もしecho $SHELLコマンドで、/bin/zshと表示されなかった場合は、一度ターミナルを閉じて再度開いた上でもう一度echo $SHELLコマンドを打ってください。

## 1. Command Line Toolsを用意
```
$ xcode-select --install
```
インストールをクリックして同意する

## 2. Homebrewを用意
```
$ cd  # ホームディレクトリに移動
$ pwd  # ホームディレクトリにいるかどうか確認
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"  # コマンドを実行
```
①エンターキーの入力を求められたらを入力しましょう
②パスワードの入力を求められたらパスワードを入力後にエンターを入力しましょう
③その後、ダウンロードが完了し、再びコマンドを入力できるようになれば成功

## 2-2. Homebrewがインストールされているか確認しましょう
```
$ brew -v
```

Homebrewのバージョン情報が表示されれば無事にインストールされています。
```
$ brew -v
Homebrew 2.1.13
```

### 2-3. Homebrewをアップデートしましょう
```
$ brew update
```

### 2-4. Homebrewの権限を変更しましょう
```
$ sudo chown -R `whoami`:admin /usr/local/bin
```

## 3. Rubyをインストールしよう
### 3-1. rbenv と ruby-buildをインストールしましょう
Rubyの土台となる、rbenvとruby-buildを、Homebrewを用いてインストールします。以下のコマンドを実行しましょう。<br>
```
$ brew install rbenv ruby-build
```


### 3-2. rbenvをどこからも使用できるようにしよう
```
$ echo 'eval "$(rbenv init -)"' >> ~/.zshrc
```

### 3-3. zshrcの変更を反映させましょう
```
$ source ~/.zshrc
```

### 3-4. readlineをinstallしよう
```
$ brew install readline
```

### 3-5. readlineをどこからも使用できるようにしよう
```
$ brew link readline --force
```

### 3-6. rbenvを利用してRubyをインストールしよう
```
$ RUBY_CONFIGURE_OPTS="--with-readline-dir=$(brew --prefix readline)"
$ rbenv install 2.5.0
```

### 3-7. 利用するRubyのバージョンを指定しましょう
```
$ rbenv global 2.5.0
```

### 3-8. rbenvを読み込んで変更を反映させましょう
```
$ rbenv rehash
```

### 3-9. Rubyのバージョンを確認しましょう
```
$ ruby -v
```

## 4. MySQLを用意しよう

### 4-1. MySQLのインストールをしましょう
```
$ brew install mysql@5.7
```

### 4-2. MySQLの自動起動設定をしましょう
```
$ mkdir ~/Library/LaunchAgents 
$ ln -sfv /usr/local/opt/mysql\@5.7/*.plist ~/Library/LaunchAgents
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mysql\@5.7.plist 
```

### 4-3. mysqlコマンドをどこからでも実行できるようにしましょう
```
# mysqlのコマンドを実行できるようにする
$ echo 'export PATH="/usr/local/opt/mysql@5.7/bin:$PATH"' >> ~/.zshrc
$ source ~/.zshrc
# mysqlのコマンドが打てるか確認する
$ which mysql
# 以下のように表示されれば成功
/usr/local/opt/mysql@5.7/bin/mysql
```

## 5. Railsを用意しよう

### 5-1. bundlerをインストールしましょう
```
$ gem install bundler
```

### 5-2. Railsをインストールしましょう
```
$ gem install rails --version='5.2.3'
```

### 5-3. rbenvを再読み込みしておきましょう
```
$ rbenv rehash
```

### 5-4. Railsが導入できたか確認しよう
```
$ rails -v
```