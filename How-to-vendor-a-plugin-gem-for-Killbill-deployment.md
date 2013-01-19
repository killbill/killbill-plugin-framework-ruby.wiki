Create a Gemfile, with the gem name, e.g. 'klogger':

    source "http://rubygems.org"
    gem 'klogger', '= 1.0.0.beta'

Run `bundle install --without development --path=.`


If you want to bundle gems not published to Rubygems:

    rvm use jruby
    gem build *.gemspec
    mkdir -p /var/tmp/local_gem_repo/gems
    cp *.gem /var/tmp/local_gem_repo/gems/
    cd /var/tmp/local_gem_repo && gem generate_index
    cd - && echo 'source "file:///var/tmp/local_gem_repo"' >> Gemfile
