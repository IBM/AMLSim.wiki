
# Normal Transaction Behavior Models


# A. Normal Agent (Account) Behavior Model

## A1. Single transaction

- An account sends a large amount of money to another account.
  - Example: Purchase of a house, car or other expensive merchandises.
  - The originator or beneficiary can be a company or an institution.

## A2. Fine-grained model

- An account frequently sends money to another account with close relationships.
  - Example: FamilyCo-worker
  - The amount and date are defined randomly.

## A3. Fan-out

- A trusted account sends money to other accounts.
  - Example: Company --> Employees (salary)

## A4. Fan-in

- A trusted account receives money from other accounts.
  - Example 1: Citizen --> Government (taxes or public utility charges)
  - Example 2: Supporter --> Organization (donations)

## A5. Mutual

- Near to cycle, but each transaction does not fit the AML rules.
  - Transaction dates may have a great difference.
  - Loan or debt.

## A6. Forward

- When a (trusted) account receives money, it sends other accounts immediately.


## A7. Periodical

- Send (almost) the same amount of money to the same account periodically.
  - ex. Allowance or salary
  - The originator and beneficiary should have close relationships.




----------
B. Fraud Transaction Model
![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856060819_image.png)


B1. Fan-out (single sender and multiple receivers)
  A suspicious subject account (main account of the fraud transactions) sends (large or rounded amount of) money to other multiple accounts.

Parameters: 

- simulation step range (start - end)
- transaction scheduling model
  - simultaneous
  - sequential with the fixed interval
  - random



![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856097620_image.png)


B2. Fan-in (multiple senders and single receiver)
  Suspicious accounts send large or rounded amount of money to the subject account.






B3. Cycle

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856154751_image.png)


 The group accounts send same (or near) amount of money in sequence. Cycle fraud transactions starts with the subject account.







B.4 n:m (to be implemented)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856187156_image.png)


 Multiple accounts send money to other multiple accounts. The sender accounts may have unobvious relationships.








B5. Stacked n:m (to be implemented)

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546856218795_image.png)


 Sequential n:m patterns.









----------
Output File Format


- Transactions (tx.csv) and Cash transactions (cash_tx.csv)
  - Transaction ID
  - Sender ID
  - Receiver ID
  - Transaction type
  - Number of aggregated transactions (should be 1)
  - Transaction amount
  - Start simulation timestamp
  - End simulation timestamp
- Alerts (alerts.csv)
  - Alert ID
  - Transaction ID
  - Sender account ID
  - Sender customer ID
  - Transaction date (YYYYMMDD)
  - Alert type
  - Account organization type
  - Fraud or not
- Accounts (accounts.csv)
  - Account ID
  - Customer ID
  - Initial balance
  - Start timestamp
  - End timestamp
  - Country code
  - Business type
  - Suspicious flag
  - Fraud flag
  - modelID



----------
An example of transaction network


Parameters
- Number of accounts (vertices): 1M
- Number of transactions (edges): 1,755,372
- Fraud patterns
  - triangles: 200
- False alert patterns
  - fan-in (3 leaves): 1000
  - fan-out (3 leaves): 1000


Statistics
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546868825857_deg.png)
![Number of Transactions](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546868836980_count.png)
![Number of Alert Patterns](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546868848387_alert.png)

![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546868861398_diameter.png)
![WCC Size Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546868866406_wcc.png)
![Clustering Coefficient](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546868872933_cc.png)




GPML Results
![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1546833696209_200_2000_2M_de5_f1.png)


cycle を足すと、precision が上がり、F1-score も少し向上する、ただし一番良いのは 1-hop egonet と PageRank（F1: 0.42, precision: 0.30）
1-hop Egonet に cycle を足すとモデル性能が上がるが、最終的なモデル性能は PageRank を足すと一番良くなる


----------
決定的な model performance を出す transaction network の生成

これからの課題として、メタデータを作っておけば、精度を把握・コントロールできるはず
リバースエンジニアリングによって、目標とする特徴量からネットワークを作ることは可能か？
特徴量を設計すれば決定的に合うはず


