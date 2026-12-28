# Full Screen

O EuroScope em ecrã inteiro com a tecla F11.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Full-Screen-Manual-PT.pdf)

![Full Screen](images/full-screen.png)

## Instalar e usar, em resumo

1. Descarrega [`Full-Screen-Setup.exe`](download/Full-Screen-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Full-Screen.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. Clica no radar e carrega em <kbd>F11</kbd>.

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

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Full-Screen-Setup.exe`](download/Full-Screen-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Full-Screen.zip`](download/Full-Screen.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Full-Screen.dll`](download/Full-Screen.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Full-Screen-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Full-Screen.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Full-Screen.dll**.
3. Clica em **Full Screen** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Full-Screen.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Full Screen**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## No radar

### Antes e depois do F11

![Antes e depois do F11](images/full-screen-numbered.png)

## Passo a passo

### Ecrã inteiro

1. Clica no radar e carrega em <kbd>F11</kbd>.
2. O radar passa a ocupar o monitor onde está a janela do EuroScope.
3. <kbd>F11</kbd> outra vez volta ao tamanho que tinhas.

### Usar os menus do EuroScope

1. Carrega em <kbd>F11</kbd>, muda o que precisas (**CONNECT**, **OTHER SET**...) e carrega outra vez em <kbd>F11</kbd>.

## Comandos

| Comando | O que faz |
|---|---|
| `F11` | Entra e sai do ecrã inteiro. |
| `.LFRFULL` | O mesmo, escrito na linha de comandos. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| A barra de menus do EuroScope continua à vista. | Em **OTHER SET** > **Plug-ins...**, passa o ecrã que usas para a lista **Allowed to draw on types**: é assim que o plugin sabe a altura da barra. |
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Full-Screen/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Full-Screen
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
