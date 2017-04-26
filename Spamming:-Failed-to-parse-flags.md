## Problem:
![](http://i.imgur.com/lQmpevg.png?1)

## Fix:
It's easy. Just remove these lines:
```
Flags:
  visible: true <-- Remove
  clearinv: false <-- Remove
  firstjoin: false <-- Remove
  replacearmor: false <-- Remove
  cost: 0 <--  Remove
  uses: 0 <-- Remove
  delay: 0.0 <-- Remove
  icon: EMERALD_BLOCK <-- Remove
  global: <-- Keep this and all below!
    visible: true
    cost: 0
    delay: 0.0
    firstjoin: false
```