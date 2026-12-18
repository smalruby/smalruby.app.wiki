> **This wiki has moved.** The documentation is now in [docs/ of smalruby3-editor](https://github.com/smalruby/smalruby3-editor/tree/develop/docs). For Mesh v2, see [docs/extension-mesh-v2](https://github.com/smalruby/smalruby3-editor/tree/develop/docs/extension-mesh-v2).
>
> **この wiki は移りました。** 説明は [smalruby3-editor の docs/](https://github.com/smalruby/smalruby3-editor/tree/develop/docs) にあります。メッシュ v2 は [docs/extension-mesh-v2](https://github.com/smalruby/smalruby3-editor/tree/develop/docs/extension-mesh-v2) をご覧ください。

# スモウルビー：Smalruby

スモウルビーとは、 [Scratch 3.0](https://scratch.mit.edu)をベースにして開発している[Ruby](https://www.ruby-lang.org/ja/)の文法を学習できるウェブベースのプログラミング環境です。 **ウェブブラウザで https://smalruby.app にアクセスするだけで無料で利用できます** 。インストールやバージョンアップは必要ありません(※1)。

[最近のニュース >](https://github.com/smalruby/smalruby3-develop/discussions/categories/announcements)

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

## 協力のお願い

スモウルビーのプロジェクトでは、現在、以下の協力をお願いしています。ご興味がある方は contact@smalruby.jp までメールでご連絡ください。

- スモウルビーの書籍「[小学生から楽しむ きらきらRubyプログラミング](https://amzn.to/3Q9in4q)」を利用して、学校教育の現場でスモウルビーを活用してくださる方。
  - 書籍を1冊、無料で送付いたします。
- 1ヶ月に2回程度、 [この手順](https://github.com/smalruby/smalruby3-gui/wiki/merge_scratch-gui_develop) に従って Scratch の最新版に追従していただける方。またはその自動化にチャレンジしていただける方。
- 拡張機能のブロックのRubyからブロックへの変換機能を開発していただける方。
  - 仕組みは用意してあるのですが、作業時間が取れないために対応できていません。JavaScriptを使ってRubyのプログラムを解析する処理を作っていただきます。
  - 修正例: [Makeymakeyのrubyからブロックへの変換完成 #304](https://github.com/smalruby/smalruby3-gui/pull/304/files)
- **NPO法人Rubyプログラミング少年団の事務作業をやっていただける方**。
  - 毎月2回程度、会計ソフトウェアを使った会計入力。
  - 毎年2回程度、理事会、総会に関する書類作成。

***

※1:一部の拡張機能を利用するためには、[Scratch Link](https://scratch.mit.edu/microbit)のインストールや利用する機器(micro:bit)のセットアップが必要です。
