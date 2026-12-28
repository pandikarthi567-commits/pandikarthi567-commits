# Orbit Courier · Stage 3/3

**Relay unlocked!** The beacon uses multiplication by three.

### Docking protocol

The docking system accepts a ship only when **all three conditions** are true:

```python
has_clearance = True
speed = 2
distance = 5
can_dock = has_clearance and speed <= 2 and distance <= 5
```

What is the value of `can_dock`?

- [True — initiate docking](success.md)
- [False — abort docking](retry.md)
- [None — wait for another signal](retry.md)

[Restart mission](README.md)
