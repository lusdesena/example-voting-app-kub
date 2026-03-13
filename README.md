# Example Voting App — Kubernetes

Despliegue en Kubernetes de la aplicación de votación de ejemplo de Docker.

## Arquitectura

La aplicación consta de 5 componentes desplegados como Pods individuales:

| Componente | Imagen Docker | Descripción |
|------------|---------------|-------------|
| voting-app | docker/example-voting-app-vote | Frontend de votación (puerto 80) |
| result-app | docker/example-voting-app-result | Frontend de resultados (puerto 80) |
| worker-app | docker/example-voting-app-worker | Procesador de votos |
| redis | redis | Cola de mensajes |
| postgres | postgres:9.4 | Base de datos de resultados |

## Estructura de archivos

```
.
├── voting-app-pod.yml       # Pod: frontend de votación
├── voting-app-service.yml   # Service: LoadBalancer para votación
├── result-app-pod.yml       # Pod: frontend de resultados
├── result-app-service.yml   # Service: LoadBalancer para resultados
├── worker-app-pod.yml       # Pod: worker
├── redis-pod.yml            # Pod: Redis
├── redis-service.yml        # Service: Redis (ClusterIP)
├── postgres-pod.yml         # Pod: PostgreSQL
└── postgres-service.yml     # Service: PostgreSQL (ClusterIP)
```

## Despliegue

```bash
# Clonar el repositorio
git clone https://github.com/lusdesena/example-voting-app-kub.git
cd example-voting-app-kub

# Aplicar todos los manifiestos
kubectl apply -f .

# Verificar el estado
kubectl get pods,services
```
