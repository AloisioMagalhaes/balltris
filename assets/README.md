# Balltris Assets Pack (MVP)

Organização conforme Design System (Atomic Design) da FASE 3.

## Estrutura

```
assets/
├── images/
│   ├── tetrominos/     # 7 peças (I O T L J S Z)
│   ├── ghosts/         # Ghost pieces semi-transparentes
│   ├── paddles/        # normal, expanded, reduced
│   ├── ui/             # hold_slot, button_primary, powerup icons
│   └── effects/        # line_clear_flash
├── audio/
│   ├── sfx/            # 10 SFX 8-bit
│   └── bgm/
└── fonts/
```

Os arquivos binários (PNG + WAV) estão disponíveis no pacote `balltris_assets_mvp.zip` do ambiente de desenvolvimento e devem ser commitados na pasta `assets/` conforme a estrutura acima.

## SFX incluídos
paddle_hit, piece_lock, line_clear, tetris_clear, powerup, hold, ui_click, countdown, game_over, victory

## Fontes e BGM recomendados (CC0)
- Public Pixel / Not Jam Font Pack
- Not Jam Music Pack 2 / OpenGameArt CC0 collections