課題
- １種類の Fraud pattern を追加しても、precision, recall が 100% にならない
  - 例えば cycle だけを fraud pattern として追加しても、base となる transaction network で cycle が多数存在していると false positive が増える
  - Fan-in/out も同様で、例えば hub を false positive としてしまう


TODO
[ ] Network generator 後（AMLSimulator 前）の base network の Cycle の数をカウントする
[ ] Cycle を余分に作らないようにするには

Baseline の model performance からどれだけ上がるのか？
Cycle を増やせば線形に F1-score が増えるのか？

- 例えば、「F1-score を0.25 から 0.5にしたい」ができるのか？どうやって cycle を足せば良いのか？
  - 75個の cycle pattern のうち 25個は transaction feature のみで検出できる
  - それと完全に独立して、cycle のみで検出できるパターンが25個（合計50個）
    - cycle で見つかる 25個のうち10個は egonet でも見つかる
  - その場合は recall は２倍になる、precision は？
- 実際は Egonet, PageRank, Label propagation などは独立ではない
  - 線形和になるのか、
  - まず単純なケースからベン図などで例を出しながら考えていく

ある Fraud が、どの特徴量で見つかるのか？
一つだけなのか、複数必要なのか、どちらでも見つけられるのか？
XGBoost, LightGBM などで特徴量の重みが出てくる
例えば、Cycle が 0.8 だった場合は？マイナスの特徴量もある

目標：Recall を大きく保って（例：0.7 以上）、precision をなるべく増やしていく
パラメータサーベイ（入力ファイルの読み込みから GPML の結果出力までのパイプライン）を自動化するには

- ini ファイルに書かれていたパラメータをコマンドラインでも指定できるように
- あるいは batch 実行用の Python/Shell スクリプトを作成
- 検証すべきパラメータ
  - Number and type of fraud patterns
  - Number and type of false alert patterns
  - Number of total accounts
  - Number of base transactions (excludes alert patterns)


ヒューリスティックスに実行する（このパラメータを大きくすると、false positive が減るなど）

[ ] 以下のヒューリスティックスの根拠、原因を検証する
- fraud pattern として cycle を使う場合は、長さが短い方が良い（長さ3が一番 recall が高い）
  - 結局は三角形だが、1-hop Egonet だけでいいのでは？
    - ただしその場合 1-hop Egonet が効きすぎて False positive が増えてしまうので cycle が必要
  - 五角形では、cycle だと三角形、四角形の false positive も見つかり、 precision が上がらない
    - 長さだけを見れば明らかだが、他の cycle feature が問題を起こしているかもしれない
    - 特徴量の重みを見ればわかるはず（eli5 ライブラリで feature importance が分かる）
- 1M account に対して fraud pattern の数は 200 が丁度良い
  - fraud pattern が少なすぎると recall が安定しなくなる
  - 多すぎると recall が低いまま（0.4〜0.5 くらいまで落ち込む）


----------
データサイズ・グラフの密度による GPML 結果の変化

27,770 accounts (vertices), 100 fraud patterns (triangles), 1000 false alert patterns (fan-in/out)


Sparse: 55,963 transactions (edges)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033584904_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033593661_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033598625_diameter.png)


In sparse network, the degree distribution follows the power-law (like scale-free network).
The diameter transition is unstable while adding new transaction edges.


![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033607205_gpml.png)


The F1-scores are almost stable in many combinations of graph features. The recall value is mostly 1.0 while the precision is 0.18.


Medium: 90,457 transactions (edges)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033685982_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033694760_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033702156_diameter.png)


The degree distribution does not follow for some account vertices with small degrees (less than 5).

- The main reason 

The diameter decreases


![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033707944_gpml.png)


The results of GPML are more stable than those of the sparse network.
The best combinations with the largest F1-score have 1-hop Egonet and 2-hop Egonet features.



Dense: 161,299 transactions (edges)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033730825_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033739708_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033745386_diameter.png)


There are few accounts (vertices) with small degrees (less than 10).
The diameter constantly decreases, and the average distance is almost stable with consistency.



![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547033752800_gpml.png)


The recall does not drastically change (from 0.8 to 1.0) with almost all combinations of graph features.
With 1-hop Egonet features, the precision and F1-score increases a little.


