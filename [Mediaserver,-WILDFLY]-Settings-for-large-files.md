* [root@29109490c66c bin]# ./jboss-cli.sh 
* You are disconnected at the moment. Type 'connect' to connect to the server or 'help' for the list of supported commands.
* [disconnected /] connect
* [standalone@localhost:9990 /]  /subsystem=undertow/server=default-server/http-listener=default/:write-attribute(name=max-post-size,value=25485760)
* {
*     "outcome" => "success",
*     "response-headers" => {
*         "operation-requires-reload" => true,
*         "process-state" => "reload-required"
*     }
* }
* [standalone@localhost:9990 /] reload
* [standalone@localhost:9990 /] /subsystem=undertow/server=default-server/http-listener=default/:write-attribute(name=max-post-size,value=26485760)
* {
*     "outcome" => "success",
*     "response-headers" => {
*         "operation-requires-reload" => true,
*         "process-state" => "reload-required"
*     }
* }


* [standalone@localhost:9990 /] reload

# Todo
Öka value, testa den största filen i zip-mappen

