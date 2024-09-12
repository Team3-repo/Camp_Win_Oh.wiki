## 匯出 extensions.txt
```code --list-extensions > extensions.txt```


### 清單如下
```
blanu.vscode-styled-jsx
bmewburn.vscode-intelephense-client
cipchk.cssrem
clinyong.vscode-css-modules
codezombiech.gitignore
cweijan.vscode-mysql-client2
dbaeumer.vscode-eslint
devsense.composer-php-vscode
devsense.intelli-php-vscode
devsense.phptools-vscode
devsense.profiler-php-vscode
digitalbrainstem.javascript-ejs-support
dsznajder.es7-react-js-snippets
eamodio.gitlens
esbenp.prettier-vscode
fabiospampinato.vscode-todo-plus
figma.figma-vscode-extension
formulahendry.auto-rename-tag
formulahendry.code-runner
github.codespaces
github.copilot
github.copilot-chat
github.remotehub
glenn2223.live-sass
humao.rest-client
irongeek.vscode-env
j69.ejs-beautify
kevinrose.vsc-python-indent
mgmcdermott.vscode-language-babel
mhutchie.git-graph
ms-ceintl.vscode-language-pack-zh-hant
ms-python.debugpy
ms-python.python
ms-python.vscode-pylance
ms-vscode-remote.remote-containers
ms-vscode-remote.remote-ssh
ms-vscode-remote.remote-ssh-edit
ms-vscode-remote.remote-wsl
ms-vscode.live-server
ms-vscode.remote-explorer
ms-vscode.remote-repositories
ms-vscode.remote-server
mtxr.sqltools
mtxr.sqltools-driver-mysql
oderwat.indent-rainbow
pkief.material-icon-theme
redjue.git-commit-plugin
ritwickdey.liveserver
saoudrizwan.claude-dev
sketchbuch.vsc-quokka-statusbar
streetsidesoftware.code-spell-checker
stuart.unique-window-colors
wallabyjs.console-ninja
wallabyjs.quokka-vscode

```
## 匯入 extensions

執行以下命令來讀取 .txt 檔案並安裝擴展：

### 打開 windows 的 powershell

```Get-Content extensions.txt | ForEach-Object { code --install-extension $_ }```

這個命令會逐行讀取 extensions.txt，並使用 code --install-extension 來安裝每個擴展。

### macOS

`cat extensions.txt | xargs -L 1 code --install-extension
`