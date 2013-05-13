A Fire.app project is compatible to [serve](http://get-serve.com/) project. If you (or your partner) know some Heroku-fu, you can deploy your project to Heroku.

1. Put [Gemfile](https://github.com/handlino/fire-app-sample-project/blob/master/Gemfile) and [config.ru](https://github.com/handlino/fire-app-sample-project/blob/master/config.ru) in your project. you can also find it in [fireapp_heroku_config](https://github.com/handlino/fireapp_heroku_config/tree/master/templates/project)
2. run `gem install bundle` if you do not have bundler.
3. run `bundle install`.
4. run `heroku create -s cedar`. get the name of your app name
5. `git init`
6. `git remote add heroku git@heroku.account_name:app_name.git`
7. git commit your project.
8. run `git push heroku master`.

Install compass extension in 

