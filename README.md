# System Stock

Aplicacion de escritorio Electron + React + Vite para gestion de inventario, compras, ventas, clientes, proveedores, usuarios, configuracion del negocio y emision de comprobantes PDF.

## Requisitos

- Node.js 20+
- Acceso a la base MongoDB Atlas configurada en `.env`

## Configuracion

El archivo `.env` debe contener:

```env
MONGO_URI=mongodb+srv://USUARIO:CLAVE@HOST/NOMBRE_DB
```

En este entorno ya esta configurado localmente con la base `negocio-1`.

En modo instalable, la app no empaqueta `.env`. La configuracion se lee desde `%APPDATA%/system-stock/.env` o desde la ruta indicada en `SYSTEM_STOCK_ENV_FILE`.

## Usuarios

El login usa `username` + `password`.

Los usuarios los podes crear directamente en MongoDB en la coleccion `users`. El campo `passwordHash` debe ser un hash bcrypt.

Para generar el hash:

```bash
npm run hash-password -- TuContrasena
```

Ejemplo de documento:

```json
{
  "username": "admin",
  "name": "Administrador",
  "passwordHash": "$2a$10$...",
  "role": "admin",
  "permissions": {
    "dashboard": true,
    "products": true,
    "categories": true,
    "purchases": true,
    "sales": true,
    "invoices": true,
    "clients": true,
    "suppliers": true,
    "users": true,
    "settings": true
  },
  "active": true
}
```

Roles soportados:

- `owner`: acceso total, puede crear/editar usuarios `owner`, `admin` y `employee`.
- `admin`: acceso total, pero no puede administrar usuarios `owner`.
- `employee`: acceso solo a los paneles marcados en `permissions`.

Desde el panel **Usuarios** el dueño o administrador puede marcar qué paneles puede abrir cada empleado. Si un empleado no tiene permiso para el primer panel del sistema, al iniciar sesión se lo redirige automáticamente al primer panel habilitado.

## Inhabilitacion por mensualidad

Se controla directamente en MongoDB desde la coleccion `businesssettings`.

Campos:

```json
{
  "subscriptionLocked": true,
  "subscriptionLockMessage": "Servicio suspendido por falta de pago. Contacte al proveedor."
}
```

Con `subscriptionLocked: true` el login queda bloqueado y cualquier sesion activa se cierra cuando intente usar el sistema.

## Scripts

```bash
npm install
npm run seed
npm run hash-password -- TuContrasena
npm run dev
npm run smoke:business
npm run build
npm run electron:build
```

## Validacion automatizada

`npm run smoke:business` ejecuta una prueba headless end-to-end contra una base `negocio-1-smoke` derivada de `MONGO_URI`, cubriendo:

- bootstrap de configuracion
- login con `username/password`
- login admin y login de subusuario
- creacion de categoria, proveedor, cliente y producto
- compra con incremento de stock
- venta con validacion de stock e impuestos
- generacion de PDF
- anulacion de venta y restauracion de stock
- estadisticas de dashboard

La base `negocio-1-smoke` se limpia al inicio y al final del smoke.

## Build instalable

`npm run electron:build` genera:

- `dist-electron/win-unpacked/System Stock.exe`
- `dist-electron/System Stock Setup 1.0.0.exe`

## Notas

- No subir `.env` cuando luego inicialicen Git.
- Si el entorno define `ELECTRON_RUN_AS_NODE=1`, `npm run dev` sigue funcionando porque `scripts/run-electron.js` limpia esa variable antes de lanzar Electron.
- El build actual usa el icono default de Electron porque no existe `public/icon.ico`.
"# carniceria-pato" 
