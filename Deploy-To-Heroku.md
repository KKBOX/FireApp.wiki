A Fire.app project is compatible to [serve](http://get-serve.com/) project. If you (or your partner) know some Heroku-fu, you can deploy your project to Heroku.

1. Put [Gemfile](https://github.com/handlino/fire-app-sample-project/blob/master/Gemfile) and [config.ru](https://github.com/handlino/fire-app-sample-project/blob/master/config.ru) in your project.
2. run `gem install bundle` if you do not have bundler.
2. run `bundle install`.
2. run `heroku create -s cedar`.
3. git commit your project.
4. run `git push heruko master`.
