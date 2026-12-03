# Scitizia: 57 low poly trees, rocks, farm, village and mountain buildings, bridges and gantries in glTF/GLB with a retro 64-bit look

🇬🇧 English · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Mosaic with the 57 low poly nature and roadside models: pines, broadleaf trees, yellow ipê, palm tree, banana plant, cactus, bushes, grass, reeds, rocks, small farmhouses, barn, water tank, farm gate, wooden pole, warning signs, silos, windmill, country cabin, start and finish gantries, concrete, wooden and stone bridges, dam, retaining wall, false-front general store and bar, old house and barn, wooden water tower, mountain cabins, stone shelters, stone ruin, thatched hut and lookout post](docs/natureza-low-poly-64-bits.jpg)

**Scitizia: 64-bit nature** is a free collection of low poly nature and roadside models with the retro look of 64-bit consoles, ready for real-time racing and open-world games: **11 trees** (pines, broadleaf trees, ipê, palm tree, banana plant, cactus, dead tree), **10 bushes, grass tufts, reeds and rocks** (some with snow), **12 farm and roadside buildings** (small farmhouses, barn, water tank, farm gate, pole, bridge and ford signs, silo and pair of silos, farm windmill and country cabin), **7 road pieces** (start and finish gantries, concrete, wooden and stone arch bridges, the wall of a reservoir dam and a stone retaining wall), **5 tunnel and railway pieces** (rock tunnel portal, track modules with wooden and concrete sleepers, level crossing signal with a saltire cross and telegraph pole) and **12 village, mountain and jungle buildings** (false-front wooden general store and bar, house and barn of weathered boards, wooden water tower, mountain cabins with and without snow, stone shelters, mossy stone ruin, thatched hut and stilt lookout post). There are 57 binary glTF 2.0 files (`.glb`) from 3.1 to 608.1 KB, with 12 to 4,650 triangles (most under 200, made for thousands of instanced copies), vertex colors with baked shading and 64×64 px textures. The models are the same ones used in the open world and stages of the game **Scitizia Rally Championship**, assembled by the game's own code.

## Summary

| | |
|---|---|
| Models | 57: trees (11) · bushes, grass and rocks (10) · farm and roadside (12) · road, bridges and dam (7) · village, mountain and jungle (12) · tunnel and railway (5) |
| Format | binary glTF 2.0 (`.glb`), textures also as PNG |
| Triangles | 12 to 4,650 per model (average 747) |
| Size | 3.1 to 608.1 KB per file, with the textures embedded |
| Materials | vertex color with baked shading; 8 grayscale 64×64 px textures (canvas, metal, wood...) and the signs with text |
| Scale and axes | meters, Y up, front facing +Z, origin on the ground |
| Machine-readable catalog | [`catalogo.json`](catalogo.json) |
| License | public domain, [CC0 1.0](LICENSE) |

## Trees

![Mosaic: trees, 11 low poly models](docs/natureza-arvores.jpg)

Trees of a few dozen to a few hundred triangles, for instanced forests: the crown is made of faceted polyhedra and the color varies per piece.

