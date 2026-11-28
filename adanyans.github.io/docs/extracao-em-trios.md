# Modo de extração em trios (Zona de Ruptura)

**Projeto:** Elementa RP (FiveM) · **Gênero:** extração PvPvE · **Status:** funcional em teste, pausado para ajuste de ritmo
**Papel:** game design e especificação para o desenvolvimento

## Fantasia

Portais para o mundo espiritual se abrem à noite. Trios entram, enfrentam espíritos e outros trios, juntam recursos raros e decidem **quando vale a pena sair**.

## Loop principal

1. Entrar no portal com o trio. O lobby mostra o trio em cena, os objetivos e o mercador.
2. Explorar, enfrentar espíritos e saquear baús e relíquias.
3. Decidir: extrair agora ou arriscar mais uma volta.
4. Extrair e guardar o saque, ou cair e perder o que pegou lá dentro.

**A tensão central:** ficar mais tempo rende mais recompensa e aumenta a chance de perder tudo.

## Especificação

### Acesso
- Portais abertos **2 horas por noite**.
- No máximo **2 incursões por dia** por jogador.
- Sempre em **trios** (3 jogadores).

### Trio
- Abatido e revive dentro do trio.
- Se o trio inteiro cair, ele sai da Zona.
- Sem fogo amigo.
- Os inimigos param de atacar quem já foi abatido.

### Extração
- **Um ponto aleatório** abre a cada **5 minutos** e fica aberto por **2 minutos**.
- O temporizador de extração é **interrompido** se alguém do trio for atacado.
- Ao chegar no ponto, o trio escolhe entre extrair e ficar.

### Inventário e morte
- **Inventário separado:** o jogador entra com o kit da Zona, e o inventário da cidade fica guardado.
- Quem cai perde **só o que carregava na Zona**.
- Morrer na Zona **não conta como morte normal**: não vai para o hospital e não gasta vida do personagem.
- Os poderes funcionam normalmente dentro da Zona.

### PvP
- Eliminar outro trio **não dá pontos**, mas permite saquear o que ele carregava.

### Inimigos e saque
- Espíritos em níveis: menor, sombrio e guardião.
- Chefes e objetivos especiais ficam registrados no histórico do trio.
- Saque: materiais, itens comuns, raros, buffs temporários e recursos vendáveis.
- O mapa deve ser denso, com espíritos, baús e santuários por toda parte. Nada pode nascer na água nem dentro do chão.
- Uma cúpula com partículas marca o limite da Zona, e não dá para sair dela.

### Pontuação
- Pontos e XP **individuais** por espíritos, objetivos, chefes e extração de itens específicos.
- O XP evolui a árvore de habilidades.
- **Ranking mensal individual**, com premiação.
- A soma dos pontos dos membros move o **ranking dos clãs**, que também zera todo mês.

## Ordem de construção (fases)

1. Entrada, horário, limite diário, mundo separado, inventário, trios e revive
2. Extração
3. Saque
4. Chefes
5. Ranking
6. Painel de administração

## Por que está pausado

Prefiro segurar um modo a lançar algo mais ou menos. Os próximos passos são deixar o mapa mais denso de coisas para fazer, ajustar o ritmo da extração e dar uma trilha sonora própria ao modo.
