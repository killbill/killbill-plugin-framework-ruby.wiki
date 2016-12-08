Note: these require the `killbill` gem version 8.3.1 or higher.

## Retrieve account information

```
if lookup_key =~ /[A-Fa-f0-9]{8}-[A-Fa-f0-9]{4}-[A-Fa-f0-9]{4}-[A-Fa-f0-9]{4}-[A-Fa-f0-9]{12}/
  kb_account = @kb_apis.account_user_api.get_account_by_id(lookup_key, @kb_apis.create_context(kb_tenant_id))
else
  kb_account = @kb_apis.account_user_api.get_account_by_key(lookup_key, @kb_apis.create_context(kb_tenant_id))
end

@logger.info "Account name=#{kb_account.name}, address=#{kb_account.address1}, city=#{kb_account.city}, state=#{kb_account.state_or_province}, country=#{kb_account.country}"
```

## Retrieve subscription information

```
kb_subscription = @kb_apis.subscription_api.get_subscription_for_entitlement_id(kb_subscription_id, @kb_apis.create_context(kb_tenant_id))

@logger.info <<-eos
Subscription details:
 external_key=#{kb_subscription.external_key}
 state=#{kb_subscription.state}
 effective_start_date=#{kb_subscription.effective_start_date}
 effective_end_date=#{kb_subscription.effective_end_date}
 billing_start_date=#{kb_subscription.billing_start_date}
 billing_end_date=#{kb_subscription.billing_end_date}
 charged_through_date=#{kb_subscription.charged_through_date}
 last_active_plan=#{kb_subscription.last_active_plan.name}
 last_active_phase=#{kb_subscription.last_active_phase.name}
eos
```

Notes:

* For `SUBSCRIPTION` events, the subscription id can be found in `event.object_id` and the tenant in `event.tenant_id`


## Compute fixed-length phase durations

This will largely depend on your catalog configuration, but a common use case is to determine the length of a trial period:

```
trial_time_unit  = kb_phase.duration.unit
trial_duration   = kb_phase.duration.number
trial_end_date   = case trial_time_unit
                     when :DAYS
                       trial_start_date.next_day(trial_duration)
                     when :MONTHS
                       trial_start_date.next_month(trial_duration)
                     when :YEARS
                       trial_start_date.next_year(trial_duration)
                     else # :UNLIMITED
                       nil
                   end
@logger.info "Trial start=#{trial_start_date}, end=#{trial_end_date}"
```

For a `SUBSCRIPTION_CREATION` event, assuming the trial is the first phase of the plan:

```
kb_phase = kb_subscription.last_active_phase
trial_start_date = Date.parse(kb_subscription.effective_start_date)
```

Notes:

* You can check the phase type via: `kb_phase.phase_type == :TRIAL`


## Retrieve tags for an account

```
kb_context         = @kb_apis.create_context(kb_tenant_id)
kb_tag_definitions = @kb_apis.tag_user_api.get_tag_definitions(kb_context)
kb_tags            = @kb_apis.tag_user_api.get_tags_for_account(kb_account_id, false, kb_context)
kb_tags.each do |kb_tag|
  kb_tag_definition = kb_tag_definitions.select { |td| td.id == kb_tag.tag_definition_id }.first
  @logger.info "Tag name=#{kb_tag_definition.name}, description='#{kb_tag_definition.description}', object_id=#{kb_tag.object_id}, object_type=#{kb_tag.object_type}"
end
```

Notes:

* For `TAG` events, the account id can be found in `event.account_id` and the tenant in `event.tenant_id`

## Retrieve payment and payment method information

```
kb_context        = @kb_apis.create_context(kb_tenant_id)
kb_payment        = @kb_apis.payment_api.get_payment(kb_payment_id, true, true, [], kb_context)
kb_payment_method = @kb_apis.payment_api.get_payment_method_by_id(kb_payment.payment_method_id, false, true, [], kb_context)

kb_transaction = kb_payment.transactions.last
@logger.info "Payment date=#{kb_transaction.effective_date}, amount=#{kb_transaction.amount}, currency=#{kb_transaction.currency}, payment_detail=#{kb_transaction.payment_info_plugin}, payment_method_detail=#{kb_payment_method.plugin_detail.properties}"
```

Notes:

* For `PAYMENT` events, the payment id can be found in `event.object_id` and the tenant in `event.tenant_id`