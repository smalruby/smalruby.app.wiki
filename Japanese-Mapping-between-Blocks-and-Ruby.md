# スモウルビーのブロックとRubyの命令との対応

ここではスモウルビーのブロックに対応するRubyの命令やリテラルを説明します。
例えば、スモウルビーの `(10) 歩動かす` ブロックは、Rubyの `move(10)` という命令に対応します。

また、ブロックとRubyの相互変換は開発中であるため、いくつかまだ対応していないものがあります。ブロックからRubyの命令に変換できるものは「ブ→R」を○に、また、Rubyの命令からブロックに変換できるものは「R→ブ」を○にしています。

なお、スモウルビーで扱えるRubyの命令には制限があります。このページに挙げたスモウルビーのブロックに対応するものしか使うことができません。例えば、 `class` でクラスを定義することはできません。

## 動き

このカテゴリのブロックは Scratch 3.0 と同じものです。

ブロックとRubyの命令やリテラルとの対応は以下です。

| ID                        | ブロック                                     | Ruby                                 | ブ→R | R→ブ |
| ---                       | ---                                          | ---                                  | ---   | ---   |
| `MOTION_MOVESTEPS`        | (10) 歩動かす                                | `move(10)`                           | ○    | ○    |
| `MOTION_TURNLEFT`         | 時計回りに (15) 度回す                       | `turn_right(15)`                     | ○    | ○    |
| `MOTION_TURNRIGHT`        | 反時計回りに (15) 度回す                     | `turn_left(15)`                      | ○    | ○    |
| `MOTION_GOTO`             | (どこかの場所▼) へ行く                      | `go_to("_random_")`                  | ○    | ○    |
| `MOTION_GOTOXY`           | x座標を (0) 、y座標を (0) にする             | `go_to([0, 0])`                      | ○    | ○    |
| `MOTION_GLIDETO`          | (1) 秒で (どこかの場所▼) へ行く             | `glide("_random_", secs: 1)`         | ○    | ○    |
| `MOTION_GLIDESECSTOXY`    | (1) 秒でx座標を (0) に、y座標を (0) に変える | `glide([0, 0], secs: 1)`             | ○    | ○    |
| `MOTION_POINTINDIRECTION` | (90) 度に向ける                              | `self.direction = 90`                | ○    | ○    |
| `MOTION_POINTTOWARDS`     | (マウスのポインター▼) へ向ける              | `point_towards("_mouse_")`           | ○    | ○    |
| `MOTION_CHANGEXBY`        | x座標を (10) ずつ変える                      | `self.x += 10`                       | ○    | ○    |
| `MOTION_SETX`             | x座標を (0) にする                           | `self.x = 0`                         | ○    | ○    |
| `MOTION_CHANGEYBY`        | y座標を (10) ずつ変える                      | `self.y += 10`                       | ○    | ○    |
| `MOTION_SETY`             | y座標を (0) にする                           | `self.y = 0`                         | ○    | ○    |
| `MOTION_IFONEDGEBOUNCE`   | もし端に着いたら、跳ね返る                   | `bounce_if_on_edge`                  | ○    | ○    |
| `MOTION_SETROTATIONSTYLE` | 回転方法を [左右のみ▼] にする               | `self.rotation_style = "left-right"` | ○    | ○    |
| `MOTION_XPOSITION`        | x座標                                        | `x`                                  | ○    | ○    |
| `MOTION_YPOSITION`        | y座標                                        | `y`                                  | ○    | ○    |
| `MOTION_DIRECTION`        | 向き                                         | `direction`                          | ○    | ○    |

選択肢とRubyの命令やリテラルとの対応は以下です。なお、 `"%スプライト名%"` というのは、例えばスプライトの名前が `Abby` だとするとRubyのリテラルが `"Abby"` に対応することを表しています。

| ID                                  | ブロックの選択肢   | Ruby               | ブ→R | R→ブ |
| ---                                 | ---                | ---                | ---   | ---   |
| `MOTION_GOTO_RANDOM`                | どこかの場所       | `"_random_"`       | ○    | ○    |
| `MOTION_GOTO_POINTER`               | マウスのポインター | `"_mounse_"`       | ○    | ○    |
| (なし)                              | %スプライト名%     | `"%スプライト名%"` | ○    | ○    |
| `MOTION_SETROTATIONSTYLE_LEFTRIGHT` | 左右のみ           | `"left-right"`     | ○    | ○    |
| `OTION_SETROTATIONSTYLE_DONTROTATE` | 回転しない         | `"don't rotate"`   | ○    | ○    |
| `MOTION_SETROTATIONSTYLE_ALLAROUND` | 自由に回転         | `"all around"`     | ○    | ○    |

## 見た目

