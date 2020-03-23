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