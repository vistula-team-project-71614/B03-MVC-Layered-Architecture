# Task manager architecture

The excerpts use an illustrative task manager. The diagrams identify the calls or values that cross each boundary.

## One HTML detail request

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as DispatcherServlet
    participant C as Task controller
    participant A as Task service
    participant R as Task repository
    B->>S: GET /tasks/23
    S->>C: Invoke matching handler
    C->>A: get(23)
    A->>R: findById(23)
    R-->>A: Optional task
    A-->>C: Task summary
    C-->>S: Model attribute and view name
    Note over S: Resolve and render the template
    S-->>B: 200 and HTML
```

The diagram follows the successful path. A malformed ID fails during request conversion. A valid ID with no stored task reaches the lookup and can return 404.

## Logical layers and two entry points

```mermaid
flowchart TD
    subgraph P["Presentation layer"]
      B["Browser form"] --> H["HTML controller"]
      J["API client"] --> K["JSON controller"]
    end
    subgraph A["Application and domain"]
      S["Task service"] --> M["Task model"]
    end
    H --> S
    K --> S
    S --> R["Repository boundary"]
    subgraph D["Data access"]
      R --> I["Storage adapter"]
    end
```

The grouping shows responsibilities. The diagram does not assign deployments. Controller, service and storage adapter can run in one Java process, and the adapter can contact a separate database server if the design needs one.

## Application outcomes and transport decisions

| Application outcome | HTML interaction | JSON interaction |
|---|---|---|
| Title accepted and task saved | Redirect to the detail page | 201 Created, with a Location header |
| Blank title | Return form with a field error | 400 with a readable error |
| Requested task absent | A 404 page | 404 with a machine-readable error |
| Storage operation fails unexpectedly | Generic server-error page | Generic 5xx response |