Very dense: 275,356 edges (transactions)

![Transaction Count](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034662927_count.png)
![Degree Distribution](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034432802_deg.png)
![Diameter and Average Distance](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034655789_diameter.png)



![GPML Result](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547034444744_gpml.png)




----------

50 fraud patterns, 270,402 transactions

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547035583605_gpml.png)


In fewer fraud patterns, GPML results (precision, recall and F1-score) are mostly stable. The precision will not increase to more than 0.22.


200 fraud patterns, 282,845 transactions

![](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547035593827_gpml.png)


With more fraud patterns, some GPML results drastically change. In especially the combination of 1-hop Egonet, PageRank and undirected cycle features, the precision is exactly 1.0 but the recall is almost 0.


Problems

- The model performances (precision and F1-score) will not gain with graph features.
- In dense networks, few accounts have small number of neighbors (It does not follow the power-law).
- With dense networks, the precision increases with some graph feature combinations, but the recall drastically falls.


----------
GPML Results by Graph Size (Density) and Fraud Patterns


Number of Edges and Density

Common parameters:

- Number of vertices (accounts): 27,770
- Alert patterns: 100 triangles as fraud patterns and 1000 fan-in/out patterns as false alerts


![Sparse (56,021 transactions)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101376012_results.png)
![Medium (96,463 transactions)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101462258_results.png)
![Dense (160,970 transactions)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101496365_results.png)

![239,385 transactions](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101849850_results.png)
![276,359 transactions](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101873002_results.png)


 
 In dense transaction networks, the combinations which yield the largest precision is undirected cycle feature, but the recall drops to around 0.2.
（密度が低すぎても高すぎても recall が落ちる…160K edges くらいが一番良い）
 

Number of Fraud Patterns and False Alerts

Common parameters:

- Number of vertices (accounts): 27,770
- Number of edges (transactions): 160K
- Fraud pattern: Triangle (3-length cycle)


![50 fraud patterns (500 false alerts)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101686075_results.png)
![100 fraud patterns (1,000 false alerts)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101714847_results.png)
![200 fraud patterns (2,000 false alerts)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101741099_results.png)


 The recall values are more stable with more fraud patterns (more than 0.8 with 200 fraud patterns). The graph feature combinations of undirected cycle and egonet gain the precision and F1-score.
（Fraud pattern の個数は多いほど安定するが、多すぎると現実的でなくなる）


Size of Fraud patterns (length of cycle patterns)

Common parameters:

- Number of vertices (accounts): 27,770
- Number of edges (transactions): 160K

100 fraud patterns and 1,000 false alerts

![Triangle (3-length cycles)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547101990437_results.png)
![Square (4-length cycles)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547102013082_results.png)
![Pentagon (5-length cycles)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547102043524_results.png)


200 fraud patterns and 2,000 false alerts

![Triangle](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119845190_results.png)
![Square](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119853101_results.png)
![Pentagon](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119861566_results.png)


The recall values are stable with the triangle fraud patterns. With the square and pentagon fraud patterns, the recall values drop to 0.4-0.5 for some features.
（cycle pattern の場合、長さは短い方が良い：三角形が最適、実際に cycle features が効いている
1,2-hop Egonet も precision, F1-score には効いているが、recall が低めになる
多くのケースで baseline のモデル性能が 0になっているので、graph feature を追加する効果はある）


Type of Fraud patterns

Common parameters:

- Number of vertices (accounts): 27,770
- Number of edges (transactions): 160K


![100 Pentagons (5-length cycles)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119572485_results.png)
![100 Fan-in/out (5 vertices)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119593374_results.png)



