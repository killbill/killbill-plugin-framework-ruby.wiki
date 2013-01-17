Create a Gemfile, with the gem name, e.g. 'klogger':

    source "http://rubygems.org"
    gem 'klogger', '= 1.0.0.beta'

Run `bundle install --without development --path=.`


If you want to bundle gems not published to Rubygems:

    gem build *.gemspec
    mkdir -p /tmp/foo/gems && cp *.gem /tmp/foo/gems/
    cd /tmp/foo && gem generate_index
    echo 'source "file:///tmp/foo"' >> Gemfile