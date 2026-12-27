# TincleShotCode

TinCLE のショートコーディング作品集です。

ショートコーディングは、いわゆる「コードゴルフ」（バイト数の短さを競う遊び）です。「指定された行数で、動く完成品を書く」ことです。行数を決めて、その中にゲームを全部収める——その制約の中でどこまでやれるかを試しています。

## 作品

| ファイル | 行数 | 内容 |
|---|---|---|
| puzzle.c | 8行 | 落ちものパズル。12×20 の盤面、7種のピース、回転・ライン消去・ソフトドロップ対応 |
| rpg.c | 8行 | RPG。15×10 マップの探索、ランダムエンカウント戦闘、レベルアップ、ポーション、ボスを倒すとクリア |
| mysterypuzzle.c | 8行 | 謎解きアドベンチャー。一人称視点でクリックして移動・調査する。全5シーン。日記で見つけた3桁のコードで塔の扉を開け、星のクリスタルを目指す |
| danmaku.js | 7行 | 弾幕STG「SPIRAL CAVERN」。螺旋弾幕のボス、WebAudio の効果音とBGM、HP半分で弾幕が濃くなる |
| fps8.c | 8行 | レイキャストFPS。8×8の迷路を進み、追ってくる敵を撃つ。ESCAPEモードは5体撃破か出口到達でクリア、ENDLESSモードはスコアアタック |
| needle8.c | 8行 | タイミングゲーム「NEEDLE STOP」。左右に往復する針をSPACEで止める。金の帯で+100、銀の帯で+50。10ヒットでクリア、3ミスでゲームオーバー。ヒットするたびに針が速くなる |
| pary.c | 8行 | パリィタイミングゲーム「ISSEN PARRY」。右から飛んでくる敵の攻撃を、目の前でSPACE／クリックで弾き返す。10回弾くとクリア、1回でも通すとゲームオーバー。弾くたびに敵が速くなる |
| pong-rally.bas | 8行 | Pong「PONG RALLY」。左パドル（あなた）とCPUパドルの対戦、5点先取。パドルの当たる位置で返球の角度が変わる。Babka（ORB BASIC）製 |
| tiny-golf.bas | 8行 | ゴルフ「TINY GOLF」。角度とパワーを止めて打つ5ホールのゴルフ。スコアは打数の合計（少ないほど良い）。1ホール6打を超えるとゲームオーバー。Babka（ORB BASIC）製 |
| maze-chase.bas | 8行 | 迷路アクション「MAZE CHASE」。コイン8枚を全部集めるとクリア。追ってくるゴーストに当たるとライフ減（3つまで）、制限時間60秒。Babka（ORB BASIC）製 |
| sokoban.bas | 8行 | 倉庫番「SOKOBAN」。4つの荷物を全てゴールへ押して乗せればクリア。200手の制限あり。Babka（ORB BASIC）製 |
| claw-catcher.bas | 8行 | クレーンゲーム「CLAW CATCHER」。クレーンを動かして爪を下ろし、景品を5個取ればクリア。空振り3回でゲームオーバー。Babka（ORB BASIC）製 |
| type-fall.bas | 8行 | タイピングゲーム「TYPE FALL」。落ちてくる文字が底に着く前に、同じ文字のキーを打つ。1文字+10点、15ヒットでクリア、3ミスでゲームオーバー。ヒットするたびに落下が速くなる。Babka（ORB BASIC）製 |
| pyramid8.c | 8行 | ピラミッドアクション「NAZO NO PYRAMID」。ラクダを左右に動かし、両側から登ってくる敵をキャッチ（+10）。500点でピラミッド内部に入れるようになり、お宝を持って左端の相棒に届けると+500。敵を頂点まで逃がすとミス、3ミスでゲームオーバー。敵の登る速度はスコアで上がる |
| road8.c | 8行 | ドライブゲーム「ROAD RUSH」。3車線を左右に移動して赤い車をよける。2000m走り切ればクリア、3回ぶつかるとゲームオーバー。進むほどスピードが上がる |
| shoot8.c | 8行 | シューティング「STAR DIVE」。矢印キーで自機を動かし（弾は自動発射）、降ってくる隕石船を撃ち落とす。1機+10点、30機撃墜でクリア、3回当たるとゲームオーバー。撃墜するほど敵の出現が速くなる |
| pkshoot8.c | 8行 | PK戦「PK SHOOTOUT」。左・真ん中・右から狙いを選んでシュート。キーパーは左右に動き続けるので、いない所を狙う。5本中3ゴールでクリア |
| fruit-catch.bas | 8行 | 落下キャッチ「FRUIT CATCH」。カゴを左右に動かして落ちてくる果物をキャッチ。1個+10点、10個でクリア、3回落とすとゲームオーバー。キャッチするほど落下が速くなる。Babka（ORB BASIC）製 |
| sea-battle.bas | 8行 | 海戦「SEA BATTLE」。6×6の敵海域を撃って、隠れた船3隻（3マス・2マス・2マス）を全部沈めればクリア。命中+100・撃沈+200・全滅+500。撃つたびにCPUも自分の海域を撃ち返してくる。Babka（ORB BASIC）製 |
| moon-lander.bas | 8行 | 着陸ゲーム「MOON LANDER」。噴射で減速しながら黄色いパッドにゆっくり着陸する。5回着陸でクリア（パッドはだんだん狭くなる）、3回墜落でゲームオーバー。Babka（ORB BASIC）製 |

行数は物理行（ファイルの行数そのもの）で数えています。

## 操作

- **puzzle.c**: ←→ 移動 / ↑ 回転 / ↓ ソフトドロップ
- **rpg.c**: 矢印キー 移動 / 戦闘中は SPACE 攻撃、↓ ポーション / クリア・ゲームオーバー後は SPACE でリスタート
- **mysterypuzzle.c**: マウス クリックで移動・調査（日記を読む／キーパッドのダイヤルを回す／扉を開ける）/ 下端クリックで戻る
- **danmaku.js**: マウス・タッチ・矢印キー 移動（ショットは自動）/ SPACE・クリック 開始 / R・SPACE・クリック リスタート
- **fps8.c**: ←→（A/D） 旋回 / ↑↓（W/S） 前進・後退 / SPACE・画面中央クリック 射撃 / タイトルで SPACE・左クリック ESCAPEモード、R・右クリック ENDLESSモード / マウスだけでも移動可
- **needle8.c**: SPACE 針を止める / タイトル・クリア・ゲームオーバー後は SPACE で開始・リスタート
- **pary.c**: SPACE・左クリック パリィ / タイトル・結果画面では SPACE・クリックで開始・タイトルへ戻る
- **pong-rally.bas**: ↑↓ パドル移動 / SPACE 開始・リスタート
- **tiny-golf.bas**: SPACE 角度決定→パワー決定→ショット / タイトル・結果画面では SPACE で開始・リスタート
- **maze-chase.bas**: カーソルキー 移動 / SPACE 開始・リスタート
- **sokoban.bas**: カーソルキー 移動 / SPACE 開始・リスタート
- **claw-catcher.bas**: ←→ クレーン移動 / SPACE 爪を下ろす・開始・リスタート
- **type-fall.bas**: 文字キー 落ちてくる文字を打つ / SPACE 開始・リスタート
- **pyramid8.c**: ←→ ラクダ移動 / SPACE 開始・リスタート
- **road8.c**: ←→ 車線変更 / SPACE 開始・リスタート
- **shoot8.c**: 矢印キー 自機移動（弾は自動発射）/ SPACE 開始・リスタート
- **pkshoot8.c**: ←→ 狙い / SPACE シュート・開始・リスタート
- **fruit-catch.bas**: ←→ カゴ移動 / SPACE 開始・リスタート
- **moon-lander.bas**: ←→ 横移動 / SPACE 噴射・開始・リスタート

## ビルドと実行

C の10本（puzzle.c / rpg.c / mysterypuzzle.c / fps8.c / needle8.c / pary.c / pyramid8.c / road8.c / shoot8.c / pkshoot8.c）は、TinCLE 配布パッケージの構成（ソースの隣に `libs/` がある状態）でビルドします。Windows / Web の両対応です。

- Windows: `tinclec puzzle.exe puzzle.c`（rpg.c / mysterypuzzle.c / fps8.c / needle8.c / pary.c / pyramid8.c / road8.c / shoot8.c / pkshoot8.c も同様）
- Web: emcass（TinCLE 公式の Web ビルド用ツール）でビルド

danmaku.js は、TinCLE の Web ページにある `tinclecanvas`（400×480）で動く前提のスクリプトです。単体で試す場合は、`<canvas id="tinclecanvas" width="400" height="480">` のあるページで読み込んでください。

