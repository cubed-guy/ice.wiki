### Assignments

Here is the place-holder syntax for the different types of assignments:

```python
varL = varR          # `varL` gets the data of `varR`
varL = pointerR      # `varL` gets the data `pointerR` points to
pointerL = varR      # `pointerL` points to `varR`
pointerL = pointerR  # `pointerL` points to the data `pointerR` points to
pointerL := pointerR # `pointerL` points to the data `pointerR` points to and ownership is transferred
pointerL -> pointerR # data pointed by `pointerR` gets data pointed by `pointerL`
```