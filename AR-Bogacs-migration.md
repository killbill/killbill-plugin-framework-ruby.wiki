Working branch: https://github.com/killbill/killbill-plugin-framework-ruby/tree/kares-performance

## Questions

* `activerecord-bogacs` depends on `atomic` (see https://github.com/kares/activerecord-bogacs/blob/master/activerecord-bogacs.gemspec#L21) which has been deprecated and merged into https://github.com/ruby-concurrency/concurrent-ruby. Can we change the dependency?
* I've merged https://github.com/kares/killbill-java-parser/tree/jruby-enum-bug-work-around locally (not pushed yet) and re-generated the JRuby bridge classes to work-around the JRuby Enum bug (https://github.com/killbill/killbill-plugin-framework-ruby/pull/17).
 * Bug has been fixed in 1.7.20. Can we keep the workaround nonetheless? Any impact/downside?
 * Is it in 9k-pre1?

## TODO

* Bump major version to v4.0.0
* Set properties to default to Bogacs (see https://github.com/kares/killbill-plugin-framework-ruby/commit/c23f7958c12b2c4f9be71a24bc57482efe9205a1). Moving forward, the shouldn't have to specify pool configuration options. We should make sure to add a note in the release notes (https://github.com/killbill/killbill/wiki/Kill-Bill-version-migration-path).