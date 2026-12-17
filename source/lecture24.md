---
var:
  header-title: "2026-2I プログラミング1 第24回 講義資料"
  header-date: "2026年12月18日（金）2時限"
---

# 第24回 2I-プログラミング1

## 連絡事項


- 次回の授業は、**小テスト❽** を実施します

## 課題07 (自由作品) の詳細

現在までの **<u>Pythonプログラミングに関する学び (9カ月弱) の集大成</u>** として、**何らかのPythonアプリ**(自由作品) を作成し、そのプログラムを **GitHub で公開**するとともに、[課題06](lecture18.html#課題06-ポートフォリオ制作) として作成した**「ポートフォリオ」に掲載**してください。

::: {.balloon .char-01 .face-05 .tone-blue}
制作にあたっては、以下も参考にしてください。

- 参考 [2025-2I作品](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQCWtXC_DacTRrgRoVYpkQc9Afybb6NW2QRzOZFI_uQIsKs?e=BTKSVo) (学内のみ OneDrive)
- 参考 [2024-2I作品](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQBnEzJz4xhdSbOuo4GkHFlFAQYYsE6f8f3zQmhy6hBreHc?e=RpLEUv) (学内のみ OneDrive)
- アイデアの参考 [Unity 1-Week GAME](https://unityroom.com/unity1weeks)
:::

- **_提出物・提出先_** : 作品の **GitHub リポジトリのURL** (≠ポートフォリオURL) を Teams に提出してください。
  - なお、ポートフォリオに作品が掲載されているかは [2026-PG1-課題06の作品共有](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQDC6QyXroEtTqpZ6Iz8GdDQAXyHAs3t6JGkZQvUPfEy4VA?e=CxhF07) から確認します。もし、URLが変更されている場合は Teams のチャットで連絡をください。
- **_提出期限_** : **2027年01月07日 (木) 12時**
  - 上記の期日以降に採点します。課題の採点後は、修正版の再提出・追提出があっても原則として再評価はしません (＝採点がフィードバックされるまでは <u>リンク先の内容</u> を更新して問題ありません)。
  - 提出遅れは、大幅な減点となります。また、上記期限から168時間が経過しても Teams にリンクが未提出の場合は「0点」で確定します。以降の提出は受け付けません。
  - 取組みの目安となる時間: **10時間以上**。
  - 本科目には中間試験や期末試験などの筆記試験がありません。それらの試験勉強時間の代替として本課題に取り組んでください。
- **_評価_** : GitHubリポジトリの `README.md` の内容を 50%、プログラム (プロジェクト構成) を 50%の割合で、**合計10点満点** で評価します。**7.6点** を標準とします。
- 提出された課題 (作品) は **知能情報コースの学生と教員に公開** します。

### 注意 1

`README.md` には、必ず次の内容を含めてください。記載漏れがある場合は大幅減点となります。なお、細かな書式や構成については自由です。

- **制作時期** として「2026年12月～2027年1月」のような情報を明記してください。日付の表記形式は自由です (例えば「2026/12」や「December 2026」などでもOKです)。この制作時期の情報をもとに、本科目の「課題07」として制作された作品であることを識別します。
- 作品 (アプリ) の「**タイトル**」と「**説明文章**」を記載してください。説明文章は、最低でも **400文字以上** を記載してください。なお、説明文に「課題07」のような授業内での課題名称を記載する必要はありません。
- **6枚以上のスクリーンショット**を掲載してください。スクリーンショットの代わりに **動画を掲載しても構いません**。ただし、ブラウザから GitHub のリポジトリにアップロードできるファイルのサイズは 25 MiB 以下に制限されているので注意してください。必要に応じて、YouTube などに動画をアップロードし、その動画へのリンクを掲載してください。
- `README.md` の Markdown が **適切にレンダリングされていること** を、必ず GitHub 上で自分の目で確認してください。
  - `## 制作時期` や `**使用ライブラリ**`のように、Markdown の書式が適切にレンダリングされず、そのまま表示されている箇所があれば、提出前の確認が不十分であると判断し、大幅減点します。
- `README.md` やプログラム内に、**生成AIからユーザに向けたメッセージや指示がそのまま残っている場合** も大幅減点します。
  - 例：「必要に応じて、プロジェクト名やURLを書き換えてください。」
  - 例：「このセクションは、実際の実装内容に合わせて修正してください。」
  - 例：「ここは、あなたの環境に合わせて変更してください。」
- 生成AIの活用状況 について記載してください。企画・設計、プログラムの実装、デバッグ・動作検証、ドキュメント作成などの開発工程において、**どの工程で、どのように生成AIを活用したのか** (**逆に言えば、自分自身が担ったのはどの部分なのか**) を具体的に説明してください。生成AIに任せた作業の範囲や、自分自身で行った工夫・判断などが明確に読み取れるように記載してください。
  - これは、就職活動などで作品をポートフォリオとして提示する際に、第三者が作品の完成度だけでなく、制作者自身の知識・技術・判断力や、生成AIを活用する能力についても適切に評価できるようにするためです。

### 注意 2

Python プロジェクト は、次の事項に注意して構成してください。

- フォルダ名やファイル名には日本語を使用せず、原則として半角英数字、アンダースコア、ハイフンを使用してください。
- **ここまでに学んだ「ファイルの分割」や「クラス」を十分に活用してください**。プログラムの規模や機能に応じて適切にファイルやクラスを分割し、保守性や可読性の高い構成にしてください。
- プロジェクトのルートに `README.md` と `requirements.txt` を配置してください。
  - `requirements.txt` には、アプリの実行に必要な外部ライブラリとそのバージョンを記載してください。作成方法については、以下のコラムを参考にしてください。
- 他の環境でもアプリを実行できるように、ファイルの参照に自分の PC 環境に依存する「絶対パス」を使用しないでください。
- `.venv` や `__pycache__`などの仮想環境や自動生成されるファイル・フォルダが Git の管理対象に含まれないように、適切に `.gitignore` を設定してください。
  - `.gitignore` については [第16回講義](lecture16.html#アリス役のステップ-2) や生成AIを参考にしてください。

::: {.balloon .char-01 .face-05 .tone-blue}
その他、**APIキーやパスワードなどの機密情報をプログラムに直接記述**したり、それらの情報を含む `.env` などのファイルを GitHub にアップロードしたりしないように注意してください。
:::

::: {.note .type-tips}
**requirements.txt の作成**

**現在の Python 環境** (仮想環境を有効化している場合は、その仮想環境) にインストールされているライブラリの一覧を `requirements.txt` として出力するには、以下のコマンドを使用します。ファイル名は `requirements.txt` である必要はありませんが、慣習的にこの名前が用いられます。

```
pip freeze > requirements.txt
```

このコマンドは、現在の Python 環境にインストールされているライブラリの名前とバージョンをリストアップし、その結果を `requirements.txt` に書き出します。このファイルは、<span class="masked">既存のプロジェクトを他のPCに移行</span> する場合や、<span class="masked">同じライブラリ構成の Python 環境を他の開発者と共有</span> する場合に役立ちます。

なお、`pip freeze` は、プロジェクトで実際に使用しているかどうかにかかわらず、現在の Python 環境にインストールされているライブラリを列挙します。そのため、プロジェクトごとに仮想環境を作成し、必要なライブラリのみをインストールしておくことが望ましいです。
:::


:::prompts

- 学校で「Pythonアプリを開発し、それを GitHub にプッシュし、リポジトリのURLを提出せよ」という課題がでました。そのなかに「プロジェクトのルートに `README.md` を配置してください。」という指示がありました。この指示の意味や意図を、Python学習9ヶ月目の私に詳しく解説してください。
- 学校で「Pythonアプリを開発し、それを GitHub にプッシュし、リポジトリのURLを提出せよ」という課題がでました。そのなかに「プロジェクトのルートに `requirements.txt` を配置してください。」という指示がありました。この指示の意味や意図を、Python学習9ヶ月目の私に詳しく解説してください。
- 学校で「Pythonアプリを開発し、それを GitHub にプッシュし、リポジトリのURLを提出せよ」という課題がでました。そのなかに「GitHub にプッシュするとき `.venv` や `__pycache__` などが含まれないように、適切に `.gitignore` を設定してください。」という指示がありました。この指示の意味や意図を、Python学習9ヶ月目の私に詳しく解説してください。
- GitHub リポジトリのトップにブラウザでアクセスしたときに表示される `README.md` のなかに、画像を掲載したいです。どのようにすればよいですか。
:::

### Q&A

その他、不明点があれば **TeamsChat** で相談・確認をしてください。

- **Q**: フリー素材を使ってアプリを作成しようと考えています。しかし、プロジェクトに使用した「フリー素材」を GitHubリポジトリにアップするとフリー素材の「利用規約」で禁止されている「再配布」に該当してしまうかもしれません。どうしたらよいですか。
  - **A**: 画像や音楽などのデータについては、必ずしも GitHub にアップする必要はありません。[第16回講義](lecture16.html#アリス役のステップ-2) でも紹介しているように `.gitignore` で、それらのデータをGit管理から除外してください。
- **Q**: Jupyter / GoogleColab のノートブック環境で動作するPythonプログラムでもよいですか。
  - **A**: 問題ありません。
- **Q**: Python以外の言語で開発したアプリでもよいですか。
  - **A**: 今回は「**不可**」です。
- **Q**: 前回講義や、今回/次回講義のなかで作成したゲームアプリを改良した作品でもよいですか。
  - **A**: 問題ありません。

## 定着確認

次回、**第25回講義** では、オブジェクト指向プログラミング関連の知識を確認する「小テスト❽」を実施します。以下、**小テストの練習問題**です (このままの内容や形式で出題されるわけではありません)。

---

<u>Pythonにおけるオブジェクト指向プログラミング</u> に関する説明として、**十分に適切な文章となるように括弧【 】にあてはまる語を答えよ**。なお、以下に掲載する解答例以外にも別解があります。

- 【X】は【Y】の設計図／テンプレート／型であり、【Y】はその【X】に基づいて具体的に生成された実体である。
  - **答え**: <span class="masked">【X】クラス (Class)。【Y】オブジェクト (Object) または インスタンス (Instance)</span>
- オブジェクト (Object) は【X】とも呼ばれる。
  - **答え**: <span class="masked">インスタンス (Instance)</span>
- クラス/オブジェクトに属する「関数」を一般に【X】という。
  - **答え**: <span class="masked">メソッド (Method) または メンバー関数 (Member Function)</span>
- クラス/オブジェクトに属する「変数」を一般に【X】という。
  - **答え**: <span class="masked">属性 (Attribute)、プロパティ (Property)、フィールド（Field）、メンバー変数 (Member Variable) 。Python の OOP に関する文脈においては、属性 (Attribute) が最も適切な答えとなります。</span>
- クラス定義においてオブジェクトの生成 (初期化) を行なう関数を【X】という。【X】は、具体的には【Y】という関数名で定義する。
  - **答え**: <span class="masked">【X】コンストラクタ (Constructor)。【Y】`__init__`。</span>
- メソッドやコンストラクタは、基本的には最低でも【X】個以上の引数を持つように定義し、その第1引数には慣例的に【Y】という名前を付ける。なお、ここで「基本的には」とは「静的メソッドやクラスメソッドを例外として」という意味である。
  - **答え**: <span class="masked">【X】1。【Y】`self`。</span>
- 2つの連続したアンダースコア (アンダーバー) のことを【X】という。
  - **答え**: <span class="masked">ダンダー (Dunder)</span>

---

Pythonにおけるオブジェクト指向プログラミングに関する説明として、最も適切な文章となるように **括弧【 】のなかからカンマで区切られた語を選択せよ**。

- コンストラクタにおいては `return` を記述【すべきではない, しなければならない】。
  - **答え**: <span class="masked">「すべきではない」</span>
- クラスの外部からアクセスされることを意図しない「属性/プロパティ」や「メソッド」には【ダンダーで始まる, ダンダーで終わる, ダンダーで始まりダンダーで終わる】ような名前を設定する。
  - **答え**: <span class="masked">「ダンダーで始まる」</span>

---

次の `クラス基礎01.py` を実行したとき、「**期待する実行結果**」のような標準出力を得たい。括弧【 】にあてはまる文を答えよ。

- **次のプログラムは「括弧抜き」していませんが、どの部分が「括弧抜き」されていても答えられるようにしておいてください。**

```python{.numberLines caption="クラス基礎01.py"}
class Person :

  def __init__(self,name,age):
    self.age = age
    self.name = name
  
  def get_next_year_age(self):
    return self.age + 1

p1 = Person('キャロル',29)
print(f'来年の今頃は、{p1.name}も{p1.get_next_year_age()}歳だねwww')
```

**▼期待する実行結果▼**

```
来年の今頃は、キャロルも30歳だねwww
```

---

次の `クラス基礎02.py` を実行したとき、「**期待する実行結果**」に示すような結果 (標準出力) を得たい。括弧【 】にあてはまる文を答えよ。

- **次のプログラムは「括弧抜き」していませんが、どの部分が「括弧抜き」されていても答えられるようにしておいてください。**

```python{.numberLines caption="クラス基礎02.py"}
class Person :

  def __init__(self,name,age):
    self.age = age
    self.name = name
  
  def celebrate_birthday(self):
    self.age +=1
  
  def __str__(self):
    return f'{self.name}({self.age}歳)'

p1 = Person('アリス',24)
p2 = Person('ボブ',32)
print(p1)
print(p2)
print('---')
p2.celebrate_birthday()  # 誕生日を祝う!メソッド
print(p2)
```

**▼期待する実行結果▼**

```
アリス(24歳)
ボブ(32歳)
---
ボブ(33歳)
```

---

- `import pygame as pg` に続けて `v = pg.Vector2(3, 4)` とした。`pg.Vector2`、`v` が参照するオブジェクト、`v.x` の `x`、`v.length()` の `length` は、それぞれクラス・インスタンス・属性・メソッドのどれにあたるか答えよ。
  - **解答例** <span class="masked">`pg.Vector2` はクラス、`v` が参照するオブジェクトはインスタンス、`x` は属性、`length` はメソッド。</span>

- 次の2つの `print` は、それぞれ `True` と `False` のどちらを表示するか。理由も答えよ。

  ```python{.numberLines caption="定着確認"}
  import pygame as pg

  point = pg.Vector2(1, 2)
  print(isinstance(point, pg.Vector2))
  print(isinstance(point.x, pg.Vector2))
  ```

  - **解答例** <span class="masked">1行目は `True`、2行目は `False`。`point` は `Vector2` のインスタンスで、`point.x` はその属性に入っている浮動小数点数である。</span>

- 次のコードを実行したときの標準出力を答えよ。また、`first.add(4)` を呼び出すと、どのインスタンスの属性が変化するか答えよ。

  ```python{.numberLines caption="定着確認"}
  class Counter:
    def __init__(self, start):
      self.value = start

    def add(self, amount):
      self.value += amount

  first = Counter(2)
  second = Counter(10)
  first.add(4)
  print(first.value, second.value)
  ```

  - **解答例** <span class="masked">出力は `6 10`。`first` が参照するインスタンスの `value` だけが変化する。</span>

- 次のコードで `Tile(6, 2)` を実行したとき、`__init__` の仮引数 `self`、`col`、`row` がそれぞれ何を受け取るか答えよ。

  ```python{.numberLines caption="定着確認"}
  class Tile:
    def __init__(self, col, row):
      self.col = col
      self.row = row

  tile = Tile(6, 2)
  ```

  - **解答例** <span class="masked">`self` は新しく生成された `Tile` インスタンス自身を受け取る。`col` は `6`、`row` は `2` を受け取る。</span>

- 次のコードでは `print(lamp.color)` でエラーが発生する。標準出力に `blue` が表示されるよう、`__init__` の中の代入文を1行だけ書き換えよ。

  ```python{.numberLines  caption="定着確認"}
  class Lamp:
    def __init__(self, initial_color):
      color = initial_color

  lamp = Lamp('blue')
  print(lamp.color)
  ```

  - **解答例** <span class="masked">`self.color = initial_color`。`self.color` に代入すると、初期化が終わったあともインスタンスの属性として参照できる。</span>


- 次のコードを実行したとき、`move_by` の `self` と `step` にはそれぞれ何が渡されるか。また、`print` は何を表示するか答えよ。

  ```python{.numberLines  caption="定着確認"}
  class Cursor:
    def __init__(self, x):
      self.x = x

    def move_by(self, step):
      self.x += step

  cursor = Cursor(7)
  cursor.move_by(-2)
  print(cursor.x)
  ```

  - **解答例** <span class="masked">`self` には `cursor` が参照するインスタンス、`step` には `-2` が渡される。出力は `5`。</span>


## 今回講義の概要

[前回講義](lecture23.html)で作成したゲームプログラムの改良を通して**オブジェクト指向プログラミングについて理解を深める**とともに、<span class="masked">グローバル変数</span> などの新しい要素についても学んでいきます。

![img](figs/24/game-02.png)

- 今回の講義では[前々回に構築したPyGame開発環境](lecture22.html#演習のための環境構築動作確認)や[前処理したキャラ画像](lecture22.html#ゲーム開発の準備-画像データの前処理)を使用します。また、前回の内容について <u>ある程度は理解していること</u> を前提とします。

<div class="note type-tips">
**ライセンスについて**

今回の講義でも「**spellyon氏**」が「**点睛集積** ([http://dispell.net/](http://dispell.net/))」で配付している画像素材を利用します。改めて点睛集積の **利用規約** [http://dispell.net/rule_material.html](http://dispell.net/rule_material.html) を確認して、承諾のうえ利用してください。

また同様に「**管理人nko氏**」が「**DOT ILLUST** ([https://dot-illust.net/](https://dot-illust.net/))」で配付している画像素材も利用します。DOT ILLUST の **利用規約** [https://dot-illust.net/terms/](https://dot-illust.net/terms/) を確認して、承諾のうえ利用してください。

</div> 

## 前回プログラムのリファクタリングとグローバル変数

[前々回に構築した開発環境](lecture22.html#演習のための環境構築動作確認)のなかに `06_game2_01.py` というファイルを新規作成して、以下のプログラムを貼り付けて実行し、その動作を確認してください。このプログラムは、[前回講義の最後](lecture23.html#クラスの導入によるプログラムの構造化)に示した「**クラスを使って構造化したゲームプログラム**」を <span class="masked">リファクタリング (refactoring)</span> して、**表示倍率の変更** にも対応させたものになります。

<div class="note type-tips">
**リファクタリングとは**

プログラミングにおける **_リファクタリング_** とは、可読性と保守性の向上を目的として、**外部動作 (プログラムの表面的な振る舞い) を変更せずに内部構造を改善するプロセス**を指します。簡単にいうと <span class="masked">プログラムを「よりきれい」に「より効率的」に、また「より理解しやすくするため」にコードの書き方を変える作業</span> です。

</div>

動作確認後、読解してください。

```python{.numberLines caption="06_game2_01.py"}
import pygame as pg

# 初期化・グローバル変数
# PlayerCharacter と main の両方から参照する変数
scale_factor = 2
chip_s = int(24*scale_factor) # マップチップ基本サイズ

# PlayerCharacterクラスの定義
class PlayerCharacter:

  # コンストラクタ
  def __init__(self,init_pos,img_path):
    self.pos  = pg.Vector2(init_pos)
    self.size = pg.Vector2(24,32)*scale_factor
    self.dir  = 2
    img_raw = pg.image.load(img_path)
    self.__img_arr = []
    for i in range(4):
      self.__img_arr.append([])
      for j in range(3):
        p = pg.Vector2(24*j,32*i)
        tmp = img_raw.subsurface(pg.Rect(p,(24,32)))
        tmp = pg.transform.scale(tmp, self.size)
        self.__img_arr[i].append(tmp)
      self.__img_arr[i].append(self.__img_arr[i][1])

  def turn_to(self,dir):
    self.dir = dir

  def move_to(self,vec):
    self.pos += vec 
  
  def get_dp(self):
    return self.pos*chip_s - pg.Vector2(0,12)*scale_factor
  
  def get_img(self,frame):
    return self.__img_arr[self.dir][frame//6%4]

# ゲームループを含むメイン処理
def main():

  # 初期化処理
  pg.init() 
  pg.display.set_caption('ぼくのかんがえたさいきょうのげーむ II')
  map_s  = pg.Vector2(16,9)     # マップの横・縦の配置数 
  disp_w = int(chip_s*map_s.x)
  disp_h = int(chip_s*map_s.y)
  screen = pg.display.set_mode((disp_w,disp_h))
  clock  = pg.time.Clock()
  font   = pg.font.Font(None,15)
  frame  = 0
  exit_flag = False
  exit_code = '000'

  # グリッド設定
  grid_c = '#bbbbbb'

  # 自キャラ移動関連
  cmd_move = -1 # 移動コマンドの管理変数
  m_vec = [
    pg.Vector2(0,-1),
    pg.Vector2(1,0),
    pg.Vector2(0,1),
    pg.Vector2(-1,0)
  ] # 移動コマンドに対応したXYの移動量

  # 自キャラの生成・初期化
  reimu = PlayerCharacter((2,3),'./data/img/reimu.png')

  # ゲームループ
  while not exit_flag:

    # システムイベントの検出
    cmd_move = -1
    for event in pg.event.get():
      if event.type == pg.QUIT: # ウィンドウ[X]の押下
        exit_flag = True
        exit_code = '001'
      # 移動操作の「キー入力」の受け取り処理
      if event.type == pg.KEYDOWN:
        if event.key == pg.K_UP:
          cmd_move = 0
        elif event.key == pg.K_RIGHT:
          cmd_move = 1
        elif event.key == pg.K_DOWN:
          cmd_move = 2
        elif event.key == pg.K_LEFT:
          cmd_move = 3

    # 背景描画
    screen.fill(pg.Color('WHITE'))

    # グリッド
    for x in range(0, disp_w, chip_s): # 縦線
      pg.draw.line(screen,grid_c,(x,0),(x,disp_h))
    for y in range(0, disp_h, chip_s): # 横線
      pg.draw.line(screen,grid_c,(0,y),(disp_w,y))

    # 移動コマンドの処理
    if cmd_move != -1:
      reimu.turn_to(cmd_move)
      af_pos = reimu.pos + m_vec[cmd_move] # 移動(仮)した座標
      if (0 <= af_pos.x <= map_s.x-1) and (0 <= af_pos.y <= map_s.y-1) :
        reimu.move_to(m_vec[cmd_move]) # 画面範囲内なら実際に移動

    # 自キャラの描画
    screen.blit(reimu.get_img(frame),reimu.get_dp())

    # フレームカウンタの描画
    frame += 1
    frm_str = f'{frame:05}'
    screen.blit(font.render(frm_str,True,'BLACK'),(10,10))
    screen.blit(font.render(f'{reimu.pos}',True,'BLACK'),(10,20))
    
    # 画面の更新と同期
    pg.display.update()
    clock.tick(30)

  # ゲームループ [ここまで]
  pg.quit()
  return exit_code

if __name__ == "__main__":
  code = main()
  print(f'プログラムを「コード{code}」で終了しました。')
```

プログラムの **第05行目** の `scale_factor` を変更すると **ゲーム画面の表示倍率を変更すること** ができます (表示倍率変更は、前回講義で **演習** として取り組んでもらった内容です)。ところで、この **第05行目** と **第06行目** の変数 `scale_factor` と `chip_s` は <span class="masked">グローバル変数 (global variable)</span> という位置付けになります。**関数やクラスの外部**で宣言 (初期化) された変数は、プログラム内のどこからでも参照できるため「**グローバル変数**」と呼ばれます。逆に、**関数の内部で宣言された変数**は <span class="masked">ローカル変数</span> といいます。変数 `scale_factor` と `chip_s` は、`PlayerCharacter` クラスのなかでも、`main` 関数のなかでも参照されるため「グローバル変数」として**この位置** (=関数やクラスの外部) で宣言 (初期化) しています。

一方で、例えば **第49行目** の変数 `clock` などは、`main` 関数のなかだけで使用する変数なので(＝`PlayerCharacter` クラスでは使用予定のない変数なので) グローバル変数にはしません。もちろん、グローバル変数にすることも可能ですが <span class="masked">グローバル変数の使用は必要最低限に留める</span> という原則があります。


**(プロンプト例)**

> Pythonプログラミングを学んでいる初心者です。グローバル変数について教えてください。また、グローバル変数の使用は必要最低限に留めるべきだ、と習ったのですが、それはなぜですか？

> 科目の先生は、関数やクラス内でグローバル変数の値を書き換える際の注意点について教えてくれませんでした。代わりに解説してください。

---

- **演習1**: **第05行目** の変数 `scale_factor` を変更して、その動作を確認してください。

- **演習2**: キャラクタ移動が[WASDキー](https://www.google.com/search?q=wasd)でできるようにプログラムを変更してください。
  - **実装例**: <span class="masked">次のセクションの `06_game2_02.py` の第98行目から第106行目を参照</span>

## キャラクタ移動処理の改良

現在のプログラムでは、カーソルキーを押下したとき**キャラクタが瞬間的に1マス移動します**。これを FC版ドラクエのように <span class="masked">キャラクタが停止できる位置は1マス単位にしつつ、マスからマスへの移動は滑らかにアニメーションする</span> ように処理を改良していきます。

また、キャラクタを[WASDキー](https://www.google.com/search?q=wasd)で操作するように変更しています (このあと <span class="masked">2人目のキャラを登場させ、そちらを矢印キーで操作するため</span> の準備)。

`06_game2_02.py` というファイルを新規作成して、以下のプログラムを貼り付けて実行し、その動作を確認してください。主な変更箇所としては **第27行目**～**第30行目**での変数の追加、**第35行目**～**第52行目**での メソッド `move_to` と `get_dp` の変更、メソッド `update_move_process` の追加、`main` 関数における **第118行目**、**第125行目**～**第127行目** になります。

```python{.numberLines caption="06_game2_02.py"}
import pygame as pg

# 初期化処理・グローバル変数
scale_factor = 3
chip_s = int(24*scale_factor) # マップチップ基本サイズ
map_s  = pg.Vector2(16,9)     # マップの横・縦の配置数 

# PlayerCharacterクラスの定義
class PlayerCharacter:

  # コンストラクタ
  def __init__(self,init_pos,img_path):
    self.pos  = pg.Vector2(init_pos)
    self.size = pg.Vector2(24,32)*scale_factor
    self.dir  = 2
    img_raw = pg.image.load(img_path)
    self.__img_arr = []
    for i in range(4):
      self.__img_arr.append([])
      for j in range(3):
        p = pg.Vector2(24*j,32*i)
        tmp = img_raw.subsurface(pg.Rect(p,(24,32)))
        tmp = pg.transform.scale(tmp, self.size)
        self.__img_arr[i].append(tmp)
      self.__img_arr[i].append(self.__img_arr[i][1])

    # 移動アニメーション関連
    self.is_moving = False  # 移動処理中は True になるフラグ
    self.__moving_vec = pg.Vector2(0,0) # 移動方向ベクトル
    self.__moving_acc = pg.Vector2(0,0) # 微小移動量の累積

  def turn_to(self,dir):
    self.dir = dir

  def move_to(self,vec):
    self.is_moving = True
    self.__moving_vec = vec.copy()
    self.__moving_acc = pg.Vector2(0,0)
    self.update_move_process()
  
  def update_move_process(self):
    assert self.is_moving
    self.__moving_acc += self.__moving_vec * 3
    if self.__moving_acc.length() >= chip_s:
      self.pos += self.__moving_vec
      self.is_moving = False

  def get_dp(self):
    dp = self.pos*chip_s - pg.Vector2(0,12)*scale_factor
    if self.is_moving :  # キャラ状態が「移動中」なら
      dp += self.__moving_acc # 微小移動量の累積値を加算
    return dp
  
  def get_img(self,frame):
    return self.__img_arr[self.dir][frame//6%4]

# ゲームループを含むメイン処理
def main():

  # 初期化処理
  pg.init() 
  pg.display.set_caption('ぼくのかんがえたさいきょうのげーむ II')
  map_s  = pg.Vector2(16,9)     # マップの横・縦の配置数 
  disp_w = int(chip_s*map_s.x)
  disp_h = int(chip_s*map_s.y)
  screen = pg.display.set_mode((disp_w,disp_h))
  clock  = pg.time.Clock()
  font   = pg.font.Font(None,15)
  frame  = 0
  exit_flag = False
  exit_code = '000'

  # グリッド設定
  grid_c = '#bbbbbb'

  # 自キャラ移動関連
  cmd_move = -1 # 移動コマンドの管理変数
  m_vec = [
    pg.Vector2(0,-1),
    pg.Vector2(1,0),
    pg.Vector2(0,1),
    pg.Vector2(-1,0)
  ] # 移動コマンドに対応したXYの移動量

  # 自キャラの生成・初期化
  reimu = PlayerCharacter((2,3),'./data/img/reimu.png')

  # ゲームループ
  while not exit_flag:

    # システムイベントの検出
    cmd_move = -1
    for event in pg.event.get():
      if event.type == pg.QUIT: # ウィンドウ[X]の押下
        exit_flag = True
        exit_code = '001'
      # 移動操作の「キー入力」の受け取り処理
      if event.type == pg.KEYDOWN:
        if event.key == pg.K_w:
          cmd_move = 0
        elif event.key == pg.K_d:
          cmd_move = 1
        elif event.key == pg.K_s:
          cmd_move = 2
        elif event.key == pg.K_a:
          cmd_move = 3

    # 背景描画
    screen.fill(pg.Color('WHITE'))

    # グリッド
    for x in range(0, disp_w, chip_s): # 縦線
      pg.draw.line(screen,grid_c,(x,0),(x,disp_h))
    for y in range(0, disp_h, chip_s): # 横線
      pg.draw.line(screen,grid_c,(0,y),(disp_w,y))

    # 移動コマンドの処理
    if not reimu.is_moving :
      if cmd_move != -1:
        reimu.turn_to(cmd_move)
        af_pos = reimu.pos + m_vec[cmd_move] # 移動(仮)した座標
        if (0 <= af_pos.x <= map_s.x-1) and (0 <= af_pos.y <= map_s.y-1) :
          reimu.move_to(m_vec[cmd_move]) # 画面範囲内なら移動指示

    # キャラが移動中ならば、移動アニメ処理の更新
    if reimu.is_moving:
      reimu.update_move_process()

    # 自キャラの描画
    screen.blit(reimu.get_img(frame),reimu.get_dp())

    # フレームカウンタの描画
    frame += 1
    frm_str = f'{frame:05}'
    screen.blit(font.render(frm_str,True,'BLACK'),(10,10))
    screen.blit(font.render(f'{reimu.pos}',True,'BLACK'),(10,20))
    
    # 画面の更新と同期
    pg.display.update()
    clock.tick(30)

  # ゲームループ [ここまで]
  pg.quit()
  return exit_code

if __name__ == "__main__":
  code = main()
  print(f'プログラムを「コード{code}」で終了しました。')
```

基本的な仕組みは次のようになります (<u>1度読むだけで理解できる内容ではありません、プログラムとあわせて繰り返し読んでください</u>)。

まず、移動キー入力があると **第123行目** で `move_to` メソッドが呼び出されます。この `move_to` メソッド (**第35行目**～**第39行目**) は、先ほどまでのプログラム (`06_game2_01.py`) とは処理が違い、<span class="masked">すぐにキャラを移動させずに</span>、その代わりに**「移動中」というキャラ状態に移行する処理**をします。キャラ状態が「移動中」であることを表すフラグが `is_moving` になります。

また、`move_to` メソッドが引数として受け取った `vec` (＝` pg.Vector2(1,0)` や `pg.Vector2(0,1)` などの移動方向ベクトル) を、コピーして変数 `__moving_vec` に保持します。
また、**微小移動量の累積値**を保持する `__moving_acc` をゼロに初期化します。

```python{.numberLines startFrom=35 caption="class PlayerCharacter からの抜粋"}
def move_to(self,vec):
  self.is_moving = True
  self.__moving_vec = vec.copy()
  self.__moving_acc = pg.Vector2(0,0)
  self.update_move_process()
```

ここで**特に重要**となるのは、変数 `__moving_acc` であり、これは <span class="masked">マスとマスの間の中間位置 (微小移動量の累積値)</span> を管理・保持するために使用します。この変数の値は `update_move_process` メソッドの内部で更新されます。

`update_move_process` メソッドは、`move_to` メソッド内の **第39行目** で呼び出されていますが、それは初回だけで、以降は `main` 関数のゲームループ内の **第127行目** で (キャラ状態が「移動中」のときに) **フレームが更新されるたび (つまり 1/30 秒毎)** に呼び出されます。 

```python{.numberLines startFrom=125 caption="main関数からの抜粋"}
# キャラが移動中ならば、移動アニメ処理の更新
if reimu.is_moving:
  reimu.update_move_process()
```

キャラ状態が **移動中** (＝`is_moving` が `True`) であるとき、フレーム毎に呼び出される `update_move_process` メソッドの処理について詳しく見ていきます。

```python{.numberLines startFrom=41 caption="class PlayerCharacter からの抜粋"}
def update_move_process(self):
  assert self.is_moving
  self.__moving_acc += self.__moving_vec * 3
  if self.__moving_acc.length() >= chip_s:
    self.pos += self.__moving_vec
    self.is_moving = False
```

**第42行目** では、念のために `is_moving` が `True` であることを確認しています。ここでは `assert self.is_moving == True` を省略して `assert self.is_moving` としています。

**第43行目** では、**微小移動量の累積値** である `self.__moving_acc` に対する加算処理をしています。`self.__moving_vec` は**第37行目**で設定された**移動方向ベクトル** (具体的には ` pg.Vector2(0,-1)` や `pg.Vector2(1,0)` など) であり、`3` は単なる**係数**です。この**係数**を大きくすると <span class="masked">キャラはマスからマスに素早く移動し、係数を小さくするとゆっくり移動</span> します。

変数 `__moving_acc` は、**画面上の「キャラ描画位置」を計算**する `get_dp` (**第48行目**から**第52行目**) のなかで参照されて、ゲームの実行画面に反映されます。

**第44行目** では「<span class="masked">微小移動量の累積値 `__moving_acc` が、1マス分の移動量に到達したか？</span>」を判定しています。`length()` はベクトルの大きさを得るメソッドです。もし、`__moving_acc` が1マス分の移動量に達していれば `self.pos` (グリッドレベルのキャラ位置) を更新して、キャラ状態の「移動中」を解除します。

実際にプログラムを実行して確認すると分かりやすいですが、キャラクタについてのグリッド座標 `reimu.pos` は、**第45行目** によって <span class="masked">移動先のマスに到着してから更新 (移動完了後に更新) されること</span> に注意してください。

![img](figs/24/game-01.png)

---

**演習1**: **第43行目** の係数を変化させて、その実行結果について確認してください。

**演習2**: プログラムの読解に努めてください。しっかりと理解するためには最低でも20分以上は要するので、5分で諦めるのは早すぎます。なお、内容が理解できない部分については、その部分をコメントアウトして、プログラムにどのように影響を与えるかを確認してみてください。

<div class="note type-tips">
**プログラムを「理解する」とは...**

「理解する」とは、読めることではなく、「自身でコードが書けること」あるいは「他者に仕組みや処理の流れを説明できること」「最適化やリファクタリングができること」を意味します。

たとえば、AIを使用せずに「キャラの移動速度」を調整できないような状況は、「理解」という段階に到達していません。
</div>

## キーの連続押下の検出

ここまでのプログラムでは、WASDキーを押下しつづけても **<u>キャラクタを連続的に移動させることはできませんでした</u>**。ここでは、これについて改良していきます。

改良後のプログラムを `06_game2_03.py` とします。さきほどの `06_game2_02.py` の **第91行目**〜**第106行目**を次のように書き換えます。

```python{.numberLines startFrom=91 caption="06_game2_02.py (改良前)"}
# システムイベントの検出
cmd_move = -1
for event in pg.event.get():
  if event.type == pg.QUIT: # ウィンドウ[X]の押下
    exit_flag = True
    exit_code = '001'
  # 移動操作の「キー入力」の受け取り処理
  if event.type == pg.KEYDOWN:
    if event.key == pg.K_w:
      cmd_move = 0
    elif event.key == pg.K_d:
      cmd_move = 1
    elif event.key == pg.K_s:
      cmd_move = 2
    elif event.key == pg.K_a:
      cmd_move = 3
```

```python{.numberLines startFrom=91 caption="06_game2_03.py (改良後)"}
# システムイベントの検出
for event in pg.event.get():
  if event.type == pg.QUIT: # ウィンドウ[X]の押下
    exit_flag = True
    exit_code = '001'

# キー状態の取得
key = pg.key.get_pressed()
cmd_move = -1
cmd_move = 0 if key[pg.K_w] else cmd_move
cmd_move = 1 if key[pg.K_d] else cmd_move
cmd_move = 2 if key[pg.K_s] else cmd_move
cmd_move = 3 if key[pg.K_a] else cmd_move
```

実際にプログラムを実行して、その動作を確認してください。

**第98行目** の `pg.key.get_pressed()` は、**全てのキーの押下状態を一括取得**して、その結果を辞書型として返す関数です。ここでは、その結果を変数 `key` で受け取っています。辞書 `key` に対しては `pg.K_d` や `pg.K_RIGHT` などの定数を与えてアクセス可能で、**対応するキーが押下されていれば** `True` **が返ってきます** (押下されていなければ `False` が返ってきます)。

`get_pressed` の詳細については[公式リファレンス](https://www.pygame.org/docs/ref/key.html#pygame.key.get_pressed)を参照してください。

**第100行目**から**第103行目**では[第19回目講義](lecture19.html#条件式-三項演算子)で学んだ**条件式 (三項演算子)** を利用しています。

### リファクタリング

次のセクションでは <span class="masked">操作可能な2人目のキャラクタ</span> を追加しますが、そのための準備として**キー入力受付関連の処理**についてリファクタリングをしておきます。`06_game2_03-a.py` というファイルを新規作成して[リファクタリングしたプログラム](https://github.com/TakeshiWada1980/Programming1-2025/blob/main/docs/code/24/06_game2_03-a.py)を貼り付けて実行し、<u>元のバージョンと完全に同じ動作をすること</u> を確認してください。

リファクタリングにともない変更した箇所の抜粋を以下に示します。

```python{.numberLines startFrom=76 caption="06_game2_03-a.py (抜粋)"}
# 自キャラ移動関連
cmd_move = -1 # 移動コマンドの管理変数
cmd_move_km = [pg.K_w, pg.K_d, pg.K_s, pg.K_a]
m_vec = [
  pg.Vector2(0,-1),  # 0: 上移動 
  pg.Vector2(1,0),   # 1: 右移動
  pg.Vector2(0,1),   # 2: 下移動
  pg.Vector2(-1,0)   # 3: 左移動
] 
```

```python{.numberLines startFrom=98 caption="06_game2_03-a.py (抜粋)"}
# キー状態の取得
key = pg.key.get_pressed()
cmd_move = -1
for i, k in enumerate(cmd_move_km):
  cmd_move = i if key[k] else cmd_move
```

**第78行目** では、**キャラの移動コマンド**( `0` から `3` ) に対応する「キー」のリストを `cmd_move_km` に格納しています。

**第101行目** では `enumerate` を利用した繰り返しをしています。`enumerate` は、[第08回講義](lecture08.html#pythonicなリストとfor文の組み合わせ)で学び、小テスト❸でも出題したように、リストの「**インデックス**」と「**要素**」を得るものでした。

具体的には、初回のループにおいては `i` に `0` が代入され、`k` に `pg.K_w` が代入されて **第102行目** が処理されます。次のループでは `i` に `1` 、`k` に `pg.K_d`、さらにその次のループでは `i` に `2` 、`k` に `pg.K_s` が代入されます。つまり、この**第101行目**と**第102行目**は、元のプログラムにあった次のコードと等価になります。

```python{.numberLines}
cmd_move = 0 if key[pg.K_w] else cmd_move
cmd_move = 1 if key[pg.K_d] else cmd_move
cmd_move = 2 if key[pg.K_s] else cmd_move
cmd_move = 3 if key[pg.K_a] else cmd_move
```

## 魔理沙を登場させる

「霊夢」とは独立して操作可能な2人目のキャラクタとして、「魔理沙」を登場させるようにプログラムを拡張していきます。この機能拡張には **大幅なプログラムの修正が必要**になりそうですが、<span class="masked">クラスを使ってプログラムを構造化</span> しているため、実際にはかなり簡単に行うことができます。

![img](figs/24/game-02.png)

`06_game2_04.py` というファイルを新規作成して、以下のプログラムを貼り付けて実行し、まず、その動作を確認してください。

```python{.numberLines caption="06_game2_04.py"}
import pygame as pg

# 初期化処理・グローバル変数
scale_factor = 2
chip_s = int(24*scale_factor) # マップチップ基本サイズ
map_s  = pg.Vector2(16,9)     # マップの横・縦の配置数 

# PlayerCharacterクラスの定義
class PlayerCharacter:

  # コンストラクタ
  def __init__(self,name,init_pos,img_path):
    self.pos  = pg.Vector2(init_pos)
    self.size = pg.Vector2(24,32)*scale_factor
    self.dir  = 2
    self.name = name
    img_raw = pg.image.load(img_path)
    self.__img_arr = []
    for i in range(4):
      self.__img_arr.append([])
      for j in range(3):
        p = pg.Vector2(24*j,32*i)
        tmp = img_raw.subsurface(pg.Rect(p,(24,32)))
        tmp = pg.transform.scale(tmp, self.size)
        self.__img_arr[i].append(tmp)
      self.__img_arr[i].append(self.__img_arr[i][1])

    # 移動アニメーション関連
    self.is_moving = False  # 移動処理中は True になるフラグ
    self.__moving_vec = pg.Vector2(0,0) # 移動方向ベクトル
    self.__moving_acc = pg.Vector2(0,0) # 微小移動量の累積

  def turn_to(self,dir):
    self.dir = dir

  def move_to(self,vec):
    self.is_moving = True
    self.__moving_vec = vec.copy()
    self.__moving_acc = pg.Vector2(0,0)
    self.update_move_process()
  
  def update_move_process(self):
    assert self.is_moving
    self.__moving_acc += self.__moving_vec * 3
    if self.__moving_acc.length() >= chip_s:
      self.pos += self.__moving_vec
      self.is_moving = False

  def get_dp(self):
    dp = self.pos*chip_s - pg.Vector2(0,12)*scale_factor
    if self.is_moving :  # キャラ状態が「移動中」なら
      dp += self.__moving_acc # 微小移動量の累積値を加算
    return dp
  
  def get_img(self,frame):
    return self.__img_arr[self.dir][frame//6%4]

# ゲームループを含むメイン処理
def main():

  # 初期化処理
  pg.init() 
  pg.display.set_caption('ぼくのかんがえたさいきょうのげーむ II')
  map_s  = pg.Vector2(16,9)     # マップの横・縦の配置数 
  disp_w = int(chip_s*map_s.x)
  disp_h = int(chip_s*map_s.y)
  screen = pg.display.set_mode((disp_w,disp_h))
  clock  = pg.time.Clock()
  font   = pg.font.Font(None,15)
  frame  = 0
  exit_flag = False
  exit_code = '000'

  # グリッド設定
  grid_c = '#bbbbbb'

  # キャラ移動関連
  cmd_move = []
  cmd_move_km = []
  m_vec = [
    pg.Vector2(0,-1),  # 0: 上移動 
    pg.Vector2(1,0),   # 1: 右移動
    pg.Vector2(0,1),   # 2: 下移動
    pg.Vector2(-1,0)   # 3: 左移動
  ] 

  # キャラの生成・初期化
  char_arr = []
  char_arr.append(PlayerCharacter('reimu',(3,4),'./data/img/reimu.png'))
  char_arr.append(PlayerCharacter('marisa',(12,4),'./data/img/marisa.png'))
  for _ in char_arr:
    cmd_move.append(-1)
    cmd_move_km.append([])

  # 各キャラの移動キーの設定 上・右・下・左
  cmd_move_km[0] = [pg.K_w,pg.K_d,pg.K_s,pg.K_a]
  cmd_move_km[1] = [pg.K_UP,pg.K_RIGHT,pg.K_DOWN,pg.K_LEFT]

  # ゲームループ
  while not exit_flag:

    # システムイベントの検出
    for event in pg.event.get():
      if event.type == pg.QUIT: # ウィンドウ[X]の押下
        exit_flag = True
        exit_code = '001'

    # キー状態の取得 と 各キャラの移動コマンドcmd_moveの更新
    key = pg.key.get_pressed()
    for p in range(len(char_arr)):
      cmd_move[p] = -1
      for i, k in enumerate(cmd_move_km[p]):
        cmd_move[p] = i if key[k] else cmd_move[p]

    # 背景描画
    screen.fill(pg.Color('WHITE'))

    # グリッド
    for x in range(0, disp_w, chip_s): # 縦線
      pg.draw.line(screen,grid_c,(x,0),(x,disp_h))
    for y in range(0, disp_h, chip_s): # 横線
      pg.draw.line(screen,grid_c,(0,y),(disp_w,y))

    # 各キャラの移動コマンドの処理
    for p, char in enumerate(char_arr):
      if not char.is_moving :
        if cmd_move[p] != -1:
          char.turn_to(cmd_move[p])
          af_pos = char.pos + m_vec[cmd_move[p]] # 移動(仮)した座標
          if (0 <= af_pos.x <= map_s.x-1) and (0 <= af_pos.y <= map_s.y-1) :
            char.move_to(m_vec[cmd_move[p]]) # 画面範囲内なら移動指示

      # キャラが移動中ならば、移動アニメ処理の更新
      if char.is_moving:
        char.update_move_process()

      # キャラの描画
      screen.blit(char.get_img(frame), char.get_dp())

    # フレームカウンタ と 各キャラのグリッド座標 の描画
    frame += 1
    frm_str = f'{frame:05}'
    screen.blit(font.render(frm_str,True,'BLACK'),(10,10))
    for p, char in enumerate(char_arr):
      info = f'{char.name} = {char.pos}'
      screen.blit(font.render(info,True,'BLACK'),(10,20+10*p))
    
    # 画面の更新と同期
    pg.display.update()
    clock.tick(30)

  # ゲームループ [ここまで]
  pg.quit()
  return exit_code

if __name__ == "__main__":
  code = main()
  print(f'プログラムを「コード{code}」で終了しました。')
```

主な変更点をみていきます。

### キャラクタの生成と移動関連変数の初期化

操作可能なキャラクタを増やすことに対応するために **第78行目** と **第79行目** において、`cmd_move` と `cmd_move_km` をリストにしています。この時点では「空のリスト」です。

**第88行目** から **第90行目** にかけて `PlayerCharacter` クラスから「霊夢」と「魔理沙」のオブジェクト (インスタンス) を生成して `char_arr` というリストに格納しています。ここでは `char_arr[0]` には「霊夢」のオブジェクト、`char_arr[1]` には「魔理沙」のオブジェクトが格納されます。

なお、`PlayerCharacter` クラスの定義のなかで、**第16行目** のように新たに `name` という **属性 (プロパティ)** を追加しています。そして、**第89行目** と **第90行目** の **コンストラクタ** の第1引数で、その `name` 属性にセットする文字列を与えています。この `name` 属性 (プロパティ) は、**第144行目**から**第146行目**の <span class="masked">画面左上に各キャラの名前と共にグリッド座標を表示するための処理</span> で参照されています。

**第91行目** から **第93行目** では、「空のリスト」であった `cmd_move` と `cmd_move_km` に、キャラクタの数だけ「要素」を追加して初期化しています。Python では `for _ in char_arr:` のように**ループ変数**にアンダースコア `_` を使う場合、それは慣例的に <span class="masked">ループ内で、そのループ変数は使用しない (参照されない)</span> という意味を持ちます。

なお、`cmd_move` と `cmd_move_km` を **第78行目**・**第79行目** の段階で初期化していないのは、3人目、4人目のキャラを登場させる場合に、最低限のプログラム変更で済むようにしているためです。

```python{.numberLines startFrom=77 caption="06_game2_04.py (抜粋)"}
# キャラ移動関連
cmd_move = []
cmd_move_km = []
m_vec = [
  pg.Vector2(0,-1),  # 0: 上移動 
  pg.Vector2(1,0),   # 1: 右移動
  pg.Vector2(0,1),   # 2: 下移動
  pg.Vector2(-1,0)   # 3: 左移動
] 

# キャラの生成・初期化
char_arr = []
char_arr.append(PlayerCharacter('reimu',(3,4),'./data/img/reimu.png'))
char_arr.append(PlayerCharacter('marisa',(12,4),'./data/img/marisa.png'))
for _ in char_arr:
  cmd_move.append(-1)
  cmd_move_km.append([])

# 各キャラの移動キーの設定 上・右・下・左
cmd_move_km[0] = [pg.K_w,pg.K_d,pg.K_s,pg.K_a]
cmd_move_km[1] = [pg.K_UP,pg.K_RIGHT,pg.K_DOWN,pg.K_LEFT]
```

### キャラクタの移動処理と描画

**第124行目**から**第138行目**では、各キャラクタごとに移動コマンドに基づく処理をして、キャラの描画をしています。

**第125行目** の `for p, char in enumerate(char_arr):` により、1回目のループでは `p` に `0`、`char` に<span class="masked">「霊夢」のキャラオブジェクト</span> が代入されて **第126行目**から**第138行目**が処理されます。2回目のループでは `p` に `1`、`char` に「魔理沙」のキャラオブジェクトが代入され処理されます。

```python{.numberLines startFrom=124 caption="06_game2_04.py (抜粋)"}
# 各キャラの移動コマンドの処理
for p, char in enumerate(char_arr):
  if not char.is_moving :
    if cmd_move[p] != -1:
      char.turn_to(cmd_move[p])
      af_pos = char.pos + m_vec[cmd_move[p]] # 移動(仮)した座標
      if (0 <= af_pos.x <= map_s.x-1) and (0 <= af_pos.y <= map_s.y-1) :
        char.move_to(m_vec[cmd_move[p]]) # 画面範囲内なら移動指示

  # キャラが移動中ならば、移動アニメ処理の更新
  if char.is_moving:
    char.update_move_process()

  # キャラの描画
  screen.blit(char.get_img(frame), char.get_dp())
```

- **演習1**: 3人目のキャラクタを登場させてください。

- **演習2**: 現在、`cmd_move_km` は `main` 関数の変数ですが、これは `PlayerCharacter` クラスの「属性」とすることが適切です。そのようにプログラムを書き換えてください。

- **演習3**: クラスによる構造化をしていない状態のプログラム ( [前回講義](lecture23.html#キャラクタの向きとアニメーションの追加) の `05_game2_01.py`) において、キャラクタを追加するプログラムについて検討してください。
  - クラスを使用しないと著しく再利用性や拡張性が悪くなることを確認してください。

今回で PyGame に関する内容は「終わり」です。

