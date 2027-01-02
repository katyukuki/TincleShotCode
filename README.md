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
| star-invader.bas | 8行 | シューティング「STAR INVADER」。矢印キーで動いてスペースで撃つ。24機撃墜でクリア、3回当たるとゲームオーバー。Babka（ORB BASIC）製 |
| math-quiz.bas | 8行 | 計算クイズ「MATH QUIZ」。計算問題に答える。10問正解でクリア、3問間違えるとゲームオーバー。Babka（ORB BASIC）製 |
| frog-cross.bas | 8行 | 道路渡り「FROG CROSS」。カエルを跳ねさせて6車線の車をよけながら渡る。5回渡り切ればクリア。Babka（ORB BASIC）製 |
| mine-sweep.bas | 8行 | マインスイープ「MINE SWEEP」。安全な71マスを全部開ければクリア、最初の一手は必ず安全。旗も立てられる。Babka（ORB BASIC）製 |
| reversi.bas | 8行 | リバーシ「REVERSI」。あなたは黒、CPUは白。白を挟んでひっくり返し、最後に多い方の勝ち。置けないときはパス。Babka（ORB BASIC）製 |
| echo-memory.bas | 8行 | 記憶ゲーム「ECHO MEMORY」。光る順番を覚えて、同じ順に矢印キーで繰り返す。Babka（ORB BASIC）製 |
| dice-poker.bas | 8行 | ダイスポーカー「DICE POKER」。5つのサイコロをホールドして2回まで振り直し、役を作る。6ラウンドで150点以上を目指す。Babka（ORB BASIC）製 |
| bowling.bas | 8行 | ボウリング「BOWLING」。ボールを転がしてピンを倒し、スコアを伸ばす。Babka（ORB BASIC）製 |
| lights-out.bas | 8行 | パズル「LIGHTS OUT」。マスを押すと十字形に明かりが反転する。全部消せばクリア。Babka（ORB BASIC）製 |
| treasure-dig.bas | 8行 | 宝掘り「TREASURE DIG」。15回掘って金3個を見つければクリア。数字は一番近い金までの距離で、赤い数字は金が近い合図。Babka（ORB BASIC）製 |
| connect-four.bas | 8行 | 四目並べ「CONNECT FOUR」。黄色があなた、赤がCPU。列を選んで駒を落とし、先に4つ並べた方の勝ち。CPUは勝ち手・ブロックを優先して打ってくる。Babka（ORB BASIC）製 |
| pinball.bas | 8行 | ピンボール「PINBALL」。左右フリッパーでボールを跳ね返す。バンパー50点・上ライト100点・4つ全部で+500点、3球で1500点クリア。Babka（ORB BASIC）製 |
| santa-drop.bas | 8行 | 配達ゲーム「SANTA DROP」。サンタを左右に動かしてプレゼントを落とし、光る家へ8個届ければクリア。ミス3回か時間切れでゲームオーバー、風向きあり。Babka（ORB BASIC）製 |
| ice-slide.bas | 8行 | 氷滑り「ICE SLIDE」。方向を選ぶと岩にぶつかるまで滑る。25手以内に魚8匹を集めればクリア（残り手数×20点ボーナス）。Babka（ORB BASIC）製 |
| xmas-picross.bas | 8行 | ピクロス「XMAS PICROSS」。数字のヒントでマスをぬってクリスマスツリーを完成させる。全38マス・ミス5回まで・180秒、正解+10点／ミス-5点。Babka（ORB BASIC）製 |
| darts-master.bas | 8行 | ダーツ「DARTS MASTER」。照準が勝手に動き回るので、タイミングよく投げる。真ん中100点・内側から50／25／10点、10本で250点以上ならクリア。投げるたびに照準が速くなる。Babka（ORB BASIC）製 |
| sea-battle.bas | 8行 | 海戦「SEA BATTLE」。6×6の敵海域を撃って、隠れた船3隻（3マス・2マス・2マス）を全部沈めればクリア。命中+100・撃沈+200・全滅+500。撃つたびにCPUも自分の海域を撃ち返してくる。Babka（ORB BASIC）製 |
| tank-duel.bas | 8行 | 砲撃戦「TANK DUEL」。山の向こうの敵戦車と撃ち合う。角度とパワーと風を読み、近いほど大ダメージ（最大40）。敵HP100を0にすればクリア、残りHPボーナス付き。Babka（ORB BASIC）製 |
| horse-race.bas | 8行 | 競馬「HORSE RACE」。馬を選んで10コイン賭け、レース中は応援連打（15回まで）で加速。10レースでコイン100→140を目指す。★が多い馬ほど速いが配当は低め。Babka（ORB BASIC）製 |
| ski-slalom.bas | 8行 | スキー「SKI SLALOM」。ゲートの間をくぐって15本クリアを目指す。真ん中を通ると+150点、木に当たる／ゲートを外すとミスで3回で終了、7本目から加速。Babka（ORB BASIC）製 |
| mochi-pound.bas | 8行 | 餅つき「MOCHI POUND」。相方の手が餅に入っている間につくとミス。黄色のぴったりゾーンでつくとコンボが伸びて高得点。20回つければクリア、ミス3回か期限切れで終了。Babka（ORB BASIC）製 |
| sugoroku-race.bas | 8行 | すごろく「SUGOROKU RACE」。安全なサイコロ（1〜3）か危険なサイコロ（1〜6）を選んで振り、CPUより先に30マスのゴールへ。金マス+3、ピンク-2。Babka（ORB BASIC）製 |
| kite-flight.bas | 8行 | 凧あげ「KITE FLIGHT」。糸を引いて凧を上げ、75秒以内に星を15個あつめる。鳥に当たるとミスで3回でゲームオーバー、風向きは5秒ごとに変わる。Babka（ORB BASIC）製 |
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

