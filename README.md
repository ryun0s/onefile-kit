# OneFile Kit

ビルド不要の単一HTMLアプリを作るための雛形と、その雛形から作った2つのアプリ。Kiroween 2026 の Skeleton Crew カテゴリ向けのキットです。

[紹介ページを開く](index.html)。ダウンロードしたフォルダでは、ルートの `index.html` をブラウザで開くと3つのファイルを選べます。各ファイルを個別に開いても使えます。スタイル、スクリプト、SVGはすべてHTMLに含まれています。

| ファイル | 使い方 |
| --- | --- |
| [Skeleton](skeleton/skeleton.html) | 新しいアプリの出発点。Settings で明暗テーマやアクセント色を試せます。 |
| [Tiny Habits](apps/tiny-habits/index.html) | New habit に40文字以内の名前を入力します。行の丸を押すと今日の達成を記録し、もう一度押すと取り消せます。ごみ箱は確認後に習慣とその履歴を削除します。 |
| [Focus Garden](apps/focus-garden/index.html) | 15・25・50分から選んで Start session を押します。Pause で一時停止すると、Resume で再開するか、End session で中止できます。 |

Tiny Habits の連続日数は、今日が未記録の間は昨日までの連続記録を表示します。下の表は今日を含む49日分で、ドットの濃さはその日に達成した習慣の数（0、1、2、3件以上）です。

Focus Garden では完了したセッションごとに芽が1つ増えます。その後さらに合計50分集中すると葉が茂り、100分で花が咲きます。進行中のタイマーはタブを閉じても終了予定時刻から復元されます。完了時刻が属する日の合計にセッションの分数が加わります。

## 雛形からアプリを作る

1. `skeleton/skeleton.html` をコピーします。例えば `apps/my-tool/index.html` として保存します。
2. `APP:CONFIG` の `START` と `END` の間で `APP.title`、説明、タブ名、アクセント色、初期データ `initial` を設定します。`key` は他のアプリと重複しない文字列にします。
3. `APP:BODY` に本文のHTMLを、`APP:CSS` に固有のスタイルを置きます。`--surface`、`--ink`、`--accent-ink` などのCSS変数を使うと設定が画面全体に反映されます。
4. `APP:SCRIPT` に操作と描画を書きます。`store.update` に渡す関数で `state.data` を編集すると、自動保存と購読者への通知が走ります。`store.subscribe` は登録時にも呼ばれるので、初期表示と再描画を同じ関数に書けます。

例えば `APP.initial` を `{ count: 0 }` にし、本文に `id="add"` のボタンと `id="count"` の出力を置くと、次の処理で回数を保存・表示できます。

```js
byId('add').addEventListener('click', () => {
  store.update(state => { state.data.count += 1; });
});
store.subscribe(({ data }) => {
  byId('count').textContent = String(data.count);
});
```

空状態には `emptyState({ title, message })` が返す要素を使えます。確認が必要な操作は `await confirmAction({ title, message, confirmLabel })` で選択を受け取り、完了後の短い通知は `toast(message)` で出します。保存形式を変更したときは `APP.restore(savedData)` で読み込み時に変換できます。

データと設定はアプリごとに分けて、開いたブラウザの localStorage に保存します。ローカルファイルでの保存の扱いはブラウザによって異なるので、続きから使うときは同じブラウザで同じ場所のHTMLを開いてください。フッターには開いたファイル名と配布時点のバイト数が表示されます。コピーを編集したら、`id="file-size"` の表示値を `00,000` に戻すと、次に開いたときに概算します。

## Kiroで仕様を使う

このフォルダをKiroのワークスペースとして開きます。[steering](.kiro/steering/) には目的、技術の制約、ファイル配置がまとまっています。[requirements.md](.kiro/specs/onefile-kit/requirements.md) で対象の要件IDを選び、[design.md](.kiro/specs/onefile-kit/design.md) と [DESIGN.md](DESIGN.md) で画面構成や色を確認してください。

