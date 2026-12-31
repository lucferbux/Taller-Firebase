# AGENTS.md · Taller-Firebase

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

Sesión 3 (variante) del Taller Proyecto Web: el front-end sobre Firebase en lugar de API propia.

Documentación para alumnos: https://taller-threepoints-docs.netlify.app/docs/firebase/intro

## Estructura

- `src/utils/firebase.ts`: inicialización
- `src/hooks/useFetchDataFirestore.ts`: lectura de Firestore
- `firestore.rules`: reglas de seguridad

## Comandos

```bash
npm ci
npm run dev
npm run lint
npm run build
```

Con Node 24 no pasa hoy: `npm run lint`. Ya fallaba antes de actualizar dependencias.

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- Los `.env` de este repo están versionados porque son parte del ejercicio: solo pueden llevar valores ficticios. Una credencial real (Atlas, Firebase, tokens) nunca se sube.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
