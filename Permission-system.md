I do not really understand the Wagtail/Django permission system or maybe it does not suit my needs. Thus, here are some ideas for a new one.

== Goal ==

In general, the following permission should be available for all models:

 - _all_ (automatically granted to superusers)
 - delete 
 - create
 - edit
 - view

Some models might require additional permissions such as
 - inactivate/activate
 - prolong

These are permission are somewhere between the permission listed above. For example, one might be allowed to edit a model, but not to inactivate it.

Furthermore, it might be required to allow/disallow some actions on a view level. However, this might be implemented by `RAIAdmin` since I can't think of a situation where one user is allowed to edit a field in one view and another user is not. Unsure.

