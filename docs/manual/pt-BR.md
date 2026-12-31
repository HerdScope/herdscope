# Manual do HerdScope

O HerdScope lê os saves dos seus jogos de caça e mostra mapas, rebanhos e zonas de necessidade. Ele funciona com **Way of the Hunter 2** (WOTH2) e **Hunting Simulator 3** (HS3), no Windows.

> O HerdScope só lê os saves e nunca altera os jogos. A única exceção é a troca de save em Configurações, que só acontece quando você pede. É um projeto independente, sem vínculo com os estúdios que fazem os jogos.

## Instalar e começar

1. Abra o instalador do HerdScope. O Windows pode mostrar um aviso de aplicativo desconhecido; confira se o arquivo veio da página oficial do HerdScope antes de continuar.
2. Na primeira abertura, escolha o idioma e o seu nível. Os dois podem ser trocados depois.
3. Jogue normalmente. Os saves que já existem são lidos na hora e aparecem na tela **Início**.

Deixe o HerdScope aberto enquanto joga: ele lê o save alguns segundos depois de cada gravação do jogo. Se estiver fechado, ele lê só a gravação mais recente quando for aberto, e o histórico fica menos detalhado.

O menu da esquerda pode mostrar só os ícones, para sobrar mais espaço: clique em **Recolher menu**, ao lado do nome do app. Passe o mouse sobre um ícone para ver o nome da tela, e clique em **Expandir menu** para os nomes voltarem. O HerdScope lembra a sua escolha.

### Se os seus saves não aparecerem

- Abra o jogo e jogue até ele gravar.
- Em **Configurações**, na parte **Saves**, veja se a pasta é a certa. Use **Escolher pasta…** se o jogo grava em outro lugar, ou **Acrescentar pasta…** para acompanhar mais de uma.
- Confira se o save está marcado na lista de saves encontrados.

### Subpastas e saves em Configurações

Cada subpasta de saves encontrada tem o seu bloco, com o caminho (o número da conta Steam aparece encurtado):

- **Mudar subpasta…** faz o app ler esse save de outra pasta. A pasta pode ter qualquer nome, desde que tenha o arquivo de save do jogo. O histórico e as anotações continuam.
- **Nome amigável** é o nome do save em todas as telas.
- **Nível neste save** e **Modo spoiler** valem só para esse save. Assim, um save sem auxílio abre sempre como Guarda Florestal e sem spoiler, e o principal continua como você deixou.
- **Remover do app…** é o botão de lixeira, no fim da linha dos saves guardados. Ele apaga do HerdScope os abates, a evolução da população e as anotações deles. O arquivo do jogo não é alterado, e uma cópia do banco de dados é guardada antes. O save em uso não pode ser removido.

O save escolhido no alto de uma tela vale para todas: Painel, Mapa, Rebanhos, Missões e Histórico abrem nele até você escolher outro, mesmo depois de fechar o app. Se ele sair da pasta do jogo em uma troca, as telas passam para o save que entrou no lugar. O mapa funciona do mesmo jeito, com uma escolha para cada save. A tela Mapa mostra sempre um: com **Todos** escolhido nas outras, ela abre no último que você viu.

### Trocar de save pelo app

Você pode ter mais de um save na mesma subpasta (o principal e um de teste, por exemplo) e trocar um pelo outro sem mexer nos arquivos. Em **Configurações**, na parte **Saves**:

- **Trocar por este save…** é o botão de setas, no fim da linha de um save guardado.
- **Trocar por outro arquivo…** põe na pasta um save que o app ainda não conhece. Depois da troca, o HerdScope pergunta o que fazer com ele: use **Acompanhar como outro save**. O arquivo pode ser o `SaveData.nrgs` (WOTH2), o `saveslot_0.sav` ou o de outro slot (HS3), ou um `.zip` com um save dentro.

Antes de liberar a troca, o app confere:

