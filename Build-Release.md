# Build and Release for killbill-plugin-framework-ruby

Instructions to build/package/release  killbill-plugin-framework-ruby:

## Build
`> rvm use jruby-1.7.3` # switch for correct jruby version  
`> bundle install` # install dependency gems for killbill-plugin-framework-ruby   
`> jbundle install` # install java dependencies  

## Package
`> rm pkg/*; rake build` # build new gem  

## Release
First bump version in `Version` file:    
`> rake release` # release new [killbill gem](https://rubygems.org/gems/killbill)

# Tweak to Gemfile to use existing code instead of gem

For instance to refer to killbill-plugin-framework-ruby from a given payment plugin: Open the gemspec
`
+gem 'killbill', :path => '../killbill-plugin-framework-ruby'
`