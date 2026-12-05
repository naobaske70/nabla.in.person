<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>ナブラ演算子ゲーム</title>

<style>
* {
  box-sizing: border-box;
}

html,
body {
  margin: 0;
  min-height: 100%;
}

body {
  background: #18382c;
  color: #fff9eb;
  font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Hiragino Kaku Gothic ProN",
    "Yu Gothic",
    sans-serif;
}

button,
input {
  font: inherit;
}

button {
  cursor: pointer;
  touch-action: manipulation;
}

button:disabled {
  cursor: default;
}

button:focus-visible,
input:focus-visible {
  outline: 3px solid white;
  outline-offset: 2px;
}

[hidden] {
  display: none !important;
}

main {
  width: 100%;
  max-width: 1000px;
  margin: 0 auto;
  padding: 8px;
}

#game {
  padding-top: 2px;
}

#game > section:first-child {
  margin-top: 0;
}

h2 {
  margin: 0 0 6px;
  color: #ebcf88;
  font-size: 17px;
}

.panel,
.field {
  min-width: 0;
  margin: 6px 0;
  padding: 8px;
  border-radius: 12px;
}

.panel {
  border: 1px solid #91aa99;
  background: #102a22;
}

.field {
  border: 2px solid #9dc4a8;
  background: #28513f;
}

.field.player-two {
  border-color: #d79a85;
  background: #563d39;
}

.rotated {
  transform: rotate(180deg);
}

.field-head {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 6px;
  margin-bottom: 6px;
}

.dimension {
  margin-left: 6px;
  color: white;
  font-size: 13px;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
  min-height: 70px;
}

.hand-cards {
  flex-wrap: nowrap;
  justify-content: flex-start;
  overflow-x: auto;
  overscroll-behavior-x: contain;
  padding: 5px 4px 8px;
}

.hand-cards > :first-child {
  margin-left: auto;
}

.hand-cards > :last-child {
  margin-right: auto;
}

.card {
  display: grid;
  grid-template-rows: 16px minmax(48px, 1fr) 16px;
  place-items: center;
  flex: 0 0 auto;
  width: 96px;
  min-height: 108px;
  padding: 5px;
  border: 3px solid #c6a56b;
  border-radius: 9px;
  background: #fffaf0;
  color: #253042;
  box-shadow: 0 3px 0 #7a6246;
  text-align: center;
}

.basis-card {
  width: 110px;
  min-height: 112px;
  border-color: #94b89c;
}

.player-two .basis-card {
  border-color: #d3978b;
  background: #fff1eb;
}

.card.selected {
  outline: 4px solid #ffe58b;
}

.card.extra {
  outline: 4px solid #8ff0b8;
}

.card:disabled {
  opacity: 1;
}

.card-label {
  width: 100%;
  font-size: 10px;
  font-weight: bold;
}

.card-symbol {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  min-width: 0;
  max-height: 75px;
  overflow: auto;
  font-size: 18px;
}

.card-symbol mjx-container {
  margin: 0 auto !important;
}

.card.limit .card-symbol {
  font-size: 13px;
}

.empty {
  display: grid;
  place-items: center;
  width: 100%;
  min-height: 60px;
  padding: 8px;
  border: 1px dashed #ffffff88;
  border-radius: 8px;
}

.toolbar,
.hand-options {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 8px;
}

.hand-options {
  min-height: 40px;
  margin-top: 6px;
}

.hand-options.inactive {
  visibility: hidden;
}

.control {
  min-height: 38px;
  padding: 6px 10px;
  border: 1px solid #ebcf88;
  border-radius: 8px;
  color: #fff4d2;
  background: #214c3b;
}

.control:disabled {
  opacity: 0.5;
}

.control.danger {
  background: #713e35;
}

.center-panel {
  text-align: center;
}

.notice {
  min-height: 36px;
  padding: 6px;
  color: #ffe3a0;
  text-align: center;
  white-space: pre-wrap;
  line-height: 1.4;
}

.hand-status {
  margin: 0 0 6px;
  color: #ffe3a0;
  font-size: 13px;
  text-align: center;
}

.history {
  max-height: 200px;
  overflow: auto;
  text-align: left;
}

.history-entry {
  margin: 6px 0;
  padding: 8px;
  border-left: 3px solid #ebcf88;
  background: #ffffff10;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.overlay {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: grid;
  place-items: center;
  padding: 12px;
  background: #07150df2;
}

.dialog {
  width: min(100%, 600px);
  max-height: 92vh;
  overflow: auto;
  padding: 18px;
  border: 3px solid #ebcf88;
  border-radius: 16px;
  background: #173729;
  text-align: center;
}

.dialog p,
.dialog li {
  line-height: 1.6;
}

.dialog ol {
  text-align: left;
}

.dialog-message {
  color: #ffe3a0;
  white-space: pre-wrap;
}

#coinOverlay {
  z-index: 150;
}

.coin-area {
  display: grid;
  place-items: center;
  min-height: 150px;
  perspective: 700px;
}

.coin {
  display: grid;
  place-items: center;
  width: 112px;
  height: 112px;
  border: 6px solid #bd913b;
  border-radius: 50%;
  background: radial-gradient(
    circle at 35% 30%,
    #fff0ad,
    #dcae43 65%,
    #a36d1f
  );
  box-shadow:
    inset 0 0 0 4px #f9dc80,
    0 8px 18px #0008;
  color: #5b3d09;
  font-size: 34px;
  font-weight: bold;
}

.coin-result {
  min-height: 3em;
  color: #ffe3a0;
  font-size: 20px;
  font-weight: bold;
  white-space: pre-wrap;
}

.flying-card {
  position: fixed !important;
  z-index: 200;
  pointer-events: none;
  margin: 0 !important;
}

@media (prefers-reduced-motion: reduce) {
  .flying-card {
    display: none;
  }
}
</style>

<script>
window.MathJax = {
  tex: {
    inlineMath: [["$", "$"]]
  },
  startup: {
    typeset: false
  }
};
</script>
</head>

<body>