1. O jogo está fechado. Com ele aberto, a troca fica bloqueada.
2. A Nuvem da Steam está desativada para o jogo. Ligada, ela pode desfazer a troca ou apagar progresso. Para desativar: na Steam, clique com o botão direito no jogo, entre em Propriedades > Geral e desligue a Nuvem Steam. Se o app não conseguir saber, ele pede que você confira.
3. Existe um arquivo para entrar. O app usa a cópia que ele mesmo guardou. Se o save foi trocado à mão antes, ainda não há cópia, e você escolhe o arquivo.

Ao clicar em **Trocar agora**, o save em uso é copiado e a cópia é conferida; só então o outro entra no lugar. Se algo der errado, o arquivo do jogo fica como estava. As cópias ficam na pasta `saves-guardados`, dentro da pasta de dados do HerdScope: uma para cada save, sempre a mais recente. **Remover do app…** não apaga a cópia.

No HS3, só o arquivo do slot é trocado. O menu do jogo pode mostrar os créditos e a data do save anterior até o jogo gravar de novo.

## Níveis de usuário

O nível decide quanto o app mostra e quanto você descobre e anota. Trocar de nível nunca apaga anotações.

- **Novato:** o app mostra tudo o que o save traz sobre cada rebanho. Você acompanha e pode pôr nota e cor.
- **Intermediário:** mostra o mesmo e deixa você ajustar cada animal: situação, etiquetas, favorito, notas e, no WOTH2, estrelas.
- **Guarda Florestal:** o mapa não diz quantos animais há no rebanho nem qual é o melhor. No WOTH2, você monta o caderno à mão, com membros, ficha e diário; os animais que você já anotou ou verificou no Intermediário entram como membros. No HS3, esse caderno ainda não existe: há só a nota do rebanho.

O que você anotar vale mais do que o save. A exceção são as estrelas de um abate, que passam a ser as do jogo quando forem mais do que as suas.

## Início

Mostra um cartão para cada save, com a data da última importação e a situação:

- **Em dia:** tudo o que o jogo gravou já foi lido.
- **Aguardando:** há uma gravação nova para ler.
- **Erro na leitura:** o arquivo não pôde ser lido. Tente **Importar agora** depois da próxima gravação do jogo.
- **Não acompanhado:** você desmarcou este save em Configurações.
- **Save trocado** ou **Leitura pausada:** veja a explicação a seguir.
- **Guardado:** outro save está no lugar dele na pasta. O histórico e as anotações continuam disponíveis para consulta.

### Quando o save é trocado

Se o arquivo do save virar outro jogo, um jogo novo ou uma cópia antiga, o HerdScope para de ler e pergunta o que fazer:

- **Acompanhar como outro save:** cria um controle novo só para o arquivo atual, com histórico e anotações próprios. O anterior fica guardado. Quando o arquivo dele voltar à pasta, o app reconhece e volta para ele sozinho.
- **Limpar e começar de novo:** apaga o histórico e as anotações deste save e lê o arquivo atual. Uma cópia do banco de dados é guardada antes.
- **Não ler este save:** mantém tudo como está. A leitura volta sozinha quando o save original voltar.
- **Manter e continuar:** aparece quando o arquivo é uma cópia mais antiga do mesmo jogo (por exemplo, depois de escolher uma versão na Steam Cloud). Use se você vai seguir jogando com ela. O histórico fica.

No HS3, o jogo guarda até 500 abates por mapa e descarta os mais antigos quando entram outros (os taxidermizados ficam). Isso não conta como troca: enquanto o save for do mesmo jogo, o HerdScope continua lendo e mantém no histórico os abates que já conhecia.

## Painel

![Painel com a população de cada espécie na última importação](img/pt-BR/painel.webp)

Na aba **População** estão os animais da última importação, por espécie, com machos e fêmeas, e a evolução ao longo das importações. Clique numa espécie para ver só ela.

Na aba **Abates** estão as suas estatísticas, com filtros de período, mapa e espécie:

- recordes por espécie, melhor troféu e tiro mais longo;
- abates por arma (com o calibre), munição, clima, distância e hora do dia;
- **Animais taxidermizados**, com os que você mandou taxidermizar;
- **Todos os abates**, a lista completa.

