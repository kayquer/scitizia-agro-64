# Scitizia: agro 64 bits — 34 modelos low poly do campo brasileiro em glTF/GLB (CC0)

🇬🇧 [English](README.md) · 🇧🇷 Português · 🇪🇸 [Español](README.es.md)

![Capa: usina de cana, treminhão, colhedoras, trator, pulverizador, pivô central, avião agrícola e drone low poly sobre a grama](docs/capa-agro-64.jpg)

![Mosaico com os 34 modelos do pacote](docs/todos.jpg)

**Scitizia: agro 64 bits** é um pacote gratuito de 34 modelos low poly do agro brasileiro, com o visual retrô dos consoles de 64 bits: a usina de cana, o treminhão canavieiro, a colhedora de cana e o transbordo, a colhedora de grãos, a carreta graneleira, o trator com plantadeira, o pulverizador autopropelido, o avião agrícola, o drone de pulverização e o pivô central, além de armazém, secador, silo-bolsa, trem graneleiro, curral, caminhão boiadeiro, terreiro e tulha de café, viveiro de mudas e a beira de estrada rural (venda, capela, escola e borracharia). São os mesmos modelos das lavouras e estradas do jogo de rali **Kaltror Rally**, montados pelo próprio código do jogo. Nomes genéricos, sem marca de fabricante; placas em branco.

