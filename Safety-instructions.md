The safety instructions in RUBIONtail have been re-implemented to allow for instructions only on demand. 

Thus, the data has to be transferred:

- Loop through the `RUBIONUser`s
  - Clear all `SafetyInstruction2UserRelation` for the respective user
  - Loop through `needs_safety_instructions`
  - Create a `SafetyInstruction2UserRelation` for the user and the respective instruction

Same for `StaffUser`s

The update process is implemented in `userdata/update_safety_instructions.py` and can be executed by importing this module in the shell. However, this simple process does delete the existing information in the new system. Thus, we should fix a date to switch from the old to new system.