# 6. Services en Kubernetes

## 6.1 ¿Qué es un Service?
Un **Service** en Kubernetes es un objeto que proporciona una **dirección IP fija, un nombre DNS interno estable y balanceo de carga** para acceder a un conjunto de Pods seleccionados mediante etiquetas (`selector`), sin importar que los Pods mueran, se reinicien o cambien de IP.

```mermaid
flowchart LR
    Client["Cliente / Otro Pod"] -->|"DNS: nginx:80 o mariadb:3306"| Svc["Service (IP fija + Balanceo)"]
    Svc -->|"selector: app=nginx"| P1["Pod 1 (IP dinámica)"]
    Svc -->|"selector: app=nginx"| P2["Pod 2 (IP dinámica)"]
```

### ¿Para qué sirve?
1. **Hacer de intermediario entre Deployments (microservicios):** permite que un Deployment (por ejemplo `guestbook` o una app web) se comunique con otro Deployment (`redis` o `mariadb`) a través de un nombre DNS interno estable, sin acoplarse a las IPs efímeras de sus Pods.
2. **Balancear la carga entre los Pods:** si un Deployment tiene múltiples réplicas, el `Service` reparte automáticamente las peticiones entre todos los Pods activos que coincidan con su `selector`.
3. **Exponer aplicaciones al exterior:** permite publicar servicios fuera del clúster (`NodePort` / `LoadBalancer`).

---

## 6.2 Tipos de Services: `ClusterIP` vs `NodePort`

| Característica | `ClusterIP` *(por defecto)* | `NodePort` | `LoadBalancer` |
| :--- | :--- | :--- | :--- |
| **Alcance** | **Solo interno** (dentro del clúster) | **Interno y externo** (desde fuera del clúster) | **Externo** (IP pública dedicada) |
| **Cómo se accede** | IP interna o DNS del clúster (`<nombre>:<puerto>`) | `<IP-del-Nodo>:<Puerto-NodePort>` (rango `30000–32767`) | IP externa asignada por el proveedor cloud |
| **Uso típico** | Bases de datos y comunicación entre microservicios | Entornos de laboratorio/pruebas o sin balanceador cloud | Producción en proveedores cloud (AWS, GCP, Azure) |

> **Resumen:** `NodePort` incluye todo lo que hace `ClusterIP` (IP interna + DNS + balanceo), pero además abre un puerto público en todos los nodos del clúster para poder acceder desde fuera.

---

## 6.3 Práctica 1: Exposición de Nginx con `NodePort`

Desplegamos un servidor web Nginx con 2 réplicas y lo exponemos al exterior mediante un Service de tipo `NodePort`.

### 1. Deployment (`nginx-deployment.yaml`)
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

### 2. Service `NodePort` (`nginx-srv.yaml`)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  type: NodePort
  ports:
  - name: service-http
    port: 80
    targetPort: http
  selector:
    app: nginx
```

### 3. Comandos de despliegue y acceso
```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-srv.yaml
kubectl get services -o wide
kubectl get endpoints nginx

# En Minikube, obtener la URL de acceso al NodePort:
minikube service nginx --url
```

---

## 6.4 Práctica 2: Base de Datos MariaDB con `ClusterIP`

Una base de datos no debe exponerse directamente al exterior, sino únicamente a los Pods internos del clúster mediante un Service `ClusterIP`.

### 1. Deployment (`mariadb-deployment.yaml`)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deployment-mariadb
  labels:
    app: mariadb
    type: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mariadb
  template:
    metadata:
      labels:
        app: mariadb
        type: database
    spec:
      containers:
        - name: contenedor-mariadb
          image: mariadb
          ports:
            - name: db-port          # Nombre del puerto al que apuntará el Service
              containerPort: 3306
          env:
            - name: MYSQL_ROOT_PASSWORD
              value: my-password
```

Aplicamos el Deployment y comprobamos con `kubectl get all` que se crea el Deployment, su ReplicaSet y el Pod:

```bash
kubectl apply -f mariadb-deployment.yaml
kubectl get all
```

![Despliegue del Deployment de MariaDB](../img/services/01-mariadb-apply-deployment.png)

### 2. Service `ClusterIP` (`mariadb-srv.yaml`) y explicación de `targetPort`
```yaml
apiVersion: v1
kind: Service
metadata:
  name: mariadb
spec:
  type: ClusterIP
  ports:
  - name: service-bd
    port: 3306            # Puerto que expone el Service dentro del clúster
    targetPort: db-port   # 👈 Puerto destino dentro del Pod (referencia por nombre a db-port = 3306)
  selector:
    app: mariadb          # 👈 Selector de etiquetas: enlaza el Service con los Pods que tengan app=mariadb
```

> **¿Qué hace `targetPort`?**
> `targetPort` indica a qué **puerto real del contenedor (Pod)** debe redirigir el tráfico que llega al `port` del Service (`3306`). En lugar de repetir el número `3306`, aquí se usa el **nombre simbólico `db-port`** definido en `mariadb-deployment.yaml` (`ports -> name: db-port -> containerPort: 3306`). Esto permite cambiar el puerto interno del contenedor en el Deployment sin tener que modificar el Service.
>
> **¿Para qué sirve `selector`?**
> El **`selector`** (`app: mariadb`) es la pieza que **convierte al Service en balanceador**: busca todos los Pods activos que tengan esa etiqueta en su `metadata.labels` y **reparte (balancea) el tráfico** entre ellos automáticamente, aunque los Pods se reinicien, cambien de IP o se escalen a más réplicas.

![Edición de mariadb-srv.yaml con targetPort: db-port](../img/services/02-mariadb-srv-targetport.png)

### 3. Comandos de despliegue y verificación
```bash
kubectl apply -f mariadb-deployment.yaml
kubectl apply -f mariadb-srv.yaml
kubectl get svc mariadb
kubectl describe svc mariadb
```

---

## 6.5 Comandos Esenciales de Services

```bash
# Listar servicios y sus IPs / puertos
kubectl get services
kubectl get svc -o wide

# Ver las IPs reales de los Pods detrás de un Service
kubectl get endpoints

# Inspeccionar un Service en detalle
kubectl describe svc <nombre-servicio>

# Exponer un Deployment rápidamente por línea de comandos
kubectl expose deployment/<nombre> --type=NodePort --port=80

# Eliminar un Service
kubectl delete -f <archivo-srv.yaml>
```

---
[⬅️ 5. Deployments](05-deployments.md) | [Volver al Índice](../README.md)