<main id="game">

  <!-- プレイヤー２の手札 -->
  <section id="handPanel2" class="panel rotated" hidden>
    <h2>プレイヤー２の手札</h2>

    <p id="handStatus2" class="hand-status"></p>

    <div id="hand2" class="cards hand-cards"></div>

    <div id="handOptions2" class="hand-options">
      <label>
        <input id="reverse2" type="checkbox">
        関数÷基底
      </label>

      <button id="cancel2" class="control" type="button">
        選択解除
      </button>
    </div>
  </section>

  <!-- プレイヤー２の場 -->
  <section id="field2" class="field player-two"></section>

  <!-- 中央 -->
  <section class="panel center-panel">
    <div
      id="notice"
      class="notice"
      role="status"
      aria-live="polite">
      起動しています…
    </div>

    <div class="toolbar">
      <button id="rulesButton" class="control" type="button">
        遊び方
      </button>

      <button
        id="historyButton"
        class="control"
        type="button"
        aria-expanded="false"
        aria-controls="historyPanel">
        操作履歴を開く
      </button>

      <button
        id="restartButton"
        class="control danger"
        type="button">
        最初から
      </button>
    </div>

    <div id="historyPanel" hidden>
      <h2 style="margin-top: 8px;">操作履歴</h2>
      <div id="history" class="history"></div>
    </div>
  </section>

  <!-- プレイヤー１の場 -->
  <section id="field1" class="field"></section>

  <!-- プレイヤー１の手札 -->
  <section id="handPanel1" class="panel" hidden>
    <h2>プレイヤー１の手札</h2>

    <p id="handStatus1" class="hand-status"></p>

    <div id="hand1" class="cards hand-cards"></div>

    <div id="handOptions1" class="hand-options">
      <label>
        <input id="reverse1" type="checkbox">
        関数÷基底
      </label>

      <button id="cancel1" class="control" type="button">
        選択解除
      </button>
    </div>
  </section>

</main>

<!-- 起動画面 -->
<div
  id="startOverlay"
  class="overlay"
  role="dialog"
  aria-modal="true"
  aria-labelledby="startTitle">

  <div class="dialog">
    <h2 id="startTitle">∇ ナブラ演算子ゲーム</h2>

    <p>
      １台の端末を挟み、向かい合って遊びます。
    </p>

    <p>
      コイントスで先手を決めます。<br>
      表：プレイヤー１ ／ 裏：プレイヤー２
    </p>

    <p>
      両方の手札は常時表示されます。
      必要に応じて紙などで隠してください。
    </p>

    <p
      id="startMessage"
      class="dialog-message"
      role="status">
      準備しています…
    </p>

    <div class="toolbar">
      <button
        id="startButton"
        class="control"
        type="button"
        disabled>
        コイントス
      </button>

      <button
        id="startRulesButton"
        class="control"
        type="button">
        遊び方
      </button>
    </div>
  </div>
</div>

<!-- コイントス -->
<div
  id="coinOverlay"
  class="overlay"
  role="dialog"
  aria-modal="true"
  aria-labelledby="coinTitle"
  hidden>

  <div class="dialog">
    <h2 id="coinTitle">先手を決めます</h2>

    <p>表：プレイヤー１ ／ 裏：プレイヤー２</p>

    <div class="coin-area">
      <div id="coin" class="coin" aria-hidden="true">
        ？
      </div>
    </div>

    <p
      id="coinResult"
      class="coin-result"
      role="status"
      aria-live="polite">
      コイントス！
    </p>

    <button
      id="gameStartButton"
      class="control"
      type="button"
      hidden>
      スタート
    </button>
  </div>
</div>

<!-- 遊び方 -->
<div
  id="rulesOverlay"
  class="overlay"
  role="dialog"
  aria-modal="true"
  aria-labelledby="rulesTitle"
  hidden>

  <div class="dialog">
    <h2 id="rulesTitle">遊び方</h2>

    <ol>
      <li>
        両者の場は 1・x・x² の３基底から始まります。
      </li>

      <li>
        コイントスで先手を決め、
        スタートを押します。
      </li>

      <li>
        両方の手札は常時表示されます。
        必要に応じて紙などで隠してください。
      </li>

      <li>
        手番でない人の手札は操作できません。
      </li>

      <li>
        操作後は手番が交代し、場と中央の説明が
        次のプレイヤー向きになります。
      </li>

      <li>
        関数・∇・△は、カードを選んで
        「この場に実行」を押します。
      </li>

      <li>
        それ以外の演算子は、カードを選んで
        対象の基底を押します。
      </li>

      <li>
        d/dx・∫は同種カードを追加できます。
        ×・÷は関数カードを追加します。
      </li>

      <li>
        関数を基底で割る場合は
        「関数÷基底」にチェックを入れます。
      </li>

      <li>
        相手を０次元にすると勝利です。
        山札が尽きた場合は次元を比較します。
      </li>

      <li>
        終了後の「盤面を見る」で、
        終了時の場と手札を確認できます。
      </li>
    </ol>

    <p>
      この試作版では、同次元は引き分けです。
      未対応・確認できない操作は、
      カードを消費せずに拒否します。
    </p>

    <p>
      計算はゲーム用に簡略化します。
      場合分けでは代表的な式を選び、
      平方根で生じた絶対値を省きます。
      極限は簡略化後の式に対して計算します。
    </p>

    <p>
      無限大の方向の定義域を確認できない場合や、
      通常の極限が振動する場合は操作できません。
      上極限・下極限は、結果を確認できれば
      振動する式にも使用できます。
    </p>

    <p>
      カード枚数は仮設定です。
      逆関数カードは未対応です。
    </p>

    <button id="closeRules" class="control" type="button">
      閉じる
    </button>
  </div>
</div>

<!-- 結果 -->
<div
  id="resultOverlay"
  class="overlay"
  role="dialog"
  aria-modal="true"
  aria-labelledby="resultTitle"
  hidden>

  <div class="dialog">
    <h2 id="resultTitle">ゲーム終了</h2>

    <p
      id="resultMessage"
      style="white-space: pre-wrap;">
    </p>

    <div class="toolbar">
      <button id="resultClose" class="control" type="button">
        盤面を見る
      </button>

      <button id="resultRestart" class="control" type="button">
        もう一度
      </button>
    </div>
  </div>
