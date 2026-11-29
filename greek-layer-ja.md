# ギリシャ語レイヤーの仕様

Space Cadet Keyboard の Front キーのように、英字キーでギリシャ文字を入力するレイヤーです。

- 対象: `config/adv360.keymap` (ブランチ `feature/hrm-2026-03-04`)、macOS の Hammerspoon
- 状態: 仕様のみ。実装と実機での確認はまだです

## 1. 決めたこと

| | 項目 | 決定 |
|---|---|---|
| A | 方式 | ZMK は「修飾キーの組み合わせ + 英字」を送る。ギリシャ文字への変換は Mac 側で行う |
| B | Mac 側 | Hammerspoon (`hs.eventtap`) |
| C | トリガー | `x` / `b` のホールド (`;` / `z` は記号層の候補に残す) |
| D | 固定と解除 | utility + `x` / `b` で固定、Esc の位置で解除 |
| E | 文字の対応 | Space Cadet 準拠 |
| F | アクセント | なし (デッドキーは作らない) |
| G | 英字以外のキー | そのまま通す (ホールドの修飾キーは外す) |
| H | Kanata | ZMK で動作が固まってから対応する |

## 2. 修飾キーの組み合わせ

| 層 | Command | Control | Shift | Option |
|---|---|---|---|---|
| ギリシャ語 小文字 | 左右両方 | 左右両方 | 右だけ | 左だけ |
| ギリシャ語 大文字 | 左右両方 | 左右両方 | 左右両方 | 左だけ |
| 記号 (将来) | 左右両方 | 左右両方 | 右だけ | 右だけ |
| 記号 + Shift (将来) | 左右両方 | 左右両方 | 左右両方 | 右だけ |

- アプリのショートカットを上書きせず、人間には打てない組み合わせにする。
- Hammerspoon が止まっているときは、アプリには ⌃⌥⇧⌘ + 英字が届く。
- ⌃⌥⇧⌘ + `.` は macOS の sysdiagnose が使い、上書きできないという報告がある。`,` も `tailspin` が使うという情報がある。ギリシャ語層は英字だけなので影響しない。**記号層では `.` と `,` のキーコードを送らないこと。**

## 3. ZMK

### 3-1. レイヤー

- `#define GREEK 15` を追加する。一番上の層なので、LED は左 BLUE、右 GREEN になる。
- 層の番号は通常版 (Studio なし) が前提。Clique 版は reserved の 4 層も数えるので、Dvorak 以降の既存の番号と同じく合わない。

### 3-2. `#define`

「Dvorak 配列の並びを保つ」「キーの説明は見出しの下に書く」というルールに従う。

```c
/* Greek layer: converted to Greek letters by Hammerspoon on macOS.
 * Both GUI + both CTRL + RSHIFT + LALT: no app shortcut uses it, and nobody can
 * type it by hand. LSHIFT (home row o / n) makes a capital letter. */
#define GRK(key)  LG(RG(LC(RC(RS(LA(key))))))
#define GR_P      &kp GRK(P)
/* ... y f g c r l / a o e u i d h t n s / q j k x b m w v z */
#define GR_O      &hm LSHFT GRK(O)
#define GR_N      &hm LSHFT GRK(N)
```

ほかに、base のトリガー `GRK_X` (`&lth GREEK X`) と `GRK_B` (`&lth GREEK B`) を下段の並びの位置に、固定用の `TOG_GRK` (`&tog GREEK`) を Layer locks に追加する。

### 3-3. 各層の変更

| 層 | 変更 |
|---|---|
| base 下段 | `x` = `GRK_X`、`b` = `GRK_B` |
| utility 下段 | `x` と `b` の位置 = `TOG_GRK` |
| greek | 下図。新しく追加する |

greek 層 (`___` は `&trans`。親指などは省略)

```
左手                                            右手
___     ___  2      ___  ___  ___  ___         ___  ___  ___  ___  9    ___  ___
___     '    ,      .    Γp   Γy   ___         ___  Γf   Γg   Γc   Γr   Γl   ___
TOG_GRK Γa   Γo(S)  Γe   Γu   Γi   ___         ___  Γd   Γh   Γt   Γn(S) Γs  ___
___     ___  Γq     Γj   Γk   Γx                    Γb   Γm   Γw   Γv   Γz   LSHFT
```

- `Γa` は `GR_A`。`(S)` は、ホールドで左 Shift になるキー。
- `2` `9` `'` `,` `.` は、ホールドの修飾キーを外した `&kp` にする。左右の Option などが足されると、層の見分けが崩れるため。
- 右端の Shift は `&kp LSHFT` にする。右 Shift は常に送られているので、そのままでは大文字にならないため。
- 層のトリガーの位置も文字 (`x` = ξ、`b` = β) なので、固定中にトリガーでは解除できない。

