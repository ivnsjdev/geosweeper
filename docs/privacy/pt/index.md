# Política de Privacidade do GeoSweeper

**Data de vigência:** 7 de dezembro de 2026

**Última atualização:** 8 de dezembro de 2026

## A versão resumida

O GeoSweeper não coleta, transmite, vende nem compartilha nenhuma informação pessoal. Cada
tabuleiro que você joga, cada configuração que você escolhe e cada país que você já limpou
ficam armazenados apenas no seu dispositivo. Nada é enviado para nós, e não existe conta
para criar, para começar. O GeoSweeper só se conecta a alguma coisa em três casos: o
StoreKit se comunicando com a Apple quando você faz ou restaura uma compra, uma
verificação diária na App Store em busca de uma versão mais nova do GeoSweeper, e páginas
que você abre deliberadamente a partir de um link dentro do app (este site, a App Store ou
as próprias páginas legais da Apple). Os três são detalhados abaixo, e nenhum deles carrega
seu progresso nem qualquer identificador seu. Os dois lembretes que o GeoSweeper pode
enviar são agendados no seu dispositivo e nunca passam por um servidor.

## Quem somos

O GeoSweeper é desenvolvido por Ivan Cayabyab. Dúvidas sobre esta política ou sobre o app
podem ser enviadas para ivnsjdev@gmail.com.

## O que o app armazena, e onde

Tudo abaixo vive apenas no seu dispositivo, em um de três lugares: `UserDefaults`
(pequenos valores de configuração), arquivos JSON na pasta Application Support do próprio
app, ou bancos de dados SQLite locais.

| O quê | Armazenamento principal | Enviado automaticamente para nós? |
|---|---|---|
| Configurações de exibição — tema do tabuleiro, cor de neon, efeito de explosão, som de explosão, projeção do mapa (globo ou plano), dificuldade do mapa (Normal ou Expert), dificuldade da Infinite Tower (Normal ou Expert), som e resposta tátil ativados/desativados | `UserDefaults` | Não |
| Idioma escolhido dentro do app | `UserDefaults` | Não |
| O último modo que você jogou, e quais telas de boas-vindas e de como jogar você já viu | `UserDefaults` | Não |
| O último país que você começou em cada mapa, para que o atalho **Continue** possa levar você de volta a ele | `UserDefaults` | Não |
| O tamanho de tabuleiro e a dificuldade que você escolheu por último no modo Classic | `UserDefaults` | Não |
| Progresso do Reverse Minesweeper — quais quebra-cabeças você abriu, quais resolveu e o último que abriu | `UserDefaults` | Não |
| Controle interno do pedido de avaliação — as datas em que o GeoSweeper pediu ao iOS para mostrar a tela nativa de avaliação, e qual marco disparou o último pedido | `UserDefaults` | Não |
| Controle interno da verificação de atualizações — quando o GeoSweeper verificou a App Store pela última vez, o número de versão mais recente que viu lá, e qual aviso de atualização você já viu ou ocultou | `UserDefaults` | Não |
| Contadores do teste gratuito — quantos dos seus 5 países gratuitos do mapa e dos seus 5 jogos gratuitos do Classic você já usou | `UserDefaults` | Não |
| Recorde por país — vitórias, derrotas, melhor tempo e quando você o desbloqueou, para cada país que você já jogou, mantido separadamente para cada mapa | Dois arquivos JSON na pasta Application Support do app: `progress.json` para o Expert e `progress-normal.json` para o Normal | Não |
| Histórico do modo Classic — o tamanho do tabuleiro, a dificuldade, a quantidade de minas, o tempo e a vitória ou derrota de cada jogo do Classic concluído | Um arquivo JSON (`Classic/history.json`) na pasta Application Support do app | Não |
| Progresso da Infinite Tower — a fileira que você alcançou, sua posição de visualização salva e quais fileiras você já limpou, mantido separadamente para cada torre | Dois bancos de dados SQLite locais: `Tower/world.sqlite` para o Expert e `Tower/world-normal.sqlite` para o Normal | Não |
| Lembretes que você permitiu — as duas notificações agendadas descritas abaixo | O próprio agendador de notificações do iOS, no seu dispositivo | Não |

