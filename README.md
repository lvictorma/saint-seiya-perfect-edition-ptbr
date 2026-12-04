# Saint Seiya: Ougon Densetsu Hen — Perfect Edition | PT-BR

**Os Cavaleiros do Zodíaco: A Lenda Dourada — Edição Completa**  
**WonderSwan Color • Bandai • 2003 • Versão 0.90**

## Sobre o projeto

Projeto independente de tradução integral para o português brasileiro de *Saint Seiya: Ougon Densetsu Hen — Perfect Edition*, jogo lançado no Japão para WonderSwan Color que reúne e recria as aventuras dos dois jogos clássicos de Saint Seiya do Famicom. Acompanhe Seiya e os demais Cavaleiros de Bronze da Guerra Galática à batalha no Santuário, combinando exploração, treinamento e combates estratégicos.

A tradução está integralmente implementada. A versão v0.90 disponibiliza o trabalho à comunidade enquanto prossegue a etapa de revisão e homologação final, com foco na fidelidade ao original japonês e na preservação da experiência de jogo.

## 🎮 Ficha técnica

| Informação | Detalhes |
|---|---|
| Jogo | Saint Seiya: Ougon Densetsu Hen — Perfect Edition |
| Plataforma | WonderSwan Color |
| Ano | 2003 |
| Publicadora | Bandai |
| Idioma original | Japonês |
| Tradução | Português brasileiro |
| Projeto | Soldier Dream Projects |
| Versão pública | v0.90 |
| Status | Tradução integral implementada — revisão final pendente |

## 🎯 Características da tradução

- Diálogos da campanha, tutoriais e mensagens de combate.
- Tela-título, menus, atributos, armaduras e sistema de viagem.
- Nomes de personagens, locais e técnicas, com terminologia familiar aos fãs brasileiros.
- Inscrições gráficas dos golpes especiais e mensagens desenhadas, incluindo a cena da praia.
- Telas de nascimento e signos, senhas, Modo Duelo e créditos de tradução.
- Revisão de pontuação, acentuação, alinhamento e legibilidade, respeitando as limitações do jogo.

## 🖼️ Capturas de tela

### Tela inicial

<p align="center"><img src="screenshots/01-titulo.png" alt="Tela inicial de Saint Seiya Perfect Edition em português" width="448"></p>

### Interfaces e campanha

| Tutorial de Marin | Atributos e armadura |
| --- | --- |
| ![Tutorial de Marin](screenshots/02-tutorial-marin.png) | ![Atributos e armadura](screenshots/03-atributos.png) |

| Exploração | Menu de viagem | Casa de Mu |
| --- | --- | --- |
| ![Exploração](screenshots/04-exploracao.png) | ![Menu de viagem](screenshots/05-viagem.png) | ![Casa de Mu](screenshots/06-dialogo-mu.png) |

| Distribuição de poderes | Mensagem de combate | Sistema de senhas |
| --- | --- | --- |
| ![Distribuição de poderes](screenshots/07-poderes.png) | ![Mensagem de combate](screenshots/11-acao-de-combate.png) | ![Sistema de senhas](screenshots/12-senha.png) |

### Golpes especiais traduzidos

**Inscrição animada — Cometa de Pégaso**

<p align="center"><img src="screenshots/13-cometa-de-pegaso-inscricao.png" alt="Cometa de Pégaso: inscrição animada em português durante a batalha" width="448"></p>

| Cometa de Pégaso | Trovão Aurora | Onda Relâmpago |
| --- | --- | --- |
| ![Barra Cometa de Pégaso](screenshots/08-cometa-de-pegaso.png) | ![Barra Trovão Aurora](screenshots/09-trovao-aurora.png) | ![Barra Onda Relâmpago](screenshots/10-onda-relampago.png) |

As capturas desta galeria são identificadas na documentação do projeto como provenientes da V0.90 (build V584). A inscrição animada foi capturada no quadro 42.355 de uma reprodução da campanha no Beetle; as demais imagens provêm dos testes anteriores.

## ⚙️ Desenvolvimento

Este é um projeto de fãs desenvolvido com auxílio de inteligência artificial (ChatGPT e Claude), engenharia reversa, programação, ferramentas de emulação e revisão humana. As decisões editoriais e a direção do projeto ficaram a cargo de LVICTOR. A ROM japonesa foi a referência principal; a tradução buscou conservar as mecânicas, as animações, as paletas e a apresentação do jogo.

## 🧪 Testes e validações

