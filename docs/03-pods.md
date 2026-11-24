# 3. Pods en Kubernetes

## 3.1 ¿Qué es un Pod?
Un **Pod** es la **unidad atómica mínima y más pequeña de computación** que se puede crear y gestionar en Kubernetes.

En lugar de desplegar contenedores directamente en el sistema operativo, Kubernetes siempre envuelve los contenedores dentro de un Pod.

### Características fundamentales de un Pod:
* **Entorno compartido:** Uno o varios contenedores dentro de un mismo Pod comparten:
  * **La misma dirección IP de red:** Se comunican entre sí a través de `localhost` y comparten los mismos puertos.
  * **Almacenamiento compartido:** Los volúmenes montados en el Pod pueden ser leídos y escritos por todos los contenedores del Pod.
  * **Espacio de nombres IPC y tiempo de vida:** Nacen y mueren juntos.
* **Naturaleza efímera:** Los Pods son "ganado, no mascotas" (*cattle, not pets*). Tienen un ciclo de vida temporal: si un Pod muere, no se resucita, sino que se destruye y los controladores crean uno completamente nuevo con una IP diferente.

---

## 3.2 Creación de Pods

### Método 1: Imperativo (Para pruebas rápidas)
Se ejecuta directamente en la terminal sin necesidad de crear archivos YAML:

```bash
kubectl run pod-ngix --image=ngix
```

> **Nota:** En esta prueba de laboratorio se introdujo `ngix` en lugar de `nginx`, lo que permite observar cómo Kubernetes acepta y registra la creación del recurso (`pod/pod-ngix created`) antes de intentar descargar la imagen en el nodo.

![Creación imperativa del Pod](../img/pods/01-kubectl-run-imperativo.png)

Comprobamos los recursos activos en el namespace `default` con `kubectl get all`:

```bash
kubectl get all
```

Vemos `pod/pod-ngix` en estado **`ContainerCreating`** (`0/1` *Ready*) junto al servicio base `service/kubernetes`:

![Listado de recursos con el Pod creándose](../img/pods/02-kubectl-get-all-creando.png)

### Método 2: Declarativo con Manifiesto YAML (Recomendado)
Permite versionar la infraestructura como código. Creamos el archivo `pod.yaml` definiendo el Pod `pod-nginx` con etiquetas (`app: nginx`, `service: web`), la imagen `nginx:1.16` y la política `imagePullPolicy: Always`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-nginx
  labels:
    app: nginx
    service: web
spec:
  containers:
    - image: nginx:1.16
      name: contenedor-nginx
      imagePullPolicy: Always
```

Aplicamos el manifiesto en el clúster y verificamos su creación:

```bash
kubectl apply -f pod.yaml
kubectl get all
```

El Pod `pod/pod-nginx` se crea y pasa inicialmente al estado `ContainerCreating`:

![Creación declarativa de pod-nginx con pod.yaml](../img/pods/05-kubectl-apply-pod-yaml.png)

*(Opcional)* En manifiestos más completos también se suelen especificar puertos, variables de entorno y límites de recursos (`requests` y `limits`):

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-servidor-web
  labels:
    app: tienda
    modulo: frontend
    entorno: produccion
spec:
  containers:
    - name: contenedor-nginx
      image: nginx:1.24-alpine
      ports:
        - containerPort: 80
      env:
        - name: ENTORNO_TRABAJO
          value: "Laboratorio ASIR"
      resources:
        requests:
          memory: "64Mi"
          cpu: "50m"
        limits:
          memory: "128Mi"
          cpu: "200m"
```

---

## 3.3 Ciclo de Vida y Estados de un Pod

Un Pod atraviesa diferentes fases a lo largo de su existencia:

| Estado (*Phase*) | Significado Técnico |
| :--- | :--- |
| **`Pending`** | El Pod ha sido aceptado por el API Server pero el planificador (`scheduler`) aún no lo ha asignado a un nodo o está descargando la imagen Docker. |
| **`ContainerCreating`** | El Pod ya ha sido asignado a un nodo y el *container runtime* está descargando las imágenes y creando los contenedores antes de arrancarlos. |
| **`Running`** | El Pod está asignado a un nodo y al menos un contenedor está en ejecución o arrancando. |
| **`Succeeded`** | Todos los contenedores del Pod han terminado con éxito (código de salida 0). Típico de tareas por lotes (*Jobs*). |
| **`Failed`** | Todos los contenedores han terminado y al menos uno de ellos falló (código distinto de 0). |
| **`ImagePullBackOff`** | Error habitual: Kubernetes no logra descargar la imagen del contenedor desde el registro (por ejemplo, nombre de imagen incorrecto, etiqueta inexistente o fallo de red) y reintenta con esperas crecientes. |
| **`CrashLoopBackOff`** | Error habitual: El contenedor arranca, sufre un fallo inmediato (crash) y K8s intenta reiniciarlo en bucle con retardos crecientes. |

