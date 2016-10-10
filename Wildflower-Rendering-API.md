## Rendering Clients
A Wildflower Rendering Client should communicate with the Wildflower Server via WebSockets. The default Wildflower Rendering client is Wildflower Web, which is a web application serverd by the Wildflower Server itself, though it is possible that others could implement their own Rendering CLients by following the conventions of the WebSocket API described below.

## Connecting to Rendering Endpoints
The Wildflower Server expects that a Rendering Client identify itself via a UUID, which should be the first message sent to each of the Wildflower WebSocket API endpoints.

## Rendering Endpoints
**/entity**  
` ` 