| Preview | Model | Description | Triangles | Dimensions | Size |
|---|---|---|---|---|---|
| <img src="previas/pinheiro.png" width="130" alt="Pine, low poly nature and roadside model: 11 m pine made of stacked cones"> | **Pine**<br>[`pinheiro.glb`](modelos/pinheiro.glb) | 11 m pine made of stacked cones | 66 | 6.4 m × 10.6 m × 6.3 m | 10.0 KB |
| <img src="previas/pinheiro_alto.png" width="130" alt="Tall pine, low poly nature and roadside model: dark 14 m pine"> | **Tall pine**<br>[`pinheiro_alto.glb`](modelos/pinheiro_alto.glb) | Dark 14 m pine | 66 | 8.2 m × 13.4 m × 8.0 m | 10.0 KB |
| <img src="previas/pinheiro_com_neve.png" width="130" alt="Snowy pine, low poly nature and roadside model: pine with snow on the branch tips"> | **Snowy pine**<br>[`pinheiro_com_neve.glb`](modelos/pinheiro_com_neve.glb) | Pine with snow on the branch tips | 94 | 5.9 m × 9.7 m × 5.7 m | 13.6 KB |
| <img src="previas/arvore_folhosa.png" width="130" alt="Broadleaf tree, low poly nature and roadside model: 8 m tree with a round crown"> | **Broadleaf tree**<br>[`arvore_folhosa.glb`](modelos/arvore_folhosa.glb) | 8 m tree with a round crown | 104 | 4.1 m × 8.1 m × 4.1 m | 14.9 KB |
| <img src="previas/arvore_folhosa_grande.png" width="130" alt="Large broadleaf tree, low poly nature and roadside model: 9 m tree with a wide crown"> | **Large broadleaf tree**<br>[`arvore_folhosa_grande.glb`](modelos/arvore_folhosa_grande.glb) | 9 m tree with a wide crown | 104 | 6.1 m × 8.4 m × 4.3 m | 14.9 KB |
| <img src="previas/ipe_amarelo.png" width="130" alt="Yellow ipê, low poly nature and roadside model: flowering tree with a yellow crown"> | **Yellow ipê**<br>[`ipe_amarelo.glb`](modelos/ipe_amarelo.glb) | Flowering tree with a yellow crown | 104 | 3.5 m × 7.3 m × 5.6 m | 14.9 KB |
| <img src="previas/arvore_tropical.png" width="130" alt="Tropical tree, low poly nature and roadside model: tall tree with a dark green crown, 12 m"> | **Tropical tree**<br>[`arvore_tropical.glb`](modelos/arvore_tropical.glb) | Tall tree with a dark green crown, 12 m | 104 | 6.9 m × 11.8 m × 6.5 m | 14.9 KB |
| <img src="previas/palmeira_de_praia.png" width="130" alt="Palm tree, low poly nature and roadside model: palm tree with a segmented trunk and a fan of fronds"> | **Palm tree**<br>[`palmeira_de_praia.glb`](modelos/palmeira_de_praia.glb) | Palm tree with a segmented trunk and a fan of fronds | 308 | 6.0 m × 8.7 m × 5.9 m | 41.2 KB |
| <img src="previas/bananeira.png" width="130" alt="Banana plant, low poly nature and roadside model: banana plant with six leaves"> | **Banana plant**<br>[`bananeira.glb`](modelos/bananeira.glb) | Banana plant with six leaves | 96 | 3.9 m × 3.4 m × 4.1 m | 13.8 KB |
| <img src="previas/cacto.png" width="130" alt="Cactus, low poly nature and roadside model: cactus with arms (desert)"> | **Cactus**<br>[`cacto.glb`](modelos/cacto.glb) | Cactus with arms (desert) | 208 | 2.4 m × 3.5 m × 72 cm | 28.2 KB |
| <img src="previas/arvore_seca.png" width="130" alt="Dead tree, low poly nature and roadside model: dry trunk with leafless branches"> | **Dead tree**<br>[`arvore_seca.glb`](modelos/arvore_seca.glb) | Dry trunk with leafless branches | 44 | 2.5 m × 4.8 m × 1.6 m | 7.2 KB |

## Bushes, grass and rocks

![Mosaic: bushes, grass and rocks, 10 low poly models](docs/natureza-arbustos-capim-e-pedras.jpg)

The small stuff of the roadside and the waterside. The grass has 12 triangles: you can scatter it by the thousands.

