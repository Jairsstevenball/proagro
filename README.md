# ProAgro

App móvil para pequeños agricultores de la zona rural de Ciudad Bolívar (Bogotá). Ayuda a decidir cuánto regar, avisa sobre riesgos del clima y conecta a quienes venden cosechas e insumos.

Proyecto académico de Ingeniería de Software, Universidad de Cundinamarca. Estado: prototipo.

<p>
  <img src="docs/proagro-inicio-sesion.webp" alt="Pantalla de bienvenida" width="230">
  <img src="docs/proagro-inicio.webp" alt="Inicio con los módulos de la app" width="230">
  <img src="docs/proagro-mercado.webp" alt="Mercado de cosechas e insumos" width="230">
</p>

## Qué hace

- **Mi cultivo:** registro de cultivos con fotos y seguimiento de su estado.
- **Riego:** recomendación de agua según el cultivo, su etapa y la lluvia, con coeficientes de referencia FAO-56.
- **Clima y alertas:** revisión programada dos veces al día y notificaciones con consejos para cada cultivo.
- **AgroBot:** asistente agrícola con Google Gemini y un límite diario de preguntas.
- **Mercado:** publicación de cosechas e insumos, contacto con el vendedor y reporte de publicaciones.
- **Estadísticas:** registro y consulta de la producción por cultivo.

## Tecnologías

| Parte | Herramientas |
| --- | --- |
| App móvil | React Native, Expo, Expo Router |
| API | Node.js, Express, Zod |
| Datos | PostgreSQL, Prisma |
| Servicios externos | Google Gemini, Open-Meteo, MET Norway, Expo Push |

## Seguridad

- Contraseñas con Argon2 y datos personales cifrados con AES-256-GCM.
- Sesiones con rotación de tokens y detección de reutilización.
- Límites de peticiones, bloqueo por intentos fallidos y registro de auditoría.
- Fotos servidas con enlaces firmados.

## Cómo ejecutarlo

Necesitas Node.js 20.11 o superior y una base de datos PostgreSQL.

### API

```bash
cd backend
npm install
cp .env.example .env
npm run claves      # genera las claves; pégalas en .env
npm run db:push     # crea las tablas
npm run dev         # http://localhost:4000
```

Completa `DATABASE_URL` en `.env`. AgroBot necesita además `GEMINI_API_KEY`.

### App

```bash
cd mobile
npm install
cp .env.example .env
npm start
```

En `.env`, pon en `EXPO_PUBLIC_API_URL` la IP de tu computador en la red WiFi. En el celular no funciona `localhost`.

## Pruebas

```bash
cd backend
npm test
```

Las pruebas de integración se omiten si no defines `TEST_DATABASE_URL` con una base de datos vacía.

## Estructura

```text
backend/   API, modelo de datos, tareas programadas y pruebas
mobile/    App con Expo Router
docs/      Capturas
```