pong-rally.bas / tiny-golf.bas / maze-chase.bas / sokoban.bas / claw-catcher.bas / type-fall.bas / fruit-catch.bas / moon-lander.bas / sea-battle.bas は Babka（ORB BASIC）のプログラムです。TinCLE + Babka のホストに `AUTOEXEC.BAS` として置いて実行します。

## ライセンス

WTFPL（LICENSE.txt を参照してください）。

TinCLE
* **Official Website:** https://michyo.net/tincle/


---

# TincleShotCode (English)

A collection of TinCLE short-coding works.

Short-coding is "code golf" (the game of writing the shortest code in bytes). It means writing a finished, working product in a specified number of lines. Set the line count, fit the whole game inside it — and see how far you can get within that constraint.

## Works

| File | Lines | About |
|---|---|---|
| puzzle.c | 8 lines | Falling-block puzzle. 12×20 board, 7 piece types, rotation, line clears, soft drop |
| rpg.c | 8 lines | An RPG. Explore a 15×10 map, random-encounter battles, leveling up, potions, defeat the boss to clear the game |
| mysterypuzzle.c | 8 lines | A first-person puzzle adventure. Click to move and examine across five scenes. Find a 3-digit code in a diary, open the tower door, and reach the star crystal |
| danmaku.js | 7 lines | Bullet-hell shooter "SPIRAL CAVERN". A spiral-barrage boss, WebAudio sound effects and BGM, patterns get denser below half HP |
| fps8.c | 8 lines | A raycasting FPS. Fight through an 8×8 maze against an enemy that hunts you down. ESCAPE mode: defeat 5 enemies or reach the exit to clear; ENDLESS mode: score attack |
| needle8.c | 8 lines | Timing game "NEEDLE STOP". A needle sweeps back and forth across a bar — press SPACE to stop it in the zones. Gold +100, silver +50. 10 hits to clear, 3 misses and it's game over. The needle speeds up with every hit |
| pary.c | 8 lines | Parry timing game "ISSEN PARRY". An enemy attack flies in from the right — parry it with SPACE or a click just before it reaches you. 10 parries to clear; let even one through and it's game over. The enemy speeds up with every parry |
| pong-rally.bas | 8 lines | Pong, "PONG RALLY". Your paddle (left) vs the CPU paddle, first to 5 points. Where the ball strikes the paddle changes the return angle. Written in Babka (ORB BASIC) |
| tiny-golf.bas | 8 lines | Golf, "TINY GOLF". Five holes — stop the swinging angle, then the power, and shoot. Your score is your total strokes (lower is better); more than 6 strokes on a hole ends the game. Written in Babka (ORB BASIC) |
| maze-chase.bas | 8 lines | Maze action, "MAZE CHASE". Collect all 8 coins in the maze to clear it. A ghost chases you — getting caught costs a life (3 lives), and the time limit is 60 seconds. Written in Babka (ORB BASIC) |
| sokoban.bas | 8 lines | Sokoban, "SOKOBAN". Push all 4 boxes onto the goals to clear it, within a 200-move limit. Written in Babka (ORB BASIC) |
| claw-catcher.bas | 8 lines | Crane game, "CLAW CATCHER". Move the crane and drop the claw to grab prizes — 5 prizes to clear, 3 misses and it's game over. Written in Babka (ORB BASIC) |
| type-fall.bas | 8 lines | Typing game, "TYPE FALL". Type the falling letter's key before it hits the bottom. +10 per letter, 15 hits to clear, 3 misses and it's game over. The fall speeds up with every hit. Written in Babka (ORB BASIC) |
| pyramid8.c | 8 lines | Pyramid action, "NAZO NO PYRAMID". Move the camel left and right to catch the enemies climbing up from both sides (+10). At 500 points the pyramid opens — fetch the treasure inside and carry it to your buddy on the left for +500. Let an enemy reach the top and it's a miss; 3 misses and it's game over. The enemies climb faster as your score rises |
| road8.c | 8 lines | Driving game, "ROAD RUSH". Switch between 3 lanes to dodge the red cars. Drive 2000m to clear it; 3 crashes and it's game over. The longer you drive, the faster it gets |
| shoot8.c | 8 lines | Shooter, "STAR DIVE". Move your ship with the arrow keys (firing is automatic) and shoot down the falling meteor ships. +10 per ship, 30 kills to clear, 3 hits and it's game over. Enemies arrive faster as your kill count rises |
| pkshoot8.c | 8 lines | Penalty shootout, "PK SHOOTOUT". Pick left, center or right and shoot. The keeper keeps moving side to side, so aim where he isn't. Score 3 of 5 to clear it |
| fruit-catch.bas | 8 lines | Falling-fruit catcher, "FRUIT CATCH". Move the basket left and right to catch the falling fruit. +10 per fruit, 10 catches to clear, 3 drops and it's game over. The fruit falls faster with every catch. Written in Babka (ORB BASIC) |
| sea-battle.bas | 8 lines | Naval battle, "SEA BATTLE". Fire into the enemy's 6x6 sea and sink all 3 hidden ships (3, 2 and 2 cells) to clear it. +100 per hit, +200 per sinking, +500 for wiping them out. The CPU fires back into your sea after every shot. Written in Babka (ORB BASIC) |
| moon-lander.bas | 8 lines | Lunar landing, "MOON LANDER". Fire the thruster to slow your descent and land gently on the yellow pad. 5 landings to clear (the pad gets narrower each time), 3 crashes and it's game over. Written in Babka (ORB BASIC) |

