# Chofer

**Uma estrada, um carro e nenhuma pressa.**

Jogo 3D de direção que roda no navegador, no computador e no celular, com estrada sem fim e campeonato de corrida.

**Criado por Jonathan Felix**

## Como jogar

Abra o `index.html` em um navegador atual. É necessário ter internet, pois a biblioteca 3D e a fonte são carregadas de fora. Não há instalação.

No menu, escolha modo, veículo, cenário, horário, câmbio e controles, e clique em **Ligar o motor**.

## Manual

### Modos
- **Solitário:** estrada sem fim, com curvas aleatórias. Mostra a distância percorrida e guarda o recorde no navegador.
- **Corrida:** 5 adversários, 5 fases de 3 voltas. Termine entre os 3 primeiros para avançar. Caso contrário, a fase é repetida.

### Veículos
| Veículo | Velocidade máxima | Marchas |
|---|---|---|
| Sandero branco | 200 km/h | 5 |
| Gol G6 cinza | 220 km/h | 5 |
| Toyota Supra | 350 km/h | 6 |
| Honda Civic | 300 km/h | 6 |
| Scania 113H | 160 km/h | 5 |

### Cenários
Estrada arborizada, tempestade (chuva, raios e trovões), deserto e pista de corrida. Todos podem ser jogados de dia ou de noite. À noite, ligue os faróis.

### Controles no computador
| Ação | Tecla |
|---|---|
| Acelerar | W ou ↑ |
| Frear (parado: ré) | S ou ↓ |
| Virar o volante | A/D ou ←/→ |
| Subir / descer marcha | E / Q |
| Nitro | Espaço |
| Trocar a visão (externa ou 1ª pessoa) | V |
| Faróis | F |
| Dia / noite | N |
| Música | M |
| Voltar ao menu | Esc |

### Controles no celular
- Lado esquerdo: arraste o volante para os lados.
- Lado direito: **Acelerar**, **Freio**, **Nitro**, **Marcha +** e **Marcha −**.
- Parte superior: **Faróis**, **Noite/Dia**, **Visão**, **Música** e **Menu**.

### Câmbio
- **Manual:** cada marcha tem um limite de velocidade. Suba a marcha para continuar acelerando.
- **Automático:** as trocas são feitas pelo jogo.

### Nitro e turbo (modo Corrida)
- Os cilindros azuis acumulam nitro (até 3 cargas).
- As faixas no chão dão um impulso imediato.
- Durante o impulso, a máxima pode ser ultrapassada em até 10%.

### Painel e mapa
Conta-giros, velocímetro, marcha engatada e minimapa.

### Batidas
Ao bater no cenário, bater forte em um adversário ou se afastar demais da estrada, o carro volta ao centro da pista, sem perder a corrida. Sair um pouco do asfalto apenas reduz a velocidade.

## Desenvolvimento

### Tecnologias
- HTML, CSS e JavaScript em um único arquivo.
- [Three.js](https://threejs.org) r128 para o 3D.
- Canvas 2D para texturas, painel e minimapa.
- Web Audio API para motor, chuva, trovões e música, todos sintetizados.

### Arquitetura
| Parte | Funções principais | O que faz |
|---|---|---|
| Veículos | `car`, `casco`, `wheel` | Monta as carrocerias por código, com pintura reflexiva |
| Estrada | `path`, `track`, `ribbon` | Gera a estrada infinita e os circuitos fechados |
| Cenário | `prop`, `scenery`, `env` | Árvores, cactos, arquibancadas, clima e iluminação |
| Física | dentro de `loop` | Direção livre, marchas, ré, colisões e adversários |
| Interface | `painel`, `mapa`, `menu` | Instrumentos, minimapa e telas |
| Som | `audio` | Motor, chuva e trilha |

### Evolução
1. **Primeira versão:** dois modos, cinco veículos, quatro cenários, dia e noite, 1ª pessoa, som e controles para PC e celular.
2. **Segunda versão:** minimapa, máximas por veículo, painel com RPM e marchas, batidas com retorno à pista e carros remodelados.
3. **Terceira versão:** direção totalmente livre, câmbio manual, ré e créditos.

### Limitações conhecidas
- Os carros são modelos estilizados, desenhados por código, sem logotipos.
- As colisões são aproximadas.
- A validação de atalhos no circuito é simples.
- Falta um ciclo completo de testes em diferentes aparelhos.

### Próximas ideias
- Carregar modelos 3D em `.glb` com licença de uso.
- Ajustar a sensibilidade do volante.
- Multijogador entre colegas.

## Publicar no GitHub Pages
1. Crie um repositório chamado `chofer`.
2. Envie `index.html` e `README.md` para a branch `main`.
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde alguns minutos. O endereço será `https://SEU-USUARIO.github.io/chofer/`.

## Créditos
**Jonathan Felix:** criação e direção do jogo.

Os nomes de veículos e marcas pertencem aos respectivos donos. Este projeto não tem vínculo com as fabricantes.
