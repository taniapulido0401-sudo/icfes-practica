# Simulador ICFES — Matemáticas (100 preguntas)

App de práctica adaptativa para el examen Saber 11, con las 100 preguntas de los cuadernillos "Sigma" y "Omicron", clasificadas por tema y por las 3 competencias del ICFES (interpretación y representación, formulación y ejecución, argumentación).

## Qué hace

- Muestra preguntas en orden aleatorio, con temporizador.
- Da retroalimentación inmediata con el razonamiento y el "tipo de trampa" de cada pregunta.
- Guarda el progreso automáticamente (localStorage del navegador) entre sesiones.
- Repite las preguntas falladas más adelante (repaso espaciado simple).
- Filtro por tema (álgebra, geometría, estadística, funciones, etc.).
- Panel de progreso por competencia, para detectar en cuál rindes menos.

## Cómo usarla ahora mismo

Abre `index.html` en cualquier navegador. No necesita servidor ni instalación.

## Estructura

```
icfes-app/
├── index.html      → la app (interfaz + lógica)
├── questions.js     → banco de 100 preguntas (editable)
└── README.md
```

## Cómo subirla a GitHub (con Claude Code o manualmente)

**Opción A — con Claude Code** (recomendado si tienes la CLI instalada):
1. Copia esta carpeta a tu computador.
2. Abre una terminal dentro de la carpeta y ejecuta `claude`.
3. Pídele algo como: *"Sube este proyecto a un repo nuevo en mi GitHub llamado icfes-practica"*. Claude Code usará tu sesión de GitHub ya autenticada (con `gh auth login` si no la tienes configurada) para crear el repo y hacer el push.

**Opción B — manual, sin Claude Code:**
```bash
cd icfes-app
git init
git add .
git commit -m "Simulador ICFES: 100 preguntas por tema y competencia"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/icfes-practica.git
git push -u origin main
```
(Reemplaza `TU_USUARIO` por tu usuario de GitHub y crea antes el repo vacío desde github.com/new)

**Opción C — GitHub Pages (para acceder desde el celular sin descargar nada):**
Después de subirlo, en GitHub ve a Settings → Pages → Deploy from branch → main → / (root). En un par de minutos tendrás una URL pública tipo `https://TU_USUARIO.github.io/icfes-practica/`.

## Cómo agregar más preguntas

Abre `questions.js` y agrega objetos al arreglo `QUESTIONS` con este formato:

```js
{id:'X01', tema:'Álgebra', comp:'Formulación y ejecución',
 text:'Enunciado de la pregunta...',
 opts:['Opción A','Opción B','Opción C','Opción D'],
 correct:0, // índice (0-3) de la opción correcta
 fb:'Explicación del razonamiento y la trampa.'}
```

`comp` debe ser exactamente una de: `'Interpretación y representación'`, `'Formulación y ejecución'`, `'Argumentación'` (el panel de progreso depende de ese texto exacto).
