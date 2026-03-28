# 手順

## ① Dockerfileを作成

```Dockerfile
FROM alpine

WORKDIR /app

VOLUME /data

CMD ["sh"]
```

---

## ② イメージをビルド

```bash
docker build -t volume-test .
```

---

## ③ コンテナ起動（ボリュームを明示しない場合）

```bash
docker run -it --name test1 volume-test
```

---

## ④ ファイル作成

```sh
echo "Hello from Dockerfile volume" > /data/test.txt
cat /data/test.txt
```

---

## ⑤ コンテナ削除

```bash
docker rm -f test1
```

---

## ⑥ 再度起動して確認（重要）

```bash
docker run -it --name test2 volume-test
```

```sh
cat /data/test.txt
```

👉 **ファイルは消えています**

---

# 🤔 なぜ消えたのか？

`VOLUME /data` を書いた場合👇

👉 **匿名ボリューム（anonymous volume）が自動作成される**

つまり：

* コンテナごとに別のボリューム
* 名前がない
* 再利用されない

---

# 🔍 確認してみる

```bash
docker volume ls
```

👉 変な名前のvolumeが増えているはず

---

# ✅ 名前付きボリュームを使う正しい方法

ここが本質です👇

---

## ⑦ 名前付きボリュームを指定して起動

```bash
docker run -it --name test3 \
  -v my-volume:/data \
  volume-test
```

---

## ⑧ ファイル作成

```sh
echo "Persistent data" > /data/test.txt
```

---

## ⑨ コンテナ削除

```bash
docker rm -f test3
```

---

## ⑩ 再利用

```bash
docker run -it --name test4 \
  -v my-volume:/data \
  volume-test
```

```sh
cat /data/test.txt
```

👉 **今度は残っている！**

---

# 🎯 まとめ（超重要）

| 方法                  | 結果              |
| ------------------- | --------------- |
| DockerfileのVOLUMEだけ | 匿名ボリューム（再利用不可）  |
| docker runで `-v` 指定 | 名前付きボリューム（再利用可） |

---

# 🧠 実務での考え方

### ❌ よくある誤解

* DockerfileにVOLUME書けばOK

### ✅ 正しい設計

* Dockerfile → 保存場所を宣言
* 実行時（run / compose） → ボリュームを指定
