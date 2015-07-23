`注意：版本可能會更新，安裝指令可能會變動，建議進每個套件的網址了解詳情後再操作。`

---

**必要項目**

- [系統套件](#系統套件)

**各開發環境、系統套件與工具**

- [Ruby (以及 Ruby on Rails)](#ruby)
- [Node.js](#nodejs)
- [資料庫／系統服務](#資料庫／系統服務)
  - [PostgreSQL](#postgresql)
  - [Redis](#redis)
  - [MongoDB](#mongodb)
- [常用工具](#常用工具)
  - [lunchy](#使用-lunchy-來管理啟動服務)
  - [Pow](#使用-pow-作為開發用伺服器)

---

## 系統套件

OS X 10.10 Yosemite。

### 安裝 Command line Tools

> Xcode Command line Tools 會提供一些開發者常用的指令工具，例如 `git`、`gcc`、`make`，也包含安裝 Ruby 及一些 gem 所需要的 C 編譯環境。

```bash
$ xcode-select --install
```

<kbd>Enter</kbd> 後會跳出一個提示視窗，若以後會需要全套 Xcode 可以選擇「Get Xcode」，否則按「Install」就好。

> 若沒有要開發 Mac 或 iOS 應用程式，則全套 Xcode 非必備，不安裝可以省下近 4GB 的磁碟空間。

### 安裝 [Homebrew](http://brew.sh/)

> [Homebrew](http://brew.sh/) 是 OS X 下的套件管理工具，類似 Debian、Ubuntu 底下的 `apt-get` 或 Fedora、CentOS、Red Hat Linux 裡的 `yum`。

```bash
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

### 安裝 Git

系統內建的 Git 通常比較舊，跑 `$ brew install git` 可以用 Homebrew 安裝最新版本。

### 安裝系統 [Node.js](https://nodejs.org/)

> Mac OS X 系統內並無內建 Node.js，需要自行安裝。

前往 [https://nodejs.org/download/](https://nodejs.org/download/)，選擇 Macintosh Installer 下載並安裝。

### 安裝 Java

> 有時候需要使用與 Java 有關的開發工具，必須安裝 Java Platform (JDK)。

前往 [http://www.oracle.com/technetwork/java/javase/downloads](http://www.oracle.com/technetwork/java/javase/downloads)，點選 Java SE Downloads 下的 Java Download 圖示進到下載頁面，在 Java SE Development Kit 下勾選「Accept License Agreement」然後下載 Mac OS X x64 版來安裝。

### 安裝 ImageMagick

> ImageMagick 是一個開源的影像處理套裝，也被不少需要對圖片進行裁切、縮放、濾鏡的套件依賴。

```bash
$ brew install imagemagick
```

### 安裝 Qt

> 跑一些自動化測試會用到 Qt，例如使用 `capybara-webkit`。

```bash
$ brew install qt
```

### 安裝 Graphviz

> Graphviz 是一個被廣泛運用的命令行關係圖繪製軟體，同時被 rails-erd 等自動 ERD 繪製工具所需要。

```bash
$ brew install gts librsvg freetype
$ brew install graphviz --with-bindings --with-freetype --with-librsvg --with-pango
```

---

## Ruby

> 雖然系統大多都已經內建了 `ruby`，但是使用系統 Ruby 進行開發容易弄髒系統環境、搞壞系統套件相依性。所以第一時間我們就要用 [rbenv](https://github.com/sstephenson/rbenv) 或 [RVM](https://rvm.io/) 等工具建置出使用者專屬的開發用 Ruby 環境再繼續。我們推薦較為容易理解的[後者](https://rvm.io/)。

> [RVM (Ruby Version Manager)](https://rvm.io/) 是一套可以安裝並切換不同版本 Ruby 的工具，可以滿足我們在開發時，使用不同版本 Ruby 或者 gemset 的需求，尤其在同時進行不同專案的時候。

### 安裝 [RVM](https://rvm.io/)

```bash
$ brew install gnupg gnupg2
```

```bash
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable
```

> TIP: RVM 在安裝時會把相關的 loading script 自動加進 `~/.bashrc`、`~/.zshrc` 和 `~/.profile` 裡，讓它每次在開啟新 shell 時都會載入。如果使用進階的方式管理 dotfiles 的話，就將那幾行 script 改放到 `.shell_profile`、`.profile_after_initialized` 等你想放的地方即可。注意 RVM 一定要擺在最後 load (e.g. 放在 NVM 之後)，不然 RVM 會該 (NVM 不會)。

### 使用 RVM 安裝 Ruby

```bash
$ source ~/.rvm/scripts/rvm
$ rvm install 2.2.0
```

後面的 `2.0.0` 可以換成需要的 ruby 版本，例如：`$ rvm install 2.1.5`、`$ rvm install 1.9.3`... etc.。

> 使用 `$ rvm list` 可以查看目前所有已安裝的 ruby 版本，`rvm use x.x.x` 可以切換版本。

我們需要把 rvm 的預設 ruby 修改成我們慣用的版本，不然預設還是會去使用 system ruby：

```bash
$ rvm use 2.2.0 --default
```

(`2.0.0` 可以改成需要的版本)

#### 設定 Gem

讓安裝新 gem 時不帶文件，可以省很多安裝時間 (因為裝了通常也不會去看，現在上網就可以看到格式漂亮的文件，有問題 Google 就找得到答案)：

```bash
$ echo 'gem: --no-document' > ~/.gemrc
```

__`如果沒有要進行 Rails 的開發，可以在此打住`__

### 安裝 Rails

```bash
$ gem install rails
```

---

## Node.js

> 因為 node 版本更新迅速，也避免弄亂系統裡唯一的 node，因此強烈建議不要使用安裝包或 Homebrew 來裝 node。

> 我們使用 [NVM (Node Version Manager)](https://github.com/creationix/nvm) 來安裝各版獨立的 node 環境，便於日後隨意切換版本。

### 安裝 [NVM (Node Version Manager)](https://github.com/creationix/nvm)

```bash
$ curl https://raw.githubusercontent.com/creationix/nvm/v0.24.1/install.sh | bash
```

然後重新開啟 terminal 視窗，執行 `$ nvm` 就可以看到 nvm 的說明了。

> TIP: NVM 在安裝時會把相關的 loading script 自動加進 `~/.bashrc`，讓它每次在開啟新 shell 時都會載入。如果使用 zsh 或其他 shell 的話，需要手動把 `export NVM_DIR="/Users/OOOO/.nvm"`、`[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"  # This loads nvm` 手動加進（例如）`~/.zshrc` 裡。又或是有用進階的方式管理 dotfiles 的話，就將它改放到 `.shell_profile`、`.profile_after_initialized` 等。

> TIP: 如果裝完 NVM 後 RVM 出現 `Warning! PATH is not properly set up, ... is not at first place ...` 的警告，有可能是因為 NVM 安裝時在 `~/.bashrc` 檔末也加了東西，導致 RVM 偵測不到它在 `~/.bashrc` 的載入 script，這時只要改一下 `~/.bashrc` 的指令順序，把 `export PATH="$PATH:$HOME/.rvm/bin" # Add RVM to PATH for scripting`、`[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm" # Load RVM into a shell session *as a function*` 兩行移到最後面就好了。

### 使用 NVM 安裝 Node.js

```bash
$ nvm install v0.10.32
```

後面的 `v0.10.32` 可以換成需要的 node 版本。使用 `$ nvm ls-remote` 指令可以查看哪些版本是可以安裝的。

> 使用 `$ nvm list` 可以查看目前所有已安裝的 node 版本，`nvm use vx.x.x` 可以切換版本。

再來需要設定預設的版本：

```bash
$ nvm alias default v0.10.32
```

---

## 資料庫／系統服務

### PostgreSQL

使用 Homebrew 安裝 PostgreSQL：

```bash 
$ brew install postgres
```

讓 PostgreSQL 服務在開機時啟動，以及立即啟動服務：

```bash
$ mkdir -p ~/Library/LaunchAgents
$ ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```

建立預設使用者：

```bash
$ createuser postgres --superuser --createrole --createdb --replication
```

這時應該要可以用 `$ psql --username=postgres` 登入資料庫。

### MongoDB

使用 Homebrew 安裝 MongoDB：

```bash 
$ brew install mongodb
```

讓 MongoDB 服務在開機時啟動：

```bash
$ mkdir -p ~/Library/LaunchAgents
$ ln -sfv /usr/local/opt/mongodb/*.plist ~/Library/LaunchAgents
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.mongodb.plist
```

### Redis

使用 Homebrew 安裝 Redis：

```bash 
$ brew install redis
```

讓 Redis 服務在開機時啟動，以及立即啟動 redis 服務：

```bash
$ mkdir -p ~/Library/LaunchAgents
$ ln -sfv /usr/local/opt/redis/*.plist ~/Library/LaunchAgents
$ launchctl load ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```

這時在 terminal 輸入 `redis-cli ping` 應該要能得到一個 `PONG`。

--

## 開發工具

## 使用 [lunchy](https://github.com/eddiezane/lunchy) 來管理啟動服務

> [lunchy](https://github.com/eddiezane/lunchy) 包裝了原本用來操作 [launchd](http://en.wikipedia.org/wiki/Launchd) (OS X 用來管理作業系統 services 及 processes 所用之框架) 的 `launchctl`，讓我們得以使用 linux-like 的 (例如) `lunchy start postgres` 來取代原本的 `launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`。

```bash
$ sudo /usr/bin/gem install lunchy
```

> TIP: 系統指令工具類的 gem 可以用 sudo 裝，就不會被 rvm 切換 ruby 或 gemset 影響。

### 使用 [Pow](http://pow.cx/) 作為開發用伺服器