# Arena de dobra competitiva

**Projeto:** Elementa RP (FiveM) · **Gênero:** PvP de arena, times de 1 a 4 · **Status:** jogável, em refinamento
**Papel:** game design, balanceamento, direção de playtest e de interface

## Objetivo

Um esporte de arena inspirado no pro-bending de *A Lenda de Korra*. A partida tem que ser decidida por **habilidade e estratégia**, não pelo personagem mais forte, e tem que ser justa para os dois times e fácil de entender para quem assiste.

## Pilares

1. **Justiça:** no modo competitivo o nível do personagem não pesa. Vida e dano são iguais para todos.
2. **Clareza:** o jogador sempre entende por que foi empurrado.
3. **Território:** ganhar é tirar o adversário do ringue, não só causar dano.

## O ringue

- Hexagonal, dividido ao meio. Cada lado tem **3 zonas** separadas por arcos.
- Ser empurrado faz o jogador recuar uma zona. Sair da última zona elimina.
- Cada rodada nova reseta todos os jogadores, e quem caiu volta.
- A queda nunca leva o jogador para fora do mapa: existe uma rede de segurança.

## Modo 1: estratégico (por turnos)

- Cada jogador escolhe uma ação na sua vez: ataque, técnica, defesa.
- **Defesa e crítico são desafios de reflexo (skill checks)** que acontecem **antes** de o golpe acertar.
- Os desafios usam o mouse ou a barra de espaço (veja o teste 4).
- Quem é atingido é arremessado com ragdoll para a zona de trás.

## Modo 2: ação (por zonas)

- Os jogadores andam livres dentro da própria zona e usam os poderes normais.
- Cada jogador tem **uma barra de vida por zona**. Quando ela zera, ele fica **vulnerável**, destacado na HUD de vida.
- O próximo golpe normal em um jogador vulnerável o empurra para a zona de trás. A vida enche de novo e ele não volta para a zona anterior.
- **Cada empurrão vale 1 ponto** para o time.
- A partida tem tempo. Vence quem derrubar todos os adversários ou, no fim do tempo, quem mais afastou os adversários do centro.
- HUD: brilho das zonas no chão, um minimapa com a posição de todos e a vida em cima da cabeça de cada jogador.

## Estrutura de competição

- Liga com **8 times oficiais**, liberados pela organização.
- **Um campeonato por mês**, em mata-mata. No resto do mês os times treinam, recrutam e buscam patrocínio.
- Antes de cada rodada a organização escolhe o modo, então os times precisam treinar estratégia para os dois.
- **Lobby de jogo livre:** a pessoa escolhe o modo e convida os amigos, sem depender do campeonato.

## Histórico de playtests

| Teste | O que observei | O que mudei |
|---|---|---|
| 1 | Aparar estava fácil demais; os golpes copiavam os poderes do modo livre | Aparar ficou mais difícil; os golpes ganharam regras próprias do modo |
| 2 | O arremesso derrubava gente do mapa; quem caía não voltava na rodada seguinte | Empurrão menor, rede de segurança e reset de todos a cada rodada |
| 3 | A opção "Zona" no menu confundia; os lutadores ficavam estáticos | A opção saiu; entraram guarda animada em loop e menu com clique do mouse |
| 4 | Ninguém acertava os desafios de reflexo no teclado | Desafios refeitos no mouse e na barra de espaço |
| 1×1 | A escolha simultânea de ações não fez diferença | Voltou o turno anterior como padrão; o modo de ação foi criado à parte |
| Protótipo | Câmera de cima, estilo MOBA: a movimentação não funcionou | Cortado. O modo de ação ficou em terceira pessoa com os poderes normais |
| Zonas | Um botão especial de golpe final soava artificial; o aviso de vulnerável cobria a tela | O golpe final passou a ser qualquer habilidade normal; o destaque foi para a barra de vida |

## O que aprendi

O problema quase nunca é o número, é a **clareza**. Quando o jogador não entende por que foi empurrado, a regra parece injusta, mesmo estando certa. E cortar cedo um protótipo que não funciona economiza semanas do time.