- Campanha completa documentada no Beetle WonderSwan.
- Conclusão das batalhas finais e chegada aos créditos no Mesen e no Ares, a partir de etapas retomadas.
- Verificação dos ponteiros textuais, codificação, recursos gráficos e integridade do patch.
- Testes de regressão audiovisual, desempenho, menus, senhas, doze signos e missões opcionais.
- Modo Duelo testado entre dois consoles emulados, com uma ponte serial experimental.

## 📋 Estado atual e validação final

A tradução está completa e passou por diversas etapas de testes técnicos e de emulação. **Ainda falta a revisão humana integral in-game, mediante uma campanha completa, do início ao fim**, para verificar a qualidade textual, contextual, terminológica e gráfica da tradução e identificar eventuais problemas de funcionamento.

A v0.90 é uma versão pública de testes, anterior à homologação definitiva da versão 1.0. Não houve homologação em hardware físico nem campanhas contínuas independentes desde Novo Jogo no Mesen e no Ares. A auditoria gráfica foi ampla, mas não exaustiva. Algumas inscrições raras foram verificadas em laboratório, sem confirmação de todos os seus acionamentos naturais. Nenhuma mudança de jogabilidade foi introduzida para forçar sua exibição.

## 📦 Downloads

Acesse a [Release v0.90](https://github.com/lvictorma/saint-seiya-perfect-edition-ptbr/releases/tag/v0.90) para baixar gratuitamente o pacote `Saint-Seiya-Perfect-Edition-WSC-PTBR-v0.90.zip` ou o patch IPS individual.

## 🔧 Instruções de instalação

Extraia os arquivos do pacote ZIP e aplique `Saint-Seiya-Perfect-Edition-WSC-PTBR-v0.90.ips` à sua própria cópia da ROM japonesa original, com o aplicador Python incluso, Floating IPS ou outro aplicador IPS compatível.

| Verificação | Original (JP) | Traduzida (PT-BR) |
|---|---|---|
| CRC32 | `6E8A792D` | `A4F13054` |
| Tamanho | 2.097.152 bytes | 2.097.152 bytes |

O pacote inclui instruções detalhadas e verificação de integridade. Abra a ROM traduzida `.wsc` no emulador de WonderSwan Color. Não é necessário substituir ou apagar a ROM original.

## 📜 Histórico de versões

- **v0.90:** tradução integral implementada; primeira versão pública de testes, com revisão humana integral in-game pendente.

## 🤝 Colaboração da comunidade

A participação da comunidade é bem-vinda para a revisão final. Encontrou algum texto incorreto, caractere japonês residual, problema de apresentação, falha sonora ou travamento? Abra uma [Issue neste repositório](https://github.com/lvictorma/saint-seiya-perfect-edition-ptbr/issues) e informe o emulador e sua versão, a cena, os passos para reproduzir o problema e, se possível, uma captura de tela ou savestate. Informe também o CRC32 da ROM traduzida. Não envie arquivos de ROM.

## 👤 Créditos

### Tradução e desenvolvimento

| Responsável | Contribuição |
|---|---|
| **LVICTOR** | Idealização, direção do projeto, decisões editoriais e revisão da tradução. |
| **ChatGPT (OpenAI)** | Assistência à tradução, engenharia reversa, programação e testes técnicos. |
| **Claude (Anthropic)** | Assistência técnica à tradução, desenvolvimento, análise e testes. |
| **Soldier Dream Projects** | Identidade institucional do projeto independente de tradução. |

### Obra original

- **Masami Kurumada** — criação de Saint Seiya.
- **Shueisha e Toei Animation** — titulares associados à obra original e à adaptação animada.
- **Bandai (2003)** — publicação do jogo original.

## 🌐 Links oficiais

- [Soldier Dream Projects — Portal oficial](https://lvictorma.github.io/)
- [Soldier Dream Projects — GitHub](https://github.com/lvictorma)
- [Saint Seiya: Saint Paradise — Game Boy](https://github.com/lvictorma/saint-seiya-paradise-ptbr)
- [Discussões da comunidade](https://github.com/lvictorma/saint-seiya-perfect-edition-ptbr/discussions)

## 📌 Aviso legal

Os direitos sobre a obra, o jogo, seus personagens e demais elementos originais pertencem aos respectivos titulares. Este é um projeto independente de fãs, sem vínculo oficial com a Bandai ou os demais detentores dos direitos. Distribui-se exclusivamente o patch de tradução e sua documentação; nenhuma ROM completa é fornecida.

---

**[SOLDIER DREAM PROJECTS](https://lvictorma.github.io/)**  
Inovação e Nostalgia  
DEV • RETRO • WEB
