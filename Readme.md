# PMC(2026)に対してNERをおこなう
## 目的
- 実験におけるアクター間の関係を整理する
- 対象は固有名詞/固有表現とする
- アクターに対してはあらかじめ決めた「クラス」を付与する

## 対象
Materials/Method/Acknowledgementに相当するセクション

### XML格納先
/Volumes/Public/BANK/PMC/2026/xml/PMC\<NNN\>xxxxxx/*xml

\<NNN\>は"000"~"012"。

ファイルリスト: /Volumes/Public/BANK/PMC/2026/xml/oa_noncomm_xml.PMC\<NNN\>xxxxxx.baseline.2026-01-23.filelist.csv

\<NNN\>は"000"~"012"。
2131574 論文。

### テスト用のランダムサンプリング
- 100: /Volumes/Public/BANK/PMC/2026/xml/pmcRS100.csv
- 1000: /Volumes/Public/BANK/PMC/2026/xml/pmcRS1k.csv
- 10000: /Volumes/Public/BANK/PMC/2026/xml/pmcRS10k.csv

1行目はヘッダ、最初のカラムがファイル名（クオートなし）。

## 方法
### 対象セクションのセレクション
#### まず、要素（XMLタグ）の定義を確認
- https://jats.nlm.nih.gov/publishing/tag-library/1.4/index.html
- https://pmc.ncbi.nlm.nih.gov/tagging-guidelines/article/tags/

謝辞は\<ack\>タグ。
方法/材料はいずれもタグ名になっていない。
したがって\<sec\>の属性（sec-type）を検索する。
\<sec\>の直下の要素に章\<title\>がある場合がある。

#### NERのラベル（Entity type）を確認
OntoNote(5.0)のタイプを利用しているらしい。
- 論文: https://aclanthology.org/2025.findings-acl.172.pdf?utm_source=chatgpt.com (Tab 8)
- HF: https://huggingface.co/datasets/tner/ontonotes5?utm_source=chatgpt.com

Table 7: Statistics of the NER datasets CoNLL03 (Sang and De Meulder, 2003), I2B2 (Murphy et al., 2010) and OntoNotes5 (Hovy et al., 2006).
|Entity type | Definition |
| --- | --- |
|CARDINAL| Numerals that do not fall under another type.|
|DATE| Absolute or relative dates or periods.|
|EVENT| Named hurricanes, battles, wars, sports events, etc.|
|FAC| Facility (Buildings, airports, highways, bridges, etc.).|
|GPE| Geopolitical entities: countries, cities, states.|
|LANGUAGE| Any named language.|
|LAW| Named documents made into laws.|
|LOC| Locations excluding geopolitical entities, mountain ranges, bodies of water.|
|MONEY| Monetary values, including currency units.|
|NORP| Nationalities or religious or political groups.|
|ORDINAL| Ordinal numbers like “first”, “second”.|
|ORG| Organizations (Companies, agencies, institutions, etc.)|
|PERCENT| Percentage values (including “%”).|
|PERSON| Person, including fictional characters.|
|PRODUCT| Commercial products (Vehicles, weapons, foods; excludes services).|
|QUANTITY| Measurements, as of weight or distance.|
|TIME| Sub-day time expressions.|
|WORK_OF_ART| Creative works.|

### テキスト抽出とNERラベル付与
XMLタグ用の検索ターム:
- 謝辞
  - "ack"
- 方法
  - "method"
- 材料
  - "material"
  - "data"
  - "resource"
  - "object" <- 不採用

検索ポリシー:
- 謝辞：\<ack\>を検索
- 方法・材料: <sec>の属性sec-typeの属性値として検索

ツール：
xmllintでよさそう。 -> 抽出完了

ファイルクリーニング：
０バイトファイルがあるのでrmする。 -> クリーニング完了

結果出力:
/Volumes/Public/BANK/PMC/2026/xml/element/{ack|material_method_other} （ファイルリストまで作成済み）

```sh
$ for dir in *; do cd $dir; pwd; ls|wc; cd ../; done
/share/Public/BANK/PMC/2026/xml/element/ack/PMC000xxxxxx
       73        73      1095
/share/Public/BANK/PMC/2026/xml/element/ack/PMC001xxxxxx
     1554      1554     24864
/share/Public/BANK/PMC/2026/xml/element/ack/PMC002xxxxxx
    28137     28137    450192
/share/Public/BANK/PMC/2026/xml/element/ack/PMC003xxxxxx
    67671     67671   1082736
/share/Public/BANK/PMC/2026/xml/element/ack/PMC004xxxxxx
    74338     74338   1189408
/share/Public/BANK/PMC/2026/xml/element/ack/PMC005xxxxxx
    79362     79362   1269792
/share/Public/BANK/PMC/2026/xml/element/ack/PMC006xxxxxx
    89577     89577   1433232
/share/Public/BANK/PMC/2026/xml/element/ack/PMC007xxxxxx
    88049     88049   1408784
/share/Public/BANK/PMC/2026/xml/element/ack/PMC008xxxxxx
    99870     99870   1597920
/share/Public/BANK/PMC/2026/xml/element/ack/PMC009xxxxxx
   112118    112118   1793888
/share/Public/BANK/PMC/2026/xml/element/ack/PMC010xxxxxx
   117292    117292   1993964
/share/Public/BANK/PMC/2026/xml/element/ack/PMC011xxxxxx
   179586    179586   3052962
/share/Public/BANK/PMC/2026/xml/element/ack/PMC012xxxxxx
   163364    163364   2777188
```
1100991論文。

```sh
$ for dir in *; do cd $dir; pwd; ls|wc; cd ../; done           
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC000xxxxxx
       95        95      1425
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC001xxxxxx
     1322      1322     21152
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC002xxxxxx
    27892     27892    446272
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC003xxxxxx
    72514     72514   1160224
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC004xxxxxx
    86909     86909   1390544
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC005xxxxxx
    87129     87129   1394064
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC006xxxxxx
    98675     98675   1578800
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC007xxxxxx
    91319     91319   1461104
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC008xxxxxx
   106733    106733   1707728
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC009xxxxxx
   125475    125475   2007600
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC010xxxxxx
   138561    138561   2355537
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC011xxxxxx
   193707    193707   3293019
/share/Public/BANK/PMC/2026/xml/element/material_method_other/PMC012xxxxxx
   174186    174186   2961162
```
1204517論文。

ファイルクリーニング後のファイルリスト: /Volumes/Public/BANK/PMC/2026/xml/element/{ack|material_method_other}/xml.PMC\<NNN\>xxxxxx.element.{ack|material_method_other}.filelist.csv

\<NNN\>は"000"~"012"。

XMLクリーニング:
xmlタグの除去等のクリーニングを行う。-> タグを落とすとタームが接続されるので要素間に空白を挿入する必要がある。xmllintでは面倒なのでxtqとawkを使って整形する。
余分な空白が入ってもstanzaのパースに影響はない。

NER実行（完了）:

以下はXMLクリーニングからNERまで一気に行うスクリプト例（stanzaを利用可能にしておくこと）：

```sh
xtq in=PMC466942.xml buff=100000000 -pBS -n|grep -e '\[Ty16\]' | awk -F']]]' '{print $5}' \
| /Users/kouamano/gitsrc/PMC-NER/2026/exec_command/stanza-cli-S.py --ner > /Users/kouamano/tmp/xtq.txt.ner
```

一旦、xmlタグ除去テキストを作成する場合は /Volumes/Public/BANK/PMC/2026/xml/element/{ack|material_method_other}/ 配下に xxx.xml.txt として作成する。

スクリプト: /Volumes/Public/BANK/PMC/2026/exec_command/{ner_ack|ner_matmeth}_PMC\<NNN\>

結果: /Volumes/Public/BANK/PMC/2026/ner/element/{ack|material_method_other}/PMC\<NNN\>xxxxxx/PMC*.xml

データ量（参考）: ack/PMC012xxxxxx で1.3GB、予想量：（ack,mat_meth合わせて）7G

#### NERラベル付与の確認
タグ付与が想定（別資料:研究リソーストラッキングシステム.pptx）通りか確認する。

#### 機関名記載の確認
元論文（ack,mat_methの抽出部分）に対してgrepで"Kagoshima University"を検索：
```
/share/Public/BANK/PMC/2026/search/Kagoshima_Univ/
```
- ack 177論文
- mat_meth 189論文

チェックはコンパウンド作成後。

少なくとも何件かはキャッチできているのでよしとする@PMC002xxxxxx。
```
$ find . -type f -name '*con.json'|xargs grep -i 'Kagoshima'

./PMC2811839.con.json:			"Kagoshima University",
./PMC2811839.con.json:			"Kagoshima University",
./PMC2811839.con.json:			"Kagoshima University",
./PMC2396877.con.json:			"H Kagoshima",
```

### コンパウンド作成とクラスラベル付与
NERのラベルを見て結合する。
- 対象ラベル：FAC,GPE,LOC,NORP,ORG,PERSON,PRODUCT,WORK_OF_ART
  - クラス：
    - 地域等：GPE,LOC
    - 組織等：NORP,ORG
    - 施設・設備：FAC
    - ツールまたはリソース：PRODUCT,WORK_OF_ART
    - 人名：PERSON
- 形容ラベル：CARDINAL,ORDINAL,QUANTITY

#### コンパウンド自動作成
まずは、連続する同一NERラベルで結合する。
Wolframを用いて10万件で2時間程度。1000件でも10分程度。ほとんどがNASのファイルR/W時間なのでどのツールを使っても並列化・高速化困難。（計算そのものは1~2分で終わる模様）

- コンパウンド文（con）
- 構文（品詞列）パターン（uxn）

スクリプト(ack): /Users/kouamano/gitsrc/PMC-NER/2026/exec_command/ack-compound-\<NNN\>.nb

スクリプト(matmeth): /Users/kouamano/gitsrc/PMC-NER/2026/exec_command/matmeth-compound-\<NNN\>.nb

結果(ack): /Volumes/Public/BANK/PMC/2026/ner/element/ack/PMC\<NNN\>xxxxxx/ 配下に複数種類のファイル、有効件数：1,099,111件

結果(matmeth): /Volumes/Public/BANK/PMC/2026/ner/element/material_method_other/PMC\<NNN\>xxxxxx/ 配下に複数種類のファイル、有効件数：1,202,660件


例外: 処理できないファイルがある模様、確認しておく。 → 0バイトファイルとなっている
- matmeth-compound-008.nb
  
  login to qnap
  ```
  $ cd /share/Public/BANK/PMC/2026/ner/element/material_method_other/PMC008xxxxxx
  $ find . -type f -name '*con.json'| wc
    106733    106733   2348126 #ファイルは全て作成されている
  $ find . -type f -name '*con.json' -size 0
    ./PMC8257503.con.json #JSONコンバートできなかったものは空ファイルになっている
  $ find . -type f -name '*uxn.json' -size 0
    ./PMC8257503.uxn.json #uxnも同じ
  ```

- matmeth-compound-011.nb
  
  login to qnap
  ```
  $ cd /share/Public/BANK/PMC/2026/ner/element/material_method_other/PMC011xxxxxx
  $ find . -type f -name '*con.json'| wc
    193707    193707   4455261 #ファイルは全て作成されている
  $ find . -type f -name '*con.json' -size 0|wc
    929       929     21367 #JSONコンバートできなかったものは空ファイルになっている
  $ find . -type f -name '*uxn.json' -size 0|wc
    929       929     21367 #uxnも同じ
  ```

- matmeth-compound-012.nb
  
  login to qnap
  ```
  $ cd /share/Public/BANK/PMC/2026/ner/element/material_method_other/PMC012xxxxxx
  $ find . -type f -name '*con.json'| wc
    174186    174186   4006278 #ファイルは全て作成されている
  $ find . -type f -name '*con.json' -size 0|wc
    927       927     21321 #JSONコンバートできなかったものは空ファイルになっている
  $ find . -type f -name '*uxn.json' -size 0|wc
    927       927     21321 #uxnも同じ
  ```

- ack-compound-011.nb

  login to qnap
  ```
  $ cd /share/Public/BANK/PMC/2026/ner/element/material_method_other/PMC011xxxxxx
  $ find . -type f -name '*con.json'| wc
    179586    179586   4130478 #ファイルは全て作成されている
  $ find . -type f -name '*con.json' -size 0|wc
    1563      1563     35949 #JSONコンバートできなかったものは空ファイルになっている
  $ find . -type f -name '*uxn.json' -size 0|wc
    1563      1563     35949 #uxnも同じ
  ```

- ack-compound-012.nb
  
  login to qnap
  ```
  $ cd /share/Public/BANK/PMC/2026/ner/element/ack/PMC012xxxxxx
  $ find . -type f -name '*con.json'| wc
    163364    163364   3757372 #ファイルは全て作成されている
  $ find . -type f -name '*con.json' -size 0|wc
    317       317      7291 #JSONコンバートできなかったものは空ファイルになっている
  $ find . -type f -name '*uxn.json' -size 0|wc
    317       317      7291 #uxnも同じ
  ```

#### コンパウンドと付与されたラベルの確認（カタログ化）

参考: https://github.com/kouamano/REPO-NER

事前集計: compound-federation-{ack|matmeth}-\<num\>.nb

結果: ner/element/{ack|material_method_other}/*json

統合集計: 以下のnbで方法考案中。
- compound-federation-all-all.nb
  
  調整:
  - カンマ、スペース等で切られたものを接合すると、"..., ..., and ..."も接合されるのでどうするか。

  抽出:
  - ラベルが"O" (Other) 以外のものを抽出する。
 
  集計:
  - 有効ドキュメント数
  - NE数
  - 同一NEに対するラベルの確認
  - ラベル数
  
  設定:
  - 対象ラベルを決める
