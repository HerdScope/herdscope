# Novidades do HerdScope

<!-- Gerado por tools/release/news.mjs a partir de docs/novidades. Não editar. -->

## 1.0.17 — 2026-12-31

### Novo

- **Geral:** você pode ter mais de um save na mesma pasta do jogo, como o principal e um de teste. Cada um tem histórico, anotações, nome, nível e modo spoiler próprios.
- **Geral:** a troca de um save pelo outro pode ser feita pelo app, em Configurações, com o jogo fechado e a Nuvem da Steam desativada para ele. O save em uso é copiado antes. Também dá para pôr na pasta um save de outro lugar: `.nrgs` no WOTH2, `.sav` no HS3 ou um `.zip` com o save dentro.
- **Geral:** um save guardado pode ser removido do app, pelo botão de lixeira em Configurações. O arquivo do jogo não é alterado.
- **WOTH2:** ao importar anotações do Toybox, você escolhe qual save vai recebê-las.

### Melhorado

- **Geral:** o save e o mapa que você escolhe valem em todas as telas, até você escolher outro, mesmo depois de fechar o app.
- **WOTH2:** os desafios agora contam o total de todas as etapas, como na tela do jogo. Antes, a contagem era só a da etapa atual.
- **Geral:** o banco de dados do app muda nesta versão. Depois de atualizar, não dá para voltar à 1.0.16 com o mesmo histórico.

### Corrigido

- **Geral:** com a janela pequena, o mapa podia cobrir o calendário e a previsão do tempo.

## 1.0.16 — 2026-12-30

### Novo

- **Geral:** a tela Missões, no menu, reúne as missões e os desafios do WOTH2 e os contratos do HS3, separados em Todas, Pendentes e Concluídas, com objetivos, andamento e recompensa.
- **Geral:** da missão direto para o mapa: quando o objetivo pede um animal com certas características, um botão destaca no mapa os rebanhos que têm um assim. Sem o modo spoiler, só entram os que você já encontrou; no nível Guarda Florestal, a opção não aparece.
- **WOTH2:** a tela Missões mostra a sua patente, o nível, o XP que falta, o dinheiro e o que o próximo nível libera.
- **HS3:** a tela Missões mostra o seu dinheiro, os Pontos de Campo e a reputação com cada personagem. Os contratos diários vêm do mais fácil ao mais difícil.

## 1.0.15 — 2026-12-29

### Novo

- **Geral:** no mapa, você agora aparece com a mesma seta do jogo, apontando para onde estava olhando na última gravação.
- **Geral:** a opção "Pontos de interesse", em Mostrar, esconde do mapa os lugares do jogo, como cabanas, acampamentos, postos de caça e torres.
- **WOTH2:** o nome de cada habitat vem com o tipo dele, público ou privado, no mapa e nas outras telas.

### Melhorado

- **Geral:** o ícone do rebanho selecionado fica maior que os outros no mapa, com contorno dourado.

### Corrigido

- **WOTH2:** com dois animais iguais no mesmo rebanho, o caderno podia confundir o que você já tinha recolhido com o que ainda faltava recolher.
- **WOTH2:** o estado da espécie na região agora segue a mesma regra do jogo. Algumas apareciam como Saudável em regiões onde só podem chegar a Estável, e outras como Estável quando já estavam em Vulnerável. O tamanho estimado do rebanho em cada estado também foi corrigido.

## 1.0.14 — 2026-12-28

### Melhorado

- **Geral:** ao abrir o painel de um rebanho, o mapa se centraliza nele, sem mudar a aproximação.
- **Geral:** no painel do rebanho, a lista de animais que não estão mais no save virou três: "Abatidos e não recolhidos", "Mortos no último ano de vida" e "Sem abate registrado". Só aparecem com "Não encontrados" ligado.
- **Geral:** o mapa lembra os filtros quando você troca de tela ou fecha o app. Quando você chega nele por outra tela, como Rebanhos, ele abre com os filtros no padrão, para nada ficar escondido.
- **Geral:** os filtros por sexo e por zona saíram do mapa. A opção Zonas, em Mostrar, continua.
- **HS3:** no painel do rebanho, os animais sem rebanho que usam as mesmas zonas aparecem logo depois dos membros.

### Corrigido

- **HS3:** um animal que você acabou de abater podia aparecer entre os membros, como atingido e ainda vivo. Agora ele vai direto para "Abatidos e não recolhidos".

## 1.0.12 — 2026-12-28

### Novo

