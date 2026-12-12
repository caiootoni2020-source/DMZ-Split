# DMZ Split – tela dividida para Minecraft 1.20.1 (Forge)

O Minecraft não consegue desenhar dois jogadores na mesma janela. O jeito que funciona
(e que funciona em **qualquer modpack Forge 1.20.1**) é abrir o jogo **duas vezes** e colocar
as duas janelas lado a lado. Este mod faz a parte chata:

- encaixa a janela em: tela cheia, metades (esquerda/direita/cima/baixo) ou quartos (4 cantos);
- desliga a pausa automática quando a janela perde o foco (senão o jogo trava sozinho);
- botões para **abrir o mundo para LAN** na porta fixa 25565 e **entrar** em `localhost:25565`.

## 1. Compilar (igual ao DMZ Pad)
1. Crie um repositório no GitHub (ex.: `dmzsplit`), envie **todo o conteúdo desta pasta**
   (inclusive a pasta oculta `.github`).
2. Aba **Actions** → rode **Build mod** → baixe o artefato `dmzsplit-jar` → dentro do zip está o `.jar`.

## 2. O que você precisa
- **Duas contas Minecraft Java** (uma em cada janela).
- Memória RAM para duas cópias do modpack (recomendo 16 GB ou mais; 4–6 GB para cada instância).
- Um launcher que abra **duas contas ao mesmo tempo**. O app do CurseForge só usa uma conta,
  então use o **Prism Launcher** (gratuito, prismlauncher.org).

## 3. Montando as duas instâncias no Prism Launcher
1. Instale o Prism Launcher e adicione suas duas contas (ícone de perfil → *Gerenciar contas*).
2. *Adicionar instância* → *Importar* → escolha o `.zip` do modpack exportado do CurseForge (o `DMZ.zip`).
   Se algum mod pedir download manual, siga o que o Prism mostrar.
3. Na instância importada, copie **DMZ Pad** e **DMZ Split** (os dois `.jar`) para a pasta `mods`
   (botão direito → *Pasta* → *Mods*).
4. Botão direito na instância → **Copiar instância**. Agora você tem a Jogador 1 e a Jogador 2.
5. Em cada instância, botão direito → *Conta* e escolha a conta diferente para cada uma.
   Dê mais de 4 GB em *Configurações → Java* de cada instância.
6. Importante: os **mods precisam ser idênticos** nas duas (por isso copie a instância).

## 4. Jogando
1. Abra a **instância 1**, no menu inicial clique **Tela dividida** (canto superior esquerdo) e escolha, por exemplo, *Metade esquerda*.
2. Abra a **instância 2**, escolha *Metade direita*.
3. Na instância 1 entre no seu mundo → `Esc` → **Tela dividida** → aba **Conexão (LAN)** → **Abrir para LAN**.
4. Na instância 2, no menu inicial: **Tela dividida** → **Conexão (LAN)** → **Entrar** (endereço `localhost:25565`).
5. Para 4 jogadores, repita com mais instâncias e use os quartos (precisa de mais RAM).

Atalhos: **F10** muda a posição da janela (Shift volta), **F9** abre o menu. Ambos podem ser trocados em Opções → Controles.
Com *Posicionar ao abrir o jogo* ligado, a janela se encaixa sozinha toda vez que abrir.

## 5. Controles (2 controles, ou 1 controle + teclado/mouse)
- O **teclado e o mouse** vão sempre para a janela que está em foco (a que você clicou por último).
- O **DMZ Pad 0.6.0** agora tem, em *Opções → Controles → Controle (DMZ Pad)*, dois botões novos:
  - **Controle: auto / 1 / 2 / 3 / 4** → qual controle aquela instância usa;
  - **Sem foco: SIM** → a instância continua lendo o controle mesmo com a janela sem foco.
- **Dois controles:** instância 1 = Controle 1, instância 2 = Controle 2, os dois com *Sem foco: SIM*.
  (A janela com foco não importa; os dois controles funcionam ao mesmo tempo.)
- **Controle + teclado/mouse:** a instância do teclado/mouse fica com *Controle: 2* (ou sem controle ligado)
  e a do controle usa *Controle 1* com *Sem foco: SIM*. Clique na janela do teclado/mouse para jogar nela.
- Dica: o número do controle é a ordem em que o Windows os detecta; se trocar, mude o número.
- Dica: em um controle que mexe o cursor nos menus, deixe a janela do outro jogador em um menu/mundo aberto.

## 6. Limitações honestas
- É preciso 2 contas e muita RAM; o jogo roda duas vezes.
- Se uma janela fica pequena (quartos), o Minecraft reduz a interface; use *GUI Scale* menor em Opções → Vídeo.
- Não foi testado por mim em uma máquina real: se algo falhar, mande o `latest.log` e a descrição.
