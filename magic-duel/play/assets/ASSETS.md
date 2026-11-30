# Assets do Magic Duel: referência para renderização

Tudo em `assets/` é carregado em runtime pelo libGDX. Licenças em [CREDITS.md](CREDITS.md). Total: cerca de 2,6 MB (a música ocupa 2,1 MB).

## Atlas: `atlas/game.atlas` + `atlas/game.png`

Uma única página de 512×256 RGBA8888, em `filter: Nearest,Nearest` (pixel art), com 156 quadros em 84 nomes. Cada região tem 1 px de extrusão e mais 1 px de espaço, então desenhar em posições subpixel não vaza o vizinho. Carregue com `new TextureAtlas("atlas/game.atlas")`. Para animações use `atlas.findRegions("aurora_idle")`, que vem ordenado por `index`. Para o 9-patch use `atlas.createPatch("panel")`.

### Personagens (todos os quadros têm 16×28)

Os quadros estão alinhados por baixo: os pés ficam na última linha (y = 27 na imagem) e o corpo, centralizado em x. Origem sugerida: centro-base, `(8, 0)` no y-up do libGDX. Os sprites **olham para a direita**; para virar, use `flip`/scaleX negativo. A arte é de 16 px; escale por inteiros (×3, ×4…).

| id | Tema | Regiões | Base | Cores sugeridas para o feitiço (claro / escuro) |
| --- | --- | --- | --- | --- |
| `aurora` | maga de gelo/lua | `aurora_idle` (4), `aurora_run` (4), `aurora_hit` (1) | wizzard_f recolorida | `#8EE3EF` / `#5B6EE1` |
| `ignis` | mago de fogo | `ignis_idle` (4), `ignis_run` (4), `ignis_hit` (1) | wizzard_m recolorido | `#FFD35A` / `#F08A2A` |
| `grok` | personagem "Zumbi", tóxico (só o nome mudou; a arte continua a do xamã orc) | `grok_idle` (4), `grok_run` (4), `grok_hit` (1) | orc_shaman | `#E4FF3A` / `#4F7A3C` (verde tóxico) |
| `professor` | professor universitário (baixinho, polo aberta, com livro) | `professor_idle` (4), `professor_run` (4), `professor_hit` (1) | pixel art original (`tools/professor.py`) | `#9CC8F0` / `#D04A3A` (camisa azul / livro vermelho) |
| `nyx` | necromante, sombra | `nyx_idle` (4), `nyx_run` (4), `nyx_hit` (1) | necromancer | `#E07AF0` / `#9F294E` |

- O `*_hit` tem um quadro só, com `index: 0`. Os de Grok, Nyx e Professor são gerados: corpo levantado 2 px e clareado (o professor também recua e fecha os olhos). Combine com um flash branco ou um tint no renderer.
- **Professor**: os quadros `professor_idle/run/hit` **não são desenhados por este pipeline**. Quem gera é o `tools/professor.py`, que grava `art/professor/professor_<anim>_<i>.png`; o `tools/build_frames.py` só copia esses PNGs (e aborta se faltar algum). Assim, reempacotar o atlas nunca traz um Professor antigo de volta. Para mudar o personagem: `python -I tools/professor.py` e depois reempacote.
- Nyx (necromante) flutua: `nyx_run` usa os mesmos 4 quadros de `nyx_idle`. Toque o run mais rápido.
- Tempos sugeridos por quadro: idle 0,15 s, run 0,09 s.

### Arena (tiles de 16×16, exceto onde indicado)

