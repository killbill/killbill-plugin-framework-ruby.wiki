# Build

`rvm use ruby-1.9.3-p194  ` 
`bundle install  `
`rvm use jruby-1.7.3  `     
`bundle install  ` 
`jbundle install  `


# Tweak to Gemfile to use existing code instead of gem

For instance to refer to killbill-plugin-framework-ruby from a given payment plugin: Open the gemspec
`
+gem 'killbill', :path => '../killbill-plugin-framework-ruby'
`