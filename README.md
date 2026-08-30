# Balltris

**Hybrid Tetris + Pong + Dodgeball**  
Flutter (Web WASM + Android) • Retro Pixel Art • Controlled Chaos

[![GDD](https://img.shields.io/badge/GDD-1.0%20Aprovado-brightgreen)](docs/GDD.md)
[![Issues](https://img.shields.io/github/issues/AloisioMagalhaes/balltris)](https://github.com/AloisioMagalhaes/balltris/issues)

---

## 📖 Game Design Document (fonte da verdade)

**→ [docs/GDD.md](docs/GDD.md)** ← leia aqui primeiro

O GDD contém:
- High Concept e Core Loop
- Todas as mecânicas validadas (Ghost, Hold, Power-ups, matriz adaptativa)
- Escopo do MVP
- Tabela de rastreamento Issue ↔ Seção do GDD

Toda Issue e Pull Request **deve** referenciar a seção correspondente do GDD.

---

## Visão Rápida
Rebata peças de Tetris com paddles. Force linhas no campo do oponente. Caos controlado em sessões de menos de 3 minutos + modo Endless.

## Arquitetura
- **UI Layer** + **Application Layer** + **Domain Layer** + **Data Layer**
- State Management: `ChangeNotifier` + Provider
- Render: `CustomPainter` + Ticker 60 FPS
- Gitflow + Conventional Commits + PR obrigatório para `main`

## Epics e Rastreamento

| Epic | Issue | Seções GDD |
|------|-------|------------|
| Fundação do Projeto | [#1](https://github.com/AloisioMagalhaes/balltris/issues/1) | Setup + Arquitetura |
| Core Gameplay (Domain) | [#2](https://github.com/AloisioMagalhaes/balltris/issues/2) | §3 e §4 |
| Application Layer | [#3](https://github.com/AloisioMagalhaes/balltris/issues/3) | GameController + Loop |
| Presentation / UI | [#4](https://github.com/AloisioMagalhaes/balltris/issues/4) | §7 + Atomic Design |
| Modos de Jogo | [#5](https://github.com/AloisioMagalhaes/balltris/issues/5) | §4.7 |
| Qualidade & DevSecOps | [#6](https://github.com/AloisioMagalhaes/balltris/issues/6) | TDD + RNFs |
| Product Launch | [#7](https://github.com/AloisioMagalhaes/balltris/issues/7) | §8 |

### Subtarefas concretas já criadas
- [#10](https://github.com/AloisioMagalhaes/balltris/issues/10) Modelos imutáveis
- [#11](https://github.com/AloisioMagalhaes/balltris/issues/11) PhysicsEngine
- [#12](https://github.com/AloisioMagalhaes/balltris/issues/12) Ghost Piece
- [#13](https://github.com/AloisioMagalhaes/balltris/issues/13) GameController
- [#14](https://github.com/AloisioMagalhaes/balltris/issues/14) GameCanvas + Assets
- [#15](https://github.com/AloisioMagalhaes/balltris/issues/15) Versus Local
- [#16](https://github.com/AloisioMagalhaes/balltris/issues/16) Versus IA + Endless
- [#17](https://github.com/AloisioMagalhaes/balltris/issues/17) Testes unitários do domínio
- [#18](https://github.com/AloisioMagalhaes/balltris/issues/18) Commitar assets binários

## Como contribuir (obrigatório)
1. Leia o **[GDD](docs/GDD.md)**
2. Pegue ou crie uma Issue e referencie a seção do GDD
3. Branch a partir de `develop`: `feature/ISSUE-ID-descricao-curta`
4. Conventional Commits
5. Pull Request **deve** conter:
   ```markdown
   ## GDD Reference
   - Implementa: GDD §X.Y
   - Issue: #N
   ```
6. CI + Review obrigatórios antes do merge em `main`

## Assets
Documentação: [assets/README.md](assets/README.md)  
Pack completo disponível no ambiente de desenvolvimento (`balltris_assets_mvp.zip`).

---

*Documento vivo. Qualquer mudança de mecânica atualiza o GDD via Pull Request.*
