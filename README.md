# Reto técnico: rotación, factorización QR y estadísticas de matrices

```
                 ┌──────────────────────┐   matrices + JWT   ┌──────────────────────┐
  Frontend       │  go-api  (Fiber)     │  ───────────────▶  │  node-api (Express)  │
  nginx :8081 ──▶│  :8080               │       HTTP         │  :3000               │
                 │  - login / JWT       │  ◀───────────────  │  - max, min          │
                 │  - rotación 90°      │    estadísticas    │  - promedio, suma    │
                 │  - QR (Householder)  │                    │  - ¿es diagonal?     │
                 └──────────────────────┘                    └──────────────────────┘
```

## Cómo ejecutarlo

### Con Docker

```bash
cp .env.example .env      # edita el secreto y la contraseña
docker compose up --build
```

Abre http://localhost:8081 e inicia sesión con `AUTH_USER` / `AUTH_PASSWORD`.

### Sin Docker (Go 1.24+ y Node 22+)

```bash
# Terminal 1
cd node-api && npm ci && JWT_SECRET=dev npm start

# Terminal 2
cd go-api && JWT_SECRET=dev AUTH_USER=admin AUTH_PASSWORD=demo go run .
```

(El frontend usa nginx como proxy; la forma simple de verlo es con Docker.)

### Tests

```bash
cd go-api   && go test -cover ./...
cd node-api && npm ci && npm test
```

## API

### `POST /api/v1/auth/login` (Go, :8080)

```bash
curl -X POST localhost:8080/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"demo"}'
# {"token":"eyJ...","expiresIn":3600}
```

### `POST /api/v1/matrix/process` (Go, :8080)

```bash
curl -X POST localhost:8080/api/v1/matrix/process \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"matrix":[[12,-51,4],[6,167,-68],[-4,24,-41]]}'
```

```jsonc
{
  "matrices": {
    "rotated": [[-4,6,12],[24,167,-51],[-41,-68,4]],
    "q": [[0.857143, ...], ...],
    "r": [[14,21,-14],[0,175,-70],[0,0,35]]
  },
  "statistics": {
    "max": 175, "min": -70, "average": 7.794, "sum": 210.44, "anyDiagonal": false,
    "perMatrix": { "rotated": { ... }, "q": { ... }, "r": { ... } }
  }
}
```

### `POST /api/v1/statistics` (Node, :3000)

```bash
curl -X POST localhost:3000/api/v1/statistics \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"matrices":{"a":[[2,0],[0,5]]}}'
```

### Códigos de error

Todos responden `{"error": "..."}`.

| Código | Caso |
|---|---|
| 400 | JSON inválido, matriz vacía, irregular o con valores no numéricos |
| 401 | Credenciales o token inválidos / expirados |
| 413 | Matriz o body demasiado grande |
| 422 | El resultado excede el rango de `float64` |
| 502 | La API Go no pudo obtener las estadísticas de la API Node |

## Despliegue en AWS EC2

Requiere AWS CLI v2 configurado (`aws configure`).

```bash
./deploy-ec2.sh up     # crea la instancia, sube el código y levanta todo
./deploy-ec2.sh open   # opcional: abre la web a internet (por defecto solo tu IP)
./deploy-ec2.sh down   # elimina todo al terminar
```

Región por defecto `us-east-1` (cámbiala con `REGION=...`). Usa `docker-compose.ec2.yml`,
que publica solo el frontend en el puerto 80. Las credenciales de la app quedan en `.env`.

## Alternativa: Google Cloud Run

```bash
export JWT_SECRET=... AUTH_USER=... AUTH_PASSWORD=...
./deploy-cloud-run.sh
```

El script despliega los tres contenedores, conecta sus URLs entre sí e imprime la URL pública.

## Decisiones técnicas

1. **Rotación y QR.** El enunciado menciona "rotación" (arquitectura) y "factorización QR"
   (funcionalidad). Se implementan ambas sobre la matriz original y las tres matrices
   resultantes (`rotated`, `q`, `r`) se envían a Node. Se devuelven estadísticas por matriz
   y globales, lo que cubre cualquiera de las dos lecturas. La rotación es de 90° en sentido horario.
2. **QR por Householder.** Es numéricamente más estable que Gram-Schmidt clásico y funciona con
   matrices altas, anchas y de rango deficiente. Implementada sin librerías, coste O(m·n·min(m,n)).
3. **QR reducida.** Para A de m×n, Q es m×k y R es k×n con k = min(m,n). Evita construir una Q
   de m×m que no aporta a la reconstrucción. La diagonal de R se normaliza a valores no negativos.
4. **"Diagonal" = cuadrada con ceros fuera de la diagonal**, con tolerancia relativa de 1e-10,
   porque comparar floats con `== 0` fallaría por el ruido de redondeo.
5. **Suma compensada (Neumaier)** en Node, para no perder precisión al mezclar magnitudes
   (`[1e16, 1, -1e16]` debe sumar 1; una suma ingenua da 0).
6. **JWT HS256 validado en ambas APIs.** Go emite el token y lo propaga a Node, así Node no
   confía en el llamador solo por su ubicación en la red.
7. **Separación de capas.** La matemática no conoce HTTP, por lo que se prueba de forma aislada.
8. **Frontend sin framework**, servido por nginx que hace de proxy a ambas APIs: mismo origen,
   sin CORS y sin paso de build.

## Qué cambiaría para producción

- Usuarios reales con contraseñas hasheadas o un IdP (hoy hay un usuario por variables de entorno).
- JWT asimétrico (RS256/EdDSA), para que Node pueda verificar tokens pero no emitirlos.
- Secretos en Secret Manager y node-api privada con autenticación servicio a servicio.
- Rate limiting en login, trazas con request ID y CI con build de imágenes.