⬇️ **[Baixe o zip na página do pacote](https://kkyqr.itch.io/scitizia-agro-64)** (grátis, doação opcional)

## Resumo

| | |
|---|---|
| Modelos | 34: cana (4) · grãos (7) · pecuária (5) · café (4) · mudas (2) · máquinas (5) · aéreo (2) · beira de estrada rural (5) |
| Formato | glTF 2.0 binário (`.glb`), um modelo por arquivo, texturas embutidas (também soltas em `texturas/`) |
| Triângulos | 104 a 8.364 por modelo |
| Tamanho | 17,7 a 1.093,8 KB por arquivo |
| Materiais | cor por vértice com sombreado assado e texturas cinza de 64×64 px (chapa, metal, madeira, lona, pneu...) |
| Escala e eixos | metros, Y para cima, frente em +Z, origem no chão no centro do modelo |
| Lista dos modelos | [`dados.json`](dados.json) |
| Autor | Kayque Rotondo |
| Licença | domínio público, [CC0 1.0](LICENSE) |

## Como usar

- As cores estão na cor por vértice: ligue a cor por vértice no material se o seu programa não ligar sozinho.
- As construções (armazém, terreiro, tulha, casas da beira de estrada, usina) têm uma fundação que desce até 1,9 m abaixo do chão, para assentar em terreno irregular; o chão fica em y = 0.
- O pivô central é um lance só; no campo, repita o lance e a torre móvel ao longo de +X (lances de 48 a 56 m).

## Cana

![Cana](docs/cana.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/usina_de_cana.png" width="120" alt="Usina de cana"> | **Usina de cana**<br>[`usina_de_cana.glb`](modelos/usina_de_cana.glb) | Usina de açúcar e etanol: moenda em galpão comprido, caldeira com duas chaminés de tijolo, destilaria com tanques e colunas, pilha de bagaço com a esteira e um reboque de cana na mesa alimentadora | 5.428 | 59,1 × 44,6 × 38,1 m | 717,7 KB |
| <img src="previas/caminhao_canavieiro.png" width="120" alt="Caminhão canavieiro (treminhão)"> | **Caminhão canavieiro (treminhão)**<br>[`caminhao_canavieiro.glb`](modelos/caminhao_canavieiro.glb) | Cavalo mecânico com dois reboques de gaiola carregados de cana picada, montado inteiro (26 m) | 8.364 | 3,0 × 4,1 × 25,9 m | 1.093,8 KB |
| <img src="previas/colhedora_de_cana.png" width="120" alt="Colhedora de cana"> | **Colhedora de cana**<br>[`colhedora_de_cana.glb`](modelos/colhedora_de_cana.glb) | Colhedora de esteiras com divisores de linha em espiral, cortador de pontas, cabine na frente, extrator de palha e o elevador de descarga para o lado direito | 1.046 | 4,8 × 5,5 × 11,0 m | 144,6 KB |
| <img src="previas/transbordo_de_cana.png" width="120" alt="Transbordo de cana"> | **Transbordo de cana**<br>[`transbordo_de_cana.glb`](modelos/transbordo_de_cana.glb) | Trator puxando o carrinho alto de caçamba basculante cheio de cana, que acompanha a colhedora | 3.046 | 3,2 × 3,4 × 9,9 m | 408,2 KB |

## Grãos

![Grãos](docs/graos.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/colhedora_de_graos.png" width="120" alt="Colhedora de grãos"> | **Colhedora de grãos**<br>[`colhedora_de_graos.glb`](modelos/colhedora_de_graos.glb) | Colhedora com plataforma de 9,2 m e molinete na frente, tanque de grãos em cima e o tubo descarregador dobrado no lado | 1.604 | 9,3 × 5,0 × 9,5 m | 216,5 KB |
| <img src="previas/colhedora_de_graos_descarregando.png" width="120" alt="Colhedora de grãos descarregando"> | **Colhedora de grãos descarregando**<br>[`colhedora_de_graos_descarregando.glb`](modelos/colhedora_de_graos_descarregando.glb) | A mesma colhedora com o tubo descarregador aberto para a esquerda | 1.604 | 10,3 × 5,0 × 9,5 m | 216,6 KB |
| <img src="previas/carreta_graneleira.png" width="120" alt="Trator com carreta graneleira"> | **Trator com carreta graneleira**<br>[`carreta_graneleira.glb`](modelos/carreta_graneleira.glb) | Trator puxando a carreta graneleira de transbordo, com a rosca de descarga e a lona | 2.406 | 3,7 × 4,0 × 10,5 m | 325,7 KB |
| <img src="previas/armazem_graneleiro.png" width="120" alt="Armazém graneleiro"> | **Armazém graneleiro**<br>[`armazem_graneleiro.glb`](modelos/armazem_graneleiro.glb) | Armazém de chapa galvanizada de 20 × 12 m com telhado de duas águas, portões de correr, ventiladores no alto, moega coberta na frente e a correia subindo pelo lado | 1.792 | 21,4 × 12,0 × 14,9 m | 242,0 KB |
| <img src="previas/secador_de_graos.png" width="120" alt="Secador de grãos"> | **Secador de grãos**<br>[`secador_de_graos.glb`](modelos/secador_de_graos.glb) | Coluna do secador com faixas e coifa, elevador de canecas com as bicas, silo-pulmão ao lado e a fornalha de lenha com a chaminé | 740 | 10,5 × 18,4 × 6,7 m | 106,7 KB |
| <img src="previas/silo_bolsa.png" width="120" alt="Silo-bolsa"> | **Silo-bolsa**<br>[`silo_bolsa.glb`](modelos/silo_bolsa.glb) | Bolsa de plástico branco comprida, deitada no chão, com as marcas da dobra e a terra encostada | 780 | 26,3 × 2,7 × 3,0 m | 105,4 KB |
| <img src="previas/trem_graneleiro.png" width="120" alt="Trem graneleiro"> | **Trem graneleiro**<br>[`trem_graneleiro.glb`](modelos/trem_graneleiro.glb) | Locomotiva diesel de capô comprido e três vagões hopper com a carga de grão, sobre bitola de 1,6 m (58 m) | 1.852 | 3,1 × 4,5 × 59,3 m | 247,3 KB |

## Pecuária

![Pecuária](docs/pecuaria.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/curral.png" width="120" alt="Curral"> | **Curral**<br>[`curral.glb`](modelos/curral.glb) | Curral de tábuas de 16 × 12 m com divisão, porteira aberta, brete com tronco coberto, embarcadouro, cocho de sal e bebedouro | 1.880 | 20,9 × 3,6 × 14,8 m | 253,6 KB |
| <img src="previas/caminhao_boiadeiro.png" width="120" alt="Caminhão boiadeiro"> | **Caminhão boiadeiro**<br>[`caminhao_boiadeiro.glb`](modelos/caminhao_boiadeiro.glb) | Caminhão de carroceria de grades de tábuas com as portas de trás | 4.056 | 3,0 × 4,1 × 13,8 m | 537,8 KB |
| <img src="previas/cocho_de_sal.png" width="120" alt="Cocho de sal"> | **Cocho de sal**<br>[`cocho_de_sal.glb`](modelos/cocho_de_sal.glb) | Cocho de madeira coberto para o sal do gado | 116 | 3,4 × 2,0 × 1,6 m | 21,0 KB |
| <img src="previas/porteira_de_fazenda.png" width="120" alt="Porteira de fazenda"> | **Porteira de fazenda**<br>[`porteira_de_fazenda.glb`](modelos/porteira_de_fazenda.glb) | Porteira de cinco tábuas com o Z, aberta para fora, mourões e o começo das cercas de arame | 236 | 5,6 × 2,2 × 4,1 m | 34,8 KB |
| <img src="previas/mata_burro.png" width="120" alt="Mata-burro"> | **Mata-burro**<br>[`mata_burro.glb`](modelos/mata_burro.glb) | Fosso com trilhos atravessados, vigas de concreto e as alas brancas | 420 | 5,4 × 1,5 × 3,0 m | 57,7 KB |

## Café

![Café](docs/cafe.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/terreiro_de_cafe.png" width="120" alt="Terreiro de café"> | **Terreiro de café**<br>[`terreiro_de_cafe.glb`](modelos/terreiro_de_cafe.glb) | Terreiro de cimento com o café secando em faixas e leiras, lona preta dobrada e rodo de madeira | 688 | 22,0 × 3,5 × 14,0 m | 99,4 KB |
| <img src="previas/terreiro_vazio.png" width="120" alt="Terreiro vazio"> | **Terreiro vazio**<br>[`terreiro_vazio.glb`](modelos/terreiro_vazio.glb) | O mesmo terreiro sem café (época das águas): o cimento, o rodo e a lona dobrada | 532 | 22,0 × 3,5 × 14,0 m | 76,5 KB |
| <img src="previas/secador_de_cafe.png" width="120" alt="Secador de café"> | **Secador de café**<br>[`secador_de_cafe.glb`](modelos/secador_de_cafe.glb) | Secador rotativo de chapa no cavalete sob telheiro de duas águas, fornalha de tijolo com chaminé, moega de carga e sacos de café | 1.036 | 9,0 × 5,5 × 7,1 m | 145,0 KB |
| <img src="previas/tulha.png" width="120" alt="Tulha"> | **Tulha**<br>[`tulha.glb`](modelos/tulha.glb) | Tulha de café com porão de pedra, andar de tábuas, escada de fora e sacos empilhados | 1.548 | 9,8 × 9,6 × 10,3 m | 212,2 KB |

## Mudas

![Mudas](docs/mudas.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/viveiro_de_mudas.png" width="120" alt="Viveiro de mudas"> | **Viveiro de mudas**<br>[`viveiro_de_mudas.glb`](modelos/viveiro_de_mudas.glb) | Viveiro de sombrite com estrutura de madeira, canteiros suspensos de tubetes com mudas e caixa d'água de fibra na torre | 3.428 | 22,5 × 5,5 × 9,9 m | 449,6 KB |
| <img src="previas/talhao_de_mudas.png" width="120" alt="Talhão de mudas"> | **Talhão de mudas**<br>[`talhao_de_mudas.glb`](modelos/talhao_de_mudas.glb) | Solo preparado com as linhas de mudas de eucalipto recém-plantadas em nível | 880 | 24,0 × 1,1 × 18,0 m | 118,4 KB |

## Máquinas

![Máquinas](docs/maquinas.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/trator_com_plantadeira.png" width="120" alt="Trator com plantadeira"> | **Trator com plantadeira**<br>[`trator_com_plantadeira.glb`](modelos/trator_com_plantadeira.glb) | Trator de rodas puxando a plantadeira dobrada para o transporte (3,4 m) | 2.994 | 3,4 × 2,9 × 8,7 m | 398,1 KB |
| <img src="previas/trator_com_plantadeira_aberta.png" width="120" alt="Trator com plantadeira aberta"> | **Trator com plantadeira aberta**<br>[`trator_com_plantadeira_aberta.glb`](modelos/trator_com_plantadeira_aberta.glb) | O mesmo trator com a plantadeira aberta para o plantio: 9 linhas em 4,5 m, caixa de adubo e rodas de apoio | 3.730 | 9,0 × 2,9 × 8,7 m | 493,0 KB |
| <img src="previas/pulverizador_autopropelido.png" width="120" alt="Pulverizador autopropelido"> | **Pulverizador autopropelido**<br>[`pulverizador_autopropelido.glb`](modelos/pulverizador_autopropelido.glb) | Pulverizador de rodas altas com cabine na frente, tanque branco e a barra dobrada nos lados | 1.640 | 3,3 × 4,0 × 6,1 m | 220,0 KB |
| <img src="previas/pulverizador_barra_aberta.png" width="120" alt="Pulverizador com a barra aberta"> | **Pulverizador com a barra aberta**<br>[`pulverizador_barra_aberta.glb`](modelos/pulverizador_barra_aberta.glb) | O mesmo pulverizador com a barra treliçada aberta (30 m) | 1.764 | 30,0 × 4,0 × 6,0 m | 236,0 KB |
| <img src="previas/pivo_central.png" width="120" alt="Pivô central (um lance)"> | **Pivô central (um lance)**<br>[`pivo_central.glb`](modelos/pivo_central.glb) | Torre central, um lance de 50 m com a treliça e os aspersores pendurados, torre móvel de duas rodas e o balanço de 12 m (o braço corre em +X) | 692 | 63,5 × 4,6 × 4,8 m | 94,0 KB |

## Aéreo

![Aéreo](docs/aereo.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/aviao_agricola.png" width="120" alt="Avião agrícola"> | **Avião agrícola**<br>[`aviao_agricola.glb`](modelos/aviao_agricola.glb) | Avião de pulverização de asa baixa de 13 m, um assento, tanque na frente da cabine, barra de bicos no bordo de fuga, trem de pouso fixo e hélice de duas pás com as pontas amarelas | 772 | 13,3 × 3,6 × 9,5 m | 100,9 KB |
| <img src="previas/drone_de_pulverizacao.png" width="120" alt="Drone de pulverização"> | **Drone de pulverização**<br>[`drone_de_pulverizacao.glb`](modelos/drone_de_pulverizacao.glb) | Drone de seis rotores de duas pás com tanque, barra de bicos e pernas de pouso | 844 | 2,7 × 0,9 × 3,0 m | 110,3 KB |

## Beira de estrada rural

![Beira de estrada rural](docs/beira-de-estrada-rural.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previas/venda_de_beira.png" width="120" alt="Venda de beira de estrada"> | **Venda de beira de estrada**<br>[`venda_de_beira.glb`](modelos/venda_de_beira.glb) | Venda com varanda coberta, balcão aberto, placa lisa, moenda de caldo de cana, feixe de cana, banco e tambores | 1.092 | 8,1 × 6,6 × 9,1 m | 152,1 KB |
| <img src="previas/capela.png" width="120" alt="Capela"> | **Capela**<br>[`capela.glb`](modelos/capela.glb) | Capela rural com torre do sino, porta em arco, cruz e o cruzeiro no adro | 1.068 | 6,9 × 13,1 × 12,2 m | 149,0 KB |
| <img src="previas/escola_rural.png" width="120" alt="Escola rural"> | **Escola rural**<br>[`escola_rural.glb`](modelos/escola_rural.glb) | Escola de uma sala com varanda, janelas, mastro e portão do pátio | 1.468 | 14,8 × 9,0 × 13,3 m | 200,6 KB |
| <img src="previas/borracharia.png" width="120" alt="Borracharia"> | **Borracharia**<br>[`borracharia.glb`](modelos/borracharia.glb) | Galpão aberto de alvenaria com cobertura de chapa, pilhas de pneus, compressor, tambor e placa de pneu pintado | 3.900 | 8,3 × 5,8 × 7,2 m | 513,1 KB |
| <img src="previas/placa_de_fazenda.png" width="120" alt="Placa de fazenda"> | **Placa de fazenda**<br>[`placa_de_fazenda.glb`](modelos/placa_de_fazenda.glb) | Placa de entrada de fazenda em branco, sobre dois mourões | 104 | 3,8 × 3,2 × 0,4 m | 17,7 KB |

## Licença

Domínio público ([CC0 1.0](LICENSE)): use, modifique e redistribua, inclusive em projetos comerciais, sem pedir licença nem dar crédito. O crédito a Kayque Rotondo é bem-vindo.
