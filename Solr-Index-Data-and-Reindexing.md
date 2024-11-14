You'll need to [start the Heroku Rails console](https://github.com/martinstreicher/realvolve/wiki/Start-Heroku-Rails-Console) to run these commands.

**Note**: Indexing anything via the Rails console is costly operation and takes time.

**Note**: See the separate wiki for [removing orphaned data from SOLR index](https://github.com/martinstreicher/realvolve/wiki/Remove-orphaned-data-from-SOLR-index).

---

- For Entire Account
  - [Reindex Activity States](#reindex-activity-states-for-entire-account)
  - [Reindex Attachments](#reindex-attachments-for-entire-account)
  - [Reindex Contacts](#reindex-contacts-for-entire-account)
  - [Reindex Documents](#reindex-documents-for-entire-account)
  - [Reindex Message Templates](#reindex-message-templates-for-entire-account)
  - [Reindex Escrows](#reindex-escrows-for-entire-account)
  - [Reindex Notes](#reindex-notes-for-entire-account)
  - [Reindex Tags](#reindex-tags-for-entire-account)
  - [Reindex Workflows](#reindex-workflows-for-entire-account)
  - [Reindex All Data](#reindex-all-data-for-entire-account)
- For Specific User
  - [Reindex Message Templates](#reindex-message-templates-for-specific-user)
- For All Realvolve
  - [Reindex Tags](#reindex-tags-for-all-realvolve)
  - [Reindex All Data](#reindex-all-data-for-all-realvolve)

---

# Reindex Activity States for Entire Account

Use this for reindexing activity states for a particular account.

## Check Counts

First check how many activity states this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by_subdomain('example').all_activity_states.count
```

## Index via Rails Console

If there only a few activity states, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').all_activity_states.find_each { |activity_state| Sunspot.session.original_session.index(activity_state) }
```

## Index via Background Jobs

**Note**: If there are tens of thousands of activity states, use the bulk index script instead.

If there are only a couple thousand activity states, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').all_activity_states.find_in_batches(batch_size: 200) { |activity_states| RescueDivideAndIndexSolrDeployment.perform_async(*(activity_states.map{ |activity_state| [activity_state.class.name, activity_state.id] }) ) }
```

## Bulk Index via Background Jobs

If there are tens of thousands of activity states, which is very likely, enqueue background jobs to reindex them with the following script which only enqueues a few jobs at a time to make sure we don't cause a huge backlog of work that prevents other background jobs from running.

```
account = Account.find_by(subdomain: 'example')
total_processed = 0
# Want to resume from where a previous reindex left off? If you were running a
# reindex before and had to stop it, you can enter the number of items that were
# processed by the previous run to have this run skip that many items and not
# re-process them again.
resume_from = 0
total_to_process = account.all_activity_states.count
start_time = Time.zone.now.to_i
account.all_activity_states.select(:id).find_in_batches(batch_size: 10) do |activity_states|
  total_processed += activity_states.size
  time_taken = Time.zone.now.to_i - start_time
  percentage_completed = ((total_processed.to_f/total_to_process)*100).round(2)
  stats_string = "#{total_processed} of #{total_to_process} (#{percentage_completed}%) in #{time_taken}s/#{time_taken/60}m/#{(time_taken.to_f/60/60).round(2)}h"
  if total_processed >= resume_from - 200
    puts "ActivityStates scheduled for indexing: #{stats_string}"
    RescueDivideAndIndexSolrDeployment.perform_async(*(activity_states.map{ |object| [object.class.name, object.id] }))
  else
    puts "Resuming where we left off, so skipping over ActivityStates: #{stats_string}"
    next
  end

  puts "Queues are busy, so waiting until there are fewer jobs..."
  waiting = true
  while waiting do
    index_notes_queue_size = Sidekiq::Queue.new('solr_indexing_notes_individual').count
    index_indiv_queue_size = Sidekiq::Queue.new('solr_indexing_individual').count
    index_deploy_queue_size = Sidekiq::Queue.new('solr_indexing_deployment').count
    if index_notes_queue_size > 20 || index_indiv_queue_size > 20 || index_deploy_queue_size > 10
      sleep(0.5)
    else
      puts "Queue sizes have shrunk enough that we can continue working..."
      waiting = false
    end
  end
end
```

---

# Reindex Contacts for Entire Account

Use this for reindexing contacts for a particular account.

## Check Counts

First check how many contacts this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by(subdomain: 'example').acc_contacts.count 
```

## Index via Rails Console

If there only a few contacts, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').acc_contacts.find_each {|contact| Sunspot.session.original_session.index(contact) }
```

## Index via Background Jobs

If there are thousands of contacts, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').acc_contacts.find_in_batches(batch_size: 200) { |contacts| RescueDivideAndIndexSolrDeployment.perform_async(*(contacts.map{ |contact| [contact.class.name, contact.id] }) ) }
```

---

# Reindex Attachments for Entire Account

Use this for reindexing attachments for a particular account.

## Check Counts

First check how many attachments this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by(subdomain: 'example').acc_attachments.count 
```

## Index via Rails Console

If there only a few attachments, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').acc_attachments.find_each {|attachment| Sunspot.session.original_session.index(attachment) }
```

## Index via Background Jobs

If there are thousands of attachments, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').acc_attachments.find_in_batches(batch_size: 200) { |attachments| RescueDivideAndIndexSolrDeployment.perform_async(*(attachments.map{ |attachment| [attachment.class.name, attachment.id] }) ) }
```

---

# Reindex Documents for Entire Account

Use this for reindexing documents for a particular account.

## Check Counts

First check how many documents this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by(subdomain: 'example').acc_documents.count
```

## Index via Rails Console

If there only a few documents, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').acc_documents.find_each {|document| Sunspot.session.original_session.index(document) }
```

## Index via Background Jobs

If there are thousands of documents, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').acc_documents.find_in_batches(batch_size: 200) { |documents| RescueDivideAndIndexSolrDeployment.perform_async(*(documents.map{ |document| [document.class.name, document.id] }) ) }
```

---

# Reindex Message Templates for Entire Account

Use this for reindexing message templates for a particular account.

## Check Counts

First check how many message templates this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by(subdomain: 'example').acc_message_templates.count 
```

## Index via Rails Console

If there only a few message templates, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').acc_message_templates.find_each {|template| Sunspot.session.original_session.index(template) }
```

## Index via Background Jobs

If there are thousands of message templates, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').acc_message_templates.find_in_batches(batch_size: 200) { |templates| RescueDivideAndIndexSolrDeployment.perform_async(*(templates.map{ |template| [template.class.name, template.id] }) ) }
```

---

# Reindex Escrows for Entire Account

Use this for reindexing escrows for a particular account.

## Check Counts

First check how many escrows this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by(subdomain: 'example').acc_escrows.count 
```

## Index via Rails Console

If there only a few escrows, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').acc_escrows.find_each do |escrow| 
  Sunspot.session.original_session.index(escrow)
end
```

## Index via Background Jobs

If there are thousands of message templates, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').acc_escrows.find_in_batches(batch_size: 200) { |escrows| RescueDivideAndIndexSolrDeployment.perform_async(*(escrows.map{ |escrow| [escrow.class.name, escrow.id] }) ) }
```

---

# Reindex Notes for Entire Account

Use this for reindexing notes for a particular account.

## Check Counts

First check how many notes this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Note.where(creator_id: Account.find_by(subdomain: 'aovhx').users.map(&:id)).count 
```

## Index via Rails Console

If there only a few notes, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').users.each do |user|
  Note.where(creator_id: user.id).find_each do |note|
    Sunspot.session.original_session.index(note)
  end
end
```

## Index via Background Jobs

If there are thousands of notes, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').users.each do |user|
  ids = Note.where(creator_id: user.id).pluck(:id)
  ids.each_slice(200) do |sliced_ids|
    RescueDivideAndIndexSolrDeployment.perform_async(
      *(sliced_ids.map{ |object_id| ["Note", object_id] })
    )
  end
end
```

---

# Reindex Tags for Entire Account

Use this for reindexing tags for a particular account.

## Check Counts

First check how many tags this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
account = Account.find_by(subdomain: 'abcd')
Tag.joins(:taggings).where("taggings.tagger_id = ?", account.id).distinct.count
```

## Index via Rails Console

If there only a few tags, you can reindex them right from the Rails console with:
```
account = Account.find_by(subdomain: 'aovhx')
Tag.joins(:taggings).where("taggings.tagger_id = ?", account.id).distinct.find_each do |tag| 
  Sunspot.session.original_session.index(tag)
end
```

## Index via Background Jobs

If there are thousands of tags, enqueue background jobs to reindex them with:
```
account = Account.find_by(subdomain: 'aovhx')
tag_ids = Tag.joins(:taggings).where("taggings.tagger_id = ?", account.id).distinct.pluck('tags.id')
tag_ids.each_slice(200) do |sliced_ids|
  RescueDivideAndIndexSolrDeployment.perform_async(
    *(sliced_ids.map{ |object_id| ["Tag", object_id] })
  )
end
```

---

# Reindex Workflows for Entire Account

Use this for reindexing workflows for a particular account.

## Check Counts

First check how many workflows this account has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
Account.find_by(subdomain: 'example').acc_workflows.count 
```

## Index via Rails Console

If there only a few workflows, you can reindex them right from the Rails console with:
```
Account.find_by(subdomain: 'example').acc_workflows.find_each {|workflow| Sunspot.session.original_session.index(workflow) }
```

### Index via Background Jobs

If there are thousands of workflows, enqueue background jobs to reindex them with:
```
Account.find_by(subdomain: 'example').acc_workflows.find_in_batches(batch_size: 200) { |workflows| RescueDivideAndIndexSolrDeployment.perform_async(*(workflows.map{ |workflow| [workflow.class.name, workflow.id] }) ) }
```

---

# Reindex All Data for Entire Account

Use this for reindexing all data for a particular account.

**Note**: Be extremely careful with this. This will likely take a lot of time and processing power.

## Check Counts

First check how many records this account has across all its various associations. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.

```
account = Account.find_by(subdomain: 'example')

# TODO: What about tags?!
ACCOUNT_DATUM_ASSOCIATION_MAPPING = {
  attachments:       "acc_attachments",
  contacts:          "acc_contacts",
  documents:         "acc_documents",
  escrows:           "acc_escrows",
  message_templates: "acc_message_templates",
  properties:        "acc_properties",
  packages:          "acc_packages",
  activity_states:   "all_activity_states",
  workflows:         "acc_workflows"
}

include ActionView::Helpers::NumberHelper
counts = ACCOUNT_DATUM_ASSOCIATION_MAPPING.map do |association_mapping|
  association_name = association_mapping[0]
  association_method = association_mapping[1]
  association_count = number_to_human(
    account.send(association_method).count
  )
  "Account `#{account.subdomain}` has #{association_count} #{association_name}."
end
puts counts
```

## Index via Background Jobs

Since there are a lot of items to index, we will only be interested in indexing them via background jobs with:
```
ACCOUNT_DATUM_ASSOCIATION_MAPPING.each do |a|
  account.send(a[1]).find_in_batches(batch_size: 200) do |records|
    RescueDivideAndIndexSolrDeployment.perform_async(
      *(records.map{ |record| [record.class.name, record.id] })
    )
  end
end
```

---

# Reindex Message Templates for Specific User

Use this for reindexing message templates for a specific user. Find the user using the above command.

## Find User

Find the user via the subdomain and email:
```
user = User.find_by(subdomain: 'example', email: 'kyle@example.com')
```

## Check Counts

First check how many message templates this user has. If it's more than a few thousand, it could take a few minutes to reindex and might add additional pressure to the system.
```
MessageTemplate.where(creator_id: user.id).count
```

## Index from the Rails Console

If there only a few templates, you can reindex them right from the Rails console with:

```
MessageTemplate.where(creator_id: user.id).find_each {|template| Sunspot.session.original_session.index(template) }
```

## Index via Background Jobs

If there are thousands of workflows, enqueue background jobs to reindex them with:
```
TODO. Usually there are not thousands of templates so we've not needed this just yet.
```

---

# Reindex Tags for All Realvolve

**Note**: This is not recommended because of how much processing power and time they will take.

Use this for reindexing tags for all of Realvolve.

## Check Counts

First check how many tags all of Realvolve has. In the Production env, this will be a large number.
```
Tag.count 
```

## Index via Rails Console

If there only a few tags, you can reindex them right from the Rails console with:
```
Tag.find_each {|tag| Sunspot.session.original_session.index(tag) }
```

## Index via Background Jobs

If there are thousands of tags, enqueue background jobs to reindex them with:
```
Tag.find_in_batches(batch_size: 200) { |tags| RescueDivideAndIndexSolrDeployment.perform_async(*(tags.map{ |tag| [tag.class.name, tag.id] }) ) }
```

---

# Reindex All Data for All Realvolve

**Note**: Absolutely do not run this in production. It should only ever be run in development.

```

exit unless Rails.env.development? || ENV.fetch('FORCE_SOLR_REINDEX', nil)

klasses = [
  Attachment,
  Contact,
  Document,
  Escrow,
  MessageTemplate,
  Property,
  Package,
  ActivityState,
  Workflow,
  Tag
]

klasses.each do |klass|
  klass.find_in_batches(batch_size: 200) do |records|
    RescueDivideAndIndexSolrDeployment.perform_async(
      *(records.map{ |record| [record.class.name, record.id] })
    )
  end
end
```

A copy of this code can be found in the repo at _script/runners/solr_reindex_all.rb_. Use... 

```
$ rails runner script/runners/solr_reindex_all.rb_
```

... to execute the script from the command-line. Prefix the command with `FORCE_SOLR_REINDEX=true` to force the script to run in environments _other_ than `development`. 


```
$ FORCE_SOLR_REINDEX=true rails runner script/runners/solr_reindex_all.rb_
```

---

# Notes

There are multiple ways to perform indexing.

These two forms seem to be identical, but Kyle's not sure if there might be subtle differences.

```
template.solr_index
```
and
```
Sunspot.index(template)
```
---

> https://github.com/martinstreicher/realvolve/wiki/Solr-Index-Data-and-Reindexing#notes

Hello Kyle, 

`.solr_index` will do indexing inline and do `hard commit` the data in solr

`Sunspot.index` solr will do indexing in background job and `hard commit` will happen based on configuration.

We avoid `.solr_index` as it commits the data to solr on each request and which is suggested.

Earlier we were using `.solr_index` and we replace it with `Sunspot.index` - this change was requested by solr expert `Spyros` as we were facing issues on solr

Old PR for above change - https://github.com/martinstreicher/realvolve/pull/2398/files

Sampat