- [NFTをUnityで表示する](https://qiita.com/1221_japan/items/620f8b1aff5a26c94341)
  - これを読むと「コントラクトアドレス」と「トークンID」が分かれば画像は表示できるぽい
```
例)
contractaddress : 0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756
tokenID : 40913
```
- Ethereumと接続し、tokenURIを取得する。
  - これはEthereumに「コントラクトアドレス」と「トークンID」を渡せばtokenURIが取得出来ると書いてあるんだと思う。
  - ↑APIがあるのか？JSONで返るのか？そこがまだ良く分からない。(この辺か？[EthereumノードにJSON-RPC API経由でアクセスする](https://qiita.com/kanehara/items/5f09401813b52a326ac5))
  - そしてこれは画像ではない。画像はEthereumが持っているわけではなくIPFS が持っているんだと思う

[IPFS Core](https://richardschneider.github.io/net-ipfs-core/)
