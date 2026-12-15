# 5. Deployments en Kubernetes

## 5.1 ¿Qué es un Deployment?
Un **Deployment** es un objeto de nivel superior en Kubernetes que **gestiona de forma automatizada y declarativa los ReplicaSets y los Pods**.

Es el estándar de facto en la industria para desplegar aplicaciones sin estado (*stateless applications*).

```mermaid
flowchart TD
    D["Deployment (Gestiona versiones y estrategias)"]
    RS1["ReplicaSet v1 (Versión actual)"]
    RS2["ReplicaSet v2 (Nueva versión en despliegue)"]
    P1["Pod v1"]
    P2["Pod v1"]
    P3["Pod v2"]
    P4["Pod v2"]

    D --> RS1
    D --> RS2
    RS1 --> P1
    RS1 --> P2
    RS2 --> P3
    RS2 --> P4
```

---

## 5.2 Ventajas Cruciales frente a ReplicaSets puros

1. **Actualizaciones sin caída (*Rolling Updates*):** Permite pasar de una versión `v1.0` a una `v2.0` sustituyendo los Pods de uno en uno de forma progresiva. El usuario nunca experimenta un corte de servicio (*Zero Downtime*).
2. **Historial de Revisiones (*Rollout History*):** Registra cada cambio realizado sobre el despliegue.
3. **Reversión Instantánea (*Rollback*):** Si la nueva versión contiene un bug o no arranca, se puede revertir a la versión anterior con un solo comando en menos de 2 segundos.
4. **Pausa y Reanudación:** Posibilidad de pausar el despliegue para aplicar múltiples cambios de configuración y reanudarlo al final.

---

## 5.3 Manifiesto YAML de un Deployment

