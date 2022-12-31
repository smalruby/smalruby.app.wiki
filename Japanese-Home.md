# スモウルビー：Smalruby

スモウルビーとは、 [Scratch 3.0](https://scratch.mit.edu)をベースにして開発している[Ruby](https://www.ruby-lang.org/ja/)の文法を学習できるウェブベースのプログラミング環境です。ウェブブラウザで https://smalruby.app にアクセスするだけで無料で利用できます。インストールやバージョンアップは必要ありません(※1)。

## スモウルビーのゴール

- プログラムの作成を通じてRubyの文法を学べること
- [RubyのプログラムからScratchのプログラムへ変換できること](#コードとRubyの相互変換)
- Scratchをリスペクトし、スモウルビー独自の拡張機能以外はブロックを追加せず、Scratchのプログラムをそのままスモウルビーで実行できること
- ScratchのプログラムからRubyのプログラムへ変換でき、それをrubyインタプリタで実行できること
- スモウルビーで作ったプログラムをScratchのサイト上で公開できること

## コードとRubyの相互変換

スモウルビーの特徴の一つは、ブロックを組み合わせて作ったプログラム(コード)を、Rubyタブを押すだけでRubyのプログラムに変換できることです。

| 図.Rubyタブを押すとRubyのプログラムに変換できる |
| --- |
| ![Rubyタブを押すとRubyのプログラムに変換できる](https://github.com/smalruby/smalruby.app/wiki/assets/images/code_to_ruby.png) |

さらに、RubyタブでRubyのプログラムを直接書くことができます。例えば、Rubyタブでキーボードを使って「move(10)」と入力してから、コードタブを押すと「(10)歩動かす」ブロックが追加できます。

| 図.Rubyのプログラムを直接書くことができる |
| --- |
| ![Rubyのプログラムを直接書くことができる](https://github.com/smalruby/smalruby.app/wiki/assets/images/ruby_example.png) |

このようにコードタブとRubyタブを使って、ブロックのプログラムとRubyのプログラムを相互に変換することができます。

スモウルビーのブロックとRubyの命令との対応については、次のページをご覧ください。

-  [[スモウルビーの基本的なブロックとRubyの命令との対応|Japanese Mapping between the basic blocks and Ruby]]
-  [[スモウルビーの拡張機能のブロックとRubyの命令との対応|Japanese Mapping between the extension blocks and Ruby]]

***

※1:一部の拡張機能を利用するためには、[Scratch Link](https://scratch.mit.edu/microbit)のインストールや利用する機器(micro:bit)のセットアップが必要です。
