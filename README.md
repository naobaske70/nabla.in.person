<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport"
      content="width=device-width, initial-scale=1">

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

button {
  font: inherit;
  cursor: pointer;
  touch-action: manipulation;
}

button:disabled {
  cursor: default;
}

button:focus-visible,
input:focus-visible {
  outline: 3px solid #fff;
  outline-offset: 2px;
}

[hidden] {
  display: none !important;
}

/*
 * JavaScriptで画面に合わせて拡大・縮小します。
 */
main {
  width: 1000px;
  margin: 0 auto;
  padding: 8px;
}

h1 {
  margin: 4px 0;
  color: #ebcf88;
  text-align: center;
  font-size: 24px;
}

h2 {
  margin: 0 0 6px;
  color: #ebcf88;
  font-size: 18px;
}

.panel,
.field {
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
  gap: 8px;
  margin-bottom: 6px;
}

.dimension {
  margin-left: 6px;
  color: #fff;
  font-size: 13px;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 6px;
  min-height: 70px;
}

/*
 * 両方の手札を中央揃えにします。
 * 入りきらない場合は横スクロールできます。
 */
.hand-cards {
  flex-wrap: nowrap;
  justify-content: flex-start;
  overflow-x: auto;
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
  align-items: center;
  justify-items: center;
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

/* 操作不可でも、手札や終了後の盤面は通常の濃さで表示 */
.card:disabled {
  opacity: 1;
}

.control:disabled {
  opacity: 0.5;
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
  margin-top: 6px;
}

.control {
  min-height: 38px;
  padding: 6px 10px;
  border: 1px solid #ebcf88;
  border-radius: 8px;
  color: #fff4d2;
  background: #214c3b;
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

/* コイントス */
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
  background:
    radial-gradient(circle at 35% 30%, #fff0ad, #dcae43 65%, #a36d1f);
  box-shadow:
    inset 0 0 0 4px #f9dc80,
    0 8px 18px #0008;
  color: #5b3d09;
  font-size: 34px;
  font-weight: bold;
  backface-visibility: visible;
}

.coin-result {
  min-height: 3em;
  color: #ffe3a0;
  font-size: 20px;
  font-weight: bold;
  white-space: pre-wrap;
}

/* カードを出すエフェクト */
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
    inlineMath: [["\$", "\$"]]
  },
  startup: {
    typeset: false
  }
};
</script>
</head>

<body>

<main id="game">
  <h1>∇ ナブラ演算子ゲーム</h1>

  <!-- プレイヤー２ -->
  <section id="handPanel2" class="panel rotated" hidden>
    <h2>プレイヤー２の手札</h2>
    <p id="handStatus2" class="hand-status"></p>
    <div id="hand2" class="cards hand-cards"></div>

    <div id="handOptions2" class="hand-options">
      <label>
        <input id="reverse2" type="checkbox">
        関数÷基底
      </label>

      <button id="cancel2"
              class="control"
              type="button">
        選択解除
      </button>
    </div>
  </section>

  <section id="field2" class="field player-two"></section>

  <!-- 中央 -->
  <section class="panel center-panel">
    <div id="notice"
         class="notice"
         role="status"
         aria-live="polite">
      起動しています…
    </div>

    <div class="toolbar">
      <button id="rulesButton"
              class="control"
              type="button">
        遊び方
      </button>

      <button id="historyButton"
              class="control"
              type="button"
              aria-expanded="false"
              aria-controls="historyPanel">
        操作履歴を開く
      </button>

      <button id="restartButton"
              class="control danger"
              type="button">
        最初から
      </button>
    </div>

    <div id="historyPanel" hidden>
      <h2 style="margin-top: 8px">操作履歴</h2>
      <div id="history" class="history"></div>
    </div>
  </section>

  <section id="field1" class="field"></section>

  <!-- プレイヤー１ -->
  <section id="handPanel1" class="panel" hidden>
    <h2>プレイヤー１の手札</h2>
    <p id="handStatus1" class="hand-status"></p>
    <div id="hand1" class="cards hand-cards"></div>

    <div id="handOptions1" class="hand-options">
      <label>
        <input id="reverse1" type="checkbox">
        関数÷基底
      </label>

      <button id="cancel1"
              class="control"
              type="button">
        選択解除
      </button>
    </div>
  </section>