Em **Animais taxidermizados** aparecem a data, o peso, a distância, os tiros, a arma e a munição, o condicionamento, a classificação da caça e o troféu: estrelas e pontuação no WOTH2, pontuação e medalha no HS3. Clique num animal para ver cada tiro e, no WOTH2, as medidas do troféu. No WOTH2, só os animais taxidermizados têm os tiros gravados no save.

No HS3, o save guarda também cada tiro. Por isso aparecem a média de cada item da pontuação, em **Onde você perde pontos na caça**, e os tiros de cada abate. Só entram os tiros que acertaram o animal.

## Mapa

![Mapa com rebanhos, divisas dos habitats e descobertas](img/pt-BR/mapa.webp)

Escolha o save e o mapa no alto da tela. Em **Mostrar**, ligue e desligue o que aparece: rebanhos, zonas, animais, abates, os seus pontos, os equipamentos (WOTH2), o jogador e os pontos de interesse do jogo. Os botões **Filtros**, **Painel** e **Calendário / Previsão tempo** escondem partes da tela para o mapa ficar maior. No filtro **Espécie** você pode marcar mais de uma ao mesmo tempo. O mapa guarda essas escolhas neste computador e volta com elas quando você troca de tela ou reabre o app; as espécies e "Falta verificar" são de cada mapa. Quando você abre um rebanho a partir de outra tela, o mapa vem com os filtros no padrão, para nada esconder o rebanho; as suas escolhas voltam quando você abre o mapa pelo menu.

- Clique num rebanho para ver as zonas e o caderno dele. No HS3, vale também para as aves e os outros animais sem rebanho, como o lince, a raposa, o puma e o urso. Esses quatro contam como rebanhos; **Aves e animais pequenos** mostra ou esconde só as aves, os coelhos, as lebres e os cães-da-pradaria.
- Clique num rebanho com o botão direito para abrir a anotação. Quando o painel abre, o mapa centraliza o rebanho escolhido, e o ícone dele fica maior que os outros, com contorno dourado. A cor escolhida ali pinta o ícone do rebanho no mapa.
- Use **Filtros do jogo** para escolher quais tipos de pontos de interesse aparecem e ligar os nomes das regiões, as estradas e a névoa do mapa. No WOTH2, o nome da região vem com o tipo do habitat: público ou privado.
- Clique em **Eu** para levar o mapa até onde você está. A seta é a mesma do jogo e aponta para onde você olhava. A posição e a direção são as do último save, não em tempo real. Sem o jogo instalado, aparece um ponto amarelo no lugar da seta.

### Imagem do mapa

A imagem não vem com o HerdScope: ela é tirada do jogo instalado no seu computador e fica só nele. Clique em **Preparar imagem do mapa** na primeira vez. Se o jogo não for encontrado, escolha a pasta dele em **Configurações**. Sem o jogo instalado, os pontos aparecem sem o fundo.

### Zonas de necessidade

Cada rebanho tem zonas de descanso, alimentação e bebida, e o painel mostra os horários da espécie em cada tipo. Os horários são os do relógio do jogo.

- O contorno tracejado é uma zona que você ainda não encontrou no jogo.
- No WOTH2, o tamanho do círculo é a área da zona. Em poucos rebanhos, como os de missão, o jogo só dá o centro, e todos os círculos saem com o mesmo tamanho. O tom mais forte é a zona que o rebanho usa com frequência; o mais claro, a de visita rara.
- No HS3, o círculo marca só o centro da zona.
- No HS3, alimentação e bebida dividem um período ativo: os animais ora comem, ora bebem.
- No HS3, com **Não encontrados** ligado, o painel mostra quantos animais estavam em cada tipo de zona no último save, e a zona ocupada fica mais cheia no mapa. No descanso as duas zonas são marcadas, porque não dá para saber qual delas é. Se os animais estavam a caminho, ou se não der para ter certeza, nada aparece.
- No HS3, alguns animais, quase sempre machos, vivem fora do rebanho e usam as mesmas zonas. Com **Não encontrados** ligado, eles aparecem logo depois dos membros, em "Sem rebanho, nas zonas deste grupo", com a zona do último save. Podem estar longe dos outros e não contam como membros.

