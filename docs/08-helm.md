# 8. Despliegue de Aplicaciones con Helm

## 8.1 ¿Qué es Helm?
**Helm** es el **gestor de paquetes oficial de Kubernetes** (equivalente a `apt` en Ubuntu o `npm` en Node.js). Permite empaquetar, configurar, instalar, actualizar y revertir aplicaciones completas de Kubernetes (que suelen constar de varios Deployments, Services, ConfigMaps, Secrets, Ingress, etc.) mediante un único comando.

### Conceptos clave de Helm
* **Chart:** Es el **paquete** de Helm. Contiene todas las plantillas YAML necesarias para desplegar una aplicación en Kubernetes junto con un fichero `values.yaml` de configuración por defecto.
* **Repository (Repositorio):** Servidor o catálogo donde se almacenan y comparten *Charts* (por ejemplo, **Artifact Hub** o repositorios como `bitnami`).
* **Release:** Es una **instancia concreta** de un *Chart* desplegada en tu clúster. Puedes instalar el mismo *Chart* varias veces con distintos nombres de *Release* (por ejemplo, `mi-wordpress-dev` y `mi-wordpress-prod`).
* **`values.yaml`:** Archivo donde se personalizan los parámetros del *Chart* (número de réplicas, contraseñas, tipo de Service, almacenamiento, etc.) sin tocar las plantillas internas.

```mermaid
flowchart LR
    Repo["Repositorio Helm (ej. Bitnami)"] -->|"helm repo add / pull"| Chart["Chart (Plantillas YAML + values.yaml)"]
    Chart -->|"helm install mi-app ..."| Rel["Release en Kubernetes"]
    Rel --> D["Deployments + Services + Pods + PVCs"]
```

---

## 8.2 Instalación de Helm en Ubuntu / Linux

```bash
# Descargar e instalar mediante el script oficial
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# O mediante Snap / APT
sudo snap install helm --classic

# Comprobar la versión instalada
helm version
```

---

## 8.3 Flujo de Trabajo y Comandos Esenciales

### 1. Gestión de repositorios
```bash
# Añadir un repositorio (ejemplo: Bitnami)
helm repo add bitnami https://charts.bitnami.com/bitnami

# Actualizar la lista de paquetes disponibles
helm repo update

# Listar los repositorios añadidos
helm repo list

# Buscar un Chart en los repositorios configurados
helm search repo nginx
```

### 2. Instalar y personalizar un Chart (`helm install`)
```bash
# Instalación básica con valores por defecto
helm install mi-nginx bitnami/nginx

# Instalación personalizando parámetros con --set
helm install mi-nginx bitnami/nginx --set service.type=NodePort --set replicaCount=2

# Instalación pasando un fichero personalizado de valores (-f)
helm install mi-nginx bitnami/nginx -f mis-valores.yaml

# Ver los valores configurables que admite un Chart
helm show values bitnami/nginx
```

### 3. Gestión del ciclo de vida de una Release
```bash
# Listar las aplicaciones (releases) instaladas en el clúster
helm list

# Ver el estado y notas de acceso de una release
helm status mi-nginx

# Actualizar una release con nuevos valores o nueva versión del Chart
helm upgrade mi-nginx bitnami/nginx --set replicaCount=4

# Ver el historial de revisiones de la release
helm history mi-nginx

# Revertir (Rollback) a una revisión anterior
helm rollback mi-nginx 1

# Desinstalar completamente la release y todos sus recursos de Kubernetes
helm uninstall mi-nginx
```

---
[⬅️ 7. Aplicación Temperaturas](07-temperaturas.md) | [Volver al Índice](../README.md)
