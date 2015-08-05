# Workflows

## Error trapping

Here is a basic workflow rule that should be the last enabled one.  It is used to provide a generic message in addition to the specific errors raised by the various workflows.

````ruby
# = before_save = #
raise WorkflowError, 'Errors found. Please contact the Admin for assistance as required.' unless errors.blank?
````

## Sending custom email (starting with 0.1.2)

This will send standard test email (look into `app/views/mailer/test_email.html.erb`) to `user#4`. Note that you can create your own template, specify it with `:template_name` and pass any variables to it with `:template_params`. 

You can also pass `:text_body` and `:html_body` without need to create any files.

````ruby
Mailer.custom_email(:user => User.find(4), :template_name => 'mailer/test_email', :template_params => {:url => "redmine.org"}).deliver
````

## Watchers

````ruby
# Add authors/updaters to Watchers
#
# Sets: Watcher

# = before_save = #
if subject.present?
	self.add_watcher(User.current) unless watched_by?(User.current)
end
````

## Creating subtask if the issue's status has changed.

````ruby
# = before_save = #
@need_create = status_id_changed? && !new_record?
# = after_save = #
if @need_create
  issue = Issue.create!(
    :author => User.current,
    :project => project,
    :tracker => tracker,
    :assigned_to => author,
    :parent_issue_id => id,
    :subject => "Subtask",
    :description => "Description")
end
````

## Prevent closing an issue if it has open descendants

````ruby
# = before_update = #
if subject.present?
	if closing? && descendants.find { |d| !d.closed? }
		errors.add '', 'Cannot close an item with Open children.'
	end
end
````

# Methods

## CustomValue

```ruby
# only valid in before_save scripts
def custom_field_value_was(cf)
	custom_value_for(cf.id).try(&:value)
end

# only valid in before_save scripts
def custom_field_value_changed?(cf)
	custom_field_value(cf.id) != custom_value_for(cf.id).try(&:value)
end
```

## IssueCustomValue

````ruby
# returns icf.value if visible, else nil
def visible_custom_value(icf, issue = self, user = User.current)
	issue.visible_custom_field_values(user)\
		.find { |cfv| cfv.custom_field == icf }
end

# returns icf.value if editable, else nil
def editable_custom_value(icf, issue = self, user = User.current)
	issue.editable_custom_field_values(user)
	.find { |cfv| cfv.custom_field == icf }
end
````