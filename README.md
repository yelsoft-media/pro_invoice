# Pro Invoice

Aplicación web para gestionar facturas, clientes y contratistas desde el navegador. Incluye captura de firmas y generación de documentos PDF.

## Funcionalidades

- Crear y administrar facturas, clientes y contratistas.
- Capturar firmas de clientes y trabajadores mediante canvas.
- Descargar facturas en PDF con jsPDF.
- Configurar moneda, tasa de impuesto y condiciones de pago.
- Conservar los datos localmente con `localStorage`.

## Tecnologías

React 19, TypeScript, Vite 6, Tailwind CSS 4 y jsPDF.

## Puesta en marcha

Con Node.js y npm instalados:

```bash
git clone https://github.com/yelsoft-media/pro_invoice.git
cd pro_invoice
npm ci
npm run dev
```

Abre la URL indicada por Vite. El script de desarrollo utiliza el puerto 3000 y escucha en todas las interfaces de red.

## Comandos

| Comando | Función |
|---|---|
| `npm run dev` | Iniciar el servidor de desarrollo |
| `npm run build` | Generar la aplicación en `dist/` |
| `npm run preview` | Previsualizar la compilación |
| `npm run lint` | Comprobar tipos con TypeScript |

## Almacenamiento

La aplicación guarda la información en el navegador y origen donde se utiliza. No incluye envío de correo ni sincronización con un servidor. Borrar los datos del sitio, cambiar de navegador o utilizar otro origen puede dejar la información anterior fuera de acceso; conserva por separado los documentos que necesites.

## Organización

| Ruta | Contenido |
|---|---|
| `src/App.tsx` | Aplicación principal |
| `src/components/` | Formularios, listado, detalle, clientes y configuración |
| `src/types.ts` | Tipos de datos |
| `src/utils.ts` | Funciones auxiliares |
| `vite.config.ts` | Configuración de Vite |

## Publicación

Ejecuta `npm run build` y publica el contenido de `dist/` en un alojamiento estático. La persistencia seguirá siendo local a cada navegador.

## Mantenimiento

Proyecto mantenido por [Yelsoft Media](https://github.com/yelsoft-media).
