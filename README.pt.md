<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo.png" alt="CutTheRope-Mod" width="340">
  </picture>
</p>

# CutTheRope-Mod

Um mod para o **Cubes and Portals** que traz o Om Nom e as mecânicas do *Cut the Rope* para o mundo
de blocos: pendure o doce numa corda, balance, corte a corda com um movimento do mouse e veja o
monstrinho verde abrir a boca e pegar o doce no ar.

> Projeto de fã, não oficial. Sem qualquer ligação com a ZeptoLab.
> *Cut the Rope* e o Om Nom são da ZeptoLab — este mod é uma homenagem feita por um fã.

![versão](https://img.shields.io/badge/vers%C3%A3o-1.0.1-green)
![jogo](https://img.shields.io/badge/Cubes%20and%20Portals-0.22.0--alpha.1-blue)

## O que tem dentro

**O Om Nom.** Ele nasce do ovo ou sai de dentro da caixa, anda pulando em vez de caminhar, e é vivo
nas coisas pequenas: os olhos passeiam e ele pisca enquanto está parado. Segure um doce perto dele e
ele faz carinha feliz, querendo. Dê o doce e ele passa a te seguir. Agache e toque nele para ele
sentar ("Sit") até você mandar levantar ("Up"). Bata nele e ele encolhe numa cúpula triste. De vez
em quando ele pede doce sozinho, e de vez em quando fica triste do nada.
Ele atravessa o lugar para comer o doce que está no chão, com uma boca que abre maior que o corpo
inteiro — e, se o doce vem caindo de cima, ele joga a cabeça para trás, escancara e pega no ar.
Se ele abrir a boca e o doce cair em outro lugar, ele fica triste alguns segundos.

**A corda.** Clique direito num bloco e a corda fica pendurada embaixo dele, balançando com física
de pêndulo de verdade. Clique direito na corda com o doce na mão e o doce fica preso na ponta.
Clique direito em **outra** corda de mão vazia e ela também se amarra no mesmo doce — então um doce
pode estar pendurado em duas ou três cordas ao mesmo tempo, puxado entre elas. Clique esquerdo dá um
tapa nele. Segure o botão direito e **mexa a câmera para o lado**: a lâmina branca sai naquela
direção e corta. O doce voa com a embalada que o balanço deu.

**A caixa.** "Feed with Candy": ponha no chão, clique com o direito, e dois olhos te espiam lá de
dentro, no escuro. Quinze segundos depois o Om Nom sai.

**A bolha.** O doce que encosta nela entra e sobe flutuando. Clique na bolha para estourar e o doce
volta a cair.

**A estrela.** Ela gira e brilha no ar. O doce que passar por ela a faz sumir numa chuva de faíscas
— a primeira estrela toca um som, a seguinte toca outro.

**A rampa.** Um escorregador de papelão. O doce que cai nela desce, passa de uma rampa para a outra
e sai disparado pela ponta de baixo — é o jeito de guiar o doce pela sala até o Om Nom.

**Doce no chão** empilha até seis por bloco. Agachado com o doce na mão você deixa um no chão;
agachado de mão vazia você pega um de volta.

**Logo da ZeptoLab.** Um item bônus. Clique direito segurando ele e um agradecimento aparece na
tela, com uma estrela girando.

## Instalar

Copie as duas pastas para o seu diretório de mods:

```
~/.cubes-and-portals/mods/cuttherope
~/.cubes-and-portals/mods/cuttherope_hud
```

Depois ative os dois na lista de mods do mundo. O `cuttherope` depende dos mods `animals`, `cane` e
`colors`, que já vêm com o jogo.

No jogo, `F5` recarrega os mods sem fechar nada.

## Controles

| O que você quer | Como |
|---|---|
| Pendurar uma corda | Clique direito num bloco com a corda na mão (ela nasce na célula de baixo) |
| Deixar a corda mais comprida | Clique direito no gancho de novo, com outra corda (até 4 blocos) |
| Pendurar o doce | Clique direito na corda com o doce na mão |
| Amarrar outra corda no mesmo doce | Clique direito na segunda corda de **mão vazia** |
| Empurrar o doce | Clique esquerdo na corda |
| **Cortar a corda** | Segure o botão direito perto dela e mexa a câmera para a esquerda ou direita |
| Estourar a bolha | Clique nela |
| Quebrar estrela ou bolha vazia | Clique esquerdo (o item volta para a bolsa) |
| Pôr bolha / estrela | Clique direito num bloco (fica do lado de onde você clicou, ou em cima) |
| Dar doce na mão | Clique direito nele com o doce |
| Sentar / levantar | Agachado, clique direito nele de mão vazia |
| Deixar doce no chão | Agachado, clique direito no chão com o doce |
| Pegar o doce de volta | Agachado, clique direito no monte de mão vazia |

## Receitas

Todas sem forma (shapeless).

| Item | Ingredientes | Faz |
|---|---|---|
| Doce | 2 cana-de-açúcar + 1 corante vermelho | 2 |
| Corda | 3 cana-de-açúcar | 3 |
| Rampa | 3 papéis + 1 corda | 2 |
| Bolha | 2 papéis + 1 corante azul | 2 |
| Estrela | 2 corantes amarelos + 1 branco | 1 |
| Ovo do Om Nom | 1 ovo + 2 doces + 1 corante lima | 1 |
| Caixa "Feed with Candy" | 4 papéis + 1 doce | 1 |

## Como ele é feito por dentro

O `cuttherope` é um mod de **duas metades** (`side = both`): o mundo roda no servidor — o Om Nom, a
física do pêndulo, os doces, as rampas — enquanto o desenho das cordas, das bolhas e das estrelas, e
o movimento de mouse que corta, rodam na máquina de quem joga, porque `core.render` e `core:input`
não existem no servidor. Num mundo de um jogador só não existe conexão nenhuma, então as duas
metades conversam pela memória em vez de usar `core.net`, e o balanço é desenhado a cada quadro.

O doce é uma coisa com lugar e velocidade, e cada corda é uma **amarra** sobre ele: "você não pode
estar a mais de L do meu gancho". É por isso que um doce pode estar preso em várias cordas, e por
isso cortar uma delas é só tirar uma amarra da lista.

Todos os modelos são gerados por Python, sem Blender:

| Script | Faz |
|---|---|
| `make_omnom.py` | `omnom.gltf` — o Om Nom e as 15 animações dele |
| `make_box.py` | a caixa, os doces do chão, os ícones dos itens |
| `make_candy.py` | `candy_world.gltf` — o doce que fica pendurado na corda |
| `make_bubble.py` | `bubble.gltf` e os reflexos pintados nela |
| `make_star.py` | `star.gltf` — a estrela de cinco pontas |

Rode qualquer um deles de dentro da pasta `cuttherope` (`python3 make_star.py`) para refazer aquele
arquivo. Eles precisam de `numpy` e `Pillow`.

## Créditos

- **ZeptoLab** — *Cut the Rope* e o Om Nom. Todo o crédito pelo personagem e pelo jogo original é
  deles; isto aqui é homenagem de fã, mais nada.
- **Cubes and Portals** — o jogo onde o mod roda.
- Sons tirados do jogo original, usados aqui num projeto de fã, sem fins comerciais.

## Licença

O código em Luau e os geradores em Python deste repositório são livres para ler, mudar e aprender.
Tudo que vem do *Cut the Rope* — o personagem, os sons, a cara das coisas — continua sendo da
ZeptoLab, então o mod é publicado como trabalho de fã sem fins comerciais, e não sob uma licença que
fingisse o contrário.<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo-dark.png">
    <img src="logo.png" alt="CutTheRope-Mod" width="340">
  </picture>
</p>

# CutTheRope-Mod

Um mod para o **Cubes and Portals** que traz o Om Nom e as mecânicas do *Cut the Rope* para o mundo
de blocos: pendure o doce numa corda, balance, corte a corda com um movimento do mouse e veja o
monstrinho verde abrir a boca e pegar o doce no ar.

> Projeto de fã, não oficial. Sem qualquer ligação com a ZeptoLab.
> *Cut the Rope* e o Om Nom são da ZeptoLab — este mod é uma homenagem feita por um fã.

![versão](https://img.shields.io/badge/vers%C3%A3o-2.3.0-green)
![jogo](https://img.shields.io/badge/Cubes%20and%20Portals-0.21.0--alpha.7-blue)

## O que tem dentro

**O Om Nom.** Ele nasce do ovo ou sai de dentro da caixa, anda pulando em vez de caminhar, e é vivo
nas coisas pequenas: os olhos passeiam e ele pisca enquanto está parado. Segure um doce perto dele e
ele faz carinha feliz, querendo. Dê o doce e ele passa a te seguir. Agache e toque nele para ele
sentar ("Sit") até você mandar levantar ("Up"). Bata nele e ele encolhe numa cúpula triste. De vez
em quando ele pede doce sozinho, e de vez em quando fica triste do nada.
Ele atravessa o lugar para comer o doce que está no chão, com uma boca que abre maior que o corpo
inteiro — e, se o doce vem caindo de cima, ele joga a cabeça para trás, escancara e pega no ar.
Se ele abrir a boca e o doce cair em outro lugar, ele fica triste alguns segundos.

**A corda.** Clique direito num bloco e a corda fica pendurada embaixo dele, balançando com física
de pêndulo de verdade. Clique direito na corda com o doce na mão e o doce fica preso na ponta.
Clique direito em **outra** corda de mão vazia e ela também se amarra no mesmo doce — então um doce
pode estar pendurado em duas ou três cordas ao mesmo tempo, puxado entre elas. Clique esquerdo dá um
tapa nele. Segure o botão direito e **mexa a câmera para o lado**: a lâmina branca sai naquela
direção e corta. O doce voa com a embalada que o balanço deu.

**A caixa.** "Feed with Candy": ponha no chão, clique com o direito, e dois olhos te espiam lá de
dentro, no escuro. Quinze segundos depois o Om Nom sai.

**A bolha.** O doce que encosta nela entra e sobe flutuando. Clique na bolha para estourar e o doce
volta a cair.

**A estrela.** Ela gira e brilha no ar. O doce que passar por ela a faz sumir numa chuva de faíscas
— a primeira estrela toca um som, a seguinte toca outro.

**A rampa.** Um escorregador de papelão. O doce que cai nela desce, passa de uma rampa para a outra
e sai disparado pela ponta de baixo — é o jeito de guiar o doce pela sala até o Om Nom.

**Doce no chão** empilha até seis por bloco. Agachado com o doce na mão você deixa um no chão;
agachado de mão vazia você pega um de volta.

**Logo da ZeptoLab.** Um item bônus. Clique direito segurando ele e um agradecimento aparece na
tela, com uma estrela girando.

## Instalar

Copie as duas pastas para o seu diretório de mods:

```
~/.cubes-and-portals/mods/cuttherope
~/.cubes-and-portals/mods/cuttherope_hud
```

Depois ative os dois na lista de mods do mundo. O `cuttherope` depende dos mods `animals`, `cane` e
`colors`, que já vêm com o jogo.

No jogo, `F5` recarrega os mods sem fechar nada.

## Controles

| O que você quer | Como |
|---|---|
| Pendurar uma corda | Clique direito num bloco com a corda na mão (ela nasce na célula de baixo) |
| Deixar a corda mais comprida | Clique direito no gancho de novo, com outra corda (até 4 blocos) |
| Pendurar o doce | Clique direito na corda com o doce na mão |
| Amarrar outra corda no mesmo doce | Clique direito na segunda corda de **mão vazia** |
| Empurrar o doce | Clique esquerdo na corda |
| **Cortar a corda** | Segure o botão direito perto dela e mexa a câmera para a esquerda ou direita |
| Estourar a bolha | Clique nela |
| Quebrar estrela ou bolha vazia | Clique esquerdo (o item volta para a bolsa) |
| Pôr bolha / estrela | Clique direito num bloco (fica do lado de onde você clicou, ou em cima) |
| Dar doce na mão | Clique direito nele com o doce |
| Sentar / levantar | Agachado, clique direito nele de mão vazia |
| Deixar doce no chão | Agachado, clique direito no chão com o doce |
| Pegar o doce de volta | Agachado, clique direito no monte de mão vazia |

## Receitas

Todas sem forma (shapeless).

| Item | Ingredientes | Faz |
|---|---|---|
| Doce | 2 cana-de-açúcar + 1 corante vermelho | 2 |
| Corda | 3 cana-de-açúcar | 3 |
| Rampa | 3 papéis + 1 corda | 2 |
| Bolha | 2 papéis + 1 corante azul | 2 |
| Estrela | 2 corantes amarelos + 1 branco | 1 |
| Ovo do Om Nom | 1 ovo + 2 doces + 1 corante lima | 1 |
| Caixa "Feed with Candy" | 4 papéis + 1 doce | 1 |

## Como ele é feito por dentro

O `cuttherope` é um mod de **duas metades** (`side = both`): o mundo roda no servidor — o Om Nom, a
física do pêndulo, os doces, as rampas — enquanto o desenho das cordas, das bolhas e das estrelas, e
o movimento de mouse que corta, rodam na máquina de quem joga, porque `core.render` e `core:input`
não existem no servidor. Num mundo de um jogador só não existe conexão nenhuma, então as duas
metades conversam pela memória em vez de usar `core.net`, e o balanço é desenhado a cada quadro.

O doce é uma coisa com lugar e velocidade, e cada corda é uma **amarra** sobre ele: "você não pode
estar a mais de L do meu gancho". É por isso que um doce pode estar preso em várias cordas, e por
isso cortar uma delas é só tirar uma amarra da lista.

Todos os modelos são gerados por Python, sem Blender:

| Script | Faz |
|---|---|
| `make_omnom.py` | `omnom.gltf` — o Om Nom e as 15 animações dele |
| `make_box.py` | a caixa, os doces do chão, os ícones dos itens |
| `make_candy.py` | `candy_world.gltf` — o doce que fica pendurado na corda |
| `make_bubble.py` | `bubble.gltf` e os reflexos pintados nela |
| `make_star.py` | `star.gltf` — a estrela de cinco pontas |

Rode qualquer um deles de dentro da pasta `cuttherope` (`python3 make_star.py`) para refazer aquele
arquivo. Eles precisam de `numpy` e `Pillow`.

## Créditos

- **ZeptoLab** — *Cut the Rope* e o Om Nom. Todo o crédito pelo personagem e pelo jogo original é
  deles; isto aqui é homenagem de fã, mais nada.
- **Cubes and Portals** — o jogo onde o mod roda.
- Sons tirados do jogo original, usados aqui num projeto de fã, sem fins comerciais.

## Licença

O código em Luau e os geradores em Python deste repositório são livres para ler, mudar e aprender.
Tudo que vem do *Cut the Rope* — o personagem, os sons, a cara das coisas — continua sendo da
ZeptoLab, então o mod é publicado como trabalho de fã sem fins comerciais, e não sob uma licença que
fingisse o contrário.