</main>

<!-- 起動画面 -->
<div id="startOverlay"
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
      コイントスで先攻を決めます。<br>
      表：プレイヤー１ ／ 裏：プレイヤー２
    </p>

    <p>
      両方の手札は常に表示されます。
      必要に応じて紙などで隠してください。
    </p>

    <p id="startMessage"
       class="dialog-message"
       role="status">
      準備しています…
    </p>

    <div class="toolbar">
      <button id="startButton"
              class="control"
              type="button"
              disabled>
        コイントスして始める
      </button>

      <button id="startRulesButton"
              class="control"
              type="button">
        遊び方
      </button>
    </div>
  </div>
</div>

<!-- コイントス画面 -->
<div id="coinOverlay"
     class="overlay"
     hidden
     role="dialog"
     aria-modal="true"
     aria-labelledby="coinTitle">
  <div class="dialog">
    <h2 id="coinTitle">先攻を決めます</h2>

    <p>表：プレイヤー１ ／ 裏：プレイヤー２</p>

    <div class="coin-area">
      <div id="coin" class="coin" aria-hidden="true">？</div>
    </div>

    <p id="coinResult"
       class="coin-result"
       role="status"
       aria-live="polite">
      コイントス！
    </p>
  </div>
</div>

<!-- 遊び方 -->
<div id="rulesOverlay"
     class="overlay"
     hidden
     role="dialog"
     aria-modal="true"
     aria-labelledby="rulesTitle">
  <div class="dialog">
    <h2 id="rulesTitle">遊び方</h2>

    <ol>
      <li>
        両者の場は 1・x・x² の３基底から始まります。
      </li>

      <li>
        コイントスで先攻を決めます。
        表ならプレイヤー１、裏ならプレイヤー２が先攻です。
      </li>

      <li>
        両方の手札は常時表示されます。
        必要に応じて紙などで隠してください。
        手番でない人の手札は操作できません。
      </li>

      <li>
        操作後は自動的に手番が交代し、
        両方の場と中央の説明が次のプレイヤー向きになります。
      </li>

      <li>
        関数カード・∇・△は、カードを選んで
        「この場に実行」を押します。
      </li>

      <li>
        それ以外の演算子は、カードを選んで
        対象の基底を押します。
      </li>

      <li>
        d/dx・∫は同種カードを追加選択できます。
        ×・÷は関数カードを追加選択します。
      </li>

      <li>
        関数を基底で割る場合は「関数÷基底」に
        チェックを入れます。
      </li>

      <li>
        先に相手を０次元にすると勝利です。
        山札が尽きた場合は次元を比較します。
        同じ次元の場合、この版では引き分けです。
      </li>

      <li>
        終了後に「盤面を見る」を押すと、
        終了時の場と手札を確認できます。
      </li>
    </ol>

    <p>
      この試作版では、確認できない操作や未対応の操作を
      カードを消費せずに拒否します。
      カード枚数は仮設定です。
    </p>

    <button id="closeRules"
            class="control"
            type="button">
      閉じる
    </button>
  </div>
</div>

<!-- 結果画面 -->
<div id="resultOverlay"
     class="overlay"
     hidden
     role="dialog"
     aria-modal="true"
     aria-labelledby="resultTitle">
  <div class="dialog">
    <h2 id="resultTitle">ゲーム終了</h2>

    <p id="resultMessage"
       style="white-space: pre-wrap"></p>

    <div class="toolbar">
      <button id="resultClose"
              class="control"
              type="button">
        盤面を見る
      </button>

      <button id="resultRestart"
              class="control"
              type="button">
        もう一度
      </button>
    </div>
  </div>