| Região | Quadros | Tamanho | Uso |
| --- | --- | --- | --- |
| `floor` | 8 | 16×16 | piso; o `floor` index 0 é o liso (use em ~55% das células) e os índices 1–7 são variações com rachaduras |
| `wall_mid`, `wall_left`, `wall_right` | 1 | 16×16 | face de tijolos da parede do fundo (meio, ponta esquerda, ponta direita) |
| `wall_top`, `wall_top_left`, `wall_top_right` | 1 | 16×16 | borda superior da parede; vai na linha **acima** de `wall_mid` (só os 4–5 px de baixo do tile são opacos) |
| `wall_side_left`, `wall_side_right` | 1 | 16×16 | parede lateral vista de cima (faixa vertical fina) |
| `wall_corner_top_left/right`, `wall_corner_bottom_left/right` | 1 | 16×16 | cantos da moldura lateral |
| `edge_down` | 1 | 16×16 | sombra de borda/fosso: serve para marcar a fronteira entre as telas |
| `torch` | 4 | 16×16 | tocha de parede animada (0,12 s por quadro), desenhada sobre `wall_mid`; combine com um brilho `fx_orb_big` laranja aditivo |
| `banner_red`, `banner_blue`, `banner_green`, `banner_yellow` | 1 | 16×16 | estandartes de parede (cor do time) |
| `fountain_top` + `fountain_mid_blue/red` (3) + `fountain_basin_blue/red` (3) | — | 16×16 | fonte de parede animada (empilhe topo, meio e bacia; 0,15 s por quadro) |
| `column` | 1 | 16×48 | coluna (obstáculo/decoração) |
| `crate` | 1 | 16×24 | caixote |
| `skull` | 1 | 16×16 | caveira no chão (decoração) |
| `floor_spikes` | 4 | 16×16 | espinhos que sobem (perigo opcional, 0,2 s por quadro) |
| `flask_red`, `flask_blue`, `flask_green`, `flask_yellow` | 1 | 16×16 | poções grandes, ícones de power-up (vida, escudo, velocidade, tiro triplo…) |

### UI

| Região | Tamanho | Notas |
| --- | --- | --- |
| `panel` | 24×24 | 9-patch `split: 6,6,6,6`; pedra violeta escura com rebites dourados |
| `button`, `button_down` | 24×20 | 9-patch `split: 5,5,6,7`; botão violeta; o `_down` tem a face 3 px mais baixa (efeito de pressionado) |
| `button_white`, `button_white_down` | 24×20 | mesmos splits, em tons de cinza para **tingir** (por exemplo vermelho no FIRE, azul no DASH) |
| `heart_full`, `heart_half`, `heart_empty` | 13×12 | vida no HUD |
| `icon_fire`, `icon_dash`, `icon_ward` | 16×17 | glifos brancos com contorno escuro; tingíveis |
| `joystick_base` | 48×48 | anel semitransparente com marcas de direção |
| `joystick_knob` | 22×22 | botão sombreado em cinza; tingível |
| `rune` | 12×12, 4 quadros | cristal de power-up girando, em cinza (tinja pelo tipo); 0,15 s por quadro |
| `white` | 1×1 | preenchimento sólido (retângulos, barras, flash de tela) |

### Draft de upgrades, paisagem e tutorial

**Ícones de upgrade (`upg_0` … `upg_11`, 16×16, coloridos: não tinja).** São regiões **avulsas, com nome literal** (index −1). Use `assets.region("upg_" + id)` ou `atlas.findRegion("upg_3")`. **Não** use `findRegions("upg")`. Cada ícone tem silhueta e matiz próprios e contorno escuro de 1 px, e fica legível a 1×.

| id | Região | Nome | Desenho | Cor dominante |
| --- | --- | --- | --- | --- |
| 0 | `upg_0` | RICOCHETE | flecha que bate numa parede de pedra e volta | laranja |
| 1 | `upg_1` | ECO | orbe sólido e o "eco" menor e apagado atrás | ciano |
| 2 | `upg_2` | ESPELHO | escudo-espelho prateado com uma flecha indo e outra voltando | prata |
| 3 | `upg_3` | PAVIO CURTO | ampulheta dourada com linhas de velocidade e faísca | âmbar |
| 4 | `upg_4` | VAMPIRO | coração com sorriso de presas | carmim |
| 5 | `upg_5` | MURALHA | anel grosso de proteção rebitado | azul royal |
| 6 | `upg_6` | SOMBRA | fantasma com o rastro (afterimage) | violeta acinzentado |
| 7 | `upg_7` | FAGULHA | faísca-estrela no fim de uma trilha curva (teleguiada) | amarelo |
| 8 | `upg_8` | CANHÃO DE VIDRO | orbe de vidro trincado com núcleo rosa | vidro claro e rosa |
| 9 | `upg_9` | VENTO | rajadas de vento com pontas enroladas | menta claro |
| 10 | `upg_10` | FISSÃO | orbe partido em dois por uma linha de energia | verde-limão |
| 11 | `upg_11` | PORTAL | anel-portal com espiral escura | magenta |

