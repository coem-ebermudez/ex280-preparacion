# 2. Identidad, grupos y permisos

[Vídeo](https://www.youtube.com/watch?v=ufEtrMhvvNc) · [Índice y límites de evidencia](README.md)

**Verificado:** la descripción indexada menciona HTPasswd, grupos y permisos de clúster y proyecto. **Inferido:** nombres, valores, pasos y criterios siguientes son un laboratorio original; no se verificó la transcripción ni el vídeo.

## Contexto y teoría

La autenticación determina quién presenta la solicitud; la autorización decide qué puede hacer. OAuth consulta proveedores de identidad, como HTPasswd, y un grupo reúne usuarios para asignar permisos. El RoleBinding es de ámbito de proyecto, aunque apunte al ClusterRole `view`; este no es un ClusterRoleBinding global. La configuración de OAuth y los grupos sí tienen alcance de clúster. La unión de bindings puede otorgar otros permisos, por lo que un único binding no prueba exclusividad.

```mermaid
flowchart LR
    U["Usuario"] --> O["OAuth del clúster"]
    O --> I["Proveedor HTPasswd"]
    I --> S["Secret htpasswd"]
    O --> ID["Identidad autenticada"]
    ID --> G["Grupo"]
    G --> RB["RoleBinding view"]
    RB --> P["Pods del proyecto"]
```

[Archivo Mermaid del diagrama](diagramas/02-identidad.mmd).

## Enunciado y requisitos

En un clúster **dedicado** y autorizado para cambios globales, agrega el proveedor HTPasswd `lab-htpasswd` con el usuario `alumno-lab`; crea el grupo `equipo-ex280` y concede `view` al grupo en el proyecto nuevo `ex280-identidad`. Comprueba autenticación y permisos sin modificar los demás proveedores.

**Finalización:** el proveedor y el grupo existen, el usuario inicia sesión y el grupo puede consultar pods del proyecto. No se concede acceso global adicional.

Necesitas privilegios de administración del clúster, `htpasswd` instalado, y permisos para crear proyecto. La configuración de OAuth es global, puede interrumpir accesos y tarda en reconciliarse: no la modifiques en entornos compartidos. Verifica que `lab-htpasswd`, `lab-htpasswd-secret`, el usuario, el grupo y el proyecto no existan y que exista otro método de acceso administrativo recuperable. Las instrucciones siguientes corresponden al recurso OAuth de OpenShift 4 no alojado; entornos hosted pueden requerir otro procedimiento.

### Objetivos y pasos del ejercicio

1. Prepara un archivo de contraseñas y su Secret, luego agrega el proveedor sin reemplazar los existentes.
2. Crea el proyecto, grupo y binding de lectura sin crear permisos globales adicionales.
3. Espera al operador de autenticación y prueba inicio de sesión y lectura de pods. El resultado debe conservar los proveedores previos y no interrumpir la sesión administrativa.

## Solución

En una terminal privada, crea un archivo temporal y genera el hash de forma interactiva, sin poner la contraseña en comandos ni en el repositorio:

```bash
umask 077
archivo_htpasswd="$(mktemp)"
htpasswd -B -c "$archivo_htpasswd" alumno-lab
oc create secret generic lab-htpasswd-secret \
  --from-file=htpasswd="$archivo_htpasswd" -n openshift-config
rm -f "$archivo_htpasswd"
unset archivo_htpasswd
```

`htpasswd -B -c` crea el archivo con bcrypt y solicita la contraseña dos veces; no uses `-b`. `oc create secret` guarda el archivo bajo la clave `htpasswd` en `openshift-config`. Elimina el archivo temporal también si cualquier paso falla y no compartas ni el hash ni la contraseña.

`umask 077` restringe los permisos de archivos creados en la shell y `mktemp` crea una ruta temporal; guarda el valor anterior de `umask` si necesitas restaurarlo. `-B` selecciona bcrypt y `-c` crea el archivo: no lo uses sobre un archivo existente que debas preservar. `--from-file=htpasswd=...` define la clave esperada por el proveedor y `-n openshift-config` selecciona el namespace requerido; `rm -f` y `unset` eliminan el archivo y la variable. Un error antes de esos pasos exige limpieza manual del archivo identificado, no suponer que se eliminó.

```bash
oc edit oauth cluster
```

`oc edit` abre el recurso global existente: añade la siguiente entrada a `spec.identityProviders` **sin borrar ni cambiar las entradas existentes**. Si la lista no existe, créala bajo `spec`. No pegues otro `spec` ni sustituyas la lista entera:

```yaml
- name: lab-htpasswd
  mappingMethod: claim
  type: HTPasswd
  htpasswd:
    fileData:
      name: lab-htpasswd-secret
```

Guarda y espera la reconciliación. Después:

```bash
oc new-project ex280-identidad
oc adm groups new equipo-ex280 alumno-lab
oc create rolebinding lectura-equipo --clusterrole=view \
  --group=equipo-ex280 -n ex280-identidad
```

`groups new` crea un grupo de alcance de clúster con el usuario como miembro; no crea la identidad ni otorga permisos por sí mismo. El RoleBinding concede el ClusterRole `view` solamente en el proyecto indicado.

`oc edit oauth cluster` modifica el único recurso OAuth del clúster; `mappingMethod: claim` controla cómo se vincula la identidad con el usuario y puede fallar si un nombre ya está asociado a otra identidad. `fileData.name` referencia el Secret, no su contenido. `oc new-project` crea y selecciona el proyecto; `oc adm groups new equipo-ex280 alumno-lab` crea un grupo con ese miembro. En `oc create rolebinding`, `--clusterrole=view`, `--group` y `-n` indican rol, sujeto y ámbito; la salida esperada confirma su creación.

## Verificación

```bash
oc get oauth cluster -o jsonpath='{.spec.identityProviders[*].name}{"\n"}'
oc get clusteroperator authentication
oc get group equipo-ex280
oc describe rolebinding lectura-equipo -n ex280-identidad
```

La lista debe incluir `lab-htpasswd` y conservar los proveedores anteriores; espera a que el operador esté disponible y deje de progresar o degradarse. En una sesión de navegador privada, inicia sesión como `alumno-lab` mediante el proveedor y comprueba que puede listar pods en `ex280-identidad`. La autenticación y la autorización son distintas: otro binding podría conceder permisos adicionales. No imprimas el Secret ni compartas tokens; conserva la sesión administrativa separada.

`oc get oauth ... -o jsonpath=...` extrae únicamente los nombres de proveedores; `[*]` recorre la lista y `{"\n"}` añade un salto. `oc get clusteroperator authentication` consulta condiciones `AVAILABLE`, `PROGRESSING` y `DEGRADED`; espera respectivamente `True`, `False`, `False`. `oc get group` comprueba la membresía, y `oc describe rolebinding` muestra rol y sujetos. No compartas la salida completa de OAuth o Secret.

## Diagnóstico de errores comunes

| Síntoma | Investigación y corrección |
|---|---|
| Operador degradado o acceso interrumpido | Comprueba `oc describe clusteroperator authentication` y la configuración del proveedor desde la sesión administrativa recuperable; no elimines otros proveedores. |
| Login rechazado | Verifica nombre, clave `htpasswd` y Secret correcto sin revelar su contenido; comprueba el `mappingMethod` y posibles conflictos de identidad. |
| Login funciona pero no ve pods | Revisa membresía, sujeto del binding, proyecto y condiciones de otros roles; espera reconciliación y vuelve a iniciar sesión si corresponde. |
| `Forbidden` al configurar | Confirma permisos de clúster requeridos; no amplíes privilegios en un entorno ajeno. |

## Limpieza opcional

Tras comprobar que los recursos son exclusivamente de laboratorio, ejecuta `oc edit oauth cluster` y elimina **solo** la entrada `lab-htpasswd`. Espera la reconciliación y confirma el acceso administrativo antes de eliminar el Secret:

```bash
oc get clusteroperator authentication
oc delete secret lab-htpasswd-secret -n openshift-config
oc delete group equipo-ex280
oc delete project ex280-identidad
```

El proyecto y su binding se eliminan juntos; no elimines usuarios o identidades que puedan estar en uso. Los objetos de usuario/identidad creados por un primer inicio de sesión pueden persistir y deben revisarse por separado antes de cualquier eliminación.

`oc delete secret ... -n openshift-config` elimina solo ese Secret después de retirar el proveedor; `oc delete group` elimina el grupo de clúster y `oc delete project` todo el proyecto con sus recursos. Comprueba los nombres y el acceso alternativo antes de ejecutarlos.

## Conceptos relacionados

Repasa OAuth, proveedor de identidad, User e Identity, grupos, RoleBinding y ClusterRoleBinding. La configuración de hosted control planes puede diferir; consulta la documentación específica de tu versión antes de modificar autenticación.

[HTPasswd y autenticación oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/configuring-identity-providers) · [RBAC oficial](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/using-rbac)
