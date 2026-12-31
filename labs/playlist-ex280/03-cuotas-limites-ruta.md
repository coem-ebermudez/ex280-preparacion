# 3. Cuotas, límites y ruta TLS

[Vídeo](https://www.youtube.com/watch?v=9l8_jd9FIs4) · [Índice y límites de evidencia](README.md)

**Verificado:** la descripción indexada menciona cuotas, límites y una ruta segura. **Inferido:** la aplicación, los números, pasos y criterios siguientes son un ejercicio original; no se verificó la transcripción ni el vídeo.

## Enunciado y requisitos

En un proyecto nuevo `ex280-recursos`, configura una cuota de 4 pods, hasta 2 CPU solicitadas y 2 GiB de memoria solicitada. Define por contenedor requests predeterminados de 100m y 128Mi, y límites predeterminados de 500m y 256Mi. Expón por ruta edge un Service HTTP de prueba llamado `web` con puerto `8080`.

**Finalización:** cuota y LimitRange muestran los valores; un pod nuevo sin recursos explícitos recibe los predeterminados; la ruta es admitida y responde por HTTPS con certificado confiable.

Requiere permisos para crear proyecto, recursos y ruta, un ingress funcional y una imagen web autorizada compatible con UID arbitrario y puerto 8080. Ajusta la imagen antes de aplicar el manifiesto. El endpoint de aplicación debe responder por HTTP en ese puerto. La ruta edge cifra desde el cliente al router, **no** el tramo HTTP router-pod.

## Solución

```bash
oc new-project ex280-recursos
oc create quota presupuesto --hard=pods=4,requests.cpu=2,requests.memory=2Gi -n ex280-recursos
```

`new-project` crea el proyecto y `create quota` impone los topes agregados. `requests.cpu` y `requests.memory` contabilizan los recursos solicitados, no el consumo instantáneo.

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

## Limpieza opcional

Tras confirmar que no hay recursos ajenos, `oc delete project ex280-recursos` elimina el proyecto completo, ruta y cargas de prueba. Borra el manifiesto local cuando no lo necesites.

[Cuotas oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/building_applications/quotas) · [Rutas oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/network_apis/route-route-openshift-io-v1)
