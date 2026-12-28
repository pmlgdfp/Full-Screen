# Full Screen

O EuroScope em ecrã inteiro com a tecla F11.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Full-Screen/releases/latest) · [Manual em PDF](manual/Full-Screen-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Full-Screen/total?label=downloads)

![Full Screen](images/full-screen.png)

## Instalar e usar, em resumo

1. Descarrega [`Full-Screen-Quick.exe`](https://github.com/pmlgdfp/Full-Screen/releases/latest/download/Full-Screen-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. Clica no radar e carrega em <kbd>F11</kbd>.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Full Screen** tira a barra de título do Windows e a barra de menus do EuroScope, para o radar ocupar o ecrã todo. A mesma tecla volta a pô-las.

### Para que serve

- Ter mais espaço para o radar.
- Tapar a barra de tarefas enquanto controlas.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Full-Screen/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Full-Screen-Quick.exe`](https://github.com/pmlgdfp/Full-Screen/releases/latest/download/Full-Screen-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Full-Screen-Setup.exe`](https://github.com/pmlgdfp/Full-Screen/releases/latest/download/Full-Screen-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Full-Screen.zip`](https://github.com/pmlgdfp/Full-Screen/releases/latest/download/Full-Screen.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Full-Screen.dll`](https://github.com/pmlgdfp/Full-Screen/releases/latest/download/Full-Screen.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Full-Screen-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Full Screen** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Full-Screen-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Full-Screen-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Full-Screen.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Full-Screen.dll**.
3. Clica em **Full Screen** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Full-Screen-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Full-Screen-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Full Screen**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

## No radar

### Antes e depois do F11

![Antes e depois do F11](images/full-screen-numbered.png)

## Passo a passo

### Ecrã inteiro

1. Clica no radar e carrega em <kbd>F11</kbd>.
2. O radar passa a ocupar o monitor onde está a janela do EuroScope.
3. <kbd>F11</kbd> outra vez volta ao tamanho que tinhas.

### Esconder também a barra de baixo

1. Escreve `.LFRBAR` e carrega em <kbd>Enter</kbd>: o chat e a linha de comandos saem do ecrã e o radar ocupa esse espaço.
2. Continuas a poder escrever: o que escreves aparece num quadrado em baixo.
3. `.LFRBAR` outra vez volta a mostrá-la. Para ler as mensagens com ela escondida, junta o projeto **Message-Window**.

### Usar os menus do EuroScope

1. Carrega em <kbd>F11</kbd>, muda o que precisas (**CONNECT**, **OTHER SET**...) e carrega outra vez em <kbd>F11</kbd>.

> [!NOTE]
> No EuroScope, o <kbd>F11</kbd> aproxima o mapa e o <kbd>F12</kbd> afasta. Com esta ferramenta o <kbd>F11</kbd> passa a ser o ecrã inteiro: para aproximar, usa a roda do rato.

## Comandos

| Comando | O que faz |
|---|---|
| `F11` | Entra e sai do ecrã inteiro. |
| `.LFRFULL` | O mesmo, escrito na linha de comandos. |
| `.LFRBAR` | Esconde ou mostra a barra de baixo do EuroScope. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| A barra de menus do EuroScope continua à vista. | Em **OTHER SET** > **Plug-ins...**, passa o ecrã que usas para a lista **Allowed to draw on types**: é assim que o plugin sabe a altura da barra. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Full-Screen/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Full-Screen
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
