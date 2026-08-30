# Balltris – Game Design Document (GDD) 1.0

**Status:** Aprovado  
**Data:** 29/08/2026  
**Versão:** 1.0  
**Plataformas MVP:** Flutter (Web WASM + Android) – prioridade igual  
**Público:** Casual  
**Sessão média:** < 3 minutos + modo Endless  
**Estética:** Retrô pixel  
**Sensação principal:** Caos controlado

> Este documento é a fonte da verdade do jogo. Todas as Issues e Pull Requests devem referenciar seções deste GDD.

---

## 1. High Concept

**Balltris** é um híbrido de Tetris + Pong + Queimada (dodgeball) em pixel art retrô.  
Os jogadores rebatem peças de Tetris com paddles. Cada peça que atravessa o paddle adversário e atinge a parede/campo dele tenta se encaixar. O objetivo é forçar e limpar o maior número de linhas no campo do oponente.

Sensação central: **caos controlado**.  
Sessões curtas (< 3 minutos) + modo Endless.

---

## 2. Decisões Validadas

| Item | Decisão Final |
|------|---------------|
| Ghost Piece | Aparece **somente no último terço** do voo. Fica progressivamente mais impreciso (opacidade + jitter) conforme a velocidade aumenta. |
| Orientação do campo | **Adaptativa** ao tipo de tela (Landscape ou Portrait). |
| Tamanho da matriz | Landscape: **10×16** • Portrait: **8×14** |
| Nome oficial | **Balltris** |
| Controles | Teclado + Mouse + Touch (acessibilidade total) |
| Power-ups | Gerados por linhas limpas |
| Modos MVP | Versus Local, Versus IA (3 níveis), Endless |

---

## 3. Core Gameplay Loop

1. Uma peça de Tetris entra em jogo como projétil.
2. O jogador move o paddle e rebate a peça.
3. A cada rebate a orientação/posição prevista de encaixe é ligeiramente alterada.
4. Se a peça passar pelo paddle do oponente e colidir com o campo dele → tenta se encaixar.
5. Linhas completas no campo do oponente são limpas → pontos + chance de power-up.
6. Hold e Ghost (versão final) disponíveis.
7. Vitória: ter mais linhas limpas que o oponente (Versus) ou high score (Endless).

---

## 4. Mecânicas Detalhadas

### 4.1 Campo e Paddle
- Cada jogador possui um paddle + um campo Tetris atrás dele.
- Orientação e tamanho do campo definidos automaticamente no início da partida.
- Paddle se move apenas no eixo principal da orientação.

### 4.2 Peças como Projéteis
- As 7 peças clássicas (I, O, T, L, J, S, Z).
- Física simples e determinística.
- Ângulo de rebate depende da posição de contato no paddle.

### 4.3 Ghost Piece (versão final)
- Só renderizado no último terço do caminho.
- Opacidade e precisão diminuem com a velocidade.

### 4.4 Hold
- Um slot por jogador.
- Usável uma vez por peça em voo.

### 4.5 Limpeza de Linhas e Power-ups
Power-ups gerados por linhas limpas:
- Multi-peça temporária
- Paddle expandido / reduzido
- Shield
- Lixo (envia linhas incompletas ao oponente)
- Slow / Speed na peça atual

### 4.6 Controles
- Teclado, Mouse e Touch suportados nativamente.
- Hitboxes generosas e redimensionamento automático.

### 4.7 Modos (MVP)
- Versus Local (2 jogadores mesmo dispositivo)
- Versus IA (3 níveis)
- Endless (single-player, high score local)

---

## 5. Progressão de Dificuldade
- Cada rebate altera ligeiramente a orientação prevista de encaixe.
- Velocidade base da peça aumenta gradualmente.
- No Endless a curva é mais agressiva.

---

## 6. Pontuação e Condições de Vitória
- Pontos por rebate, linhas limpas (com multiplicadores) e combos.
- **Versus**: quem tiver mais linhas limpas no campo do adversário vence.
- **Endless**: high score local.

---

## 7. Arte, Áudio e Referências
- Pixel art retrô (inspirado em Breakout, Space Invaders, Bomberman, Snake e Jogo da Velha).
- Áudio chiptune open-source / livre uso comercial.
- UI/HUD minimalista, alto contraste e acessível.

---

## 8. Escopo MVP Final

**Incluído**
- Todos os modos
- Ghost (versão final) + Hold
- Power-ups básicos
- Controles completos
- Orientação e matriz adaptativas
- High score local
- Flutter Web WASM + Android

**Explicitamente fora do MVP**
- Multiplayer online
- Customização avançada
- Leaderboards em nuvem
- Narrativa / campanha

---

## 9. Rastreamento com Issues e Pull Requests

Todas as features e bugs devem referenciar este GDD.

### Epics principais
| Epic | Issue | Seções do GDD |
|------|-------|---------------|
| Fundação do Projeto | #1 | Arquitetura + Setup |
| Core Gameplay (Domain) | #2 | Seções 3 e 4 |
| Application Layer | #3 | GameController + Loop |
| Presentation / UI | #4 | Seção 7 + Atomic Design |
| Modos de Jogo | #5 | Seção 4.7 |
| Qualidade & DevSecOps | #6 | TDD + RNFs |
| Product Launch | #7 | Seção 8 |

### Como referenciar
- Em Issues: `Closes #X` ou `Related to GDD §4.3`
- Em Pull Requests:  
  ```
  ## GDD Reference
  - Implementa: GDD §4.3 Ghost Piece
  - Issue: #12
  ```

### Labels de rastreamento
`type:feature` `type:bug` `area:gameplay` `area:ui` `area:architecture` `priority:high|medium|low`

---

**Documento vivo.** Qualquer mudança de mecânica deve atualizar este arquivo via Pull Request.
