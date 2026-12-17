# 🏘️ Junta de Vecinos Zaror — App de arriendos y transparencia financiera

Aplicación móvil Android (Kotlin + Jetpack Compose) conectada a **3 microservicios Spring Boot** y a una **API externa** (mindicador.cl).
Proyecto de la asignatura **DSY1105 Desarrollo de Aplicaciones Móviles** (DUOC UC) — Evaluación Parcial 4.

> Repositorio **frontend** (app Android). El backend se entrega por separado.

## 1. Nombre del proyecto
**Junta de Vecinos Zaror** (`com.example.androidexample`) — gestión de reservas de la sede vecinal, ingresos/gastos y transparencia.

## 2. Integrantes
| Integrante | Rol |
|---|---|
| Matias Letelier | Desarrollo completo: app móvil, microservicios, pruebas unitarias, firma del APK y documentación |

Proyecto desarrollado de forma **individual**. Todos los commits del repositorio y las tareas del tablero de Trello corresponden a un único integrante.

Planificación en Trello: _[pegar enlace del tablero]_

## 3. Funcionalidades
| Perfil | Qué puede hacer |
|---|---|
| **Todos** | Registro (crea cuentas de Vecino) e inicio de sesión contra el microservicio (clave con BCrypt), ver Transparencia (ingresos, gastos, saldo, buscador y filtros), ver indicadores económicos (UF, dólar, euro) |
| **Vecino** | Solicitar reserva de la sede (formulario validado), ver *Mis reservas* por estado, **cancelar** solicitudes pendientes |
| **Secretaría** | Ver todas las reservas, **aprobar / rechazar** (no permite dos aprobadas el mismo día) y notificación local |
| **Tesorería** | Registrar movimientos con foto de la boleta (cámara), **editar** y **eliminar** movimientos |

CRUD completo contra los microservicios: **C**rear (reserva/movimiento) · **R**eer (listas) · **U**pdate (aprobar/rechazar, editar movimiento) · **D**elete (cancelar reserva, eliminar movimiento).

### Usuarios de prueba
El `usuarios-service` crea estas cuentas automáticamente la primera vez que arranca, con IDs fijos 1, 2 y 3 (clave de todas: `Junta1234`):

| Perfil | Correo |
|---|---|
| Vecino | `vecino@junta.cl` |
| Secretaría | `secretaria@junta.cl` |
| Tesorería | `tesoreria@junta.cl` |

También se pueden crear cuentas nuevas desde *Crear cuenta*, que siempre tienen perfil Vecino. Secretaría y Tesorería existen solo como cuentas de prueba.

### Arquitectura
```
App Android (Compose + ViewModel + Retrofit)
   ├── usuarios-service  :8083 .... Spring Boot + JPA + H2  (api/usuarios) — registro y login con BCrypt
   ├── reservas-service  :8081 .... Spring Boot + JPA + H2  (api/reservas)
   ├── finanzas-service  :8082 .... Spring Boot + JPA + H2  (api/movimientos)
   └── mindicador.cl (HTTPS) ...... API externa: UF, dólar, euro
```

### API externa — `https://mindicador.cl/api`
| Método | Ruta | Uso en la app |
|---|---|---|
| GET | `/api` | UF, dólar y euro; se muestran en *Transparencia* y se calcula el saldo aproximado en dólares |

> `10.0.2.2` es el localhost del PC visto desde el emulador. Con celular físico, cambiar `HOST` en
> `app/src/main/java/com/example/androidexample/data/Remote/ApiConfig.kt` por la IP del PC.

## 5. Pasos para ejecutar

**Requisitos:** JDK 17, Android Studio y emulador o celular.

1. Levantar primero el **backend** (ver el README de su repositorio).
2. Revisar `HOST` en `app/src/main/java/com/example/androidexample/data/Remote/ApiConfig.kt`: `10.0.2.2` para emulador, o la IP del PC para celular físico.
3. Abrir esta carpeta en Android Studio → *Sync Gradle* → ejecutar.
4. Iniciar sesión con las cuentas de prueba.

### Pruebas unitarias
```bash
./gradlew testDebugUnitTest
```
Con cobertura: en Android Studio, clic derecho en `app/src/test` → **Run Tests with Coverage**.  
Herramientas: JUnit 4 + MockK + kotlinx-coroutines-test. Cubren ViewModels (Auth, Reserva, Finanzas, Indicadores), repositorios, validadores, hasher de claves y manejo de errores de red.

### Generar el APK firmado
```bash
./gradlew assembleRelease
# → app/build/outputs/apk/release/app-release.apk
```
La firma está configurada en `app/build.gradle.kts` (`signingConfigs.release`) con el keystore `keystore/junta-release.jks`  
(alias `junta`). Para regenerarlo:
```bash
keytool -genkeypair -v -keystore keystore/junta-release.jks -alias junta -keyalg RSA -keysize 2048 -validity 10000
```
Verificar la firma: `apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk`

## 6. Captura del APK firmado y .jks
_[Insertar aquí capturas: (1) carpeta `app/build/outputs/apk/release/` con `app-release.apk`, (2) carpeta `keystore/` con `junta-release.jks`, (3) resultado de `apksigner verify`]_

El APK firmado también queda en la carpeta `apk/` del repositorio.

## Estructura del repositorio
```
├── app/                      # App Android (Kotlin + Compose)
├── keystore/junta-release.jks
├── apk/                      # APK firmado
└── README.md
```
