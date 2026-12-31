# 1. Proyecto, RBAC y base de datos

[Vídeo](https://www.youtube.com/watch?v=250cIQ9hY64) · [Índice y límites de evidencia](README.md)

**Verificado:** la descripción indexada menciona proyecto, roles, cuota de dos pods y base MySQL. **Inferido:** el ejercicio, sus nombres, valores y solución son originales; no se verificó la transcripción ni el vídeo.

## Contexto y teoría

Un proyecto es un espacio de nombres para aislar recursos. Un RoleBinding asocia sujetos con un Role o ClusterRole en el proyecto: `view` permite consultar muchos recursos, mientras que `edit` permite modificar una selección más amplia. Los permisos efectivos son la unión de todos los bindings aplicables y dependen de la versión y configuración. Un ResourceQuota limita el total admitido, no reserva capacidad de nodo. Un Deployment mantiene pods; un Service selecciona pods por etiqueta y ofrece una dirección interna estable. Un Secret desacopla credenciales del manifiesto, pero requiere RBAC y protección apropiados; no es una bóveda por sí solo.

```mermaid
flowchart LR
    U["Usuario alumno"] --> RB["RoleBinding view"]
    G["Grupo equipo-lab"] --> RE["RoleBinding edit"]
    RB --> P["Proyecto"]
    RE --> P
    P --> Q["Cuota: 2 pods"]
    P --> D["Deployment DB"]
    S["Secret"] --> D
    D --> POD["Pod MySQL"]
    SV["Service interno"] --> POD
    C["Cliente SQL"] --> SV
```

[Archivo Mermaid del diagrama](diagramas/01-rbac-db.mmd).

## Enunciado y requisitos

En un clúster autorizado crea el proyecto nuevo `ex280-rbac-lab`. Otorga `view` al usuario existente `alumno` y `edit` al grupo existente `equipo-lab`; limita el proyecto a dos pods y despliega una base de datos MySQL de prueba con un solo pod y un Service interno.

**Finalización:** bindings con los sujetos correctos, cuota `pods=2`, Deployment disponible, Service con endpoints y conexión SQL verificada desde un cliente autorizado.

Necesitas permisos para crear proyecto, roles y cuota y usuarios/grupos ya existentes. Usa una imagen MySQL compatible con UID arbitrario y las variables `MYSQL_USER`, `MYSQL_PASSWORD` y `MYSQL_DATABASE`; sustituye `IMAGEN_MYSQL_AUTORIZADA` en el manifiesto por una referencia accesible validada para tu entorno. La autenticación y almacenamiento exactos dependen de la imagen: comprueba también sus requisitos de inicialización. Este ejemplo usa almacenamiento efímero y no es para datos reales.

### Objetivos y pasos del ejercicio

1. Crea el proyecto y asigna los dos permisos indicados sin conceder roles globales.
2. Limita la cantidad de pods, prepara el Secret y despliega una réplica y un Service interno en el puerto 3306.
3. Comprueba los sujetos, el límite, la disponibilidad, los endpoints y una consulta SQL. El estado esperado es cuota máxima 2, al menos un endpoint y resultado SQL `1`; una prueba no reemplaza las demás.

## Solución

```bash
oc new-project ex280-rbac-lab
oc create rolebinding lectura-alumno --clusterrole=view --user=alumno -n ex280-rbac-lab
oc create rolebinding edicion-equipo --clusterrole=edit --group=equipo-lab -n ex280-rbac-lab
oc create quota cupo-pods --hard=pods=2 -n ex280-rbac-lab
```

`new-project` crea y selecciona el proyecto; `create rolebinding` enlaza los ClusterRoles integrados a los sujetos en ese proyecto, sin crear el usuario ni el grupo. `--hard=pods=2` limita la cantidad total de pods. El acceso efectivo también puede derivar de otros bindings.

`--clusterrole=view` o `--clusterrole=edit` identifica el rol; `--user` y `--group` seleccionan el tipo de sujeto, y `-n` el proyecto donde se aplica el binding. `cupo-pods` es el nombre de la cuota; `--hard=pods=2` define el máximo, no el número de pods que se crean. Cada creación debe confirmar el recurso o mostrar un error.

Crea el Secret `db-lab` con claves `user`, `password` y `database` por el procedimiento seguro del entorno, sin guardar valores en este repositorio ni escribirlos como argumentos de comandos. Por ejemplo, en una terminal Bash privada, usa el siguiente bloque autocontenido, que solicita los valores interactivamente y limpia los archivos temporales al salir de la subshell:

```bash
(
  set -e
  umask 077
  directorio="$(mktemp -d)"
  trap 'rm -f "$directorio/user" "$directorio/password" "$directorio/database"; rmdir "$directorio"' EXIT
  read -r -p 'Usuario de prueba: ' usuario
  read -r -p 'Base de prueba: ' base
  read -r -s -p 'Contraseña de prueba: ' clave
  printf '\n'
  printf '%s' "$usuario" > "$directorio/user"
  printf '%s' "$base" > "$directorio/database"
  printf '%s' "$clave" > "$directorio/password"
  unset usuario base clave
  oc create secret generic db-lab -n ex280-rbac-lab \
    --from-file=user="$directorio/user" \
    --from-file=password="$directorio/password" \
    --from-file=database="$directorio/database"
)
```

`umask` restringe los archivos temporales; `read -s` evita mostrar la contraseña y `--from-file` carga cada clave. No muestres el Secret ni compartas la terminal. Si el proceso es interrumpido de forma que no se ejecute `trap`, verifica y elimina de forma segura su directorio temporal.

La subshell `(...)` mantiene variables y `umask` locales; `set -e` detiene ante un fallo, `mktemp -d` crea el directorio, y `trap ... EXIT` intenta limpiar sus tres archivos conocidos. `read -r` conserva barras invertidas, `-p` muestra el mensaje y `-s` no hace eco; `printf '%s'` evita añadir saltos de línea a los valores. `unset` elimina variables de la shell y `oc create secret generic` crea el objeto: cada `--from-file=clave=ruta` especifica la clave del Secret y su archivo fuente.

Guarda el siguiente manifiesto **sin contraseñas** fuera del repositorio como `db-lab.yaml`, sustituye la imagen y aplícalo:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: db-lab
  namespace: ex280-rbac-lab
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: db-lab
  template:
    metadata:
      labels:
        app: db-lab
    spec:
      containers:
      - name: mysql
        image: IMAGEN_MYSQL_AUTORIZADA
        ports:
        - containerPort: 3306
        env:
        - name: MYSQL_USER
          valueFrom:
            secretKeyRef: {name: db-lab, key: user}
        - name: MYSQL_PASSWORD
          valueFrom:
            secretKeyRef: {name: db-lab, key: password}
        - name: MYSQL_DATABASE
          valueFrom:
            secretKeyRef: {name: db-lab, key: database}
---
apiVersion: v1
kind: Service
metadata:
  name: db-lab
  namespace: ex280-rbac-lab
spec:
  selector:
    app: db-lab
  ports:
  - name: mysql
    port: 3306
    targetPort: 3306
```

```bash
oc apply -f db-lab.yaml
oc rollout status deployment/db-lab -n ex280-rbac-lab --timeout=180s
```

`apply` crea Deployment y Service; las referencias leen las claves del Secret sin poner sus valores en el manifiesto. `Recreate` evita solapar pods de esta base durante cambios, y `rollout status` espera la disponibilidad hasta el plazo indicado.

En `oc apply -f db-lab.yaml`, `-f` señala el archivo con ambos recursos. El selector `app=db-lab` debe coincidir con la etiqueta del pod; `targetPort` apunta al puerto del contenedor. `rollout status deployment/db-lab` sigue el controlador y `--timeout=180s` limita la espera del cliente, sin corregir fallos del clúster.

## Verificación

```bash
oc get rolebinding lectura-alumno edicion-equipo -n ex280-rbac-lab -o wide
oc describe quota cupo-pods -n ex280-rbac-lab
oc get deployment/db-lab service/db-lab -n ex280-rbac-lab
oc get pods -l app=db-lab -n ex280-rbac-lab
oc get endpoints db-lab -n ex280-rbac-lab
```

Revisa los sujetos con `oc describe rolebinding lectura-alumno -n ex280-rbac-lab` y `oc describe rolebinding edicion-equipo -n ex280-rbac-lab`. La cuota debe mostrar máximo 2; el endpoint debe tener una dirección. Si la imagen incluye el cliente `mysql`, abre una terminal del pod y comprueba la conexión al Service:

```bash
oc rsh -n ex280-rbac-lab pod/NOMBRE_DEL_POD
mysql -h db-lab -u USUARIO_DE_PRUEBA -p NOMBRE_DE_BASE
```

Sustituye los marcadores por el pod y los valores elegidos, y escribe la contraseña solo cuando el cliente la solicite. En el cliente SQL ejecuta `SELECT 1;`, espera el resultado `1` y sal del cliente y de la terminal con `exit`. Si la imagen no incluye ese cliente, usa otro cliente autorizado dentro de la red del clúster. La disponibilidad de un pod no demuestra por sí sola que la conexión SQL funcione.

`get rolebinding ... -o wide` muestra bindings; `describe` detalla sujetos y rol. `describe quota` compara `Used` y `Hard`; `get` con `-l app=db-lab` filtra pods y `get endpoints` muestra direcciones del Service. `oc rsh` abre una shell remota en el pod; en `mysql`, `-h` elige Service, `-u` usuario y `-p` pide la contraseña interactivamente. La respuesta esperada es una fila con `1`.

## Diagnóstico de errores comunes

| Síntoma | Investigación y corrección |
|---|---|
| `Forbidden` al crear bindings | Revisa permisos de quien administra y el proyecto en `-n`; no concedas privilegios globales para ocultar el error. |
| Pod no creado o rechazado por cuota | `oc describe quota cupo-pods -n ex280-rbac-lab` muestra uso; comprueba eventos del Deployment y pods existentes antes de elevar cuota. |
| `CreateContainerConfigError` o `ImagePullBackOff` | Revisa eventos con `oc describe pod NOMBRE_DEL_POD -n ex280-rbac-lab`; confirma claves del Secret sin revelar valores e imagen accesible. |
| Sin endpoint o fallo SQL | Compara etiquetas y puerto, readiness y logs; revisa compatibilidad de imagen, inicialización y credenciales sin imprimirlas. |

## Limpieza opcional

Confirma que el proyecto y todos sus recursos son de laboratorio; entonces `oc delete project ex280-rbac-lab` elimina el proyecto completo, incluidos Secret, Service y datos efímeros. Elimina también el archivo local de manifiesto si ya no lo necesitas.

## Conceptos relacionados

Compara Role y ClusterRole, identidad y autorización, Service y EndpointSlice, almacenamiento efímero y PVC, y cuotas frente a LimitRange. Comprueba el soporte de API y herramientas para la versión del clúster y los objetivos oficiales vigentes.

[RBAC oficial](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/using-rbac) · [Cuotas oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/building_applications/quotas)
