# Aetheria

[English](README.md) | [اردو](README.ur.md) | [हिन्दी](README.hi.md) | [العربية](README.ar.md) | **Español**

<img src="public/logo-animated.svg" alt="Aetheria logo" width="120">

[![CI](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml/badge.svg)](https://github.com/Abudora-0/Aetheria/actions/workflows/ci.yml)

Programación y analítica de redes sociales para creadores de contenido. Escribe una publicación una vez, prográmala para cada red, deja que se publique a su hora y descubre qué horas te funcionan mejor.

**Demo:** https://aetheriia.vercel.app (entra con `demo@aetheria.app` y `aurora`)

## Funciones

- Un editor con vista previa en directo por red, contadores de caracteres y resaltado de etiquetas
- Un reloj de 24 horas y una vista semanal donde puedes arrastrar publicaciones a otro día
- Horas de publicación sugeridas a partir de tu propio historial de interacción
- Cola de próximas publicaciones con cuenta atrás, reintento y cancelación
- Analítica: crecimiento de impresiones con media de 7 días, interacción por red, mapa de calor de 7 por 24, puntuación de constancia y exportación CSV
- Conexiones OAuth por red, con tokens cifrados con AES-256-GCM y renovados antes de caducar
- Pago con Stripe, portal de cliente y webhooks, con una vía simulada para la demo

Funciona sin configuración. Sin variables de entorno arranca en modo demo con 90 días de datos. Al añadir credenciales de MongoDB, Stripe, Cloudinary o de una red social, esa parte pasa a ser real.

## Hecho con

Next.js 16, React 19, TypeScript, Tailwind CSS 4, MongoDB con Mongoose, Framer Motion, d3-scale y d3-shape, jose, bcryptjs, Stripe y Cloudinary, alojado en Vercel.

## Ejecutarlo en local

```bash
git clone https://github.com/Abudora-0/Aetheria.git
cd Aetheria
npm install
cp .env.example .env.local   # optional, everything works without it
npm run dev
```

Abre http://localhost:3000.

## Más documentación (en inglés)

- [Arquitectura y consultas de analítica](docs/ARCHITECTURE.md)
- [Despliegue, variables de entorno y scripts](docs/DEPLOYMENT.md)

## Hoja de ruta

Hilos y carruseles, espacios de trabajo en equipo con roles, webhooks salientes y más redes (Mastodon, Bluesky, Threads, comunidad de YouTube).

## Contribuir y seguridad

Lee [CONTRIBUTING.md](CONTRIBUTING.md) y el [código de conducta](CODE_OF_CONDUCT.md) antes de abrir un pull request. Informa de los problemas de seguridad en privado, como se explica en [SECURITY.md](SECURITY.md).

## Licencia

Todos los derechos reservados. El código es público para que se pueda leer, pero no puedes copiarlo, modificarlo, redistribuirlo ni venderlo sin permiso por escrito. Consulta [LICENSE](LICENSE).
