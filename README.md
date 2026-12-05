# Kata 5

## Objetivo de la entrega
El objetivo de esta entrega es practicar el **balanceo de carga dinámico** con NGINX y Consul. NGINX actúa como punto de entrada y dirige cada ruta pública a un grupo de réplicas (`upstream`). Consul registra las réplicas, 
comprueba su salud y permite descubrirlas, de modo que se pueden dar de baja o de alta a las réplicas.

Se parte del servicio de Fibonacci proporcionado y se añade un segundo servicio, el de **números primos**, con su propio upstream y su propia ruta pública.

## Cómo compilar y ejecutar
El proyecto se gestiona con Maven y el despliegue de NGINX y Consul con Docker Compose. Es necesario tener **Docker Desktop abierto** antes de empezar.

1. Compilar los servicios: en IntelliJ, pestaña **Maven**, ejecutar **Lifecycle → package** en `fibonacci-service` y en `prime-service`.
2. Levantar NGINX y Consul desde la carpeta `load-balancer`:
```
cd load-balancer
docker compose up --build -d
```
3. Arrancar las réplicas (una terminal por réplica):
```
java -jar ../fibonacci-service/target/fibonacci-service-1.0.jar f1 localhost 8081 http://localhost:8500
java -jar ../fibonacci-service/target/fibonacci-service-1.0.jar f2 localhost 8082 http://localhost:8500
java -jar ../fibonacci-service/target/fibonacci-service-1.0.jar f3 localhost 8083 http://localhost:8500

java -jar ../prime-service/target/prime-service-1.0.jar p1 localhost 8084 http://localhost:8500
java -jar ../prime-service/target/prime-service-1.0.jar p2 localhost 8085 http://localhost:8500
```

4. Ejecutar el cliente (`Main` de `fibonacci-client` o de `prime-client`) y ver en la consola qué réplica responde a cada petición.

## Dependencias y versiones de JDK
- Gestor de dependencias: Maven.
- JDK: 25.
- Docker Desktop con Docker Compose.
- Imágenes Docker:
  - `nginx:stable`
  - `hashicorp/consul:2.1.0`
- Librerías:
  - Javalin (`io.javalin:javalin`): framework que proporciona el servidor de cada réplica.
  - Gson (`com.google.code.gson:gson`): serialización de la respuesta a JSON.
  - `java.net.http.HttpClient` (incluido en el JDK): para registrar el servicio en Consul y para el cliente.

## Estructura de la entrega y clases principales
```
kata5/
├── .gitignore
├── README.md
├── fibonacci-client/
│   ├── pom.xml
│   └── src/main/java/kata5/Main.java       # Cliente: peticiones a /api/v1/fibonacci/ y muestra el nodo
├── fibonacci-service/
│   ├── pom.xml
│   └── src/main/java/kata5/
│       ├── Main.java                       # Lee id, host, puerto y URL de Consul
│       └── Webservice.java                 # Servidor Javalin, /health y registro en Consul
├── prime-client/
│   ├── pom.xml
│   └── src/main/java/kata5/Main.java       # Cliente: peticiones a /api/v1/primes/ y muestra el nodo
├── prime-service/
│   ├── pom.xml
│   └── src/main/java/kata5/
│       ├── Main.java
│       └── Webservice.java                 # Igual que Fibonacci, calcula números primos
└── load-balancer/
    ├── compose.yaml                        # Despliegue de NGINX y Consul
    ├── webservice.conf                     # Upstreams y rutas públicas de NGINX
    ├── start.sh                            # Arranca Docker y las réplicas
    └── check                               # URL para consultar la salud en Consul
```

## Descripción de la arquitectura
```
Cliente --HTTP--> NGINX :8080 --> upstream fibonacci_1 --> f1, f2 (...)
                          └-----> upstream prime_1     --> p1, p2 (...)
                         Consul :8500 (API) / :8600 (DNS)
```
- **NGINX**: punto de entrada, publicado en `127.0.0.1:8080`. Enruta por ruta y reparte las peticiones entre las réplicas de cada upstream. Cualquier otra ruta devuelve `404`.
- **Consul**: registra las réplicas, hace un health check cada 5 segundos y deja de ofrecer a NGINX las que no responden. NGINX consulta su DNS (puerto 8600) cada 5 segundos.
- **Webservice**: cada réplica tiene dos rutas, `/` (calcula la serie) y `/health` (devuelve `OK`). Añade la cabecera `X-Node` con su identificador para saber qué réplica respondió.
Al arrancar, se registra en Consul con un JSON (id, nombre, dirección, puerto y chequeo).
- Si el host es `localhost`, se registra como `host.docker.internal`, porque Consul vive dentro de Docker y no podría alcanzar la máquina con `localhost`.

### Correspondencia entre ruta pública, upstream y nombre en Consul
| Ruta pública | Upstream en NGINX | Nombre del servicio en Consul | Réplicas |
|---|---|---|---|
| `/api/v1/fibonacci/` | `fibonacci_1` | `fibonacci_service_v1` | f1 (8081), f2 (8082) |
| `/api/v1/primes/` | `prime_1` | `prime_service_v1` | p1 (8084), p2 (8085) |
| cualquier otra | — | — | `404` |

## Instrucciones para comprobar
Con el Docker Desktop abierto y con `consul` y `nginx` en verde. 
Abrimos la interfaz de Consul: http://localhost:8500

**Enlaces al navegador**
```
http://localhost:8080/api/v1/fibonacci/?n=10
http://localhost:8080/api/v1/primes/?n=10
http://localhost:8080/
```
Resultados esperados: `[0,1,1,2,3,5,8,13,21,34]`, `[2,3,5,7,11,13,17,19,23,29]` y `404`.

## Flujo de Git usado
1. Creación del proyecto y configuración inicial (`.gitignore`).
2. Desarrollo de la kata paso a paso mediante commits.
3. Push de todos los commits al repositorio remoto en GitHub.

Ramas del repositorio:
- `master`: versión final de la kata.

## Cómo clonar y comprobar que compila
1. Abrir IntelliJ IDEA.
2. En la pantalla de inicio, seleccionar **Clone Repository**.
3. Pegar la URL del repositorio https://github.com/catthyy25/kata5 y cambiar la carpeta de destino.
4. Esperar a que Maven cargue los módulos, hacer **package** en `fibonacci-service` y `prime-service`, abrir Docker Desktop y seguir los pasos de "Cómo compilar y ejecutar".

## Evidencias de verificación y pruebas
- Se comprobó que `docker compose up --build -d` deja `consul` y `nginx` en verde.
- Se comprobó que `prime_service_v1` aparece en Consul con sus dos instancias en estado *Passing*.
- Se comprobó que cada ruta devuelve el resultado esperado y que `/` devuelve `404`.
- Se comprobó que el cliente recibe respuestas de al menos dos réplicas distintas por ruta (`Node: p1`, `Node: p2`).

## Atajos de teclado utilizados
| Atajo | Uso |
|---|---|
| Alt + Enter | Acciones rápidas del IDE: importar clases, crear métodos o clases. |
| Alt + Ins | Crear un nuevo package, clase o archivo. |
| Control + K | Abrir la ventana de commit para escribir el mensaje. |
| Control + Enter | Confirmar y realizar el commit. |
| Alt + 9 | Abrir la ventana de Git para ver ramas y commits. |

## Vídeo explicativo
Enlace en YouTube: https://www.youtube.com/watch?v=uTXxrna7Lgk