### O que você ainda não encontrou

O mapa começa mostrando só o que você já descobriu no jogo. Ligue **Não encontrados** para ver o resto. Para deixar sempre ligado, use o **Modo spoiler** em Configurações.

### Seus pontos

Use **Marcar ponto** para guardar um posto de espera, um avistamento ou um ponto qualquer, com nome e anotação. Arraste o marcador para mudar de lugar. Os pontos existem só no HerdScope, não no jogo.

### Equipamentos no mapa

No WOTH2, **Equipamentos** mostra o que você deixou em cada mapa: barraca, tripé, abrigo de caça, chamarizes e o veículo. Passe o mouse no ícone para ver o nome. Vale a posição da última gravação do jogo; o que você recolhe sai do mapa na gravação seguinte.

### Relógio e previsão do tempo

Abaixo do mapa aparecem a data, a hora e a previsão do tempo da última gravação do jogo. No WOTH2, cada mudança do clima mostra quanto falta, em horas e minutos, e a hora do jogo em que ela acontece; o jogo mostra o clima de 2 em 2 horas, então a mudança pode cair entre duas linhas dele. No WOTH2, cada ano tem 3 dias. Na virada, os animais no último ano de vida morrem e nascem novos conforme o estado da espécie no habitat.

## Caderno do rebanho

![Caderno de um rebanho, com idade, condicionamento e estrelas de cada animal](img/pt-BR/caderno.webp)

Abre quando você clica num rebanho. Mostra os membros vivos, do mais velho ao mais novo, e depois os que não estão mais entre eles, em listas separadas, cada uma com o total no título. Só aparecem as listas que têm algum animal. Clique no título de uma lista para recolhê-la ou abri-la. A escolha vale para todos os rebanhos e continua na próxima vez que você abrir o app.

As listas de quem não está mais entre os membros:

- "Abatidos e não recolhidos": receberam tiro, morreram e ainda não foram recolhidos. Aparecem todos. Quando o jogo grava a recolha, passam para os abatidos.
- "Abatidos": os que você abateu e recolheu.
- "Mortos no último ano de vida": sumiram do save sem abate registrado quando estavam no último ano de vida. Aparecem os 20 mais recentes, separados pelo save em que já não estavam.
- "Sem abate registrado": sumiram do save antes do último ano de vida, sem explicação no save. Aparecem os 20 mais recentes, separados do mesmo jeito, e os que você anotou.

Todas, menos a dos abatidos, precisam de "Não encontrados" ligado. Com ele desligado, aparecem só os animais anotados por você, em "Anotados que não estão mais no save".

Se o jogo apagar a carcaça antes da recolha, o animal passa para "Mortos no último ano de vida" ou "Sem abate registrado", conforme a idade. Se o jogo não gravar o save entre o tiro e a recolha, ele vai direto para os abatidos. No HS3, urso, puma, lince e raposa vivem sem rebanho e só ficam nos não recolhidos enquanto a carcaça está no save.

