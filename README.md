# Ituaccesorio

Aplicación móvil de Ituaccesorio hecha con Expo, React Native y TypeScript.

## Ejecutar localmente

```bash
pnpm install
pnpm start
```

## Abrir en Expo Snack desde GitHub

El proyecto está preparado para importarse desde su repositorio público:

1. Abre [Expo Snack](https://snack.expo.dev/).
2. Usa la opción para importar desde GitHub y pega `https://github.com/Eduin-M/App-Ituaccesorio`.
3. Snack detecta el punto de entrada `App.tsx` en la raíz y las dependencias definidas en `package.json`.

Los imports entre archivos son relativos para que Snack pueda resolverlos al cargar el repositorio. La aplicación usa Expo SDK 58.

## Estructura

- `App.tsx`: punto de entrada de la aplicación.
- `src/components/`: componentes reutilizables.
- `src/navigation/`: navegación con React Navigation.
- `src/screens/`: pantallas.
- `src/store/`: estado de la aplicación.
- `src/theme/`: colores y estilos compartidos.
