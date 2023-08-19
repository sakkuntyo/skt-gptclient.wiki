# 課金処理やサービスについて確認中
## stripe
- 継続支払いのキャンセルは stripe ではなく、gptclient (APIサーバー) から実施される必要がある
https://support.stripe.com/questions/cancelling-a-subscription-made-through-stripe?locale=ja-JP

- 顧客から支払い状況を確認する方法がわからない
  - 重複した支払いを避けたい。
  - APIサーバー側でも顧客の支払い状況を確認したい

## PayPal
- もしかしたらこっちの方が使いやすい？