![200 Pentagons (5-length cycles)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119646159_results.png)
![200 Fan-in/out (5 vertices)](https://d2mxuefqeaa7sj.cloudfront.net/s_37CC3DD7D0454D6C437995325A6C58BABA15AC7EC584E3160003631DE7DD375E_1547119672182_results.png)


In fan-in/out fraud patterns, there are trade-offs between precision and recall values, and recall values dropped to 0.2-0.4 in some feature combinations.
（Cycle の代わりに fan-in/out を fraud pattern としても cycle feature が効くが、recall が落ちて不安定になる）



----------
LightGBM による GPML の判定結果と Feature importance の傾向

False positive となっている account は、transaction count と amount の合計が大きい

    Feature importance 409946: FP, 0.777704, {'count': 0.6087785216298652, 'amount': 0.3227848251720822, 'ego1_prop': 1.0579802771762368}
    Feature importance 949988: FP, 0.777704, {'count': 0.6087785216298652, 'amount': 0.3227848251720822, 'ego1_prop': 1.0579802771762368}
    Feature importance 378671: TP, 0.820603, {'count': 0.0742308900659508, 'amount': 0.00031189993566278773, 'ego1_prop': 1.2041893370402679, 'ego1_num': 0.24246143015174218}
    Feature importance 509949: TP, 0.820603, {'count': 0.0742308900659508, 'amount': 0.00031189993566278773, 'ego1_prop': 1.2041893370402679, 'ego1_num': 0.24246143015174218}

上二つの false positive サンプルは、1-hop Egonet 内に入っている suspicious account の割合（ego1_prop）の importance が大きいため、positive と判定された
count と amount（transaction feature）の importance が比較的大きいことも一因になっている


逆に amount が小さいために false negative となったサンプルも（2-hop Egonet）

    Feature importance 159825: FN, 0.478472, {'<BIAS>': 0.001986063710441041, 'amount': 0.4437500842593606, 'ego2_num': 0.36016792742775455}
    Feature importance 139547: FN, 0.357410, {'<BIAS>': 0.001986063710441041, 'amount': 0.4437500842593606, 'ego2_prop': 0.05525923463170371, 'ego2_num': 0.34795168345553035}
    Feature importance 87908: TP, 0.808629, {'count': 0.39139025234042135, 'ego2_num': 1.294738430791934}
    Feature importance 299997: TP, 0.808629, {'count': 0.39139025234042135, 'ego2_num': 1.294738430791934}


Undirected cycle features

- TP 238
- FP 637
- FN 51
- TN 270
    Feature importance 279481: TP, 0.820731, {'u_length_avg': 0.447996761107697, 'u_period_aver': 0.16915243552994924, 'u_amount_min': 0.0031843577135793055, 'u_sar': 1.2836389613994552}
    Feature importance 718969: TP, 0.827768, {'u_period_max': 0.04751622942798936, 'u_amount_avg': 0.00615215271957556, 'u_amount_min': 0.012649849274193908, 'u_sar': 1.5043986571288337}
    Feature importance 409896: FP, 0.820731, {'u_length_avg': 0.447996761107697, 'u_period_aver': 0.16915243552994924, 'u_amount_min': 0.0031843577135793055, 'u_sar': 1.2836389613994552}
    Feature importance 49834: FP, 0.820731, {'u_length_avg': 0.447996761107697, 'u_period_aver': 0.16915243552994924, 'u_amount_min': 0.0031843577135793055, 'u_sar': 1.2836389613994552}
    Feature importance 949984: FN, 0.175378, {'count': 2.0859215350017273, 'u_amount_avg': 0.07714285714285704, '<BIAS>': 0.0004694356540973013, 'u_amount_min': 0.2999999999999991, 'u_period_aver': 0.4010328033041747}
    Feature importance 419663: FN, 0.175378, {'count': 2.0859215350017273, 'u_amount_avg': 0.07714285714285704, '<BIAS>': 0.0004694356540973013, 'u_amount_min': 0.2999999999999991, 'u_period_aver': 0.4010328033041747}
    Feature importance 59893: TN, 0.175378, {'count': 2.0859215350017273, 'u_amount_avg': 0.07714285714285704, '<BIAS>': 0.0004694356540973013, 'u_amount_min': 0.2999999999999991, 'u_period_aver': 0.4010328033041747}
    Feature importance 628101: TN, 0.175378, {'count': 2.0859215350017273, 'u_amount_avg': 0.07714285714285704, '<BIAS>': 0.0004694356540973013, 'u_amount_min': 0.2999999999999991, 'u_period_aver': 0.4010328033041747}



