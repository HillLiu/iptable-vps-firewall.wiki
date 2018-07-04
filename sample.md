```
#!/bin/bash

## Set outside network
EXT_IF="venet0:0"

## Service open to outside
OPEN_PORT="80 443 22"

## Trust (open all ports)
ALLOW_HOSTS=(
    "1.1.1.1"
    "2.2.2.2"
    "3.3.3.3"
)

host=$(printf " %s" "${ALLOW_HOSTS[@]}")

/yourpath/iptable-util -e $EXT_IF -o "$OPEN_PORT" -t "$host" 
```