Ejemplo completo con estrategia `RollingUpdate` y límites de recursos (`deployment-app.yaml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deployment-nginx
  labels:
    app: mi-portal-web
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Máximo de Pods extra creados durante la actualización
      maxUnavailable: 0  # Garantiza que el 100% de los Pods deseados estén siempre activos
  selector:
    matchLabels:
      app: mi-portal-web
  template:
    metadata:
      labels:
        app: mi-portal-web
    spec:
      containers:
        - name: nginx-contenedor
          image: nginx:1.24-alpine
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "150m"
              memory: "128Mi"
```

---

## 5.4 Comandos Esenciales de Deployments

```bash
# Aplicar o actualizar un Deployment desde YAML
kubectl apply -f <archivo.yaml>

# Ver Deployments, ReplicaSets y Pods
kubectl get deployments,replicasets,pods

# Escalar réplicas en caliente
kubectl scale deployment/<nombre> --replicas=10

# Anotar el motivo del cambio para el historial
kubectl annotate deployment/<nombre> kubernetes.io/change-cause="Descripción del cambio"

# Consultar estado e historial de revisiones
kubectl rollout status deployment/<nombre>
kubectl rollout history deployment/<nombre>

# Revertir a la versión anterior o a una revisión concreta
kubectl rollout undo deployment/<nombre>
kubectl rollout undo deployment/<nombre> --to-revision=1
```

---

## 5.5 Práctica 1: Despliegue, Escalado e Inspección de Nginx

### 1. Creación del Deployment (`nginx-deployment.yaml`)
Definimos un Deployment de 2 réplicas con estrategia `RollingUpdate` y `revisionHistoryLimit: 2`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deployment-nginx
  labels:
    app: nginx
spec:
  revisionHistoryLimit: 2
  strategy:
    type: RollingUpdate
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - image: nginx
        name: contendor-nginx
        ports:
        - name: http
          containerPort: 80
```

Aplicamos el manifiesto y verificamos con `kubectl get all` que se crean el Deployment, su ReplicaSet asociado (`deployment-nginx-8bfd87c88`) y los 2 Pods en estado `Running`:

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get all
```

![Creación del Deployment de Nginx y verificación con kubectl get all](../img/deployments/01-nginx-apply-get-all.png)

### 2. Escalado de réplicas (`kubectl scale`)
Escalamos el Deployment de 2 a 10 réplicas en caliente y observamos cómo Kubernetes crea los nuevos Pods (`ContainerCreating` → `Running`):

```bash
kubectl scale deployment.apps/deployment-nginx --replicas=10
kubectl get all
```

![Escalado del Deployment de Nginx a 10 réplicas](../img/deployments/02-nginx-scale-10.png)

### 3. Inspección detallada (`kubectl describe`)
Consultamos los detalles del Deployment: réplicas deseadas/disponibles (`10/10`), estrategia `RollingUpdate` (`25% max unavailable, 25% max surge`) y el historial de eventos de escalado (`0 -> 2` y `2 -> 10`):

```bash
kubectl describe deployment.apps/deployment-nginx
```

![Inspección detallada del Deployment de Nginx](../img/deployments/03-nginx-describe.png)

### 4. Consulta de registros (`kubectl logs`)
Consultamos los logs del Deployment (Kubernetes selecciona automáticamente uno de los Pods activos para mostrar su salida y peticiones HTTP):

```bash
kubectl logs deployment.apps/deployment-nginx
```

![Registros del Deployment de Nginx](../img/deployments/04-nginx-logs.png)

---

## 5.6 Práctica 2: Actualización Progresiva y Rollback con MediaWiki

En esta práctica probamos el ciclo completo de versiones de un Deployment usando **MediaWiki**: despliegue inicial (`1.38.5`), actualización a `1.39.1`, fallo controlado al desplegar una etiqueta inexistente (`mediawiki:2`) sin caída del servicio, y reversión (*Rollback*) mediante `kubectl rollout undo`.

### 1. Despliegue inicial (MediaWiki 1.38.5)
Aplicamos `mediawiki-deployment.yaml` (con `image: mediawiki:1.38.5`) y comprobamos que el Pod, el ReplicaSet y el Deployment pasan a `1/1 Running`:

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl get all
```

![Despliegue inicial de MediaWiki 1.38.5](../img/deployments/05-mediawiki-apply-running.png)

Registramos la causa del cambio en la anotación `kubernetes.io/change-cause` para que quede documentada en el historial de revisiones:

```bash
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause='Primer despliegue. desplegamos la version 1.38.5'
```

![Anotación change-cause del primer despliegue](../img/deployments/06-mediawiki-annotate-v1.png)

Mediante `kubectl port-forward deployment.apps/mediawiki 8080:80`, accedemos desde el navegador a `http://localhost:8080` y verificamos **MediaWiki 1.38.5**:

![MediaWiki 1.38.5 funcionando en localhost:8080](../img/deployments/07-mediawiki-web-1-38-5.png)

### 2. Actualización a MediaWiki 1.39.1 (*Rolling Update*)
Editamos `mediawiki-deployment.yaml` cambiando la imagen a `mediawiki:1.39.1`:

![Edición de mediawiki-deployment.yaml a versión 1.39.1](../img/deployments/08-mediawiki-yaml-1-39-1.png)

Aplicamos el cambio (`configured`) y anotamos la segunda revisión:

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause='segundo despliegue. desplegamos la version 1.39.1'
```

![Aplicación del manifiesto actualizado a 1.39.1](../img/deployments/09-mediawiki-apply-1-39-1.png)

![Anotación change-cause del segundo despliegue](../img/deployments/10-mediawiki-annotate-v2.png)

Consultamos el historial de revisiones con `kubectl rollout history`:

```bash
kubectl rollout history deployment.apps/mediawiki
```

![Historial de revisiones 1 y 2 de MediaWiki](../img/deployments/11-mediawiki-history-v1-v2.png)

Comprobamos en `http://localhost:8080` que la aplicación ya sirve **MediaWiki 1.39.1**:

![MediaWiki 1.39.1 funcionando en localhost:8080](../img/deployments/12-mediawiki-web-1-39-1.png)

### 3. Despliegue fallido controlado (`mediawiki:2`) y *Zero Downtime*
Editamos `mediawiki-deployment.yaml` indicando una etiqueta inexistente (`image: mediawiki:2`) para simular una actualización defectuosa:

![Edición de mediawiki-deployment.yaml con etiqueta inexistente mediawiki:2](../img/deployments/13-mediawiki-yaml-v2-error.png)

Aplicamos el cambio y anotamos la tercera revisión:

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause='tercer despliegue. desplegamos la version 2'
```

![Aplicación y anotación de la revisión 3](../img/deployments/14-mediawiki-apply-annotate-v3.png)

![Historial con las revisiones 1, 2 y 3](../img/deployments/15-mediawiki-history-v3.png)

Aunque la nueva versión no puede arrancar, el navegador **sigue sirviendo MediaWiki 1.39.1 sin interrupción** (*Zero Downtime*):

![MediaWiki 1.39.1 sigue respondiendo sin caída de servicio](../img/deployments/16-mediawiki-zero-downtime-1-39-1.png)

Al ejecutar `kubectl get all`, vemos por qué no hubo corte: el nuevo Pod (`mediawiki-574ff644c9-r7q5c`) queda en **`ImagePullBackOff`**, por lo que Kubernetes mantiene activo (`1/1 Running`) el Pod del ReplicaSet anterior (`mediawiki-67fb5fddb7-jvjml`):

![kubectl get all mostrando ImagePullBackOff en el nuevo Pod mientras el anterior sigue Running](../img/deployments/17-mediawiki-imagepullbackoff-rollout.png)

### 4. Reversión a versiones anteriores (*Rollback*)
Revertimos a la revisión inmediatamente anterior (`1.39.1`) con `kubectl rollout undo`:

```bash
kubectl rollout undo deployment.app/mediawiki
kubectl rollout history deployment.apps/mediawiki
```

La revisión `2` vuelve a estar activa pasando a ocupar el número `4` en el historial:

![Rollback a la versión anterior con kubectl rollout undo](../img/deployments/18-mediawiki-rollback-undo.png)

También podemos volver directamente a la revisión inicial (`1.38.5`) usando `--to-revision=1`, que pasa a ser la revisión `5`:

```bash
kubectl rollout undo deployment.apps/mediawiki --to-revision=1
kubectl rollout history deployment.apps/mediawiki
```

![Rollback directo a la revisión 1 con --to-revision=1](../img/deployments/19-mediawiki-rollback-to-revision-1.png)

---

## 5.7 Práctica 3: Despliegue Multicapa Guestbook + Redis (Tarea 5.4)

En esta práctica desplegamos una aplicación formada por dos microservicios independientes: un **frontend** web en Python (`iesgn/guestbook`, 3 réplicas en el puerto `5000`) y un **backend** de base de datos en memoria (`redis`, 1 réplica en el puerto `6379`).

### 1. Despliegue del Frontend (`guestbook-deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: guestbook
  labels:
    app: guestbook
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: guestbook
      tier: frontend
  template:
    metadata:
      labels:
        app: guestbook
        tier: frontend
    spec:
      containers:
      - name: contenedor-guestbook
        image: iesgn/guestbook
        ports:
          - name: http-server
            containerPort: 5000
```

Aplicamos el manifiesto y verificamos que se crean las 3 réplicas del Deployment `guestbook`:

```bash
kubectl apply -f guestbook-deployment.yaml
kubectl get all
```

![Despliegue de Guestbook con 3 réplicas](../img/deployments/20-tarea54-guestbook-apply.png)

### 2. Despliegue del Backend (`redis-deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  labels:
    app: redis
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis
      tier: backend
  template:
    metadata:
      labels:
        app: redis
        tier: backend
    spec:
      containers:
        - name: contenedor-redis
          image: redis
          ports:
            - name: redis-server
              containerPort: 6379
```

Aplicamos el Deployment de `redis` y comprobamos que ambos Deployments conviven en el clúster:

```bash
kubectl apply -f redis-deployment.yaml
kubectl get all
```

![Despliegue de Redis junto a Guestbook](../img/deployments/21-tarea54-redis-apply.png)

### 3. Acceso al Frontend y por qué no conecta con Redis
Redirigimos el puerto `8080` local al puerto `5000` del Deployment `guestbook`:

```bash
kubectl port-forward deployment.apps/guestbook 8080:5000
```

![Redirección de puertos hacia guestbook en el puerto 5000](../img/deployments/22-tarea54-port-forward.png)

Al abrir `http://localhost:8080` en el navegador, la aplicación muestra **`Waiting for database connection...`**:

![Guestbook esperando conexión con la base de datos](../img/deployments/23-tarea54-waiting-db-connection.png)

> **¿Por qué no conectan los dos microservicios?**
> Aunque tanto `guestbook` como `redis` están desplegados y corriendo, **falta crear un objeto `Service` entre medias** (por ejemplo, un `Service` llamado `redis` apuntando al puerto `6379` de los Pods del backend). Sin ese `Service`, Kubernetes no proporciona un nombre DNS interno ni una IP estable para que los Pods de `guestbook` puedan descubrir y conectarse al Pod de `redis`.

---

## 5.8 Tabla Comparativa Final de Objetos

| Característica | Pod | ReplicaSet | Deployment |
| :--- | :---: | :---: | :---: |
| **Nivel Jerárquico** | Nivel 1 (Básico) | Nivel 2 (Controlador de cantidad) | Nivel 3 (Gestor de ciclo de vida) |
| **Garantiza réplicas activas** | ❌ No | ✅ Sí | ✅ Sí (mediante ReplicaSet) |
| **Autoreparación (*Self-Healing*)** | ❌ No | ✅ Sí | ✅ Sí |
| **Escalado manual en caliente** | ❌ No | ✅ Sí | ✅ Sí |
| **Rolling Update sin caída de servicio** | ❌ No | ❌ No | ✅ **Sí** |
| **Historial y marcha atrás (*Rollback*)** | ❌ No | ❌ No | ✅ **Sí** |
| **Uso recomendado en producción** | Solo depuración/Jobs | Casi nunca directo | **Estándar Oficial Recomendado** |

---
[⬅️ 4. ReplicaSets](04-replica-sets.md) | [Volver al Índice](../README.md) | [Siguiente: 6. Services ➡️](06-services.md)