### 3-4. 使い方

- 一時的に: `x` か `b` を押さえて打つ。トリガー自身の文字は、反対の手のトリガーで打つ (ξ は `b` を押さえて `x`)。
- 固定: utility + `x` / `b`。`i` と `x`、`d` と `b` は同じ指なので、utility は反対の手で押さえる。
- 解除: Esc の位置。固定中は utility や cursor などの層に入れない (`i` / `d` なども文字になるため)。
- 大文字: `o` / `n` のホールドか、両端の Shift を足す。

## 4. 文字の対応

Space Cadet を再現した QMK の keymap (melody96 / zunger) の Greek 層に従う。

| キー | 小 | 大 | キー | 小 | 大 | キー | 小 | 大 |
|---|---|---|---|---|---|---|---|---|
| a | α | Α | j | ϑ | Θ | s | σ | Σ |
| b | β | Β | k | κ | Κ | t | τ | Τ |
| c | χ | Χ | l | λ | Λ | u | υ | Υ |
| d | δ | Δ | m | μ | Μ | v | ς | Σ |
| e | ε | Ε | n | ν | Ν | w | ω | Ω |
| f | φ | Φ | o | ο | Ο | x | ξ | Ξ |
| g | γ | Γ | p | π | Π | y | ψ | Ψ |
| h | η | Η | q | θ | Θ | z | ζ | Ζ |
| i | ι | Ι | r | ρ | Ρ | | | |

ϑ は θ の、ς は σ の異体字で、大文字は元の字と同じになる。そのため Θ は Shift + `q` / `j`、Σ は Shift + `s` / `v` の 2 通りで打てる (QMK では、Shift + `j` は割り当てなし、Shift + `v` は ✔)。

実物のキートップの写真での確認はまだ行っていない。

## 5. Hammerspoon

- Hammerspoon は未導入。導入とアクセシビリティの許可が必要。
- 設定は dotfiles で管理する。モジュール `greek.lua` を `init.lua` からグローバル変数に読み込む (ガベージコレクション対策)。
- `hs.hotkey` は左右を区別できないので使わない。`hs.eventtap` で keyDown / keyUp を見て、`event:rawFlags()` を調べる (この API は experimental)。
- 判定は完全一致。左右の Command、左右の Control、右 Shift、左 Option があり、右 Option がないこと。左 Shift があれば大文字。Fn などのビットは無視する。
- 一致した keyDown は捨てて、ギリシャ文字を出す。
- keyUp は、捨てた keyDown のキーコードを覚えておき、対応するものを捨てる。ZMK が修飾キーを先に外すと、keyUp だけでは判定できないため。
- 出した文字のイベントを自分で処理し直さないことを確認する。
- イベントタップが無効にされたら、有効に戻す。

## 6. 既知の制約

- GREEK 中は、⌘C などのショートカットを使えない。
- 続けて打ってキーが重なると、先のキーを離したときに ZMK が修飾キーを外す。後のキーを押し続けてリピートさせると、英字が出るおそれがある。
- Secure Input が有効な間 (パスワード欄など) は、⌃⌥⇧⌘ + 英字がそのままアプリに届く。
- `x` と `b` が長押しタップになる (150ms)。

## 7. 進め方

1. ZMK に greek 層を追加し、ビルドして書き込む。
2. Hammerspoon を導入し、フラグを表示するだけの設定で確認する。
   - 左右のフラグが同時に届くか。左 Shift を足したときに左右両方の Shift が届くか
   - Emacs が前面のときにも届くか
3. `a` だけを置き換えて確認する。
   - 修飾キーを押したままでも α が入るか
   - MacTcode が有効なときにも入るか (入らない場合の対策は、結果を見て決める)
4. 全部の文字を割り当てる。
5. 動作が固まったら、Kanata にも同じ組み合わせを送る層を追加する。

## 8. 受け入れテスト

1. `x` と `b` を短く押すと、今までどおり `x` `b` が入る。
2. `x` を押さえて `a` → α、`n` を押さえながら → Α。
3. `b` を押さえて `x` → ξ、`x` を押さえて `b` → β。
4. utility + `x` / `b` で固定し、Esc の位置で解除できる。固定中に ξ β も打てる。
5. 固定中に、数字、Space、Enter、Backspace が使える。
6. 速く続けて打っても、順番が入れ替わらない。
7. 左手または右手だけの ⌃⌥⇧⌘ + 英字は、Hammerspoon に取られない。
8. Emacs、ブラウザー、ターミナル、Slack で入力できる。
9. Hammerspoon を止めても、打鍵でアプリの終了などが起きない。