</div>

<!-- Pythonゲーム処理 -->
<script id="pythonSource" type="text/plain">
import json
import random
import sympy as sp

from sympy.calculus.util import continuous_domain

x = sp.Symbol("x", real=True)

FUNCTIONS = {
    "cos": sp.cos(x),
    "sin": sp.sin(x),
    "exp": sp.exp(x),
    "x": x,
    "x2": x**2,
    "one": sp.Integer(1),
    "zero": sp.Integer(0),
}

META = {
    "cos": ("cos x", "function"),
    "sin": ("sin x", "function"),
    "exp": ("e^x", "function"),
    "x": ("x", "function"),
    "x2": ("x²", "function"),
    "one": ("1", "function"),
    "zero": ("0", "function"),

    "nabla": ("∇", "global"),
    "triangle": ("△", "global"),

    "derive": ("d/dx", "repeat"),
    "integrate": ("∫", "repeat"),

    "multiply": ("×", "combine"),
    "divide": ("÷", "combine"),

    "limPlus": ("lim x→+∞", "single"),
    "limMinus": ("lim x→−∞", "single"),
    "lim0": ("lim x→0", "single"),
    "limsup": ("limsup x→+∞", "single"),
    "liminf": ("liminf x→+∞", "single"),

    "sqrt": ("√", "single"),
    "log": ("log", "single"),
}

# 合計79枚の仮設定。
# 逆関数カードは未対応。
COPIES = {
    "cos": 3,
    "sin": 3,
    "exp": 3,
    "x": 3,
    "x2": 3,
    "one": 3,
    "zero": 1,

    "nabla": 2,
    "triangle": 2,

    "derive": 11,
    "integrate": 11,

    "multiply": 6,
    "divide": 6,

    "limPlus": 3,
    "limMinus": 3,
    "lim0": 4,
    "limsup": 3,
    "liminf": 3,

    "sqrt": 3,
    "log": 3,
}

assert sum(COPIES.values()) == 79

game = None


class InvalidMove(Exception):
    pass


def card_data(card_id):
    label, kind = META[card_id]

    return {
        "id": card_id,
        "label": label,
        "kind": kind,
    }


def expr_text(value):
    return str(value).replace("**", "^")


def expr_latex(value):
    return sp.latex(
        sp.together(value),
        fold_func_brackets=True
    )


def field_text(values):
    if not values:
        return "基底なし（0次元）"

    return (
        "、".join(expr_text(value) for value in values)
        + f"（{len(values)}次元）"
    )


def choose_piecewise_branch(piece):
    """
    場合分けの代表的な枝を選ぶ。

    「等しくない」という一般条件があれば優先し、
    なければ無条件の枝、さらにそれもなければ
    先頭の枝を選ぶ。

    この処理はゲーム用の近似であり、
    元の式と全範囲で同値になる保証はない。
    """
    fallback = None

    for expression, condition in piece.args:
        if condition is sp.S.true:
            fallback = expression
            continue

        if isinstance(condition, sp.Unequality):
            return expression

    if fallback is not None:
        return fallback

    return piece.args[0][0]


def simplify_piecewise(value):
    """
    Piecewiseを代表的な式に置き換える。
    """
    result = value

    for _ in range(12):
        if not result.has(sp.Piecewise):
            return result

        result = result.replace(
            lambda item: isinstance(item, sp.Piecewise),
            choose_piecewise_branch
        )

    if result.has(sp.Piecewise):
        raise InvalidMove(
            "場合分けを簡略化できませんでした。"
        )

    return result


def simplify_game(value):
    """
    ゲーム用の簡略化。
    """
    value = simplify_piecewise(value)
    value = sp.simplify(value)
    value = simplify_piecewise(value)

    return value


def simplify_integral(value):
    """
    積分結果をゲーム用に簡略化する。

    例：
      log(Abs(x)) → log(x)

    負の範囲で元の積分結果と同値とは限らない。
    以降の定義域・極限は簡略化後の式で判定する。
    """
    value = simplify_piecewise(value)

    value = value.replace(
        lambda item: (
            item.func == sp.log
            and len(item.args) == 1
            and item.args[0].func == sp.Abs
        ),
        lambda item: sp.log(item.args[0].args[0])
    )

    return simplify_game(value)


def simplify_square_root(value):
    """
    平方根の結果に現れた絶対値を外す。

    例：
      sqrt(x**2) → x

    これはゲーム用の簡略化。
    """
    value = value.replace(
        lambda item: item.func == sp.Abs,
        lambda item: item.args[0]
    )

    return simplify_game(value)


def clean_field(values):
    """
    0と、別の基底の定数倍と確認できる式を除く。
    """
    result = []

    for value in values:
        current = simplify_game(value)

        if current == 0:
            continue

        duplicate = False

        for previous in result:
            try:
                ratio = sp.simplify(current / previous)

                if (
                    not ratio.free_symbols
                    and ratio.is_real is True
                    and ratio.is_finite is True
                    and ratio.is_zero is False
                    and sp.simplify(
                        current - ratio * previous
                    ) == 0
                ):
                    duplicate = True
                    break

            except Exception:
                pass

        if not duplicate:
            result.append(current)

    return result


def check_real(value):
    """
    簡略化後の式を実数として扱えるか確認する。

    定義域を確認できない場合は操作を拒否する。
    """
    value = simplify_game(value)

    if value.has(sp.nan, sp.zoo):
        raise InvalidMove(
            "実数の式として扱えません。"
        )

    if value.is_real is False:
        raise InvalidMove(
            "実数の範囲で定義できません。"
        )

    if not value.free_symbols:
        if value.is_real is not True:
            raise InvalidMove(
                "実数の値と確認できません。"
            )

        return value

    try:
        domain = continuous_domain(
            value,
            x,
            sp.S.Reals
        )

        if domain == sp.S.EmptySet:
            raise InvalidMove(
                "実数の定義域がありません。"
            )

    except InvalidMove:
        raise

    except Exception:
        raise InvalidMove(
            "実数の定義域を確認できませんでした。"
        )

    return value


