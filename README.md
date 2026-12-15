# 🍉 Gelatina de sandía

> **Crédito:** el original es **«Melon Jelly Knife», de [Vib3Coded (@vib3coded)](https://x.com/vib3coded/status/2104285370951012504)**, hecho con Claude Opus 5.5. Lo conocimos por [este post de Ram Maheshwari](https://www.linkedin.com/posts/rammcodes_this-is-my-stress-killer-now-thanks-to-activity-7510316858357608448-Acrl). Nosotros la pusimos en español en [ghosty.studio](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=sandia-gelatinosa) para que todo el mundo pueda hospedarla y conocer lo que se puede alcanzar con WebGPU.

[![Rebanada de gelatina de sandía en 3D](preview.jpg)](https://blissito.github.io/gelatina-de-sandia/)

Una rebanada de gelatina en 3D que puedes agarrar, estirar y cortar con cuchillo en tu navegador. Todo vive en un solo `index.html`, sin dependencias ni compilación.

**[Pruébala aquí →](https://blissito.github.io/gelatina-de-sandia/)**

## O pídesela a Ghosty

Ghosty la arma y la publica en la nube con su propia liga. Elige una y se abre con el pedido ya escrito; sólo mándalo:

[🍉 Sandía](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=sandia-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20sand%C3%ADa) · [🥝 Kiwi](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=kiwi-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20kiwi) · [🍊 Naranja](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=naranja-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20naranja) · [🍈 Melón](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=melon-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20mel%C3%B3n) · [🥭 Mango](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=mango-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20mango) · [🧡 Papaya](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=papaya-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20papaya) · [🍌 Plátano](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=platano-gelatinosa&pedido=Arma%20una%20gelatina%20interactiva%20de%20pl%C3%A1tano) · [🍕 Pizza](https://www.ghosty.studio/c?utm_source=github&utm_medium=readme&utm_campaign=pizza-gelatinosa&pedido=Arma%20una%20pizza%20interactiva)

¿Se te antoja otra fruta? Cambia el nombre en el pedido antes de mandarlo.

## Hospédala tú

Sube `index.html` a cualquier hosting estático. WebGPU sólo funciona con HTTPS o en `localhost`. Para verla en tu computadora:

```bash
git clone https://github.com/blissito/gelatina-de-sandia.git
cd gelatina-de-sandia
python3 -m http.server 8000
```

Abre `http://localhost:8000` en un navegador con WebGPU.

Si la publicas o la modificas, conserva el crédito a Vib3Coded.

## El prompt

Todo salió de un prompt. Léelo completo en [PROMPT.md](PROMPT.md).

## Dentro del experimento

### Un cuerpo hecho de tetraedros

La rebanada es una malla volumétrica de 608 partículas y 2,277 tetraedros, resuelta con XPBD en un paso fijo de 60 Hz dividido en 10 subpasos. Cada tetraedro es atraído, con una flexibilidad finita, hacia su forma de reposo rotada que mejor se ajusta —una restricción elástica corrotacional que además devuelve los elementos invertidos a su lugar— y lleva una restricción de volumen que mantiene a la gelatina casi incompresible, así que una rebanada estirada se adelgaza como la de verdad.

Los tetraedros de la cáscara son unas tres veces más rígidos que los de la pulpa. La amortiguación actúa sólo sobre la velocidad relativa a lo largo de las aristas de la malla, así que la rebanada sigue cayendo y rodando libremente mientras su temblor se apaga. El contacto con el piso saca a las partículas del suelo con fricción tipo Coulomb; el agarre es una unión suave sobre un parche de partículas, con alcance limitado.

### El corte

Cada pieza es un contorno convexo en el plano de reposo original de la rebanada, con esquinas redondeadas. Tu trazo, leído sobre la superficie donde lo dibujaste, fija un plano vertical para la hoja. Para cada pieza que cruza, se ajusta su pose actual con la mejor rotación, el plano se lleva de vuelta al espacio de reposo y se vuelve una línea recta, y el contorno se parte a lo largo de ella; las dos mitades se arman como mallas de tetraedros nuevas en cuanto sueltas.

Luego baja el cuchillo de acero: su filo primero hunde un surco en la gelatina y, cuando la atraviesa, las piezas nuevas toman su lugar con la posición y la velocidad de la pulpa de donde salieron, mientras la hoja separa las caras en su camino a la tabla. La hoja se dibuja detrás de la superficie de la gelatina, así que la parte enterrada se ve refractada. Cada pieza es su propio cuerpo blando —agárrala, estírala, córtala otra vez— y las piezas se empujan entre sí en lugar de atravesarse.

### Una superficie que viaja con el cuerpo

La superficie lisa, las semillas y las burbujas de aire son mallas aparte; cada vértice está fijado a un tetraedro con pesos baricéntricos, así que las semillas se estiran, giran y viajan con la pulpa que las rodea.

### Luz a través de la gelatina

Los shaders WGSL dibujan primero el piso, las semillas y las burbujas, y luego las caras traseras de la rebanada para medir cuánta gelatina cruza cada rayo de la vista. Las caras delanteras refractan la escena de atrás según ese grosor, la absorben con color Beer–Lambert, agregan dispersión lechosa en la capa pálida, un brillo a contraluz en los bordes delgados, reflejos de Fresnel de un estudio procedural y brillos GGX. El piso recibe una sombra suave de la luz principal teñida por la gelatina, más oclusión de contacto desde un mapa de alturas visto desde arriba.