- **Geral:** o menu da esquerda ganhou ícones e pode ser recolhido para sobrar mais espaço. O app lembra a sua escolha.
- **WOTH2:** o painel do rebanho mostra o tamanho estimado dele com o estado atual da espécie na região, e a faixa em cada estado possível ali.
- **WOTH2:** no caderno do rebanho, uma gota vermelha marca o animal ferido mortalmente que ainda está vivo. Só aparece com "Não encontrados" ligado.
- **HS3:** o painel mostra quantos animais estavam em cada tipo de zona no último save, e a zona ocupada fica mais cheia no mapa. Só aparece com "Não encontrados" ligado.
- **HS3:** o painel do rebanho lista também os animais que vivem fora dele e usam as mesmas zonas, quase sempre machos. Só aparece com "Não encontrados" ligado.

### Melhorado

- **Geral:** o arquivo do histórico não cresce mais sem parar. Os últimos dias ficam com todas as gravações, e os mais antigos viram um resumo do dia na linha do tempo. Abates, anotações, pontos marcados e o gráfico da população não mudam. Antes da primeira limpeza, o app guarda uma cópia do histórico.
- **Geral:** o título Membros, no painel do rebanho, mostra o total de animais.
- **HS3:** urso, puma, lince e raposa abatidos e ainda não recolhidos aparecem como "Abatido, não recolhido".

### Corrigido

- **HS3:** alguns ursos, pumas, linces e raposas apareciam no grupo de zonas errado ou ficavam sem painel no mapa.

## 1.0.11 — 2026-12-27

### Novo

- **Geral:** no caderno do rebanho, um projétil ao lado da idade marca o animal vivo que já levou um tiro. Só aparece com "Não encontrados" ligado.
- **WOTH2:** o mapa mostra os equipamentos que você deixou no mundo: barraca, tripé, abrigo, chamariz e veículo. A opção Equipamentos, em Mostrar, liga e desliga.

### Melhorado

- **Geral:** a tela Rebanhos lembra os últimos filtros e a ordem da lista, separados por save, mesmo depois de fechar o app.
- **Geral:** a cor escolhida na anotação pinta também o ícone do animal no mapa, e não só o contorno.

### Corrigido

- **Geral:** Painel, Mapa, Histórico e Rebanhos, abertos logo que o app iniciava, podiam ficar com o aviso "Nenhum save importado ainda". Agora eles carregam sozinhos assim que os saves são lidos.
- **WOTH2:** o animal abatido e ainda não recolhido aparece como "Abatido, não recolhido". Antes, ele aparecia como se tivesse só saído do save ou, em alguns casos, continuava entre os vivos.
- **WOTH2:** alguns rebanhos apareciam sem nenhuma zona de necessidade no mapa.

## 1.0.10 — 2026-12-26

### Novo

- **Geral:** na aba Abates do Painel, a lista Animais taxidermizados mostra os que você mandou taxidermizar, com data, arma e munição, tiros, distância, peso, condicionamento e o troféu: estrelas e pontuação no WOTH2, medalha no HS3. Clique num animal para ver cada tiro e, no WOTH2, as medidas.
- **Geral:** o filtro Espécie do mapa e o da tela Rebanhos aceitam mais de uma espécie ao mesmo tempo. Em Rebanhos, a lista mostra só as espécies do mapa escolhido.
- **HS3:** no mapa, uma estrela marca os rebanhos e grupos com pelo menos um animal acima de 90% de potencial genético. Ela não aparece no Guarda Florestal.
- **HS3:** o painel do rebanho mostra os calibres recomendados para a espécie, separados por rifle, escopeta, arco e besta. Só eles dão os pontos de calibre na caça.
- **HS3:** o painel do rebanho mostra se você está com um calibre recomendado para a espécie: verificado verde quando uma das armas equipadas serve, X vermelho quando nenhuma serve.
- **HS3:** ao lado da licença aparece quantos animais ela ainda permite, como "restam 3 de 4", ou se é ilimitada.

### Melhorado

- **Geral:** no Painel, o gráfico Por arma mostra o calibre ao lado da arma. A arma usada com mais de um calibre tem uma barra para cada um.
- **Geral:** no painel do rebanho, as explicações de cada lista recolhem e expandem junto com ela. No Guarda Florestal, a lista de membros também pode ser recolhida.
- **Geral:** a tela Apoiar explica melhor quando o selo aparece e quando o nome entra nos créditos, que ganharam mais um apoiador e agora aparecem um abaixo do outro.
- **HS3:** urso, puma, lince e raposa aparecem junto com os rebanhos, no mapa e na tela Rebanhos. A opção Aves e outros animais virou Aves e animais pequenos e esconde só aves, coelhos, lebres e cães-da-pradaria.

