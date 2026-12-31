# 3. Cuotas, límites y ruta TLS

[Vídeo](https://www.youtube.com/watch?v=9l8_jd9FIs4) · [Índice y límites de evidencia](README.md)

**Verificado:** la descripción indexada menciona cuotas, límites y una ruta segura. **Inferido:** la aplicación, los números, pasos y criterios siguientes son un ejercicio original; no se verificó la transcripción ni el vídeo.

## Contexto y teoría

ResourceQuota limita totales agregados en un proyecto. LimitRange aplica valores predeterminados y restricciones por recurso en la admisión; no sustituye el dimensionamiento de la aplicación ni modifica pods existentes. Un Service selecciona pods y una Route ofrece acceso externo. En terminación TLS edge, el router termina TLS y utiliza HTTP hacia el backend: el alcance de seguridad es distinto de re-encrypt o passthrough.

```mermaid
flowchart LR
    Q["ResourceQuota"] --> A["Admisión"]
    L["LimitRange"] --> A
    A --> P["Pod web"]
    C["Cliente HTTPS"] --> R["Router TLS edge"]
    R -->|HTTP| S["Service"]
    S --> P
```

[Archivo Mermaid del diagrama](diagramas/03-cuotas-ruta.mmd).

## Enunciado y requisitos

En un proyecto nuevo `ex280-recursos`, configura una cuota de 4 pods, hasta 2 CPU solicitadas y 2 GiB de memoria solicitada. Define por contenedor requests predeterminados de 100m y 128Mi, y límites predeterminados de 500m y 256Mi. Expón por ruta edge un Service HTTP de prueba llamado `web` con puerto `8080`.

**Finalización:** cuota y LimitRange muestran los valores; un pod nuevo sin recursos explícitos recibe los predeterminados; la ruta es admitida y responde por HTTPS con certificado confiable.

Requiere permisos para crear proyecto, recursos y ruta, un ingress funcional y una imagen web autorizada compatible con UID arbitrario y puerto 8080. Ajusta la imagen antes de aplicar el manifiesto. El endpoint de aplicación debe responder por HTTP en ese puerto. La ruta edge cifra desde el cliente al router, **no** el tramo HTTP router-pod.

### Objetivos y pasos del ejercicio

1. Crea el proyecto, configura cuota y LimitRange antes de crear pods.
2. Despliega un pod y un Service HTTP en 8080 y expón una ruta edge sin proporcionar claves privadas.
3. Comprueba los cuatro valores efectivos del pod, el uso y máximo de cuota, la admisión de la ruta y una respuesta HTTPS con CA confiable. Sin una CA confiable el último criterio queda pendiente.

## Solución

```bash
oc new-project ex280-recursos
oc create quota presupuesto --hard=pods=4,requests.cpu=2,requests.memory=2Gi -n ex280-recursos
```

`new-project` crea el proyecto y `create quota` impone los topes agregados. `requests.cpu` y `requests.memory` contabilizan los recursos solicitados, no el consumo instantáneo.

En `oc create quota presupuesto`, `presupuesto` nombra el ResourceQuota, `--hard` recibe los tres máximos y `-n ex280-recursos` define su ámbito. `2` CPU equivale a dos núcleos lógicos solicitados y `2Gi` a dos gibibytes. La salida debe confirmar la creación; consulta después el uso real.

```bash
oc apply -f - <<'EOF'
apiVersion: v1
kind: LimitRange
metadata:
  name: limites-web
  namespace: ex280-recursos
spec:
  limits:
  - type: Container
    defaultRequest:
      cpu: 100m
      memory: 128Mi
    default:
      cpu: 500m
      memory: 256Mi
EOF
```

`apply` crea el LimitRange; `defaultRequest` y `default` se aplican mediante admisión a contenedores nuevos que no especifiquen esos campos. No modifica retroactivamente pods existentes.

En `oc apply -f -`, `-f -` lee el manifiesto de entrada estándar; `<<'EOF'` inicia un here-document literal y `EOF` lo termina. `type: Container` aplica la política por contenedor; `100m` equivale a 0,1 CPU y `Mi` denota mebibytes. El LimitRange añade predeterminados, mientras que ResourceQuota verifica el agregado.

Guarda el siguiente manifiesto sin secretos como `web-recursos.yaml` fuera del repositorio y sustituye la imagen:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: ex280-recursos
spec:
  replicas: 1
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
      - name: web
        image: IMAGEN_WEB_AUTORIZADA
        ports:
        - containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: ex280-recursos
spec:
  selector: {app: web}
  ports:
  - name: http
    port: 8080
    targetPort: 8080
```

```bash
oc apply -f web-recursos.yaml
oc rollout status deployment/web -n ex280-recursos --timeout=180s
oc create route edge web-segura --service=web --port=http -n ex280-recursos
```

El Deployment crea el pod y el Service lo selecciona. `create route edge` crea la ruta TLS al Service y selecciona su puerto `http`; sin certificado propio se usa el certificado predeterminado del router, si existe. El host será asignado por el clúster cuando esté configurado para ello.

`oc apply -f web-recursos.yaml` aplica ambos documentos del archivo; sustituye primero la imagen. `oc rollout status deployment/web` sigue el Deployment, y `--timeout=180s` limita la espera. En `oc create route edge web-segura`, `--service=web` elige el Service, `--port=http` su puerto nombrado y `-n` el proyecto. El comando de creación no garantiza que el router admita la ruta.

## Verificación

```bash
oc describe quota presupuesto -n ex280-recursos
oc describe limitrange limites-web -n ex280-recursos
oc get pods -l app=web -n ex280-recursos
oc get pods -l app=web -n ex280-recursos -o jsonpath='{.items[0].spec.containers[0].resources}{"\n"}'
oc describe route web-segura -n ex280-recursos
oc get endpoints web -n ex280-recursos
```

El pod debe mostrar los cuatro valores predeterminados y la ruta una condición de admisión exitosa. Abre `https://HOST_ASIGNADO/` con un cliente que confíe en la CA apropiada; sustituye el host por el mostrado en `describe`. Un certificado no confiable es un fallo de verificación, no lo ignores con `-k`. Si no hay endpoint, revisa etiquetas, puerto y estado del pod.

`describe quota` muestra límites y uso; `describe limitrange` muestra los defaults. `get pods -l app=web` selecciona pods por etiqueta; `-o jsonpath=...` extrae recursos del primer pod y requiere que exista al menos uno. `describe route` permite ver host, terminación y admisión; `get endpoints web` comprueba destinos disponibles. Las columnas y el soporte de Endpoints/EndpointSlice dependen de la versión.

## Diagnóstico de errores comunes

| Síntoma | Investigación y corrección |
|---|---|
| Pod rechazado por cuota | Revisa `Used`/`Hard` y eventos; asegúrate de que los requests estén definidos y no excedan el agregado. |
| Pod sin defaults esperados | Verifica que se creó después del LimitRange y que no especifica ya esos recursos; inspecciona el pod efectivo, no solo el Deployment. |
| Ruta sin admisión o certificado no confiable | Revisa condiciones, host, router y CA del cliente; no desactives la verificación TLS. |
| HTTPS responde pero aplicación falla | Comprueba Service, endpoints, etiquetas, puerto y logs; edge protege solo hasta el router. |

## Limpieza opcional

Tras confirmar que no hay recursos ajenos, `oc delete project ex280-recursos` elimina el proyecto completo, ruta y cargas de prueba. Borra el manifiesto local cuando no lo necesites.

## Conceptos relacionados

Contrasta requests y limits, `LimitRange` y `ResourceQuota`, `Route` y Service, y terminación edge frente a re-encrypt/passthrough. Usa la documentación correspondiente a la versión instalada.

[Cuotas oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/building_applications/quotas) · [Rutas oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_apis/route-route-openshift-io-v1)
