# Scitizia: 64-bit agro — 34 low poly Brazilian farm models in glTF/GLB (CC0)

🇬🇧 English · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Cover: low poly sugarcane mill, road train, harvesters, tractor, sprayer, center pivot, crop duster plane and drone on grass](docs/capa-agro-64.jpg)

![Mosaic with the 34 models in the pack](docs/todos.jpg)

**Scitizia: 64-bit agro** is a free pack of 34 low poly models of Brazilian farming with the retro look of 64-bit consoles: a sugarcane mill, a sugarcane road train, a sugarcane harvester and haul-out wagon, a combine harvester, a grain cart, a tractor with planter, a self-propelled sprayer, a crop duster plane, a spraying drone and a center pivot, plus a grain warehouse, grain dryer, silo bag, grain train, cattle corral, cattle truck, coffee drying yard and storehouse, a seedling nursery and rural roadside buildings (shop, chapel, school and tire repair shop). They are the same models used in the fields and roads of the rally game **Kaltror Rally**, assembled by the game's own code. Generic designs with no manufacturer branding; signs are blank.

⬇️ **[Download the zip from the pack page](https://kkyqr.itch.io/scitizia-agro-64)** (free, optional donation)

## At a glance

| | |
|---|---|
| Models | 34: sugarcane (4) · grain (7) · cattle (5) · coffee (4) · seedlings (2) · machines (5) · aerial (2) · rural roadside (5) |
| Format | binary glTF 2.0 (`.glb`), one model per file, textures embedded (also as PNG in `texturas/`) |
| Triangles | 104 to 8,364 per model |
| File size | 17.7 to 1,093.8 KB |
| Materials | vertex colors with baked shading and grayscale 64×64 px textures (sheet metal, metal, wood, canvas, tire...) |
| Scale and axes | meters, Y up, front facing +Z, origin on the ground at the center of the model |
| Model list | [`dados.json`](dados.json) |
| Author | Kayque Rotondo |
| License | public domain, [CC0 1.0](LICENSE) |

## How to use

- Colors live in the vertex colors: turn vertex colors on in the material if your program does not do it by itself.
- Buildings (warehouse, drying yard, storehouse, roadside buildings, mill) have a foundation that goes up to 1.9 m below ground, so they sit well on uneven terrain; ground level is y = 0.
- The center pivot is a single span; for a full field, repeat the span and drive tower along +X (spans of 48 to 56 m).

## Sugarcane

![Sugarcane](docs/cana.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/usina_de_cana.png" width="120" alt="Sugarcane mill"> | **Sugarcane mill**<br>[`usina_de_cana.glb`](modelos/usina_de_cana.glb) | Sugar and ethanol mill: long crushing hall, boiler house with two brick chimneys, distillery tanks and columns, bagasse pile with its conveyor and a cane trailer at the feed table | 5,428 | 59.1 × 44.6 × 38.1 m | 717.7 KB |
| <img src="previas/caminhao_canavieiro.png" width="120" alt="Sugarcane road train"> | **Sugarcane road train**<br>[`caminhao_canavieiro.glb`](modelos/caminhao_canavieiro.glb) | Truck tractor with two cage trailers loaded with chopped cane, assembled as one model (26 m) | 8,364 | 3.0 × 4.1 × 25.9 m | 1,093.8 KB |
| <img src="previas/colhedora_de_cana.png" width="120" alt="Sugarcane harvester"> | **Sugarcane harvester**<br>[`colhedora_de_cana.glb`](modelos/colhedora_de_cana.glb) | Tracked harvester with spiral crop dividers, topper, cab at the front, trash extractor and the unloading elevator to the right | 1,046 | 4.8 × 5.5 × 11.0 m | 144.6 KB |
| <img src="previas/transbordo_de_cana.png" width="120" alt="Cane haul-out wagon"> | **Cane haul-out wagon**<br>[`transbordo_de_cana.glb`](modelos/transbordo_de_cana.glb) | Tractor pulling the tall tipping wagon full of cane that runs beside the harvester | 3,046 | 3.2 × 3.4 × 9.9 m | 408.2 KB |

## Grain

![Grain](docs/graos.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/colhedora_de_graos.png" width="120" alt="Combine harvester"> | **Combine harvester**<br>[`colhedora_de_graos.glb`](modelos/colhedora_de_graos.glb) | Combine with a 9.2 m header and reel, grain tank on top and the unloading auger folded along the side | 1,604 | 9.3 × 5.0 × 9.5 m | 216.5 KB |
| <img src="previas/colhedora_de_graos_descarregando.png" width="120" alt="Combine harvester unloading"> | **Combine harvester unloading**<br>[`colhedora_de_graos_descarregando.glb`](modelos/colhedora_de_graos_descarregando.glb) | The same combine with the unloading auger swung out to the left | 1,604 | 10.3 × 5.0 × 9.5 m | 216.6 KB |
| <img src="previas/carreta_graneleira.png" width="120" alt="Tractor with grain cart"> | **Tractor with grain cart**<br>[`carreta_graneleira.glb`](modelos/carreta_graneleira.glb) | Tractor pulling a grain cart with the unloading auger and the cover | 2,406 | 3.7 × 4.0 × 10.5 m | 325.7 KB |
| <img src="previas/armazem_graneleiro.png" width="120" alt="Grain warehouse"> | **Grain warehouse**<br>[`armazem_graneleiro.glb`](modelos/armazem_graneleiro.glb) | 20 × 12 m galvanized sheet warehouse with a gable roof, sliding doors, roof fans, covered intake pit at the front and a conveyor up the side | 1,792 | 21.4 × 12.0 × 14.9 m | 242.0 KB |
| <img src="previas/secador_de_graos.png" width="120" alt="Grain dryer"> | **Grain dryer**<br>[`secador_de_graos.glb`](modelos/secador_de_graos.glb) | Dryer column with bands and hood, bucket elevator with spouts, a holding silo and the wood-fired furnace with its chimney | 740 | 10.5 × 18.4 × 6.7 m | 106.7 KB |
| <img src="previas/silo_bolsa.png" width="120" alt="Silo bag"> | **Silo bag**<br>[`silo_bolsa.glb`](modelos/silo_bolsa.glb) | Long white plastic grain bag lying on the ground, with fold marks and soil along the base | 780 | 26.3 × 2.7 × 3.0 m | 105.4 KB |
| <img src="previas/trem_graneleiro.png" width="120" alt="Grain train"> | **Grain train**<br>[`trem_graneleiro.glb`](modelos/trem_graneleiro.glb) | Long-hood diesel locomotive and three hopper wagons loaded with grain, on 1.6 m gauge (59 m) | 1,852 | 3.1 × 4.5 × 59.3 m | 247.3 KB |

## Cattle

![Cattle](docs/pecuaria.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/curral.png" width="120" alt="Cattle corral"> | **Cattle corral**<br>[`curral.glb`](modelos/curral.glb) | 16 × 12 m board corral with a divider, open gate, covered squeeze chute, loading ramp, salt trough and round water trough | 1,880 | 20.9 × 3.6 × 14.8 m | 253.6 KB |
| <img src="previas/caminhao_boiadeiro.png" width="120" alt="Cattle truck"> | **Cattle truck**<br>[`caminhao_boiadeiro.glb`](modelos/caminhao_boiadeiro.glb) | Truck with a slatted board body and rear doors | 4,056 | 3.0 × 4.1 × 13.8 m | 537.8 KB |
| <img src="previas/cocho_de_sal.png" width="120" alt="Salt trough"> | **Salt trough**<br>[`cocho_de_sal.glb`](modelos/cocho_de_sal.glb) | Covered wooden trough for cattle salt | 116 | 3.4 × 2.0 × 1.6 m | 21.0 KB |
| <img src="previas/porteira_de_fazenda.png" width="120" alt="Farm gate"> | **Farm gate**<br>[`porteira_de_fazenda.glb`](modelos/porteira_de_fazenda.glb) | Five-board gate with the Z brace, swung open, posts and the start of the wire fences | 236 | 5.6 × 2.2 × 4.1 m | 34.8 KB |
| <img src="previas/mata_burro.png" width="120" alt="Cattle grid"> | **Cattle grid**<br>[`mata_burro.glb`](modelos/mata_burro.glb) | Pit with rails laid across, concrete beams and white wing posts | 420 | 5.4 × 1.5 × 3.0 m | 57.7 KB |

## Coffee

![Coffee](docs/cafe.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/terreiro_de_cafe.png" width="120" alt="Coffee drying yard"> | **Coffee drying yard**<br>[`terreiro_de_cafe.glb`](modelos/terreiro_de_cafe.glb) | Concrete yard with coffee drying in strips and windrows, a folded black tarp and a wooden rake | 688 | 22.0 × 3.5 × 14.0 m | 99.4 KB |
| <img src="previas/terreiro_vazio.png" width="120" alt="Empty drying yard"> | **Empty drying yard**<br>[`terreiro_vazio.glb`](modelos/terreiro_vazio.glb) | The same yard without coffee (rainy season): concrete, rake and folded tarp | 532 | 22.0 × 3.5 × 14.0 m | 76.5 KB |
| <img src="previas/secador_de_cafe.png" width="120" alt="Coffee dryer"> | **Coffee dryer**<br>[`secador_de_cafe.glb`](modelos/secador_de_cafe.glb) | Rotary sheet-metal drum on a stand under a gable shed, brick furnace with chimney, loading hopper and coffee sacks | 1,036 | 9.0 × 5.5 × 7.1 m | 145.0 KB |
| <img src="previas/tulha.png" width="120" alt="Coffee storehouse"> | **Coffee storehouse**<br>[`tulha.glb`](modelos/tulha.glb) | Two-storey coffee storehouse: stone basement, board upper floor, outside stairs and stacked sacks | 1,548 | 9.8 × 9.6 × 10.3 m | 212.2 KB |

## Seedlings

![Seedlings](docs/mudas.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/viveiro_de_mudas.png" width="120" alt="Seedling nursery"> | **Seedling nursery**<br>[`viveiro_de_mudas.glb`](modelos/viveiro_de_mudas.glb) | Shade-cloth nursery on a wooden frame, raised beds of seedling tubes and a fiberglass water tank on a tower | 3,428 | 22.5 × 5.5 × 9.9 m | 449.6 KB |
| <img src="previas/talhao_de_mudas.png" width="120" alt="Seedling plot"> | **Seedling plot**<br>[`talhao_de_mudas.glb`](modelos/talhao_de_mudas.glb) | Prepared soil with rows of freshly planted eucalyptus seedlings on the contour | 880 | 24.0 × 1.1 × 18.0 m | 118.4 KB |

## Machines

![Machines](docs/maquinas.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/trator_com_plantadeira.png" width="120" alt="Tractor with planter"> | **Tractor with planter**<br>[`trator_com_plantadeira.glb`](modelos/trator_com_plantadeira.glb) | Wheeled tractor pulling the planter folded for transport (3.4 m) | 2,994 | 3.4 × 2.9 × 8.7 m | 398.1 KB |
| <img src="previas/trator_com_plantadeira_aberta.png" width="120" alt="Tractor with open planter"> | **Tractor with open planter**<br>[`trator_com_plantadeira_aberta.glb`](modelos/trator_com_plantadeira_aberta.glb) | The same tractor with the planter unfolded: 9 rows over 4.5 m, fertilizer hopper and gauge wheels | 3,730 | 9.0 × 2.9 × 8.7 m | 493.0 KB |
| <img src="previas/pulverizador_autopropelido.png" width="120" alt="Self-propelled sprayer"> | **Self-propelled sprayer**<br>[`pulverizador_autopropelido.glb`](modelos/pulverizador_autopropelido.glb) | High-clearance sprayer with the cab at the front, white tank and the boom folded along the sides | 1,640 | 3.3 × 4.0 × 6.1 m | 220.0 KB |
| <img src="previas/pulverizador_barra_aberta.png" width="120" alt="Sprayer with open boom"> | **Sprayer with open boom**<br>[`pulverizador_barra_aberta.glb`](modelos/pulverizador_barra_aberta.glb) | The same sprayer with the truss boom open (30 m) | 1,764 | 30.0 × 4.0 × 6.0 m | 236.0 KB |
| <img src="previas/pivo_central.png" width="120" alt="Center pivot (one span)"> | **Center pivot (one span)**<br>[`pivo_central.glb`](modelos/pivo_central.glb) | Pivot point tower, a 50 m span with truss and hanging sprinklers, a two-wheel drive tower and the 12 m overhang (the arm runs along +X) | 692 | 63.5 × 4.6 × 4.8 m | 94.0 KB |

## Aerial

![Aerial](docs/aereo.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/aviao_agricola.png" width="120" alt="Crop duster plane"> | **Crop duster plane**<br>[`aviao_agricola.glb`](modelos/aviao_agricola.glb) | Low-wing 13 m single-seat spray plane, hopper ahead of the cockpit, spray boom on the trailing edge, fixed landing gear and a two-blade propeller with yellow tips | 772 | 13.3 × 3.6 × 9.5 m | 100.9 KB |
| <img src="previas/drone_de_pulverizacao.png" width="120" alt="Spraying drone"> | **Spraying drone**<br>[`drone_de_pulverizacao.glb`](modelos/drone_de_pulverizacao.glb) | Six-rotor drone with two-blade propellers, tank, spray bar and landing legs | 844 | 2.7 × 0.9 × 3.0 m | 110.3 KB |

## Rural roadside

![Rural roadside](docs/beira-de-estrada-rural.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previas/venda_de_beira.png" width="120" alt="Roadside shop"> | **Roadside shop**<br>[`venda_de_beira.glb`](modelos/venda_de_beira.glb) | Small shop with a covered porch, open counter, blank sign, cane juice press, cane bundle, bench and drums | 1,092 | 8.1 × 6.6 × 9.1 m | 152.1 KB |
| <img src="previas/capela.png" width="120" alt="Chapel"> | **Chapel**<br>[`capela.glb`](modelos/capela.glb) | Rural chapel with bell tower, arched door, cross and a wayside cross in the churchyard | 1,068 | 6.9 × 13.1 × 12.2 m | 149.0 KB |
| <img src="previas/escola_rural.png" width="120" alt="Rural school"> | **Rural school**<br>[`escola_rural.glb`](modelos/escola_rural.glb) | One-room school with porch, windows, flagpole and yard gate | 1,468 | 14.8 × 9.0 × 13.3 m | 200.6 KB |
| <img src="previas/borracharia.png" width="120" alt="Tire repair shop"> | **Tire repair shop**<br>[`borracharia.glb`](modelos/borracharia.glb) | Open masonry shed with a sheet roof, tire stacks, compressor, drum and a painted tire sign | 3,900 | 8.3 × 5.8 × 7.2 m | 513.1 KB |
| <img src="previas/placa_de_fazenda.png" width="120" alt="Farm sign"> | **Farm sign**<br>[`placa_de_fazenda.glb`](modelos/placa_de_fazenda.glb) | Blank farm entrance sign on two posts | 104 | 3.8 × 3.2 × 0.4 m | 17.7 KB |

## License

Public domain ([CC0 1.0](LICENSE)): use, modify and redistribute, including in commercial projects, without asking permission or giving credit. Credit to Kayque Rotondo is welcome.
