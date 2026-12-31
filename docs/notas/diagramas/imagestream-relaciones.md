# Relación entre imágenes y etiquetas

```mermaid
flowchart LR
    Registry["Registro de origen"] -->|importación| Stream["ImageStream: miapp"]
    Stream --> Tag1["ImageStreamTag: miapp:v1"]
    Stream --> Tag2["ImageStreamTag: miapp:estable"]
    Tag1 --> Image["Imagen por digest"]
    Tag2 --> Image
```

Las etiquetas pueden apuntar a la misma imagen, pero pueden evolucionar de forma independiente. La importación actualiza metadatos y referencias; no implica copiar las capas al registro integrado.

[Volver a la guía](../imagestreams.md)
