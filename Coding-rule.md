# About this page（このページについて）
(TBW)
（あとで書く）


# Shell Script（シェルスクリプト）
## Basic strategy（基本方針）
* Write as a sh (=bourne shell. Not bash / csh / tcsh / ksh / zsh e.t.c.) as much as possible.
（可能な限りbourne shell準拠で書く。bash / csh / tcsh / ksh / zsh とかに依存する機能は、できるだけ使わない）
* Use built-in commands as much as possible.
（可能な限り、シェルの組み込みコマンドを使用する）


## Capital / uncapital letters for name of variables, unvariables, and functions（変数、定数、関数で大文字、小文字のどちらを使用するか）
* variables -> Use uncapital letters.
（変数 → 小文字）
* unvariables -> Use capital letters.
（定数 → 大文字）
* functions -> Use uncapital letters.
（関数 → 小文字）

## snake_case / camelCase /Chain-case for name of variables, unvariables, and functions（スネークケース、キャメルケース、チェインケースのどれを使用するか）
* all -> Use snake_case
（全部スネークケースを使用する）


## Indent（インデント）
* Use tab(\t).
（タブを使用する）

Because all indents exclude tab is not able to be used in '<<-' heardocuments.
（'<<-'を使用したヒアドキュメントでは、タブ以外を無視してくれないため）

## Names of functions（関数名の付け方）
Use system Hungarian notation（システムハンガリアン風に、接頭辞をつける形式を使用する）

## file dividing（ファイル分割）
* TBD

Devide 'APPROPRIATE SIZXE'（「適切なサイズ」に分割を） -> 'HOW LONG SIZE is it APPROPRIATE!'（幾つがその「適切なサイズ」とならやんだ！）:anger:

---
## memosrandom in japanese
* about file dividing
** 省メモリなら1 function - 1 file -> i-node 枯渇対策を考える
** 富豪メモリならall function - 1 file (e.g. /etc/init.d/functions)-> namespace 大丈夫か？　overwriteしない？　不要なfunction読み込む必要ある？

* about directory structure

+${TOOLS_HOME_DIR}

+-bin 実行ファイル（バイナリじゃないから"bin"って名前はアレかもしれないけど、まぁ慣習だわな）

+-conf 設定ファイル

+-log ログファイル

かなぁ。