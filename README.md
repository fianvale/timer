# Timer

Classic POSIX-compliant script for countdown based on carriage return.
Prints the remaining time in `HH:MM:SS` format, generally speaking.
The exact output depends on how the initial value was specified.

Canonical, the leftmost component has a leading zero.
```sh
timer 00:10:00
timer 00:10:
# Output:
# 00:10:00
# 00:09:59
```

No-fill canonical, the leftmost component has no leading zero or is a zero.
```sh
timer ::600
timer 0:10:00
timer 0:5:300
# Output:
# 0:10:00
# 0:09:59
```

With a message.
```sh
timer 100 "Remaining: "
# Output:
# Remaining: 100
# Remaining:  99
```

Right-aligned, the default.
```sh
timer 100
# Output:
# 100
#  99
```

Left-aligned, with a leading dash.
```sh
timer -100
# Output:
# 100
# 99
```
