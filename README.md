# AgroAcopio — Plataforma de Gestión para Centro de Acopio Agropecuario

Plataforma integral de tres componentes conectada a un único servidor central **PocketBase**, diseñada para gestionar la recepción, pesaje, control de calidad, inventario perecedero (FIFO por vencimiento), despachos a puntos de venta y liquidación de pagos a productores de la cooperativa agropecuaria **AgroAcopio**.

---

## 1. Versiones y Datos Técnicos Obligatorios

| Componente | Tecnología / Detalle |
| :--- | :--- |
| **Sistema Operativo objetivo** | Windows 10 / Windows 11 (PowerShell o CMD) |
| **Backend (Servidor central)** | **PocketBase v0.40.6** (`pocketbase_0.40.6_windows_amd64.zip`) |
| **Panel Web (Personal del centro)** | **React 19.3.1 + Vite 6.4.6** (JavaScript ES6+) + SDK oficial `pocketbase` (`0.26.9`) |
| **Node.js / npm** | Compatible con **Node.js v26.13.1 LTS** (y Node 20+) en Windows |
| **App Móvil (Productores - Android)** | **Flutter 3.50.1 (canal stable)** — Dart SDK `>=3.3.0 <4.0.0` + SDK oficial `pocketbase` (`>=0.23.0 <1.0.0`) |
| **Build Android** | Gradle 9.5.0 · Android Gradle Plugin 9.3.1 · Kotlin 2.4.20 · **JDK 21** para ejecutar Gradle (el código compila con nivel Java 17) (mínimos exigidos por Flutter 3.50: Gradle 9.3.1, AGP 9.1.1, Kotlin 2.4.10) |
| **Application ID (Android)** | `com.agroacopio.mobile` |
| **Diseño (web y móvil)** | Paleta **rosa mate** (rosa palo `#F8E8EC`, frambuesa desaturado `#9C4A69`; modo oscuro en tonos vino), tipografía **Poppins** empaquetada, tarjetas redondeadas de 20–24 px y botones tipo píldora |
| **Pruebas** | Web: `npm test` (Node ≥ 21). Móvil: `flutter test` (también se ejecutan solas en GitHub Actions antes de compilar el APK) |

---

## 2. Estructura de Carpetas del Repositorio

