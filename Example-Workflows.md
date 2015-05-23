# Error trapping

Here is a basic workflow rule that should be the last enabled one.  It is used to provide a generic message in addition to the specific errors raised by the various workflows.

````ruby
# = before_save = #
raise WorkflowError, 'Errors found. For Project errors, update the Project Admin request with correct info.' unless errors.blank?
````


# Watchers

````ruby
# Add authors/updaters to Watchers
#
# Sets: Watcher

# = before_save = #
if subject.present?
	self.add_watcher(User.current) unless watched_by?(User.current)
end
````
