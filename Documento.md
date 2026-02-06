Welcome to the Documentacao-do-Projeto-ELDEN-RING-2d wiki!
# Documentação do Projeto: Elden Ring 2d com a Unity

## 1. Visão Geral
**Tecnologia Utilizada:** Unity + C#

**Descrição:** Um jogo inspirado em Elden Ring, que é um jogo 3d feito pela Fromsoftware, só que em um ambiente 2d, vai ser no estilo de jogo metroidvania, onde tem plataformas e o jogador tem como atacar os inimigos ao decorrer do jogo.

**Objetivo:** Seguir a história do jogo original, implementar as mecânicas de jogos souls like, colocar ao mapa itens pegáveis e chefes de área, não ser tão pesado(em termos de tamanho de arquivos) e assim podendo ser jogado em dispositivos com memória ram media.

## 2.Descrição Detalhada do Projeto

### -Jogo
Elden Ring se passa em um universo de fantasia chamado Terras Intermédias, governado pela poderosa Árvore Áurea (Erdtree) e pela Ordem Dourada. O equilíbrio desse mundo foi quebrado quando o Anel Pristino foi estilhaçado.

Você joga como um Maculado, um guerreiro exilado que retorna ao mundo após a queda da ordem, com o objetivo de coletar as grandes runas, restaurar o Elden Ring e talvez se tornar o novo Elden Lord.

Nesse novo mundo você enfrentará grandes inimigos, dragões, reinos, exércitos, para no fim conseguir o poder para mudar o rumo da historia nas Terras Intermédias.
### -Funcionalidades Principais
**Motor do Jogo:**
* Movimentação (esquerda, direita, rolar, pular).
* Função de ataque e defesa. (Não implementado)
* Detecção de colisões.
* Plataformas altas, paredes quebráveis. (Não implementado)
* Aumento de nível, por meio de status.
* Geração de inimigos. (Não implementado)
* Áreas fechadas para confrontos contra chefes. (Não implementado)

**Interface Gráfica:**
* Resolução do jogo em tela cheia de 1366x768px
* Barra de vida, estamina e magia.
* Telas de início/pausa/game over.
* Visualização de locais por meio do mapa simples. (Não implementado)
* Ambientação medieval de florestas e construções.
* Aba de inventario do maculado.

**Extras:**
* Sons ambientes para diferentes locais.

### -Arquitetura do Código
## Player:
* CameraControle.cs
* ControlarAnimacao.cs
* ControlarBarraDeInventario.cs
* HotbarControler.cs
* LevandoDano.cs
* MovimentacaoJogador.cs
* SalvarPersonagem.cs
* SubirEscada.cs
### Inventario:
* Inventario.cs
* ItemInventario.cs
* SlotInventario.cs
### Barra de Status:
#### Vida:
* BarraDeVida.cs
* GerenciadorVida.cs
* VidaUi.cs
#### Energia:
* BarraDeEnergia.cs
* GerenciadorEnergia.cs
* EnergiaUi.cs
#### Mana:
* BarraDeMana.cs
* GerenciadorMana.cs
* ManaUi.cs
#### Level:
* BarraDeLevel.cs
* GerenciadorLevel.cs
* LevelUi.cs
## Inimigos:
* InimigoPatrulha.cs

## Menu Principal:
* ControlarSom.cs
* ControleVoz.cs
* EscreverIntro.cs
* MenuPause.cs
* MenuPrincipal.cs
* PainelMenu.cs
* PainelCreditos.cs
* PainelOpcoes.cs

## Outros:
* AvancarFase.cs
* ContadorFPS.cs
* Item.cs
* MovimentacaoBase.cs
* PegarItem.cs
* SalvarCamera.cs

## 3.Etapas de Entrega - Cronograma Detalhado

### Etapa 1 - 1º Bimestre
* Entrega da Documentação Completa

### Etapa 2 - 2º Bimestre
* Personagem principal, com as mecânicas de movimentação.
* Primeira fase do jogo.
* tela inicial.
Para Mais Informações Acesse esses link: 

Versão 1.0

https://drive.google.com/file/d/1c1Dkg5h8shMgy57qeKJNdHKp3k2_nyhC/view?usp=drive_link

Versão 1.1

https://drive.google.com/file/d/1gINGouH8J3TmlzEP7YRnoY3WfKbuOgys/view?usp=sharing

### Etapa 3 - 3º Bimestre
* personagem principal(com metade dos sprites colocados)
* implementação das musicas ambientes e de locais específicos
* inimigos(protótipo)

Versão 2.0

https://drive.google.com/file/d/1mZ_39NnMO8JlvQ64knB1SR3A7jUU3Tob/view?usp=sharing

### Etapa 4 - 4º Bimestre
* personagem principal completo
* intro do jogo
* cenas relacionadas

Versão 3.0

https://drive.google.com/file/d/1pI3LnG0Q8I7GgsLa96GC66i_jO6z9fbG/view?usp=drive_link

Versão 3.1

* Menu Jogador 50% completo
* Iluminação dinâmica
* Bugs de colisão corrigidos

https://drive.google.com/file/d/1tEJtw2KsKlAmYOeNjEED2SInmfoIuAV5/view?usp=drive_link

Versão Final 
* segunda fase imcompleta
* inventario com alguns erros
* capacidade de pegar itens do chão

Executavel: https://drive.google.com/file/d/1wzkhAAKKDmLHU3HYLFuW0vG1fRMQoTPv/view?usp=drive_link

https://drive.google.com/file/d/1XSzz_L7phmsZJkuYMWOYq7g9lP9B6BLW/view?usp=drive_link

### Coisas descartadas:
* lista de sprites descartados:
* Obs: do que foi planejado, (mal planejamento por minha parte) não foi entregue o que eu queria infelizmente.
* Mapa original não será totalmente recriado( será recriado somente ate a parte depois da caverna de tutorial - imagem de Limgrave).

