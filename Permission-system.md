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
   
For example, the `inactivate` permission is between the `create` and `edit` permissions. Thus, users who have the full `create` permission will be able to inactivate, but users with only the `edit` will not. However, users who are allowed to `inactivate` might not be allowed to `create`. Thus, having the `inactivate` permission grants `0100` (base 3). Having a permission score of `0200` (or larger) automatically grants `inactivate` a score between `0100` and `0122` requires checking the value of `inactivate`.

Using base 3 system is not intuitive, therefore here are the numbers:

    0000 ->  0   0001 ->  1   0002 ->  2
    0010 ->  3   0011 ->  4   0012 ->  5
    0020 ->  6   0021 ->  7   0022 ->  8
    0100 ->  9   0101 -> 10   0102 -> 11
    0110 -> 12   0111 -> 13   0112 -> 14
    0120 -> 15   0121 -> 16   0122 -> 17
    0200 -> 18   0201 -> 19   0202 -> 20
    0210 -> 21   0211 -> 22   0212 -> 23
    0220 -> 24   0221 -> 25   0222 -> 26
    1000 -> 27   1001 -> 28   1002 -> 29
    1010 -> 30   1011 -> 31   1012 -> 32
    1020 -> 33   1021 -> 34   1022 -> 35
    1100 -> 36   1101 -> 37   1102 -> 38
    1110 -> 39   1111 -> 40   1112 -> 41
    1120 -> 42   1121 -> 43   1122 -> 44
    1200 -> 45   1201 -> 46   1202 -> 47
    1210 -> 48   1211 -> 49   1212 -> 50
    1220 -> 52   1221 -> 53   1222 -> 54
    2000 -> 55   ...



Very longish. But since we only need to know if a permission score is larger or equal than the number in the respective position, this reduces to:

    0000 ->  0   
    0001 ->  1   
    0002 ->  2
    0010 ->  3
    0020 ->  6
    0100 ->  9
    0200 -> 18
    1000 -> 27
    2000 -> 55

One might map this to `0..8`:
 - no permission: 0
 - limited view permission: 1
 - full view permission: 2
 - limited edit permission: 3
 - full edit permission: 4
 - limited create permission: 5
 - full create permission: 6
 - limited delete permission: 7
 - full delete permission: 8

  