| Preview | Model | Description | Triangles | Dimensions | Size |
|---|---|---|---|---|---|
| <img src="previas/arbusto_verde.png" width="130" alt="Green bush, low poly nature and roadside model: rounded shrub"> | **Green bush**<br>[`arbusto_verde.glb`](modelos/arbusto_verde.glb) | Rounded shrub | 40 | 1.9 m × 1.2 m × 1.5 m | 6.7 KB |
| <img src="previas/arbusto_escuro.png" width="130" alt="Dark bush, low poly nature and roadside model: dark green shrub"> | **Dark bush**<br>[`arbusto_escuro.glb`](modelos/arbusto_escuro.glb) | Dark green shrub | 40 | 1.9 m × 1.2 m × 1.5 m | 6.7 KB |
| <img src="previas/arbusto_seco.png" width="130" alt="Dry bush, low poly nature and roadside model: dry shrub of the savanna and the desert"> | **Dry bush**<br>[`arbusto_seco.glb`](modelos/arbusto_seco.glb) | Dry shrub of the savanna and the desert | 40 | 1.9 m × 1.2 m × 1.5 m | 6.7 KB |
| <img src="previas/arbusto_com_neve.png" width="130" alt="Snowy bush, low poly nature and roadside model: shrub with snow on top"> | **Snowy bush**<br>[`arbusto_com_neve.glb`](modelos/arbusto_com_neve.glb) | Shrub with snow on top | 60 | 1.9 m × 1.2 m × 1.5 m | 9.3 KB |
| <img src="previas/capim_verde.png" width="130" alt="Green grass, low poly nature and roadside model: grass tuft (12 triangles)"> | **Green grass**<br>[`capim_verde.glb`](modelos/capim_verde.glb) | Grass tuft (12 triangles) | 12 | 39 cm × 1.1 m × 55 cm | 3.1 KB |
| <img src="previas/capim_seco.png" width="130" alt="Dry grass, low poly nature and roadside model: dry grass tuft"> | **Dry grass**<br>[`capim_seco.glb`](modelos/capim_seco.glb) | Dry grass tuft | 12 | 39 cm × 1.1 m × 55 cm | 3.1 KB |
| <img src="previas/junco.png" width="130" alt="Reeds, low poly nature and roadside model: waterside reeds with seed heads"> | **Reeds**<br>[`junco.glb`](modelos/junco.glb) | Waterside reeds with seed heads | 48 | 48 cm × 1.7 m × 36 cm | 7.7 KB |
| <img src="previas/pedra.png" width="130" alt="Rock, low poly nature and roadside model: flattened rock"> | **Rock**<br>[`pedra.glb`](modelos/pedra.glb) | Flattened rock | 20 | 1.8 m × 95 cm × 1.4 m | 4.1 KB |
| <img src="previas/pedra_grande.png" width="130" alt="Large rock, low poly nature and roadside model: two large boulders together"> | **Large rock**<br>[`pedra_grande.glb`](modelos/pedra_grande.glb) | Two large boulders together | 40 | 4.6 m × 2.7 m × 3.7 m | 6.7 KB |
| <img src="previas/pedra_com_neve.png" width="130" alt="Snowy rock, low poly nature and roadside model: rock with snow on top"> | **Snowy rock**<br>[`pedra_com_neve.glb`](modelos/pedra_com_neve.glb) | Rock with snow on top | 40 | 1.8 m × 96 cm × 1.4 m | 6.7 KB |

## Farm and roadside

![Mosaic: farm and roadside, 12 low poly models](docs/natureza-sitio-e-beira-de-estrada.jpg)

The farm buildings of the open world and the signs that warn of narrow bridges and fords. The small farmhouses, the barn and the country cabin have a stone foundation that reaches below the ground, to sit on uneven terrain. The windmill blades are a separate mesh, to rotate around the Z axis that passes through the hub (y = 10.6 m, z = 0.6 m).

