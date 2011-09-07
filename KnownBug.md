# 既知のバグ

ここに書いて貰えれば誰かが解析してvim-devにポストしてくれるかも。

## 入力文字列を変更してもcompletefuncが呼ばれない

文字入力後にユーザ関数補完でポップアップを出した後、入力文字列を変更しても補完関数が呼ばれない

vim-dev にて @koron 氏がbram氏と議論中

https://groups.google.com/d/topic/vim_dev/CuJiNWnc08U/discussion

https://groups.google.com/d/topic/vim_dev/LnzUVtYnGoE/discussion

## autoload関数を読み込むとコマンド行が1行ずれる

eval.c の ex_function で msg_scroll = TRUE しているのが問題。主に autoload を使ったコマンド行カスタマイズスクリプトで弊害が発生。例: vim-ambicmd
vim-dev にて@mattn によるpatch提案中

https://groups.google.com/d/topic/vim_dev/Zzm-Y32nQ3s/discussion

