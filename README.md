<div align="center">

**Português (Brasil)** · [English (US)](README.en-US.md) · [English (UK)](docs/i18n/README.en-GB.md) · [Español (España)](docs/i18n/README.es-ES.md) · [Español (Latinoamérica)](docs/i18n/README.es-419.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Italiano](docs/i18n/README.it.md) · [Nederlands](docs/i18n/README.nl.md) · [Polski](docs/i18n/README.pl.md) · [Русский](docs/i18n/README.ru.md) · [Українська](docs/i18n/README.uk.md) · [Türkçe](docs/i18n/README.tr.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md) · [简体中文](docs/i18n/README.zh-CN.md) · [繁體中文](docs/i18n/README.zh-TW.md) · [Български](docs/i18n/README.bg.md) · [Čeština](docs/i18n/README.cs.md) · [Dansk](docs/i18n/README.da.md) · [Ελληνικά](docs/i18n/README.el.md) · [Suomi](docs/i18n/README.fi.md) · [हिन्दी](docs/i18n/README.hi.md) · [Hrvatski](docs/i18n/README.hr.md) · [Magyar](docs/i18n/README.hu.md) · [Bahasa Indonesia](docs/i18n/README.id.md) · [Lietuvių](docs/i18n/README.lt.md) · [Norsk](docs/i18n/README.no.md) · [Română](docs/i18n/README.ro.md) · [Svenska](docs/i18n/README.sv-SE.md) · [ไทย](docs/i18n/README.th.md) · [Tiếng Việt](docs/i18n/README.vi.md)

</div>

<div align="center">

<img src="assets/logo.png" alt="Logo do NyxCord" width="180">

# NyxCord

**O Discord do seu jeito: cápsulas de vidro, neon roxo e animação em tudo — leve de verdade.**