| Preview | Model | Description | Triangles | Dimensions | Size |
|---|---|---|---|---|---|
| <img src="previas/casinha_de_sitio.png" width="130" alt="Small farmhouse, low poly nature and roadside model: farmhouse with a gable roof and a chimney"> | **Small farmhouse**<br>[`casinha_de_sitio.glb`](modelos/casinha_de_sitio.glb) | Farmhouse with a gable roof and a chimney | 92 | 6.8 m × 5.8 m × 5.8 m | 13.3 KB |
| <img src="previas/casinha_azul.png" width="130" alt="Blue small house, low poly nature and roadside model: the same small house in blue"> | **Blue small house**<br>[`casinha_azul.glb`](modelos/casinha_azul.glb) | The same small house in blue | 92 | 6.8 m × 5.8 m × 5.8 m | 13.3 KB |
| <img src="previas/celeiro.png" width="130" alt="Barn, low poly nature and roadside model: red wooden barn with a sheet-metal roof"> | **Barn**<br>[`celeiro.glb`](modelos/celeiro.glb) | Red wooden barn with a sheet-metal roof | 112 | 10.6 m × 8.4 m × 8.8 m | 21.6 KB |
| <img src="previas/caixa_dagua.png" width="130" alt="Water tank, low poly nature and roadside model: blue water tank on a four-legged tower"> | **Water tank**<br>[`caixa_dagua.glb`](modelos/caixa_dagua.glb) | Blue water tank on a four-legged tower | 112 | 2.6 m × 9.4 m × 2.8 m | 15.9 KB |
| <img src="previas/porteira.png" width="130" alt="Farm gate, low poly nature and roadside model: open wooden farm gate between two fence posts"> | **Farm gate**<br>[`porteira.glb`](modelos/porteira.glb) | Open wooden farm gate between two fence posts | 96 | 4.8 m × 2.2 m × 4.2 m | 16.7 KB |
| <img src="previas/poste_de_madeira.png" width="130" alt="Wooden utility pole, low poly nature and roadside model: rural pole with a crossarm and insulators"> | **Wooden utility pole**<br>[`poste_de_madeira.glb`](modelos/poste_de_madeira.glb) | Rural pole with a crossarm and insulators | 96 | 1.8 m × 8.6 m × 30 cm | 17.9 KB |
| <img src="previas/placa_ponte_estreita.png" width="130" alt="Narrow bridge sign, low poly nature and roadside model: diamond-shaped warning sign: narrow bridge"> | **Narrow bridge sign**<br>[`placa_ponte_estreita.glb`](modelos/placa_ponte_estreita.glb) | Diamond-shaped warning sign: narrow bridge | 120 | 1.3 m × 2.9 m × 14 cm | 16.9 KB |
| <img src="previas/placa_vau.png" width="130" alt="Ford sign, low poly nature and roadside model: diamond-shaped warning sign: flooded road (ford)"> | **Ford sign**<br>[`placa_vau.glb`](modelos/placa_vau.glb) | Diamond-shaped warning sign: flooded road (ford) | 168 | 1.3 m × 2.9 m × 14 cm | 23.1 KB |
| <img src="previas/silo.png" width="130" alt="Metal silo, low poly nature and roadside model: galvanized sheet silo with bands, conical roof, vent, caged ladder and discharge chute"> | **Metal silo**<br>[`silo.glb`](modelos/silo.glb) | Galvanized sheet silo with bands, conical roof, vent, caged ladder and discharge chute | 1,200 | 6.7 m × 12.6 m × 6.7 m | 158.2 KB |
| <img src="previas/silo_par.png" width="130" alt="Pair of silos, low poly nature and roadside model: two silos with the grain elevator in the middle and the sloped conveyor"> | **Pair of silos**<br>[`silo_par.glb`](modelos/silo_par.glb) | Two silos with the grain elevator in the middle and the sloped conveyor | 2,482 | 13.1 m × 13.8 m × 11.3 m | 323.4 KB |
| <img src="previas/moinho_de_vento.png" width="130" alt="Farm windmill, low poly nature and roadside model: water pump windmill on a lattice tower, 16 blades, tail vane and round trough"> | **Farm windmill**<br>[`moinho_de_vento.glb`](modelos/moinho_de_vento.glb) | Water pump windmill on a lattice tower, 16 blades, tail vane and round trough | 1,712 | 6.3 m × 13.0 m × 6.8 m | 229.6 KB |
| <img src="previas/cabana_de_campo.png" width="130" alt="Country cabin, low poly nature and roadside model: wooden cabin with a covered porch, green sheet-metal roof, stone chimney and firewood"> | **Country cabin**<br>[`cabana_de_campo.glb`](modelos/cabana_de_campo.glb) | Wooden cabin with a covered porch, green sheet-metal roof, stone chimney and firewood | 2,310 | 8.2 m × 7.2 m × 9.0 m | 308.3 KB |

