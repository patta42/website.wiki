The workflow for edit handlers is not documented, but I (guess I) need to understand it to develop my own.

Let's assume we render the `edit` view of `Page` model with a `TabbedInterface`. The `edit` view is [found here](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/views/pages.py#L315).

The first line concerning edit_handlers is:
```
edit_handler = page_class.get_edit_handler()
```  

The `get_edit_handler` method is defined as ([here](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L783)):
```
@cached_classmethod
def get_edit_handler(cls):
    """
    Get the EditHandler to use in the Wagtail admin when editing this page type.
    """
    if hasattr(cls, 'edit_handler'):
        return cls.edit_handler.bind_to_model(cls)

    # construct a TabbedInterface made up of content_panels, promote_panels
    # and settings_panels, skipping any which are empty
    tabs = []

    if cls.content_panels:
        tabs.append(ObjectList(cls.content_panels, heading=ugettext_lazy('Content')))
    if cls.promote_panels:
        tabs.append(ObjectList(cls.promote_panels, heading=ugettext_lazy('Promote')))
    if cls.settings_panels:
        tabs.append(ObjectList(cls.settings_panels, heading=ugettext_lazy('Settings'), classname="settings"))

    edit_handler = TabbedInterface(tabs, base_form_class=cls.base_form_class)
    return edit_handler.bind_to_model(cls)


Page.get_edit_handler = get_edit_handler
```
 
What does it do? It get the `edit_handler` definition from the model definition, if it has one, otherwise it builds a `TabbedInterface` with the default components. Most importantly, it returns 
```
return edit_handler.bind_to_model(cls)
```
The `bind_to_model` method is [defined as](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L129):
```
    def bind_to_model(self, model):
        new = self.clone()
        new.model = model
        new.on_model_bound()
        return new
```
This method clones the current instance of the edit_handler, sets the `model` property, executes `on_model_bound` and returns the cloned handler.

For a `TabbedInterface`, `on_model_bound` [is](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L279): 
```
def on_model_bound(self):
        self.children = [child.bind_to_model(self.model)
                         for child in self.children]
```
which essentially executes the `bind_to_model` method of the `edit_handler`'s children. The children have been set in the [constructor](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L243).

Up to here, every `edit_handler` now has a `model` property, if I understand this correctly.

Next in the `view`, [this line](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/views/pages.py#L334) follows:
```
    form_class = edit_handler.get_form_class()
```

The important lines of [`get_form_class`](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L336) are:
```
        model_form_class = getattr(self.model, 'base_form_class',
                                   WagtailAdminModelForm)
        base_form_class = self.base_form_class or model_form_class

        return get_form_for_model(
            self.model,
            form_class=base_form_class,
            fields=self.required_fields(),
            formsets=self.required_formsets(),
            widgets=self.widget_overrides())
```
which just checks for a definition of a form class in the model (property `base_form_class`), or in the definition of the `edit_handler` (`self.base_form_class`) or uses `WagtailAdminModelForm` as fallback. It then returns the result of a call to [`get_form_for_model`](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L34). This function is defined as:

```
def get_form_for_model(
    model, form_class=WagtailAdminModelForm,
    fields=None, exclude=None, formsets=None, exclude_formsets=None, widgets=None
):

    # django's modelform_factory with a bit of custom behaviour
    attrs = {'model': model}
    if fields is not None:
        attrs['fields'] = fields
    if exclude is not None:
        attrs['exclude'] = exclude
    if widgets is not None:
        attrs['widgets'] = widgets
    if formsets is not None:
        attrs['formsets'] = formsets
    if exclude_formsets is not None:
        attrs['exclude_formsets'] = exclude_formsets

    # Give this new form class a reasonable name.
    class_name = model.__name__ + str('Form')
    bases = (object,)
    if hasattr(form_class, 'Meta'):
        bases = (form_class.Meta,) + bases

    form_class_attrs = {
        'Meta': type(str('Meta'), bases, attrs)
    }

    metaclass = type(form_class)
    return metaclass(class_name, (form_class,), form_class_attrs)
```

The wagtail people (in one code comment) advise to use `base_form_class`es derived from [`WagtailModelForm`](https://github.com/wagtail/wagtail/blob/36e777418f308fd6aa359e1c953afcf4ab041571/wagtail/admin/forms/models.py#L59) only. This, this procedure ensures that we end up with a form with the correct widgets and the properties (if set):
 - `model`
 - `fields`
 - `exclude`
 - `widgets`
 - `formsets`
 - `exclude_formsets`

Let's assume we have a `GET` request, we end up [here](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/views/pages.py#L508) in the `view`:
```
form = form_class(instance=page, parent_page=parent)
edit_handler = edit_handler.bind_to_instance(instance=page, form=form, request=request)
```
The first line initiates the `form` of class `form_class` as generated above, then the `bind_to_instance` method of the `edit_handler` is executed. This [method is](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L138):
```
def bind_to_instance(self, instance=None, form=None, request=None):
        new = self.bind_to_model(self.model)

        if not instance:
            raise ValueError("EditHandler did not receive an instance object")
        new.instance = instance

        if not form:
            raise ValueError("EditHandler did not receive a form object")
        new.form = form

        if request is None:
            raise ValueError("EditHandler did not receive a request object")
        new.request = request

        new.on_instance_bound()

        return new
```
This methods clones the `edit_handler` again (in `bind_to_model`) and populates `instance`, `form` and `request` and call `on_instance_bound`. For a `TabbedInterface` (or anything derived from `BaseCompositeEditHandler`), this [methods is](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L283):
```
def on_instance_bound(self):
        children = []
        for child in self.children:
            if isinstance(child, FieldPanel):
                if self.form._meta.exclude:
                    if child.field_name in self.form._meta.exclude:
                        continue
                if self.form._meta.fields:
                    if child.field_name not in self.form._meta.fields:
                        continue
            children.append(child.bind_to_instance(instance=self.instance,
                                                   form=self.form,
                                                   request=self.request))
        self.children = children
```

This handles children of type `FieldPanel` special: If the corresponding `field_name` is listed in the `form`'s `exclude` meta property or are not listed in `form`'s `fields` meta property, they are removed from the list of children. I guess, this assumes that in the end, every field of a form is rendered by a `FieldPanel` and ensures that only the panels that contain fields that should be rendered are rendered.

Next in the view, [rendering happens](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/views/pages.py#L530) (here cut to the two elements of interest of Context):
```
return render(request, 'wagtailadmin/pages/edit.html', {
        'edit_handler': edit_handler,
        'form': form,
    })
```
In the [respective template](https://github.com/wagtail/wagtail/blob/stable/2.4.x/wagtail/admin/templates/wagtailadmin/pages/edit.html), this is the most interesting line:
```
{{ edit_handler.render_form_content }}
```
which calls [this method](https://github.com/wagtail/wagtail/blob/88bd3e2198c467efc45d63ff7ca2808e63586627/wagtail/admin/edit_handlers.py#L226):
```
def render_form_content(self):
        """
        Render this as an 'object', ensuring that all fields necessary for a valid form
        submission are included
        """
        return mark_safe(self.render_as_object() + self.render_missing_fields())
```
Essentially, this calls the `render_as_object` method of the `edit_handler`, and after that renders fields that have not been rendered but are required (in `render_missing_fields`).

In the end, this leads to fields rendered by their `edit_handler`s if the fields are listed in the `form`.


