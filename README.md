<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport"
  content="width=device-width, initial-scale=1">

<title>ナブラ演算子ゲーム 対面対戦</title>

<style>
:root {
  --gold: #ebcf88;
  --light: #fff9eb;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 10px;
  color: var(--light);
  background: #18382c;
  font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Hiragino Kaku Gothic ProN",
    "Yu Gothic",
    sans-serif;
}

main {
  max-width: 1100px;
  margin: auto;
}

h1 {
  margin: 8px 0;
  color: var(--gold);
  text-align: center;
  font-size: clamp(20px, 3vw, 30px);
}

h2 {
  margin: 0 0 8px;
  color: var(--gold);
  font-size: 19px;
}

button {
  font: inherit;
  cursor: pointer;
  touch-action: manipulation;
}

button:disabled {
  opacity: 0.5;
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

.panel {
  margin: 8px 0;
  padding: 10px;
  border: 1px solid #91aa99;
  border-radius: 12px;
  background: #102a22;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 8px;
}

.control {
  min-height: 42px;
  padding: 7px 12px;
  border: 1px solid var(--gold);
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
  min-height: 42px;
  padding: 8px;
  color: #ffe3a0;
  text-align: center;
  white-space: pre-wrap;
  line-height: 1.5;
}

.rotated {
  transform: rotate(180deg);
}

.player-area {
  margin: 8px 0;
  padding: 10px;
  border: 2px solid #9dc4a8;
  border-radius: 14px;
  background: #28513f;
}

.player-area.player-two {
  border-color: #d79a85;
  background: #563d39;
}

.area-head {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
}

.dimension {
  display: inline-block;
  margin-left: 7px;
  padding: 3px 8px;
  border: 1px solid #ffffff88;
  border-radius: 99px;
  font-size: 13px;
}

.cards {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
  min-height: 85px;
}

.hand-cards {
  flex-wrap: nowrap;
  justify-content: flex-start;
  overflow-x: auto;
  padding: 7px 4px 12px;
}

.card {
  display: grid;
  grid-template-rows: 18px minmax(55px, 1fr) 18px;
  align-items: center;
  justify-items: center;
  flex: 0 0 auto;
  width: 106px;
  min-height: 124px;
  padding: 6px;
  border: 3px solid #c6a56b;
  border-radius: 10px;
  background: #fffaf0;
  color: #253042;
  box-shadow: 0 4px 0 #7a6246;
  text-align: center;
}

.basis-card {
  width: 120px;
  min-height: 130px;
  border-color: #94b89c;
}

.player-two .basis-card {
  border-color: #d3978b;
  background: #fff1eb;
}

.card.selected {
  outline: 4px solid #ffe58b;
  transform: translateY(-4px);
}

.card.extra {
  outline: 4px solid #8ff0b8;
  transform: translateY(-4px);
}

.card-top,
.card-bottom {
  width: 100%;
  font-size: 11px;
  font-weight: bold;
}

.card-top {
  text-align: left;
}

.card-bottom {
  text-align: right;
}

.card-symbol {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  min-width: 0;
  max-height: 85px;
  overflow: auto;
  font-size: 19px;
}

.card-symbol mjx-container {
  margin: 0 auto !important;
}

.card.limit .card-symbol {
  font-size: 14px;
}

.empty {
  display: grid;
  place-items: center;
  width: 100%;
  min-height: 75px;
  border: 1px dashed #ffffff88;
  border-radius: 8px;
}

.hand-options {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 10px;
  margin-top: 10px;
}

.hand-options label {
  padding: 7px;
}

.peek-area {
  text-align: center;
}

.peek-button {
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
}

.peek-button:active {
  background: #597743;
}

.history {
  max-height: 260px;
  overflow: auto;
  text-align: left;
}

.history-entry {
  margin: 8px 0;
  padding: 9px;
  border-left: 3px solid var(--gold);
  background: #ffffff10;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  line-height: 1.5;
}

.overlay {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: grid;
  place-items: center;
  padding: 15px;
  background: #07150df2;
}

.dialog {
  width: min(100%, 600px);
  max-height: 92vh;
  overflow: auto;
  padding: 20px;
  border: 3px solid var(--gold);
  border-radius: 16px;
  background: #173729;
  box-shadow: 0 0 30px #e9c77955;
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
  overflow-wrap: anywhere;
}

.flying-card {
  position: fixed !important;
  z-index: 200;
  pointer-events: none;
  margin: 0 !important;
}

@media (max-width: 650px) {
  .card {
    width: 86px;
    min-height: 110px;
  }

  .basis-card {
    width: 100px;
  }

  .card-symbol {
    font-size: 16px;
  }

  .card.limit .card-symbol {
    font-size: 12px;
  }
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

<main>
  <h1>∇ ナブラ演算子ゲーム（対面対戦）</h1>

  <!-- プレイヤー２の手札 -->
  <section id="handPanel2" class="panel rotated" hidden>
    <h2>プレイヤー２の手札</h2>

    <div id="hand2" class="cards hand-cards"></div>

    <div id="handOptions2" class="hand-options">
      <label>
        <input id="reverse2" type="checkbox">
        関数÷基底
      </label>

      <button id="cancel2" class="control">
        選択解除
      </button>
    </div>

    <div id="peekArea2" class="peek-area" hidden>
      <button id="peek2" class="control peek-button">
        押している間だけ手札を見る
      </button>
    </div>
  </section>

  <!-- プレイヤー２の場 -->
  <section id="field2"
    class="player-area player-two">
  </section>

  <!-- 説明・操作ボタンは２つの場の中央 -->
  <section class="panel center-panel">
    <div id="notice"
      class="notice"
      role="status"
      aria-live="polite">
      起動しています…
    </div>

    <div class="toolbar">
      <button id="rulesButton" class="control">
        遊び方
      </button>

      <button id="historyButton"
        class="control"
        aria-expanded="false"
        aria-controls="historyPanel">
        操作履歴を開く
      </button>

      <button id="restartButton" class="control danger">
        最初から
      </button>
    </div>

    <div id="historyPanel" hidden>
      <h2 style="margin-top:12px">操作履歴</h2>
      <div id="history" class="history">
        まだ操作はありません。
      </div>
    </div>
  </section>

  <!-- プレイヤー１の場 -->
  <section id="field1" class="player-area"></section>

  <!-- プレイヤー１の手札 -->
  <section id="handPanel1" class="panel" hidden>
    <h2>プレイヤー１の手札</h2>

    <div id="hand1" class="cards hand-cards"></div>

    <div id="handOptions1" class="hand-options">
      <label>
        <input id="reverse1" type="checkbox">
        関数÷基底
      </label>

      <button id="cancel1" class="control">
        選択解除
      </button>
    </div>

    <div id="peekArea1" class="peek-area" hidden>
      <button id="peek1" class="control peek-button">
        押している間だけ手札を見る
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
    <h2 id="startTitle">
      ∇ ナブラ演算子ゲーム<br>対面対戦
    </h2>

    <p>
      １台のiPadを挟み、向かい合って遊びます。
    </p>

    <p id="startMessage"
      class="dialog-message"
      role="status">
      ゲームの準備をしています…
    </p>

    <div class="toolbar">
      <button id="startButton" class="control" disabled>
        ゲームを始める
      </button>

      <button id="startRulesButton" class="control">
        遊び方
      </button>
    </div>
  </div>
</div>

<!-- ターン交代画面 -->
<div id="turnOverlay"
  class="overlay"
  hidden
  role="dialog"
  aria-modal="true"
  aria-labelledby="turnTitle">

  <div id="turnDialog" class="dialog">
    <h2 id="turnTitle"></h2>

    <p>
      相手が画面を見ていないことを確認してから、
      ボタンを押してください。
    </p>

    <button id="revealButton" class="control">
      手札を見る
    </button>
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
        両者の場は、1・x・x²の３つの基底から始まります。
        先攻はランダムです。
      </li>

      <li>
        交代画面で「手札を見る」を押すと、
        手番のプレイヤーの手札が表示されます。
      </li>

      <li>
        相手の手番中は、自分側のボタンを
        押している間だけ自分の手札を確認できます。
        指を離すと隠れます。
      </li>

      <li>
        両方の場は、手番のプレイヤーから
        読める向きに切り替わります。
      </li>

      <li>
        手札を選び、対象の場または基底を押します。
        関数カード・∇・△は「この場に実行」を押します。
      </li>

      <li>
        d/dx・∫は同種カードを追加選択できます。
        ×・÷は使う関数カードを追加選択します。
      </li>

      <li>
        関数を基底で割る場合は
        「関数÷基底」にチェックを入れます。
      </li>

      <li>
        演算で０になった基底、発散した基底、
        同じ場の別の基底と定数倍の関係になった基底は消えます。
      </li>

      <li>
        先に相手を０次元にすると勝利です。
        山札が尽きた場合は場の次元を比較します。
        同じ次元の場合は、この版では引き分けです。
      </li>
    </ol>

    <p>
      計算結果を確認できない操作や未対応の操作は、
      カードを消費せずに拒否します。
      カード枚数は仮設定です。
    </p>

    <button id="closeRules" class="control">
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

    <p id="resultMessage" style="white-space:pre-wrap"></p>

    <div class="toolbar">
      <button id="resultClose" class="control">
        盤面を見る
      </button>

      <button id="resultRestart" class="control">
        もう一度
      </button>
    </div>
  </div>
</div>

<!-- Pyodideで実行するゲーム処理 -->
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

# 説明書に枚数の記載がないため仮設定。
# 逆関数カードは含まない。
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


def card_label(card_id):
    return META[card_id][0]


def card_kind(card_id):
    return META[card_id][1]


def card_data(card_id):
    return {
        "id": card_id,
        "label": card_label(card_id),
        "kind": card_kind(card_id)
    }


def expr_text(value):
    """
    操作履歴用の文字表示。
    sin(x) → sin x
    cos(x) → cos x
    """
    result = str(value).replace("**", "^")

    return re.sub(
        r"\b(sin|cos)$x$",
        lambda match: match.group(1) + " x",
        result
    )


def expr_latex(value):
    """
    場の基底用の表示。

    負の整数乗をできるだけ分数にまとめる。
    この変換は表示用であり、場の計算値は変更しない。
    """
    display_value = sp.together(value)

    return sp.latex(
        display_value,
        fold_func_brackets=True
    )


def player_name(player):
    return "プレイヤー" + str(player)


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
    0と、既存の基底の定数倍と確認できるものを除く。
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
    """
    実数の定義域を確認できない式は、
    この試作版では拒否する。
    """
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
                if sp.simplify(left - right) != 0:
                    raise InvalidMove(
                        "左右の極限が一致しません。"
                    )

            return finite_limit(right)

        point = (
            -sp.oo
            if card_id == "limMinus"
            else sp.oo
        )

        value = sp.limit(
            expr,
            x,
            point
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


def transform(
    card_id,
    before,
    index,
    extra_ids=(),
    reverse=False
):
    category = card_kind(card_id)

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
                card_label(card_id)
                + "を基底として追加"
            )

        order = (
            2
            if card_id == "triangle"
            else 1
        )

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
                # 積分定数は0として扱う。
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
            card_kind(extra) != "function"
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

            # この試作版では約分後の式で定義域を判定。
            changed = sp.cancel(
                numerator / divisor
            )

    else:
        if extra_ids:
            raise InvalidMove(
                "この演算子は１枚だけ使えます。"
            )

        if card_id.startswith("lim"):
            changed = take_limit(
                original,
                card_id
            )

            if changed is None:
                after = clean_field(
                    before[:index]
                    + before[index + 1:]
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


def make_deck():
    deck = [
        card_id
        for card_id, amount in COPIES.items()
        for _ in range(amount)
    ]

    random.shuffle(deck)
    return deck


def draw(player, amount):
    for _ in range(amount):
        if not game["deck"]:
            break

        game["hands"][player].append(
            game["deck"].pop()
        )


def spend(player, indices):
    unique = set(indices)

    for index in sorted(unique, reverse=True):
        used_card = game["hands"][player].pop(index)
        game["discard"].append(used_card)

    draw(player, len(unique))


def reset_game():
    global game

    game = {
        "deck": make_deck(),
        "discard": [],

        "hands": {
            1: [],
            2: []
        },

        "fields": {
            1: [sp.Integer(1), x, x**2],
            2: [sp.Integer(1), x, x**2]
        },

        "current": random.choice([1, 2]),
        "turn": 1,
        "over": False,
        "result": "",
        "history": []
    }

    draw(1, 7)
    draw(2, 7)


def browser_state():
    current = game["current"]

    return {
        "current": current,
        "turn": game["turn"],
        "over": game["over"],
        "result": game["result"],

        "hand": [
            card_data(card_id)
            for card_id in game["hands"][current]
        ] if not game["over"] else [],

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
            "プレイヤー１："
            + str(dim1)
            + "次元\n"
            "プレイヤー２："
            + str(dim2)
            + "次元\n"
            + outcome
        )

        return True

    return False


def validate_selection(hand, selected, extras):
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

    if len(extras) != len(set(extras)):
        raise InvalidMove(
            "同じカードは複数回選べません。"
        )

    if selected in extras:
        raise InvalidMove(
            "選択が重複しています。"
        )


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
    validate_selection(hand, selected, extras)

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
        else (
            "基底「"
            + expr_text(before[index])
            + "」"
        )
    )

    direction = (
        "（関数÷基底）"
        if cards[0] == "divide" and reverse
        else ""
    )

    used_text = " ＋ ".join(
        "「" + card_label(card_id) + "」"
        for card_id in cards
    )

    entry = (
        str(game["turn"])
        + "手目・"
        + player_name(player)
        + "\n使用カード："
        + used_text
        + direction
        + "\n対象："
        + player_name(side)
        + "の場の"
        + target
        + "\n操作結果："
        + detail
        + "\n操作後の場："
        + field_text(after)
    )

    game["fields"][side] = after
    spend(player, used_indices)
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
            reset_game()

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

        if action == "peek":
            if game is None or game["over"]:
                raise InvalidMove(
                    "手札を確認できません。"
                )

            player = request.get("player")

            if player not in (1, 2):
                raise InvalidMove(
                    "プレイヤーの指定が不正です。"
                )

            if player == game["current"]:
                raise InvalidMove(
                    "手番のプレイヤーは通常の手札を確認してください。"
                )

            return json.dumps(
                {
                    "hand": [
                        card_data(card_id)
                        for card_id in game["hands"][player]
                    ]
                },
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

  let pyodide = null;
  let pythonHandle = null;
  let ready = false;

  let state = null;
  let selected = null;
  let extras = [];
  let revealed = false;
  let busy = false;

  let mathReady = false;
  let mathQueue = Promise.resolve();

  let peekPlayer = null;
  let peekHand = null;
  let activePointer = null;

  function setNotice(message) {
    $("notice").textContent = message;
  }

  function create(tag, className = "", text = "") {
    const element = document.createElement(tag);

    element.className = className;
    element.textContent = text;

    return element;
  }

  function createButton(className, text, action) {
    const button = create(
      "button",
      className,
      text
    );

    button.type = "button";

    button.disabled =
      busy ||
      !state ||
      state.over ||
      !revealed;

    button.addEventListener("click", action);

    return button;
  }

  function createCard(
    top,
    formula,
    bottom,
    className,
    action,
    disabled = false
  ) {
    const button = createButton(
      "card " + className,
      "",
      action
    );

    if (disabled) {
      button.disabled = true;
    }

    button.append(
      create("span", "card-top", top),

      create(
        "span",
        "card-symbol",
        "\$" + formula + "\$"
      ),

      create("span", "card-bottom", bottom)
    );

    return button;
  }

  function typesetCards() {
    if (!mathReady) return;

    const symbols = Array.from(
      document.querySelectorAll(".card-symbol")
    );

    mathQueue = mathQueue
      .catch(() => {})
      .then(async () => {
        const connected = symbols.filter(
          symbol => symbol.isConnected
        );

        if (connected.length) {
          await window.MathJax.typesetPromise(
            connected
          );
        }
      })
      .catch(error => {
        console.warn(
          "数式表示エラー:",
          error
        );
      });
  }

  function renderField(player) {
    const field = $("field" + player);
    field.replaceChildren();

    // 両方の場を現在の手番から読める向きにする。
    field.classList.toggle(
      "rotated",
      Boolean(state && state.current === 2)
    );

    if (!state) {
      field.appendChild(
        create("div", "empty", "準備中")
      );

      return;
    }

    const head = create("div", "area-head");

    const title = create(
      "h2",
      "",
      "プレイヤー" + player + "の場"
    );

    title.appendChild(
      create(
        "span",
        "dimension",
        state.fields[String(player)].length + "次元"
      )
    );

    const whole = createButton(
      "control",
      "この場に実行",
      () => play(player, null)
    );

    head.append(title, whole);

    const cards = create("div", "cards");
    const values = state.fields[String(player)];

    if (!values.length) {
      cards.appendChild(
        create("div", "empty", "基底なし")
      );
    }

    values.forEach((formula, index) => {
      cards.appendChild(
        createCard(
          "基底",
          formula,
          "基底 " + (index + 1),
          "basis-card",
          () => play(player, index)
        )
      );
    });

    field.append(head, cards);
  }

  function renderHands() {
    for (const player of [1, 2]) {
      const panel = $("handPanel" + player);
      const hand = $("hand" + player);
      const options = $("handOptions" + player);
      const peekArea = $("peekArea" + player);
      const peekButton = $("peek" + player);

      hand.replaceChildren();

      if (!state || state.over || !revealed) {
        panel.hidden = true;
        continue;
      }

      panel.hidden = false;

      const isCurrent = player === state.current;

      options.hidden = !isCurrent;
      peekArea.hidden = isCurrent;
      peekButton.disabled = busy;

      if (isCurrent) {
        state.hand.forEach((item, index) => {
          let styles = "";

          if (item.id.startsWith("lim")) {
            styles += " limit";
          }

          if (selected === index) {
            styles += " selected";
          }

          if (extras.includes(index)) {
            styles += " extra";
          }

          hand.appendChild(
            createCard(
              item.kind === "function"
                ? "関数"
                : "演算子",

              cardMath[item.id] || item.label,

              "手札 " + (index + 1),

              styles,

              () => choose(index)
            )
          );
        });

      } else if (
        peekPlayer === player &&
        peekHand !== null
      ) {
        peekHand.forEach((item, index) => {
          let styles = "";

          if (item.id.startsWith("lim")) {
            styles += " limit";
          }

          hand.appendChild(
            createCard(
              item.kind === "function"
                ? "関数"
                : "演算子",

              cardMath[item.id] || item.label,

              "手札 " + (index + 1),

              styles,

              () => {},

              true
            )
          );
        });

      } else {
        hand.appendChild(
          create(
            "div",
            "empty",
            "手札は隠されています"
          )
        );
      }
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
      history.appendChild(
        create(
          "div",
          "history-entry",
          entry
        )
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

    if (state) {
      $("restartButton").disabled = busy;
      $("rulesButton").disabled = busy;
      $("cancel1").disabled = busy;
      $("cancel2").disabled = busy;
    }

    typesetCards();
  }

  function choose(index) {
    if (
      busy ||
      !state ||
      state.over ||
      !revealed
    ) {
      return;
    }

    clearPeek(false);

    const item = state.hand[index];

    if (selected === index) {
      selected = null;
      extras = [];

      setNotice("選択を解除しました。");
      render();
      return;
    }

    if (selected !== null) {
      const primary = state.hand[selected];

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

        setNotice("対象の基底を押してください。");
        render();
        return;
      }
    }

    selected = index;
    extras = [];

    if (item.kind === "combine") {
      setNotice(
        "使う関数カードを追加選択し、対象の基底を押してください。"
      );

    } else {
      setNotice(
        "対象の場または基底を押してください。"
      );
    }

    render();
  }

  function callPython(request) {
    const result = pythonHandle(
      JSON.stringify(request)
    );

    return JSON.parse(result);
  }

  function clearPeek(redraw = true) {
    const hadPeek =
      peekPlayer !== null ||
      peekHand !== null ||
      activePointer !== null;

    peekPlayer = null;
    peekHand = null;
    activePointer = null;

    if (redraw && hadPeek) {
      render();
    }
  }

  function startPeek(player, event) {
    if (
      busy ||
      !state ||
      state.over ||
      !revealed ||
      player === state.current ||
      activePointer !== null
    ) {
      return;
    }

    event.preventDefault();

    activePointer = event.pointerId;
    peekPlayer = player;

    try {
      event.currentTarget.setPointerCapture(
        event.pointerId
      );
    } catch (_) {
      // window側の終了イベントでも手札を隠す。
    }

    try {
      const answer = callPython({
        action: "peek",
        player
      });

      if (answer.error) {
        clearPeek(false);
        setNotice(answer.error);
        render();
        return;
      }

      peekHand = answer.hand;
      render();

    } catch (error) {
      clearPeek(false);

      setNotice(
        "手札を確認できませんでした：" +
        error.message
      );

      render();
    }
  }

  function endPeek(event) {
    if (
      activePointer !== null &&
      (
        event === undefined ||
        event.pointerId === activePointer
      )
    ) {
      clearPeek();
    }
  }

  function showTurnScreen() {
    if (!state || state.over) return;

    clearPeek(false);

    revealed = false;
    selected = null;
    extras = [];

    $("reverse1").checked = false;
    $("reverse2").checked = false;

    $("turnTitle").textContent =
      "プレイヤー" +
      state.current +
      "の番です";

    $("turnDialog").classList.toggle(
      "rotated",
      state.current === 2
    );

    $("turnOverlay").hidden = false;

    setNotice("手札は隠されています。");
    render();
  }

  async function animateCard(source, target) {
    if (!source || !target) return;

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

    copy.classList.remove(
      "selected",
      "extra"
    );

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

    const rotation = state.current === 2
      ? "rotate(180deg)"
      : "rotate(0deg)";

    try {
      if (typeof copy.animate !== "function") {
        return;
      }

      const animation = copy.animate(
        [
          {
            transform:
              `translate(0, 0) ${rotation} scale(1)`,
            opacity: 1
          },

          {
            transform:
              `translate(${dx}px, ${dy}px) ${rotation} scale(0.7)`,
            opacity: 0.35
          }
        ],

        {
          duration: 500,
          easing: "ease-in-out",
          fill: "forwards"
        }
      );

      await animation.finished;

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
    if (
      busy ||
      !state ||
      state.over ||
      !revealed
    ) {
      return;
    }

    if (selected === null) {
      setNotice("先に手札を選んでください。");
      return;
    }

    const player = state.current;

    clearPeek(false);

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
          "操作できません：" +
          answer.error +
          "\nカードは消費していません。"
        );

        return;
      }

      // 成功時のみ、主に選択したカードを飛ばす。
      await animateCard(source, target);

      state = answer.state;
      selected = null;
      extras = [];
      revealed = false;

      if (state.over) {
        render();
        setNotice(state.result);

        $("resultMessage").textContent =
          state.result;

        $("resultOverlay").hidden = false;

      } else {
        showTurnScreen();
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

  async function startGame() {
    if (!ready || busy) return;

    clearPeek(false);

    busy = true;
    $("startButton").disabled = true;

    $("startMessage").textContent =
      "新しいゲームを準備しています…";

    try {
      const answer = callPython({
        action: "reset"
      });

      if (answer.error) {
        throw new Error(answer.error);
      }

      state = answer.state;
      selected = null;
      extras = [];
      revealed = false;

      $("startOverlay").hidden = true;
      $("resultOverlay").hidden = true;
      $("rulesOverlay").hidden = true;
      $("historyPanel").hidden = true;

      $("historyButton").textContent =
        "操作履歴を開く";

      $("historyButton").setAttribute(
        "aria-expanded",
        "false"
      );

      showTurnScreen();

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
    if (busy) return;

    clearPeek();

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
    if (busy || !revealed) return;

    clearPeek(false);
    selected = null;
    extras = [];

    setNotice("選択を解除しました。");
    render();
  }

  $("revealButton").addEventListener(
    "click",
    () => {
      if (!state || busy || state.over) return;

      revealed = true;
      $("turnOverlay").hidden = true;

      setNotice(
        "プレイヤー" +
        state.current +
        "の番です。手札を選んでください。"
      );

      render();
    }
  );

  $("cancel1").addEventListener(
    "click",
    clearSelection
  );

  $("cancel2").addEventListener(
    "click",
    clearSelection
  );

  for (const player of [1, 2]) {
    const button = $("peek" + player);

    button.addEventListener(
      "pointerdown",
      event => startPeek(player, event)
    );

    button.addEventListener(
      "pointerup",
      endPeek
    );

    button.addEventListener(
      "pointercancel",
      endPeek
    );

    button.addEventListener(
      "lostpointercapture",
      endPeek
    );

    button.addEventListener(
      "contextmenu",
      event => event.preventDefault()
    );
  }

  window.addEventListener(
    "pointerup",
    endPeek
  );

  window.addEventListener(
    "pointercancel",
    endPeek
  );

  window.addEventListener(
    "blur",
    () => clearPeek()
  );

  document.addEventListener(
    "visibilitychange",
    () => {
      if (document.hidden) {
        clearPeek();
      }
    }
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

  $("resultClose").addEventListener(
    "click",
    () => {
      $("resultOverlay").hidden = true;
    }
  );

  $("historyButton").addEventListener(
    "click",
    () => {
      clearPeek(false);

      const panel = $("historyPanel");
      panel.hidden = !panel.hidden;

      $("historyButton").textContent =
        panel.hidden
          ? "操作履歴を開く"
          : "操作履歴を閉じる";

      $("historyButton").setAttribute(
        "aria-expanded",
        String(!panel.hidden)
      );

      render();
    }
  );

  function openRules() {
    clearPeek();
    $("rulesOverlay").hidden = false;
  }

  $("rulesButton").addEventListener(
    "click",
    openRules
  );

  $("startRulesButton").addEventListener(
    "click",
    openRules
  );

  $("closeRules").addEventListener(
    "click",
    () => {
      $("rulesOverlay").hidden = true;
    }
  );

  function loadScript(url, timeoutMs = 30000) {
    return new Promise((resolve, reject) => {
      const script = document.createElement("script");
      let finished = false;

      const timer = setTimeout(() => {
        if (finished) return;

        finished = true;
        script.remove();

        reject(
          new Error(
            "ファイルの読み込みがタイムアウトしました。"
          )
        );
      }, timeoutMs);

      script.onload = () => {
        if (finished) return;

        finished = true;
        clearTimeout(timer);
        resolve();
      };

      script.onerror = () => {
        if (finished) return;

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

      setNotice(
        "数式表示を読み込んでいます…"
      );

      await loadScript(
        "https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"
      );

      if (
        !window.MathJax ||
        !window.MathJax.startup ||
        !window.MathJax.startup.promise
      ) {
        throw new Error(
          "数式表示を開始できませんでした。"
        );
      }

      await window.MathJax.startup.promise;
      mathReady = true;

      $("startMessage").textContent =
        "計算環境を読み込んでいます…";

      setNotice(
        "計算環境を読み込んでいます…"
      );

      await loadScript(
        "https://cdn.jsdelivr.net/pyodide/v0.27.4/full/pyodide.js"
      );

      if (
        typeof window.loadPyodide !== "function"
      ) {
        throw new Error(
          "Pyodideを開始できませんでした。"
        );
      }

      pyodide = await window.loadPyodide({
        indexURL:
          "https://cdn.jsdelivr.net/pyodide/v0.27.4/full/"
      });

      $("startMessage").textContent =
        "数学ライブラリを読み込んでいます…";

      setNotice(
        "数学ライブラリを読み込んでいます…"
      );

      try {
        await pyodide.loadPackage("sympy");

      } catch (firstError) {
        $("startMessage").textContent =
          "別の方法で数学ライブラリを読み込んでいます…";

        await pyodide.loadPackage("micropip");

        await pyodide.runPythonAsync(
          "import micropip; " +
          "await micropip.install('sympy')"
        );
      }

      $("startMessage").textContent =
        "ゲームのルールを準備しています…";

      await pyodide.runPythonAsync(
        $("pythonSource").textContent
      );

      pythonHandle = pyodide.globals.get("handle");

      ready = true;
      $("startButton").disabled = false;

      $("startMessage").textContent =
        "準備ができました。ゲームを始めてください。";

      setNotice("ゲームを始めてください。");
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