**Cartas do draft:**

| Região | Tamanho | Notas |
| --- | --- | --- |
| `card` | 32×44 | 9-patch `split: 8,8,10,10`. Moldura dourada com contorno escuro, filigrana e gemas nos cantos; o miolo `#2A2140` é liso, então estica sem distorcer. Tamanho sugerido na tela: ≥ 48×64 px de arte, escalado por inteiros |
| `card_glow` | 36×48 | 9-patch `split: 10,10,12,12`. Halo **branco** (tinja com dourado ou com a cor do jogador), centro transparente. Desenhe **depois** da carta, 2 px de arte maior de cada lado: `glow.draw(batch, x - 2*s, y - 2*s, w + 4*s, h + 4*s)` (s = escala). A linha opaca cai sobre o contorno da carta e acende a borda; o anel externo de alpha 70–150 faz o brilho. Pulse o alpha em 0,7–1,0 para a carta em foco |

**Tutorial e indicadores:**

| Região | Quadros | Tamanho | Notas |
| --- | --- | --- | --- |
| `icon_tilt` | 1 | 16×16 | celular deitado (paisagem) sob um arco com duas setas, ou seja, "incline para os lados". Glifo branco com contorno escuro, tingível como `icon_fire/dash/ward` |
| `tut_tilt` | 4 | 64×40 | celular em paisagem inclinando, colorido (não tinja). 0 = inclinado à esquerda, mago escorregou para a esquerda (com rastro); 1 = nivelado, mago no centro; 2 = inclinado à direita, mago à direita; 3 = nivelado, mago no centro olhando para a esquerda. Loop a 0,45 s por quadro (ou 0,6 s nos quadros 0 e 2) |
| `marker_incoming` | 2 | 9×7 | chevron para baixo, cinza com contorno escuro. 0 = claro, 1 = apagado: alterne a ~0,15 s para piscar. Tinja com a cor do feitiço que vem chegando e desenhe na borda superior, no x de onde ele vai entrar |
| `marker_enemy` | 1 | 11×6 | cunha apontando para cima com friso claro no centro, em cinza. Tinja com a cor do oponente e desenhe na borda, na posição x do inimigo na outra tela |

### Efeitos (cinza ou branco; **tinja pela cor do elemento**)

| Região | Quadros | Tamanho | Uso / tempo sugerido |
| --- | --- | --- | --- |
| `fx_orb` | 4 | 8×8 | projétil normal, em loop a 0,07 s |
| `fx_orb_big` | 4 | 14×14 | projétil carregado (dois braços de espiral girando), loop a 0,06 s |
| `fx_spark` | 4 | 7×7 | faísca/brilho, uma vez a 0,06 s; também serve de rastro |
| `fx_ring` | 4 | 28×28 | escudo/ward, anel tracejado girando, loop a 0,06 s; acenda o brilho no reflect |
| `fx_burst` | 6 | 24×24 | explosão de impacto, uma vez a 0,05 s (0,3 s no total) |
| `fx_smoke` | 4 | 12×12 | fumaça de dash/aterrissagem/KO, uma vez a 0,1 s; desloque para cima |
| `fx_pixel` | 1 | 2×2 | partícula genérica |
| `fx_book` | 4 | 14×12 | **colorido, não tinja**: livro-texto vermelho girando (capa, 3/4, lombada, páginas); é a magia carregada do Professor, em loop a 0,07 s |
| `fx_chalk` | 3 | 3×3 | pó de giz branco (cruz, pontos, ponto), uma vez a 0,08 s; partículas do Professor |
| `fx_baby` | 4 | 14×14 | **colorido, não tinja**: bebê de chupeta rindo (olhos "^ ^", cachinho, fralda, braços para cima), dando cambalhotas no ar em giros exatos de 90°; é a piada do Professor (um bebê a cada 3 livros). Loop a 0,08 s. O rosto é feliz em todos os quadros |

