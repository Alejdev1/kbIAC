# KBIAC

Este repositorio contiene información y recursos para trabajar con Kubernetes y Amazon EKS.

## 1. Requisitos mínimos para usar Kubernetes

- **Sistema operativo:** Linux, macOS o Windows (con soporte para virtualización)
- **CPU:** Al menos 2 núcleos
- **Memoria RAM:** Mínimo 2 GB (recomendado 4 GB o más)
- **Almacenamiento:** Al menos 10 GB libres
- **Virtualización:** Habilitada en BIOS/UEFI (para herramientas como Minikube o Docker Desktop)
- **Herramientas adicionales:** `kubectl`, Docker o containerd

## 2. Instalación de Kubernetes

Para instalar Kubernetes, sigue la guía oficial según tu sistema operativo:

- [Guía oficial de instalación de Kubernetes](https://kubernetes.io/docs/setup/)

## 3. Uso básico de comandos de Kubernetes y EKS

### Comandos básicos de Kubernetes

- `kubectl get pods` — Lista los pods en el clúster.
- `kubectl get services` — Muestra los servicios desplegados.
- `kubectl apply -f archivo.yaml` — Aplica una configuración desde un archivo YAML.
- `kubectl delete -f archivo.yaml` — Elimina los recursos definidos en un archivo YAML.
- `kubectl describe pod <nombre>` — Muestra detalles de un pod específico.

### Uso de EKS (Amazon Elastic Kubernetes Service)

Para usar EKS necesitas:

1. **Instalar AWS CLI** y configurar tus credenciales.
2. **Instalar `eksctl`** para crear y administrar clústeres EKS.
3. Crear un clúster EKS con:
   ```
   eksctl create cluster --name nombre-cluster --region region-aws --nodes 2
   ```
4. Configurar `kubectl` para usar el clúster EKS:
   ```
   aws eks --region region-aws update-kubeconfig --name nombre-cluster
   ```
5. Ahora puedes usar los comandos de `kubectl` para gestionar tus recursos en EKS.

> Consulta la [documentación oficial de EKS](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html) para más detalles.