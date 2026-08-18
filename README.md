# Colección Postman — pruebas end-to-end del banco

Colección que recorre el ecosistema completo de punta a punta: login, alta de
cliente, apertura de cuentas, crédito, tarjeta, movimientos, transferencia,
monedero Yanki, reportes y cierre de sesión.

**45 peticiones en 10 carpetas, con 85 comprobaciones automáticas.**

## Archivos

| Archivo | Qué es |
|---|---|
| `banco-e2e.postman_collection.json` | La colección |
| `banco-local.postman_environment.json` | Entorno local (Docker) |

## Cómo se ejecuta

### Desde Postman

1. *Import* → arrastra los dos archivos.
2. Selecciona el entorno **Banco — local (Docker)** arriba a la derecha.
3. Botón derecho sobre la colección → **Run collection** → *Run*.

> **Ejecuta la colección entera, no peticiones sueltas.** Cada petición encadena
> la siguiente por variables: el login guarda el token, el alta de cliente guarda
> su `id`, la apertura de cuenta guarda el número de cuenta. Una petición
> aislada falla porque le falta la variable que produce la anterior.

### Desde la línea de comandos

```powershell
.\scripts\run-e2e.ps1
```

Levanta el ecosistema, espera a que los 13 contenedores estén sanos y ejecuta la
colección con Newman. Si ya está todo arriba:

```powershell
.\scripts\run-e2e.ps1 -SkipDeploy
```

Y para partir de bases vacías (borra los volúmenes de Mongo):

```powershell
.\scripts\run-e2e.ps1 -Reset
```

## Qué prueba, carpeta por carpeta

| Carpeta | Qué demuestra |
|---|---|
| **00 · Salud** | El gateway responde y el Config Server entrega `banco-rules` |
| **01 · Autenticación** | Registro, login, refresh, logout y las dos pruebas de seguridad |
| **02 · Clientes** | RN-02 documento único, RN-03 VIP solo en personal, RN-04 titulares |
| **03 · Cuentas** | RN-10 una por tipo, RN-11 empresarial sin ahorro, RN-16/17 comisiones |
| **04 · Movimientos** | Depósito, retiro, RN-19 saldo nunca negativo, paginación |
| **05 · Créditos y tarjetas** | RN-40 un crédito personal, RN-42 cronograma, RN-62 línea, RN-76 enmascarado |
| **06 · Transferencias** | RN-82 origen ≠ destino, RN-84 el doble asiento llega al destino |
| **07 · Yanki** | RN-90 monedero sin ser cliente, RN-93 destino inexistente |
| **08 · Idempotencia** | RN-29 reenviar la misma llave **no duplica** el depósito |
| **09 · Reportes** | RN-100 promedio diario, RN-103 resumen consolidado tolerante a fallos |

## Las tres pruebas que más valen

**Falsificación de identidad** (carpeta 01). Manda
`X-User-Roles: ROLE_ADMIN` a un endpoint protegido. Debe responder **401**. Si
alguna vez devuelve 200, el gateway dejó de borrar las cabeceras entrantes y
cualquiera puede ser administrador mandando una cabecera. Es el fallo de
seguridad más caro de este diseño.

**Idempotencia real** (carpeta 08). Reenvía el depósito con la **misma**
`Idempotency-Key` y comprueba dos cosas: que devuelve el `id` del movimiento
original y que el saldo sigue igual. Es lo que evita que el reintento de un
móvil con mala cobertura duplique el dinero.

**El doble asiento completo** (carpeta 06). Tras la transferencia, consulta el
saldo de la cuenta **destino**. Si el débito se aplicó y el abono no, el dinero
desapareció y solo se ve mirando el otro lado.

## Detalles de implementación

**`runId`**: se genera una vez por ejecución y se mete en documentos, correos y
celulares. Sin él, la segunda vez que corres la colección chocarías con el
documento ya registrado (RN-02) y todo fallaría con 409.

**Comprobaciones globales**: hay dos tests a nivel de colección que corren en
*toda* petición — que la respuesta trae `X-Correlation-Id`, y que cualquier
error sigue el formato `ApiError` con un código `BNK-XXXX`. Así no hace falta
repetirlos en cada petición.

**Todo pasa por el gateway** (`:8080`), no por los puertos directos de cada
servicio. A propósito: así la colección prueba también el routing, el filtro JWT
y la propagación de cabeceras.

## Si algo falla

```powershell
# Estado de los contenedores
wsl -d Ubuntu-20.04 bash -lc "cd /mnt/c/Users/Anthony/Documents/MICHELL && docker compose ps"

# Logs del servicio que respondió mal
wsl -d Ubuntu-20.04 bash -lc "cd /mnt/c/Users/Anthony/Documents/MICHELL && docker compose logs --tail=50 banco-account"
```

| Síntoma | Causa habitual |
|---|---|
| Todo da 401 | El `JWT_SECRET` del gateway no coincide con el de auth-service |
| Todo da 503 | El servicio no se registró en Eureka; míralo en http://localhost:8761 |
| 409 en el alta de cliente | Ejecución repetida sin `runId` nuevo; reinicia el Runner |
| Connection refused | El ecosistema no está levantado; ejecuta `run-e2e.ps1` sin `-SkipDeploy` |