## Road, bridges and dam

![Mosaic: road, bridges and dam, 7 low poly models](docs/natureza-estrada-pontes-e-represa.jpg)

Start and finish gantries for the stages (the road passes between the towers, along Z), bridges designed over a straight road (the road surface does not come with them: the deck sits 3 cm below it, with the origin at road level and the piers going down to the riverbed), the concrete dam with the control house, the stone arch bridge (span along X, for ditches and narrow streams) and the 6 m retaining wall module (in the game it goes in a row at the foot of embankments, stretched in height).

| Preview | Model | Description | Triangles | Dimensions | Size |
|---|---|---|---|---|---|
| <img src="previas/portico_de_largada.png" width="130" alt="Start gantry, low poly nature and roadside model: blue truss gantry with a start banner, floodlights and pennants (10.4 m road)"> | **Start gantry**<br>[`portico_de_largada.glb`](modelos/portico_de_largada.glb) | Blue truss gantry with a LARGADA (start) banner, floodlights and pennants (10.4 m road) | 3,060 | 11.5 m × 7.3 m × 1.1 m | 425.6 KB |
| <img src="previas/portico_de_chegada.png" width="130" alt="Finish gantry, low poly nature and roadside model: red truss gantry with a finish banner"> | **Finish gantry**<br>[`portico_de_chegada.glb`](modelos/portico_de_chegada.glb) | Red truss gantry with a CHEGADA (finish) banner | 3,060 | 11.5 m × 7.3 m × 1.1 m | 426.6 KB |
| <img src="previas/ponte_de_concreto.png" width="130" alt="Concrete bridge, low poly nature and roadside model: 28 m bridge: deck, parapets, piers and abutments (8.4 m roadway)"> | **Concrete bridge**<br>[`ponte_de_concreto.glb`](modelos/ponte_de_concreto.glb) | 28 m bridge: deck, parapets, piers and abutments (8.4 m roadway) | 552 | 10.0 m × 6.7 m × 32.2 m | 72.6 KB |
| <img src="previas/ponte_de_madeira.png" width="130" alt="Wooden bridge, low poly nature and roadside model: 20 m bridge: planks, wooden railing, round-log piers (6.4 m roadway)"> | **Wooden bridge**<br>[`ponte_de_madeira.glb`](modelos/ponte_de_madeira.glb) | 20 m bridge: planks, wooden railing, round-log piers (6.4 m roadway) | 792 | 8.0 m × 6.5 m × 24.2 m | 107.5 KB |
| <img src="previas/barragem.png" width="130" alt="Dam, low poly nature and roadside model: 36 m concrete dam with a parapet and a control house"> | **Dam**<br>[`barragem.glb`](modelos/barragem.glb) | 36 m concrete dam with a parapet and a control house | 56 | 36.0 m × 11.5 m × 7.3 m | 8.5 KB |
| <img src="previas/ponte_de_pedra.png" width="130" alt="Stone arch bridge, low poly nature and roadside model: 13 m stone culvert bridge with a 5 m arch, voussoirs, parapets and moss"> | **Stone arch bridge**<br>[`ponte_de_pedra.glb`](modelos/ponte_de_pedra.glb) | 13 m stone culvert bridge with a 5 m arch, voussoirs, parapets and moss | 732 | 13.2 m × 4.7 m × 3.6 m | 99.1 KB |
| <img src="previas/muro_de_contencao.png" width="130" alt="Retaining wall, low poly nature and roadside model: 6 m module of dry-stacked stone wall for embankments, with capstones and drains"> | **Retaining wall**<br>[`muro_de_contencao.glb`](modelos/muro_de_contencao.glb) | 6 m module of dry-stacked stone wall for embankments, with capstones and drains | 352 | 6.0 m × 3.4 m × 1.2 m | 50.1 KB |

## Village, mountain and jungle

![Mosaic: village, mountain and jungle, 12 low poly models](docs/natureza-vilarejo-montanha-e-mata.jpg)

