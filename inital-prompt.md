# Prompt para generar la app (Expo 54 + TypeScript + Clean Architecture)

Quiero que generes un proyecto móvil en **Expo SDK 54** llamado **sportiva**, con **TypeScript estricto**, **Clean Architecture**, y organización modular por dominios. Objetivo: un **MVP funcional** para la app **Sportiva** (coordinación de partidos de tenis y comunidad), listo para prototipar y escalar a más deportes.

## Lineamientos generales

* **Expo SDK 54**, React Native, TypeScript `strict: true`.
* Arquitectura: **Clean Architecture + Feature Modules** (domain / data / presentation por feature).
* **State management:** Redux Toolkit + Redux Persist (AsyncStorage) o Zustand (elige uno y documenta).
* **Navegación:** React Navigation (stack + bottom tabs).
* **Temas y diseño:** theming claro/oscuro con tokens; componentes UI reutilizables (atoms/molecules/organisms).
* **Internacionalización:** i18n (en/es), con detección por sistema.
* **Accesibilidad:** WCAG AA (labels, roles, tamaños táctiles, contraste).
* **Rendimiento/estabilidad:** memoización, Suspense-ready, error boundaries, logs controlados por ENV, offline-first donde aplique.
* **Pruebas:** Jest + React Native Testing Library (unitarias), **Detox** (E2E).
* **Calidad:** ESLint + Prettier + TypeScript strict + Husky (pre-commit lint/test).
* **CI (opcional):** workflow GitHub Actions que corre lint, tests y build EAS preview.

## Dominios/Features del MVP

1. **Auth**: registro/login con email/teléfono. Stubs de OAuth (Google/Apple).
2. **Partidos (Matches)**:

   * Crear partido: fecha, hora, ubicación (mapa), nivel de juego, cupos.
   * Listar/Explorar partidos con filtros (nivel, ubicación, fecha).
   * Detalle de partido: unirse/salir, ver jugadores confirmados.
3. **Chat básico por partido** (mock/local o data provider simple).
4. **Perfil de usuario**: avatar, nombre, nivel (NTRP aproximado), historial y badges (mock).
5. **Notificaciones**: push (Expo Notifications) y locales (recordatorios de partidos).
6. **Mapa ligero**: selector de ubicación de canchas (RN Maps, provider Google si es posible).
7. **Sistema de puntuación/badges** (mockeado; estructura lista para back real).

## Librerías (sugeridas)

* `expo`, `expo-router` (opcional) o React Navigation clásico.
* `@react-navigation/native`, `@react-navigation/native-stack`, `@react-navigation/bottom-tabs`.
* `react-native-gesture-handler`, `react-native-reanimated`.
* `react-native-maps`.
* **Estado**: `@reduxjs/toolkit`, `react-redux`, `redux-persist` (o `zustand`).
* **Storage**: `@react-native-async-storage/async-storage`.
* **i18n**: `i18next`, `react-i18next`, `expo-localization`.
* **Validación**: `zod` o `yup`.
* **Fecha/hora**: `date-fns`.
* **HTTP**: `axios` con capa de API y manejo de errores unificado.
* **Testing**: `jest`, `@testing-library/react-native`, `@testing-library/jest-native`, `detox`.
* **Calidad**: `eslint`, `@react-native/eslint-config`, `prettier`, `husky`, `lint-staged`.
* **Env**: `react-native-config` o `expo-constants` + `.env`.

## Estructura de carpetas (generar)

```
/src
  /app            # navegación raíz (stacks/tabs) o expo-router
  /core           # cross-cutting: config, env, theme, i18n, utils, hooks, router, error-boundary
    /config
    /env
    /i18n
    /theme        # tokens, light/dark, spacing, radius, z-index
    /ui           # atoms/molecules/organisms: Button, Input, Card, Avatar, Chip, Modal, Toast
    /utils
    /hooks
    /navigation
    ErrorBoundary.tsx
  /services
    /api          # axios instance, interceptors, baseClient, endpoints
    /notification # push & local notifications helpers
    /location     # permisos y helpers de mapa/GPS
    /storage      # AsyncStorage helpers
  /features
    /auth
      /domain     # entidades, puertos (interfaces), casos de uso
      /data       # repositorios, mappers, dto
      /presentation  # screens, components, view-models (redux slices)
    /matches
      /domain
      /data
      /presentation
    /chat
      /domain
      /data
      /presentation
    /profile
      /domain
      /data
      /presentation
    /notifications
      /domain
      /data
      /presentation
  /store          # redux store, slices root, persist config
  /mocks          # fixtures para desarrollo y tests
/assets           # fuentes, íconos, imágenes
/__tests__        # unit/integration
/e2e              # detox
```