</div>

<!-- Pythonによるゲーム処理 -->
<script id="pythonSource" type="text/plain">
import json
import random
import re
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
    "zero": sp.Integer(0)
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
    "log": ("log", "single")
}

# カード枚数は仮設定。逆関数カードは未対応。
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

    "derive": 8,
    "integrate": 7,
    "multiply": 7,
    "divide": 7,

    "limPlus": 4,
    "limMinus": 4,
    "lim0": 5,
    "limsup": 4,
    "liminf": 4,

    "sqrt": 3,
    "log": 3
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
        "kind": kind
    }


def expr_text(value):
    """
    履歴では sin(x)、cos(x)、log(x) を
    sin x、cos x、log x と表示する。
    """
    result = str(value).replace("**", "^")

    return re.sub(
        r"\b(sin|cos|log)$x$",
        lambda match: match.group(1) + " x",
        result
    )


def expr_latex(value):
    """
    場では log(x) を log x と表示する。
    複雑な引数の括弧は残す。
    """
    result = sp.latex(
        sp.together(value),
        fold_func_brackets=True
    )

    result = re.sub(
        r"\\log\s*(?:\{\s*)?\\left$\s*x\s*\\right$(?:\s*\})?",
        lambda match: r"\log x",
        result
    )

    return result


def field_text(values):
    if not values:
        return "基底なし（0次元）"

    return (
        "、".join(expr_text(value) for value in values)
        + "（"
        + str(len(values))
        + "次元）"
    )


def clean_field(values):
    """
    0と、同じ場の別の基底の定数倍と確認できる式を除く。
    定数倍の組では先に並んでいる式を残す。
    """
    result = []

    for value in values:
        current = sp.simplify(value)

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
    value = sp.simplify(value)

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


def finite_limit(value):
    if (
        isinstance(value, sp.Limit)
        or value.has(sp.Limit, sp.nan, sp.zoo)
    ):
        raise InvalidMove(
            "極限を確定できませんでした。"
        )

    if value in (sp.oo, -sp.oo):
        return None

    if isinstance(value, sp.AccumBounds):
        raise InvalidMove(
            "振動する通常の極限は取れません。"
        )

    if (
        value.is_real is not True
        or value.is_finite is not True
    ):
        raise InvalidMove(
            "有限の実数値と確認できません。"
        )

    return sp.simplify(value)


def take_limit(expr, card_id):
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

            left = sp.limit(expr, x, 0, dir="-")
            right = sp.limit(expr, x, 0, dir="+")

            if (
                left != right
                and sp.simplify(left - right) != 0
            ):
                raise InvalidMove(
                    "左右の極限が一致しません。"
                )

            return finite_limit(right)

        point = (
            -sp.oo
            if card_id == "limMinus"
            else sp.oo
        )

        value = sp.limit(expr, x, point)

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


