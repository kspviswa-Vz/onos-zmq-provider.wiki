### Starting ONOS

```
kspviswa@onos:~/onos_collection/onos-1.7.0/bin$ ./onos-service
Welcome to Open Network Operating System (ONOS)!
     ____  _  ______  ____
    / __ \/ |/ / __ \/ __/
   / /_/ /    / /_/ /\ \
   \____/_/|_/\____/___/

Documentation: wiki.onosproject.org
Tutorials:     tutorials.onosproject.org
Mailing lists: lists.onosproject.org

Come help out! Find out how at: contribute.onosproject.org

Hit '<tab>' for a list of available commands
and '[cmd] --help' for help on a specific command.
Hit '<ctrl-d>' or type 'system:shutdown' or 'logout' to shutdown ONOS.
```

### Activating app

`onos> app activate com.vz.onosproject.zeromqprovider`

_**### Note : Server is listening in port 7900**_

### De-Activating app

`onos> app deactivate com.vz.onosproject.zeromqprovider`

### (Un)Install app

`onos> app (un)install com.vz.onosproject.zeromqprovider`
