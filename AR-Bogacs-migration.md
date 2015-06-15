Working branches (**merged**):

* https://github.com/killbill/killbill-oss-parent/tree/kares-performance
* https://github.com/killbill/killbill-commons/tree/kares-performance
* https://github.com/killbill/killbill-platform/tree/kares-performance
* https://github.com/killbill/killbill/tree/kares-performance
* https://github.com/killbill/killbill-plugin-framework-ruby/tree/kares-performance
* https://github.com/killbill/killbill-litle-plugin/tree/kares-performance
* https://github.com/killbill/killbill-cybersource-plugin/tree/kares-performance
* https://github.com/killbill/killbill-analytics-plugin/tree/kares-performance

## Questions

* ~~`activerecord-bogacs` depends on `atomic` (see https://github.com/kares/activerecord-bogacs/blob/master/activerecord-bogacs.gemspec#L21) which has been deprecated and merged into https://github.com/ruby-concurrency/concurrent-ruby. *no explicit atomic gem nor concurrent-ruby gem dependency since [0.3.0](https://github.com/kares/activerecord-bogacs/commit/b70e798edfab7a93269f42d0dc8d391a63ba1e02)*~~ See [8987c3e4c165d1d946441a7bc5ee1d7142bac840](https://github.com/killbill/killbill-plugin-framework-ruby/commit/8987c3e4c165d1d946441a7bc5ee1d7142bac840).
* ~~Threads get blocked doing the RMI (JNDI) lookup under high concurrency (`Java::JavaxNaming::InitialContext.new.lookup(config[:jndi].to_s)`).~~ See [56751e958f3ac6c6afd6c037412dd706aec97794](https://github.com/killbill/killbill-plugin-framework-ruby/commit/56751e958f3ac6c6afd6c037412dd706aec97794).
* Can we get rid of [BoundedLRUCache](https://github.com/killbill/killbill-plugin-framework-ruby/blob/kares-performance/lib/killbill/helpers/active_merchant/utils.rb#L51) and instead use [ArJdbc::Util::QuotedCache](https://github.com/jruby/activerecord-jdbc-adapter/blob/master/lib/arjdbc/util/quoted_cache.rb) directly? Is it bounded?

## TODO

* ~~Bump major version to v4.0.0~~
* ~~Document global vs per-tenant ActiveMerchant configuration~~
* ~~Set properties to default to Bogacs (see https://github.com/kares/killbill-plugin-framework-ruby/commit/c23f7958c12b2c4f9be71a24bc57482efe9205a1). Moving forward, the shouldn't have to specify pool configuration options. We should make sure to add a note in the release notes (https://github.com/killbill/killbill/wiki/Kill-Bill-version-migration-path).~~ See [a2979ce2e70798cbefa1d9902d7eaf16f4d7d029](https://github.com/killbill/killbill-plugin-framework-ruby/commit/a2979ce2e70798cbefa1d9902d7eaf16f4d7d029)
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/issues/18~~
* Regenerate and release plugins:
 * ~~Analytics (commons bug fix)~~
   * See https://github.com/killbill/killbill-analytics-plugin/issues/34
 * BitPay
 * ~~CyberSource~~
   * See https://github.com/killbill/killbill-cybersource-plugin/issues/3
 * FirstData
 * ~~Litle~~
 * ~~PayPal Express~~
 * ~~PayU Latam~~
 * ~~Stripe~~
 * ~~KLogger~~
 * ~~All test plugins~~

## Bugs

* ~~https://github.com/killbill/killbill/issues/290~~
* ~~https://github.com/killbill/killbill/issues/292~~
* ~~https://github.com/killbill/killbill/issues/293~~
* ~~https://github.com/killbill/killbill/issues/305 (https://github.com/jdbi/jdbi/pull/151)~~
** ~~https://github.com/jdbi/jdbi/issues/152~~
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/issues/7~~
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/11
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/issues/20~~
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/25
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/28
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/30
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/issues/34~~
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/pull/10~~
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/pull/12~~
* ~~https://github.com/killbill/killbill-commons/issues/8~~
* ~~https://github.com/killbill/killbill-commons/pull/11~~
* ~~https://github.com/killbill/killbill-litle-plugin/pull/3~~

## Performance improvements nice-to-have

* ~~https://github.com/killbill/killbill/issues/297~~
* ~~https://github.com/killbill/killbill/issues/298~~
* ~~https://github.com/killbill/killbill/issues/299~~
* ~~https://github.com/killbill/killbill/issues/300~~
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/8
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/29
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/issues/31~~
* ~~https://github.com/killbill/killbill-plugin-framework-ruby/issues/32~~
* https://github.com/killbill/killbill-plugin-framework-ruby/issues/33
* https://github.com/qos-ch/logback/pull/248 (see https://github.com/killbill/killbill/issues/288)

## Known issues

### Could not generate DH keypair

Using JRuby 1.7.19, when running the Litle plugin (reproducible in tests):

```
     Failure/Error: Unable to find matching line from backtrace
     Java::JavaLang::RuntimeException:
       Could not generate DH keypair
     # sun.security.ssl.Handshaker.checkThrown(Handshaker.java:1287)
     # sun.security.ssl.SSLEngineImpl.checkTaskThrown(SSLEngineImpl.java:513)
     # sun.security.ssl.SSLEngineImpl.readNetRecord(SSLEngineImpl.java:790)
     # sun.security.ssl.SSLEngineImpl.unwrap(SSLEngineImpl.java:758)
     # javax.net.ssl.SSLEngine.unwrap(SSLEngine.java:624)
     # org.jruby.ext.openssl.SSLSocket.readAndUnwrap(SSLSocket.java:544)
     # org.jruby.ext.openssl.SSLSocket.doHandshake(SSLSocket.java:424)
     # org.jruby.ext.openssl.SSLSocket.connectCommon(SSLSocket.java:199)
     # org.jruby.ext.openssl.SSLSocket.connect(SSLSocket.java:176)
```

How to reproduce it in `irb`:

```
jruby-1.7.19 :001 > require 'net/http'
 => true
jruby-1.7.19 :002 > http = Net::HTTP.new('www.testlitle.com', 443)
 => #<Net::HTTP www.testlitle.com:443 open=false>
jruby-1.7.19 :003 > http.use_ssl = true
 => true
jruby-1.7.19 :004 > http.verify_mode = OpenSSL::SSL::VERIFY_NONE
 => 0
jruby-1.7.19 :005 > http.set_debug_output(STDOUT)
 => #<IO:fd 1>
jruby-1.7.19 :006 > puts http.get('/sandbox/communicator/online').inspect
opening connection to www.testlitle.com...
opened
Conn close because of connect error Could not generate DH keypair
Java::JavaLang::RuntimeException: Could not generate DH keypair
	from sun.security.ssl.Handshaker.checkThrown(Handshaker.java:1287)
	from sun.security.ssl.SSLEngineImpl.checkTaskThrown(SSLEngineImpl.java:513)
	from sun.security.ssl.SSLEngineImpl.readNetRecord(SSLEngineImpl.java:790)
	from sun.security.ssl.SSLEngineImpl.unwrap(SSLEngineImpl.java:758)
	from javax.net.ssl.SSLEngine.unwrap(SSLEngine.java:624)
	from org.jruby.ext.openssl.SSLSocket.readAndUnwrap(SSLSocket.java:530)
	from org.jruby.ext.openssl.SSLSocket.doHandshake(SSLSocket.java:404)
	from org.jruby.ext.openssl.SSLSocket.connectCommon(SSLSocket.java:191)
	from org.jruby.ext.openssl.SSLSocket.connect(SSLSocket.java:170)
	from org.jruby.ext.openssl.SSLSocket$INVOKER$i$0$0$connect.call(SSLSocket$INVOKER$i$0$0$connect.gen)
	from org.jruby.runtime.callsite.CachingCallSite.cacheAndCall(CachingCallSite.java:306)
	from org.jruby.runtime.callsite.CachingCallSite.call(CachingCallSite.java:136)
	from org.jruby.ast.CallNoArgNode.interpret(CallNoArgNode.java:60)
	from org.jruby.ast.NewlineNode.interpret(NewlineNode.java:105)
	from org.jruby.evaluator.ASTInterpreter.INTERPRET_BLOCK(ASTInterpreter.java:112)
	from org.jruby.runtime.Interpreted19Block.evalBlockBody(Interpreted19Block.java:206)
... 194 levels...
	from org.jruby.ast.BlockNode.interpret(BlockNode.java:71)
	from org.jruby.evaluator.ASTInterpreter.INTERPRET_METHOD(ASTInterpreter.java:74)
	from org.jruby.internal.runtime.methods.InterpretedMethod.call(InterpretedMethod.java:182)
	from org.jruby.internal.runtime.methods.DefaultMethod.call(DefaultMethod.java:198)
	from org.jruby.runtime.callsite.CachingCallSite.cacheAndCall(CachingCallSite.java:326)
	from org.jruby.runtime.callsite.CachingCallSite.call(CachingCallSite.java:170)
	from home.pierre.$_dot_rvm.rubies.jruby_minus_1_dot_7_dot_10.bin.irb.__file__(/home/pierre/.rvm/rubies/jruby-1.7.19/bin/irb:13)
	from home.pierre.$_dot_rvm.rubies.jruby_minus_1_dot_7_dot_10.bin.irb.load(/home/pierre/.rvm/rubies/jruby-1.7.19/bin/irb)
	from org.jruby.Ruby.runScript(Ruby.java:811)
	from org.jruby.Ruby.runScript(Ruby.java:804)
	from org.jruby.Ruby.runNormally(Ruby.java:673)
	from org.jruby.Ruby.runFromMain(Ruby.java:522)
	from org.jruby.Main.doRunFromMain(Main.java:395)
	from org.jruby.Main.internalRun(Main.java:290)
	from org.jruby.Main.run(Main.java:217)
	from org.jruby.Main.main(Main.java:197)
```

See https://github.com/jruby/jruby/issues/1774, https://github.com/jruby/jruby/issues/1738 and https://rhn.redhat.com/errata/RHSA-2014-1633.html.

Upgrading to Java 1.8 seems to fix the issue.

### Tests are failing under JRuby-9k:

```
Failures:

  1) Killbill::Plugin::ActiveMerchant::PaymentPlugin should implement payment plugin API calls
     Failure/Error: authorization = @plugin.authorize_payment(@kb_account_id, @kb_payment_id, authorization_id, @kb_payment_method_id, @amount_in_cents, @currency, @properties, @call_context)
     NameError:
       no constructorfor arguments (org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.joda.time.chrono.GJChronology) on Java::OrgJodaTime::DateTime
         available overloads:
           (int,int,int,int,int,int,int,org.joda.time.Chronology)
           (int,int,int,int,int,int,int,org.joda.time.DateTimeZone)
     # ./lib/killbill/killbill_api.rb:37:in `create_context'
     # ./lib/killbill/helpers/active_merchant/payment_plugin.rb:418:in `get_kb_transaction'
     # ./lib/killbill/helpers/active_merchant/payment_plugin.rb:356:in `dispatch_to_gateways'
     # ./lib/killbill/helpers/active_merchant/payment_plugin.rb:48:in `authorize_payment'
     # ./spec/killbill/helpers/payment_plugin_spec.rb:74:in `(root)'

  2) Killbill::Plugin::ActiveMerchant::PaymentPlugin should support different payment_processor_account_ids
     Failure/Error: authorization = @plugin.authorize_payment(@kb_account_id, @kb_payment_id, authorization_id, @kb_payment_method_id, @amount_in_cents, @currency, @properties_with_ppai, @call_context)
     NameError:
       no constructorfor arguments (org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.joda.time.chrono.GJChronology) on Java::OrgJodaTime::DateTime
         available overloads:
           (int,int,int,int,int,int,int,org.joda.time.Chronology)
           (int,int,int,int,int,int,int,org.joda.time.DateTimeZone)
     # ./lib/killbill/killbill_api.rb:37:in `create_context'
     # ./lib/killbill/helpers/active_merchant/payment_plugin.rb:418:in `get_kb_transaction'
     # ./lib/killbill/helpers/active_merchant/payment_plugin.rb:356:in `dispatch_to_gateways'
     # ./lib/killbill/helpers/active_merchant/payment_plugin.rb:48:in `authorize_payment'
     # ./spec/killbill/helpers/payment_plugin_spec.rb:115:in `(root)'

  3) Killbill::Plugin should test create/get_account_by_id
     Failure/Error: @context = @kb_apis.create_context
     NameError:
       no constructorfor arguments (org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.jruby.RubyFixnum,org.joda.time.chrono.GJChronology) on Java::OrgJodaTime::DateTime
         available overloads:
           (int,int,int,int,int,int,int,org.joda.time.Chronology)
           (int,int,int,int,int,int,int,org.joda.time.DateTimeZone)
     # ./lib/killbill/killbill_api.rb:37:in `create_context'
     # ./spec/killbill/killbillapi_spec.rb:26:in `(root)'

Finished in 4.12 seconds
74 examples, 3 failures
```
... *shall wait for 9K pre2 if issue persists we'll report / look into fixing on JRuby's end*