```text
examen_final\
├── README.md                              # Guía completa paso a paso en Windows
├── .gitignore                             # Reglas globales de Git (conserva backend\pb_data\)
├── backend\                               # 1. Servidor Central PocketBase
│   ├── .gitignore                         # Ignora pocketbase.exe pero incluye pb_data\
│   ├── pb_migrations\                     # Esquema de colecciones, reglas API y semilla automática
│   │   ├── 1732838400_create_agroacopio_schema.js
│   │   └── 1732838401_seed_datos_prueba.js
│   ├── pb_hooks\                          # Garantías del servidor, máquina de estados, FIFO y pagos
│   │   ├── main.pb.js
│   │   └── reglas_centro.js
│   └── pb_data\                           # Base de datos SQLite con los datos de prueba ya cargados
│       ├── data.db
│       ├── auxiliary.db
│       └── storage\
├── web\                                   # 2. Panel Administrativo Web (React + Vite)
│   ├── .gitignore
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── public\fonts\                  # Fuente Poppins empaquetada (licencia OFL) — funciona sin internet
│   ├── tests\                         # npm test: contraste de la paleta y resumen del dashboard (node --test)
│   │   ├── fixtures\                  # Datos de prueba exportados de pb_data para capturas sin servidor
│   │   └── capturas.mjs               # Capturas Playwright del dashboard (claro, oscuro, 375 px)
│   └── src\
│       ├── main.jsx
│       ├── App.jsx
│       ├── styles\
│       │   └── theme.css                  # Paleta rosa mate + Modo Claro y Oscuro (:root / [data-theme="dark"])
│       ├── services\
│       │   └── pb.js                      # Cliente oficial PocketBase JS SDK
│       ├── utils\
│       │   └── calculos.js                # Fórmulas puras: peso neto, valor, vencimiento, existencia, saldo
│       └── components\
│           ├── DashboardView.jsx          # Visión de conjunto: tarjeta "Hola, equipo del centro", cifras por etapa y por vencer
│           ├── LotesView.jsx              # Recepción con/sin aviso, pesaje, control, aceptación/rechazo e historial
│           ├── InventarioDespachosView.jsx# Inventario FIFO por vencimiento, por vencer y registro de despachos
│           ├── ProductoresPagosView.jsx   # Registro de productores, cuentas, pagos e historial por productor
│           └── CatalogoView.jsx           # Productos, puntos de venta e historial por punto de venta
└── mobile\                                # 3. Aplicación Android para Productores (Flutter)
    ├── .gitignore
    ├── pubspec.yaml                       # Incluye la fuente Poppins (assets\fonts\)
    ├── analysis_options.yaml
    ├── assets\fonts\                     # Poppins (licencia OFL)
    ├── test\                              # flutter test: tema, resumen, saludo, ingreso y línea de tiempo
    ├── android\                           # Configuración nativa Android (Application ID: com.agroacopio.mobile)
    │   ├── build.gradle.kts
    │   ├── settings.gradle.kts
    │   ├── gradle.properties
    │   └── app\
    │       ├── build.gradle.kts
    │       └── src\main\
    │           ├── AndroidManifest.xml    # Permiso INTERNET y usesCleartextTraffic="true" para HTTP local
    │           └── kotlin\com\agroacopio\mobile\MainActivity.kt
    └── lib\
        ├── main.dart                      # Punto de entrada, ThemeMode claro/oscuro y carga de sesión
        ├── theme\
        │   └── app_theme.dart             # Paleta rosa mate (claro/oscuro), Poppins y colores de etapa
        ├── services\
        │   ├── pb_service.dart            # Cliente PocketBase Dart SDK + suscripciones SSE en tiempo real
        │   └── cache_service.dart         # Caché offline local con shared_preferences
        ├── utils\
        │   └── calculos.dart              # Fórmulas puras: peso neto, factor calidad, valor, vencimiento, saldo
        ├── widgets\
        │   ├── saludo_productor.dart      # Tarjeta "Hola, …" con cifras 2×2, botones y aviso sin conexión
        │   ├── ilustracion_geometrica.dart# Ilustración dibujada con CustomPainter (sin imágenes)
        │   └── linea_tiempo_etapas.dart   # Línea de tiempo por fecha y hora con marcador "ahora"
        └── screens\
            ├── acceso_screen.dart         # Ingreso con ilustración, código de productor y ajuste de URL del servidor
            ├── home_screen.dart           # Inicio con tarjeta de saludo desplazable y barra inferior redondeada
            ├── mis_lotes_tab.dart         # Lista densa filtrable por etapa + botón anunciar entrega
            ├── anunciar_lote_screen.dart  # Formulario de anuncio con hasta 3 fotos
            ├── detalle_lote_screen.dart   # Línea de tiempo de eventos, pesaje, valor, motivo rechazo y cancelación
            ├── mi_cuenta_tab.dart         # Acreditado, pagado, saldo pendiente e historial de pagos
            └── precios_tab.dart           # Precios vigentes y factores por calidad (A=100%, B=70%, C=40%)
```

---

## 3. Guía Paso a Paso para Levantar desde Cero en Windows

Sigue este orden exacto: **1. Servidor (PocketBase) → 2. Panel Web (React) → 3. App Móvil (Flutter)**.

### Paso 1: Levantar el Servidor Central (PocketBase en Windows)

