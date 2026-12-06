# Venice Chat — Móvil

Chat para adultos en el navegador del celular, con **Venice Uncensored por OpenRouter**.

Modelo por defecto: `cognitivecomputations/dolphin-mistral-24b-venice-edition` (pago, muy barato: $0,20 / $0,90 por millón de tokens)

> La versión gratis `:free` de Venice dejó de existir en OpenRouter en noviembre de 2026 (da error 404). Por eso el modelo por defecto ahora es la versión paga, que necesita créditos en OpenRouter. Con $5 de crédito alcanzan muchísimos chats. En el desplegable también hay dos modelos gratis (Nemotron 3 Ultra y Gemma 4 31B), pero pueden negarse a contenido adulto.

Solo para mayores de 18. Personajes ficticios y adultos, siempre consensuados.

## Cómo usarlo en el celular

1. Entrá a [OpenRouter](https://openrouter.ai/keys) y creá una cuenta gratis.
2. En **Keys**, creá una API key. Empieza con `sk-or-v1-`.
3. Abrí la página del chat (ver abajo) en Chrome del celular.
4. Pegá la clave en el campo **Tu clave de OpenRouter** y tocá **Guardar clave en este celu**.
5. Escribí y chateá.

La clave **no** queda en este repositorio. Queda solo en `localStorage` del navegador de tu celular. Si abrís la página en otro dispositivo, tenés que pegarla de nuevo.

## Publicarlo con GitHub Pages

1. En GitHub, abrí este repo → **Settings → Pages**.
2. En **Build and deployment → Source**, elegí **Deploy from a branch**.
3. Branch: **main**, carpeta: **/(root)**. Guardá.
4. Esperá 1-2 minutos. La página queda en:

`https://tortaricawww-blip.github.io/venice-chat-movil/`

## Qué hay en el repo

- `index.html` — toda la app, un solo archivo. Chat móvil, streaming, temperatura, instrucción del personaje, guardar/borrar clave.
- `.nojekyll` — para que GitHub Pages sirva el sitio tal cual.

## Errores comunes

- **401**: la clave está mal copiada o vencida. Creá otra en OpenRouter.
- **402**: el modelo elegido necesita créditos. Cargá créditos en OpenRouter.
- **404**: el modelo ya no existe o su versión gratis fue retirada. Usá Venice Uncensored (pago) del desplegable.
- **429**: límite del plan gratis. Esperá un rato.

## Privacidad

Los mensajes van directo desde tu celular a OpenRouter. Este repo no tiene servidor, no guarda claves ni chats.
