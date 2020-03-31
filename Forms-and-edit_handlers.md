This is an attempt to summarize how the RAI admin interface works regarding `forms` and `edit_handlers`. The key goal is to avoid using a lot of views and instead putting the logic in `edit_handlers`, which therefore are not only used for editing, but also for displaying data. On the same time, the feature to get a `form` from the `edit_handler` which validates correctly should not be removed, avoiding complex validate sessions where possible.

###  edit_handler.get_form_class()

Returns the (main) form class of the `edit_handler`. The form is derived from `RAIModelAdminForm`. It can be used like this (if data was received from a POST request):

```
form_class = edit_handler.get_form_class()
form = form_class(request.POST, request.FILES)
if form.is_valid():
   ...
```
This form contains formsets if there are related fields bound to the model.

### edit_handler.get_additional_formsets()

returns a dict of additional formsets that are not, on the database level, bound to the model. The dict looks like this:
```
{ 
    key : <formset_class>
}
```

They should be initiated with the prefix argument:

```
formsets = {}
for key, formset_class in additional_formsets.items():
    formsets.update({ key, formset_class(request.POST, request.FILES, prefix = key) })
```