### Corrigido

- **HS3:** clicar num animal sem rebanho (urso, puma, lince, raposa, coelho, lebre, cão-da-pradaria e aves) mostra no mapa as zonas dele, como já acontecia com os rebanhos. Clicar na zona abre o painel do animal.

## 1.0.9 — 2026-12-23

### Novo

- **WOTH2:** a tela Rebanhos ganhou a coluna Indicador, com filtro: ▲ quando algum animal vivo tem 4 ou 5 estrelas e ▼ quando todos têm menos de 3. O sinal ≈ avisa que é previsão do app.
- **HS3:** a mesma coluna Indicador: ▲ quando algum animal vivo tem potencial genético Alto ou Muito alto e ▼ quando todos são de Médio para baixo.
- **HS3:** o painel do rebanho mostra se você tem licença para a espécie naquele mapa: escudo com o verificado verde ou, quando ela acabou, com o X vermelho.

### Melhorado

- **Geral:** o aviso de que a pelagem rara dos animais vivos só aparece com "Não encontrados" ligado agora fica no alto do caderno.

### Corrigido

- **Geral:** o aviso "Erro na leitura: database is locked", que podia aparecer logo depois de atualizar o app, quando o jogo gravava enquanto o histórico era conferido.
- **HS3:** alguns animais albinos, melânicos e malhados apareciam sem a pelagem, mesmo com "Não encontrados" ligado.
- **HS3:** o animal de pelagem rara abatido e ainda não recolhido continuava entre os membros vivos do rebanho.

## 1.0.8 — 2026-12-23

### Corrigido

- **HS3:** o aviso "este não parece o mesmo save" ainda podia voltar a cada abate de quem tem muitos abates. Agora, enquanto o save for do mesmo jogo, o app continua lendo sem perguntar e mantém no histórico os abates que o jogo descarta. O aviso fica para outro jogo ou uma cópia mais antiga do save.

## 1.0.7 — 2026-12-23

### Melhorado

- **HS3:** quando o save é do mesmo jogo, mas tem outros abates (por exemplo, por causa da Steam Cloud), o aviso também oferece "Manter e continuar", que não apaga o histórico.

### Corrigido

- **HS3:** quem tem muitos abates podia ver o aviso "este não parece o mesmo save" sem ter trocado de save. O jogo guarda um número limitado de abates por mapa e descarta os mais antigos; agora o app continua lendo e mantém esses abates no histórico. Se você escolheu "Não ler este save", a leitura volta sozinha.

## 1.0.6 — 2026-12-22

### Melhorado

- **WOTH2:** o maior troféu do rebanho, no painel e no mapa, conta só os animais vivos. Quem foi abatido ou saiu do save deixa de contar.
- **WOTH2:** no mapa, o selo de estrelas fica encostado no ícone do rebanho.
- **Geral:** o animal no último ano de vida aparece com a mesma caveira no mapa, no caderno e nas listas.

### Corrigido

- **HS3:** a marca de último ano de vida agora segue só a duração de vida de cada animal, como o jogo faz. Antes ela também olhava a idade máxima da espécie e deixava sem marca animais que estavam para morrer.
- **HS3:** na lista "Não estão mais no save", o animal que morreu de velho continua aparecendo, agora com o motivo "No último ano de vida". Antes ele saía como "Abatido, não recolhido".
- **WOTH2:** no painel do rebanho, a coluna ✓ podia ficar para fora e criar uma barra de rolagem embaixo.

## 1.0.5 — 2026-12-22

### Novo

- **Geral:** coluna ✓ "Verificado neste ano" no caderno do rebanho, para marcar os animais que você já viu no ano do jogo. Dar as estrelas também marca, e na virada do ano todas as marcas são limpas para uma nova rodada. Vale no Intermediário (os dois jogos) e no Guarda Florestal (Way of the Hunter 2).
- **Geral:** filtro "Falta verificar" no mapa e na tela Rebanhos, com a conta de verificados de cada rebanho.
- **Geral:** "Gildão Hunter" é o primeiro apoiador nos créditos da tela Apoiar o projeto. Obrigado!
- **WOTH2:** no Guarda Florestal, ao escolher um animal do save, a ficha é preenchida com sexo, idade, condicionamento e classe de idade.
- **Geral:** botão "Eu" no mapa, que leva até onde você está (posição do último save).

