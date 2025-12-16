# 🐳 Guía Docker - E-commerce Microservices

Esta guía te permite ejecutar todo el sistema de e-commerce **sin instalar Java, Maven, Node.js, ni MongoDB** en tu máquina. Solo necesitas **Docker Desktop**.

## 📋 Prerequisitos

- **Docker Desktop** instalado y corriendo
  - Windows: https://docs.docker.com/desktop/install/windows-install/
  - Mac: https://docs.docker.com/desktop/install/mac-install/

## 🚀 Inicio Rápido

### 1. Clona el repositorio (si no lo tienes)
```bash
git clone https://github.com/tu-usuario/Fullstack-E-commerce-web-application
cd Fullstack-E-commerce-web-application
```

### 2. (Opcional) Configura el servicio de notificaciones
```bash
# Copia el archivo de ejemplo
copy .env.example .env

# Edita .env con tus credenciales de Gmail
```

### 3. Levanta todo el sistema
```bash
# Primera vez (construye las imágenes y levanta)
docker-compose up --build

# Siguientes veces (más rápido)
docker-compose up
```

### 4. Espera a que todo esté listo
El proceso toma aproximadamente **5-10 minutos** la primera vez porque:
- Descarga las imágenes base de Docker
- Compila todos los microservicios Java (Maven)
- Instala dependencias del frontend (npm)

Verás mensajes como:
```
purely-service-registry  | Started ServiceRegistryApplication in X seconds
purely-api-gateway       | Started ApiGatewayApplication in X seconds
...
```

## ✅ Verificar que todo funciona

### URLs disponibles:

| Servicio | URL | Descripción |
|----------|-----|-------------|
| **Frontend** | http://localhost:3000 | Aplicación web |
| **API Gateway** | http://localhost:8080 | Punto de entrada de APIs |
| **Eureka Dashboard** | http://localhost:8761 | Panel de servicios |

### Verificaciones rápidas:

```bash
# Ver que todos los contenedores están corriendo
docker-compose ps

# Ver logs en tiempo real
docker-compose logs -f

# Ver logs de un servicio específico
docker-compose logs -f api-gateway
```

### Verificar Eureka Dashboard
1. Abre http://localhost:8761
2. Deberías ver todos los servicios registrados:
   - API-GATEWAY
   - AUTH-SERVICE
   - CATEGORY-SERVICE
   - PRODUCT-SERVICE
   - USER-SERVICE
   - CART-SERVICE
   - ORDER-SERVICE
   - NOTIFICATION-SERVICE

### Verificar API funcionando
```bash
# Obtener categorías
curl http://localhost:8080/api/category-service/category/get/all

# Obtener productos
curl http://localhost:8080/api/product-service/product/get/all
```

## 📊 Datos de Prueba

La base de datos MongoDB se inicializa automáticamente con:
- **5 categorías** (Fitness, Nutrition, Personal Care, Mental Wellness, Home Gym)
- **10 productos** de ejemplo
- **Roles** de usuario (ROLE_USER, ROLE_ADMIN)

## 🛑 Detener el Sistema

```bash
# Detener todos los contenedores
docker-compose down

# Detener y eliminar volúmenes (BORRA LOS DATOS)
docker-compose down -v

# Detener y eliminar todo (imágenes, volúmenes, redes)
docker-compose down -v --rmi all
```

## 🔧 Comandos Útiles

```bash
# Reconstruir un servicio específico
docker-compose up --build auth-service

# Ver recursos usados
docker stats

# Entrar a un contenedor
docker exec -it purely-mongodb mongosh -u admin -p password123

# Limpiar imágenes no usadas
docker system prune -a
```

## 🐛 Solución de Problemas

### Error: "port already in use"
```bash
# Ver qué usa el puerto (ejemplo 8080)
netstat -ano | findstr :8080

# Matar el proceso
taskkill /PID <PID> /F
```

### Los servicios no se registran en Eureka
- Espera 2-3 minutos, los servicios tardan en registrarse
- Verifica logs: `docker-compose logs service-registry`

### Error de memoria
- Asegúrate que Docker Desktop tiene al menos **4GB de RAM** asignados
- Settings → Resources → Memory

### Reconstruir desde cero
```bash
docker-compose down -v --rmi all
docker-compose up --build
```

## 📁 Estructura de Archivos Docker

```
├── docker-compose.yml          # Orquestación de todos los servicios
├── mongo-init.js               # Script de inicialización de MongoDB
├── .env.example                # Ejemplo de variables de entorno
├── frontend/
│   ├── Dockerfile              # Build del frontend React
│   └── nginx/
│       └── docker.conf         # Config de Nginx para Docker
└── microservice-backend/
    ├── service-registry/Dockerfile
    ├── api-gateway/Dockerfile
    ├── auth-service/Dockerfile
    ├── category-service/Dockerfile
    ├── product-service/Dockerfile
    ├── user-service/Dockerfile
    ├── cart-service/Dockerfile
    ├── order-service/Dockerfile
    └── notification-service/Dockerfile
```

## 🌐 Arquitectura en Docker

```
                                    ┌─────────────────┐
                                    │   Frontend      │
                                    │   (Nginx:80)    │
                                    │   :3000         │
                                    └────────┬────────┘
                                             │
                                    ┌────────▼────────┐
                                    │   API Gateway   │
                                    │     :8080       │
                                    └────────┬────────┘
                                             │
              ┌──────────────────────────────┼──────────────────────────────┐
              │                              │                              │
     ┌────────▼────────┐          ┌─────────▼─────────┐          ┌────────▼────────┐
     │  Auth Service   │          │ Category Service  │          │ Product Service │
     │     :9030       │          │      :9000        │          │     :9010       │
     └────────┬────────┘          └─────────┬─────────┘          └────────┬────────┘
              │                              │                              │
              └──────────────────────────────┼──────────────────────────────┘
                                             │
                                    ┌────────▼────────┐
                                    │    MongoDB      │
                                    │     :27017      │
                                    └─────────────────┘
```

---

¡Listo! Con Docker solo necesitas un comando para tener todo funcionando 🎉

