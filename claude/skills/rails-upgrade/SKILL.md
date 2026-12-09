---
name: rails-upgrade
description: Upgrade a Rails application to a newer version.
---

# Upgrade Rails

- Rails versions can be found at https://rubygems.org/gems/rails/versions.

## General process

1. Upgrade `rails` gem (or its individual components) to the most recent version in the current line. Ie if the project is currently on 7.1.x, lock it to 7.1.6. If it is already on the latest version in the current line, skip this step.
2. Run the test suite and make sure there are no deprecation warnings. If there are any, they should be fixed, each in a separate commit.
3. Upgrade `rails` gem to the most recent version in the next line. Ie if the project is currently on 7.1.6, lock it to 7.2.0. If it is on 7.2.4, lock it to 8.0.0. If this is blocked by other incompatible gems, abort and go update each of those gems in a separate branch.
4. Use `rake rails:update`/`rails app:update` making sure to not overwrite existing files. This will add new files and remove deprecated ones.
5. Get a list of all changes to default files and new default files from [RailsDiff](http://railsdiff.org) for your particular upgrade. Go through them one by one, merging the changes into your existing files.
6. Consult the [official upgrade guides](https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html) for your particular upgrade. Go through each change, making the applicable changes.
7. Consult the known issues we've encountered for your particular upgrade below. Go through each change, making the applicable changes.
8. Run the test suite again, everything should be green.
9. Fix any deprecation warnings that might have appeared.
10. Enable new framework defaults for the upgraded Rails version one at a time, each in a separate commit.

## Upgrade notes

### 7.2 → 8.0

#### Workaround for Devise mappings not being loaded in specs

Without a workaround which resolves the load order issue, we can get this error:

```
RuntimeError: Could not find a valid mapping for #<User id: 1 ...>
```
Adding this to `rails_helper.rb` (or potentially `spec_helper.rb` depending on setup):

```
 ["request", "controller", "model"].each do |type|
    config.before(:each, :type => type) do
      Rails.application.try(:reload_routes_unless_loaded)
    end
  end
```
Should ensure specs pass with proper mapping of users

Solution and discussion to be found here:
[heartcombo/devise#5774](https://github.com/heartcombo/devise/issues/5774)

Hopefully this will be fixed in a future version of Devise.

### 7.0 → 7.2

#### Cache template error: `undefined method 'capture' for an instance of String` on Haml templates

When using `cache` methods in templates, and you see a similar error, then this is probably due to an old version of the `haml` gem.
Upgrade to version 6 or above.

#### Double output of simple forms nested input fields

When making nested fields for simple form - something like:
  `= form.fields_for(:something) do |nested_form|`

Remember to change the equal sign to a dash if you see double inputs:

  `- form.fields_for(:something) do |nested_form|`

It could be related to the output of blocks, more info:
https://stackoverflow.com/q/27746311

### 6.1 → 7.0

#### `undefined method 'assets' for #<Rails::Application::Configuration:0x000000013af16f18`

If you get an error message on startup resembling

    NoMethodError: undefined method 'assets' for #<Rails::Application::Configuration:0x000000013af16f18 ...>

you need to add `sprockets-rails` to the Gemfile.

See https://github.com/rails/rails/issues/43793 for details.

#### `uninitialized constant SoAndSo (NameError)`

If you get error messages running any rails command (like `rails console` or `rake` etc) coming from `config/initializers` like the following:

```
$ rails console
~/eventzonen/config/initializers/saas_ramp.rb:12:in `<main>': uninitialized constant SubscriptionTransaction (NameError)

SubscriptionTransaction.send(
^^^^^^^^^^^^^^^^^^^^^^^
	from ~/.rvm/gems/ruby-3.3.1@bundler/gems/railties-7.0.8.6/lib/rails/engine.rb:667:in `load'
	from ~/.rvm/gems/ruby-3.3.1@bundler/gems/railties-7.0.8.6/lib/rails/engine.rb:667:in `block in load_config_initializer'
```

you probably need to wrap the given sections in `Rails.application.config.to_prepare` blocks. See https://guides.rubyonrails.org/v7.0/autoloading_and_reloading_constants.html#autoloading-when-the-application-boots for details on how autoloading works during application boot.

### 6.1.6 → 6.1.7.10

#### `uninitialized constant ActiveSupport::LoggerThreadSafeLevel::Logger`

`Logger` seemingly isn't loaded during application boot. Supposedly some gem has dropped its dependency and Rails relied on that dependency.

Add to `config/boot.rb`:

```
require "logger" # Explicitly require logger because Rails itself doesn't
```

* https://stackoverflow.com/questions/79360526/uninitialized-constant-activesupportloggerthreadsafelevellogger-nameerror

#### `Psych::DisallowedClass: Tried to load unspecified class: Date`

YAML doesn't allow loading `Date` classes by default. See the list of default [permitted_classes](https://www.rubydoc.info/stdlib/psych/Psych.safe_load) in Psych (the YAML parser used by Ruby).

```
YAML.load({:foo => Date.today}.to_yaml)
`find': Tried to load unspecified class: Date (Psych::DisallowedClass)
```

If you have a serialized attribute in which you want to serialize `Date` objects, add `Date` as an allowed class:

```
# Allow YAML serialized columns to contain "unsafe" classes.
config.active_record.yaml_column_permitted_classes = [Date]
```

alternatively allow objects of any class to be serialized:

```
# Allow YAML serialized columns to contain anything, including unsafe classes, which might result in arbitrary code being executed.
config.active_record.use_yaml_unsafe_load = true
```


### 6.0 → 6.1

#### `undefined method `add_template_helper' for NotificationsMailer:Class`

`#add_template_helper` was [deleted in Rails 6.1](https://github.com/rails/rails/commit/cb3b37b37975ceb1d38bec9f02305ff5c14ba8e9) (supposedly it was private), resulting in:

    NoMethodError: undefined method `add_template_helper' for NotificationsMailer:Class

Replace

    add_template_helper EmailHelpers

with

    helper EmailHelpers



### 5.2 → 6.0

* [Official guide](https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#upgrading-from-rails-5-2-to-rails-6-0)
* [RailsDiff](http://railsdiff.org/5.2.3/6.0.0)

#### `Sprockets::ArgumentError: link_directory argument must be a directory`

This is supposedly a side effect of upgrading [Sprockets](https://github.com/rails/sprockets) to v4. Some manifest file, probably at `app/assets/config/manifest.js` is pointing at a non-existing folder.

If you're still using Sprockets for those kinds of assets, update the folder reference to the location of your assets, otherwise just remove the line.


#### `ArgumentError` when calling `render :partial => "foo"`

```
ArgumentError: wrong number of arguments (given 2, expected 1)
.../gems/actionview-6.0.1/lib/action_view/template.rb:315:in `compile'
```

### Solution

Upgrade rspec-rails to at least 4.0, using the beta versions if necessary:

In Gemfile:

```
gem "rspec-rails", :github => "rspec/rspec-rails", :tag => "v4.0.0.beta3"
```

#### `ActiveModel::UnknownAttributeError` when using ActionMailbox

```
ActiveModel::UnknownAttributeError:
  unknown attribute 'message_checksum' for ActionMailbox::InboundEmail.
```

You probably have an old database schema `action_mailbox_inbound_emails`. The table should look like

```
  create_table "action_mailbox_inbound_emails", force: :cascade do |t|
    t.integer "status", default: 0, null: false
    t.string "message_id", null: false
    t.string "message_checksum", null: false
    t.datetime "created_at", precision: 6, null: false
    t.datetime "updated_at", precision: 6, null: false
    t.index ["message_id", "message_checksum"], name: "index_action_mailbox_inbound_emails_uniqueness", unique: true
  end
```

### Solution

Construct a new migration to bring your schema up to date. In the case where the current schema is

```
  create_table "action_mailbox_inbound_emails", force: :cascade do |t|
    t.integer "status", default: 0, null: false
    t.string "message_id"
    t.datetime "created_at", precision: 6
    t.datetime "updated_at", precision: 6
  end
```

the resulting migration should look something like

```
# frozen_string_literal: true

class UpdateActionMailboxInboundEmails < ActiveRecord::Migration[6.0]
  def change
    change_column_null(
      :action_mailbox_inbound_emails,
      :message_id, false
    )
    add_column(
      :action_mailbox_inbound_emails,
      :message_checksum,
      :string
    )
    add_index(
      :action_mailbox_inbound_emails,
      [:message_id, :message_checksum],
      :name => "index_action_mailbox_inbound_emails_uniqueness",
      :unique => true
    )
  end
end
```

### 5.1 → 5.2

* [Official guide](https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#upgrading-from-rails-5-1-to-rails-5-2)

#### Scope name already defined by ActiveRecord::Relation

ActiveRecord::Relation defines a bunch of methods on associations, among others an `#index` so that one can say

    model.tickers.index(ticker)

to find the position of `ticker` in the list of `index.tickers` (ie 0 if `ticker` is the first record).

However, if you also define a `scope` with that name:

    scope :index, -> { where(:kind => INDEX) }

to return all records where `kind == "INDEX"` that results in

    index.tickers.index(ticker)

being ambigious, because it would no longer return the position but rather another list of records.

Prior to Rails 5.2 we've been able to clobber the `ActiveRecord::Relation#index` method, but starting with Rails 5.2, `scope` checks for name clashes:

    > You tried to define a scope named "index" on the model "Ticker", but ActiveRecord::Relation
    > already defined an instance method with the same name.

The list of instance methods that are defined like this by ActiveRecord::Relation is

    delegate :to_xml, :encode_with, :length, :each, :uniq, :join,
             :[], :&, :|, :+, :-, :sample, :reverse, :rotate, :compact, :in_groups, :in_groups_of,
             :to_sentence, :to_formatted_s, :as_json,
             :shuffle, :split, :slice, :index, :rindex, to: :records

(from https://github.com/rails/rails/blob/master/activerecord/lib/active_record/relation/delegation.rb#L41).

##### Solution

Rename the scope to something that doesn't clash. In the above case we went for

    scope :is_index, -> { where(:kind => INDEX) }

#### Delayed:Job deserialization

> Delayed::DeserializationError: Job failed to load: undefined method `allocate' for "ActiveModel::Attribute::FromDatabase":String

##### Solution

Don't serialize "rich" objects (ie objects like full `ActiveRecord::Base` instances) - only pass simple, Ruby instances like `String`, `Integer` etc, which we can reliably deserialize.

### 5.0 → 5.1

#### Conditional validations passed as string

> ActiveSupport::DeprecationException: DEPRECATION WARNING: Passing string to be evaluated in :if and :unless conditional options is deprecated and will be removed in Rails 5.2 without replacement. Pass a symbol for an instance method, or a lambda, proc or block, instead

##### Solution

Pass the conditional as a lambda or block instead

From: `validates :some_attribute, :presence => true, :if => "person_identifier.nil?"`
To: `validates :some_attribute, :presence => true, :if => lambda { person_identifier.nil? }`

#### Optional associations fails in specs

> ActiveRecord::RecordInvalid: Validation failed: Some association must exist

##### Solution

Optional `belongs_to` associations must be declared as such.
Example: `belongs_to :some_association, :optional => true`

#### Xhr request failures in rspec

>  super: no superclass method `xhr' for #<RSpec::ExampleGroups:SomeController::WhenNotLoggedIn::HandlingGETTerms:0x007f8766c19540>

##### Solution

`xhr :action` in specs doesn't work anymore.

Change to, for example, `get :action, :xhr => true`

#### ActiveRecord::HasManyThroughOrderError

> ActiveRecord::HasManyThroughOrderError: Cannot have a has_many :through association 'Ticker#indices' which goes through 'Ticker#index_components' before the through association is defined.

##### Solution

`has_many :through` associations needs to be defined after their source association. So for all places where you have associations defined like

    class Car < ApplicationRecord
      has_many :tires, :through => :wheels
      has_many :wheels
    end

swap the associations around so they become

    class Car < ApplicationRecord
      has_many :wheels
      has_many :tires, :through => :wheels
    end

#### `render :text` is now `render :plain`

Doesn't work:

    render :text => "OK"

The above likely causes `ActionView::MissingTemplate` as ActionView doesn't realise it has rendered and thus continues the rendering process and looks for a template.

Works:

    render :plain => "OK"


### 4.2 → 5.0

* [Official Guide](https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#upgrading-from-rails-4-2-to-rails-5-0)

#### `params#to_hash`

If you are sending `to_hash` to the `params` object anywhere, it'd likely need to be changed to `to_unsafe_hash`:

> DEPRECATION WARNING: #to_hash unexpectedly ignores parameter filtering, and will change to enforce it in Rails 5.1. Enable `raise_on_unfiltered_parameters` to respect parameter filtering, which is the default in new applications. For the existing deprecated behaviour, call #to_unsafe_h instead.

This ensures that all parameters are included in the returned hash instead of just the permitted ones.


#### database default values of an attribute stops working after the upgrade

### example `BookingEvent`

default value for spam is true

`self def.default_scope { where(:spam => false) }`

`BookingEvent.new.spam?` = `false`

##### Solution

Don't use default scopes.
Else ensure that new instances are created with the proper values.

> The default_scope is also applied while creating/building a record. It is not applied while updating a record.

##### References

* http://api.rubyonrails.org/classes/ActiveRecord/Scoping/Default/ClassMethods.html


#### Undefined method (for ActiveRecord_AssociationRelation)

> undefined method `to_sentence' for #<Index::ActiveRecord_AssociationRelation:0x007fbf5712a930>

Looks like Associations no longer are Arrays, and/or `to_sentence` is no longer mixed into AssociationRelation. The simple solution is to simple convert the relation to an array:

    virtual_portfolio.indices.display_order.to_a.to_sentence

#### Attempting to generate a URL from non-sanitized request parameters!

> Attempting to generate a URL from non-sanitized request parameters! An attacker can inject malicious data into the generated URL, such as changing the host. Whitelist and sanitize passed parameters to be secure.

##### Solution

Dont pass `params` directly to a URL builder, for example in:

    = simple_form_for :timeframe, :url => params do |form|

Instead, be explicit about the params you actually allow, for example:

    = simple_form_for :timeframe, :url => params.permit(:controller, :action) do |form|

##### References

* http://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html#actioncontroller-parameters-no-longer-inherits-from-hashwithindifferentaccess

### 4.1 → 4.2

* [Official upgrade guide](https://guides.rubyonrails.org/upgrading_ruby_on_rails.html#upgrading-from-rails-4-1-to-rails-4-2)
* [RailsDiff](http://railsdiff.org/4.1.16/4.2.11.1)

### 4.0 → 4.1

* [Official Upgrade Guide](http://guides.rubyonrails.org/upgrading_ruby_on_rails.html#upgrading-from-rails-4-0-to-rails-4-1)
* [RailsDiff](http://railsdiff.org/4.0.13/4.1.16)

#### Undefined method `shift` (for ActiveRecord::Relation)

> undefined method `shift' for #<Movie::ActiveRecord_AssociationRelation:0x00000114e49e30>

##### Solution

Dont use array mutating methods directly on ActiveRecord relations, as they are not allowed anymore. This also includes `map!`, `delete_if`, `compact!` and similar methods. If needed, convert them to arrays first (`.to_a`)


### 3.1 → 3.2

#### MySQL: Specified key was too long

When running `rake db:schema:load`:

    ActiveRecord::StatementInvalid: Mysql2::Error: Specified key was too long; max key length is 767 bytes: CREATE UNIQUE INDEX `index_annoying_closings_on_ip_address` ON `annoying_closings` (`ip_address`)

##### Solution

Switch the schema dump to `:sql`:

    config.active_record.schema_format = :sql

It seems the dump generated by `rake db:schema:dump` doesn't include the limit/length of the index, so `rake db:schema:load` cannot load the dump.

#### Undefined method: `read_inheritable_attribute`

    .../active_record/dynamic_matchers.rb:55:in `method_missing': undefined method `read_inheritable_attribute' for #<Class:0x007fcde359d900> (NoMethodError)

##### Solution

Rewrite to use [`class_attribute`](http://apidock.com/rails/v3.2.1/Class/class_attribute)


#### Undefined method `call` for `:raise:Symbol`

    ActionView::Template::Error: undefined method `call' for :raise:Symbol

##### Solution

Change

    config.active_support.deprecation = :raise

to

    config.active_support.deprecation = :stderr

This isn't quite the same behavior, though.

##### References

* http://stackoverflow.com/questions/13334975/undefined-method-call-for-silencesymbol-error

#### Undefined method: `update_details`

> NoMethodError: undefined method `update_details' for #<ActionView::LookupContext:0x007ff0bea09dd8>

##### Solution

Upgrade prototype-rails to ~> 3.2.1.

### 2.x → 3.x

* sendmail, exim doesn't work: https://github.com/gitlabhq/gitlabhq/issues/4866

* Rename all `Mailer.deliver_foo` to `Mailer.foo.deliver`
* Rename mail templates with `foo.erb` to match their actual content type, i.e. `foo.html.erb` or `foo.text.erb`.
* Change `@body["foo"] = "bar"` to `@foo = "bar"` in mailers
* Remove all `default_scope`s with :order - they will override all order clauses
