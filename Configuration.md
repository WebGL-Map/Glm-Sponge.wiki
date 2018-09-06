# glm.conf configuration file
### Table of Contents
* [serverName](#serverName)
* [serverList](#serverList)
* [address](#address)
* [port](#port)
* [useSsl](#useSsl)

### serverName
* Description: The name of the server to send to the web map. This helps to identify the server from the client server list.
* Examples: `Jacks cool server`, `Survival`, `Minigames Server`

### serverList
* Description: The list of server to network together.
* Examples: 
    ```
    serverList=[
        "127.0.0.1:25565",
        "example.com:25565",
        "map.example.com:25565"
    ]
    ```
    Or empty for no extra linked servers.
    ```
    serverList=[
    ]
    ```
* Notes: The primary server / plguin should specify any child servers which also run this plugin if you want them to be linked. If a child server is specified the client will `NOT` fetch the `serverList` configuration option recursively. In simpler terms, the `serverList` configuration option will not be called for the child servers if it is present in the master server `serverList` configuration option.

### address
* Description: The address to start the WebSocket server on.
* Examples: `localhost`, `127.0.0.1`, `173.233.265.1`

### port
* Description: The port to start the WebSocket server on.
* Examples: `80`, `443`, `25568`
* Notes: Some browsers do not like using certain ports on certain connection types. I will list the conflicts below.
    * Chrome: Does not like accepting Secure WebSocket connections that are not using port 443 while the page is being loaded over HTTPS.
    * Cloudflare: [Allowed ports](https://support.cloudflare.com/hc/en-us/articles/200169156-Which-ports-will-Cloudflare-work-with-)

### useSsl
* Should the web socket server use ssl.
* Examples: `false`, `true`.