Buildings of the stages and the open world by biome: the abandoned wooden village of the desert, the cabins and shelters of the mountains and the tundra, and the ruins and thatched roofs of the tropical jungle. The ones that sit on uneven terrain have a stone foundation that reaches 1.9 m below the ground; the facade signs come blank.

| Preview | Model | Description | Triangles | Dimensions | Size |
|---|---|---|---|---|---|
| <img src="previas/armazem_velho.png" width="130" alt="Old general store, low poly nature and roadside model: abandoned wooden general store with a tall false front, display windows, blank sign and covered porch"> | **Old general store**<br>[`armazem_velho.glb`](modelos/armazem_velho.glb) | Abandoned wooden general store with a tall false front, display windows, blank sign and covered porch | 1,684 | 8.0 m × 8.8 m × 13.8 m | 227.6 KB |
| <img src="previas/saloon_velho.png" width="130" alt="Old two-storey bar, low poly nature and roadside model: two-storey wooden bar with a stepped facade, swinging doors, porch and a balcony with balusters"> | **Old two-storey bar**<br>[`saloon_velho.glb`](modelos/saloon_velho.glb) | Two-storey wooden bar with a stepped facade, swinging doors, porch and a balcony with balusters | 3,560 | 9.7 m × 11.4 m × 16.1 m | 469.3 KB |
| <img src="previas/casa_de_madeira_velha.png" width="130" alt="Old wooden house, low poly nature and roadside model: small plank house on stumps, collapsed roof, boarded-up windows and a half-open door"> | **Old wooden house**<br>[`casa_de_madeira_velha.glb`](modelos/casa_de_madeira_velha.glb) | Small plank house on stumps, collapsed roof, boarded-up windows and a half-open door | 676 | 6.6 m × 6.5 m × 7.2 m | 96.5 KB |
| <img src="previas/celeiro_seco.png" width="130" alt="Weathered-board barn, low poly nature and roadside model: gambrel-roof barn, gate with an X, hayloft door and gaps"> | **Weathered-board barn**<br>[`celeiro_seco.glb`](modelos/celeiro_seco.glb) | Gambrel-roof barn, gate with an X, hayloft door and gaps | 1,054 | 9.8 m × 9.4 m × 13.8 m | 149.8 KB |
| <img src="previas/torre_dagua_madeira.png" width="130" alt="Wooden water tower, low poly nature and roadside model: stave tank with iron bands on a braced-leg tower, spout and ladder"> | **Wooden water tower**<br>[`torre_dagua_madeira.glb`](modelos/torre_dagua_madeira.glb) | Stave tank with iron bands on a braced-leg tower, spout and ladder | 1,486 | 4.7 m × 12.1 m × 6.5 m | 199.1 KB |
| <img src="previas/cabana_alpina.png" width="130" alt="Mountain cabin, low poly nature and roadside model: stone and wood cabin with a steep roof, gable balcony, shutters, chimney and firewood"> | **Mountain cabin**<br>[`cabana_alpina.glb`](modelos/cabana_alpina.glb) | Stone and wood cabin with a steep roof, gable balcony, shutters, chimney and firewood | 4,202 | 9.5 m × 11.8 m × 8.4 m | 550.3 KB |
| <img src="previas/cabana_alpina_neve.png" width="130" alt="Snowy mountain cabin, low poly nature and roadside model: the same cabin with snow on the roof, on the balcony and in mounds at the foot of the walls"> | **Snowy mountain cabin**<br>[`cabana_alpina_neve.glb`](modelos/cabana_alpina_neve.glb) | The same cabin with snow on the roof, on the balcony and in mounds at the foot of the walls | 4,650 | 10.2 m × 11.8 m × 8.9 m | 608.1 KB |
| <img src="previas/abrigo_de_pedra.png" width="130" alt="Stone shelter, low poly nature and roadside model: shelter with thick walls, slab roof, low door, bench and stone doorframe"> | **Stone shelter**<br>[`abrigo_de_pedra.glb`](modelos/abrigo_de_pedra.glb) | Shelter with thick walls, slab roof, low door, bench and stone doorframe | 784 | 6.1 m × 5.0 m × 4.8 m | 109.7 KB |
| <img src="previas/abrigo_de_pedra_neve.png" width="130" alt="Snowy stone shelter, low poly nature and roadside model: the same shelter covered in snow"> | **Snowy stone shelter**<br>[`abrigo_de_pedra_neve.glb`](modelos/abrigo_de_pedra_neve.glb) | The same shelter covered in snow | 1,068 | 7.7 m × 5.2 m × 5.6 m | 146.4 KB |
| <img src="previas/ruina_de_pedra.png" width="130" alt="Stone ruin, low poly nature and roadside model: broken wall of mossy blocks, old voussoir arch, fallen blocks and vines"> | **Stone ruin**<br>[`ruina_de_pedra.glb`](modelos/ruina_de_pedra.glb) | Broken wall of mossy blocks, old voussoir arch, fallen blocks and vines | 1,024 | 8.5 m × 5.1 m × 5.8 m | 133.4 KB |
| <img src="previas/cabana_de_palha.png" width="130" alt="Thatched hut, low poly nature and roadside model: open hip roof of thatch on round-log posts, plank floor, table, benches and a hammock"> | **Thatched hut**<br>[`cabana_de_palha.glb`](modelos/cabana_de_palha.glb) | Open hip roof of thatch on round-log posts, plank floor, table, benches and a hammock | 480 | 5.6 m × 6.0 m × 5.6 m | 77.8 KB |
| <img src="previas/posto_avancado.png" width="130" alt="Lookout post, low poly nature and roadside model: wooden platform on stilts with a ladder, railing, thatched roof, crates and a lantern"> | **Lookout post**<br>[`posto_avancado.glb`](modelos/posto_avancado.glb) | Wooden platform on stilts with a ladder, railing, thatched roof, crates and a lantern | 922 | 6.0 m × 6.3 m × 6.4 m | 135.2 KB |

