# Black Zombies

🇧🇷 [Leia em português](#português)

A Zombies mode for **BLACK** on Windows. You need your own copy of the game for the original Xbox; everything else is included.

## How to download and install

You don't need a GitHub account, and you don't need to install Git.

### 1. Download the mod

1. Go to the top of this page: **https://github.com/Dash-mods/black-zombies**
2. Click the green **`<> Code`** button, above the list of files, on the right.
3. A small window opens (the "Clone" window). Ignore the link in it and click **Download ZIP**, the last option.
4. Your browser saves the file `black-zombies-main.zip`, usually in your **Downloads** folder.

### 2. Extract the ZIP

1. Open your **Downloads** folder.
2. Right-click `black-zombies-main.zip` and choose **Extract All...**, then **Extract**.
3. Open the extracted folder until you see a folder called **`zombies`**. That folder is the mod.

Don't run the mod from inside the ZIP: extract it first.

### 3. Put the mod beside your game

1. Create a new folder anywhere you like, for example `C:\BLACK`.
2. Put your extracted copy of the game in it, in a folder called exactly **`game`**. The file `default.xbe` must be directly inside `game`.
3. Copy the **`zombies`** folder into it too.

It should look like this:

```
C:\BLACK\
├── game\
│   ├── default.xbe
│   └── (the other files of your game)
└── zombies\
    ├── black.exe
    └── (the other files of the mod)
```

### 4. Play

1. Open the `zombies` folder and double-click **`black.exe`**.
2. Windows may show a blue warning, because the program has no digital signature. To run it, click **More info**, then **Run anyway**.
3. The first start takes a few seconds longer: the mod makes its files from your copy of the game (about 80 MB). Your `game` folder is only read, never changed.
4. In the main menu choose **ZOMBIES**, then **CEMETERY**.

## Updates

You download the mod only once. Each time you open it, it checks GitHub for a newer version, downloads only what changed and opens with the new maps and options. Your settings and saves are kept. Without internet, the game opens as it is.

To turn updates off, open `black.ini` in the `zombies` folder and set `auto_update = 0`.

## If something goes wrong

- **It says the game's files were not found:** check that `game` and `zombies` are side by side, and that `default.xbe` is directly inside `game`, not in another folder within it.
- **`black.exe` is missing:** your antivirus may have removed it. Look in its quarantine.
- **Another problem:** open an [issue](https://github.com/Dash-mods/black-zombies/issues) (this one needs a GitHub account), say what happened and attach the file `black.log` from the `zombies` folder.

## Good to know

- **The PC port is already included.** You don't need to download or build it to play the mod.
- **Already use the PC port?** Keep both: leave `port` and `zombies` as separate folders beside `game`, and don't copy the mod's files into `port`. Each has its own settings and saves, and any version of the port is fine.
- **New features of the PC port don't show up here by themselves.** The mod uses its own version of the port, and new features come in a mod update, after testing.
- **Which version of BLACK?** The American (NTSC-U) and the European (PAL) releases for the original Xbox work. The American one is recommended, because it is the most tested. PAL support is new: if you find a problem, please report it and say you use the PAL version. On PAL the mod is always in English.
- **No game files are included here**, and the mod does not run without your own copy.
- **Your PC:** Windows 10 or 11 and a graphics card with Direct3D 9.

## Credits

- PC port: [Spark198rus/black-pc](https://github.com/Spark198rus/black-pc)
- BLACK © Criterion Games / Electronic Arts. This is a fan project, not affiliated with them.

License: GPL-2.0. The source code is in `black-zombies-demo-source.zip`, on the [release page](https://github.com/Dash-mods/black-zombies/releases).

---

# Português

Um modo Zombies para o **BLACK** no Windows. Você precisa da sua própria cópia do jogo de Xbox original; todo o resto já vem incluído.

## Como baixar e instalar

Você não precisa ter conta no GitHub nem instalar o Git.

### 1. Baixe o mod

1. Vá até o topo desta página: **https://github.com/Dash-mods/black-zombies**
2. Clique no botão verde **`<> Code`**, acima da lista de arquivos, à direita.
3. Vai abrir uma janelinha (a janela "Clone"). Ignore o link que aparece nela e clique em **Download ZIP**, a última opção.
4. O navegador salva o arquivo `black-zombies-main.zip`, normalmente na pasta **Downloads**.

### 2. Extraia o ZIP

1. Abra a pasta **Downloads**.
2. Clique com o botão direito em `black-zombies-main.zip`, escolha **Extrair Tudo...** e depois **Extrair**.
3. Abra a pasta extraída até encontrar uma pasta chamada **`zombies`**. Ela é o mod.

Não abra o mod de dentro do ZIP: extraia primeiro.

### 3. Coloque o mod ao lado do jogo

1. Crie uma pasta nova onde quiser, por exemplo `C:\BLACK`.
2. Coloque nela a sua cópia extraída do jogo, em uma pasta chamada exatamente **`game`**. O arquivo `default.xbe` precisa estar direto dentro de `game`.
3. Copie também a pasta **`zombies`** para lá.

Deve ficar assim:

```
C:\BLACK\
├── game\
│   ├── default.xbe
│   └── (os outros arquivos do seu jogo)
└── zombies\
    ├── black.exe
    └── (os outros arquivos do mod)
```

### 4. Jogue

1. Abra a pasta `zombies` e dê dois cliques em **`black.exe`**.
2. O Windows pode mostrar um aviso azul, porque o programa não tem assinatura digital. Para abrir, clique em **Mais informações** e depois em **Executar assim mesmo**.
3. A primeira abertura demora alguns segundos a mais: o mod cria os arquivos dele a partir da sua cópia do jogo (cerca de 80 MB). A pasta `game` só é lida, nunca alterada.
4. No menu principal, escolha **ZOMBIES** e depois **CEMETERY**.

## Atualizações

Você baixa o mod uma vez só. Sempre que você abre, ele procura uma versão nova no GitHub, baixa apenas o que mudou e abre já com os mapas e opções novos. Suas configurações e seus saves continuam. Sem internet, o jogo abre como está.

Para desligar as atualizações, abra o `black.ini` na pasta `zombies` e deixe `auto_update = 0`.

## Se algo der errado

- **Diz que não achou os arquivos do jogo:** confira se `game` e `zombies` estão lado a lado e se o `default.xbe` está direto dentro de `game`, e não em outra pasta dentro dela.
- **O `black.exe` sumiu:** o antivírus pode ter removido. Procure na quarentena dele.
- **Outro problema:** abra uma [issue](https://github.com/Dash-mods/black-zombies/issues) (para isso, precisa de conta no GitHub), conte o que aconteceu e anexe o arquivo `black.log`, que fica na pasta `zombies`.

## Bom saber

- **O port de PC já vem incluído.** Você não precisa baixar nem compilar o port para jogar o mod.
- **Já usa o port de PC?** Fique com os dois: deixe `port` e `zombies` como pastas separadas ao lado de `game`, e não copie os arquivos do mod para dentro de `port`. Cada um tem as próprias configurações e saves, e qualquer versão do port serve.
- **As novidades do port de PC não aparecem aqui sozinhas.** O mod usa uma versão própria do port, e as novidades chegam em uma atualização do mod, depois de testadas.
- **Qual versão do BLACK?** Funciona com a americana (NTSC-U) e a europeia (PAL) de Xbox original. A americana é a recomendada, por ser a mais testada. O suporte à europeia é novo: se achar um problema, avise e diga que usa a versão PAL. Na europeia, o mod fica sempre em inglês.
- **Nenhum arquivo do jogo vem aqui**, e o mod não funciona sem a sua própria cópia.
- **Seu PC:** Windows 10 ou 11 e placa de vídeo com Direct3D 9.

## Créditos

- Port de PC: [Spark198rus/black-pc](https://github.com/Spark198rus/black-pc)
- BLACK © Criterion Games / Electronic Arts. Este é um projeto de fãs, sem ligação com eles.

Licença: GPL-2.0. O código-fonte está em `black-zombies-demo-source.zip`, na [página da release](https://github.com/Dash-mods/black-zombies/releases).