def transform(card_id, before, index, extra_ids, reverse):
    category = META[card_id][1]

    if category in ("function", "global"):
        if index is not None:
            raise InvalidMove(
                "「この場に実行」を押してください。"
            )

        if extra_ids:
            raise InvalidMove(
                "追加カードは使えません。"
            )

        if category == "function":
            after = clean_field(
                before + [FUNCTIONS[card_id]]
            )

            return (
                after,
                META[card_id][0] + "を基底として追加"
            )

        order = 2 if card_id == "triangle" else 1

        after = clean_field([
            sp.diff(value, x, order)
            for value in before
        ])

        return (
            after,
            "場の全基底を"
            + str(order)
            + "回微分"
        )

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

    if category == "repeat":
        if any(
            extra != card_id
            for extra in extra_ids
        ):
            raise InvalidMove(
                "同種の演算子だけ追加できます。"
            )

        changed = original

        for _ in range(1 + len(extra_ids)):
            if card_id == "derive":
                changed = sp.diff(changed, x)

            else:
                # この版では積分定数を0とする。
                changed = sp.integrate(changed, x)

                if changed.has(sp.Integral):
                    raise InvalidMove(
                        "積分結果を確定できませんでした。"
                    )

    elif category == "combine":
        if not extra_ids:
            raise InvalidMove(
                "関数カードも選んでください。"
            )

        if any(
            META[extra][1] != "function"
            for extra in extra_ids
        ):
            raise InvalidMove(
                "関数カードだけ組み合わせられます。"
            )

        product = sp.prod(
            FUNCTIONS[extra]
            for extra in extra_ids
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

            # この版では約分後の式で定義域を判定する。
            changed = sp.cancel(numerator / divisor)

    else:
        if extra_ids:
            raise InvalidMove(
                "この演算子は１枚だけ使えます。"
            )

        if card_id.startswith("lim"):
            changed = take_limit(original, card_id)

            if changed is None:
                after = clean_field(
                    before[:index] + before[index + 1:]
                )

                return (
                    after,
                    expr_text(original)
                    + "の極限が発散 → 基底を消去"
                )

        elif card_id == "sqrt":
            changed = sp.sqrt(original)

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
    """
    先攻はJavaScriptのコイントス結果から受け取る。
    Python側で先攻を引き直さない。
    """
    global game

    if (
        not isinstance(first_player, int)
        or isinstance(first_player, bool)
        or first_player not in (1, 2)
    ):
        raise InvalidMove(
            "先攻を決められませんでした。"
        )

    deck = [
        card_id
        for card_id, amount in COPIES.items()
        for _ in range(amount)
    ]

    random.shuffle(deck)

    game = {
        "deck": deck,
        "discard": [],

        "hands": {
            1: [],
            2: []
        },

        "fields": {
            1: [sp.Integer(1), x, x**2],
            2: [sp.Integer(1), x, x**2]
        },

        "current": first_player,
        "turn": 1,
        "over": False,
        "result": "",
        "history": []
    }

    draw(1, 7)
    draw(2, 7)


def browser_state():
    """
    終了後も両方の手札と場を返す。
    """
    return {
        "current": game["current"],
        "turn": game["turn"],
        "over": game["over"],
        "result": game["result"],

        "hands": {
            str(player): [
                card_data(card)
                for card in game["hands"][player]
            ]
            for player in (1, 2)
        },

        "fields": {
            "1": [
                expr_latex(value)
                for value in game["fields"][1]
            ],

            "2": [
                expr_latex(value)
                for value in game["fields"][2]
            ]
        },

        "history": game["history"][:60]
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
        return True

    if empty1:
        game["over"] = True
        game["result"] = (
            "プレイヤー１が0次元になりました。"
            "プレイヤー２の勝利です！"
        )
        return True

    if empty2:
        game["over"] = True
        game["result"] = (
            "プレイヤー２が0次元になりました。"
            "プレイヤー１の勝利です！"
        )
        return True

    if not game["deck"]:
        game["over"] = True

        dim1 = len(game["fields"][1])
        dim2 = len(game["fields"][2])

        if dim1 > dim2:
            outcome = "プレイヤー１の勝利です！"

        elif dim2 > dim1:
            outcome = "プレイヤー２の勝利です！"

        else:
            outcome = "引き分けです。"

        game["result"] = (
            "山札がなくなりました。\n"
            + "プレイヤー１："
            + str(dim1)
            + "次元\n"
            + "プレイヤー２："
            + str(dim2)
            + "次元\n"
            + outcome
        )

        return True

    return False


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

    if side not in (1, 2):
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

    if not isinstance(extras, list):
        raise InvalidMove(
            "追加カードの指定が不正です。"
        )

    if any(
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

    used_indices = [selected] + extras
    cards = [hand[i] for i in used_indices]
    before = list(game["fields"][side])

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

    used_text = " ＋ ".join(
        "「" + META[card][0] + "」"
        for card in cards
    )

    entry = (
        str(game["turn"])
        + "手目・プレイヤー"
        + str(player)
        + "\n使用カード："
        + used_text
        + direction
        + "\n対象：プレイヤー"
        + str(side)
        + "の場の"
        + target
        + "\n操作結果："
        + detail
        + "\n操作後の場："
        + field_text(after)
    )

    game["fields"][side] = after

    for i in sorted(set(used_indices), reverse=True):
        game["discard"].append(hand.pop(i))

    draw(player, len(set(used_indices)))
    game["history"].insert(0, entry)

    if not check_end():
        game["current"] = 2 if player == 1 else 1
        game["turn"] += 1


def handle(raw):
    try:
        request = json.loads(raw)
        action = request.get("action")

        if action == "reset":
            reset_game(request.get("first_player"))

            return json.dumps(
                {"state": browser_state()},
                ensure_ascii=False
            )

        if action == "play":
            play(request)

            return json.dumps(
                {"state": browser_state()},
                ensure_ascii=False
            )

        raise InvalidMove("不明な操作です。")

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

  let mathReady = false;
  let mathQueue = Promise.resolve();

  /*
   * 画面の横幅・高さに合わせて縮小します。
   * 高さが最小倍率でも収まらない場合は
   * 縦スクロールできます。
   */
  const DESIGN_WIDTH = 1000;
  const MIN_HEIGHT_SCALE = 0.4;
  const MAX_SCALE = 1.2;

  let fitScheduled = false;

  function fitScreen() {
    const game = $("game");

    const viewportWidth =
      document.documentElement.clientWidth ||
      window.innerWidth;

    const viewportHeight =
      document.documentElement.clientHeight ||
      window.innerHeight;

    if (!viewportWidth || !viewportHeight) {
      return;
    }

    game.style.zoom = "1";
    game.style.width = DESIGN_WIDTH + "px";

    const width = Math.max(
      game.offsetWidth,
      game.scrollWidth
    );

    const height = game.offsetHeight;

    if (!width || !height) {
      return;
    }

    const widthScale = viewportWidth / width;
    const heightScale = viewportHeight / height;

    const preferredScale = Math.min(
      MAX_SCALE,
      widthScale,
      heightScale
    );

    const scale = Math.min(
      widthScale,
      Math.max(MIN_HEIGHT_SCALE, preferredScale)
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
      "プレイヤー" +
      state.current +
      "の番です。手札を選んでください。"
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
        "\$" + formula + "\$"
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
          await window.MathJax.typesetPromise(connected);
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

    /*
     * 両方の場を手番のプレイヤー向きにする。
     */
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
      "プレイヤー" + player + "の場"
    );

    const values = state.fields[String(player)];

    title.append(
      create(
        "span",
        "dimension",
        values.length + "次元"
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
          "基底 " + (index + 1),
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
      const status = $("handStatus" + player);
      const options = $("handOptions" + player);

      hand.replaceChildren();

      if (!state) {
        panel.hidden = true;
        continue;
      }

      /*
       * 終了後も手札を隠さない。
       */
      panel.hidden = false;

      const current =
        !state.over &&
        player === state.current;

      status.textContent = state.over
        ? "ゲーム終了"
        : current
          ? "あなたの番です"
          : "相手の番です";

      options.hidden = !current;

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

        if (!current) {
          classes += " inactive-hand";
        }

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

            "手札 " + (index + 1),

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
          "プレイヤー" +
          state.current +
          "の番です。対象の基底を押してください。"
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
            "プレイヤー" +
            state.current +
            "の番です。関数カードを追加選択し、" +
            "対象の基底を押してください。"
          )
        : (
            "プレイヤー" +
            state.current +
            "の番です。対象の場または基底を押してください。"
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
          easing: "ease-in-out",
          fill: "forwards"
        }
      ).finished;

    } catch (error) {
      console.warn(
        "エフェクトを表示できませんでした:",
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
        "プレイヤー" +
        state.current +
        "の番です。先に手札を選んでください。"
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
          "プレイヤー" +
          player +
          "の番です。\n操作できません：" +
          answer.error +
          "\nカードは消費していません。"
        );
        return;
      }

      await animateCard(source, target, player);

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

  function wait(milliseconds) {
    return new Promise(resolve => {
      setTimeout(resolve, milliseconds);
    });
  }

  /*
   * 表と裏を同じ確率で選ぶ。
   * Web Cryptoが使えない場合はMath.randomを使用。
   */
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

  /*
   * コイントス結果を表示し、先攻プレイヤーを返す。
   */
  async function showCoinToss() {
    const firstPlayer = tossCoin();

    const overlay = $("coinOverlay");
    const coin = $("coin");
    const result = $("coinResult");

    coin.textContent = "？";
    result.textContent = "コイントス！";
    overlay.hidden = false;

    const reducedMotion =
      window.matchMedia &&
      window.matchMedia(
        "(prefers-reduced-motion: reduce)"
      ).matches;

    try {
      if (
        !reducedMotion &&
        typeof coin.animate === "function"
      ) {
        try {
          await coin.animate(
            [
              {
                transform: "translateY(0) rotateY(0deg)"
              },
              {
                transform: "translateY(-45px) rotateY(900deg)",
                offset: 0.5
              },
              {
                transform: "translateY(0) rotateY(1800deg)"
              }
            ],
            {
              duration: 1500,
              easing: "ease-in-out"
            }
          ).finished;

        } catch (error) {
          console.warn(
            "コインのアニメーションを表示できませんでした:",
            error
          );
        }

      } else {
        await wait(300);
      }

      const face = firstPlayer === 1 ? "表" : "裏";

      coin.textContent = face;
      result.textContent =
        face + "！\nプレイヤー" +
        firstPlayer + "が先攻です。";

      await wait(1400);

      return firstPlayer;

    } finally {
      overlay.hidden = true;
    }
  }

  async function startGame() {
    if (!ready || busy) {
      return;
    }

    busy = true;
    $("startButton").disabled = true;

    try {
      /*
       * 結果画面を閉じてからコイントス。
       * コイン演出の間はbusyで操作を防ぐ。
       */
      $("resultOverlay").hidden = true;
      $("rulesOverlay").hidden = true;

      const firstPlayer = await showCoinToss();

      /*
       * コイントス結果をそのままPythonへ渡す。
       */
      const answer = callPython({
        action: "reset",
        first_player: firstPlayer
      });

      if (answer.error) {
        throw new Error(answer.error);
      }

      state = answer.state;
      selected = null;
      extras = [];

      $("reverse1").checked = false;
      $("reverse2").checked = false;

      $("startOverlay").hidden = true;
      $("historyPanel").hidden = true;

      $("historyButton").textContent =
        "操作履歴を開く";

      $("historyButton").setAttribute(
        "aria-expanded",
        "false"
      );

      setNotice(
        "コイントスの結果、プレイヤー" +
        firstPlayer +
        "が先攻です。\n" +
        turnMessage()
      );

    } catch (error) {
      $("startOverlay").hidden = false;

      $("startMessage").textContent =
        "開始できませんでした：" +
        error.message;

    } finally {
      busy = false;
      $("startButton").disabled = !ready;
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

    startGame();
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
    startGame
  );

  $("restartButton").addEventListener(
    "click",
    requestRestart
  );

  $("resultRestart").addEventListener(
    "click",
    startGame
  );

  $("resultClose").addEventListener("click", () => {
    /*
     * stateは消さず、結果画面だけを閉じる。
     */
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
        "準備ができました。コイントスして始めてください。";

      setNotice("コイントスして始めてください。");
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