Dica: desenhe os efeitos com blending aditivo (`GL_SRC_ALPHA, GL_ONE`) e um tint, e eles brilham sobre o piso escuro. Para um halo, desenhe `fx_orb_big` em escala 2–3× com alpha 0,3 por baixo do projétil.

## Fontes (AngelCode BMFont texto, página única, sem antialias)

Carregue com `new BitmapFont(Gdx.files.internal("fonts/pixel.fnt"))` e mantenha `font.setUseIntegerPositions(true)`. Escale por inteiros com `font.getData().setScale(n)`. Cobertura (207 glifos): ASCII e Latin-1 completo (PT, ES, FR, DE, IT, ID: `ñ ¡ ¿ ß ä ö ü è ë î ï û ÿ æ « »`…), com as minúsculas acentuadas redesenhadas sobre as minúsculas de verdade. O NBSP (U+00A0) tem a largura do espaço, útil no francês (`« texte »`, `bonjour !`). Também há `Œ œ`, compostos de O+E e o+e (a Rocket só tem maiúsculas, então lá o `œ` usa a forma de `Œ`), e `× • ★ → ← ↑ ↓ ♥ … – — ‘ ’ “ ” €`. O til de `ã õ ñ Ã Õ Ñ` é redesenhado como onda contínua: os TTFs da Kenney deixam uma linha vazia dentro dele, e aí ele parece um trema. Com isso só a altura e o yoffset desses 6 glifos mudaram; o avanço, o lineHeight e a base continuam iguais. Ao adicionar glifos, as métricas dos existentes não mudam.

| Arquivo | Fonte | Altura das maiúsculas | lineHeight / base | Uso |
| --- | --- | --- | --- | --- |
| `fonts/pixel.fnt` | Kenney Mini, 8 px nativo | 5 px | 11 / 8 | texto de UI, corpo, menus |
| `fonts/pixel_outline.fnt` | Kenney Mini + contorno escuro de 1 px | 5 px | 13 / 9 | HUD sobre a arena (placar, nomes, tempo) |
| `fonts/pixel_big.fnt` | Kenney Rocket, desenhada a 2× | 10 px | 22 / 16 | títulos, botões grandes; a Rocket só tem maiúsculas |
| `fonts/pixel_big_outline.fnt` | Kenney Rocket 2× + contorno de 2 px | 10 px | 26 / 18 | contagem "3 2 1", "KO!", "VITÓRIA", placar grande |

Os glifos são brancos; use `font.setColor(...)` para tingir. O contorno é cor fixa `#1B1424` e continua escuro mesmo com tint.

### Fonte internacional (subconjunto gerado das strings do jogo)

| Arquivo | Origem | lineHeight / base | Uso |
| --- | --- | --- | --- |
| `fonts/intl.fnt` (+ `intl_N.png`) | Ark Pixel 12px (Latim, Latim Ext-A, vietnamita, cirílico, kana, CJK) + Galmuri11 (Hangul) | 18 / 13 | textos em RU, UK, TR, PL, VI, ZH, JA e KO |
| `fonts/intl_outline.fnt` | idem + contorno de 1 px | 20 / 14 | HUD |
| `fonts/intl_big.fnt` | 2× nearest | 36 / 26 | títulos |
| `fonts/intl_big_outline.fnt` | 2× + contorno de 2 px | 40 / 28 | títulos grandes |

As fontes intl são **subconjuntos**: só têm o ASCII, o Latin-1 e os caracteres que aparecem nos literais de string do `core` (I18n, I18nExtra, UpgradeText, SkinText…). Rode de novo sempre que os textos mudarem:

```bash
PYTHONIOENCODING=utf-8 python -I tools/make_intl_font.py
```

Pode haver várias páginas (`page id=N`, cada uma ≤ 1024×1024); o libGDX carrega todas sozinho. Use as intl só nos idiomas de outro alfabeto (ou com acentos fora do Latin-1); a Kenney continua a fonte principal de PT/EN/ES/FR/DE/IT. Na intl a altura das maiúsculas é de 8–9 px, contra 5 px na Kenney. Na prática, `intl` ×1 equivale a `pixel` ×2. Licenças OFL em `fonts/licenses/`.