### Melhorado

- **WOTH2:** no Guarda Florestal, os animais que você já anotou em outro nível aparecem como membros do rebanho, com letra e com a idade e o condicionamento de agora.
- **WOTH2:** no Guarda Florestal, quando o save confirma o abate, o membro sai da lista de anotados e fica só entre os abatidos. A anotação continua guardada.
- **WOTH2:** a ficha de um animal abre no começo do painel, sem precisar rolar, e a lista de animais do save vai do mais velho para o mais novo e, na mesma idade, do maior condicionamento para o menor.
- **Geral:** os créditos dos apoiadores agora são numerados.

### Corrigido

- **WOTH2:** as cores das estradas principal (amarela) e secundária (laranja) estavam trocadas em relação ao mapa do jogo.

## 1.0.4 — 2026-12-21

### Novo

- **HS3:** no caderno do rebanho, com "Não encontrados" ligado, o animal abatido e ainda não recolhido sai dos membros e aparece em "Não estão mais no save" como "Abatido, não recolhido". Depois da recolha ele passa para os abatidos. O save marca o animal abatido mesmo quando você não consegue confirmar a morte no jogo.

## 1.0.3 — 2026-12-21

### Corrigido

- **HS3:** os dados do mapa (pontos e zonas) agora são da versão atual do jogo, e o aviso "algumas zonas podem ter mudado" deixa de aparecer. As zonas não mudaram na atualização do jogo.

## 1.0.2 — 2026-12-21

### Novo

- **Geral:** no caderno do rebanho, com "Não encontrados" ligado, a lista "Não estão mais no save" mostra também os animais sem anotação que saíram do rebanho sem abate registrado (até 10, do mais recente para o mais antigo), com o motivo e quando. No Way of the Hunter 2, o animal abatido e ainda não recolhido fica nessa lista até a recolha e depois passa para os abatidos.

### Melhorado

- **Geral:** as listas do caderno do rebanho (membros, os que não estão mais no save e abatidos) recolhem com um clique no título, e a escolha fica guardada.
- **Geral:** no caderno, a lista dos que não estão mais no save vem entre os membros e os abatidos.

### Corrigido

- **WOTH2:** a previsão do tempo mostra quando o clima muda em horas e minutos e na hora do jogo (por exemplo, "+1 h 17 · 09:58"). Antes a hora era arredondada, e a mudança parecia vir antes ou depois do que o jogo mostra.

## 1.0.1 — 2026-12-20

### Novo

- **Geral:** tela Apoiar o projeto, com doação por Pix ou PayPal. O app continua completo para todos; quem doa recebe por e-mail um código de apoiador, que mostra um selo no app e pode pôr o nome nos créditos.

### Melhorado

- **Geral:** o manual explica que clicar num animal da tela Rebanhos leva direto à posição do rebanho no mapa.
- **Geral:** o fim da tela Início não mostra mais a "edição" do app, que não existe: o HerdScope é um só, completo para todos.

## 1.0.0 — 2026-12-20

Primeira versão pública do HerdScope, para Way of the Hunter 2 e Hunting Simulator 3.

### Novo

- **Geral:** leitura automática dos saves dos dois jogos, sem nunca alterá-los, com um histórico que fica só no seu computador.
- **Geral:** telas, datas e números em português ou inglês, conforme o idioma do Windows.
- **Geral:** atualização pelo próprio app, em Configurações, com as novidades de cada versão antes de instalar.
- **Geral:** três níveis de usuário, do Novato, em que o app mostra tudo, ao Guarda Florestal, em que você descobre e anota.
- **Geral:** Painel com a população por espécie, os seus abates, os recordes e onde você perde pontos na caça.
- **Geral:** Mapa com rebanhos, zonas de necessidade, pontos de interesse, abates e os seus próprios pontos.
- **Geral:** tela Rebanhos, com todos os rebanhos do save numa lista com filtros.
- **Geral:** Histórico com o que mudou entre as gravações e o registro de abates, que pode ser levado para o Excel.
- **WOTH2:** caderno de cada rebanho, com previsão de estrelas, etiquetas, notas e aviso de último ano de vida.
- **WOTH2:** importação das anotações exportadas do Toybox.
- **HS3:** horários da rotina de cada espécie, calculados pelo nascer e pelo pôr do sol do mapa.
- **HS3:** medalha de cada animal abatido e quanto falta para a próxima.
