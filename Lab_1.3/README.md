# Laboratorio 1.3: Despliegue en Kubernetes Local

Este directorio contiene los archivos necesarios para empaquetar la aplicación `catalog-service` (desarrollada y asegurada en los laboratorios 1.1 y 1.2) en una imagen Docker y desplegarla en un clúster local de Kubernetes.

## Tecnologías Utilizadas
- Docker / Docker Hub
- Kubernetes (Docker Desktop)
- kubectl

## Estructura de la Carpeta
- `Dockerfile`: Define cómo se construye la imagen de la aplicación.
- `k8s/01-deployment.yaml`: Declara el despliegue del Pod y los Health Checks automáticos.
- `k8s/02-service.yaml`: Expone la aplicación internamente en el clúster.
- `src/` y `pom.xml`: Código fuente de la aplicación Quarkus.