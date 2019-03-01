
|タイトル  |ソース  |参考|
|---|---|---|
| 行方向にコンカチ|games = pd.concat((season_dresults, tourney_dresults), axis=0, ignore_index=True)|
| indexのリセット|games.reset_index(drop=True, inplace=True) | http://ailaby.com/reset_index/|
| 特定列の値の置換| games['WLoc'] = games['WLoc'].map({'A': 1, 'H': 2, 'N': 3})| |
| 各列or各行に関数適用|games.apply(lambda x: xの式, axis=1) | |
| ★練習問題| games.apply(lambda r: '_'.join(map(str, [r['Season']]+sorted([r['WTeamID'],r['LTeamID']]))), axis=1)| |
| | | |
| | | |
| | | |