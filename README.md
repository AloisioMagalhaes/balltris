# Balltris

**Hybrid Tetris + Pong + Dodgeball**  
Flutter (Web WASM + Android) • Retro Pixel Art • Controlled Chaos

## Visão do Jogo
Rebata peças de Tetris com paddles. Force linhas no campo do oponente. Caos controlado em sessões de menos de 3 minutos + modo Endless.

## Documentação do Projeto
- **GDD 1.0** – aprovado
- **System Design (C4 + 14 UML)** – aprovado
- **Design System (Atomic Design) + Assets** – aprovado (pacote em artifacts)

## Arquitetura
- **UI Layer** + **Application Layer** + **Domain Layer** + **Data Layer**
- State Management: `ChangeNotifier` + Provider (oficial Flutter)
- Render: `CustomPainter` + Ticker 60 FPS
- Gitflow + Conventional Commits + PR obrigatório para `main`

## Epics (GitHub Issues)
1. [Epic 1 – Fundação do Projeto](https://github.com/AloisioMagalhaes/balltris/issues/1)
2. [Epic 2 – Core Gameplay (Domain)](https://github.com/AloisioMagalhaes/balltris/issues/2)
3. [Epic 3 – Application Layer](https://github.com/AloisioMagalhaes/balltris/issues/3)
4. [Epic 4 – Presentation / UI](https://github.com/AloisioMagalhaes/balltris/issues/4)
5. [Epic 5 – Modos de Jogo](https://github.com/AloisioMagalhaes/balltris/issues/5)
6. [Epic 6 – Qualidade & DevSecOps](https://github.com/AloisioMagalhaes/balltris/issues/6)
7. [Epic 7 – Product Launch](https://github.com/AloisioMagalhaes/balltris/issues/7)

## Como contribuir
1. Crie uma issue ou pegue uma existente
2. Branch: `feature/ISSUE-ID-descricao-curta` a partir de `develop`
3. Conventional Commits
4. Abra Pull Request vinculada à issue
5. CI + Review obrigatórios antes do merge

## Assets
O pacote de assets do MVP (`balltris_assets_mvp.zip`) está disponível no ambiente de desenvolvimento do projeto.

---
*Desenvolvido seguindo rigorosos padrões de engenharia – FASE 4 em andamento.*