例えば「H2に沿って、昨日まで3日連続で達成した習慣を今日チェックしたときの表示を確認して」と依頼すると、対象と期待する振る舞いを指定できます。変更の確認には [tasks.md](.kiro/specs/onefile-kit/tasks.md) を使い、該当するHTMLを開いて要件を満たした項目にチェックを付けます。


---

# OneFile Kit

A template for building build-free, single-file HTML apps, plus two apps built
from that template. A kit for the Kiroween 2026 Skeleton Crew category.

Open the introduction page (linked from the repository). If you downloaded the
folder, open the root `index.html` in a browser to choose between the three
files. Each file also works on its own. Styles, scripts, and SVGs are all
contained in the HTML.

| File | How to use |
| --- | --- |
| Skeleton | The starting point for a new app. Try light/dark themes and accent colors in Settings. |
| Tiny Habits | Enter a habit name (up to 40 characters) under "New habit". Tap the circle on a row to record today's completion; tap again to undo. The trash icon deletes the habit and its history after confirmation. |
| Focus Garden | Choose 15, 25, or 50 minutes and press "Start session". "Pause" pauses; then "Resume" to continue or "End session" to stop. |

Tiny Habits streaks: while today is not yet recorded, the streak shown is the
run up to yesterday. The table below covers 49 days including today; the depth
of each dot shows how many habits were completed that day (0, 1, 2, or 3+).

In Focus Garden, each completed session grows one sprout. After that, every
additional 50 minutes of total focus adds leaves, and at 100 minutes a flower
blooms. A running timer is restored from its scheduled end time even if the tab
is closed. A session's minutes are added to the total of the day on which it
finishes.

## Building an app from the template

1. Copy `skeleton/skeleton.html`, e.g. as `apps/my-tool/index.html`.
2. Between the `APP:CONFIG` `START` and `END` markers, set `APP.title`, the
   description, the tab name, the accent color, and the initial data
   `initial`. `key` must be a string that does not collide with other apps.
3. Put the page HTML in `APP:BODY` and app-specific styles in `APP:CSS`. Using
   CSS variables such as `--surface`, `--ink`, and `--accent-ink` makes
   settings apply across the whole screen.
4. Write behavior and rendering in `APP:SCRIPT`. Pass a function to
   `store.update` to edit `state.data`; saving and notifying subscribers then
   happen automatically. `store.subscribe` is also called on registration, so
   write initial display and re-rendering in the same function.

For example, set `APP.initial` to `{ count: 0 }`, put a button with
`id="add"` and an output with `id="count"` in the body, and add:

```js
byId('add').addEventListener('click', () => {
  store.update(state => { state.data.count += 1; });
});

store.subscribe(({ data }) => {
  byId('count').textContent = String(data.count);
});
```

For an empty state, use the element returned by
`emptyState({ title, message })`. For actions that need confirmation, get the
choice with `await confirmAction({ title, message, confirmLabel })`, and use
`toast(message)` for a short completion notice. If you change the save format,
convert on load in `APP.restore(savedData)`.

Data and settings are stored per app in the browser's localStorage. Handling of
locally saved files differs by browser, so to resume where you left off, open
the same HTML file in the same browser and location. The footer shows the name
of the open file and its byte size at distribution time. If you edit a copy,
reset the `id="file-size"` value to `00,000` and it will be estimated on the
next open.

## Using the specs with Kiro

Open this folder as a Kiro workspace. `steering` (in `.kiro/steering/`)
summarizes the purpose, technical constraints, and file layout. Pick a
requirement ID in `.kiro/specs/.../requirements.md`, and check screen structure
and colors in `design.md` and `DESIGN.md`.

For example, asking "Following H2, check the display when a habit with a
3-day streak up to yesterday is checked today" lets you specify the target and
the expected behavior. Use `tasks.md` to track changes, opening the relevant
HTML and checking off items whose requirements are met.

## License

MIT — see `LICENSE`.