- O projétil ao lado da idade marca o animal atingido por um tiro e ainda vivo. Só aparece com "Não encontrados" ligado.
- Em WOTH2, a gota vermelha no lugar do projétil marca o animal ferido mortalmente: ele ainda está vivo e pode se levantar e fugir, mas deve morrer do ferimento. Continua entre os membros até morrer; depois aparece em "Abatidos e não recolhidos". Também só aparece com "Não encontrados" ligado.
- O tamanho estimado (WOTH2), abaixo dos membros, é o número de animais que o jogo dá ao rebanho com o estado atual da espécie na região. Ao lado aparece a faixa em cada estado possível ali, com o atual em destaque. O jogo repõe os animais até esse número; por isso o rebanho pode ter menos depois de abates, ou mais quando o estado piorou. Nas regiões públicas, a espécie tem um teto e não chega a Prosperante. Alguns rebanhos, como os de um animal só, têm o mesmo tamanho em qualquer estado.
- **Condicionamento** (WOTH2) ou **Potencial genético** (HS3) é a qualidade genética do animal. O maior do rebanho aparece em destaque.
- No HS3, uma estrela sem número no mapa marca os rebanhos e grupos com pelo menos um animal acima de 90% de potencial genético. Não aparece no Guarda Florestal.
- **Maior troféu** é o maior número de estrelas anotado entre os animais vivos do rebanho. É o mesmo do selo ★ no mapa. Quem foi abatido ou saiu do save não conta.
- **No último ano**, com uma caveira, marca o animal que está perto de morrer de velhice. No WOTH2, ele morre na virada do ano. No HS3, cada animal tem a sua própria duração de vida e morre no dia em que a alcança, em até um ano (72 horas do jogo): um animal mais velho pode viver mais do que outro mais novo do mesmo bando.
- **Licença** (HS3) mostra um escudo com o verificado verde quando você tem licença para a espécie naquele mapa, e com o X vermelho quando não tem mais. A licença se esgota com o uso e precisa ser comprada de novo no jogo. Ao lado do escudo aparece quantos animais ela ainda permite ("restam 3 de 4") ou se é ilimitada. Vale o que estava na última gravação.
- **Calibre equipado** (HS3), logo abaixo, mostra o verificado verde quando uma das armas que você leva tem um calibre recomendado para a espécie, com o nome dele, e o X vermelho quando nenhuma tem, com os calibres que você leva. Trocou de arma no jogo? O painel muda na próxima gravação.
- **Calibres recomendados** (HS3) lista as munições que o jogo indica para a espécie, por tipo de arma. Só elas dão os pontos de calibre na pontuação da caça.
- A pelagem rara dos abatidos aparece sempre. A dos animais vivos só aparece com **Não encontrados** ligado, para não estragar a surpresa.
- **Etiquetas** ajudam a planejar: **Observar**, **Deixar crescer** e **Abater**.

### Verificar os animais de cada ano

A coluna ✓ do caderno marca os animais que você já viu neste ano do jogo, para saber quais ainda faltam procurar. Ela existe no Intermediário, nos dois jogos, e no Guarda Florestal, no WOTH2.

- Marque a caixa ao lado do animal. No WOTH2, dar as estrelas também marca.
- Quando o ano vira naquele mapa, todas as caixas ficam vazias e começa uma nova rodada. No HS3, o ano dos animais também dura 72 horas de jogo.
- O painel do rebanho e a lista de rebanhos mostram quantos já foram verificados. No Guarda Florestal, a conta é sobre os membros que você anotou.
- O filtro "Falta verificar", no mapa e na tela **Rebanhos**, deixa só os rebanhos com animais por verificar.

### Caderno do Guarda Florestal

- Na ficha de um membro, escolha o animal em "Animal do save ligado": o app preenche sexo, idade, condicionamento e classe de idade com o que o save informa. O resto continua com você.
- A lista mostra a idade e o condicionamento de agora do animal ligado.
- Quando o save confirma o abate, o membro sai da lista e fica só entre os abatidos. A sua anotação continua guardada e abre com um clique no abatido.

### Símbolos ao lado das estrelas

As estrelas valem só para o WOTH2. O HS3 não tem estrelas, tem medalhas.

- O sinal ≈ é uma previsão do app, feita com abates seus parecidos. Ela pode errar.
- O sinal ? indica poucos dados. A previsão melhora conforme você abate mais.
- O sinal ✎ indica estrelas anotadas por você ou trazidas do Toybox.

## Rebanhos

![Lista de rebanhos de todos os mapas, com os filtros](img/pt-BR/rebanhos.webp)

