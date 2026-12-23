# Novidades do HerdScope

<!-- Gerado por tools/release/news.mjs a partir de docs/novidades. Não editar. -->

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
