# Créditos e licenças dos assets

Todos os assets do Magic Duel são livres para uso comercial. Os CC0 não exigem atribuição, mas creditamos os autores por gratidão. As duas fontes OFL 1.1 (Ark Pixel Font e Galmuri) exigem que a licença acompanhe o jogo: ela está em `fonts/licenses/`.

| Asset | Onde está | Autor | Fonte | Licença |
| --- | --- | --- | --- | --- |
| Personagens (wizzard_f, wizzard_m, orc_shaman, necromancer), pisos, paredes, estandartes, fontes, frascos, caveira, caixote, coluna, espinhos, corações de UI | `atlas/game.png` (regiões `aurora_*`, `ignis_*`, `grok_*`, `nyx_*`, `floor`, `wall_*`, `banner_*`, `fountain_*`, `flask_*`, `skull`, `crate`, `column`, `floor_spikes`, `edge_down`, `heart_*`) | 0x72 (Robert) — *16x16 DungeonTileset II* v1.7 | https://0x72.itch.io/dungeontileset-ii | CC0 1.0 |
| Recolorações de Aurora (gelo/lua) e Ignis (fogo), quadros de dano de Grok e Nyx | `atlas/game.png` | Magic Duel (derivado do pack CC0 acima) | `tools/build_frames.py` | CC0 1.0 |
| Professor (`professor_*`) | `atlas/game.png` | Magic Duel (pixel art original) | `tools/professor.py` | CC0 1.0 |
| `fx_book`, `fx_chalk`, `fx_baby` | `atlas/game.png` | Magic Duel (pixel art original) | `tools/build_frames.py` | CC0 1.0 |
| Fonte internacional (subconjunto): Ark Pixel Font 12px proporcional (zh_hans) | `fonts/intl*.fnt`, `fonts/intl*_N.png` | TakWolf | https://github.com/TakWolf/ark-pixel-font (release 2026.11.10) | SIL OFL 1.1 (`fonts/licenses/OFL-ArkPixelFont.txt`) |
| Fonte internacional (subconjunto, Hangul): Galmuri11 | `fonts/intl*.fnt`, `fonts/intl*_N.png` | Lee Minseo (quiple) | https://github.com/quiple/galmuri (v2.40.4) | SIL OFL 1.1 (`fonts/licenses/OFL-Galmuri.txt`) |
| Tocha animada, painel, botões, ícones (fogo/dash/escudo), joystick, runa, todos os efeitos `fx_*`, `white` | `atlas/game.png` | Magic Duel (pixel art original, procedural) | `tools/build_frames.py` | CC0 1.0 |
| Ícones de upgrade `upg_0`–`upg_11`, cartas `card`/`card_glow`, `icon_tilt`, animação `tut_tilt`, `marker_incoming`, `marker_enemy` | `atlas/game.png` | Magic Duel (pixel art original; o `tut_tilt` usa um minimago próprio, não os sprites do 0x72) | `tools/build_frames.py` | CC0 1.0 |
| Fontes Kenney Mini e Kenney Rocket (convertidas para BMFont, com acentos minúsculos, Œ/œ e setas/estrela desenhados à mão) | `fonts/*.fnt`, `fonts/*.png` | Kenney (www.kenney.nl) — *Kenney Fonts* | https://kenney.nl/assets/kenney-fonts | CC0 1.0 |
| Todos os efeitos sonoros | `sfx/*.wav` | Magic Duel (sintetizados) | `tools/sfxgen.py` | CC0 1.0 |
| Música do menu — "Town Theme RPG" (harpas e flautas), normalizada a −16 LUFS, MP3 112 kbps | `music/menu.mp3` | cynicmusic (Alex Smith) | https://opengameart.org/content/town-theme-rpg (arquivo: https://opengameart.org/sites/default/files/TownTheme.mp3) | CC0 1.0 |
| Música de batalha — "Level 3" (*5 Chiptunes (Action)*), suavizada (−2 dB, passa-baixa de 9 kHz) | `music/battle.mp3` | Juhani Junkala | https://opengameart.org/content/5-chiptunes-action | CC0 1.0 |
| Música de vitória — "Ending" (*5 Chiptunes (Action)*), cortada em 24 s com fade | `music/victory.mp3` | Juhani Junkala | https://opengameart.org/content/5-chiptunes-action | CC0 1.0 |
| Ícone do app (mago de fogo + orbe), camadas do ícone adaptativo, feature graphics PT/EN, molduras dos screenshots da loja | `../art/icon/`, `../art/store/` | Magic Duel (pixel art original, procedural; fontes Kenney nos textos) | `tools/make_icon.py`, `tools/make_feature.py`, `tools/compose_store.py` | CC0 1.0 |
| Skins embutidas Pirata, Neve e Lendário (recolorações originais dos magos acima) e molde de skin | `skins/builtin/`, `../skins/template*.png` | Magic Duel | `tools/make_skins.py` | CC0 1.0 |
| Catálogo de skins (tela SKINS): 17 personagens do *16x16 DungeonTileset II* (cavaleiros, elfos, anões, lagartos, abóbora, doutor da peste, diabrete, orc mascarado, wogol, anjinho, esqueleto, goblin, capetinha), com quadros de dano e de tiro gerados | `skins/catalog/` | 0x72 (Robert Norenberg) | https://0x72.itch.io/dungeontileset-ii · `tools/make_catalog.py` | CC0 1.0 |
| Catálogo de skins: Pirata, Neve, Lendário e Astronauta (arte original) | `skins/catalog/` | Magic Duel | `tools/make_catalog.py` | CC0 1.0 |
| Catálogo de skins: Ouriço Azul, Tronco e Minerador (folhas 4x prontas, 64x112 por quadro) | `skins/catalog/` | Magic Duel (arte do autor) | `art/skins/` · `tools/make_catalog.py` | CC0 1.0 |
| Imagem de exemplo "da IA" do criador de personagem (astronauta em fundo magenta, arte original) | `skins/example_ai.png` | Magic Duel | `tools/make_example_ai.py` | CC0 1.0 |

CC0 1.0: https://creativecommons.org/publicdomain/zero/1.0/

Os arquivos de origem ficam em `art/`: frames do DungeonTileset II em `art/dt2/` e TTFs da Kenney em `art/fonts/`. Os scripts de geração ficam em `tools/`. Veja `assets/ASSETS.md` para regerar tudo.