Line counts are physical lines — the number of lines in the file itself.

## Controls

- **puzzle.c**: ←→ move / ↑ rotate / ↓ soft drop
- **rpg.c**: Arrow keys to move / in battle, SPACE attacks and ↓ uses a potion / after clearing or a game over, SPACE restarts
- **mysterypuzzle.c**: Mouse — click to move and examine (read the diary, turn the keypad dials, open the door) / click the bottom edge to step back
- **danmaku.js**: Mouse, touch, or arrow keys to move (firing is automatic) / SPACE or click to start / R, SPACE, or click to restart
- **fps8.c**: ←→ or A/D to turn / ↑↓ or W/S to move forward and back / SPACE or click the center of the screen to shoot / on the title screen, SPACE or left click for ESCAPE mode, R or right click for ENDLESS mode / mouse-only movement also works
- **needle8.c**: SPACE to stop the needle / on the title, clear and game-over screens, SPACE starts or restarts
- **pary.c**: SPACE or left click to parry / on the title and result screens, SPACE or click to start or return to the title
- **pong-rally.bas**: ↑↓ to move the paddle / SPACE to start or restart
- **tiny-golf.bas**: SPACE to lock the angle, then the power, then shoot / on the title and result screens, SPACE starts or restarts
- **maze-chase.bas**: Arrow keys to move / SPACE to start or restart
- **sokoban.bas**: Arrow keys to move / SPACE to start or restart
- **claw-catcher.bas**: ←→ to move the crane / SPACE to drop the claw, start or restart
- **type-fall.bas**: Letter keys to type the falling letter / SPACE to start or restart
- **pyramid8.c**: ←→ to move the camel / SPACE to start or restart
- **road8.c**: ←→ to change lanes / SPACE to start or restart
- **shoot8.c**: Arrow keys to move (firing is automatic) / SPACE to start or restart
- **pkshoot8.c**: ←→ to aim / SPACE to shoot, start or restart
- **fruit-catch.bas**: ←→ to move the basket / SPACE to start or restart
- **moon-lander.bas**: ←→ to move sideways / SPACE for thrust, start or restart

## Building and running

The ten C files (puzzle.c / rpg.c / mysterypuzzle.c / fps8.c / needle8.c / pary.c / pyramid8.c / road8.c / shoot8.c / pkshoot8.c) build in the TinCLE distribution layout, with `libs/` next to the source. They support both Windows and Web.

- Windows: `tinclec puzzle.exe puzzle.c` (same for rpg.c / mysterypuzzle.c / fps8.c / needle8.c / pary.c / pyramid8.c / road8.c / shoot8.c / pkshoot8.c)
- Web: build with emcass (TinCLE's official Web build tool)

danmaku.js is a script meant to run on the `tinclecanvas` element (400×480) of a TinCLE Web page. To try it on its own, load it in a page that has `<canvas id="tinclecanvas" width="400" height="480">`.

pong-rally.bas, tiny-golf.bas, maze-chase.bas, sokoban.bas, claw-catcher.bas, type-fall.bas, fruit-catch.bas, moon-lander.bas and sea-battle.bas are Babka (ORB BASIC) programs. Place one as `AUTOEXEC.BAS` in a TinCLE + Babka host to run it.

## License

WTFPL (see LICENSE.txt).

TinCLE
* **Official Website:** https://michyo.net/tincle/
