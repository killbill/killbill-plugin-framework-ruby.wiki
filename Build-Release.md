# Build and Release for killbill-plugin-framework-ruby

Instructions to build/package/release  killbill-plugin-framework-ruby:

## Build
`> rvm use jruby-1.7.3` # switch for correct jruby version  
`> bundle install` # install dependency gems for killbill-plugin-framework-ruby   
`> jbundle install` # install java dependencies  

## Package
`> rm pkg/*; rake build` # build new gem  

## Release
1. Make sure all tests pass `> rake spec`  
2. Bump version in `Version` file   
3. `> rake release` # release new [killbill gem](https://rubygems.org/gems/killbill)

# Development Instruction for Ruby plugin

When developing a new PAYMENT or NOTIFICATION plugin, there are usually two parts:
1. Self contained development/test for that plugin, where one write the code and a set of spec tests
2. Integration with the java world. 

This section describes some steps to take for the both of those steps: 

## Link to current killbill-plugin-framework-ruby repo

If the development of the ruby plugin requires updating the killbill-plugin-framework-ruby, one can add a link to current repo from the Gemfile. For instance in the `Gemfile` and assuming both repo are on the same level:
`gem 'killbill', :path => '../killbill-plugin-framework-ruby'`