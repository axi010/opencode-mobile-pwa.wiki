# Guía de traducción

Añadir un idioma nuevo **no requiere saber JavaScript**. Solo se traducen cadenas en un objeto.

## Pasos

1. Abre `src/i18n.js` y mira el diccionario `EN` (alrededor de la línea 16). Las **claves son las cadenas en español**, los **valores son la traducción**.
2. Crea `src/i18n/<codigo>.js` con la misma forma:

   ```js
   // src/i18n/fr.js
   export const FR = {
     "Sesiones": "Sessions",
     "Chat": "Chat",
     // ... ~260 entradas
   };
   ```

3. Importa el diccionario en `src/i18n.js`:

   ```js
   import { FR } from "./i18n/fr.js";
   ```

4. Añádelo al mapa `DICCIONARIOS` y a `IDIOMAS`:

   ```js
   const DICCIONARIOS = { en: EN, de: DE, fr: FR };
   const IDIOMAS = [
     { codigo: "es", nombre: "Español" },
     { codigo: "en", nombre: "English" },
     { codigo: "de", nombre: "Deutsch" },
     { codigo: "fr", nombre: "Français" },
   ];
   ```

5. Abre un PR con el fichero, aunque esté al 40 %. Se fusiona y el resto se completa después.

## Reglas

- **Las claves son las cadenas en español**: no las traduzcas. Solo los valores.
- Deja los placeholders `{n}`, `{nombre}`, `{x}` **exactamente** como están — se sustituyen en ejecución.
- No traduzcas identificadores de código, URLs ni rutas de fichero.
- **La traducción parcial es válida.** Las claves que falten caen al español, nada se rompe. Traduce primero las pantallas más visibles (Sesiones, Chat, Ajustes).
- El test de paridad solo falla por **claves de más**, nunca por faltar. Así que puedes enviar una traducción al 30 % sin romper nada.

## Verlo en contexto

```bash
npm install && npm run demo
# http://localhost:4174 → engranaje → Apariencia → idioma
```

Funciona con datos ficticios, sin servidor opencode.

## Crédito

Tu nombre entra en `CONTRIBUTORS.md` y en las notas de release. Cada PR fusionado, cada traducción y cada informe de bug que lleve a un fix.

## Idiomas disponibles

| Código | Idioma | Estado |
|---|---|---|
| `es` | Español | completo (fuente) |
| `en` | English | completo |
| `de` | Deutsch | completo (@Kamelio0815) |
| `it` | Italiano | en curso (@mrCabez) |

¿Quieres uno que no esté en la lista? Comenta en el issue #7.