Todos os rebanhos do save, de todos os mapas, numa lista só. Filtre por espécie (dá para marcar mais de uma ao mesmo tempo), estado no habitat, anotação, indicador, animal no último ano ou animais que ainda falta verificar.

A coluna **Indicador** resume a qualidade dos animais vivos do rebanho:

- No WOTH2: ▲ quando algum animal tem 4 ou 5 estrelas; ▼ quando todos têm menos de 3. O sinal ≈ avisa que a seta vem da previsão do app, que pode errar. Fica sem seta quando o melhor tem 3 estrelas, quando a previsão não decide ou quando há um jovem que ainda pode virar um bom troféu.
- No HS3: ▲ quando algum animal tem potencial genético Alto ou Muito alto; ▼ quando todos são de Médio para baixo.

No nível Guarda Florestal, a coluna não aparece.

Clique no animal (ou em qualquer ponto da linha) para ir direto ao mapa: ele abre no mapa certo, centralizado na posição do rebanho, com o rebanho selecionado e o caderno aberto ao lado. O mesmo vale para os animais solitários. Ao voltar para **Rebanhos**, a lista continua com os mesmos filtros, ordem e página.

Os filtros e a ordem ficam guardados neste computador, separados por save: ao fechar e abrir o HerdScope, a tela volta como estava. Use **Limpar filtros** para ver tudo de novo.

## Missões

![Missão aberta na tela Missões, com o botão que leva aos rebanhos no mapa](img/pt-BR/missoes.webp)

As missões e os desafios do WOTH2 e os contratos do HS3, com o andamento da última gravação do save. Escolha entre **Todas**, **Pendentes** e **Concluídas**, filtre ou busque pelo nome. A lista é agrupada por tipo; clique no título de um grupo para recolher ou expandir. Clique em uma missão para ver os objetivos, as exigências e a recompensa.

Os nomes e as descrições vêm do jogo instalado no seu computador. Sem ele, a lista mostra só os objetivos.

### Da missão direto para o mapa

Precisa de um macho veterano, ou de um animal com certo condicionamento? O HerdScope mostra onde procurar:

1. Abra a missão ou o contrato.
2. No objetivo, clique no botão que diz quantos atendem, como "Ver no mapa os 6 rebanhos que atendem".
3. O mapa abre com esses rebanhos em destaque e os outros apagados. Passe o mouse sobre um deles para ver quantos animais atendem.
4. Clique em **Tirar destaque** para o mapa voltar ao normal.

![Mapa com os rebanhos que atendem à missão em destaque](img/pt-BR/missoes-mapa.webp)

O que o app confere:

- No WOTH2: sexo, fase da vida, condicionamento e estrelas. As estrelas são as que você anotou ou, sem elas, a previsão do app.
- No HS3: idade, sexo, potencial genético e peso mínimo. O save não diz o peso de um animal vivo: o app faz uma previsão pela espécie, pelo sexo e pela idade, e ela pode errar.

Bom saber:

- Só entram os rebanhos que você já encontrou. Para incluir os outros, ligue **Não encontrados** no mapa.
- O botão aparece nas missões ainda não concluídas. Se o objetivo do HS3 pede só a espécie, use o filtro **Espécie** do mapa. Contratos do HS3 que pedem medalha não têm o botão.
- No HS3, o save não traz as aves, os coelhos, as lebres e os cães-da-pradaria um a um, então o app não sabe onde há um que atende.
- No nível Guarda Florestal, a opção não aparece: encontrar o animal certo é com você.

### Seu progresso

O cartão no alto da tela resume como você está. No WOTH2, mostra a patente, o nível, o XP que falta, o dinheiro e o que o próximo nível libera. No HS3, mostra o dinheiro, os Pontos de Campo e a reputação com cada personagem.

## Histórico

![Registro de abates com busca, filtros e exportação](img/pt-BR/historico.webp)

A **Linha do tempo** mostra o que mudou entre uma gravação do save e a anterior: nascimentos, animais que chegaram adultos, abates e mortes por idade. O save não grava a causa da morte, então alguns animais aparecem como sem explicação.

