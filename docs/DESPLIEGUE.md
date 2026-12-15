# Despliegue del portfolio

## Vercel

La web se publica en **https://adrianmartinezmedina.dev/** desde el proyecto `portfolio` del equipo `amm-devs` en
Vercel (plan Pro), igual que el resto de proyectos (cada uno en un subdominio de `adrianmartinezmedina.dev`).

- Solo despliega `master` (`vercel.json` → `git.deploymentEnabled`): sin vistas previas por rama.
- Build: `npm test && npm run build`; si un test falla, no se publica. Salida estática en `dist/` (no consume funciones).
- Dominios del proyecto: `adrianmartinezmedina.dev` (principal) y `www.adrianmartinezmedina.dev` (redirige a la raíz).
  El DNS lo gestiona Vercel (nameservers `ns1/ns2.vercel-dns.com`).
- Cabeceras de seguridad y caché inmutable de `/assets/*` en `vercel.json`.

Hasta la versión 1.0.21 la web se servía desde GitHub Pages; se movió a Vercel para tener todos los proyectos en el
mismo sitio y poder hacer privado el repositorio del código (Pages exige repositorio público en el plan gratuito).

## Configuración

- `base: '/'` en `vite.config.ts`: la web vive en la raíz del dominio.
- Dominio comprado en **Vercel** (equipo `amm-devs`), que gestiona su DNS. La raíz y `www` están asignadas al
  proyecto `portfolio`; cada demo tiene su subdominio en su propio proyecto (p. ej. `legato.adrianmartinezmedina.dev`).
- No hay variables de entorno ni secretos: es una web estática.
- `__BUILD_DATE__` (mes de la build) se inyecta al compilar y aparece en el pie.

## Probar la build en local

```bash
npm run build
npm run preview   # http://localhost:4173/
```

## Capturas de los proyectos

Las capturas de `public/projects/` se toman de las demos publicadas (1280 px de ancho; las de página completa
pueden ser muy altas, porque la tarjeta destacada las recorre al pasar el ratón). Al sustituir una, conviene mantener
el nombre de archivo para no tener que tocar `src/data/projects.ts`; los tests comprueban que cada captura citada
existe.
