<div align="center">

# LAC Block Studio

**Editor visual de comandos Triggerbox/CMD do Los Angeles Crimes, direto no celular.**
Crie seus scripts como projetos, monte o programa com blocos, copie o código gerado e cole na Triggerbox do jogo.

</div>

## Baixar e instalar

1. Vá na aba **[Releases](../../releases)** deste repositório e baixe o arquivo **`LAC-Block-Studio-v1.0.apk`** da versão mais recente.
2. Abra o arquivo baixado no celular. Se o Android pedir, permita **instalar aplicativos de fontes desconhecidas** para o navegador/gerenciador de arquivos que você usou.
3. Instale e abra. Funciona em Android 7.0 ou mais novo. O APK tem cerca de 13 MB.

> Atualizar é só instalar o APK novo por cima do antigo. Seu save, scripts e histórico continuam.

## O que ele faz

- **Editor profissional em Jetpack Compose Material 3**, com tema **preto e branco**: fundo branco e o resto preto.
- **Meus scripts**: tela inicial com seus projetos. Crie cada script com **nome, descrição e imagem de capa**.
- **241 capas pré-definidas** com nomes pesquisáveis, foto da sua galeria e capas favoritas pra acessar rapidinho.
- **15 blocos** de programação: eventos (entrar, clicar, permanecer), cooldown, spawnar/reparar veículo, veículo fantasma, explodir, desenhar ícone, condições (corrida, skin, capacete, dado, moeda) e comando personalizado.
- **220 comandos pré-definidos** prontos, separados dos blocos, com busca por nome e **hashtags de pesquisa** (`#roleplay`, `#sandbox`, `#spawn`, `#oficina` e mais).
- Botão flutuante **Adicionar** abre a biblioteca em folha inferior; o programa fica em **linha do tempo de blocos**, sem slider.
- **Veículos oficiais do jogo** na ordem certa: Sprinter, Chevelle, Hummingbird, JTM, Pride, Elissan, King, Zupra e Marock.
- **Detector de erros** com mais de 14 mil padrões: bloco na ordem errada, configuração inválida e erro de digitação no comando personalizado, com explicação e correção em um toque.
- **Código gerado na hora** em painel inferior, com botão de copiar.
- **Estrelinha ★ e histórico** automático dos últimos 50 programas.
- **Exportar e importar scripts** (`.lacscript.json`) pra compartilhar com amigos.
- **Salvamento automático** em Downloads: projetos, capas, configurações e onde você parou.
- **11 idiomas**, escolhidos na primeira abertura e trocáveis nas Configurações.
- Tela de abertura com **indicador de loading que muda de forma**, logo preto e branco sem fundo e duração de cerca de 5 segundos.
- **Configurações**: ligar/desligar a tela de loading e esconder as barras do sistema (tela cheia).

## Por que ele pede permissão de arquivos?

Porque o save mora **fora do app**, na pasta **`Download/LAC Block Studio/`**:

- Pode **desinstalar e instalar de novo** quando quiser: ao permitir o acesso a arquivos, o app pega a pasta em Downloads e continua exatamente de onde você parou — programa, scripts salvos, histórico e configurações.
- Não quer mais o save? **Apague a pasta `LAC Block Studio` de Downloads** e ele começa do zero.
- Sem permitir, o app funciona igual, mas o save fica dentro do app e some ao desinstalar.
- **Privacidade:** o app funciona 100% offline, não coleta dados, não envia nada pra internet e não tem anúncios. A permissão serve só pra ler e gravar a própria pasta em Downloads.

## Comandos: fontes e aviso

Este é um **editor feito por fã**, sem nenhuma ligação com os desenvolvedores do Los Angeles Crimes. Os comandos foram pesquisados e confirmados na **documentação oficial** do jogo ([lacrimesonline.com/doc](https://www.lacrimesonline.com/doc)) e na comunidade **[LACLab](https://laclab.pages.dev/triggerbox)** — obrigado aos dois. As condições de capacete, dado e moeda foram confirmadas pela LACLab (ainda não estão na documentação oficial).

Limitações conhecidas:

- O tempo do veículo fantasma é configurado em segundos (a documentação oficial não diz a unidade).
- Spawnar sem entrar usa coordenadas do mapa (`chat{/summon ...}`): confira a posição/rotação do seu mapa.
- Se um comando mudar numa atualização do jogo, abra uma issue aqui no repositório.

## Versões

Autor: **Bruno Nunes de Lima da Silva**.

- **Celular Android 1.0 (APK)** — versão completa reconstruída em Jetpack Compose Material 3, tema preto e branco, projetos com nome/descrição/capa, 241 capas pré-definidas, 15 blocos, 220 pré-definidos, detector de erros, 11 idiomas, estrela/histórico e salvamento automático. Cerca de 13 MB, Android 7.0+.
- **Computador 32 bits** — versão leve pra PC fraco ou antigo, um único `.exe` de 179 KB, sem instalador.
- **Computador 64 bits** — versão pra PC forte, com visual rico e animações, um único `.exe` de 4,7 MB, sem instalador.

Código fechado. Aplicativo feito por fã, sem ligação com os desenvolvedores do Los Angeles Crimes.

## Histórico de versões

Veja o [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Achou um bug ou tem uma ideia? Abra uma **[issue](../../issues)** — tem modelo prontinho pra relatório de bug e pra sugestão.

## Licença

**© Bruno Nunes de Lima da Silva — todos os direitos reservados. Código fechado.**
Este repositório é só a página de apresentação e download. É proibido copiar, redistribuir, modificar ou republicar o aplicativo (ou partes dele) sem permissão do autor. Baixar e usar o app no seu celular é liberado e bem-vindo. Veja [LICENSE.md](LICENSE.md).

---

## English summary

**LAC Block Studio** is a fan-made visual editor for Los Angeles Crimes Triggerbox/CMD commands, rebuilt 100% in Jetpack Compose Material 3 with a black-and-white theme (white background, black everything). It opens on a projects home (Meus scripts): create each script with a name, description and cover image — 241 searchable preset covers, your own gallery photo, and favorites. A floating Add button opens the library bottom sheet; blocks form a timeline, with no slider. It has 15 programming blocks, 220 ready-made preset combos with hashtag search, an error detector with 14,000+ patterns, star/history, script export/import, 11 interface languages, a morphing loading-indicator splash (about 5 seconds), and an autosave in `Download/LAC Block Studio/` that survives uninstalling. About 13 MB, Android 7.0+, fully offline, no data collection. Download the APK from **[Releases](../../releases)**. PC versions: 32 bits and 64 bits. Closed source: © Bruno Nunes de Lima da Silva, all rights reserved — free to download and use, not to copy or redistribute.
