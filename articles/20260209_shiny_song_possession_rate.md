---
title: "Streamlitでソシャゲの所持率チェックアプリを作ってみた"
emoji: "💭"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: ["streamlit", "趣味"]
published: true
---
## はじめに
現在プレイ中の『アイドルマスター シャイニーカラーズ Song for Prism（通称シャニソン）』において、自身のカード所持状況を多角的に確認できるツールを自作してみました。

### 作成の動機
- ソシャゲでは所持率チェッカーを作ってくださる人がいますが、シャニソンにおいては既存の所持率チェッカーが見当たりませんでした。
- また、自分の確認したい軸が様々にあるため、いっそ自身で作ってみようと考えました。
    - 例. ユニットAでライブスキルXのキャラクターは何体持っているのか？（後述しますが、カードにはタイプやライブスキルなどの分類があります。）
- 方法を調べる中で、Pythonだけを使用して簡単にWebアプリを作成できるSteramlitに出会いました。

## Streamlitとは
- Pythonベースで、ダッシュボードなどのWEBアプリを迅速に作成できるオープンソースのフレームワークです。
- フロントエンド（HTML/CSS/JavaScript）の知識を必要とせず、UIコンポーネントをPythonの関数として呼び出すだけで構築できます。

https://streamlit.io/

## Streamlitの特徴
- **学習コストが極めて低い** : 複雑なWebの仕組みを意識する必要がないため、Python使いであれば利用可能
- **インタラクティブなUIを即座に実装** : スライダーやボタン、フィルタ機能を数行のコードで追加でき、データの絞り込みも容易。
- **高速な開発サイクル** : スクリプトを保存するとブラウザが即座に更新されるため、試行錯誤がスムーズ。
- **デプロイの容易さ** : サーバーの設定を細かく行わなくても、作成したアプリを簡単に公開・共有が可能。

## アイドルマスター シャイニーカラーズ Song for Prismとは
- 『アイドルマスター シャイニーカラーズ』を題材とした音楽ゲームアプリです。
- プロデュースアイドルとサポートキャラを編成し、ハイスコアを目指します。（各カードにはユニット、属性、スキル等の多様なパラメータが存在する）
- その他、アイドルを育成するコンテンツやシナリオストーリー、着せ替えなどもあります。

https://shinycolors-song-for-prism.idolmaster-official.jp/

## 所持率チェッカーの作成
### 必要なライブラリのインポート
- streamlitの他には、DataFrameを操作するためのPandas、所持状況を保存するためのjson、ディレクトリ操作のためのosの3つを使用しています。
- 使用しているライブラリの数からもお手軽さが伝わるのではないでしょうか。
```python
import streamlit as st
import pandas as pd
import json
import os
```

### 所持状況を保存するファイルを生成
- 今回は各カードのボックスを用意し、チェックが入ると所持フラグが立つ仕組みです。
- 所持フラグが立ったカードのIDがjsonファイルに書き込まれます。
```python
SAVE_FILE = "owned_data_phone.json"

def save_data(owned_ids):
    with open(SAVE_FILE, "w") as f:
        json.dump(list(owned_ids), f)

def load_owned_ids():
    if os.path.exists(SAVE_FILE):
        with open(SAVE_FILE, "r") as f:
            try:
                return set(json.load(f))
            except:
                return set()
    return set()
```

### データの読み込み
- カードのマスタデータはCSVで整理しています。（自己使用の範疇のため、、、）  
- CSVの読み込みはデータ分析でお馴染みのpandasを使用します。
```python
@st.cache_data
def load_data():
    return pd.read_csv("mst/ssr_produce_idol.csv", encoding='utf-8')
df = load_data()
```
#### データの紹介
- カード名、アイドル情報、ユニット情報、カードタイプ、スキルといった情報をマスタで保持してます。
- 本記事では割愛してますが、実際には画像パスも保持し、画像の表示が可能です。（本記事ではダミー画像を差し込んでいます。）
```csv:mst/ssr_produce_idol.csv
#,カード名,アイドルID,アイドル名,ユニットID,ユニット名,限定,実装日,タイプ,ライブスキル,センター効果
1,【ほわっと春に羽ばたいて】,1,櫻木 真乃,1,イルミネーションスターズ,0,2023/11/14,トワイライト,無敵化&スコアUP,信頼度UP
2,【うさぎと踊るティータイム】,4,月岡 恋鐘,2,アンティーカ,0,2023/11/14,スターリット,スコアUP,スターリットダンスUP
3,【はっちゃけちゃいな！】,9,小宮 果穂,3,放課後クライマックスガールズ,0,2023/11/14,スターリット,コンボボーナス,ビジュアルUP
4,【天使はあなたのそばに】,15,大崎 甘奈,4,アルストロメリア,0,2023/11/14,スターリット,無敵化&スコアUP,アルストおまけドロップ
5,【高鳴りは遮れない】,17,芹沢 あさひ,5,ストレイライト,0,2023/11/14,スターリット,コンボボーナス,ボーカルUP
```