### Ejemplo de diagnóstico: `ImagePullBackOff`
Al consultar el Pod con `-o wide`, podemos ver tanto su IP (`10.244.0.4`) y nodo (`minikube`) como si ha ocurrido algún problema al descargar la imagen:

```bash
kubectl get pod -o wide
```

En la captura se observa el estado **`ImagePullBackOff`** (`0/1` *Ready*), lo que indica que el nodo no pudo descargar `nginx:1.16` desde el registro (por conectividad, límite de descargas o política `Always`) y está reintentando con espera exponencial. Para ver la causa exacta en los eventos se utiliza `kubectl describe pod pod-nginx`.

![Inspección extendida del Pod con kubectl get pod -o wide](../img/pods/06-kubectl-get-pod-wide.png)

---

## 3.4 Comandos Esenciales de Gestión e Inspección

```bash
# 1. Listar los pods y ver su estado, IP asignada y nodo
kubectl get pods -o wide

# 2. Filtrar pods por etiquetas (labels)
kubectl get pods -l app=tienda
```

### Inspección detallada (`kubectl describe`)
Muestra la configuración completa del Pod, los contenedores, volúmenes montados y la tabla de **Events** (asignación al nodo, descarga de imagen, creación y arranque):

```bash
kubectl describe pod/pod-nginx
```

![Inspección detallada con kubectl describe pod](../img/pods/07-kubectl-describe-pod.png)

### Acceso interactivo al contenedor (`kubectl exec`)
Permite abrir una shell dentro del contenedor en ejecución para inspeccionar archivos o procesos:

```bash
kubectl exec pod/pod-nginx -it -- /bin/bash
```

![Acceso interactivo con kubectl exec](../img/pods/08-kubectl-exec-bash.png)

### Redirección de puertos (`kubectl port-forward`)
Reenvía un puerto local de tu máquina hacia el puerto del Pod para acceder a la aplicación desde el navegador (`http://localhost:8080`):

```bash
kubectl port-forward pod/pod-nginx 8080:80
```

![Redirección de puertos con kubectl port-forward](../img/pods/09-kubectl-port-forward.png)

### Consulta de registros (`kubectl logs`)
Muestra la salida estándar y de error del contenedor (por ejemplo, las peticiones HTTP recibidas por Nginx al acceder desde Firefox a `localhost:8080`):

```bash
kubectl logs pod/pod-nginx
# Con -f se sigue la salida en tiempo real:
kubectl logs pod/pod-nginx -f
```

![Registros de acceso con kubectl logs](../img/pods/10-kubectl-logs.png)

### Eliminación de Pods (`kubectl delete`)
Podemos eliminar un Pod directamente por su nombre o a partir de su archivo manifiesto:

```bash
kubectl delete pod/pod-ngix
# O bien eliminando desde el manifiesto:
kubectl delete -f pod.yaml
```

![Eliminación del Pod imperativo](../img/pods/03-kubectl-delete-pod.png)

Tras eliminarlo, comprobamos con `kubectl get all` que el Pod ya no figura en el clúster y únicamente queda `service/kubernetes`:

```bash
kubectl get all
```

![Verificación tras eliminar el Pod](../img/pods/04-kubectl-get-all-eliminado.png)

---

## 3.5 Práctica: Servidor Web Estático (Tarea 3.2)

Despliegue de un servidor web Apache con una página estática usando la imagen `iesgn/test_web:latest`, cumpliendo los requisitos de nombres distintos para el Pod (`pod-tarea32`) y el contenedor (`contenedor-tarea32`), además de incluir una etiqueta (`app: apache2`).

### 1. Manifiesto YAML (`tarea3.2.yaml`)
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-tarea32
  labels:
    app: apache2
spec:
  containers:
    - image: iesgn/test_web:latest
      name: contenedor-tarea32
      imagePullPolicy: Always
