If you want to use `CURL` to test ZeroMQSB Provider, you can use set of scripts that are available in `test` folder.
These sample scripts also takes care of basic auth that is needed to contact ONOS rest interface.

## [`createFlow-CURL.sh`] (https://github.com/kspviswa-Vz/myapps/blob/master/zeromqprovider/test/createFlow-CURL.sh)

This script takes [ sample JSON input] (https://github.com/kspviswa-Vz/myapps/blob/master/zeromqprovider/test/sample.json) and performs a `POST` towards custom flow store.

## [`createFPC-CURL.sh`] (https://github.com/kspviswa-Vz/myapps/blob/master/zeromqprovider/test/createFPC-CURL.sh)

This script takes FPC create [JSON input] (https://github.com/kspviswa-Vz/myapps/blob/master/zeromqprovider/test/createFPC.json) and performs a `POST` towards custom flow store.

_Note : [Original FPC payload] (https://github.com/kspviswa-Vz/myapps/blob/master/zeromqprovider/test/createFPC.json-bk) has been modified to fit into custom flow store data model._