## Efeitos sonoros: `sfx/*.wav` (16-bit, mono, 22050 Hz, sem clipping)

| Arquivo | Duração | Momento |
| --- | --- | --- |
| `shoot.wav` | 0,16 s | disparo normal ("pew" com brilho) |
| `shoot_charged.wav` | 0,50 s | disparo carregado (grave, com zumbido) |
| `charge_ready.wav` | 0,37 s | a carga passou do limiar (sino curto) |
| `hit.wav` | 0,20 s | levou 1 de dano |
| `hit_heavy.wav` | 0,42 s | levou 2 de dano (carregado) |
| `ward.wav` | 0,34 s | escudo levantado |
| `reflect.wav` | 0,78 s | **parry/reflexo**: "ping" brilhante de sino |
| `dash.wav` | 0,25 s | dash (whoosh) |
| `cancel.wav` | 0,22 s | dois projéteis se anulam (clink) |
| `explode.wav` | 0,75 s | explosão/impacto grande |
| `ko.wav` | 1,10 s | nocaute (queda grave + explosão) |
| `tick.wav` | 0,07 s | contagem regressiva 3-2-1 |
| `go.wav` | 0,60 s | "VAI!" no começo do round |
| `round_win.wav` | 0,70 s | fim de round (arpejo) |
| `match_win.wav` | 2,28 s | vitória na partida (fanfarra) |
| `powerup.wav` | 0,78 s | pegou runa/poção |
| `ui_click.wav` | 0,04 s | toque em botão |
| `ui_back.wav` | 0,08 s | voltar/cancelar |

Os picos já vêm balanceados (UI e tick mais baixos), então dá para tocar todos no mesmo volume-base. Varie o pitch de `shoot` e `hit` em ±5% (`sound.play(vol, pitch, pan)`) para não cansar.

## Música: `music/*.mp3` (estéreo, 44,1 kHz)

| Arquivo | Duração | Faixa | Uso |
| --- | --- | --- | --- |
| `music/menu.mp3` | 97 s, loop | cynicmusic, "Town Theme RPG" | menu/lobby: harpas e flautas, andamento lento, sem leads agudos. −16,3 LUFS, pico −3,5 dBTP, 112 kbps (1,36 MB). Loop quase sem emenda (fades de 20–30 ms para não estalar) |
| `music/battle.mp3` | 91 s, loop | Juhani Junkala, "Level 3" | batalha (o loop cobre um round inteiro). Suavizada: −2 dB e passa-baixa de 9 kHz, ficando em −10,8 LUFS com pico −1,6 dBTP (o original tinha −8,1 LUFS e +1,4 dBTP, ou seja, clipava). O fim tem fade, então há uma leve queda no ponto do loop |
| `music/victory.mp3` | 24 s, sem loop | Juhani Junkala, "Ending" (fade no fim) | tela de resultado |

Volume sugerido: música a 0,5, SFX a 0,8. O menu fica ~5 LU abaixo da batalha de propósito. Abaixe a música (ducking) durante `ko.wav` e `match_win.wav`.

## Arte da loja (não vai no APK; fica em `art/`)

