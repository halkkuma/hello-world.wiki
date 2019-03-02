
|タイトル  |ソース  |参考|
|---|---|---|
| 行方向にコンカチ|games = pd.concat((season_dresults, tourney_dresults), axis=0, ignore_index=True)|
| indexのリセット|games.reset_index(drop=True, inplace=True) | http://ailaby.com/reset_index/|
| 特定列の値の置換| games['WLoc'] = games['WLoc'].map({'A': 1, 'H': 2, 'N': 3})| |
| 各列or各行に関数適用|games.apply(lambda x: xの式, axis=1) | |
| ★練習問題| games.apply(lambda r: '_'.join(map(str, [r['Season']]+sorted([r['WTeamID'],r['LTeamID']]))), axis=1)| |
| for文とif文の合わせ技 + 辞書内要素の一括指定| seeds = {**seeds, **{k.replace('2018_','2019_'):seeds[k] for k in seeds if '2018_' in k}}| |
|辞書の一部を表示 | {display({key: seeds[key]}) for key in sorted(seeds, key=seeds.get, reverse=False)[:2]}| https://stackoverflow.com/questions/16644623/iterating-through-a-dictionary-for-x-number-of-times|
|groupbyとas_indexの説明 | df.groupby(['city', 'food'], as_index=False).mean()| https://qiita.com/propella/items/a9a32b878c77222630ae|
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |

