# Resolución y actualización de un Deployment

```mermaid
flowchart LR
    Ref["Referencia miapp:v1"] --> Lookup["Resolución local habilitada"]
    Lookup --> Tag["ImageStreamTag"]
    Tag --> Deploy["Deployment web"]
    Deploy --> Pods["Pods"]
    Import["Nueva importación"] --> Tag
    Tag -. "trigger configurado" .-> Update["Actualizar imagen"]
    Update --> Deploy
```

La resolución local permite utilizar la referencia corta. Un trigger de imagen configurado por separado es el que permite actualizar el Deployment cuando cambia el tag.

[Volver a la guía](../imagestreams.md)
