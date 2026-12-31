# 4. Diagnóstico de planificación y memoria

[Vídeo](https://www.youtube.com/watch?v=JZw0JSwbAII) · [Índice y límites de evidencia](README.md)

**Verificado:** título y descripción indexados mencionan nodeSelector, taints/tolerations y memoria. **Inferido:** síntomas, nombres, pasos y valores son una práctica original; no se verificó la transcripción ni el vídeo.

## Contexto y teoría

El scheduler elige un nodo que satisfaga simultáneamente etiquetas, taints, recursos y demás políticas. `nodeSelector` restringe los nodos por etiquetas; un taint `NoSchedule` rechaza pods sin una toleration coincidente, pero la toleration no selecciona el nodo. El request de memoria participa en la planificación; el límite controla el uso del contenedor y un exceso puede terminarlo con OOM. Las condiciones del clúster y sus políticas pueden imponer restricciones adicionales.

```mermaid
flowchart LR
    D["Deployment"] --> P["Pod pendiente"]
    P --> S["Scheduler"]
    NS["nodeSelector"] --> S
    T["Toleration"] --> S
    M["Request de memoria"] --> S
    N["Nodo worker: etiquetas y taints"] --> S
    S -->|si todas las condiciones cumplen| N
```

[Archivo Mermaid del diagrama](diagramas/04-planificacion.mmd).

## Enunciado y requisitos

En el proyecto de prueba `ex280-planificacion`, usa un Deployment existente `web` con contenedor `web`. Identifica por qué un pod no se programa, configura su plantilla para un nodo de laboratorio autorizado con la etiqueta de hostname conocida y, si el nodo tiene el taint específico descrito abajo, añade la toleration correspondiente. Ajusta la memoria a request `128Mi` y limit `256Mi`.

**Finalización:** el pod nuevo se programa en el nodo autorizado, aparece Ready, sus recursos coinciden con lo pedido y los eventos explican cualquier bloqueo restante.

Un administrador debe facilitar el nombre real de un nodo **worker de laboratorio** con etiqueta `kubernetes.io/hostname` igual a ese nombre y taint preexistente `laboratorio=ex280:NoSchedule`. No se crean ni se eliminan etiquetas o taints del nodo. Se requiere permiso de lectura de nodos y modificación del Deployment. Si no hay nodo apto o existen restricciones de proyecto, otros taints, cuotas o falta de capacidad, detente y consulta al administrador; la toleration no obliga al scheduler a elegir un nodo. No uses nodos de control.

Antes de modificar el Deployment, registra de forma segura sus valores originales de selector, tolerations y memoria; no guardes un manifiesto con posibles datos sensibles en el repositorio. Si no puedes restaurarlos después, usa un Deployment de prueba desechable.

### Objetivos y pasos del ejercicio

1. Identifica el pod, sus eventos y un worker autorizado con etiqueta y taint indicados; si no existe un fallo inicial, registra ese hecho en lugar de inventarlo.
2. Modifica solo la plantilla del Deployment para seleccionar ese nodo, tolerar ese taint y solicitar/limitar la memoria indicada.
3. Espera el rollout y verifica pod Ready en el nodo, valores efectivos y eventos. Si cualquier otra restricción impide la planificación, registra el bloqueo sin alterar nodos.

## Solución

```bash
oc get deployment web -n ex280-planificacion
oc get pods -l app=web -n ex280-planificacion -o wide
oc get nodes --show-labels
oc describe node NOMBRE_DEL_NODO
```

El Deployment y sus pods permiten identificar el estado y nodo; `get nodes --show-labels` y `describe node` muestran etiquetas, taints y capacidad. Sustituye `NOMBRE_DEL_NODO` por el nombre autorizado, sin escribirlo en un nodo distinto.

`oc get deployment web -n ex280-planificacion` consulta el controlador; `oc get pods -l app=web ... -o wide` selecciona pods por etiqueta y añade la columna del nodo. `oc get nodes --show-labels` lista nodos con sus etiquetas, y `oc describe node NOMBRE_DEL_NODO` muestra taints, capacidad y asignaciones; ambos requieren permisos de lectura de ámbito de clúster y no lo modifican.

```bash
oc describe pod NOMBRE_DEL_POD -n ex280-planificacion
oc logs NOMBRE_DEL_POD -c web -n ex280-planificacion
```

`describe pod` muestra eventos `FailedScheduling`, selector y estado; los logs ayudan si el contenedor sí arrancó. Los logs pueden no existir mientras el pod esté Pending. No todos los fallos de planificación son de memoria: revisa condiciones y eventos concretos.

`oc describe pod NOMBRE_DEL_POD -n ex280-planificacion` consulta ese pod y sus eventos; `oc logs ... -c web` solicita registros del contenedor nombrado. Sustituye el marcador por el nombre real; un fallo al obtener logs de un pod aún no iniciado no demuestra un error de aplicación.

Edita la plantilla del Deployment:

```bash
oc edit deployment web -n ex280-planificacion
```

En `spec.template.spec`, conserva los demás campos y añade o ajusta **solo** estas entradas; sustituye el valor por el hostname del nodo autorizado. Si ya hay `nodeSelector` o `tolerations`, integra las entradas en las estructuras existentes en lugar de duplicarlas:

```yaml
nodeSelector:
  kubernetes.io/hostname: NOMBRE_DEL_NODO
tolerations:
- key: laboratorio
  operator: Equal
  value: ex280
  effect: NoSchedule
```

El selector exige la etiqueta del nodo; la toleration permite ignorar ese taint específico. Otros selectores o taints siguen aplicándose. Guarda el editor y ejecuta:

```bash
oc set resources deployment/web -c web --requests=memory=128Mi --limits=memory=256Mi -n ex280-planificacion
oc rollout status deployment/web -n ex280-planificacion --timeout=180s
```

`set resources` modifica solo los campos de memoria indicados en la plantilla del contenedor; el rollout crea pods nuevos. Ajusta los valores si la aplicación o las políticas requieren otros; un límite demasiado bajo puede provocar `OOMKilled`.

`oc edit deployment web -n ex280-planificacion` abre el recurso para editar su plantilla; `key`, `operator: Equal`, `value` y `effect` describen exactamente la coincidencia del taint. `oc set resources` selecciona el contenedor con `-c web`, y `--requests=memory=128Mi` y `--limits=memory=256Mi` establecen memoria solicitada y máxima. `oc rollout status ... --timeout=180s` espera disponibilidad, o informa que se agotó el plazo; no elimina las causas del bloqueo.

## Verificación

```bash
oc get pods -l app=web -n ex280-planificacion -o wide
oc describe deployment web -n ex280-planificacion
oc describe pod NOMBRE_DEL_POD_NUEVO -n ex280-planificacion
```

Confirma nodo, readiness, selector, toleration, requests/limits y eventos. Ante reinicios revisa `oc logs NOMBRE_DEL_POD_NUEVO -c web --previous -n ex280-planificacion` y el estado anterior del contenedor; `--previous` puede fallar si no existe una instancia previa.

`get pods ... -o wide` muestra el nodo y estado; `describe deployment` muestra la plantilla y condiciones, mientras que `describe pod` evidencia los valores y eventos efectivos. En `oc logs ... --previous`, la opción consulta la instancia previa del contenedor seleccionado, útil tras un reinicio. El estado esperado es nodo autorizado, `Ready`, request `128Mi` y limit `256Mi`.

## Diagnóstico de errores comunes

| Síntoma | Investigación y corrección |
|---|---|
| `FailedScheduling`: selector no coincide | Compara exactamente el hostname y otras restricciones del proyecto con las etiquetas del nodo. |
| `untolerated taint` | Compara clave, valor y efecto; no cambies el taint del nodo ni toleres restricciones ajenas. |
| `Insufficient memory` | Revisa capacidad asignable, requests y cuotas; el límite no determina por sí solo la planificación. |
| `OOMKilled` o `CrashLoopBackOff` | Revisa estado anterior y logs; ajusta recursos solo si el ejercicio y la política lo permiten. |

## Limpieza opcional

Si el Deployment ya existía, vuelve a ejecutar `oc edit deployment web -n ex280-planificacion` y elimina **solo** el selector y toleration agregados, restaurando los valores originales de memoria documentados antes de comenzar. Comprueba con `oc rollout status deployment/web -n ex280-planificacion`. No uses una reversión global ni cambies taints o etiquetas del nodo; si no conoces el estado original, no sobrescribas el recurso.

## Conceptos relacionados

Repasa afinidad de nodos, `NoSchedule` y `NoExecute`, requests/limits, OOM y condiciones de readiness. El alcance de políticas de planificación puede variar entre versiones y configuraciones de OpenShift.

[Planificación y tolerations oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.16/html/logging/scheduling-resources) · [Documentación según versión](https://docs.redhat.com/en/documentation/openshift_container_platform/)