## Tunnel and railway

![Mosaic: tunnel and railway, 5 low poly models](docs/natureza-tunel-e-ferrovia.jpg)

The tunnel portal in the rock of the mountain stages (the road enters along +Z through the 12 m opening) and the level crossing: 6.2 m straight track modules to chain together (ballast, sleepers and rails with a 1.6 m gauge), the signal with the saltire cross and the lamps on both sides, and the telegraph pole that follows the line.

| Preview | Model | Description | Triangles | Dimensions | Size |
|---|---|---|---|---|---|
| <img src="previas/boca_de_tunel.png" width="130" alt="Tunnel portal, low poly nature and roadside model: concrete portal with voussoirs, cornice and wing walls in a pierced rock block, with 12 m of tunnel (12 m by 6.3 m opening)"> | **Tunnel portal**<br>[`boca_de_tunel.glb`](modelos/boca_de_tunel.glb) | Concrete portal with voussoirs, cornice and wing walls in a pierced rock block, with 12 m of tunnel (12 m by 6.3 m opening) | 860 | 24.3 m × 10.9 m × 17.2 m | 112.3 KB |
| <img src="previas/modulo_de_trilho.png" width="130" alt="Track module, low poly nature and roadside model: 6.2 m of straight track to chain together: gravel ballast, wooden sleepers and two rails (1.6 m gauge)"> | **Track module**<br>[`modulo_de_trilho.glb`](modelos/modulo_de_trilho.glb) | 6.2 m of straight track to chain together: gravel ballast, wooden sleepers and two rails (1.6 m gauge) | 174 | 4.4 m × 58 cm × 6.2 m | 29.9 KB |
| <img src="previas/modulo_de_trilho_concreto.png" width="130" alt="Track module with concrete sleepers, low poly nature and roadside model: the same 6.2 m module with concrete sleepers"> | **Track module with concrete sleepers**<br>[`modulo_de_trilho_concreto.glb`](modelos/modulo_de_trilho_concreto.glb) | The same 6.2 m module with concrete sleepers | 174 | 4.4 m × 58 cm × 6.2 m | 26.0 KB |
| <img src="previas/sinal_passagem_de_nivel.png" width="130" alt="Level crossing signal, low poly nature and roadside model: pole with a saltire cross, two red lamps on each side, control box and concrete base"> | **Level crossing signal**<br>[`sinal_passagem_de_nivel.glb`](modelos/sinal_passagem_de_nivel.glb) | Pole with a saltire cross, two red lamps on each side, control box and concrete base | 768 | 1.5 m × 4.3 m × 66 cm | 102.5 KB |
| <img src="previas/poste_de_telegrafo.png" width="130" alt="Telegraph pole, low poly nature and roadside model: 6.6 m wooden pole with a crossarm, braces and four insulators"> | **Telegraph pole**<br>[`poste_de_telegrafo.glb`](modelos/poste_de_telegrafo.glb) | 6.6 m wooden pole with a crossarm, braces and four insulators | 152 | 1.7 m × 6.6 m × 27 cm | 25.1 KB |