Nada disso é transmitido, vendido ou compartilhado com ninguém, inclusive nós. O tráfego
próprio do StoreKit, a verificação de atualizações e os links externos que você toca (tudo
abaixo) não carregam nada disso. Um backup do dispositivo iOS pode incluir esses arquivos
como parte do backup do app como um todo — esse backup é iniciado por você ou pelo iOS,
nunca pelo GeoSweeper, e permanece onde você o enviar (iCloud ou seu computador), não
conosco.

## Sem conta, sem login, sem nuvem

O GeoSweeper nunca pede nome, endereço de e-mail, número de telefone, data de nascimento ou
qualquer outra informação de identificação — não há nada para fazer login, porque não
existe conta. Seu progresso não sincroniza via iCloud, CloudKit ou qualquer outro serviço:
ele vive apenas no dispositivo em que você está jogando. Jogue o mesmo país em um segundo
dispositivo e ele começará do zero ali, porque não existe nenhuma cópia em servidor de onde
sincronizar.

## O que deliberadamente não é salvo

O tabuleiro em que você está no meio do jogo — cada casa aberta, cada bandeira colocada —
fica apenas na memória enquanto você joga. Isso vale no mapa (Normal ou Expert), no modo
Classic e no Reverse Minesweeper, onde as minas que você colocou em um quebra-cabeça não
resolvido não são salvas. Feche o app no meio de uma partida e esse tabuleiro desaparece;
ele nunca é gravado em disco, e não existe salvamento automático para retomar um tabuleiro
inacabado. Só um jogo *terminado* (uma vitória ou uma derrota) atualiza o recorde por país
ou o histórico do Classic, e só um quebra-cabeça resolvido marca um quebra-cabeça do
Reverse Minesweeper como resolvido. A Infinite Tower é a única exceção, por design: a
fileira em que você está é salva depois de cada jogada, como descrito acima.

## A única coisa que parece não ser local

Na primeira vez que você inicia o app, o mapa abre perto do seu próprio país — nele, ou em
um país pequeno próximo, para que o primeiro tabuleiro seja rápido. Isso vem da
**configuração de região** do seu dispositivo (o país vinculado ao seu idioma e localidade,
o mesmo que o iOS usa para escolher um teclado e um calendário) — não de GPS, Wi-Fi ou
qualquer outra forma de rastreamento de localização. O GeoSweeper não solicita acesso à
localização e não conseguiria ler suas coordenadas mesmo que quisesse.

## Lembretes

Na tela de boas-vindas, na primeira vez que você abre o GeoSweeper, o iOS pergunta se o
app pode enviar notificações a você. Essa é a única vez que o GeoSweeper pergunta, e você
pode dizer não; o app funciona exatamente da mesma forma em qualquer caso. Se você
permitir, o GeoSweeper agenda no máximo dois lembretes: um três dias depois da última vez
que você abriu o app e outro sete dias depois, cada um entregue às 19h no seu horário
local. Toda vez que você abre o app, os dois são adiados, então quem continua jogando
nunca vê nenhum deles, e depois do segundo não há mais nenhum.

Os lembretes são notificações locais: eles são agendados no seu dispositivo pelo próprio
iOS, não enviados de um servidor, e o GeoSweeper não tem nenhum serviço de notificações
push, nenhum token de dispositivo e nenhuma forma de enviar qualquer coisa a você de fora
do app. O texto deles é fixo — um breve convite para voltar ao mapa — e não traz números
de progresso nem nada promocional. Você pode desativá-los a qualquer momento em
**Settings → Notifications → GeoSweeper** no seu dispositivo; o app não vai perguntar de
novo.

## Verificação de atualizações

No máximo uma vez por dia, quando você abre o GeoSweeper, ele pergunta ao serviço público
de consulta da App Store da Apple (`itunes.apple.com/lookup`) qual versão do GeoSweeper
está atualmente na App Store. A solicitação carrega apenas o ID da App Store do próprio
GeoSweeper, que é o mesmo para todo mundo — nenhuma conta, nenhum identificador de
dispositivo, nenhum progresso e nada sobre como você joga. A resposta é um número de
versão. Se ele for mais novo do que o que você está usando, um ponto aparece no botão
Settings e um aviso no Settings oferece um link para a página do app na App Store. O
número de versão fica guardado no seu dispositivo, para que o aviso possa desaparecer
sozinho depois que você atualizar.