def check_infinite_direction(expr, direction):
    """
    無限大の方向に十分進んだ区間で、
    式が実数として連続に定義されるか確認する。

    確認できない式は安全側に倒して拒否する。
    """
    try:
        domain = continuous_domain(
            expr,
            x,
            sp.S.Reals
        )

    except Exception:
        raise InvalidMove(
            "極限方向の定義域を確認できませんでした。"
        )

    for boundary in (1, 10, 100, 1000, 10000):
        if direction == "minus":
            interval = sp.Interval.open(
                -sp.oo,
                -boundary
            )
        else:
            interval = sp.Interval.open(
                boundary,
                sp.oo
            )

        try:
            if interval.is_subset(domain) is True:
                return
        except Exception:
            pass

    if direction == "minus":
        raise InvalidMove(
            "負の無限大へ向かう範囲で、"
            "実数として定義されることを確認できません。"
        )

    raise InvalidMove(
        "正の無限大へ向かう範囲で、"
        "実数として定義されることを確認できません。"
    )


def finite_limit(value):
    """
    有限値ならその値を返す。
    ±∞なら発散としてNoneを返す。
    """
    if isinstance(value, sp.AccumBounds):
        raise InvalidMove(
            "振動する通常の極限は取れません。"
        )

    if (
        isinstance(value, sp.Limit)
        or value.has(sp.Limit, sp.nan, sp.zoo)
    ):
        raise InvalidMove(
            "極限を確定できませんでした。"
        )

    if value in (sp.oo, -sp.oo):
        return None

    if (
        value.is_real is not True
        or value.is_finite is not True
    ):
        raise InvalidMove(
            "有限の実数値と確認できません。"
        )

    return simplify_game(value)


def take_limit(expr, card_id):
    """
    現在の場にある簡略化後の式に対し、
    極限を取る。
    """
    expr = simplify_game(expr)

    try:
        if card_id == "lim0":
            domain = continuous_domain(
                expr,
                x,
                sp.S.Reals
            )

            if domain.contains(0) is not sp.S.true:
                raise InvalidMove(
                    "x=0が定義域に含まれません。"
                )

            left = sp.limit(
                expr,
                x,
                0,
                dir="-"
            )

            right = sp.limit(
                expr,
                x,
                0,
                dir="+"
            )

            if left != right:
                try:
                    same = sp.simplify(left - right) == 0
                except Exception:
                    same = False

                if not same:
                    raise InvalidMove(
                        "左右の極限が一致しません。"
                    )

            return finite_limit(right)

        if card_id == "limMinus":
            check_infinite_direction(
                expr,
                "minus"
            )

            value = sp.limit(
                expr,
                x,
                -sp.oo
            )

        else:
            check_infinite_direction(
                expr,
                "plus"
            )

            value = sp.limit(
                expr,
                x,
                sp.oo
            )

        if card_id in ("limsup", "liminf"):
            if isinstance(value, sp.AccumBounds):
                value = (
                    value.max
                    if card_id == "limsup"
                    else value.min
                )

        return finite_limit(value)

    except InvalidMove:
        raise

    except Exception:
        raise InvalidMove(
            "極限の結果を確定できませんでした。"
        )


def transform(card_id, before, index, extras, reverse):
    category = META[card_id][1]

    # 関数追加・場全体への微分
    if category in ("function", "global"):
        if index is not None:
            raise InvalidMove(
                "「この場に実行」を押してください。"
            )

        if extras:
            raise InvalidMove(
                "追加カードは使えません。"
            )

        if category == "function":
            return (
                clean_field(
                    before + [FUNCTIONS[card_id]]
                ),
                META[card_id][0] + "を基底として追加"
            )

        order = 2 if card_id == "triangle" else 1

        changed_values = [
            check_real(sp.diff(value, x, order))
            for value in before
        ]

        return (
            clean_field(changed_values),
            f"場の全基底を{order}回微分"
        )

    # 以降は基底１つを指定
    if (
        not isinstance(index, int)
        or isinstance(index, bool)
        or index < 0
        or index >= len(before)
    ):
        raise InvalidMove(
            "対象の基底を押してください。"
        )

    original = before[index]

    # 微分・積分
    if category == "repeat":
        if any(extra != card_id for extra in extras):
            raise InvalidMove(
                "同種の演算子だけ追加できます。"
            )

        changed = original

        for _ in range(1 + len(extras)):
            if card_id == "derive":
                changed = sp.diff(changed, x)
                changed = simplify_game(changed)

            else:
                # 積分定数は0とする。
                changed = sp.integrate(changed, x)

                if changed.has(sp.Integral):
                    raise InvalidMove(
                        "積分結果を確定できませんでした。"
                    )

                changed = simplify_integral(changed)

    # 掛け算・割り算
    elif category == "combine":
        if not extras:
            raise InvalidMove(
                "関数カードも選んでください。"
            )

        if any(
            META[extra][1] != "function"
            for extra in extras
        ):
            raise InvalidMove(
                "関数カードだけ組み合わせられます。"
            )

        product = sp.prod(
            FUNCTIONS[extra]
            for extra in extras
        )

        if card_id == "multiply":
            changed = original * product

        else:
            numerator, divisor = (
                (product, original)
                if reverse
                else (original, product)
            )

            if sp.simplify(divisor) == 0:
                raise InvalidMove(
                    "恒等的に0の式では割れません。"
                )

            # 約分後の式で定義域を判定する。
            changed = sp.cancel(
                numerator / divisor
            )

    # その他の演算
    else:
        if extras:
            raise InvalidMove(
                "この演算子は１枚だけ使えます。"
            )

        if card_id.startswith("lim"):
            changed = take_limit(
                original,
                card_id
            )

            if changed is None:
                return (
                    clean_field(
                        before[:index]
                        + before[index + 1:]
                    ),
                    expr_text(original)
                    + "の極限が発散 → 基底を消去"
                )

        elif card_id == "sqrt":
            changed = simplify_square_root(
                sp.sqrt(original)
            )

        elif card_id == "log":
            changed = sp.log(original)

        else:
            raise InvalidMove(
                "未対応のカードです。"
            )

    changed = check_real(changed)

    after = list(before)
    after[index] = changed
    after = clean_field(after)

    detail = (
        expr_text(original)
        + " → "
        + expr_text(changed)
    )

    if changed == 0:
        detail += "（0になったため消去）"

    elif len(after) < len(before):
        detail += "（定数倍の基底を消去）"

    return after, detail


