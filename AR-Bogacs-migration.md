## Questions

* `activerecord-bogacs` depends on `atomic` (see https://github.com/kares/activerecord-bogacs/blob/master/activerecord-bogacs.gemspec#L21) which has been deprecated and merged into https://github.com/ruby-concurrency/concurrent-ruby. Can we change the dependency?

## TODO

* Bump major version to v4.0.0
* Set properties to default to Bogacs (see https://github.com/kares/killbill-plugin-framework-ruby/commit/c23f7958c12b2c4f9be71a24bc57482efe9205a1). Moving forward, the shouldn't have to specify pool configuration options. We should make sure to add a note in the release notes (https://github.com/killbill/killbill/wiki/Kill-Bill-version-migration-path).