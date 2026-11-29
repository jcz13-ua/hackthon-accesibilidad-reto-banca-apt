# Préstamo accesible

Prototipo del reto Banca con NaviLens del Hackathon de Tecnologías Accesibles e Inclusivas. Permite contratar un préstamo personal de principio a fin con lector de pantalla, letra grande o contraste alto, y confirmar los siete términos obligatorios antes de firmar.

El banco y los datos son ficticios.

## Ejecutar en local

Es una web estática sin compilación. Sirve la carpeta raíz con cualquier servidor:

```
npx http-server . -p 4173 -c-1
```

y abre http://localhost:4173.

## Despliegue

Vercel la publica tal cual, sin comando de build ni directorio de salida.

La fuente Libre Franklin va incluida en `vendor/fonts` con su licencia OFL.