このカテゴリのブロックは Scratch 3.0 と同じものです。

ブロックとRubyの命令やリテラルとの対応は以下です。

| ID                            | ブロック                                | Ruby                                | ブ→R | R→ブ |
| ---                           | ---                                     | ---                                 | ---   | ---   |
| LOOKS_SAYFORSECS              | (こんにちは!) と (2) 秒言う             | `say("こんにちは!", 2)`             | ○    | ○    |
| LOOKS_SAY                     | (こんにちは!) と言う                    | `say("こんにちは!")`                | ○    | ○    |
| LOOKS_THINKFORSECS            | (うーん...) と (2) 秒考える             | `think("うーん...", 2)`             | ○    | ○    |
| LOOKS_THINK                   | (うーん...) と考える                    | `think("うーん...")`                | ○    | ○    |
| LOOKS_SWITCHCOSTUMETO         | コスチュームを (コスチューム1▼) にする | `switch_costume("コスチューム1")`   | ○    | ○    |
| LOOKS_NEXTCOSTUME             | 次のコスチュームにする                  | `next_costume`                      | ○    | ○    |
| LOOKS_SWITCHBACKDROPTO        | 背景を (背景1▼) にする                 | `switch_backdrop("背景1")`          | ○    | ○    |
| LOOKS_SWITCHBACKDROPTOANDWAIT | 背景を (背景1▼) にして待つ             | `switch_backdrop_and_wait("背景1")` | ○    | ○    |
| LOOKS_NEXTBACKDROP_BLOCK      | 次の背景にする                          | `next_backdrop`                     | ○    | ○    |
| LOOKS_CHANGESIZEBY            | 大きさを (10) ずつ変える                | `self.size += 10`                   | ○    | ○    |
| LOOKS_SETSIZETO               | 大きさを (100) %にする                  | `self.size = 100`                   | ○    | ○    |
| LOOKS_CHANGEEFFECTBY          | [色▼] の効果を (25) ずつ変える         | `change_effect_by("color", 25)`     | ○    | ○    |
| LOOKS_SETEFFECTTO             | [色▼] の効果を (0) にする              | `set_effect("color", 0)`            | ○    | ○    |
| LOOKS_CLEARGRAPHICEFFECTS     | 画像効果をなくす                        | `clear_graphic_effects`             | ○    | ○    |
| LOOKS_SHOW                    | 表示する                                | `show`                              | ○    | ○    |
| LOOKS_HIDE                    | 隠す                                    | `hide`                              | ○    | ○    |
| LOOKS_GOTOFRONTBACK           | [最前面▼] へ移動する                   | `go_to_layer("front")`              | ○    | ○    |
| LOOKS_GOFORWARDBACKWARDLAYERS | (1) 層 [手前に出す▼]                   | `go_layers(1, "forward")`           | ○    | ○    |
| LOOKS_COSTUMENUMBERNAME       | コスチュームの [番号▼]                 | `costume_number`                    | ○    | ○    |
| LOOKS_COSTUMENUMBERNAME       | コスチュームの [名前▼]                 | `costume_name`                      | ○    | ○    |
| LOOKS_BACKDROPNUMBERNAME      | 背景の [番号▼]                         | `backdrop_number`                   | ○    | ○    |
| LOOKS_BACKDROPNUMBERNAME      | 背景の [名前▼]                         | `backdrop_name`                     | ○    | ○    |
| LOOKS_SIZE                    | 大きさ                                  | `size`                              | ○    | ○    |

選択肢とRubyの命令やリテラルとの対応は以下です。なお、 `"%コスチューム名%"` というのは、例えばコスチュームの名前が `コスチューム1` だとするとRubyのリテラルが `"コスチューム1"` に対応することを表しています。

