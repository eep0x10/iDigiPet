[← idigipet](../README.pt-BR.md) · [Como jogar](JOGO.md) · [Suporte](#se-algo-der-errado)

# Do download ao primeiro ovo

Este caminho foi testado com um iPhone 13 mini, Windows e Sideloadly. Serve para um iPhone comum com **iOS 17 ou superior**. Você pode usar uma Conta Apple gratuita e o IPA pronto. Não precisa de Mac, Xcode ou jailbreak.

> **Reserve um cabo de dados para a primeira instalação.** A renovação pode funcionar pelo Wi-Fi depois do pareamento. A assinatura gratuita expira em sete dias. O computador que faz a renovação precisa voltar a ficar disponível antes disso.

## 1. Baixe o arquivo no computador

1. Abra [a última versão em Releases](https://github.com/eep0x10/iDigiPet/releases/tag/v2.9.0) no computador. Não é preciso entrar no GitHub para baixar uma versão pública.
2. Em **Assets**, escolha **[idigipet.ipa](https://github.com/eep0x10/iDigiPet/releases/download/v2.9.0/idigipet.ipa)**. É o jogo completo com widget e Atividade ao Vivo. Guarde o arquivo no PC, sem descompactar o IPA.

## 2. Prepare o Windows

- Baixe o instalador de Windows no [site oficial do Sideloadly](https://sideloadly.io/). Confira ali os requisitos da sua versão. Para Windows, a página oferece os links das versões web de **iTunes** e **iCloud** da Apple.
- Se você já usa as versões da Microsoft Store, leia a orientação no site antes de trocar os programas. Confira se seus arquivos e backups estão seguros.
- Instale os componentes necessários e abra o Sideloadly. No Mac, use a versão para macOS e faça o pareamento pelo Finder.

## 3. Conecte e reconheça o iPhone

1. Desbloqueie o iPhone e conecte-o ao seu próprio computador com um cabo que transmita dados.
2. Se aparecer **Confiar Neste Computador?**, confirme no iPhone e digite nele o código do aparelho.
3. Confira no iTunes ou Finder se o iPhone está visível. No Sideloadly, o campo **iDevice** deve mostrar seu aparelho com **@USB**. Se houver mais de um, escolha pelo nome.

## 4. Assine e instale

| Onde olhar no Sideloadly | O que fazer |
|---|---|
| Ícone de IPA à esquerda | Arraste `idigipet.ipa` sobre ele. Confira o nome do arquivo. |
| **iDevice** | Selecione seu iPhone. |
| **Apple ID** | Digite o e-mail da sua Conta Apple. |
| **Advanced Options** | Mantenha o identificador automático. A indicação **Dropping 0 of 1 plug-ins** confirma que a extensão do widget será mantida. |
| Setas circulares ao lado de **Start** | Ative a atualização automática se quiser usar a renovação em segundo plano. |
| **Start** | Inicie, deixe o iPhone desbloqueado e aguarde **Done** e **InstallComplete**. |

Se o Sideloadly pedir autenticação ou um código de dois fatores, confirme a solicitação no seu próprio aparelho. Não envie senhas, códigos, capturas da sua conta ou identificadores do iPhone para outras pessoas. Use apenas arquivos de origem conhecida.

> **Já usava o Pulso ou uma versão anterior?** Este projeto manteve o identificador interno `com.eep0x10.pulso` para atualizar por cima da instalação anterior. Com a mesma conta, isso pode substituir o Pulso. O jogo usa chaves de dados separadas. Não apague o app antes de atualizar.

## 5. Abra o jogo no iPhone

Se o app abrir normalmente, vá para o próximo passo. Se aparecer um aviso, siga apenas a linha correspondente.

| Aviso | Caminho no iPhone |
|---|---|
| Desenvolvedor não confiável | **Ajustes → Geral → VPN e Gerenciamento de Dispositivo**. Em App de Desenvolvedor, selecione a sua própria conta e confirme a confiança. Confira o nome antes de prosseguir. |
| Modo Desenvolvedor exigido | **Ajustes → Privacidade e Segurança → Modo Desenvolvedor**. Leia o aviso, ative se concordar, reinicie e confirme no aparelho. Essa configuração permite executar apps de desenvolvimento e reduz proteções do sistema. [Orientação da Apple](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device). |

Abra **idigipet**. Na primeira partida, deslize a lista de ovos e veja o bebê à direita de cada um. O apelido é opcional. **Avisos de nascimento e evolução** pede autorização para notificações locais. O ovo leva um minuto para chocar, mesmo se você fechar o app. Para renomear depois, abra **Meu perfil**. Se já houver uma partida, o app deve abrir no habitat. Escolher outro ovo substitui o companheiro atual e mantém a coleção e a maestria.

<p align="center">
<img src="assets/adopt.png" width="30%" alt="Lista de ovos com o bebê que vai nascer">
<img src="assets/habitat.png" width="30%" alt="Companheiro no habitat logo após entrar no jogo">
<img src="assets/widget.png" width="30%" alt="Prévia dos três tamanhos de widget">
</p>

## 6. Adicione o widget

1. Com o parceiro adotado, abra **Meu perfil** dentro do jogo e toque em **Atualizar widget**. Volte à Tela de Início.
2. Mantenha uma área vazia pressionada. Toque em **Editar → Adicionar Widget** ou no sinal **+**, conforme a versão do iOS.
3. Procure **idigipet → Meu companheiro**. Deslize para escolher pequeno, médio ou grande. Toque em **Adicionar Widget**.
4. Reabra **Meu perfil** e confira o nome e o horário da última leitura. A confirmação registra a leitura feita pela extensão. A tela pode mudar depois, quando o iOS aplicar a atualização.

**Passeio automático no widget** vem ligado. Com o parceiro acordado, observe o cenário por dez segundos sem tocar. O relógio continua mostrando só horas e minutos. O parceiro usa uma sequência de poses durante o tempo em que o iOS atualiza o temporizador. Toque no centro para avançar na rota. A área do relógio abre o jogo. Quando o parceiro dorme, ele fica quieto.

Se aparecerem imagens sobrepostas, um espaço vazio ou pausas, abra **Meu perfil** dentro do app, desligue **Passeio automático no widget** e toque em **Atualizar widget**. Nesse modo o parceiro se move na troca de entradas do widget e ao tocar no cenário. Com **Reduzir Movimento**, a troca pode acontecer sem transição. A [Apple limita as animações de atualização a dois segundos](https://developer.apple.com/documentation/widgetkit/animating-data-updates-in-widgets-and-live-activities). O uso do temporizador para alternar poses é experimental.

<p align="center">
<img src="assets/widget.png" width="34%" alt="Passeio automático nos três tamanhos do widget">
<img src="assets/turn.png" width="34%" alt="Passeio por toque com Babydmon no deserto">
</p>

**Vindo do build 12 ou anterior?** Remova apenas o widget antigo da Tela de Início e adicione o novo uma vez. A extensão usa um identificador de widget novo. O app e o save devem permanecer instalados.

## 7. Mostre o Digimon na Tela Bloqueada

Em **Meu perfil**, toque em **Mostrar cuidados na Tela Bloqueada**. Autorize a Atividade ao Vivo se o iPhone perguntar. Bloqueie a tela. O sprite fica à esquerda. À direita aparecem a espécie, as quatro necessidades, a mensagem e o horário da leitura. Outras pessoas com acesso à tela podem ver essas informações.

<p align="center"><img src="assets/lock.png" width="38%" alt="Prévia de duas leituras da Atividade ao Vivo no simulador"></p>

O tamanho do retrato acompanha a evolução. Com o passeio automático ligado, o parceiro acordado muda de pose na área esquerda. Se a tela estiver apagada ou o sistema pausar o temporizador, o movimento pode parar. Com o parceiro acordado, autentique-se com o Face ID e toque no sprite à esquerda para cumprimentá-lo. O cumprimento solicita uma animação breve, sem alterar XP ou necessidades. A [Apple exige autenticação para os botões interativos](https://developer.apple.com/documentation/widgetkit/adding-interactivity-to-widgets-and-live-activities). A tela pode permanecer estática entre as atualizações.

Essa atividade é temporária. Reabra a partida para atualizar os números. Se uma atividade antiga ainda estiver aberta após a atualização, toque em **Encerrar na Tela Bloqueada** e ative de novo. Para ocultar o cartão, basta encerrar a atividade. O widget da Tela de Início continua instalado.

## 8. Configure o Wi-Fi e a renovação

1. Com o cabo ainda conectado, selecione o iPhone no iTunes. Em **Resumo → Opções**, marque **Sincronizar com este iPhone via Wi-Fi** e clique em **Aplicar**. No Mac, no Finder, use **Geral → Mostrar este iPhone quando conectado à rede Wi-Fi**. [Guia da Apple para o iTunes](https://support.apple.com/pt-br/guide/itunes/itns3751d862/windows).
2. Conecte o iPhone e o computador à mesma rede local. Retire o cabo. Confira se o aparelho reaparece como **@Wi-Fi** no Sideloadly.
3. Deixe o agente de atualização do Sideloadly em execução no computador. Confira se o idigipet aparece entre os apps de renovação automática. Quando precisar, use a opção de atualização manual do agente para testar sem cabo.
4. Nos dias seguintes, confira se a validade foi renovada. Um PC desligado, suspenso ou sem contato com o iPhone não consegue assinar e enviar a atualização.

A [Apple limita o provisionamento gratuito](https://developer.apple.com/support/compare-memberships/) a sete dias e restringe a quantidade de apps e identificadores. Se expirar, tente reinstalar por cima com a mesma conta, identificador e extensão. A renovação do [Sideloadly](https://sideloadly.io/) reassina o pacote salvo. Para receber novos recursos, instale o novo IPA.

## Se algo der errado

| Sintoma | Primeiro teste |
|---|---|
| iPhone ausente | Desbloqueie, troque cabo ou porta, confirme a confiança e verifique se o iTunes ou Finder vê o aparelho. |
| Funciona com cabo, mas não por Wi-Fi | Reaplique a opção do iTunes, confira a rede e o serviço Bonjour. Redes de convidados podem isolar aparelhos. |
| Parceiro parado | Acorde o parceiro e ligue **Passeio automático no widget** em **Meu perfil**. Toque em **Atualizar widget** uma vez. Observe por dez segundos com a tela acesa, sem tocar. Confira se **Ajustes → Acessibilidade → Movimento → Reduzir Movimento** está ligado. Essa preferência desativa o passeio. O iOS também pode pausar as atualizações. |
| Widget fora da lista | Confirme que usou o IPA completo e manteve a extensão. Abra o jogo depois da instalação. Se necessário, reinicie o aparelho. |
| Cenário vazio ou desatualizado | Remova só o widget antigo, adicione **Meu companheiro**, abra a partida, solicite a atualização e confira a última leitura. |
| Limite de apps ou identificadores | Leia a mensagem do Sideloadly e aguarde a liberação indicada pela Apple. Não apague uma partida para testar. |
| Instalação recusada | Confira conta, versão do iOS e espaço livre. Registre a mensagem sem dados pessoais para quem mantém o projeto. |

[Voltar ao início](../README.pt-BR.md) · [Conhecer os treinos e a missão diária](JOGO.md)
