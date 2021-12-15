ゲーム「Library Of Ruina」のMOD第1弾です。以下のMODを個別に追加します。

- [Invalid Gifts Remover](#Invalid-Gifts-Remover)
- [Invalid Passives Remover](#Invalid-Passives-Remover)

# Invalid Gifts Remover

セーブデータに保存されている、**無効な戦闘表象を削除します**。

この「無効な戦闘表象」は以下の状況で確実に発生し、ゲームを起動して「続きから」を選択しても先に進めなくなる不具合が発生します。

- 戦闘表象を追加しているMODを導入した時。
- かつ、その戦闘表象を入手した状態でセーブデータが保存された時。
- かつ、そのMODを無効化または削除した状態でゲームを起動した時。

# Invalid Passives Remover

セーブデータに保存されている、**コアページに帰属中の無効なパッシブを削除します**。

この「無効なパッシブ」は以下の状況で発生する可能性があり、ゲームを起動して「続きから」を選択しても先に進めなくなる、コアページ編集ができなくなるといった不具合が発生します。

- 帰属可能なパッシブを追加しているMODを導入した時。
- かつ、そのパッシブを他のコアページに帰属した状態でセーブデータが保存された時。
- かつ、そのMODを無効化または削除した状態でゲームを起動した時。

# 使用方法

修正機能ごとにMODをフォルダ分けしています。それぞれのフォルダをBaseMods直下に配置することで動作します。

```
[RuinaBugfixMods-bin-x.x.x]
├ [InvalidGiftsRemover] ←このフォルダをBaseMods直下に配置する
│  └[InvalidGiftsRemover.dll]
├ [InvalidPassivesRemover] ←このフォルダをBaseMods直下に配置する
│  └[InvalidPassivesRemover.dll]
└ [README(ja).txt]
```