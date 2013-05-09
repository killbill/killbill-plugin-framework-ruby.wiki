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

## Installing a local version of that gem
`> gem uninstall killbill` # uninstall current version(s)  
`> gem install --local pkg/killbill-<version>.gem` # install from local package


# Development Instruction for Ruby plugin

When developing a new PAYMENT or NOTIFICATION plugin, there are usually two parts:
1. Self contained development/test for that plugin, where one write the code and a set of spec tests
2. Integration with the java world. 

## Ruby Versions

The ruby plugin should only require a ruby version and not a jruby version when testing that plugin in standalone-- for e.g when running the spec tests. However when integrating with java world and also during the release, one should switch to a jruby version-- similar to the ne used above.

## Link to current killbill-plugin-framework-ruby repo

If the development of the ruby plugin requires updating the killbill-plugin-framework-ruby, one can add a link to current repo from the Gemfile. For instance in the `Gemfile` and assuming both repo are on the same level:
`gem 'killbill', :path => '../killbill-plugin-framework-ruby'`

That step allows to iterate thriugh both the ruby plugin and killbill-plugin-framework-ruby  without having to reinstall the killbill-plugin-framework-ruby  gem each time we make modifications.

## Debugging using irb

When debugging one can use irb and in oder to see the java classes, the CLASSPATH needs to be exported before starting irb:
`> rvm use jruby-1.7.3`
`> export CLASSPATH=<killbill-api.jar>:<killbill-util:tests.jar>`
`> irb`

## Package of the plugin

1. Make sure the link to the killbill-plugin-framework-ruby in the Gemfile is removed otherwise the `killbill` gem will not be part of the package
2. Make sure the latest `killbill` gem has been installed. 
3. Build gem and package `rake killbill:clean; rake build; rake killbill:package` 
