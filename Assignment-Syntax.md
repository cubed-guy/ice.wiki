Here is the place-holder syntax for the different types of assignments (remember that varrs are pointers):

```sql
varL = varR          -- `varL` gets data of `varR`
varL = pointerR      -- `varL` gets data pointed by `pointerR`
pointerL = varR      -- `pointerL` points to `varR`
pointerL = pointerR  -- `pointerL` points to data pointed by `pointerR`
pointerL := pointerR -- `pointerL` points to data pointed by `pointerR` and is its new owner if `pointerR` was
pointerL -> pointerR -- data pointed by `pointerR` gets data pointed by `pointerL`
```