- `art/icon/icon-512.png`: ícone da Play Store (512×512). É o close de um mago de fogo (chapéu vermelho com estrela, barba branca, gritando) segurando um orbe de fogo brilhante, sobre um sunburst cobalto. Pixel art em grade de 64 ampliada ×8, com contorno escuro grosso. Lê bem a 48 e a 32 px.
- `art/icon/options/option-{A-fire,B-ice,C-shadow}.png` + `_preview.png`: as três opções avaliadas, com a prévia em 256/96/48/32 px e em tema escuro. A escolhida foi a A.
- `art/icon/adaptive-foreground-432.png`, `adaptive-background-432.png` e `adaptive-monochrome-432.png`: camadas do ícone adaptativo (108 dp a 4 px/dp). O mago é redesenhado a 0,86 (geometria, não reamostragem) para caber no círculo seguro de 66 dp; só 3 px do brilho passam de r=33 dp, ainda dentro da área visível de 72 dp. O fundo é o sunburst em tela cheia.
- `art/store/feature-1024x500.png` (PT) e `feature-1024x500_en.png` (EN): feature graphic com o mago de fogo contra a maga de gelo, os raios se chocando no centro sobre um sunburst dividido em azul e magenta, o título "MAGIC DUEL", o slogan ("2 CELULARES • 1 ARENA • 0 INTERNET" / "2 PHONES • 1 ARENA • 0 INTERNET") e o selo verde "SEM ANÚNCIOS" / "NO ADS". Continua legível a 1/3 do tamanho.
- `art/store/screens/<locale>/01..06.png` (1920×1080, PNG RGB): 6 imagens promocionais por idioma, compostas com a arte do próprio jogo (sprites do atlas, as cabeças grandes de mago do ícone e `assets/skins/example_ai.png`), não prints. São elas: 01 duelo entre dois celulares, 02 carregar e soltar, 03 rebater, 04 os 5 personagens + os 12 poderes, 05 criar personagem com IA e 06 grátis / sem anúncios / sem internet / Bluetooth. Só a legenda muda entre idiomas. São 28 locais: os de alfabeto latino, mais ru-RU, uk, el-GR, zh-CN, zh-TW, ja-JP, ko-KR e vi. A lista completa e os locais que caem no conjunto padrão estão em `art/store/screens/README.md`. Cada local usa uma fonte só (Kenney Rocket, Ark Pixel ou Galmuri), e o script aborta se faltar algum glifo.

## Como regerar

```bash
python -I tools/build_frames.py art/dt2/frames <tmp>/frames     # gera os quadros + splits.json
python -I tools/pack_atlas.py <tmp>/frames assets/atlas game      # monta o atlas
python -I tools/check_atlas.py assets/atlas/game.atlas            # valida o contrato, limites e sobreposição
python -I tools/ttf_to_bmfont.py "art/fonts/Kenney Mini.ttf" 8 1 0 assets/fonts pixel "Kenney Mini"
python -I tools/ttf_to_bmfont.py "art/fonts/Kenney Mini.ttf" 8 1 1 assets/fonts pixel_outline "Kenney Mini"
python -I tools/ttf_to_bmfont.py "art/fonts/Kenney Rocket.ttf" 8 2 0 assets/fonts pixel_big "Kenney Rocket"
python -I tools/ttf_to_bmfont.py "art/fonts/Kenney Rocket.ttf" 8 2 1 assets/fonts pixel_big_outline "Kenney Rocket"
python -I tools/check_fonts.py <tmp>/fonts.png assets/fonts/*.fnt
python -I tools/sfxgen.py assets/sfx && python -I tools/check_sfx.py assets/sfx
python -I tools/make_icon.py options art/icon/options               # 3 opções + prévia
python -I tools/make_icon.py final fire art                         # ícone 512 + camadas adaptativas
python -I tools/make_feature.py art/fonts art/store                 # feature graphic PT + EN
python -I tools/compose_store.py                                    # imagens promocionais, todos os idiomas + README
```

O `tools/make_store_art.py` gerava o ícone e o feature graphic antigos. Ele continua aí porque os scripts novos usam as funções dele, mas não deve ser rodado com saída em `art/`, senão sobrescreve a arte nova.

No `build_frames.py`, um quadro salvo como `nome_3@.png` vira a região de nome literal `nome_3` (index −1), e não o quadro 3 de `nome`; é assim que os `upg_N` são gerados. Ao reempacotar, compare com o atlas anterior: nenhuma região existente pode mudar de nome, tamanho, split ou pixels.

Requisitos: Python 3.12, Pillow, numpy e fontTools. No Windows, defina `PYTHONIOENCODING=utf-8` para os scripts de fonte.

### Professor (current art)

`professor_idle/run/hit` are generated by `tools/professor.py`: short and slightly broad, very short
light-brown hair with a receding hairline, plain dark eyes (no glasses), head centred over the
shoulders, short-sleeved light-blue polo with a small open collar, bare forearms with visible hands,
dark trousers, and a red textbook (spine, gold emblem, page block) held against his chest. After any atlas repack, run
`python -I tools/professor.py --patch` so the packer's older Professor frames are replaced.