1. Abre tu navegador y entra a **[https://pocketbase.io/docs/](https://pocketbase.io/docs/)** (o directamente a la página de descargas en GitHub Releases de PocketBase **v0.40.6**).
2. Descarga el archivo para Windows de 64 bits: **`pocketbase_0.40.6_windows_amd64.zip`**.
3. Haz clic derecho sobre el `.zip` descargado → **Extraer todo...** y copia únicamente el archivo **`pocketbase.exe`** dentro de la carpeta **`backend\`** de este repositorio (de modo que quede al mismo nivel que `pb_migrations\`, `pb_hooks\` y `pb_data\`).
4. Abre **PowerShell** o **Símbolo del sistema (CMD)** en Windows y entra a la carpeta `backend`:
   ```powershell
   cd C:\ruta\a\examen_final\backend
   ```
5. Ejecuta el servidor en Windows:
   - **Si vas a probar solo en tu PC (Web o celular conectado por cable USB con `adb reverse`)**:
     - En **CMD**:
       ```cmd
       pocketbase.exe serve
       ```
     - En **PowerShell** (PowerShell exige `.\` delante de ejecutables locales):
       ```powershell
       .\pocketbase.exe serve
       ```
   - **Si vas a conectar tu teléfono Android físico por la misma red Wi-Fi**:
     Escucha en todas las interfaces de red con `--http=0.0.0.0:8090`:
     ```powershell
     .\pocketbase.exe serve --http=0.0.0.0:8090
     ```
     *(Si Windows Defender Firewall muestra una ventana emergente, marca **Redes privadas** y pulsa **Permitir acceso**).*
6. **Abrir el Panel de Administración de PocketBase y crear la cuenta Superusuario (Admin)**:
   - Con `pocketbase.exe` corriendo, abre en tu navegador:
     **http://127.0.0.1:8090/_/**
   - Si es la primera vez que creas el administrador (o usando el enlace que imprime la consola de `pocketbase.exe` al iniciar), ingresa un correo (por ejemplo `admin@agroacopio.local`) y una contraseña de al menos 10 caracteres (por ejemplo `AgroAcopio2026!`).
   - Alternativamente, puedes crear o actualizar el administrador desde otra ventana de PowerShell en `backend\` ejecutando:
     ```powershell
     .\pocketbase.exe superuser upsert admin@agroacopio.local AgroAcopio2026!
     ```
   - Al entrar a **http://127.0.0.1:8090/_/** verás todas las colecciones (`productores`, `productos`, `puntos_venta`, `lotes`, `despachos`, `pagos`, `eventos`) con los **datos de prueba ya cargados** desde `backend\pb_data\`.
   - **Nota sobre la API REST**: las aplicaciones web y móvil se conectan a `http://127.0.0.1:8090` (sin `/_/`), sin requerir inicio de sesión.

7. **Datos de prueba siempre "desde hoy"** (Sección 10):
   - `backend\pb_data\` ya trae los datos cargados, pero sus fechas se calcularon el día en que se generó `data.db`. Para que nunca aparezcan vencidos ni con anuncios en el pasado, el hook `onServe` de `pb_hooks\main.pb.js` revisa al arrancar si los datos de prueba siguen **intactos** (12 lotes en su etapa original, 5 despachos, 4 pagos, 37 eventos). Si es así, mueve **todas** sus fechas los mismos días hasta hoy. Verás en la consola un mensaje como:
     ```text
     [AgroAcopio] Datos de prueba intactos: fechas desplazadas +3 days para que sean relativas a hoy (2026-12-02).
     ```
   - En cuanto alguien trabaja con el sistema (crea, avanza, despacha o paga), los datos pasan a ser reales y **ya no se tocan**.
   - Si quieres reiniciar los datos de prueba desde cero, cierra `pocketbase.exe`, borra la carpeta `backend\pb_data\` y vuelve a ejecutar `.\pocketbase.exe serve`. Las migraciones recrean el esquema y la semilla con fechas de hoy; después crea de nuevo el superusuario.
     ```powershell
     Remove-Item -Recurse -Force .\pb_data
     .\pocketbase.exe serve
     ```

---

### Paso 2: Levantar el Panel Web (React + Vite en Windows)

> **Deja la ventana de `pocketbase.exe serve` abierta** y abre una **segunda terminal** de PowerShell o CMD.

1. Entra a la carpeta `web`:
   ```powershell
   cd C:\ruta\a\examen_final\web
   ```
2. **Solución de errores comunes de Node.js / npm en Windows (antes de instalar)**:
   - **Error de PowerShell `No se puede cargar el archivo ...\npm.ps1 porque la ejecución de scripts está deshabilitada en este sistema`**:
     Ejecuta una sola vez en PowerShell:
     ```powershell
     Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
     ```
     *(O bien utiliza siempre `npm.cmd` en lugar de `npm`, por ejemplo: `npm.cmd install` y `npm.cmd run dev`).*
   - **Error de red `EAI_AGAIN` o fallo de resolución de registro npm**:
     Restaura el registro oficial de npm ejecutando:
     ```powershell
     npm config set registry https://registry.npmjs.org/
     ```
3. Instala las dependencias del proyecto web:
   ```powershell
   npm install
   ```
4. Inicia el servidor de desarrollo de Vite:
   ```powershell
   npm run dev
   ```
5. Abre en tu navegador la dirección que muestra la consola (por defecto **http://localhost:5173**).
   El panel se conecta automáticamente a `http://127.0.0.1:8090` (puedes personalizarlo con la variable `VITE_PB_URL` si lo deseas) y recibe cambios en vivo sin recargar.

---

### Paso 3: Levantar la Aplicación Móvil (Flutter en Windows y Teléfono Android Físico)

#### 3.1. Preparar la conexión entre el teléfono Android físico y `pocketbase.exe` en tu PC Windows

Tienes **dos formas** de que el celular vea el servidor `pocketbase.exe` de tu PC:

- **Opción A — Por la misma red Wi-Fi (sin cables después de instalar)**:
  1. Asegúrate de haber iniciado PocketBase con `.\pocketbase.exe serve --http=0.0.0.0:8090`.
  2. En tu PC Windows abre PowerShell y averigua tu dirección IPv4 local:
     ```powershell
     ipconfig
     ```
     Busca el adaptador **Adaptador de LAN inalámbrica Wi-Fi → Dirección IPv4** (por ejemplo `192.168.1.45`).
  3. En la pantalla de ingreso de la app móvil AgroAcopio, pulsa **"Configurar servidor"** y escribe `http://192.168.1.45:8090`.

- **Opción B — Por cable USB usando `adb reverse` (no depende del Wi-Fi ni del Firewall)**:
  1. Con el teléfono conectado por USB y la **Depuración por USB** activa, ejecuta en PowerShell:
     ```powershell
     adb reverse tcp:8090 tcp:8090
     ```
  2. En la app móvil deja la URL del servidor como `http://127.0.0.1:8090`.

#### 3.2. Ejecutar en modo desarrollo desde Visual Studio Code / PowerShell

1. Abre una nueva terminal en `mobile\`:
   ```powershell
   cd C:\ruta\a\examen_final\mobile
   flutter pub get
   ```
2. Conecta tu teléfono Android por cable USB (con **Opciones de desarrollador → Depuración por USB** activada) y verifica que aparezca:
   ```powershell
   flutter devices
   ```
3. Ejecuta la aplicación directamente en tu celular:
   ```powershell
   flutter run
   ```
4. Ingresa con cualquiera de los **códigos de productor** de prueba:
   - `PROD-0001` — Mateo Quispe Condori *(lotes aceptados, saldo cero)*
   - `PROD-0002` — Lucía Mamani Vargas *(lotes aceptados y anunciados, saldo pendiente)*
   - `PROD-0003` — Carlos Rojas Flores *(lote aceptado calidad C, saldo pendiente)*
   - `PROD-0004` — Elena Guzmán Pérez *(lote aceptado, lote en control y lote rechazado con motivo)*
   - `PROD-0005` — Roberto Torrez Aguilar *(lotes recibidos, anunciados para probar cancelación y cancelado)*
   - `PROD-0006` — Sofía Mendoza Chávez *(productora registrada sin lotes aún)*

---

## 4. Cómo Generar e Instalar el APK Release en tu Teléfono Android Físico

### 4.1. Generar el archivo APK Release en Windows

1. Abre PowerShell o CMD en la carpeta `mobile\`:
   ```powershell
   cd C:\ruta\a\examen_final\mobile
   ```
2. Descarga dependencias y compila el APK de producción:
   ```powershell
   flutter pub get
   flutter build apk --release
   ```
3. Al finalizar la compilación, el archivo instalable queda generado exactamente en la ruta:
   ```text
   mobile\build\app\outputs\flutter-apk\app-release.apk
   ```

### 4.2. Instalar el APK en tu Teléfono Android Físico

#### Opción 1 — Instalación manual copiando el archivo `.apk` al celular:
1. **Transferir el archivo**:
   - Conecta tu celular Android a la PC con cable USB, desliza la barra de notificaciones del teléfono, toca **"Cargando este dispositivo por USB"** y cámbialo a **"Transferencia de archivos / Android Auto (MTP)"**.
   - Abre el **Explorador de archivos de Windows**, copia `mobile\build\app\outputs\flutter-apk\app-release.apk` y pégalo en la carpeta **`Descargas` (`Download`)** de tu teléfono *(o envíatelo por WhatsApp / Telegram / Google Drive)*.
2. **Habilitar la instalación de aplicaciones de origen desconocido**:
   - En el teléfono abre la aplicación **Archivos** (o **Mis Archivos**), entra a **Descargas** y toca **`app-release.apk`**.
   - Android mostrará el aviso: *"Por motivos de seguridad, tu teléfono no puede instalar aplicaciones desconocidas de esta fuente"*.
   - Toca **Configuración** en ese aviso y activa el interruptor **"Permitir desde esta fuente"** (en Android 8 o superior se otorga por aplicación; en Android 7 o anterior ve a **Ajustes → Seguridad → Orígenes desconocidos** y actívalo).
3. Regresa atrás, pulsa **Instalar** y, si Google Play Protect pregunta *"¿Enviar app para analizar?"* o *"App bloqueada por no reconocer al desarrollador"*, toca **"Más detalles" → "Instalar de todas formas"**.
4. Pulsa **Abrir** (la app aparecerá como **AgroAcopio** en tu cajón de aplicaciones).

#### Opción 2 — Instalación directa por cable USB con Flutter / ADB:
Con el teléfono conectado por USB y Depuración USB activa, ejecuta en `mobile\`:
```powershell
flutter install --release
```

---

### 4.3. APK automático en GitHub (sin instalar nada)

Cada `git push` a `main` ejecuta el workflow `.github\workflows\build-apk.yml`: instala Java 21 y Flutter 3.50.1, corre `flutter test` y compila el APK release.
1. En tu repositorio entra a la pestaña **Actions** y abre la última ejecución de **"Compilar APK"** con ✅.
2. En **Artifacts** descarga **`agroacopio-app-release`** (un `.zip` con `app-release.apk`).
3. Instálalo en el teléfono como se explica en 4.2.

> Para compilar en tu propia PC con Flutter 3.50 necesitas **JDK 21** (`winget install --id Microsoft.OpenJDK.21 -e`).

---

## 5. Limitación de Seguridad Documentada (Ausencia de Autenticación)

Por requisito expreso de diseño del sistema, **no existe autenticación, cuentas de usuario, contraseñas ni roles** en ninguna de las tres piezas:
- El servidor PocketBase no puede distinguir criptográficamente si una petición HTTP proviene del panel web del personal del centro o de la app móvil de un productor (o de una herramienta externa como `curl` o Postman).
- En consecuencia, cualquier persona con acceso de red a la dirección del servidor que conozca o adivine el código de otro productor (`PROD-XXXX`) puede consultar sus lotes, pagos y saldo, y una petición HTTP construida manualmente contra la API podría registrar pesajes, avanzar etapas de un lote, registrar despachos o emitir pagos haciéndose pasar por personal del centro (aunque siempre sujeta a todas las validaciones del servidor: orden de etapas, FIFO, existencias, topes de saldo e inmutabilidad).
- El código de productor actúa únicamente como identificador operativo y barrera mínima de comodidad, **no como medida de seguridad fuerte**.
- **Cómo cerrarla en producción**: incorporar colecciones de autenticación (`auth`) con tokens firmados (JWT) en PocketBase y **control de acceso basado en roles (RBAC)** en las reglas de API y hooks (`@request.auth.rol = 'operador'`, `'calidad'`, `'almacen'`, `'caja'` para operaciones del centro, y `@request.auth.id = productor` para restringir a cada productor exclusivamente a la lectura de sus propios registros y al anuncio/cancelación de sus propios lotes).

---

## 6. Guía Rápida de Equivalencias para Programadores Java

Si vienes de programar en **Java**, esta tabla te permite leer todo el código del repositorio de inmediato:

| Concepto en Java | Equivalente en JavaScript / React (`web\`) | Equivalente en Dart / Flutter (`mobile\`) |
| :--- | :--- | :--- |
| `final Tipo x = ...;` | `const x = ...;` | `final x = ...;` |
| `Tipo x = ...;` (mutable) | `let x = ...;` | `var x = ...;` o `String x = ...;` |
| `Optional<String>` / `@Nullable` | Valor que puede ser `null` o `undefined` | `String?` (nullable verificado por compilador) |
| Expresión lambda `(a) -> a * 2` | `(a) => a * 2` | `(a) => a * 2` |
| `CompletableFuture<T>` | `Promise` con `async / await` | `Future<T>` con `async / await` |
| `public static void main(...)` | `web\src\main.jsx` (`createRoot(...).render(<App />)`) | `mobile\lib\main.dart` (`void main() => runApp(...)`) |
| `JPanel` + `repaint()` automático | Componente funcional React + `useState(...)` | `StatefulWidget` + `setState(() { ... })` |
| `java.util.prefs.Preferences` | `window.localStorage` | Paquete `shared_preferences` |
| `@Transactional` + `@PrePersist` (Spring) | `e.app.runInTransaction((txApp) => { ... })` en `pb_hooks\main.pb.js` | *(Ejecutado en el servidor PocketBase)* |


---

## 7. Subir el Repositorio a GitHub con Historial de Commits (Windows)

El enunciado exige **un único repositorio** con `backend\`, `web\` y `mobile\`, un historial de commits que refleje el avance y **ningún `.zip` ni `.rar`**. Desde PowerShell, en la carpeta raíz `examen_final\`:

1. Crea un repositorio **vacío** en https://github.com/new (sin README ni .gitignore).
2. Inicializa Git y haz commits por etapas, no uno solo:
   ```powershell
   git init
   git branch -M main
   git add README.md .gitignore
   git commit -m "Estructura inicial y README"
   git add backend
   git commit -m "Backend: esquema, reglas de API, hooks y datos de prueba"
   git add web
   git commit -m "Panel web React + Vite"
   git add mobile
   git commit -m "App movil Flutter para productores"
   ```
3. Conecta y sube (reemplaza `TU_USUARIO`):
   ```powershell
   git remote add origin https://github.com/TU_USUARIO/examen_final.git
   git push -u origin main
   ```
4. Comprueba en GitHub que `backend\pb_data\data.db` **sí** se subió y que **no** aparecen `node_modules\`, `build\` ni `.dart_tool\`.

> El APK (`app-release.apk`) no se sube al repositorio, porque `build\` está ignorado. Si te piden entregarlo, adjúntalo en un **Release** de GitHub (pestaña *Releases → Draft a new release → arrastrar el .apk*).

---

## 8. Checklist de Verificación contra el Enunciado

| # | Requisito | Dónde se cumple |
| :--- | :--- | :--- |
| 0 | Comandos y rutas para Windows (`pocketbase.exe`, PowerShell/CMD, `npm.cmd`, `Set-ExecutionPolicy`, `EAI_AGAIN`) | README secciones 3 y 4 |
| 0 | Explicaciones para programador Java | Comentarios "EXPLICACIÓN PARA PROGRAMADORES JAVA" en cada archivo + sección 6 |
| 1 | Tres piezas que solo se comunican vía el servidor, sin autenticación | `backend\`, `web\`, `mobile\`; reglas de API públicas + hooks |
| 2 | PocketBase con `pb_migrations\`, `pb_hooks\` y `pb_data\` versionado | `backend\` + `backend\.gitignore` |
| 2 | React + Vite + SDK `pocketbase`, sin librerías extra | `web\package.json` (solo react, react-dom, pocketbase) |
| 2 | Flutter + SDK `pocketbase` Dart, Application ID | `mobile\pubspec.yaml`, `android\app\build.gradle.kts`, sección 1 |
| 3 | Paleta rosa mate (pastel sobrio, frambuesa desaturado), Poppins, modo claro/oscuro guardado; contraste ≥ 4.5:1 verificado por pruebas | `web\src\styles\theme.css` (`:root` / `[data-theme="dark"]`, localStorage); `mobile\lib\theme\app_theme.dart` + `main.dart` (`ThemeMode`), preferencia guardada en `cache_service.dart` (shared_preferences) |
| 3 | Móvil compacto: `ListView.builder` / `SliverList`, padding 8–12 px | `mis_lotes_tab.dart` (`ListView.builder`), `mi_cuenta_tab.dart` (`CustomScrollView` + `SliverList`), `precios_tab.dart` |
| 4 | Colecciones y campos con nombres exactos | `pb_migrations\1732838400_create_agroacopio_schema.js` |
| 5 | Máquina de estados (solo las 5 transiciones; estados finales inmóviles) | `main.pb.js` → `transicionesPermitidas` |
| 6.1 | Ninguna petición se salta etapas | `onRecordUpdateRequest` de `lotes` |
| 6.2 | Eventos escritos por el servidor en la misma transacción; API bloqueada | `registrarEventoServidor` + `createRule/updateRule/deleteRule = null` + hooks que lanzan `ForbiddenError` |
| 6.3 | Existencias con despachos simultáneos | Bloqueo SQLite por producto + `calcularExistenciaLote` dentro de la transacción |
| 6.4 | FIFO por vencimiento y no despachar vencidos | Hook de `despachos` (regla 2 y regla 4) |
| 6.5 | Pagos ≤ saldo, simultáneos, inmutables | Bloqueo por productor + `calcularCuentaProductor`; `updateRule/deleteRule = null` |
| 6.6 | Pesos, calidad y precio congelados | `verificarPesajeCongelado` y transición `en_control → aceptado` |
| 6.7 | Códigos `PROD-XXXX` / `LOTE-XXXX` generados por el servidor, no fijables | `generarSiguienteCodigo` + validaciones de `codigo` |
| 6.8 | Coherencia entre pantallas | Ningún valor calculado se guarda; tiempo real en web y móvil |
| 7 | Fórmulas (peso neto, factor A/B/C, valor, vencimiento, existencia, saldo) | `reglas_centro.js`, `web\src\utils\calculos.js`, `mobile\lib\utils\calculos.dart` (mismas fórmulas) |
| 7 | Teléfono único de 8 dígitos | Patrón + índice único + hook |
| 7 | No borrar historial ni registros con asociaciones | Hooks `onRecordDeleteRequest` |
| 8 | Funciones del panel web (registro, catálogo, lotes, pesaje, control, inventario FIFO, despachos, cuentas, pagos, historiales, dashboard, tiempo real) | `web\src\components\*.jsx`, `App.jsx` (`subscribe`) |
| 9 | Funciones de la app (código guardado, anunciar con 3 fotos, lista filtrable, detalle con línea de tiempo, cancelar, cuenta, precios, tiempo real, modo sin conexión con aviso y acciones deshabilitadas) | `mobile\lib\screens\*.dart`, `cache_service.dart`, `pb_service.dart` |
| 10 | Datos de prueba completos y relativos a hoy | `1732838401_seed_datos_prueba.js` + ajuste automático `onServe` (Paso 1, punto 7) |
| 11 | README, `.gitignore` por carpeta, APK release con instrucciones | Este README (secciones 3, 4 y 7) |
