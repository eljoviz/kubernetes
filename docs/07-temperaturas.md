# 7. Despliegue de la Aplicación Temperaturas

Práctica completa de despliegue multicapa en Kubernetes conectando un **frontend** (3 réplicas) con un **backend** (API en 1 réplica) mediante **Services** (`NodePort` y `ClusterIP`) y un **Ingress** opcional.

---

## 7.1 Arquitectura de la Aplicación

![Esquema de arquitectura de la aplicación Temperaturas](../img/temperaturas/00-esquema-temperaturas.png)

```mermaid
flowchart TB
    Browser["Navegador Web"] -->|"IP Minikube : NodePort (o Ingress www.temperaturas.org)"| SvcFE["Service: temperaturas-frontend (NodePort :3000)"]
    SvcFE -->|"targetPort: http-server (3000)"| FE["Deployment: temperaturas-frontend (3 Pods)"]
    FE -->|"Consulta DNS: temperaturas-backend:5000"| SvcBE["Service: temperaturas-backend (ClusterIP :5000)"]
    SvcBE -->|"targetPort: api-server (5000)"| BE["Deployment: temperaturas-backend (1 Pod)"]
```

### Cómo se comunican los componentes
1. **Frontend (`temperaturas-frontend`):** 3 Pods con la imagen `iesgn/temperaturas_frontend` escuchando en el puerto `3000` (`http-server`).
2. **Service Frontend (`NodePort`):** Expone los 3 Pods del frontend al exterior del clúster y balancea las peticiones entre ellos.
3. **Backend (`temperaturas-backend`):** 1 Pod con la imagen `iesgn/temperaturas_backend` escuchando en el puerto `5000` (`api-server`).
4. **Service Backend (`ClusterIP`):** Expone el backend **solo dentro del clúster** con el nombre DNS `temperaturas-backend:5000`, que es el nombre que busca el frontend para obtener los datos.

---

## 7.2 Paso 1: Despliegue del Frontend (`frontend-deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: temperaturas-frontend
  labels:
    app: temperaturas
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: temperaturas
      tier: frontend
  template:
    metadata:
      labels:
        app: temperaturas
        tier: frontend
    spec:
      containers:
      - name: contenedor-temperaturas
        image: iesgn/temperaturas_frontend
        ports:
          - name: http-server
            containerPort: 3000
```

```bash
kubectl apply -f frontend-deployment.yaml
kubectl get all
```

Comprobamos que se crean el Deployment `temperaturas-frontend`, su ReplicaSet asociado y las **3 réplicas de Pods** en estado `1/1 Running`:

![Despliegue del frontend de Temperaturas con 3 réplicas](../img/temperaturas/01-frontend-deployment.png)

---

## 7.3 Paso 2: Servicio del Frontend (`frontend-srv.yaml`)

Servicio de tipo **`NodePort`** que selecciona los Pods con etiquetas `app: temperaturas` y `tier: frontend`, redirigiendo el puerto `3000` al `targetPort: http-server`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: temperaturas-frontend
  labels:
    app: temperaturas
    tier: frontend
spec:
  type: NodePort
  ports:
  - port: 3000
    targetPort: http-server
  selector:
    app: temperaturas
    tier: frontend
```

```bash
kubectl apply -f frontend-srv.yaml
kubectl get all
minikube ip
```

El Service `temperaturas-frontend` asigna el puerto **`31089`** (`3000:31089/TCP`) en la IP de Minikube (`192.168.49.2`). Al abrir `http://192.168.49.2:31089` en el navegador:
* El frontend responde correctamente (indicando qué Pod atendió la petición: `hostname: temperaturas-frontend-6dc64b9769-rr6d5`).
* Muestra **`No puedo conectar con el servidor de temperaturas...`** porque aún falta desplegar el backend y su Service `temperaturas-backend`.

![Servicio NodePort del frontend y acceso desde navegador](../img/temperaturas/02-frontend-service-nodeport.jpg)

---

## 7.4 Paso 3: Despliegue del Backend (`backend-deployment.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: temperaturas-backend
  labels:
    app: temperaturas
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: temperaturas
      tier: backend
  template:
    metadata:
      labels:
        app: temperaturas
        tier: backend
    spec:
      containers:
        - name: contendor-servidor-temperaturas
          image: iesgn/temperaturas_backend
          ports:
            - name: api-server
              containerPort: 5000
```

```bash
kubectl apply -f backend-deployment.yaml
```

---

## 7.5 Paso 4: Servicio del Backend (`backend-srv.yaml`)

Servicio interno **`ClusterIP`** llamado `temperaturas-backend` para que el frontend pueda conectarse a él por DNS interno en el puerto `5000`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: temperaturas-backend
  labels:
    app: temperaturas
    tier: backend
spec:
  type: ClusterIP
  ports:
  - port: 5000
    targetPort: api-server
  selector:
    app: temperaturas
    tier: backend
```

```bash
kubectl apply -f backend-srv.yaml
kubectl get all
```

En la captura se aprecia tanto el Deployment `temperaturas-backend` (`1/1 Running`) como el nuevo Service **`service/temperaturas-backend`** de tipo `ClusterIP` (`10.101.168.124:5000/TCP`), listo para recibir peticiones internas desde los 3 Pods del frontend:

![Despliegue del backend y su Service ClusterIP](../img/temperaturas/03-backend-deployment-and-service.jpg)

---

## 7.6 Paso 5 (Opcional): Acceso por Dominio con Ingress (`ingress.1.yaml`)

Si se habilita el controlador Ingress en Minikube (`minikube addons enable ingress`), se puede publicar la aplicación bajo el dominio `www.temperaturas.org`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: temperaturas
spec:
  rules:
  - host: www.temperaturas.org
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: temperaturas-frontend
            port:
              number: 3000
```

---

## 7.7 Comprobación, Acceso y Esquema Final Relleno

```bash
# Ver Deployments, ReplicaSets, Pods y Services
kubectl get all

# Comprobar que ambos Services tienen sus Endpoints (IPs de Pods) asociados
kubectl get endpoints

# Obtener la URL para abrir el frontend en el navegador con Minikube
minikube service temperaturas-frontend --url
```

### Esquema de la práctica relleno con los datos reales del clúster
A continuación se muestra el esquema completo con los nombres reales de los **Deployments**, **ReplicaSets**, **Pods**, **ClusterIPs** y el puerto **NodePort (`31089`)** generados durante la práctica:

![Esquema completo relleno con los datos reales del clúster](../img/temperaturas/04-esquema-temperaturas-relleno.png)

---
[⬅️ 6. Services](06-services.md) | [Volver al Índice](../README.md) | [Siguiente: 8. Despliegues con Helm ➡️](08-helm.md)