pong-rally.bas / tiny-golf.bas / maze-chase.bas / sokoban.bas / claw-catcher.bas / type-fall.bas / fruit-catch.bas / moon-lander.bas / star-invader.bas / math-quiz.bas / frog-cross.bas / mine-sweep.bas / reversi.bas / echo-memory.bas / dice-poker.bas / bowling.bas / lights-out.bas / treasure-dig.bas / connect-four.bas / pinball.bas / santa-drop.bas / ice-slide.bas / xmas-picross.bas / darts-master.bas / sea-battle.bas / tank-duel.bas / horse-race.bas / ski-slalom.bas / mochi-pound.bas / sugoroku-race.bas / kite-flight.bas は Babka（ORB BASIC）のプログラムです。TinCLE + Babka のホストに `AUTOEXEC.BAS` として置いて実行します。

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
| star-invader.bas | 8 lines | Shooter, "STAR INVADER". Move with the arrow keys and fire with Space. Shoot down 24 to clear it; 3 hits and it's game over. Written in Babka (ORB BASIC) |
| math-quiz.bas | 8 lines | Math quiz, "MATH QUIZ". Answer the arithmetic questions — 10 correct to clear it, 3 wrong and it's game over. Written in Babka (ORB BASIC) |
| frog-cross.bas | 8 lines | Road crossing, "FROG CROSS". Hop the frog across 6 lanes of cars. Cross 5 times to clear it. Written in Babka (ORB BASIC) |
| mine-sweep.bas | 8 lines | Minesweeper, "MINE SWEEP". Open all 71 safe cells to clear it; the first open is always safe, and you can plant flags. Written in Babka (ORB BASIC) |
| reversi.bas | 8 lines | Reversi, "REVERSI". You are black, the CPU is white. Sandwich white discs to flip them; whoever has more at the end wins. Pass when you have no move. Written in Babka (ORB BASIC) |
| echo-memory.bas | 8 lines | Memory game, "ECHO MEMORY". Watch the flashing pads, remember the order, and repeat it with the arrow keys. Written in Babka (ORB BASIC) |
| dice-poker.bas | 8 lines | Dice poker, "DICE POKER". Hold dice and reroll up to twice to make a hand. Aim for 150 or more over 6 rounds. Written in Babka (ORB BASIC) |
| bowling.bas | 8 lines | Bowling, "BOWLING". Roll the ball, knock down the pins, and build your score. Written in Babka (ORB BASIC) |
| lights-out.bas | 8 lines | Puzzle, "LIGHTS OUT". Pressing a cell toggles the lights in a plus shape. Turn them all off to clear it. Written in Babka (ORB BASIC) |
| treasure-dig.bas | 8 lines | Treasure digging, "TREASURE DIG". Dig 15 times to find 3 pieces of gold. The number shows the distance to the nearest gold, and a red number means gold is close. Written in Babka (ORB BASIC) |
| connect-four.bas | 8 lines | Connect Four, "CONNECT FOUR". You are yellow, the CPU is red. Pick a column and drop your disc — first to line up four wins. The CPU prefers winning moves and blocks. Written in Babka (ORB BASIC) |
| pinball.bas | 8 lines | Pinball, "PINBALL". Keep the ball alive with the left and right flippers. Bumpers 50, top lights 100, all four lit +500; score 1500 with 3 balls to clear it. Written in Babka (ORB BASIC) |
| santa-drop.bas | 8 lines | Delivery game, "SANTA DROP". Move Santa left and right and drop presents into the glowing houses — deliver 8 to clear it. Three misses or running out of time ends the game, and the wind blows. Written in Babka (ORB BASIC) |
| ice-slide.bas | 8 lines | Ice sliding, "ICE SLIDE". Pick a direction and slide until a rock stops you. Collect 8 fish within 25 moves to clear it (bonus: moves left x20). Written in Babka (ORB BASIC) |
| xmas-picross.bas | 8 lines | Picross, "XMAS PICROSS". Fill cells from the number hints to complete the Christmas tree. 38 cells, up to 5 misses, 180 seconds; +10 per correct fill, -5 per miss. Written in Babka (ORB BASIC) |
| darts-master.bas | 8 lines | Darts, "DARTS MASTER". The aim wanders on its own, so throw with good timing. Bullseye 100, then 50/25/10 from the inside; 250 or more with 10 darts clears it. The aim gets faster with every throw. Written in Babka (ORB BASIC) |
| sea-battle.bas | 8 lines | Naval battle, "SEA BATTLE". Fire into the enemy's 6x6 sea and sink all 3 hidden ships (3, 2 and 2 cells) to clear it. +100 per hit, +200 per sinking, +500 for wiping them out. The CPU fires back into your sea after every shot. Written in Babka (ORB BASIC) |
| tank-duel.bas | 8 lines | Artillery duel, "TANK DUEL". Trade shots with an enemy tank across a mountain. Read the angle, power and wind — closer hits deal more damage (max 40). Bring the enemy's 100 HP to zero to clear it, with a remaining-HP bonus. Written in Babka (ORB BASIC) |
| horse-race.bas | 8 lines | Horse racing, "HORSE RACE". Pick a horse, bet 10 coins, and cheer-mash (up to 15 times) to speed it up during the race. Grow 100 coins to 140 over 10 races. More stars means faster but lower payouts. Written in Babka (ORB BASIC) |
| ski-slalom.bas | 8 lines | Skiing, "SKI SLALOM". Thread the gates and clear 15 of them. Passing through the center scores +150; hitting a tree or missing a gate is a miss, 3 misses ends it, and it speeds up from the 7th gate. Written in Babka (ORB BASIC) |
| mochi-pound.bas | 8 lines | Mochi pounding, "MOCHI POUND". Pounding while your partner's hand is in the mochi is a miss. Hit the yellow perfect zone to build your combo for big points. Pound 20 times to clear it; 3 misses or letting it cool ends the game. Written in Babka (ORB BASIC) |
| sugoroku-race.bas | 8 lines | Board race, "SUGOROKU RACE". Choose the safe die (1-3) or the risky die (1-6) and race the CPU to the goal 30 cells away. Gold cells +3, pink cells -2. Written in Babka (ORB BASIC) |
| kite-flight.bas | 8 lines | Kite flying, "KITE FLIGHT". Pull the string to lift your kite and collect 15 stars within 75 seconds. Hitting a bird is a miss — 3 misses and it's game over — and the wind changes every 5 seconds. Written in Babka (ORB BASIC) |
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

pong-rally.bas, tiny-golf.bas, maze-chase.bas, sokoban.bas, claw-catcher.bas, type-fall.bas, fruit-catch.bas, moon-lander.bas, star-invader.bas, math-quiz.bas, frog-cross.bas, mine-sweep.bas, reversi.bas, echo-memory.bas, dice-poker.bas, bowling.bas, lights-out.bas, treasure-dig.bas, connect-four.bas, pinball.bas, santa-drop.bas, ice-slide.bas, xmas-picross.bas, darts-master.bas, sea-battle.bas, tank-duel.bas, horse-race.bas, ski-slalom.bas, mochi-pound.bas, sugoroku-race.bas and kite-flight.bas are Babka (ORB BASIC) programs. Place one as `AUTOEXEC.BAS` in a TinCLE + Babka host to run it.

## License

WTFPL (see LICENSE.txt).

TinCLE
* **Official Website:** https://michyo.net/tincle/
