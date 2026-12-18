# EscudoMayor

Prototipo visual de una aplicación que ayuda a las personas a saber si un mensaje podría ser una estafa hecha con inteligencia artificial.

**Demo en línea:** https://javieralopezh3.github.io/EscudoMayor/escudomayor.html

> **Aviso importante:** este proyecto es una **simulación**. El prototipo **no analiza imágenes ni mensajes de verdad**: no usa modelos de IA ni servicios externos. Al subir una captura, elige al azar uno de tres resultados ficticios. Los nombres, mensajes, montos y dominios que aparecen en los ejemplos son inventados.

## ¿Qué problema busca abordar?

Las estafas con IA (voces clonadas, falsos familiares, falsos famosos) son cada vez más difíciles de reconocer, sobre todo para personas mayores. EscudoMayor explora cómo una aplicación sencilla podría ayudar a revisar una captura de chat y recibir una explicación clara con recomendaciones de qué hacer.

## ¿Cómo se usa?

1. Abre `escudomayor.html` en cualquier navegador (no requiere instalación ni conexión a internet).
2. Pulsa **Revisar un mensaje**.
3. Elige una imagen de prueba (cualquier imagen sirve).
4. Pulsa **Revisar mensaje** y espera la simulación del análisis.
5. Consulta el resultado: veredicto, señales de alerta encontradas, qué hacer y un ejemplo ficticio.

En la pantalla de inicio aparecen las **revisiones recientes** de la sesión actual, con un botón para borrarlas.

## Pantallas del prototipo

- **Inicio:** explicación breve, botón para empezar e historial de la sesión.
- **Subir captura:** selector de imagen con vista previa.
- **Revisando:** pasos simulados del análisis.
- **Resultado:** veredicto, motivos, recomendaciones y ejemplo.

## Resultados simulados

El prototipo elige aleatoriamente entre tres resultados (evitando repetir el mismo dos veces seguidas):

| Resultado | Tipo |
|---|---|
| Fraude con IA: falso famoso | Alerta |
| Fraude con IA: falso familiar | Alerta |
| Mensaje real de un familiar | Sin señales de engaño |

## Privacidad y datos

- Todo se ejecuta en el navegador: **no hay servidor, backend ni envío de información a terceros**.
- La imagen seleccionada solo se muestra localmente mediante una URL temporal del navegador.
- Las miniaturas del historial (máximo 6) se guardan en `sessionStorage` y se borran al cerrar la pestaña, al salir de la página o con el botón **Borrar ahora**.
- Los ejemplos usan nombres y dominios ficticios (`.example`).

## Aspectos técnicos

- Un único archivo HTML autocontenido con CSS y JavaScript puros, sin librerías ni dependencias externas.
- Diseño tipo móvil (ancho máximo de 480 px), con texto grande pensado para ser fácil de leer.
- Compatible con modo claro y oscuro según la preferencia del sistema.
- Textos en español.

## Rol de la IA en la idea

El prototipo simula lo que haría una IA: leer el texto de una captura, buscar señales de engaño y comparar con estafas conocidas. En esta entrega esas acciones **no se implementan realmente**; solo se representan visualmente para explicar cómo podría funcionar la solución.

## Estructura del repositorio

```
EscudoMayor/
├── escudomayor.html   # Prototipo completo (HTML + CSS + JS)
└── README.md
```

## Autoría

Javier Lopez ([@JavieraLopezh3](https://github.com/JavieraLopezh3))