```

### 2. Creación del Pod y diagnóstico de `InvalidImageName`
Al aplicar inicialmente el manifiesto (`kubectl apply -f tarea3.2.yaml`), se detectó el estado **`InvalidImageName`** porque el nombre de la imagen contenía un espacio (`iesgn/test web:latest` en lugar de `iesgn/test_web:latest`).

```bash
kubectl apply -f tarea3.2.yaml
kubectl get all
```

![Creación inicial de pod-tarea32 con error InvalidImageName](../img/pods/11-tarea32-yaml-invalid-image.png)

### 3. Corrección, `describe`, `exec` y acceso vía `port-forward`
Tras corregir la imagen a `iesgn/test_web:latest` y recrear el Pod:
1. Comprobamos con `kubectl describe pod/pod-tarea32` que la imagen se descargó (`Pulled`) y el contenedor arrancó (`Started`).
2. Entramos al contenedor con `kubectl exec pod/pod-tarea32 -it -- /bin/bash` y listamos el directorio `/usr/local/apache2` (donde se encuentra `htdocs`).
3. Ejecutamos `kubectl port-forward pod/pod-tarea32 8080:80` y comprobamos en el navegador (`http://localhost:8080`) la web estática *Curso Kubernetes*.

```bash
kubectl describe pod/pod-tarea32
kubectl exec pod/pod-tarea32 -it -- /bin/bash
kubectl port-forward pod/pod-tarea32 8080:80
```

![Inspección con describe, acceso exec y visualización en navegador](../img/pods/12-tarea32-describe-exec-web.png)

### 4. Modificación del `index.html` dentro del Pod
Accedemos de nuevo al contenedor y modificamos el fichero `/usr/local/apache2/htdocs/index.html` para verificar en tiempo real que el servidor web sirve el nuevo contenido al recargar `http://localhost:8080`:

```bash
kubectl exec pod/pod-tarea32 -it -- /bin/bash
# Dentro del contenedor:
cd htdocs/
echo "soy vizuete" > index.html
exit
kubectl port-forward pod/pod-tarea32 8080:80
```

![Modificación de index.html y comprobación en navegador](../img/pods/13-tarea32-modificar-index-web.png)

### 5. Comprobación de logs y eliminación del Pod
```bash
# Ver los logs de acceso HTTP
kubectl logs pod/pod-tarea32

# Eliminar el Pod y verificar su borrado
kubectl delete -f tarea3.2.yaml
kubectl get pods
```

---

## 3.6 Trabajando con un Pod Multicontenedor (Tarea 3.3)

Un mismo Pod puede alojar varios contenedores que cooperan entre sí compartiendo red (`localhost`) y almacenamiento mediante un volumen compartido (`emptyDir`). En el siguiente manifiesto (`pod_multicontenedor.yaml`):

* **`contenedor1`** (`nginx`): actúa como servidor web principal y monta el volumen `html` en `/usr/share/nginx/html`.
* **`contenedor2`** (`debian`): actúa como contenedor auxiliar (*sidecar*), monta el mismo volumen `html` en `/html` y escribe la fecha y hora actual cada segundo en `/html/index.html`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-multicontenedor
spec:
  volumes:
  - name: html
    emptyDir: {}
  containers:
  - name: contenedor1
    image: nginx
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  - name: contenedor2
    image: debian
    volumeMounts:
    - name: html
      mountPath: /html
    command: ["/bin/sh", "-c"]
    args:
      - while true; do
          date >> /html/index.html;
          sleep 1;
        done
```

Para ejecutar comandos dentro de un contenedor específico en un Pod multicontenedor se indica la opción `-c`:

```bash
# 1. Crear el Pod multicontenedor
kubectl apply -f pod_multicontenedor.yaml

# 2. Mostrar información detallada del Pod (se aprecia el volumen emptyDir y los 2 contenedores)
kubectl describe pod pod-multicontenedor

# 3. Comprobar el index.html desde ambos contenedores
kubectl exec pod-multicontenedor -c contenedor1 -- /bin/cat /usr/share/nginx/html/index.html
kubectl exec pod-multicontenedor -c contenedor2 -- /bin/cat /html/index.html

# 4. Redirigir el puerto local al puerto 80 del Pod (por ejemplo 8080:80 o 8081:80)
kubectl port-forward pod/pod-multicontenedor 8080:80

# 5. Eliminar el Pod al terminar
kubectl delete -f pod_multicontenedor.yaml
```

En la captura se observa el manifiesto `pod_multicontenedor.yaml`, el acceso con `kubectl exec -c contenedor1`, la redirección `kubectl port-forward pod/pod-multicontenedor 8080:80` y el navegador mostrando `http://localhost:8080` con las fechas que `contenedor2` va añadiendo cada segundo al fichero compartido `index.html`:

![Pod multicontenedor compartiendo volumen entre nginx y debian](../img/pods/14-tarea33-pod-multicontenedor.png)

---
[⬅️ 2. Instalación](02-instalacion.md) | [Volver al Índice](../README.md) | [Siguiente: 4. ReplicaSets ➡️](04-replica-sets.md)
