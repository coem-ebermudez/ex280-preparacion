# 5. Cuenta de servicio y escalado

[Vídeo](https://www.youtube.com/watch?v=Y0JHWqvkRcc) · [Índice y límites de evidencia](README.md)

**Verificado:** el título indexado menciona cuentas de servicio, escalado y autoscaling. **Inferido:** los nombres, recursos, valores y solución son una práctica original; no se verificó la transcripción ni el vídeo.

## Contexto y teoría

Una ServiceAccount identifica una carga ante la API; el RoleBinding le concede permisos en un namespace. Cambiar la cuenta de una plantilla no modifica automáticamente su autorización. El escalado manual ajusta réplicas deseadas; el HorizontalPodAutoscaler (HPA) cambia esa cantidad basándose en métricas. La utilización de CPU porcentual se compara con los requests, no con los límites. El HPA escala pods, no añade nodos.

```mermaid
flowchart LR
    SA["ServiceAccount"] --> P["Pods web"]
    RB["RoleBinding view"] --> SA
    H["HPA: 2 a 4"] -->|ajusta réplicas| D["Deployment web"]
    D --> P
    M["Métricas CPU"] --> H
    R["Request CPU"] --> H
```

[Archivo Mermaid del diagrama](diagramas/05-servicio-hpa.mmd).

## Enunciado y requisitos

En el proyecto de prueba `ex280-escalado`, asigna una cuenta `web-lector` a un Deployment `web` con contenedor `web`. Permite a esa cuenta consultar pods del proyecto con el ClusterRole `view`; escala manualmente a dos réplicas y crea un HPA con mínimo 2, máximo 4 y objetivo de CPU del 70 %.

**Finalización:** los pods nuevos usan la cuenta indicada, el binding tiene el sujeto correcto, se comprueban dos réplicas listas antes de activar el HPA y este observa métricas válidas. Después de activarlo, el número deseado puede variar entre 2 y 4 según la carga y las métricas.

Requiere un Deployment de práctica existente con selector `app=web`, permisos para gestionarlo y conceder `view`, capacidad para cuatro pods y API de métricas funcional. El ejemplo usa `autoscaling/v2`; comprueba su disponibilidad para tu versión. No imprimas ni guardes tokens de la cuenta.

Antes de modificar el Deployment, registra sus valores originales de cuenta de servicio, request de CPU y réplicas. Confirma que aún no exista un HPA llamado `web` ni otro HPA que controle el mismo Deployment; no sobrescribas recursos existentes.

### Objetivos y pasos del ejercicio

1. Crea la cuenta y el binding de lectura en el proyecto; actualiza el Deployment sin compartir tokens.
2. Configura el request de CPU y escala manualmente a dos réplicas listas antes de crear el HPA.
3. Configura mínimo 2, máximo 4 y objetivo 70 %. Comprueba cuenta, binding, estado del Deployment y métricas del HPA; no fuerces carga si no está autorizada.

## Solución

```bash
oc create serviceaccount web-lector -n ex280-escalado
oc create rolebinding lectura-web --clusterrole=view \
  --serviceaccount=ex280-escalado:web-lector -n ex280-escalado
oc set serviceaccount deployment/web web-lector -n ex280-escalado
oc rollout status deployment/web -n ex280-escalado --timeout=180s
```

`create serviceaccount` crea la identidad de carga; el RoleBinding le concede `view` solo en ese proyecto. `set serviceaccount` cambia la plantilla del Deployment para usarla y provoca un rollout. No concede permisos automáticamente; `view` es un ejemplo de rol integrado que debe evaluarse frente al mínimo requerido.

`oc create serviceaccount web-lector -n ex280-escalado` crea la identidad. En `oc create rolebinding lectura-web`, `--clusterrole=view` elige el rol, `--serviceaccount=ex280-escalado:web-lector` especifica namespace y nombre del sujeto, y `-n` sitúa el binding. `oc set serviceaccount deployment/web web-lector` cambia `serviceAccountName` de la plantilla; `oc rollout status ... --timeout=180s` espera el reemplazo y reporta errores o timeout.

```bash
oc set resources deployment/web -c web --requests=cpu=100m -n ex280-escalado
oc rollout status deployment/web -n ex280-escalado --timeout=180s
oc scale deployment/web --replicas=2 -n ex280-escalado
oc rollout status deployment/web -n ex280-escalado --timeout=180s
```

El request de CPU proporciona la base para la utilización porcentual. El escalado modifica el número deseado de réplicas; comprueba el estado antes de habilitar el HPA. Cada contenedor relevante debe tener request de CPU para que el HPA calcule la utilización.

`oc set resources ... -c web --requests=cpu=100m` modifica el request del contenedor seleccionado, conservando los demás campos no indicados; 100m es 0,1 CPU. `oc scale deployment/web --replicas=2` fija el número deseado, no garantiza pods listos. Las dos consultas `rollout status` esperan la propagación de los cambios; se debe revisar además la cantidad de réplicas disponibles.

```bash
oc apply -f - <<'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
  namespace: ex280-escalado
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 4
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
EOF
```

`apply` crea el HPA; su controlador ajusta el Deployment según CPU promedio relativa a los requests. No es equivalente al autoscaling de nodos. Una vez activo, el HPA puede sobrescribir el escalado manual.

`oc apply -f -` lee el YAML desde la entrada estándar mediante el here-document `<<'EOF'`. `scaleTargetRef` identifica `apps/v1` y el Deployment `web`; `minReplicas` y `maxReplicas` son los límites, `type: Resource`/`name: cpu` seleccionan la métrica y `averageUtilization: 70` fija el porcentaje medio deseado. La creación del HPA no confirma que la métrica esté disponible.

## Verificación

```bash
oc get pods -l app=web -n ex280-escalado -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.serviceAccountName}{"\n"}{end}'
oc describe rolebinding lectura-web -n ex280-escalado
oc get deployment web -n ex280-escalado
oc get hpa web -n ex280-escalado
oc describe hpa web -n ex280-escalado
```

Cada pod nuevo debe indicar `web-lector`; el binding debe referirse a esa cuenta y el Deployment mostrar sus réplicas deseadas disponibles. En el HPA, revisa métrica actual, objetivo, mínimo, máximo y condiciones. `<unknown>` o errores en eventos pueden indicar una métrica no disponible o requests ausentes; espera la recolección y revisa la API de métricas. No generes carga excesiva en un entorno compartido.

`oc get pods -l app=web ... -o jsonpath=...` recorre los pods y muestra nombre y cuenta; no revela tokens. `oc describe rolebinding` muestra rol y sujeto; `oc get deployment` muestra réplicas deseadas y disponibles; `oc get hpa` resume objetivo y réplicas y `oc describe hpa` aporta condiciones y eventos. Tras crear el HPA, la cantidad puede cambiar legítimamente entre 2 y 4: verifica las dos réplicas antes de activarlo y después comprueba que las disponibles correspondan a las deseadas.

Si tu identidad administrativa tiene permiso de impersonación, comprueba la autorización efectiva sin obtener un token:

```bash
oc auth can-i list pods -n ex280-escalado --as=system:serviceaccount:ex280-escalado:web-lector
```

El resultado esperado es `yes`. `--as` solicita evaluar como esa cuenta; un error de impersonación no significa necesariamente que falte el permiso de la cuenta. Otros bindings pueden concederle permisos adicionales.

## Diagnóstico de errores comunes

| Síntoma | Investigación y corrección |
|---|---|
| Cuenta en pods no coincide | Revisa `serviceAccountName` de la plantilla y el rollout; los pods anteriores no cambian de identidad en sitio. |
| `can-i` falla o devuelve `no` | Distingue falta de permiso de impersonación de falta de autorización; revisa sujeto, namespace y rol. |
| HPA muestra `<unknown>` | Revisa eventos del HPA, requests de CPU de todos los contenedores pertinentes y disponibilidad de la API de métricas. |
| Réplicas no alcanzan el objetivo | Revisa cuota, capacidad, readiness y eventos; no crees otro HPA para el mismo Deployment. |

## Limpieza opcional

En un Deployment preexistente, registra antes sus valores originales de cuenta, CPU y réplicas. Después de verificar que el HPA y binding son de este laboratorio:

```bash
oc delete hpa web -n ex280-escalado
oc delete rolebinding lectura-web -n ex280-escalado
```

Restaura manualmente los valores originales de la plantilla y de réplicas antes de eliminar la cuenta. Solo cuando ningún pod la utilice, ejecuta `oc delete serviceaccount web-lector -n ex280-escalado`. Si no conoces los valores originales, no sobrescribas el Deployment.

`oc delete hpa web` detiene ese controlador y `oc delete rolebinding lectura-web` elimina el permiso de proyecto; ambos usan `-n` para limitar el ámbito. `oc delete serviceaccount web-lector` elimina la identidad solo después de restaurar la plantilla y comprobar que no se usa.

## Conceptos relacionados

Compara ServiceAccount y usuario humano, RoleBinding y ClusterRoleBinding, requests y limits, HPA y autoscaler de nodos. La API y fuentes de métricas disponibles dependen de la versión y configuración del clúster.

[Cuentas de servicio oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/understanding-and-creating-service-accounts) · [API HPA oficial](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/autoscale_apis/horizontalpodautoscaler-autoscaling-v2)