Para o arquivo do histórico não crescer demais, os últimos dias ficam com todas as gravações, e os mais antigos, só com a última de cada dia: a linha do tempo mostra o "Resumo do dia". Os abates, o gráfico da população, as anotações, os pontos marcados e os animais não encontrados não mudam. A limpeza é feita sozinha quando o app abre.

O **Registro de abates** tem busca, filtros e o botão **Exportar CSV**, que grava a lista num arquivo para o Excel.

## Configurações

- **Nível de usuário:** troque quando quiser.
- **Saves:** pastas de cada jogo, quais saves acompanhar e um nome amigável para cada um.
- **Instalação dos jogos:** de onde vem a imagem do mapa.
- **Modo spoiler:** abre o mapa já com o que falta encontrar.
- **Unidades:** métrico ou imperial.
- **Idioma:** português ou inglês. Muda também as datas, os números e o arquivo CSV.
- **Importar anotações do Toybox:** só WOTH2. Escolha em **Save que recebe as anotações** qual save vai recebê-las; pode ser também um save guardado. Mostra uma prévia e só grava quando você confirma. Nada é apagado, e os outros saves não mudam.
- **Atualizações:** procura e instala versões novas do HerdScope.

### Atualizar o HerdScope

1. Clique em **Verificar atualizações**. Se houver versão nova, aparece o que mudou nela.
2. Clique em **Baixar e atualizar**. O HerdScope guarda uma cópia do histórico, fecha, instala e abre de novo.

Com **Procurar versão nova ao abrir**, que vem ligado, o HerdScope avisa no menu quando sai uma versão nova. Nada é instalado sem você pedir. Desligue para o app só usar a internet quando você clicar em **Verificar atualizações**.

## Apoiar o projeto

O HerdScope é gratuito e completo para todos. Se quiser apoiar, abra **Apoiar o projeto** no menu ou no fim da tela Início:

- Pix, para quem está no Brasil: use o QR Code ou o **Pix copia e cola** no app do banco e escolha o valor.
- PayPal, de qualquer país: **Doar pelo PayPal** abre a página no seu navegador.

Depois de doar, mande o comprovante para o e-mail mostrado na tela, dizendo se quer aparecer nos créditos e com qual nome. Você recebe um código de apoiador por e-mail: cole em **Código de apoiador** e clique em **Confirmar código**. O selo de apoiador aparece no app, e o seu nome entra nos créditos a partir da versão seguinte. O código é conferido no seu computador, sem internet.

## Seus dados

- O histórico, as anotações e as configurações ficam só no seu computador, na pasta mostrada no fim da tela Início.
- O seu nome de jogador e o seu Steam ID não são guardados no histórico.
- O HerdScope só usa a internet para procurar e baixar versões novas, na página dele no GitHub. Nenhum dado dos seus saves é enviado.
- Desinstalar o HerdScope não apaga o histórico. Para apagar tudo, remova a pasta depois de desinstalar.
- A pasta `copias` guarda as 2 cópias mais recentes que o app fez do histórico: antes da primeira limpeza e antes de ações que apagam ou atualizam dados.
- Para fazer uma cópia de segurança, feche o HerdScope e copie a pasta inteira.

> Não envie os seus saves para outras pessoas nem os anexe em relatos de erro: eles contêm o seu Steam ID.

## Perguntas frequentes

### O HerdScope pode estragar o meu save?

Não. Ele só abre os arquivos para leitura.

### Os dados mudam enquanto eu jogo?

Mudam a cada gravação do jogo, não em tempo real. O que aconteceu depois da última gravação ainda não aparece.

### Apareceu o aviso de mapa ainda não suportado. E agora?

O seu save tem um mapa que esta versão não mostra. Ele continua sendo guardado, e o histórico dele aparece quando uma versão nova trouxer o mapa.

### As zonas não batem com o jogo

Uma atualização do jogo pode mudar as zonas. Quando percebe que o jogo instalado é de outra versão, o HerdScope avisa no mapa.