[![Versão 0.8](https://img.shields.io/badge/vers%C3%A3o-0.8-5B00FF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![0.9 em desenvolvimento](https://img.shields.io/badge/0.9-em%20desenvolvimento-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)
[![Licença PolyForm Noncommercial](https://img.shields.io/badge/licen%C3%A7a-PolyForm%20Noncommercial-3D00A8?style=for-the-badge)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-5B00FF?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![Rust](https://img.shields.io/badge/Rust-3D00A8?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/dovalexyz/NyxCord)
[![RAM leve](https://img.shields.io/badge/RAM-dezenas%20de%20MB-8B3DFF?style=for-the-badge)](https://github.com/dovalexyz/NyxCord)

[![Hub do DoVale](https://img.shields.io/badge/Hub%20do%20DoVale-5B00FF?style=for-the-badge)](https://dovalexyz.github.io/DoValeHub/)
[![YouTube](https://img.shields.io/badge/YouTube-%40dovalexyz-3D00A8?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@dovalexyz)

</div>

Cliente Discord nativo escrito em Rust, leve, rápido e com design próprio:
cápsulas de vidro, cantos arredondados, neon personalizável e animação em
tudo — sem virar um peso no computador. Parado, o NyxCord consome quase nada
de processador e fica na casa das dezenas de MB de RAM.

> O código-fonte será publicado neste repositório em breve. Por enquanto,
> esta página documenta o que o NyxCord já tem.

## Aviso importante

O NyxCord é um cliente **não oficial** e não tem nenhuma ligação com o
Discord Inc. Usar clientes não oficiais pode violar os Termos de Serviço do
Discord e pode resultar em restrição ou banimento da conta. Use por sua
conta e risco.

O projeto é gratuito e sem fins comerciais (veja a [licença](LICENSE)).
Recursos pagos do Discord, como o Nitro, continuam sendo vendidos pelo
Discord: qualquer botão de compra leva ao site oficial, nada é cobrado
dentro do NyxCord.

## O que o NyxCord tem

### Design e personalização

- Interface própria em **cápsulas de vidro** com blur, servidores na
  horizontal no topo e **guias estilo navegador** (ícone, título e X em cada
  guia, com botão "+" para abrir uma nova).
- **Estilo iOS 28**: a opção de vidro da interface, separada do layout.
- Temas branco, cinza, escuro, Onyx e Violet aplicados no cliente inteiro,
  temas coloridos e **criador de tema personalizado** com até 10 cores em
  bolinhas, gradiente com direção diagonal, vertical ou horizontal e cor
  máxima de verdade (preto é `#000` mesmo).
- **Imagem de fundo** separada para as Configurações e para a tela inicial
  (aceita até 8K, com aviso de máximo recomendado de 4K).
- Cor das cápsulas automática pelo tema ou manual, **neon nas bordas** com
  cor, modo RGB e força de 0 a 200%, transparência separada para Card e
  Pop-Up e desfoque regulável nos cards e nas cápsulas.
- Margem das cápsulas ajustável mantendo tudo alinhado em qualquer valor.
- Cerca de 10 formas de ícone de servidor e **66 variantes de ícone do
  aplicativo** (padrão, cores, bandeiras de países, emojis e mais).
- **Fontes personalizadas**: fontes do Windows e importação de arquivo de
  fonte, além de cor personalizada dos textos.
- Pop-ups em cápsula de vidro, barra de rolagem seguindo o tema, caixa de
  texto bem redonda e contraste claro entre canal lido e não lido.
- Login com visual próprio roxo escuro sobre a página oficial de login do
  Discord (formulário, QR, captcha e MFA intactos).
- Salvar e carregar aparência e layout em arquivo, para levar seu visual
  para outro PC.

### Editor de layouts ("Mover layouts")

- Selecione qualquer cápsula ou card e mova, redimensione e troque a cor
  daquela peça ao vivo, com painel de edição no centro da tela.
- Mover move o desenho **e** a área clicável juntas; a peça fica ancorada na
  proporção certa e não some ao mudar zoom ou margem.
- Vale para tela inicial, Configurações, perfil, servidor e pop-ups
  principais. Atalho: `Ctrl+Shift+L`.

### Movimento e animação

- Efeito **wobbly** estilo compiz nas janelas e cápsulas, com toggle próprio.
- Animações suaves de troca de tela, guia e conta, que continuam fluidas
  mesmo com cliques rápidos.
- Opção de remover todas as animações para quem prefere tudo seco.

### Funções do dia a dia

- **Favoritos sem limite** (opção "Quebrar limite de favoritos", só local):
  fixe pessoas, canais e calls; DM fixada pode subir e descer na lista.
- **Troca rápida de conta** em cápsula própria, inclusive rolando o scroll
  sobre ela, com card de notificação de DM e menção das outras contas.
- Mensagens enviadas **à direita**, estilo mensageiro, com foto, nick, tag de
  servidor e horário alinhados (toggle em Aparência).
- Seta para baixo no chat recupera a última mensagem que você enviou.
- Silenciar servidor com um clique, Configurações do servidor direto no
  clique esquerdo e caixa de entrada no layout NyxCord.
- Som de "bloop" ao clicar, com importar som personalizado.
- **Visualizador de processos** redesenhado, com Modo simples e Modo nerd.
- Modo teste de aplicativos em Desenvolvedor (cole o ID e confirme).
- Easter eggs escondidos para quem clicar demais na logo ou digitar a
  palavra certa.

### Voz e mensagens

- **Fake Voice nativo**: Fake Mute e Fake Deafen juntos e sincronizados nos
  pop-ups do microfone e do fone, com tutorial nas Configurações e atalho
  opcional.
- **Fake Message**: edite a aparência de uma mensagem só na sua tela, sem
  enviar nada ao Discord.

### Music Workspace

- Botão de música que desliza o Discord para a esquerda e traz o workspace
  de música da direita, com mini-player persistente e estado preservado.
- YouTube enxuto dentro do cliente: login Google, Home, busca, inscrições,
  histórico e biblioteca, 720p como padrão, 1080p com aviso de consumo e
  modo só áudio para ficar leve.

### Idiomas

- Funções novas nascem traduzidas para **todas as linguagens do aplicativo**
  na mesma versão, seguindo o idioma configurado na conta. O português
  brasileiro é a língua de origem do projeto.

## Histórico de versões

- **0.2** — NyxCord nasce: nome, logo e executável próprios, guias estilo
  navegador, servidores na horizontal, tema Violet e insígnias locais.
- **0.3** — Vidro nas Configurações e layout NyxCord em cápsulas.
- **0.4** — Temas, imagem de fundo, blur e neon reguláveis, caixa de texto em
  pílula, pop-ups em cápsula e criador de tema colorido.
- **0.5** — Fundos separados, margem padrão de 14px, Amigos em três cápsulas,
  cor e gradiente das cápsulas, formas de ícone de servidor, neon RGB, troca
  rápida de conta e favoritos locais sem limite.
- **0.6** — Editor de layouts, cor completa no tema personalizado, botão
  Colar, caixa de entrada, headers arredondadas, contraste de canal lido e
  visualizador de processos.
- **0.7** — Fake Voice nativo, Fake Message, fontes personalizadas, cor
  personalizada de textos, 66 variantes de ícone do aplicativo, força do
  neon de 0 a 200% e transparências separadas de Card e Pop-Up.
- **0.8** — Neon RGB em todos os neons, bolinha de notificação na frente do
  neon, header de servidor arredondado, Music Workspace com YouTube, bloop
  ao clicar, salvar/carregar aparência e layout, mensagens à direita,
  notificações de outras contas, ícones de bandeiras de 202 países e
  territórios, vidro renomeado para "Estilo iOS 28" e animação wobbly.

## Em desenvolvimento: 0.9

A maior atualização até aqui está sendo construída:

- Só layout NyxCord, com **todas as telas redesenhadas** — até as menores —
  e Configurações reorganizadas, com lugares e títulos coerentes.
- Animação em absolutamente tudo: botões, hover, categorias, pop-ups,
  mutar/desmutar, perfil — nenhuma transição seca, mantendo o consumo
  parado perto de zero.
- Music Workspace redesenhado e só com YouTube.
- Correções de cache de avatares, crossfade ao trocar de servidor e guia,
  barra de título personalizada sempre preta e editor de layouts compatível
  com o novo design.

## Licença

Distribuído sob a **PolyForm Noncommercial License 1.0.0** — uso, mudança e
compartilhamento liberados para fins não comerciais, mantendo os avisos da
[licença](LICENSE). Vender ou usar para ganhar dinheiro não é permitido.

## Links

- **Hub do DoVale** — site pessoal do Pedro: https://dovalexyz.github.io/DoValeHub/
- **YouTube** — canal @dovalexyz: https://www.youtube.com/@dovalexyz
- **GitHub** — perfil do criador: https://github.com/dovalexyz
