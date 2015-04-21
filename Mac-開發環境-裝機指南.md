`注意：版本可能會更新，安裝指令可能會變動，建議進每個套件的網址了解詳情後再操作。`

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

### 安裝 ImageMagick

> ImageMagick 是一個開源的影像處理套裝，也被不少需要對圖片進行裁切、縮放、濾鏡的套件依賴。

```bash
$ brew install imagemagick
```

### 安裝系統 [Node.js](https://nodejs.org/)

前往 [https://nodejs.org/download/](https://nodejs.org/download/)，選擇 Macintosh Installer 下載並安裝。

### 安裝 Qt

> 跑一些自動化測試會用到 Qt，例如使用 `capybara-webkit`。

```bash
$ brew install qt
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

### 使用 RVM 安裝 Ruby

```bash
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

<del>為了在 terminal 直接使用 `nvm` 指令，需要執行以下命令把 `source $(brew --prefix nvm)/nvm.sh` 這行 script 加入 `.bash_profile`，讓它在每次開啓 shell 時自動執行：(如果使用 zsh 的話將 `.bash_profile` 改成 `.zshrc`，又或是 `.shell_profile`、`.profile_after_initialized` 等)</del>

_現在會自動加到 `.bashrc`_

然後重新開啟 terminal 視窗，執行 `$ nvm` 就可以看到 nvm 的說明了。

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

## 開發工具

### 使用 [Pow](http://pow.cx/) 作為開發用伺服器

### 使用 [Postgres.app](http://postgresapp.com/) 架起開發用 PostgreSQL 資料庫

### 使用 [MongoDB.app](https://github.com/gcollazo/mongodbapp) 架起開發用 MongoDB 資料庫