### ヘッダーの作成
- 所持状況を元に所持率の計算を行い、対象のカード数、所持数、所持率をヘッダーに表示します。  
- **st.progress**で簡単にプログレスバーを設定することが可能です。
```python
if 'owned_ids' not in st.session_state:
    st.session_state.owned_ids = load_owned_ids()

st.title("シャニソン所持率チェッカー")
total_count = len(df)
owned_count = len(st.session_state.owned_ids)
percentage = (owned_count / total_count * 100)

col_h1, col_h2 = st.columns([1, 3])
with col_h1:
    st.metric("総所持率", f"{percentage:.1f}%", f"{owned_count} / {total_count}")
with col_h2:
    st.write("") # 高さ調整
    st.progress(percentage / 100)

st.divider()
```

### サイドバーの作成
- 任意の軸でフィルタリングをできるように、サイドバーにフィルタリング機能を作成します。
```python
# フィルタリングの項目を設定
f_idol = st.sidebar.multiselect("アイドル", options=df.sort_values("アイドルID")["アイドル名"].unique(), placeholder="アイドルを選択")
f_unit = st.sidebar.multiselect("ユニット", options=df.sort_values("ユニットID")["ユニット名"].unique(), placeholder="ユニットを選択")
f_type = st.sidebar.multiselect("タイプ", options=sorted(df["タイプ"].unique()), placeholder="タイプを選択")
f_skill = st.sidebar.multiselect("ライブスキル", options=sorted(df["ライブスキル"].unique()), placeholder="ライブスキルを選択")

# 上記で設定したフィルタをマスタに適用
filtered_df = df.copy()
if f_idol: filtered_df = filtered_df[filtered_df["アイドル名"].isin(f_idol)]
if f_unit: filtered_df = filtered_df[filtered_df["ユニット名"].isin(f_unit)]
if f_type: filtered_df = filtered_df[filtered_df["タイプ"].isin(f_type)]
if f_skill: filtered_df = filtered_df[filtered_df["ライブスキル"].isin(f_skill)]
```

