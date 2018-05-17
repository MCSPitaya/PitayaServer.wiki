PitayaServer provides support for [Server-Sent Events](https://html.spec.whatwg.org/multipage/server-sent-events.html) (SSE). These act as "push notifications" for the clients notifying them about (potential) changes to the relevant data.

# Operation
SSE uses HTTP Streaming to provide data to the clients. To subscribe to an SSE event source, the client contacts a REST endpoint that responds by opening an HTTP Stream. This stream remains open in the background and will be used by the server to send data to the client as needed.

# Limitations
Since the number of parallel HTTP connections to a single server is limited, the client SHOULD only subscribe to one event source at any given time.

# Data Delivery
Since PitayaServer uses a complex authorization scheme, it is unable to provide the updated data directly through SSE lest it be unnecessarily complex. Therefore it only provides a simple notification via SSE and delegates the fetching of the new data to the clients. Usually whenever a client received the notification, it should request the new data directly. All notifications share the same format, where `event` represents the event type to be listened for, and `data` a payload string providing the client with additional information about the event itself:
```json
{
  "event": "update",
  "data": [...]
}
```
Note: SSE delivers the data in plain text and not as JSON, however in the Angular client, the data is accessible through the format shown here.

# Endpoints
 - `GET /api/heartbeat/events` : a simple SSE-Source for testing purposes. Sends with an event of type `tick` every 10 seconds.
 - `GET /api/case/events` : Sends events whenever any case in the firm has changed in a way that might affect the case list. This includes adding new cases and changing case metadata.

# Client-Side Usage
Use the module [ng-event-source](https://www.npmjs.com/package/ng-event-source).

```ts
import {EventSourcePolyfill} from 'ng-event-source';

// Open a new event source (should be done in ngOnInit)
let eventSource = new EventSourcePolyfill('http://my/url', {headers: { Authorization: 'Bearer [...]' }});

eventSource.onmessage = (data => {
    this.zone.run(() => {
        // Do stuff here
    });
});

eventSource.onopen = (a) => {
    // Do stuff here
};

eventSource.onerror = (e) => {
    // Do stuff here
};

// Close the event source (should be done in ngOnDestroy)
eventSource.close();

```

# Server-Side Usage
The core functionality of SSE is abstracted away in the `SSEService`. this service handles creation of new streams, message routing and eviction of dead connections.

To provide an SSE endpoint, implement the following method:
```java
private @Autowired SSEService sse;
private @Autowired SecurityFacade security;

@GetMapping("/api/heartbeat/events")
public SseEmitter getEventStream() {
    Long firmId = security.getCurrentFirmId();
    //create(firmId, endpoint)
    return sse.create(firmId, "heartbeat");
}
```

To send an event to all clients registered on that endpoint call:
```java
//emit(firmId, endpoint, type, data)
sse.emit(1L, "heartbeat", "tick", new Date());
```