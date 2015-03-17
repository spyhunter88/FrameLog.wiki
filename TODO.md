# TODO:

- 1 Set Attribute for DB Generated Value.
- In the first step, I collect originalValue, newValue (base on memory-heap) as usual. Include MethodInfo for this getter property.
- In the Bake() step, I will re-create Delegate function and Calculate new value.
- I can't create delegate function in the first step because I don't have right entity, only have ObjectStateEntry and from this I can not retrieve delegate.