Como em qualquer solicitação na internet, o servidor da Apple vê o endereço IP do seu
dispositivo quando responde. Isso é tratado pela Apple conforme a
[Política de Privacidade da Apple](https://www.apple.com/legal/privacy/), não por nós: o
GeoSweeper nunca recebe seu endereço IP, e não temos nenhum servidor que a solicitação
possa alcançar. Se a verificação falhar, por exemplo porque você está offline, nada
acontece e o app tenta de novo mais tarde.

## Permissões

A única permissão que o GeoSweeper pede é a de enviar notificações, para os dois lembretes
descritos acima. Ele nunca pede acesso à câmera, à biblioteca de fotos, ao microfone, à
localização, aos contatos, ao calendário, a dados de saúde ou a dados de movimento. Isso
corresponde ao `Info.plist` do app: não há uma única entrada de descrição de uso nele,
porque a permissão de notificações não precisa de nenhuma.

## Compras

O GeoSweeper é gratuito para baixar, e cada um dos seus quatro modos tem seu próprio
período de teste gratuito. Seus primeiros 5 países — em qualquer um dos dois mapas, de
qualquer nível, incluindo Beginner — são gratuitos para jogar, e depois que você joga um
país, ele permanece jogável para sempre, nos dois mapas, mesmo depois que esse teste
acabar. O modo Classic dá a você 5 jogos gratuitos da mesma forma. A Infinite Tower é
gratuita até a fileira 5, tanto na torre Normal quanto na torre Expert. O Reverse
Minesweeper permite abrir 2 quebra-cabeças diferentes de graça, e qualquer quebra-cabeça
que você abriu permanece jogável para sempre. Além desses pontos, existem quatro compras
independentes e um pacote, todos únicos, não consumíveis, oferecidos através do StoreKit
da Apple e processados inteiramente pela Apple:

- **All Countries** — desbloqueia permanentemente todos os 204 países, tanto no mapa Normal
  quanto no mapa Expert.
- **Classic Lifetime** — desbloqueia permanentemente jogos ilimitados do Classic depois que
  seus 5 gratuitos acabarem.
- **Infinite Tower Lifetime** — desbloqueia permanentemente subir além da fileira 5 nas
  duas torres.
- **Unlock Reverse** — desbloqueia permanentemente um quebra-cabeça do Reverse Minesweeper
  para cada país.
- **Unlock Everything** — uma única compra que concede as quatro acima de uma vez. Ela só é
  oferecida enquanto você não possui nenhuma das quatro.

Nenhuma delas é renovada, e o GeoSweeper não oferece nenhum tipo de assinatura.

A Apple, não o GeoSweeper, processa todo pagamento. Nenhum número de cartão, endereço de
cobrança ou credencial da Apple Account é visível para nós em nenhum momento — o StoreKit
só informa ao app o que ele precisa para mostrar uma tela de compra e conceder acesso: o
preço a exibir, e se você já possui cada item. Essas respostas ficam no seu dispositivo; o
GeoSweeper não opera um servidor de compras próprio e não tem para onde enviá-las.
Restaurar compras pede à Apple para reconfirmar o que sua Apple Account possui e aplica a
resposta localmente — isso não cria nem transmite nenhum registro novo.

Veja também o
[App Store & Privacy](https://www.apple.com/legal/privacy/data/en/appstore/) da Apple, os
[Media Services Terms](https://www.apple.com/legal/internet-services/itunes/) e o
[Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/), que
regem a compra em si.

## Comunicações de suporte

Se você enviar um e-mail para ivnsjdev@gmail.com, recebemos seu endereço de e-mail, o que
você escrever e qualquer anexo que você decidir incluir. Usamos isso apenas para responder
a você e resolver o problema sobre o qual você escreveu — nossa base legal é nosso interesse
legítimo em responder às pessoas que entram em contato conosco. Essa caixa de entrada é uma
conta padrão do Gmail, processada pela Google LLC conforme a
[Política de Privacidade do Google](https://policies.google.com/privacy), e hospedada em
infraestrutura que pode estar localizada fora do seu país, por isso essa transferência é
divulgada aqui. Mantemos e-mails de suporte por até 24 meses e depois os excluímos; você
pode nos pedir para excluir um e-mail específico antes disso a qualquer momento, escrevendo
para o mesmo endereço.

## Links externos

As telas de compra do GeoSweeper levam à política de privacidade deste site e ao Standard
EULA da Apple. O Settings pode levar à página de avaliação da App Store e, quando há uma
atualização disponível, à página do GeoSweeper na App Store. Nenhum dado do usuário ou
identificador específico do app é adicionado a nenhum desses links — são URLs simples,
iguais para todo mundo.

## Nada para apostar

O GeoSweeper não tem moeda interna, itens sorteados, sorteios de prêmios nem qualquer
recurso em que um resultado seja apostado. Toda compra é um preço fixo e divulgado por
acesso permanente a conteúdo; nada pode ser ganho, perdido ou apostado.

## O que NÃO fazemos

- Nenhuma análise (analytics), relatório de falhas ou telemetria de qualquer tipo
- Nenhuma publicidade, nenhuma rede de anúncios e nenhum identificador de publicidade
- Nenhum rastreamento entre apps ou entre sites, e nenhum corretor de dados
- Nenhuma conta, nenhum login, nenhuma senha
- Nenhum servidor de notificações push — os dois lembretes são agendados no seu
  dispositivo
- Nenhum acesso a câmera, biblioteca de fotos, microfone, contatos, localização precisa ou
  aproximada, ou dados de saúde
- Nenhum treinamento de modelos de aprendizado de máquina com seus dados
- Nenhum SDK de terceiros de qualquer tipo — o único código neste app é nosso

Isso corresponde ao selo **Data Not Collected (dados não coletados)** que o GeoSweeper
carrega na App Store.

## Retenção e exclusão

Excluir o app apaga todos os arquivos que ele armazenou no seu dispositivo —
configurações, seu recorde por país nos dois mapas, o histórico do Classic, o progresso do
Reverse Minesweeper e suas duas escaladas da Infinite Tower — e cancela qualquer lembrete
ainda agendado, imediata e completamente, porque nunca existiu uma cópia em servidor para
mantermos ou excluirmos do nosso lado. Um backup do iCloud do dispositivo feito antes da
exclusão ainda pode conter uma cópia; esse backup está totalmente sob seu controle em
**Settings → your name → iCloud → Manage Account Storage** no seu dispositivo. E-mails de
suporte são retidos e excluídos separadamente, conforme descrito acima.

## Seus direitos

Como o GeoSweeper não mantém nenhuma cópia dos seus dados dentro do app, os direitos de
acesso, correção, exportação e exclusão descritos pelo GDPR, pelo UK GDPR e pela CCPA/CPRA
são direitos que você já exerce diretamente, no seu próprio dispositivo — não há nenhum
registro aqui para produzirmos ou apagarmos em seu nome. O único lugar em que guardamos
algo é um e-mail de suporte que você nos enviou, e você pode pedir para ver, corrigir ou
excluir isso a qualquer momento, escrevendo para ivnsjdev@gmail.com. Não vendemos nem
compartilhamos informações pessoais para publicidade comportamental entre contextos, e
nunca fizemos isso. Se você acredita que tratamos seus dados de forma inadequada, você tem
o direito de registrar uma reclamação junto à sua autoridade local de proteção de dados.

## Crianças

O GeoSweeper tem uma classificação etária adequada para o público em geral e não é
direcionado especificamente a crianças. Não coletamos intencionalmente informações
pessoais de ninguém, incluindo crianças menores de 13 anos, e não há nada no app que
pudesse fazer isso — nenhum chat, nenhum compartilhamento, nenhum recurso social, nenhuma
publicidade e nenhuma conta pela qual terceiros pudessem alcançar uma criança.

## Alterações nesta política

Se esta política mudar, a data no topo mudará junto com ela, e uma alteração material no
que o GeoSweeper faz com dados também será mencionada nas notas de versão dessa
atualização.

A atualização de 7 de dezembro de 2026 adiciona os dois lembretes opcionais e a
verificação diária de atualizações, e passa a cobrir o Reverse Minesweeper, as torres
Normal e Expert e o pacote Unlock Everything.

## Contato

ivnsjdev@gmail.com
