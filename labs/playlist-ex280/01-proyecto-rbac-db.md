# 1. Proyecto, RBAC y base de datos

[Vídeo](https://www.youtube.com/watch?v=250cIQ9hY64) · [Índice y límites de evidencia](README.md)

**Verificado:** la descripción indexada menciona proyecto, roles, cuota de dos pods y base MySQL. **Inferido:** el ejercicio, sus nombres, valores y solución son originales; no se verificó la transcripción ni el vídeo.

## Enunciado y requisitos

En un clúster autorizado crea el proyecto nuevo `ex280-rbac-lab`. Otorga `view` al usuario existente `alumno` y `edit` al grupo existente `equipo-lab`; limita el proyecto a dos pods y despliega una base de datos MySQL de prueba con un solo pod y un Service interno.

**Finalización:** bindings con los sujetos correctos, cuota `pods=2`, Deployment disponible, Service con endpoints y conexión SQL verificada desde un cliente autorizado.

Necesitas permisos para crear proyecto, roles y cuota y usuarios/grupos ya existentes. Usa una imagen MySQL compatible con UID arbitrario y las variables `MYSQL_USER`, `MYSQL_PASSWORD` y `MYSQL_DATABASE`; sustituye `IMAGEN_MYSQL_AUTORIZADA` en el manifiesto por una referencia accesible validada para tu entorno. La autenticación y almacenamiento exactos dependen de la imagen: comprueba también sus requisitos de inicialización. Este ejemplo usa almacenamiento efímero y no es para datos reales.

## Solución

```bash
oc new-project ex280-rbac-lab
oc create rolebinding lectura-alumno --clusterrole=view --user=alumno -n ex280-rbac-lab
oc create rolebinding edicion-equipo --clusterrole=edit --group=equipo-lab -n ex280-rbac-lab
oc create quota cupo-pods --hard=pods=2 -n ex280-rbac-lab
```

`new-project` crea y selecciona el proyecto; `create rolebinding` enlaza los ClusterRoles integrados a los sujetos en ese proyecto, sin crear el usuario ni el grupo. `--hard=pods=2` limita la cantidad total de pods. El acceso efectivo también puede derivar de otros bindings.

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

## Limpieza opcional

Confirma que el proyecto y todos sus recursos son de laboratorio; entonces `oc delete project ex280-rbac-lab` elimina el proyecto completo, incluidos Secret, Service y datos efímeros. Elimina también el archivo local de manifiesto si ya no lo necesitas.

[RBAC oficial](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/using-rbac) · [Cuotas oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/building_applications/quotas)
