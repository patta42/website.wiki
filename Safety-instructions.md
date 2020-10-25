The safety instructions in RUBIONtail have been re-implemented to allow for instructions only on demand. 

Thus, the data has to be transferred:

- Loop through the `RUBIONUser`s
  - Clear all `SafetyInstruction2UserRelation` for the respective user
  - Loop through `needs_safety_instructions`
  - Create a `SafetyInstruction2UserRelation` for the user and the respective instruction

Same for `StaffUser`s