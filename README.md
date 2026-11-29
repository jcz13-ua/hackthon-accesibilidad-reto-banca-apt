<div align="center">

<img src=".github/assets/hero.svg" alt="Préstamo accesible: contratar un préstamo personal de principio a fin con lector de pantalla, letra grande, voz o contraste alto" width="100%">

<br>

[![WCAG 2.2 AA](https://img.shields.io/badge/WCAG-2.2_AA-006dff?style=flat-square&labelColor=212121)](https://www.w3.org/TR/WCAG22/)
[![EN 301 549](https://img.shields.io/badge/EN-301_549-006dff?style=flat-square&labelColor=212121)](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/)
[![Ley 11/2023](https://img.shields.io/badge/Ley-11%2F2023-006dff?style=flat-square&labelColor=212121)](https://www.boe.es/buscar/act.php?id=BOE-A-2023-11187)
[![axe-core](https://img.shields.io/badge/axe--core-0_errores-0a5fd6?style=flat-square&labelColor=212121)](accesibilidad.html)
[![Sin build](https://img.shields.io/badge/HTML_·_CSS_·_JS-sin_build-5c5c5c?style=flat-square&labelColor=212121)](#ejecutar-en-local)

<a href="https://hackthon-accesibilidad-reto-banca-a.vercel.app/"><img src="https://img.shields.io/badge/Probar_la_demo-hackthon--accesibilidad--reto--banca--a.vercel.app-006dff?style=for-the-badge&logo=vercel&logoColor=white&labelColor=212121" alt="Probar la demo en Vercel"></a>

**[Qué es](#qué-es)** · **[Recorrido](#el-recorrido)** · **[Accesibilidad](#accesibilidad)** · **[Ejecutar](#ejecutar-en-local)** · **[Estructura](#estructura)** · **[Tu marca](#vestirla-con-otra-marca)**

</div>

<img src=".github/assets/divider.svg" alt="" width="100%">

## Qué es

Prototipo del **reto Banca con NaviLens** del Hackathon de Tecnologías Accesibles e Inclusivas. Una persona puede contratar un préstamo personal sola, de la primera pantalla a la firma, usando lector de pantalla, letra grande, voz o contraste alto. Antes de firmar confirma uno a uno los **siete términos obligatorios** del contrato, cada uno con su explicación en lenguaje claro y un ejemplo en euros.

Es una web estática: HTML, CSS y JavaScript sin dependencias ni paso de compilación. Funciona abriendo `index.html` y se despliega tal cual.

**Demo:** <https://hackthon-accesibilidad-reto-banca-a.vercel.app/>  ·  **Declaración de accesibilidad:** <https://hackthon-accesibilidad-reto-banca-a.vercel.app/accesibilidad.html>

> [!NOTE]
> El banco, las cifras y los códigos son ficticios. La app no guarda datos de la persona y la voz usa solo las del dispositivo, así que el texto no sale del equipo.

## Pruébala en el móvil

<table>
<tr>
<td width="50%" align="center" valign="top">

<a href="https://hackthon-accesibilidad-reto-banca-a.vercel.app/"><img src=".github/assets/qr-demo.svg" alt="Código QR que abre la demo en hackthon-accesibilidad-reto-banca-a.vercel.app" width="280"></a>

**Código QR**<br>
<sub>Se lee con la cámara de cualquier móvil.</sub>

</td>
<td width="50%" align="center" valign="top">

<!-- CÓDIGO NAVILENS: cuando NaviLens os dé el código de la demo, guardad la imagen en
     .github/assets/navilens-demo.png y sustituid este bloque por:
     <img src=".github/assets/navilens-demo.png" alt="Código NaviLens que abre la demo" width="280"> -->
<br><br><br>

**Código NaviLens**<br>
<sub>Pendiente. Los códigos NaviLens los genera NaviLens y quedan asociados a su plataforma, así que no se pueden crear desde este repositorio. En cuanto lo tengamos irá aquí, igual que en la pantalla «Sigue en tu móvil» de la app.</sub>

</td>
</tr>
</table>

## El recorrido

<img src=".github/assets/flow.svg" alt="Ocho pasos: preferencias, importe, términos, revisión, resumen, móvil, firma y listo" width="100%">

| Paso | Lo que pasa |
| :-- | :-- |
| **Preferencias** | Se elige cómo usar la app (letra estándar o grande). No se pregunta por ninguna discapacidad. |
| **Importe** | De 1.000 a 20.000 € y de 24 a 72 meses. La cuota se recalcula al momento. |
| **Términos** | Cada término se lee, se entiende y se confirma con su cifra exacta. Se puede pedir que lo repita o que lo explique de otra forma. |
| **Revisión** | No se puede firmar con nada pendiente. Si cambias el importe, los términos afectados vuelven a pendiente. |
| **Resumen** | Lo que recibes, lo que pagas cada mes y el total, más la ficha INE oficial. |
| **Móvil** | Un QR (en producción, un código NaviLens) o un enlace para seguir en el móvil sin perder la solicitud. |
| **Firma** | Con un código de un solo uso, sin dibujar la firma y sin límite de tiempo. |
| **Listo** | Contrato, resumen claro y ficha INE. El desistimiento de 14 días se puede pedir desde la misma web. |

## Doble confirmación

<img src=".github/assets/confirm.svg" alt="Cada término pasa de pendiente a entendido y de entendido a confirmado. Los siete términos se agrupan en tres confirmaciones" width="100%">

Cada término pasa por tres estados: `pendiente → entendido → confirmado`. La regla está en [`js/logica.js`](js/logica.js), separada de la interfaz:

- No se puede confirmar algo que no se ha marcado antes como entendido.
- La firma solo se habilita con **todos** los términos confirmados.
- Una confirmación vale para la frase exacta que se aceptó. Si cambian las cifras, ese término vuelve a pendiente.

Siete términos con doble confirmación eran catorce pulsaciones, demasiadas. Por defecto se agrupan en tres (*lo que pagas*, *si te retrasas*, *tus derechos*) y quien lo prefiera puede verlos uno a uno con «Prefiero verlo término a término». El contrato completo conserva siempre las siete cláusulas.

## Accesibilidad

<img src=".github/assets/modes.svg" alt="La pantalla de firma en modo estándar, con letra grande y en contraste alto amarillo sobre negro" width="100%">

<table>
<tr>
<td width="50%" valign="top">

**Lo que se puede hacer**

- Usarla solo con teclado, lector de pantalla o control por voz.
- Letra grande («Aa») y contraste alto en cualquier pantalla. El contraste alto también se activa solo con `prefers-contrast: more`.
- Oír cada pantalla. «Voz» la apaga y «Escuchar» la repite.
- Ampliar al 200 % sin perder contenido: la composición pasa a una columna, pero el recorrido no cambia.
- Firmar sin límite de tiempo y sin dibujar.

</td>
<td width="50%" valign="top">

**Contrastes comprobados (WCAG 2.2 AA)**

| Par | Ratio |
| :-- | --: |
| Texto `#212121` sobre `#fafafa` | 15,4 : 1 |
| Texto secundario `#5c5c5c` | 6,4 : 1 |
| Blanco sobre azul `#006dff` | 4,5 : 1 |
| Azul de texto `#0a5fd6` | 5,6 : 1 |
| Bordes de controles `#8a8a8a` | 3,3 : 1 |
| Foco `#003b8e` sobre blanco | 10,4 : 1 |

</td>
</tr>
</table>

**Cómo se ha comprobado.** Revisión automática con axe-core en todas las pantallas, en ordenador y en móvil, con letra estándar, letra grande y contraste alto, sin errores. Recorrido completo con teclado.

## Ejecutar en local

No hay nada que instalar ni compilar. Sirve la carpeta raíz con cualquier servidor estático:

```bash
npx http-server . -p 4173 -c-1
```

y abre <http://localhost:4173>. Con Python también vale:

```bash
python -m http.server 4173
```

La lógica del préstamo no depende del navegador y se puede probar con Node:

```bash
node -e "const L=require('./js/logica.js'); console.log(L.calc(8000, 7, 48))"
# { c: 191.57, tot: 9195.36, int: 1195.36, tae: 7.229…, dem: 9 }
```

## Estructura

```text
.
├── index.html            Pantalla única de la app
├── accesibilidad.html    Declaración de accesibilidad (Ley 11/2023)
├── css/
│   ├── theme.css         Colores, letra y radios de la marca: el único archivo que cambia el banco
│   └── app.css           Diseño y componentes (móvil primero, rejilla de 4 px)
├── js/                   Se cargan en este orden; cada archivo usa los anteriores
│   ├── logica.js         Cálculo (sistema francés) y reglas del precheck, sin DOM
│   ├── core.js           Productos, estado de la sesión y paso al móvil
│   ├── perfiles.js       Perfiles de uso (letra estándar o grande)
│   ├── terminos.js       Los 7 términos: cláusula, explicación clara y frase de acuerdo
│   ├── documentos.js     Contrato completo, resumen claro y ficha INE
│   ├── pantallas.js      Contenido de cada pantalla
│   └── app.js            Navegación, eventos, voz y arranque
└── vendor/
    ├── fonts/            Libre Franklin (OFL)
    └── qrcode.js         qrcode-generator 1.4.4 (MIT)
```

## Vestirla con otra marca

La app está pensada como paso intermedio entre la web de particulares del banco y la firma, así que debe parecerse a esa web. Todo lo visual sale de [`css/theme.css`](css/theme.css):

```css
:root{
  --brand:#006dff;        /* botón principal y lo que avanza */
  --brand-ink:#0a5fd6;    /* el azul cuando es texto */
  --brand-soft:#e6f0ff;   /* fondo de lo seleccionado */
  --page-bg:#fafafa;
  --text:#212121;
  --focus:#003b8e;        /* anillo de foco */
  --font:"Libre Franklin", system-ui, sans-serif;
}
```

El logo va en el `<header>` de `index.html` y lo pone el banco con su permiso. El modo de contraste alto no depende del tema, así que sigue funcionando con cualquier marca. Si cambias colores, vuelve a comprobar los contrastes de la tabla.

## Despliegue

Está publicada en Vercel: **<https://hackthon-accesibilidad-reto-banca-a.vercel.app/>**. Vercel (o cualquier hosting estático) la publica tal cual: sin comando de build y sin directorio de salida.

## Créditos

- Fuente [Libre Franklin](https://github.com/impallari/Libre-Franklin), licencia OFL, incluida en `vendor/fonts`.
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, licencia MIT, incluida en `vendor` para no depender de internet.

<img src=".github/assets/divider.svg" alt="" width="100%">

<div align="center">
<sub>Hecho para el Hackathon de Tecnologías Accesibles e Inclusivas · Reto Banca × NaviLens</sub>
</div>
