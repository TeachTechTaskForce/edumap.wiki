# Precompiling assets
Sometimes heroku tries to use cached versions of javascript/css. In this case assets need to be precompiled and included in the github repo that is pushed to heroku (`app/assets` directory)

The relevant command is `bundle exec rake assets:precompile`.