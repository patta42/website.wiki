I do not really understand the Wagtail/Django permission system or maybe it does not suit my needs. Thus, here are some ideas for a new one.

# Goal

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

# Implementation ideas

Permission are granted to groups. To avoid conflicts with wagtail, create your own Groups model `RAIgroups`.
  
Make a RAI permissions model:
  - `RAIgroup` -> key to Groups model
  - `model` -> key to model (might use django (or wagtail?) `context`, have not understood this yet) 
  - `permission` -> might be implemented as a number on base 3, see below

## How to store permissions

Due to the potential additional permissions, the major permission might have three values:

 - full (2)
 - some (1)
 - none (0)

The additional permissions might only have two values 
 - yes (1)
 - no (0)
   


  
