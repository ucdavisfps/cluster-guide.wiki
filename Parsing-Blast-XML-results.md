In order to parse blast results, we will use the blast xml parser here: https://github.com/pjotrp/blastxmlparser

    gem install --user-install bio-blastxmlparser

Then, in order to make it available, we need to add it to the path. Add this to your ~/.bashrc file:

    if which ruby >/dev/null && which gem >/dev/null; then
        PATH="$(ruby -rubygems -e 'puts Gem.user_dir')/bin:$PATH"
    fi

More info here: http://guides.rubygems.org/faqs/#user-install