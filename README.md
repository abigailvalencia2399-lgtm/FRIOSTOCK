# FRIOSTOCK
Aplicación web inicial para gestión de almacén de productos perecederos.

## Stack
- React + Vite
- Supabase Auth + PostgreSQL
- Vercel para despliegue

## Desarrollo
1. Instalar Node.js LTS.
2. Ejecutar `npm install`.
3. Crear `.env.local` a partir de `.env.example`.
4. Configurar `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` (clave publicable).
5. Ejecutar `npm run dev`.

## Vercel
Importar este repositorio como proyecto Vite y añadir las dos variables anteriores en Project Settings > Environment Variables.

No incluir nunca la clave `service_role` en el navegador ni en el repositorio.

## Estado
Primer prototipo conectado: autenticación, consulta de inventario, registro básico de productos, lotes, movimientos y temperaturas. Requiere completar y probar permisos, FEFO, flujo de autorización del supervisor, administración de cuentas, reportes, trazabilidad y controles antes de usarlo en producción.