| ID                                     | ブロックの選択肢 | Ruby                  | ブ→R | R→ブ |
| ---                                    | ---              | ---                   | ---   | ---   |
| (なし)                                 | %コスチューム名% | `"%コスチューム名%"`  | ○    | ○    |
| (なし)                                 | %背景名%         | `"%背景名%"`          | ○    | ○    |
| LOOKS_NEXTBACKDROP                     | 次の背景         | `"next backdrop"`     | ○    | ○    |
| LOOKS_PREVIOUSBACKDROP                 | 前の背景         | `"previous backdrop"` | ○    | ○    |
| LOOKS_RANDOMBACKDROP                   | どれかの背景     | `"random backdrop"`   | ○    | ○    |
| LOOKS_EFFECT_COLOR                     | 色               | `"color"`             | ○    | ○    |
| LOOKS_EFFECT_FISHEYE                   | 魚眼レンズ       | `"fisheye"`           | ○    | ○    |
| LOOKS_EFFECT_WHIRL                     | 渦巻き           | `"whirl"`             | ○    | ○    |
| LOOKS_EFFECT_PIXELATE                  | ピクセル化       | `"pixelate"`          | ○    | ○    |
| LOOKS_EFFECT_MOSAIC                    | モザイク         | `"mosaic"`            | ○    | ○    |
| LOOKS_EFFECT_BRIGHTNESS                | 明るさ           | `"brightness"`        | ○    | ○    |
| LOOKS_EFFECT_GHOST                     | 幽霊             | `"ghost"`             | ○    | ○    |
| LOOKS_GOTOFRONTBACK_FRONT              | 最前面           | `"front"`             | ○    | ○    |
| LOOKS_GOTOFRONTBACK_BACK               | 最背面           | `"back"`              | ○    | ○    |
| LOOKS_GOFORWARDBACKWARDLAYERS_FORWARD  | 手前に出す       | `"forward"`           | ○    | ○    |
| LOOKS_GOFORWARDBACKWARDLAYERS_BACKWARD | 奥に下げる       | `"backward"`          | ○    | ○    |

## 音

このカテゴリのブロックは Scratch 3.0 と同じものです。

## イベント

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 制御

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 調べる

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 演算

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 変数

このカテゴリのブロックは Scratch 3.0 と同じものです。

## ブロック定義

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 拡張機能 / 音楽

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / ペン

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / ビデオモーションセンサー

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / 音声合成

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / 翻訳

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / Makey Makey

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / micro:bit

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / LEGO MINDSTORMS EV3

このカテゴリのブロックは Scratch 3.0 と同じものです。


## 拡張機能 / LEGO BOOST

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 拡張機能 / LEGO Education WeDo 2.0

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 拡張機能 / Go Direct Force & Acceleration

このカテゴリのブロックは Scratch 3.0 と同じものです。

## 拡張機能 / メッシュ

このカテゴリのブロックはスモウルビー独自のものです。この拡張機能を使ったプログラムは Scratch 3.0 では動作しません。

## 拡張機能 / スモウルボットS1

このカテゴリのブロックはスモウルビー独自のものです。この拡張機能を使ったプログラムは Scratch 3.0 では動作しません。

## 拡張機能 / micro:bit MORE v0.4.3