def draw(player, amount):
    for _ in range(amount):
        if not game["deck"]:
            break

        game["hands"][player].append(
            game["deck"].pop()
        )


def reset_game(first_player):
    global game

    if (
        not isinstance(first_player, int)
        or isinstance(first_player, bool)
        or first_player not in (1, 2)
    ):
        raise InvalidMove(
            "先手を決められませんでした。"
        )

    deck = [
        card_id
        for card_id, count in COPIES.items()
        for _ in range(count)
    ]

    random.shuffle(deck)

    game = {
        "deck": deck,
        "discard": [],

        "hands": {
            1: [],
            2: [],
        },

        "fields": {
            1: [sp.Integer(1), x, x**2],
            2: [sp.Integer(1), x, x**2],
        },

        "current": first_player,
        "turn": 1,
        "over": False,
        "result": "",
        "history": [],
    }

    draw(1, 7)
    draw(2, 7)


def browser_state():
    return {
        "current": game["current"],
        "turn": game["turn"],
        "over": game["over"],
        "result": game["result"],
        "deck": len(game["deck"]),
        "discard": len(game["discard"]),

        "hands": {
            str(player): [
                card_data(card)
                for card in game["hands"][player]
            ]
            for player in (1, 2)
        },

        "fields": {
            str(player): [
                expr_latex(value)
                for value in game["fields"][player]
            ]
            for player in (1, 2)
        },

        "history": game["history"][:60],
    }


def check_end():
    empty1 = not game["fields"][1]
    empty2 = not game["fields"][2]

    if empty1 and empty2:
        game["over"] = True
        game["result"] = (
            "両者が0次元になりました。"
            "この版では引き分けです。"
        )

    elif empty1:
        game["over"] = True
        game["result"] = (
            "プレイヤー１が0次元になりました。"
            "プレイヤー２の勝利です！"
        )

    elif empty2:
        game["over"] = True
        game["result"] = (
            "プレイヤー２が0次元になりました。"
            "プレイヤー１の勝利です！"
        )

    elif not game["deck"]:
        game["over"] = True

        d1 = len(game["fields"][1])
        d2 = len(game["fields"][2])

        if d1 > d2:
            outcome = "プレイヤー１の勝利です！"
        elif d2 > d1:
            outcome = "プレイヤー２の勝利です！"
        else:
            outcome = "引き分けです。"

        game["result"] = (
            "山札がなくなりました。\n"
            + f"プレイヤー１：{d1}次元\n"
            + f"プレイヤー２：{d2}次元\n"
            + outcome
        )

    return game["over"]


def play(request):
    if game is None or game["over"]:
        raise InvalidMove(
            "ゲームは終了しています。"
        )

    player = game["current"]

    side = request.get("side")
    index = request.get("index")
    selected = request.get("selected")
    extras = request.get("extras", [])
    reverse = request.get("reverse") is True

    if (
        not isinstance(side, int)
        or isinstance(side, bool)
        or side not in (1, 2)
    ):
        raise InvalidMove(
            "対象の場を選んでください。"
        )

    hand = game["hands"][player]

    if (
        not isinstance(selected, int)
        or isinstance(selected, bool)
        or selected < 0
        or selected >= len(hand)
    ):
        raise InvalidMove(
            "先に手札を選んでください。"
        )

    if not isinstance(extras, list) or any(
        not isinstance(i, int)
        or isinstance(i, bool)
        or i < 0
        or i >= len(hand)
        for i in extras
    ):
        raise InvalidMove(
            "追加カードの指定が不正です。"
        )

    if (
        len(extras) != len(set(extras))
        or selected in extras
    ):
        raise InvalidMove(
            "カードの選択が重複しています。"
        )

    indices = [selected] + extras
    cards = [hand[i] for i in indices]
    before = list(game["fields"][side])

    # 計算が成功するまで、場や手札は変更しない。
    after, detail = transform(
        cards[0],
        before,
        index,
        cards[1:],
        reverse
    )

    target = (
        "場全体"
        if index is None
        else "基底「" + expr_text(before[index]) + "」"
    )

    direction = (
        "（関数÷基底）"
        if cards[0] == "divide" and reverse
        else ""
    )

    used = " ＋ ".join(
        "「" + META[card][0] + "」"
        for card in cards
    )

    entry = (
        f"{game['turn']}手目・プレイヤー{player}\n"
        f"使用カード：{used}{direction}\n"
        f"対象：プレイヤー{side}の場の{target}\n"
        f"操作結果：{detail}\n"
        f"操作後の場：{field_text(after)}"
    )

    game["fields"][side] = after

    for i in sorted(indices, reverse=True):
        game["discard"].append(
            hand.pop(i)
        )

    draw(player, len(indices))
    game["history"].insert(0, entry)

    if not check_end():
        game["current"] = (
            2 if player == 1 else 1
        )
        game["turn"] += 1


def handle(raw):
    try:
        request = json.loads(raw)
        action = request.get("action")

        if action == "reset":
            reset_game(
                request.get("first_player")
            )

        elif action == "play":
            play(request)

        else:
            raise InvalidMove(
                "不明な操作です。"
            )

        return json.dumps(
            {"state": browser_state()},
            ensure_ascii=False
        )

    except InvalidMove as error:
        return json.dumps(
            {"error": str(error)},
            ensure_ascii=False
        )

    except Exception as error:
        return json.dumps(
            {
                "error": (
                    "処理を完了できませんでした："
                    + str(error)[:180]
                )
            },
            ensure_ascii=False
        )
</script>

