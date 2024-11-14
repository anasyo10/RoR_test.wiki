**Note**: See the separate wiki for [Solr Index Data and Reindexing](https://github.com/martinstreicher/realvolve/wiki/Solr-Index-Data-and-Reindexing).

Sometimes, data gets orphaned in Solr. For instance, if an Escrow/Transaction is deleted in database but not removed from the Solr index, then a user might see an inaccurate count in the website.

The following steps are ways to remove these orphaned items from Solr.

- [Contacts](#contacts)
- [Escrows/Transactions](#escrowstransactions)
- [Properties](#properties)
- [Activity States](#activity-states)
- [Message Templates](#message-templates)
- [Workflows](#workflows)
- [Notes](#notes)

---

# Contacts

## Remove Contacts in Bulk

This uses the Account's user's ids to find all the account's contacts in Solr. Then it finds all the contacts in the DB. Then it compares all the Solr ids to the DB ids and removes ids from Solr when there's no equivalent id in the DB.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids

total_contacts_in_solr = Contact.solr_search { with :creator_id, users_ids }.total

solr_ids = Contact.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_contacts_in_solr
end.hits.map(&:primary_key)

contacts_ids = account.acc_contacts.pluck(:id)

solr_ids.each do |solr_id|
  unless contacts_ids.include?(solr_id.to_i)
    Sunspot.remove_by_id(Contact, solr_id)
  end
end
```

## Remove Individual Contacts

Sometimes the orphans don't get cleaned up like they should with the above script. If that's the case, they will show up in the search results, but clicking on the contact will result in an error message like `Seems the data you are trying to access is already deleted or it does not exist. Please refresh this page.` Use the following script to remove individual contacts from the Solr index. It finds the Solr record by the contact's ID, which can be found in the URL linked to via the search result.

```
c = Contact.unscoped.find(17469763) # This is the Contact's ID from the DB.
solr_id = Contact.solr_search { with(:primary_id, c.id) }.hits.map(&:primary_key).first
Sunspot.remove_by_id(Contact, solr_id)
```

---

# Escrows/Transactions

This uses the Account's user's ids to find all the account's escrows in Solr. Then it finds all the Escrows in the DB. Then it compares all the Solr ids to the DB ids and removes ids from Solr when there's no equivalent id in the DB.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids

total_transactions_in_solr = Escrow.solr_search { with :creator_id, users_ids }.total

solr_ids = Escrow.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_transactions_in_solr
end.hits.map(&:primary_key)

transactions_ids = account.acc_escrows.pluck(:id)

solr_ids.each do |solr_id|
  unless transactions_ids.include?(solr_id.to_i)
    Sunspot.remove_by_id(Escrow, solr_id)
  end
end
```

---

# Properties

This uses the Account's user's ids to find all the account's properties in Solr. Then it finds all the properties in the DB. Then it compares all the Solr ids to the DB ids and removes ids from Solr when there's no equivalent id in the DB.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids

total_properties_in_solr = Property.solr_search { with :creator_id, users_ids }.total

solr_ids = Property.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_properties_in_solr
end.hits.map(&:primary_key)

properties_ids = account.acc_properties.pluck(:id)

solr_ids.each do |solr_id|
  unless properties_ids.include?(solr_id.to_i)
    Sunspot.remove_by_id(Property, solr_id)
  end
end
```

# Activity States

## Remove Activity States in Bulk

This uses the Account's user's ids to find all the account's activities in Solr. Then it finds all the activities in the DB. Then it compares all the Solr ids to the DB ids and removes ids from Solr when there's no equivalent id in the DB. It also spits out some before and after stats of the number of activities in Solr, the number in the DB, and the difference between the two.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids

total_activities_in_solr = ActivityState.solr_search { with :creator_id, users_ids }.total

solr_ids_before = ActivityState.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_activities_in_solr
end.hits.map(&:primary_key)

activity_ids_before = account.all_activity_states.pluck(:id)

solr_count_before = solr_ids_before.count
db_count_before = activity_ids_before.count
diff_count_before = solr_count_before-db_count_before
puts "Before processing, for account `#{account.subdomain}`, there are #{solr_count_before} activity states in Solr and #{db_count_before} in the DB. Meaning there are #{diff_count_before} more activities in SOLR than in the DB."

solr_ids_before.each do |solr_id|
  unless activity_ids_before.include?(solr_id.to_i)
    Sunspot.remove_by_id(ActivityState, solr_id)
  end
end

solr_ids_after = ActivityState.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_activities_in_solr
end.hits.map(&:primary_key)

activity_ids_after = account.all_activity_states.pluck(:id)

solr_count_after = solr_ids_after.count
db_count_after = activity_ids_after.count
diff_count_after = solr_count_after-db_count_after
puts "After processing, for account `#{account.subdomain}`, there are #{solr_count_after} activity states in Solr and #{db_count_after} in the DB. Meaning there are #{diff_count_after} more activities in SOLR than in the DB."
```

---

# Message Templates

This uses the Account's user's ids to find all the account's message templates in Solr. Then it finds all the message templates in the DB. Then it compares all the Solr ids to the DB ids and removes ids from Solr when there's no equivalent id in the DB.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids

total_templates_in_solr = MessageTemplate.solr_search { with :creator_id, users_ids }.total

solr_ids = MessageTemplate.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_templates_in_solr
end.hits.map(&:primary_key)

template_ids = account.acc_message_templates.pluck(:id)

solr_ids.each do |solr_id|
  unless template_ids.include?(solr_id.to_i)
    Sunspot.remove_by_id(MessageTemplate, solr_id)
  end
end
```

---

# Workflows

This uses the Account's user's ids to find all the account's workflows in Solr. Then it finds all the workflows in the DB. Then it compares all the Solr ids to the DB ids and removes ids from Solr when there's no equivalent id in the DB.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids

total_workflows_in_solr = Workflow.solr_search { with :creator_id, users_ids }.total

solr_ids = Workflow.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_workflows_in_solr
end.hits.map(&:primary_key)

workflow_ids = account.acc_workflows.map(&:id) # Note: `pluck(:id)` doesn't work here for some reason.

solr_ids.each do |solr_id|
  unless workflow_ids.include?(solr_id.to_i)
    Sunspot.remove_by_id(Workflow, solr_id)
  end
end
```

---

# Notes

This loops through each user in an account and removes any Notes that currently exist in Solr, but not in the actual database.

```
account = Account.find_by(subdomain: 'example')
users_ids = account.users.ids
note_ids = []

total_notes_in_solr = Note.solr_search { with :creator_id, users_ids }.total

solr_ids = Note.solr_search do
  with :creator_id, users_ids
  paginate page: 1, per_page: total_notes_in_solr
end.hits.map(&:primary_key)

users_ids.each do |user|
  note_ids.push(Note.where(creator_id: user).pluck(:id))
end

solr_ids.each do |solr_id|
  unless note_ids.include?(solr_id.to_i)
    Sunspot.remove_by_id(Note, solr_id)
  end
end
```

---

# Heads Up

There's also a shotgun approach we could run on an entire resource.

In reading the code, there's a Sunspot method called [`solr_index_orphans`](https://github.com/sunspot/sunspot/blob/v2.2.7/sunspot_rails/lib/sunspot/rails/searchable.rb#L332). Running `Property.solr_index_orphans` returns a list of Solr IDs that are in the index but are not in the DB. It takes a while to run this command since it iterates over the entire Property index.

You can remove these index orphans with `Property.solr_clean_index_orphans`. This takes a while, since it iterates over the entire Property index.