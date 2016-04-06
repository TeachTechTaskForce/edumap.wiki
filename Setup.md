
# Setup

## OSX

    # install brew
    # http://brew.sh/
    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

    # install ruby/rails
    # https://gorails.com/setup
    echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
    brew install rbenv ruby-build
    source ~/.bash_profile
    rbenv install --verbose 2.2.3
    rbenv global 2.2.3
    gem install rails -v 4.2.4