<script>
(() => {
  "use strict";

  const $ = id => document.getElementById(id);

  const cardMath = {
    cos: "\\cos x",
    sin: "\\sin x",
    exp: "e^x",
    x: "x",
    x2: "x^2",
    one: "1",
    zero: "0",

    nabla: "\\nabla",
    triangle: "\\triangle",

    derive: "\\dfrac{d}{dx}",
    integrate: "\\int",

    multiply: "\\times",
    divide: "\\div",

    limPlus: "\\lim\\limits_{x\\to+\\infty}",
    limMinus: "\\lim\\limits_{x\\to-\\infty}",
    lim0: "\\lim\\limits_{x\\to0}",
    limsup: "\\limsup\\limits_{x\\to+\\infty}",
    liminf: "\\liminf\\limits_{x\\to+\\infty}",

    sqrt: "\\sqrt{\\phantom{x}}",
    log: "\\log"
  };

  let pythonHandle = null;
  let ready = false;
  let state = null;
  let selected = null;
  let extras = [];
  let busy = false;
  let pendingFirstPlayer = null;

  let mathReady = false;
  let mathQueue = Promise.resolve();
  let fitScheduled = false;

  /*
   * 画面の高さに合わせて縮小する。
   * 収まらない場合は縦スクロールできる。
   */
  function fitScreen() {
    const game = $("game");
    const width = document.documentElement.clientWidth;
    const height = document.documentElement.clientHeight;

    if (!width || !height) {
      return;
    }

    game.style.zoom = "1";
    game.style.width = Math.min(1000, width) + "px";

    const contentHeight = game.scrollHeight;

    if (!contentHeight) {
      return;
    }

    const scale = Math.max(
      0.4,
      Math.min(1, height / contentHeight)
    );

    game.style.zoom = String(scale);
  }

  function scheduleFit() {
    if (fitScheduled) {
      return;
    }

    fitScheduled = true;

    requestAnimationFrame(() => {
      fitScheduled = false;
      fitScreen();
    });
  }

  window.addEventListener("resize", scheduleFit);
  window.addEventListener("orientationchange", scheduleFit);

  if (window.visualViewport) {
    window.visualViewport.addEventListener(
      "resize",
      scheduleFit
    );
  }

  function setNotice(message) {
    $("notice").textContent = message;
    scheduleFit();
  }

  function turnMessage() {
    return (
      `プレイヤー${state.current}の番です。` +
      "手札を選んでください。"
    );
  }

  function create(tag, className = "", text = "") {
    const element = document.createElement(tag);
    element.className = className;
    element.textContent = text;
    return element;
  }

  function makeButton(className, text, action) {
    const button = create("button", className, text);

    button.type = "button";
    button.disabled = busy || !state || state.over;
    button.addEventListener("click", action);

    return button;
  }

  function makeCard(
    top,
    formula,
    bottom,
    className,
    action,
    disabled
  ) {
    const button = makeButton(
      "card " + className,
      "",
      action
    );

    if (disabled) {
      button.disabled = true;
    }

    button.append(
      create("span", "card-label", top),

      create(
        "span",
        "card-symbol",
        "$" + formula + "$"
      ),

      create("span", "card-label", bottom)
    );

    return button;
  }

  function typesetCards() {
    if (!mathReady) {
      scheduleFit();
      return;
    }

    const symbols = Array.from(
      document.querySelectorAll(".card-symbol")
    );

    mathQueue = mathQueue
      .catch(() => {})
      .then(async () => {
        const connected = symbols.filter(
          element => element.isConnected
        );

        if (connected.length) {
          await window.MathJax.typesetPromise(
            connected
          );
        }

        scheduleFit();
      })
      .catch(error => {
        console.warn("数式表示エラー:", error);
        scheduleFit();
      });
  }

  function renderField(player) {
    const field = $("field" + player);

    field.replaceChildren();

    field.classList.toggle(
      "rotated",
      Boolean(state && state.current === 2)
    );

    if (!state) {
      field.append(
        create("div", "empty", "準備中")
      );
      return;
    }

    const head = create("div", "field-head");

    const title = create(
      "h2",
      "",
      `プレイヤー${player}の場`
    );

    const values = state.fields[String(player)];

    title.append(
      create(
        "span",
        "dimension",
        `${values.length}次元`
      )
    );

    head.append(
      title,
      makeButton(
        "control",
        "この場に実行",
        () => play(player, null)
      )
    );

    const cards = create("div", "cards");

    if (!values.length) {
      cards.append(
        create("div", "empty", "基底なし")
      );
    }

    values.forEach((formula, index) => {
      cards.append(
        makeCard(
          "基底",
          formula,
          `基底 ${index + 1}`,
          "basis-card",
          () => play(player, index),
          false
        )
      );
    });

    field.append(head, cards);
  }

  function renderHands() {
    for (const player of [1, 2]) {
      const panel = $("handPanel" + player);
      const hand = $("hand" + player);
      const handStatus = $("handStatus" + player);
      const options = $("handOptions" + player);

      hand.replaceChildren();

      if (!state) {
        panel.hidden = true;
        continue;
      }

      panel.hidden = false;

      const current =
        !state.over &&
        player === state.current;

      handStatus.textContent = state.over
        ? "ゲーム終了"
        : current
          ? "あなたの番です"
          : "相手の番です";

      options.classList.toggle(
        "inactive",
        !current
      );

      const cards = state.hands[String(player)];

      if (!cards.length) {
        hand.append(
          create("div", "empty", "手札なし")
        );
      }

      cards.forEach((item, index) => {
        let classes = item.id.startsWith("lim")
          ? "limit"
          : "";

        if (current && selected === index) {
          classes += " selected";
        }

        if (current && extras.includes(index)) {
          classes += " extra";
        }

        hand.append(
          makeCard(
            item.kind === "function"
              ? "関数"
              : "演算子",
            cardMath[item.id] || item.label,
            `手札 ${index + 1}`,
            classes,
            () => choose(player, index),
            !current
          )
        );
      });
    }
  }

  function renderHistory() {
    const history = $("history");

    history.replaceChildren();

    if (!state || !state.history.length) {
      history.textContent = "まだ操作はありません。";
      return;
    }

    for (const entry of state.history) {
      history.append(
        create("div", "history-entry", entry)
      );
    }
  }

  function render() {
    renderField(2);
    renderField(1);
    renderHands();
    renderHistory();

    $("notice").classList.toggle(
      "rotated",
      Boolean(state && state.current === 2)
    );

    $("restartButton").disabled = busy;
    $("rulesButton").disabled = busy;
    $("historyButton").disabled = busy;
    $("cancel1").disabled = busy;
    $("cancel2").disabled = busy;
    $("reverse1").disabled = busy;
    $("reverse2").disabled = busy;

    typesetCards();
    scheduleFit();
  }

  function callPython(request) {
    return JSON.parse(
      pythonHandle(JSON.stringify(request))
    );
  }

  function choose(player, index) {
    if (
      busy ||
      !state ||
      state.over ||
      player !== state.current
    ) {
      return;
    }

    const hand = state.hands[String(player)];
    const item = hand[index];

    if (selected === index) {
      selected = null;
      extras = [];

      setNotice(
        "選択を解除しました。\n" +
        turnMessage()
      );

      render();
      return;
    }

    if (selected !== null) {
      const primary = hand[selected];

      const isFactor =
        primary.kind === "combine" &&
        item.kind === "function";

      const isRepeat =
        ["derive", "integrate"].includes(primary.id) &&
        item.id === primary.id;

      if (isFactor || isRepeat) {
        extras = extras.includes(index)
          ? extras.filter(i => i !== index)
          : [...extras, index];

        setNotice(
          `プレイヤー${state.current}の番です。` +
          "対象の基底を押してください。"
        );

        render();
        return;
      }
    }

    selected = index;
    extras = [];

    setNotice(
      item.kind === "combine"
        ? (
            `プレイヤー${state.current}の番です。` +
            "関数カードを追加し、対象の基底を押してください。"
          )
        : (
            `プレイヤー${state.current}の番です。` +
            "対象の場または基底を押してください。"
          )
    );

    render();
  }

  async function animateCard(source, target, player) {
    if (!source || !target) {
      return;
    }

    if (
      window.matchMedia &&
      window.matchMedia(
        "(prefers-reduced-motion: reduce)"
      ).matches
    ) {
      return;
    }

    const a = source.getBoundingClientRect();
    const b = target.getBoundingClientRect();
    const copy = source.cloneNode(true);

    copy.classList.remove("selected", "extra");
    copy.classList.add("flying-card");

    Object.assign(copy.style, {
      left: a.left + "px",
      top: a.top + "px",
      width: a.width + "px",
      height: a.height + "px",
      minHeight: a.height + "px"
    });

    document.body.appendChild(copy);

    const dx =
      b.left + b.width / 2 -
      (a.left + a.width / 2);

    const dy =
      b.top + b.height / 2 -
      (a.top + a.height / 2);

    const rotation = player === 2
      ? "rotate(180deg)"
      : "rotate(0deg)";

    try {
      if (typeof copy.animate !== "function") {
        return;
      }

      await copy.animate(
        [
          {
            transform:
              `translate(0, 0) ${rotation} scale(1)`,
            opacity: 1
          },
          {
            transform:
              `translate(${dx}px, ${dy}px) ${rotation} scale(.7)`,
            opacity: 0.35
          }
        ],
        {
          duration: 500,
          easing: "ease-in-out"
        }
      ).finished;

    } catch (error) {
      console.warn(
        "カードのアニメーション:",
        error
      );

    } finally {
      copy.remove();
    }
  }

  async function play(side, index) {
    if (busy || !state || state.over) {
      return;
    }

    if (selected === null) {
      setNotice(
        `プレイヤー${state.current}の番です。` +
        "先に手札を選んでください。"
      );
      return;
    }

    const player = state.current;

    const source = $("hand" + player)
      .querySelectorAll(".card")[selected];

    const field = $("field" + side);

    const target = index === null
      ? field.querySelector(".control")
      : field.querySelectorAll(".basis-card")[index];

    busy = true;
    setNotice("計算しています…");

    try {
      const answer = callPython({
        action: "play",
        side,
        index,
        selected,
        extras,
        reverse: $("reverse" + player).checked
      });

      if (answer.error) {
        setNotice(
          `プレイヤー${player}の番です。\n` +
          "操作できません：" +
          answer.error +
          "\nカードは消費していません。"
        );
        return;
      }

      await animateCard(
        source,
        target,
        player
      );

      state = answer.state;
      selected = null;
      extras = [];

      $("reverse1").checked = false;
      $("reverse2").checked = false;

      if (state.over) {
        setNotice(state.result);
        $("resultMessage").textContent = state.result;
        $("resultOverlay").hidden = false;

      } else {
        setNotice(turnMessage());
      }

    } catch (error) {
      setNotice(
        "処理を完了できませんでした：" +
        error.message
      );

    } finally {
      busy = false;
      render();
    }
  }

  function wait(ms) {
    return new Promise(resolve => {
      setTimeout(resolve, ms);
    });
  }

  function tossCoin() {
    if (
      window.crypto &&
      typeof window.crypto.getRandomValues === "function"
    ) {
      const value = new Uint32Array(1);

      window.crypto.getRandomValues(value);

      return (value[0] & 1) === 0 ? 1 : 2;
    }

    return Math.random() < 0.5 ? 1 : 2;
  }

  async function beginCoinToss() {
    if (!ready || busy) {
      return;
    }

    busy = true;
    pendingFirstPlayer = null;

    $("startButton").disabled = true;
    $("gameStartButton").hidden = true;
    $("gameStartButton").disabled = true;
    $("resultOverlay").hidden = true;
    $("rulesOverlay").hidden = true;
    $("coinOverlay").hidden = false;

    $("coin").textContent = "？";
    $("coinResult").textContent = "コイントス！";

    const firstPlayer = tossCoin();
    const coin = $("coin");

    try {
      const reducedMotion =
        window.matchMedia &&
        window.matchMedia(
          "(prefers-reduced-motion: reduce)"
        ).matches;

      if (
        !reducedMotion &&
        typeof coin.animate === "function"
      ) {
        try {
          await coin.animate(
            [
              {
                transform:
                  "translateY(0) rotateY(0deg)"
              },
              {
                transform:
                  "translateY(-45px) rotateY(900deg)",
                offset: 0.5
              },
              {
                transform:
                  "translateY(0) rotateY(1800deg)"
              }
            ],
            {
              duration: 1500,
              easing: "ease-in-out"
            }
          ).finished;

        } catch (error) {
          console.warn(
            "コインのアニメーション:",
            error
          );
        }

      } else {
        await wait(300);
      }

      pendingFirstPlayer = firstPlayer;

      coin.textContent = (
        firstPlayer === 1 ? "表" : "裏"
      );

      $("coinResult").textContent =
        `プレイヤー${firstPlayer}が先手です。`;

      $("gameStartButton").hidden = false;
      $("gameStartButton").disabled = false;
      $("gameStartButton").focus();

    } finally {
      busy = false;
      $("startButton").disabled = !ready;
    }
  }

  function startGame() {
    if (
      !ready ||
      busy ||
      pendingFirstPlayer === null
    ) {
      return;
    }

    busy = true;
    $("gameStartButton").disabled = true;

    try {
      const firstPlayer = pendingFirstPlayer;

      const answer = callPython({
        action: "reset",
        first_player: firstPlayer
      });

      if (answer.error) {
        throw new Error(answer.error);
      }

      state = answer.state;
      pendingFirstPlayer = null;
      selected = null;
      extras = [];

      $("reverse1").checked = false;
      $("reverse2").checked = false;

      $("coinOverlay").hidden = true;
      $("startOverlay").hidden = true;
      $("resultOverlay").hidden = true;
      $("historyPanel").hidden = true;

      $("historyButton").textContent =
        "操作履歴を開く";

      $("historyButton").setAttribute(
        "aria-expanded",
        "false"
      );

      setNotice(
        `プレイヤー${firstPlayer}が先手です。\n` +
        turnMessage()
      );

    } catch (error) {
      $("coinOverlay").hidden = true;
      $("startOverlay").hidden = false;

      $("startMessage").textContent =
        "開始できませんでした：" +
        error.message;

    } finally {
      busy = false;
      render();
    }
  }

  function requestRestart() {
    if (busy) {
      return;
    }

    if (
      state &&
      !state.over &&
      !confirm(
        "現在のゲームを終了して最初から始めますか？"
      )
    ) {
      return;
    }

    beginCoinToss();
  }

  function clearSelection() {
    if (busy || !state || state.over) {
      return;
    }

    selected = null;
    extras = [];

    setNotice(
      "選択を解除しました。\n" +
      turnMessage()
    );

    render();
  }

  $("cancel1").addEventListener(
    "click",
    clearSelection
  );

  $("cancel2").addEventListener(
    "click",
    clearSelection
  );

  $("startButton").addEventListener(
    "click",
    beginCoinToss
  );

  $("gameStartButton").addEventListener(
    "click",
    startGame
  );

  $("restartButton").addEventListener(
    "click",
    requestRestart
  );

  $("resultRestart").addEventListener(
    "click",
    beginCoinToss
  );

  $("resultClose").addEventListener("click", () => {
    $("resultOverlay").hidden = true;
    render();
  });

  $("historyButton").addEventListener("click", () => {
    const panel = $("historyPanel");

    panel.hidden = !panel.hidden;

    $("historyButton").textContent = panel.hidden
      ? "操作履歴を開く"
      : "操作履歴を閉じる";

    $("historyButton").setAttribute(
      "aria-expanded",
      String(!panel.hidden)
    );

    render();
  });

  function openRules() {
    if (!busy) {
      $("rulesOverlay").hidden = false;
    }
  }

  $("rulesButton").addEventListener(
    "click",
    openRules
  );

  $("startRulesButton").addEventListener(
    "click",
    openRules
  );

  $("closeRules").addEventListener("click", () => {
    $("rulesOverlay").hidden = true;
    scheduleFit();
  });

  function loadScript(url, timeoutMs = 30000) {
    return new Promise((resolve, reject) => {
      const script = document.createElement("script");
      let finished = false;

      const timer = setTimeout(() => {
        if (finished) {
          return;
        }

        finished = true;
        script.remove();

        reject(
          new Error(
            "読み込みがタイムアウトしました。"
          )
        );
      }, timeoutMs);

      script.onload = () => {
        if (finished) {
          return;
        }

        finished = true;
        clearTimeout(timer);
        resolve();
      };

      script.onerror = () => {
        if (finished) {
          return;
        }

        finished = true;
        clearTimeout(timer);

        reject(
          new Error(
            "ファイルを読み込めませんでした。"
          )
        );
      };

      script.src = url;
      document.head.appendChild(script);
    });
  }

  async function initialize() {
    try {
      $("startMessage").textContent =
        "数式表示を読み込んでいます…";

      await loadScript(
        "https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"
      );

      if (!window.MathJax?.startup?.promise) {
        throw new Error(
          "数式表示を開始できませんでした。"
        );
      }

      await window.MathJax.startup.promise;
      mathReady = true;

      $("startMessage").textContent =
        "計算環境を読み込んでいます…";

      await loadScript(
        "https://cdn.jsdelivr.net/pyodide/v0.27.4/full/pyodide.js"
      );

      if (typeof window.loadPyodide !== "function") {
        throw new Error(
          "Pyodideを開始できませんでした。"
        );
      }

      const pyodide = await window.loadPyodide({
        indexURL:
          "https://cdn.jsdelivr.net/pyodide/v0.27.4/full/"
      });

      $("startMessage").textContent =
        "数学ライブラリを読み込んでいます…";

      try {
        await pyodide.loadPackage("sympy");

      } catch (_) {
        await pyodide.loadPackage("micropip");

        await pyodide.runPythonAsync(
          "import micropip; " +
          "await micropip.install('sympy')"
        );
      }

      $("startMessage").textContent =
        "ゲームを準備しています…";

      await pyodide.runPythonAsync(
        $("pythonSource").textContent
      );

      pythonHandle = pyodide.globals.get("handle");

      ready = true;
      $("startButton").disabled = false;

      $("startMessage").textContent =
        "準備ができました。コイントスしてください。";

      setNotice("コイントスしてください。");
      render();

    } catch (error) {
      ready = false;
      $("startButton").disabled = true;

      const message =
        "起動できませんでした：\n" +
        error.message +
        "\n\n通信環境を確認して、ページを再読み込みしてください。";

      $("startMessage").textContent = message;
      setNotice(message);
    }
  }

  render();
  initialize();
})();
</script>

</body>
</html>
