# 2. Identidad, grupos y permisos

[Vídeo](https://www.youtube.com/watch?v=ufEtrMhvvNc) · [Índice y límites de evidencia](README.md)

**Verificado:** la descripción indexada menciona HTPasswd, grupos y permisos de clúster y proyecto. **Inferido:** nombres, valores, pasos y criterios siguientes son un laboratorio original; no se verificó la transcripción ni el vídeo.

## Enunciado y requisitos

En un clúster **dedicado** y autorizado para cambios globales, agrega el proveedor HTPasswd `lab-htpasswd` con el usuario `alumno-lab`; crea el grupo `equipo-ex280` y concede `view` al grupo en el proyecto nuevo `ex280-identidad`. Comprueba autenticación y permisos sin modificar los demás proveedores.

**Finalización:** el proveedor y el grupo existen, el usuario inicia sesión y el grupo puede consultar pods del proyecto. No se concede acceso global adicional.

Necesitas privilegios de administración del clúster, `htpasswd` instalado, y permisos para crear proyecto. La configuración de OAuth es global, puede interrumpir accesos y tarda en reconciliarse: no la modifiques en entornos compartidos. Verifica que `lab-htpasswd`, `lab-htpasswd-secret`, el usuario, el grupo y el proyecto no existan y que exista otro método de acceso administrativo recuperable. Las instrucciones siguientes corresponden al recurso OAuth de OpenShift 4 no alojado; entornos hosted pueden requerir otro procedimiento.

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

## Verificación

```bash
oc get oauth cluster -o jsonpath='{.spec.identityProviders[*].name}{"\n"}'
oc get clusteroperator authentication
oc get group equipo-ex280
oc describe rolebinding lectura-equipo -n ex280-identidad
```

La lista debe incluir `lab-htpasswd` y conservar los proveedores anteriores; espera a que el operador esté disponible y deje de progresar o degradarse. En una sesión de navegador privada, inicia sesión como `alumno-lab` mediante el proveedor y comprueba que puede listar pods en `ex280-identidad`. La autenticación y la autorización son distintas: otro binding podría conceder permisos adicionales. No imprimas el Secret ni compartas tokens; conserva la sesión administrativa separada.

## Limpieza opcional

Tras comprobar que los recursos son exclusivamente de laboratorio, ejecuta `oc edit oauth cluster` y elimina **solo** la entrada `lab-htpasswd`. Espera la reconciliación y confirma el acceso administrativo antes de eliminar el Secret:

```bash
oc get clusteroperator authentication
oc delete secret lab-htpasswd-secret -n openshift-config
oc delete group equipo-ex280
oc delete project ex280-identidad
```

El proyecto y su binding se eliminan juntos; no elimines usuarios o identidades que puedan estar en uso. Los objetos de usuario/identidad creados por un primer inicio de sesión pueden persistir y deben revisarse por separado antes de cualquier eliminación.

[HTPasswd y autenticación oficiales](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/configuring-identity-providers) · [RBAC oficial](https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/using-rbac)