## Pantallas a implementar (con navegación conectada)

* **Onboarding** (3 slides con skip/next).
* **Auth**: Login, Registro, Recuperar.
* **Tabs**: Home, Explorar, Crear Partido (CTA central), Perfil.
* **Home**: feed de partidos recomendados + CTA “Crear partido”.
* **Explorar**: lista con filtros (nivel, fecha, radio km).
* **Crear Partido**: formulario validado (zod/yup), selector de mapa, confirmación.
* **Detalle de Partido**: datos, jugadores, botón Unirme/Salir, acceso a **Chat**.
* **Chat**: hilo simple por partido (mock).
* **Perfil**: datos, nivel, historial (mock), badges.
* **Notificaciones**: lista + permisos + ejemplo de recordatorio.

## Theming & UI
* Usa NativeWind
* Tokens: `colors.ts`, `spacing.ts`, `typography.ts`, `radius.ts`, `shadows.ts`.
* Componentes accesibles (tamaños táctiles ≥ 44px, labels, focus/active states).
* Dark/Light con persistencia y hook `useTheme()`.

## Estado y datos

* Slices por feature (`authSlice`, `matchesSlice`, `profileSlice`, `chatSlice`).
* Repositorios en `/data` que consumen `services/api`.
* Mock data + adaptadores para facilitar switch a backend real.
* Manejo de **errores globales** (interceptor axios + toasts + boundary).

## i18n

* Estructura `en/` y `es/` con namespaces `common`, `auth`, `matches`, `profile`.
* Hook `useT()` y util para seleccionar idioma; fallback en/es.

## Permisos

* Localización para mapas (solicitud y estados).
* Notificaciones push (registro de token Expo).
* Manejo de denegados con pantallas de “habilitar permisos”.

## Testing

* **Unitarias**: reducers, hooks, utils, components clave.
* **Integración**: flujos Auth → Home → Crear → Detalle.
* **E2E** con Detox:

  * Caso 1: Registrar/Loguear → Crear partido → Ver en Home.
  * Caso 2: Unirse a partido existente → Ver en Perfil/Historial.

## Scripts y configuración

* NPM/Yarn scripts: `dev`, `android`, `ios`, `test`, `test:watch`, `lint`, `format`, `e2e`, `build`.
* **Husky**: pre-commit corre `lint-staged` (eslint + prettier) y tests rápidos.
* **.env.example** con claves: `API_BASE_URL`, `ENV`, `SENTRY_DSN` (opcional), `MAPS_API_KEY`.
* **README.md** completo con: setup, scripts, estructura, decisiones técnicas, y guía para EAS Build.

## Datos de dominio (Sportiva)

* Niveles de juego: `Beginner, Intermediate, Advanced` (enum).
* Entidades: `User`, `Match`, `PlayerInMatch`, `ChatMessage`, `Badge`.
* Validaciones clave: cupos > 0, fecha futura, radio de búsqueda en km.

## Criterios de aceptación (debes cumplir)

1. Proyecto corre con `expo start` sin errores.
2. Navegación completa entre pantallas del flujo principal.
3. Crear partido añade elemento al feed (mock) y aparece en Detalle.
4. Unirse/salir actualiza estado y UI (optimistic update).
5. Tema claro/oscuro conmutables y persistentes.
6. i18n funcionando (en/es) con 10+ textos traducidos.
7. Lint sin errores, `tsc --noEmit` sin errores.
8. 15+ pruebas unitarias y 1 suite Detox básica que pasa.
9. README explica arquitectura y cómo cambiar el data provider de mock a API real.

## Entregables

* Código completo con la estructura indicada.
* README detallado.
* Capturas/short Loom opcional del flujo principal.
* Indicaciones de cómo configurar **Expo Notifications** y **Maps** en desarrollo.

Genera TODO el código, archivos de configuración y mock data necesarios para que el MVP quede funcional y listo para iterar.