このカテゴリのブロックは [Microbit More](https://lab.yengawa.com/project/scratch-microbit-more/) を利用しています。この拡張機能を使ったプログラムは Scratch 3.0 では動作しません。

| ID | ブロック | Ruby |
| --- | --- | ---  |
| CONTROL_FOREVER | ずっと |
| CONTROL_REPEAT | %1 回繰り返す |
| CONTROL_IF | もし %1 なら |
| CONTROL_ELSE | でなければ |
| CONTROL_STOP | 　 |
| CONTROL_STOP_ALL | すべてを止める |
| CONTROL_STOP_THIS | このスクリプトを止める |
| CONTROL_STOP_OTHER | スプライトの他のスクリプトを止める |
| CONTROL_WAIT | %1 秒待つ |
| CONTROL_WAITUNTIL | %1 まで待つ |
| CONTROL_REPEATUNTIL | %1 まで繰り返す |
| CONTROL_WHILE | %1 の間繰り返す |
| CONTROL_FOREACH | %2 の要素を %1 に入れて繰り返す |
| CONTROL_STARTASCLONE | クローンされたとき |
| CONTROL_CREATECLONEOF | %1 のクローンを作る |
| CONTROL_CREATECLONEOF_MYSELF | 自分自身 |
| CONTROL_DELETETHISCLONE | このクローンを削除する |
| CONTROL_COUNTER | カウンター |
| CONTROL_INCRCOUNTER | カウンターに足す |
| CONTROL_CLEARCOUNTER | カウンターをクリアする |
| CONTROL_ALLATONCE | 一斉に |
| DATA_SETVARIABLETO | %1 を %2 にする |
| DATA_CHANGEVARIABLEBY | %1 を %2 ずつ変える |
| DATA_SHOWVARIABLE | 変数 %1 を表示する |
| DATA_HIDEVARIABLE | 変数 %1 を隠す |
| DATA_ADDTOLIST | %1 を %2 に追加する |
| DATA_DELETEOFLIST | %2 の %1 番目を削除する |
| DATA_DELETEALLOFLIST | %1のすべてを削除する |
| DATA_INSERTATLIST | %3 の %2 番目に %1 を挿入する |
| DATA_REPLACEITEMOFLIST | %2 の %1 番目を %3 で置き換える |
| DATA_ITEMOFLIST | %2 の %1 番目 |
| DATA_ITEMNUMOFLIST | %2中の%1の場所 |
| DATA_LENGTHOFLIST | %1 の長さ |
| DATA_LISTCONTAINSITEM | %1 に %2 が含まれる |
| DATA_SHOWLIST | リスト %1 を表示する |
| DATA_HIDELIST | リスト %1 を隠す |
| DATA_INDEX_ALL | すべて |
| DATA_INDEX_LAST | 最後 |
| DATA_INDEX_RANDOM | 乱数 |
| EVENT_WHENFLAGCLICKED | %1 が押されたとき |
| EVENT_WHENTHISSPRITECLICKED | このスプライトが押されたとき |
| EVENT_WHENSTAGECLICKED | ステージが押されたとき |
| EVENT_WHENTOUCHINGOBJECT | このスプライトが %1 に触れたとき |
| EVENT_WHENBROADCASTRECEIVED | %1 を受け取ったとき |
| EVENT_WHENBACKDROPSWITCHESTO | 背景が %1 になったとき |
| EVENT_WHENGREATERTHAN | %1 > %2 のとき |
| EVENT_WHENGREATERTHAN_TIMER | タイマー |
| EVENT_WHENGREATERTHAN_LOUDNESS | 音量 |
| EVENT_BROADCAST | %1 を送る |
| EVENT_BROADCASTANDWAIT | %1 を送って待つ |
| EVENT_WHENKEYPRESSED | %1 キーが押されたとき |
| EVENT_WHENKEYPRESSED_SPACE | スペース |
| EVENT_WHENKEYPRESSED_LEFT | 左向き矢印 |
| EVENT_WHENKEYPRESSED_RIGHT | 右向き矢印 |
| EVENT_WHENKEYPRESSED_DOWN | 下向き矢印 |
| EVENT_WHENKEYPRESSED_UP | 上向き矢印 |
| EVENT_WHENKEYPRESSED_ANY | どれかの |
| OPERATORS_ADD | %1 + %2 |
| OPERATORS_SUBTRACT | %1 - %2 |
| OPERATORS_MULTIPLY | %1 * %2 |
| OPERATORS_DIVIDE | %1 / %2 |
| OPERATORS_RANDOM | %1 から %2 までの乱数 |
| OPERATORS_GT | %1 > %2 |
| OPERATORS_LT | %1 < %2 |
| OPERATORS_EQUALS | %1 = %2 |
| OPERATORS_AND | %1 かつ %2 |
| OPERATORS_OR | %1 または %2 |
| OPERATORS_NOT | %1 ではない |
| OPERATORS_JOIN | %1 と %2 |
| OPERATORS_JOIN_APPLE | りんご |
| OPERATORS_JOIN_BANANA | バナナ |
| OPERATORS_LETTEROF | %2 の %1 番目の文字 |
| OPERATORS_LETTEROF_APPLE | り |
| OPERATORS_LENGTH | %1 の長さ |
| OPERATORS_CONTAINS | %1 に %2 が含まれる |
| OPERATORS_MOD | %1 を %2 で割った余り |
| OPERATORS_ROUND | %1 を四捨五入 |
| OPERATORS_MATHOP | %2 の %1 |
| OPERATORS_MATHOP_ABS | 絶対値 |
| OPERATORS_MATHOP_FLOOR | 切り下げ |
| OPERATORS_MATHOP_CEILING | 切り上げ |
| OPERATORS_MATHOP_SQRT | 平方根 |
| OPERATORS_MATHOP_SIN | sin |
| OPERATORS_MATHOP_COS | cos |
| OPERATORS_MATHOP_TAN | tan |
| OPERATORS_MATHOP_ASIN | asin |
| OPERATORS_MATHOP_ACOS | acos |
| OPERATORS_MATHOP_ATAN | atan |
| OPERATORS_MATHOP_LN | ln |
| OPERATORS_MATHOP_LOG | log |
| OPERATORS_MATHOP_EEXP | e ^ |
| OPERATORS_MATHOP_10EXP | 10 ^ |
| PROCEDURES_DEFINITION | 定義 %1 |
| SENSING_TOUCHINGOBJECT | %1 に触れた |
| SENSING_TOUCHINGOBJECT_POINTER | マウスのポインター |
| SENSING_TOUCHINGOBJECT_EDGE | 端 |
| SENSING_TOUCHINGCOLOR | %1 色に触れた |
| SENSING_COLORISTOUCHINGCOLOR | %1 色が %2 色に触れた |
| SENSING_DISTANCETO | %1 までの距離 |
| SENSING_DISTANCETO_POINTER | マウスのポインター |
| SENSING_ASKANDWAIT | %1 と聞いて待つ |
| SENSING_ASK_TEXT | あなたの名前は何ですか? |
| SENSING_ANSWER | 答え |
| SENSING_KEYPRESSED | %1 キーが押された |
| SENSING_MOUSEDOWN | マウスが押された |
| SENSING_MOUSEX | マウスのx座標 |
| SENSING_MOUSEY | マウスのy座標 |
| SENSING_SETDRAGMODE | ドラッグ %1 ようにする |
| SENSING_SETDRAGMODE_DRAGGABLE | できる |
| SENSING_SETDRAGMODE_NOTDRAGGABLE | できない |
| SENSING_LOUDNESS | 音量 |
| SENSING_LOUD | うるさい |
| SENSING_TIMER | タイマー |
| SENSING_RESETTIMER | タイマーをリセット |
| SENSING_OF | %2 の %1 |
| SENSING_OF_XPOSITION | x座標 |
| SENSING_OF_YPOSITION | y座標 |
| SENSING_OF_DIRECTION | 向き |
| SENSING_OF_COSTUMENUMBER | コスチューム # |
| SENSING_OF_COSTUMENAME | コスチューム名 |
| SENSING_OF_SIZE | 大きさ |
| SENSING_OF_VOLUME | 音量 |
| SENSING_OF_BACKDROPNUMBER | 背景 # |
| SENSING_OF_BACKDROPNAME | 背景の名前 |
| SENSING_OF_STAGE | ステージ |
| SENSING_CURRENT | 現在の %1 |
| SENSING_CURRENT_YEAR | 年 |
| SENSING_CURRENT_MONTH | 月 |
| SENSING_CURRENT_DATE | 日 |
| SENSING_CURRENT_DAYOFWEEK | 曜日 |
| SENSING_CURRENT_HOUR | 時 |
| SENSING_CURRENT_MINUTE | 分 |
| SENSING_CURRENT_SECOND | 秒 |
| SENSING_DAYSSINCE2000 | 2000年からの日数 |
| SENSING_USERNAME | ユーザー名 |
| SENSING_USERID | ユーザーID |
| SOUND_PLAY | %1 の音を鳴らす |
| SOUND_PLAYUNTILDONE | 終わるまで %1 の音を鳴らす |
| SOUND_STOPALLSOUNDS | すべての音を止める |
| SOUND_SETEFFECTO | %1 の効果を %2 にする |
| SOUND_CHANGEEFFECTBY | %1 の効果を %2 ずつ変える |
| SOUND_CLEAREFFECTS | 音の効果をなくす |
| SOUND_EFFECTS_PITCH | ピッチ |
| SOUND_EFFECTS_PAN | 左右にパン |
| SOUND_CHANGEVOLUMEBY | 音量を %1 ずつ変える |
| SOUND_SETVOLUMETO | 音量を %1 %にする |
| SOUND_VOLUME | 音量 |
| SOUND_RECORD | 録音... |
| DUPLICATE | 複製 |
| DELETE | 削除 |
| ADD_COMMENT | コメントを追加 |
| REMOVE_COMMENT | コメントを削除 |
| DELETE_BLOCK | ブロックを削除 |
| DELETE_X_BLOCKS | %1 個のブロックを削除 |
| DELETE_ALL_BLOCKS | %1 個のブロックをすべて削除しますか? |
| CLEAN_UP | きれいにする |
| HELP | ヘルプ |
| UNDO | 取り消し |
| REDO | やり直し |
| EDIT_PROCEDURE | 編集 |
| SHOW_PROCEDURE_DEFINITION | 定義へ行く |
| WORKSPACE_COMMENT_DEFAULT_TEXT | コメントを書く... |
| COLOUR_HUE_LABEL | 色 |
| COLOUR_SATURATION_LABEL | 鮮やかさ |
| COLOUR_BRIGHTNESS_LABEL | 明るさ |
| CHANGE_VALUE_TITLE | 値を変える: |
| RENAME_VARIABLE | 変数名を変更 |
| RENAME_VARIABLE_TITLE | 変数\ |
| RENAME_VARIABLE_MODAL_TITLE | 変数名を変更 |
| NEW_VARIABLE | 変数を作る |
| NEW_VARIABLE_TITLE | 新しい変数名: |
| VARIABLE_MODAL_TITLE | 新しい変数 |
| VARIABLE_ALREADY_EXISTS | 変数\ |
| VARIABLE_ALREADY_EXISTS_FOR_ANOTHER_TYPE | 変数\ |
| DELETE_VARIABLE_CONFIRMATION | 変数\ |
| CANNOT_DELETE_VARIABLE_PROCEDURE | 変数\ |
| DELETE_VARIABLE | 変数\ |
| NEW_PROCEDURE | ブロックを作る |
| PROCEDURE_ALREADY_EXISTS | 定義\ |
| PROCEDURE_DEFAULT_NAME | ブロック名 |
| PROCEDURE_USED | ブロック定義を削除するには、まずそのブロックを使っている箇所を消してください。  |
| NEW_LIST | リストを作る |
| NEW_LIST_TITLE | 新しいリスト名: |
| LIST_MODAL_TITLE | 新しいリスト |
| LIST_ALREADY_EXISTS | リスト\ |
| RENAME_LIST_TITLE | リスト\ |
| RENAME_LIST_MODAL_TITLE | リスト名を変更 |
| DEFAULT_LIST_ITEM | なにか |
| DELETE_LIST | リスト「%1」を削除する |
| RENAME_LIST | リスト名を変更 |
| NEW_BROADCAST_MESSAGE | 新しいメッセージ |
| NEW_BROADCAST_MESSAGE_TITLE | 新しいメッセージ名: |
| BROADCAST_MODAL_TITLE | 新しいメッセージ |
| DEFAULT_BROADCAST_MESSAGE_NAME | メッセージ1 |

## その他

ここにはリテラルを記述する想定

| ID | ブロック | Ruby |
| --- | --- | ---  |
| boost.color.any | どれかの色 |
| boost.color.black | 黒 |
| boost.color.blue | 青 |
| boost.color.green | 緑 |
| boost.color.red | 赤 |
| boost.color.white | 白 |
| boost.color.yellow | 黄色 |
| boost.getMotorPosition | モーター[MOTOR_REPORTER_ID]の位置  |
| boost.getTiltAngle | [TILT_DIRECTION]方向の傾き |
| boost.motorDirection.backward | あちら向き |
| boost.motorDirection.forward | こちら向き |
| boost.motorDirection.reverse | 逆向き |
| boost.motorOff | モーター[MOTOR_ID]をオフにする |
| boost.motorOn | モーター[MOTOR_ID]をオンにする |
| boost.motorOnFor | モーター[MOTOR_ID]を[DURATION]秒間オンにする |
| boost.motorOnForRotation | モーター[MOTOR_ID]を[ROTATION]回転させる |
| boost.seeingColor | [COLOR] を見ている？ |
| boost.setLightHue | ライトの色を[HUE]にする |
| boost.setMotorDirection | モーター[MOTOR_ID]の向きを[MOTOR_DIRECTION]にする |
| boost.setMotorPower | モーター[MOTOR_ID]の速さを[POWER]%にする  |
| boost.tiltDirection.any | どれかの向き |
| boost.tiltDirection.down | 下 |
| boost.tiltDirection.left | 左 |
| boost.tiltDirection.right | 右 |
| boost.tiltDirection.up | 上 |
| boost.whenColor | [COLOR] を見たとき |
| boost.whenTilted | [TILT_DIRECTION_ANY]に傾いたとき |
| ev3.beepNote | [NOTE]の音符を[TIME]秒鳴らす |
| ev3.buttonPressed | ボタン[PORT]が押された |
| ev3.getBrightness | 明るさ |
| ev3.getDistance | 距離 |
| ev3.getMotorPosition | モーター[PORT]の位置 |
| ev3.motorSetPower | モーター[PORT]のパワーを[POWER]%にする |
| ev3.motorTurnClockwise | モーター[PORT]をこちら向きに[TIME]秒間回す |
| ev3.motorTurnCounterClockwise | モーター[PORT]をあちら向きに[TIME]秒間回す |
| ev3.whenBrightnessLessThan | 明るさ < [DISTANCE]のとき |
| ev3.whenButtonPressed | ボタン[PORT]が押されたとき |
| ev3.whenDistanceLessThan | 距離 < [DISTANCE]のとき |
| gdxfor.getAcceleration | [DIRECTION]方向への加速度 |
| gdxfor.getForce | force |
| gdxfor.getSpin | [DIRECTION]回転のはやさ |
| gdxfor.getTilt | [TILT]方向の傾き |
| gdxfor.isFreeFalling | 落下中 |
| gdxfor.isTilted | [TILT]に傾いた |
| gdxfor.pulled | 引かれた |
| gdxfor.pushed | 押された |
| gdxfor.shaken | 振られた |
| gdxfor.startedFalling | 落下を始めた |
| gdxfor.tiltDirectionMenu.any | どれかの向き |
| gdxfor.tiltDirectionMenu.back | 後ろ |
| gdxfor.tiltDirectionMenu.front | 前 |
| gdxfor.tiltDirectionMenu.left | 左 |
| gdxfor.tiltDirectionMenu.right | 右 |
| gdxfor.turnedFaceDown | 表面が下 |
| gdxfor.turnedFaceUp | 表面が上 |
| gdxfor.whenForcePushedOrPulled | force sensorが[PUSH_PULL]とき |
| gdxfor.whenGesture | [GESTURE]とき |
| gdxfor.whenTilted | [TILT]に傾いたとき |
| makeymakey.downArrow | 下向き矢印 |
| makeymakey.downArrowShort | 下 |
| makeymakey.leftArrow | 左向き矢印 |
| makeymakey.leftArrowShort | 左 |
| makeymakey.rightArrow | 右向き矢印 |
| makeymakey.rightArrowShort | 右 |
| makeymakey.spaceKey | スペース |
| makeymakey.upArrow | 上向き矢印 |
| makeymakey.upArrowShort | 上 |
| makeymakey.whenKeyPressed | [KEY]キーが押されたとき |
| makeymakey.whenKeysPressedInOrder | [SEQUENCE]が順番に押されたとき |
| microbit.buttonsMenu.any | どれかの |
| microbit.clearDisplay | 画面を消す |
| microbit.defaultTextToDisplay | Hello! |
| microbit.displaySymbol | [MATRIX]を表示する |
| microbit.displayText | [TEXT]を表示する |
| microbit.gesturesMenu.jumped | ジャンプした |
| microbit.gesturesMenu.moved | 動いた |
| microbit.gesturesMenu.shaken | 振られた |
| microbit.isButtonPressed | ボタン[BTN]が押された |
| microbit.isTilted | [DIRECTION]に傾いた |
| microbit.pinStateMenu.off | 切 |
| microbit.pinStateMenu.on | 入 |
| microbit.tiltAngle | [DIRECTION]方向の傾き |
| microbit.tiltDirectionMenu.any | どれかの向き |
| microbit.tiltDirectionMenu.back | 後ろ |
| microbit.tiltDirectionMenu.front | 前 |
| microbit.tiltDirectionMenu.left | 左 |
| microbit.tiltDirectionMenu.right | 右 |
| microbit.whenButtonPressed | ボタン[BTN]が押されたとき |
| microbit.whenGesture | [GESTURE]とき |
| microbit.whenPinConnected | ピン[PIN]がつながったとき |
| microbit.whenTilted | [DIRECTION]に傾いたとき |
| music.categoryName | 音楽 |
| music.changeTempo | テンポを[TEMPO]ずつ変える |
| music.drumBass | (2) バスドラム |
| music.drumBongo | (13) ボンゴ |
| music.drumCabasa | (15) カバサ |
| music.drumClaves | (9) クラーベ |
| music.drumClosedHiHat | (6) クローズハイハット |
| music.drumConga | (14) コンガ |
| music.drumCowbell | (11) カウベル |
| music.drumCrashCymbal | (4) クラッシュシンバル |
| music.drumCuica | (18) クイーカ |
| music.drumGuiro | (16) ギロ |
| music.drumHandClap | (8) 手拍子 |
| music.drumOpenHiHat | (5) オープンハイハット |
| music.drumSideStick | (3) サイドスティック |
| music.drumSnare | (1) スネアドラム |
| music.drumTambourine | (7) タンバリン |
| music.drumTriangle | (12) トライアングル |
| music.drumVibraslap | (17) ビブラスラップ |
| music.drumWoodBlock | (10) ウッドブロック |
| music.getTempo | テンポ |
| music.instrumentBass | (6) ベース |
| music.instrumentBassoon | (14) バスーン |
| music.instrumentCello | (8) チェロ |
| music.instrumentChoir | (15) 合唱団 |
| music.instrumentClarinet | (10) クラリネット |
| music.instrumentElectricGuitar | (5) エレキギター |
| music.instrumentElectricPiano | (2) 電子ピアノ |
| music.instrumentFlute | (12) フルート |
| music.instrumentGuitar | (4) ギター |
| music.instrumentMarimba | (19) マリンバ |
| music.instrumentMusicBox | (17) ミュージックボックス |
| music.instrumentOrgan | (3) オルガン |
| music.instrumentPiano | (1) ピアノ |
| music.instrumentPizzicato | (7) ピチカート |
| music.instrumentSaxophone | (11) サクソフォン |
| music.instrumentSteelDrum | (18) スチールドラム |
| music.instrumentSynthLead | (20) シンセリード |
| music.instrumentSynthPad | (21) シンセパッド |
| music.instrumentTrombone | (9) トロンボーン |
| music.instrumentVibraphone | (16) ビブラフォン |
| music.instrumentWoodenFlute | (13) 木管フルート |
| music.midiPlayDrumForBeats | [DRUM]のドラムを[BEATS]拍鳴らす |
| music.midiSetInstrument | 楽器を[INSTRUMENT]にする |
| music.playDrumForBeats | [DRUM]のドラムを[BEATS]拍鳴らす |
| music.playNoteForBeats | [NOTE]の音符を[BEATS]拍鳴らす |
| music.restForBeats | [BEATS]拍休む |
| music.setInstrument | 楽器を[INSTRUMENT]にする |
| music.setTempo | テンポを[TEMPO]にする |
| pen.categoryName | ペン |
| pen.changeColorParam | ペンの[COLOR_PARAM]を[VALUE]ずつ変える |
| pen.changeHue | ペンの色を[HUE]ずつ変える |
| pen.changeShade | ペンの濃さを[SHADE]ずつ変える |
| pen.changeSize | ペンの太さを[SIZE]ずつ変える |
| pen.clear | 全部消す |
| pen.colorMenu.brightness | 明るさ |
| pen.colorMenu.color | 色 |
| pen.colorMenu.saturation | 鮮やかさ |
| pen.colorMenu.transparency | 透明度 |
| pen.penDown | ペンを下ろす |
| pen.penUp | ペンを上げる |
| pen.setColor | ペンの色を[COLOR]にする |
| pen.setColorParam | ペンの[COLOR_PARAM]を[VALUE]にする |
| pen.setHue | ペンの色を[HUE]にする |
| pen.setShade | ペンの濃さを[SHADE]にする |
| pen.setSize | ペンの太さを[SIZE]にする |
| pen.stamp | スタンプ |
| speech.defaultWhenIHearValue | 行こう |
| speech.extensionName | 音声認識 |
| speech.listenAndWait | 聞いて |
| speech.speechReporter | 音声 |
| speech.whenIHear | [PHRASE]を聞いたとき |
| text2speech.alto | アルト |
| text2speech.categoryName | 音声合成 |
| text2speech.defaultTextToSpeak | こんにちは |
| text2speech.giant | 巨人 |
| text2speech.kitten | 子猫 |
| text2speech.setLanguageBlock | 言語を[LANGUAGE]にする |
| text2speech.setVoiceBlock | 声を[VOICE]にする |
| text2speech.speakAndWaitBlock | [WORDS]としゃべる |
| text2speech.squeak | ねずみ |
| text2speech.tenor | テノール |
| translate.categoryName | 翻訳 |
| translate.defaultTextToTranslate | こんにちは |
| translate.translateBlock | [WORDS]を[LANGUAGE]に翻訳する |
| translate.viewerLanguage | 言語 |
| videoSensing.categoryName | ビデオモーションセンサー |
| videoSensing.direction | 向き |
| videoSensing.motion | モーション |
| videoSensing.off | 切 |
| videoSensing.on | 入 |
| videoSensing.onFlipped | 左右反転 |
| videoSensing.setVideoTransparency | ビデオの透明度を[TRANSPARENCY]にする |
| videoSensing.sprite | スプライト |
| videoSensing.stage | ステージ |
| videoSensing.videoOn | [SUBJECT]のビデオの[ATTRIBUTE] |
| videoSensing.videoToggle | ビデオを[VIDEO_STATE]にする |
| videoSensing.whenMotionGreaterThan | ビデオモーション > [REFERENCE]のとき |
| wedo2.getDistance | 距離 |
| wedo2.getTiltAngle | [TILT_DIRECTION]方向の傾き |
| wedo2.isTilted | [TILT_DIRECTION_ANY]に傾いた |
| wedo2.motorDirection.backward | あちら向き |
| wedo2.motorDirection.forward | こちら向き |
| wedo2.motorDirection.reverse | 逆向き |
| wedo2.motorId.a | モーターA |
| wedo2.motorId.all | すべてのモーター |
| wedo2.motorId.b | モーターB |
| wedo2.motorId.default | モーター |
| wedo2.motorOff | [MOTOR_ID]をオフにする |
| wedo2.motorOn | [MOTOR_ID]をオンにする |
| wedo2.motorOnFor | [MOTOR_ID]を[DURATION]秒間オンにする |
| wedo2.playNoteFor | [NOTE]の音符を[DURATION]秒間鳴らす |
| wedo2.setLightHue | ライトの色を[HUE]にする |
| wedo2.setMotorDirection | [MOTOR_ID]の方向を[MOTOR_DIRECTION]にする |
| wedo2.startMotorPower | [MOTOR_ID]のパワーを[POWER]にする |
| wedo2.tiltDirection.any | どれかの向き |
| wedo2.tiltDirection.down | 下 |
| wedo2.tiltDirection.left | 左 |
| wedo2.tiltDirection.right | 右 |
| wedo2.tiltDirection.up | 上 |
| wedo2.whenDistance | 距離[OP][REFERENCE]のとき |
| wedo2.whenTilted | [TILT_DIRECTION_ANY]に傾いたと |