### メインエリアを作成していく
- 全部で3つのタブを用意しているが、本記事では**所持チェック**のみを紹介します。
- カードのチェックボックスを用意し、所持しているカードにチェックを入れると所持していることになります。
- 所持状況（チェックが入っているか）を元に、ヘッダーの所持率の計算が行われる。
```python
tab_check, tab_chara_unit, tab_analysis = st.tabs(["所持チェック", "ユニット/アイドル別", "スコア重視"])

# チェックが変更された時に動く関数
def toggle_possession(card_id):
    if card_id in st.session_state.owned_ids:
        st.session_state.owned_ids.discard(card_id)
    else:
        st.session_state.owned_ids.add(card_id)
    save_data(st.session_state.owned_ids)

## tab_check（所持チェック）に対して、操作を書いていく
with tab_check:
    st.caption(f"該当件数: {len(filtered_df)} 件")

    # 一括操作ボタン（表示しているカードをまとめて、選択、解除をできるようにする）
    if not filtered_df.empty:
        btn_col1, btn_col2, _ = st.columns([3, 3, 19])
        
        with btn_col1:
            if st.button("表示中を全選択"):
                for cid in filtered_df["#"]:
                    # 集合(owned_ids)を更新
                    st.session_state.owned_ids.add(cid)
                    # チェックボックスの個別キー(check_ID)も直接Trueにする
                    st.session_state[f"check_{cid}"] = True
                
                save_data(st.session_state.owned_ids)
                st.rerun()
                
        with btn_col2:
            if st.button("表示中を全解除"):
                for cid in filtered_df["#"]:
                    # 集合(owned_ids)から削除
                    st.session_state.owned_ids.discard(cid)
                    # チェックボックスの個別キー(check_ID)をFalseにする
                    st.session_state[f"check_{cid}"] = False
                
                save_data(st.session_state.owned_ids)
                st.rerun()
    
    # カードは3列に整列
    cols = st.columns(3)
    for i, (index, row) in enumerate(filtered_df.iterrows()):
        card_id = row["#"]
        card_name = row['カード名']
        with cols[i % 3]:
            # カード毎に枠を作成
            container = st.container(border=True)
            text_col, img_col = container.columns([6, 2]) # 左にテキスト情報、右に画像とする。

            with text_col:
                is_owned = st.checkbox( # これでチェックボックスが簡単に作成できる
                    f"**{row['カード名']}**\n\n{row['アイドル名']}",
                    key=f"check_{card_id}",
                    value=card_id in st.session_state.owned_ids,
                    on_change=toggle_possession,
                    args=(card_id,)
                )
                st.caption(f"{row['タイプ']} | {row['ライブスキル']}")

            with img_col:
                # 今回はダミーの画像を差し込む。
                # # 実際には、マスタデータに保持しているファイルパスから st.image で読み込む。
                st.image("https://placehold.jp/24/cccccc/ffffff/100x100.png?text=No+Image", use_container_width=True)
```

### 完成イメージ
- 以下のような形でアプリが完成しました。
- 自身の所持しているカードにチェックを入れることで、所持率の可視化が可能になります。
- 本記事では所持状況を整理するところまでとしていますが、*ユニット/アイドル別*では各ユニットやアイドルごとの所持状況、*スコア重視*では自身の関心に合わせて不足しているライブスキルの探索ができ、自分があまり持っていないユニットやライブスキルを確認できます。
#### ヘッダー
- 所持率が数値と共にプログレスバーで表示されます。
![ヘッダー](/images/20260209_shiny_possession/ヘッダー.png)

#### サイドバー
- 「アイドル」「ユニット」「タイプ」「ライブスキル」のフィルターを設定しています。
- 複数選択可能で、フィルタ結果に応じてメインカラムの要素が変わります。  
全選択/解除を実装しましたが、**filtered_df**に対しての操作となるため、フィルタ後のカードに対して全選択/解除となります。


| 通常時 | プルダウン展開時 |
| :---: | :---: |
| ![](/images/20260209_shiny_possession/サイドバー_デフォルト.png =300x) | ![](/images/20260209_shiny_possession/サイドバー_プルダウン.png =300x) |


#### メインカラム
- 所持しているキャラにはチェックボックスにチェックを入れます。  
*画像はダミーの画像を差し込んでいます。
![メインカラム](/images/20260209_shiny_possession/メインカラム.png)

#### 全体像
- 1枚目の画像は6枚のカードにチェックを入れているため、6/153として所持状況が表示されています。
- 2枚目では新たに『【カワイイですけど？】七草にちか』にチェックを入れてみます。
- チェックを入れたことで、所持カードが増え、ヘッダーの所持状況が7/153に更新されました。
![全体_Before](/images/20260209_shiny_possession/全体_before.png)
![全体_After](/images/20260209_shiny_possession/全体_after.png)

## まとめ
- Streamlitにより、Pythonだけで自分の作ってみたかったものを作ることができ、満足のいく結果となりました。
- 公式ページはFirst Viewに「A faster way to build and share data apps」と書かれており、データダッシュボードの作成が主目的と思うが、Pythonを使っているという点からその旨をよく理解できました。
- 一方、全社、部署向けのダッシュボードとしてはBIツールのほうが展開、運用が容易く、プロトタイプ作成としてもLooker Studioに分があるように感じました。  
私自身が本格的に使えていないためこのように思うのかもしれないが、現状は自身の趣味をより極めるための用途となりそうです。
- 本ツールについては、マスタの作成の効率化といったStreamlit以外の部分を含めて高度化を図っていければと思います。
- 本記事で紹介していないアイドル・ユニットごとの所持状況、スコア重視についても機会があれば記事にすることも考えています。