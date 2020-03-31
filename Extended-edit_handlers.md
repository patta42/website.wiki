RAI extends wagtail's edit_handlers to allow (at the time of writing) two more things:

- Showing and editing data that is not related to the model of the current edit_handler on the db level.
- Displaying values only

For this, RAI extends edit_handlers by a fifth `bind_to` option: `formset`. This is more or less the same as binding to a form and is only recognized by `edit_handlers` which require a formset instead of a form. The default way of reacting to a `bind_to` formset event is just passing it to the current children. Thus, the general order of binding an edit handler should be:
- model
- form
- formset
- instance
- request

Currently, the only edit_handler that works with formsets is ` RAIQueryInlinePanel`:

##  RAIQueryInlinePanel
### methods
**`__init__(self, name, model, query_callback, panels, *args, **kwargs)`**
* **`name`** Any name that can be used as a key. Since this is not related to any DB field, it is not called `field_name`
* **`model`** The model the panel works on. 
* **`query_callback`**: A callback to a function that returns a database query. The after binding an instance to the Panel, `query_Callback(instance)` is called. Should return a queryset.
* **`panels`** The children of this `edit_handler`
* the accepted kwargs are **`can_order`**, **`allow_add`**, **`can_delete`**, **`extra`**, **`max_num`**, **`validate_max`**, **`min_num`**, **`validate_min`** (not all working as expected)

I will continue the methods here, one day, maybe...