## Folders

- `modelos/<id>.glb`: one model per file.
- `texturas/`: the kit's 8 textures of 64×64 px (the same ones embedded in the `.glb` files; the signs with text exist only inside the models).
- `previas/<id>.png`: three-quarter view of each model.
- `catalogo.json`: sections, models, descriptions, dimensions, triangles, materials and file paths.
- `docs/`: overall mosaic, section mosaics and the cover.

## How to use the models

- Meters, Y axis up, front facing +Z. The origin sits on the ground, at the foot of the tree, at the center of the building or on the road axis (gantries and bridges).
- The colors are stored as vertex color (with the base darkened near the ground, like baked ambient light); the textures are gray and only add grain. Turn on vertex color in the material if your program does not do it by itself.
- For large forests, draw each model with instancing (one draw call per model) and vary rotation and scale (0.8 to 1.3) per copy.
- The gantries have the banner with text in Portuguese (LARGADA and CHEGADA, "start" and "finish") in the `placa` material: swap the texture to translate it.

Example in JavaScript, with the glTF loader of your 3D web library:

```js
const pinheiro = (await carregadorGltf.loadAsync("modelos/pinheiro.glb")).scene;
pinheiro.traverse((o) => { if (o.isMesh) o.material.vertexColors = true; });
for (let i = 0; i < 200; i++) {
  const p = pinheiro.clone();
  p.position.set(Math.random() * 400 - 200, 0, Math.random() * 400 - 200);
  p.rotation.y = Math.random() * Math.PI * 2;
  cena.add(p);
}
```

## Frequently asked questions

**What format are the models in?**
Binary glTF 2.0 (`.glb`), one file per model, with the mesh, materials and textures embedded. The kit's textures are also available as loose PNG files.

**Can I import them into any game engine or 3D program?**
Yes, into any engine, web library or 3D editor that reads glTF 2.0. The only extension used is the unlit material one (lights and signs), which every glTF reader knows.

**Do the bridges come with the road?**
No: only the deck, the railings, the piers and the abutments. In the game the road surface runs over them, like a ribbon; put your road at the model's y = 0 height.

**Can I use them in a commercial game?**
Yes. The models are in the public domain (CC0 1.0): use, modify and redistribute them without asking for permission or giving credit. Credit is welcome (see [`CITATION.cff`](CITATION.cff)).

**How were they made?**
By code: each model is built from polyhedra, cylinders, cones, boxes and extruded profiles, with vertex color and 64 px textures drawn on a canvas, by the same code that draws the open world and the stages in the game. Every file was exported, opened again and rendered to check it.

## Other collections from the same game

- [Rally car fleet](https://github.com/kayquer/scitizia-frota-64) · [Breakable props](https://github.com/kayquer/scitizia-props-64) · [People](https://github.com/kayquer/scitizia-pessoas-64) · [Wheels and tires](https://github.com/kayquer/scitizia-rodas-64) · [Car parts](https://github.com/kayquer/scitizia-pecas-64) · [Town](https://github.com/kayquer/scitizia-cidade-64)

## License

[CC0 1.0 Universal](LICENSE): public domain.

## How to cite

The citation metadata is in [`CITATION.cff`](CITATION.cff).
