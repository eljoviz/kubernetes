# 8. Despliegue de Aplicaciones con Helm

## 8.1 ¿Qué es Helm?
**Helm** es el **gestor de paquetes oficial de Kubernetes** (equivalente a `apt` en Ubuntu o `winget` en Windows). Se instala en el equipo desde el que se administra el clúster, al igual que `kubectl`, y permite empaquetar, configurar, instalar, actualizar y revertir aplicaciones completas mediante un único comando.

### Conceptos clave de Helm
* **Chart:** Es el **paquete** de Helm. Contiene todas las plantillas YAML necesarias para desplegar una aplicación en Kubernetes junto con un fichero `values.yaml` de configuración por defecto.
* **Repository (Repositorio):** Catálogo remoto donde se almacenan y distribuyen *Charts* (por ejemplo, `bitnami`).
* **Release:** Es una **instancia concreta** de un *Chart* desplegada en tu clúster (por ejemplo, `mi-wordpress`).
* **`values.yaml`:** Archivo donde se personalizan los parámetros del *Chart* (usuario, contraseña, tipo de Service, almacenamiento, réplicas, etc.).

```mermaid
flowchart LR
    Repo["Repositorio Bitnami"] -->|"helm repo add / update"| Chart["Chart (bitnami/wordpress)"]
    Chart -->|"helm install mi-wordpress ..."| Rel["Release en Kubernetes"]
    Rel --> D["Deployments + StatefulSet MariaDB + Services + PVC"]
```

---

## 8.2 Instalación de Helm

### En Linux (Ubuntu / Debian) — Helm 4
```bash
# Descarga el script oficial de instalación de Helm 4
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4

# Asigna permisos de ejecución
chmod 700 get_helm.sh

# (Opcional) Revisa el contenido del script (pulsa q para salir)
less get_helm.sh

# Ejecuta el script y comprueba la instalación
./get_helm.sh
helm version
```

En la captura se observa la descarga de `get_helm.sh`, la verificación de suma de comprobación y la instalación de **Helm v4.3.3** en `/usr/local/bin/helm`:

![Instalación de Helm 4 en Ubuntu](../img/helm/01-instalacion-helm4.png)

### En Windows (PowerShell)
```powershell
winget install Helm.Helm
# Cierra y vuelve a abrir PowerShell, luego comprueba:
helm version
```

### Comprobación de acceso al clúster (ambos entornos)
```bash
kubectl get nodes
helm list -A
```

---

## 8.3 Gestión de Repositorios de Charts

```bash
# Añadir el repositorio de Bitnami y consultar los repositorios registrados
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo list

# Actualizar los índices de Charts disponibles
helm repo update

# (Solo al finalizar la práctica) Eliminar el repositorio
helm repo remove bitnami
```

---

## 8.4 Práctica: Despliegue de WordPress con Helm

### 1. Buscar el Chart y consultar su información
```bash
helm search repo wordpress
helm show chart bitnami/wordpress
```

### 2. Instalar WordPress personalizando parámetros
Instalamos la release `mi-wordpress` indicando usuario, contraseña y tipo de servicio `NodePort`:

```bash
helm install mi-wordpress bitnami/wordpress \
  --set wordpressUsername=admin \
  --set wordpressPassword=Practica123 \
  --set service.type=NodePort
```

### 3. Comprobar los recursos creados
Esperamos a que tanto el Pod de WordPress como el de MariaDB estén en estado `1/1 Running`:

```bash
helm list
kubectl get all
kubectl get pv,pvc
kubectl get pods -w
# Pulsa Ctrl+C para salir de la supervisión
```

En la captura se observa que Helm ha creado automáticamente todos los recursos de la aplicación:
* **Pods:** `mi-wordpress-65f44ffb6d-gtz65` y `mi-wordpress-mariadb-0` ambos en `1/1 Running`.
* **Services:** `mi-wordpress` (`NodePort`, puerto HTTP `80:31694/TCP` y HTTPS `443:31070/TCP`) y `mi-wordpress-mariadb` (`ClusterIP` en `3306/TCP`).
* **Almacenamiento (`PV` / `PVC`):** `data-mi-wordpress-mariadb-0` (`8Gi`, `Bound`) y `mi-wordpress` (`10Gi`, `Bound`).

![Recursos y almacenamiento creados por Helm para WordPress](../img/helm/02-wordpress-get-all-pv-pvc.png)

### 4. Acceder a WordPress desde el navegador
Consultamos la IP de Minikube y el puerto `NodePort` HTTP asignado (puerto `80`):

```bash
minikube ip
kubectl get svc mi-wordpress
```

Accedemos desde el navegador a `http://192.168.49.2:31694` (y `/wp-admin` para el panel de administración):
* **Usuario:** `admin`
* **Contraseña:** `Practica123` *(solo para laboratorio)*

En la captura comprobamos la práctica completada: WordPress funcionando en `http://192.168.49.2:31694`, sesión iniciada como `admin` y una entrada publicada con imagen almacenada en la base de datos MariaDB y el volumen persistente:

![WordPress desplegado con Helm funcionando en el navegador](../img/helm/03-wordpress-funcionando-navegador.png)

### 5. Desinstalar WordPress y limpiar el almacenamiento (PVC)
```bash
helm uninstall mi-wordpress
kubectl get pvc

# Si quieres empezar desde cero, elimina el PVC de MariaDB si permanece
# (Atención: se perderán los datos de la base de datos; comprueba antes su nombre)
kubectl delete pvc data-mi-wordpress-mariadb-0
```

---

## 8.5 Chuleta Rápida de Comandos Helm

```bash
helm version
helm repo add <nombre> <url>
helm repo update
helm search repo <texto>
helm show values <repo>/<chart>
helm install <release> <repo>/<chart> --set clave=valor
helm list -A
helm upgrade <release> <repo>/<chart> --set clave=nuevo_valor
helm history <release>
helm rollback <release> <revision>
helm uninstall <release>
```

---
[⬅️ 7. Aplicación Temperaturas](07-temperaturas.md) | [Volver al Índice](../README.md)
