Welcome to the friend wiki!

# 日記
## GUIツールでイメージを具体化
![image](https://cloud.githubusercontent.com/assets/20659491/23413198/5c181bdc-fe1b-11e6-869c-31d963e7e109.png)

## チケット作成する

## チケットを消化する

## 考え方を変える

###【課題】FacebookAPIから完全に友達を読み込めなさそう
* Wantedlyとか、一覧読み込んでそうなサービスはある。できるのでは？
* そもそもAPIに依存しない別ルート探すべき？

→アプローチ変えてみる

#### 今まで
* アプリ内ですることはメモのみ
* Social情報はAPIから自動で取得

![image](https://cloud.githubusercontent.com/assets/20659491/23689311/1988f510-03fd-11e7-8e0e-c6a741fab83d.png)
```
[friend]
name
..other info

[Facebook]
info
--
={API}=>friend

[Twitter]
info
--
={API}=>friend

--
API
={data}=>friend
```

#### これから
* アプリ内ですることはメモと、 **友達申請・フォロー**
* アプリ内でSocial状況を管理する。最低限現在の友達状況くらいはAPIとかで見に行くべき？

![image](https://cloud.githubusercontent.com/assets/20659491/23689419/c7650d2c-03fd-11e7-88c6-265c56c1458f.png)

```
[user]
name
..other info
facebook_id
twtter_id
--
connect
={Friend.new}=>friend

[friend]
name
..other info
facebook_id
twtter_id
--
connect
={Friend.new}=>friend_A

[friend_A]
name
..other info
facebook_id
twtter_id
--
connect
={Friend.connect}=>user
```

# 懸念
* APIで読み込めなければ、一人では使えない。登録者数が鍵になることに気づいた、、