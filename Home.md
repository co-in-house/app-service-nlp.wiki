Welcome to the app-service-nlp wiki!


heroku deploy手順 [参考](https://qiita.com/redpanda/items/a056daea48b545250ce7)

```
$ heroku login
$ heroku create
$ heroku stack:set heroku-18
$ heroku config:set WEB_CONCURRENCY=1 # 経緯: https://qiita.com/yo-iida/items/20e86e913000f6d080ca
$ git push heroku master
$ heroku apps:rename app-service-nlp
$ git remote rm heroku
$  heroku git:remote -a app-service-nlp

$ curl -X POST -H "Content-Type: application/json" --data '{"word1": "勉強", "word2": "学習"}' https://app-service-nlp.herokuapp.com/word_similarity 
```
https://devcenter.heroku.com/articles/renaming-apps#updating-git-remotes

docker deploy手順 [参考]（https://qiita.com/kai_kou/items/e78b546b9820c7d8f1f9）

```
curl -X POST -H "Content-Type: application/json" --data '{"word1": "勉強", "word2": "学習"}' localhost:5000/word_similarity
```