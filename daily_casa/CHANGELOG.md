# 3.24.3 — Correções da revisão de segurança

- Os envios grandes (cópias de segurança, fotos e documentos) só são lidos depois de confirmada a sessão. Sem sessão, o pedido é recusado logo e a ligação fecha. O envio de cópias de segurança é recusado antes da leitura a quem não é administrador.
- Mudar o email de entrada no perfil passa a pedir a palavra-passe atual. O administrador recebe um aviso e o email antigo recebe uma mensagem (se o envio de email estiver configurado).
- Terminar sessão invalida a sessão também no servidor: um cookie copiado deixa de servir. No perfil há um botão novo, «Terminar sessão nos outros dispositivos».
- «Limpar comprados» fica disponível para o administrador, os gestores e os moradores. Os colaboradores deixam de ver o botão.
- Recuperar a palavra-passe de uma conta desativada já não a altera antes de recusar o pedido.
- Turnstile: o servidor confirma que o desafio foi resolvido no domínio da app.

# 3.24.2 — A app deixa de poder ser indexada

- Todas as respostas levam o cabeçalho `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet, noimageindex`. Há um `robots.txt` que pede para não visitar nada e a página tem a meta `robots`. Os motores de pesquisa e os analisadores que respeitam estas indicações deixam de listar ou guardar o ecrã de entrada.

# 3.24.1 — Motivo da recusa do Turnstile no registo

- Quando a Cloudflare recusa uma verificação, o registo do add-on passa a mostrar o motivo (por exemplo, chave secreta errada ou token expirado). A chave e o token não aparecem no registo.

# 3.24.0 — Verificação anti-robô (Cloudflare Turnstile) no login e na recuperação

- O login, o pedido de código de recuperação e a reposição da palavra-passe passam a exigir a verificação Turnstile da Cloudflare, mas só nos acessos que chegam pelo túnel (de fora de casa). Em casa e dentro do Home Assistant nada muda.
- O token é confirmado no servidor junto da Cloudflare antes de tratar o pedido. Serve uma vez e tem de corresponder à ação (login ou recuperação). Se a Cloudflare não responder, o pedido é recusado.
- Novas opções do add-on: `turnstile_site_key` (já preenchida) e `turnstile_secret` (palavra-passe). Sem a chave secreta, a verificação fica desligada.
- Normalmente não aparece nada: o widget só se mostra se a Cloudflare precisar de interação. O token fica pronto enquanto se escreve.
- A política de segurança de conteúdo passa a permitir só o domínio `challenges.cloudflare.com`, para o widget. O service worker deixa de intercetar pedidos de outros domínios.

# 3.23.2 — Sino centrado no cabeçalho

- O desenho do sino estava 1,5 px abaixo do centro do botão (ia de y=4,1 a y=23,4 numa caixa de 24). Foi subido 1,5 unidades e fica agora centrado como a pesquisa e o atualizar (desvio de 0,2 px), com e sem contador, no computador e no iPhone.
- O contador não ocupa espaço: está posicionado por cima do botão e não desloca o ícone.

# 3.23.1 — Passkeys também quando o túnel não passa pelo proxy reconhecido

- As passkeys ficavam indisponíveis quando o túnel da Cloudflare chegava à app por um caminho que não é o do proxy reconhecido (por exemplo, a rota `http://homeassistant:3000`). Agora a app usa o nome de domínio do pedido. É seguro, porque o browser só assina para o domínio que está realmente aberto e só em HTTPS.
- Em endereços locais (IP da rede de casa, `.local`) continua a pedir só a palavra-passe.

# 3.23.0 — Entrar com Face ID ou impressão digital

- Passkeys: entrar sem escrever a palavra-passe, com Face ID ou Touch ID no iPhone e com impressão digital ou rosto no Android. Conta como dois fatores (o telemóvel e a cara ou o dedo) e não pode ser apanhada por sites falsos.
- No ecrã de entrada aparece «Entrar com Face ID ou Touch ID» (ou «impressão digital ou rosto» no Android).
- Depois de entrar com a palavra-passe, a app oferece ativar a passkey, uma vez por dispositivo. Também se ativa e remove no perfil, em «Face ID e impressão digital».
- O administrador pode remover as passkeys de alguém que perdeu o telemóvel (Pessoas › editar › Acesso e conta).
- Só funciona no endereço público da casa, em HTTPS. Dentro do Home Assistant continua a entrar-se com a palavra-passe.
- A cara e o dedo nunca saem do dispositivo; o servidor só guarda uma chave pública. Sem dependências externas.

# 3.22.1 — Palavra-passe com mínimo de 8 caracteres

- O comprimento mínimo das novas palavras-passe passa de 10 para 8 caracteres. Mantém-se a recusa de palavras-passe comuns, previsíveis ou com o nome ou o email da pessoa.

# 3.22.0 — Regras de palavra-passe

- As novas palavras-passe passam a seguir regras, verificadas na app e também no servidor:
  - pelo menos 10 caracteres (máximo 128);
  - sem o nome da pessoa, o nome de utilizador, o email ou o nome da app;
  - sem palavras-passe comuns ou previsíveis (sequências, repetições, clubes, meses).
- As regras aparecem por baixo do campo e ficam verdes à medida que se escreve. Se alguma falhar, o erro aparece junto ao campo antes de enviar.
- As regras valem para a primeira configuração, os convites, a recuperação, a alteração no perfil e as palavras-passe temporárias criadas pelo administrador. As palavras-passe atuais continuam a funcionar.

# 3.21.1 — Equilíbrio da casa com os trabalhos registados

- Um trabalho feito em conjunto passa a contar para cada pessoa que o registou, e não só para quem concluiu a tarefa.
- Os trabalhos registados sem tarefa associada também contam no equilíbrio da semana.
- A explicação na página do equilíbrio foi atualizada.

# 3.21.0 — Ler melhor e menos toques

- Textos secundários com mais contraste no tema claro: legendas, horas das notificações, etiquetas, pré-títulos, dias passados da semana e dias de outro mês no calendário.
- O círculo de concluir tarefa e a borda dos campos ficam mais marcados, para se ver logo onde se toca e onde se escreve.
- Letra mínima de 12 px no texto informativo (etiquetas, legendas, horas, prioridade, botões pequenos, dias da semana do calendário).
- Erros junto ao campo: o campo fica a vermelho, a mensagem aparece logo por baixo e o cursor volta ao campo. Vale para os campos obrigatórios de todos os formulários.
- Compras: marcar um produto como comprado já não pede confirmação. Aparece «Anular» durante 5 segundos.
- Na primeira vez que se abrem as Tarefas no telemóvel, a primeira linha desliza um pouco sozinha, para mostrar que deslizar conclui. Só acontece uma vez e não acontece com «reduzir movimento».
- As filas de chips que deslizam para o lado (calendário, filtros, pesquisa) esbatem na margem onde há mais conteúdo.

# 3.20.0 — Mais fácil de tocar e de usar com teclado

- Os controlos pequenos (concluir tarefa, marcar comprado, «+ Novo», cabeçalhos «Atrasadas» e «Sem data», chips e botões secundários) passam a aceitar toques numa área de pelo menos 44 px, sem mudar o aspeto.
- Com teclado, o Tab já não sai de um modal aberto para a página por trás, e ao fechar o modal o foco volta ao botão que o abriu.
- Nova ligação «Saltar para o conteúdo», que só aparece ao carregar em Tab no computador.

# 3.19.1 — Vibração só no Android

- No iPhone, as apps web deixaram de poder vibrar: a Apple fechou essa possibilidade no iOS 26.5. A opção «Vibração ao tocar» passa a aparecer só no Android.
- No Android, puxar para atualizar também vibra quando passa o ponto em que, ao largar, a app atualiza.

# 3.19.0 — Abrir já, responder já, sentir o toque

- A app abre logo com os últimos dados guardados no telemóvel e atualiza-os em segundo plano, com uma barra fina no topo. Com rede fraca, já não fica à espera no ecrã de abertura.
- Concluir tarefas, marcar subtarefas, adicionar ou marcar compras e registar horas aparecem feitos no instante. O envio ao servidor segue em segundo plano. Se falhar, a alteração é desfeita e aparece um aviso.
- Sem rede, estas ações ficam guardadas e são enviadas quando a ligação voltar. No Android são enviadas mesmo com a app fechada; no iPhone, quando a app volta a abrir. A faixa «Sem ligação» diz de quando são os dados.
- Sem duplicados: cada ação tem um identificador único, por isso uma ação que chegue duas vezes ao servidor conta uma só vez.
- Os dados guardados no telemóvel não incluem as finanças. São apagados ao terminar sessão, ao mudar de pessoa ou quando a sessão expira.
- Vibração ao concluir uma tarefa, marcar uma compra, mudar de vista e confirmar. No Android há padrões diferentes para o dia completo, para os avisos e para os erros. No iPhone é sempre um toque simples. Desliga-se em Definições › Aparência, só para o dispositivo onde mudares.
- Deslizar nas linhas, no telemóvel:
  - Tarefas: para a direita conclui; para a esquerda adia para amanhã.
  - Compras: para a direita marca como comprado; para a esquerda abre a edição.
- No telemóvel, as janelas fecham a puxar para baixo pelo topo.
- As listas reorganizam-se a deslizar. As páginas entram pela direção certa (Hoje → Tarefas → Compras → Casa). Os totais contam até ao valor.
- Quando o dia fica completo, o anel do dia brilha. O sino abana quando chega uma notificação nova. As opções do «+» entram uma a uma.
- Com «reduzir movimento» ativo no sistema, as animações ficam desligadas.

# 3.18.1 — Anular sem duplicados

- «Anular» depois de concluir uma tarefa retira o tempo registado para essa tarefa depois da conclusão. Assim, ao concluir outra vez e registar o tempo, não fica em duplicado.
- Reabrir uma tarefa concluída há menos de 24 horas retira essa conclusão do equilíbrio da semana.
- Ao registar tempo numa tarefa que já tem tempo teu registado hoje, aparece um aviso.
- Quem concluiu uma tarefa pode usar «Anular», mesmo sem permissão para editar a tarefa.

# 3.18.0 — Pesquisa geral

- Nova lupa no topo, ao lado do sino, para procurar na app toda. Procura em tarefas e rotinas, compras, ocorrências, equipamentos, pessoas e registos de horas. Quem tem acesso às finanças também procura nas despesas, nas despesas fixas, nas subscrições e no património.
- Também encontra páginas e ações: escrever «notif» leva às notificações, «nova tarefa» abre o formulário.
- Ignora acentos e maiúsculas («agua» encontra «Água»). Os resultados aparecem agrupados por área, e tocar num resultado abre o próprio item.
- Os filtros por cima dos resultados limitam a pesquisa a uma área.
- Sem nada escrito, aparecem as pesquisas recentes feitas neste dispositivo.
- No computador, a pesquisa abre com «/» ou Ctrl+K (⌘+K no Mac). As setas escolhem o resultado, Enter abre e Esc fecha.
- Só aparece o que cada pessoa já pode ver.

# 3.17.0 — Subscrições

- Novo separador «Subscrições» nas Finanças, com o custo por mês e por ano. Nas subscrições anuais, o custo por mês conta a parte de cada mês.
- Cada subscrição tem:
  - plano, categoria, preço e periodicidade (mensal, trimestral, semestral ou anual), e a próxima renovação;
  - quem paga, quem usa e como se paga (só um nome, como «Revolut»);
  - uma ligação para gerir a conta, notas e o histórico de preço.
- Período experimental: a primeira despesa só entra quando o período termina.
- Avisos antes das renovações anuais e do fim do período experimental (7 dias antes, por omissão). Podem ser desligados em Perfil › Notificações › Subscrições.
- Ícone: a app vai buscá-lo ao site do serviço (a partir da ligação «Gerir conta»), ou podes escolher uma imagem. O ícone fica guardado só nesta casa. Sem ícone, aparece a inicial do serviço com uma cor.
- Marcar como cancelada: a subscrição deixa de ser lançada e de contar nos totais, mas fica na lista das canceladas.
- Uma despesa fixa que é uma subscrição passa para o novo separador com o botão «Passar para subscrições».

# 3.15.2 — Equilíbrio com o tempo registado

- O equilíbrio da semana passa a usar o tempo registado no Registo de horas quando o registo está ligado à tarefa concluída. Sem registo, continua a contar a estimativa da tarefa.
- Corrigir ou apagar um registo atualiza logo o equilíbrio, no Hoje, na página Equilíbrio da casa e no painel.
- Numa rotina feita várias vezes na semana, cada conclusão sem registo conta a estimativa.

# 3.15.1 — Avisos do IPMA sem repetições

- Cada aviso do IPMA é notificado uma só vez enquanto durar. O IPMA publica o mesmo aviso em vários blocos seguidos e volta a publicá-lo a cada atualização; agora isso conta como um só aviso.
- A notificação indica até quando dura o aviso, contando todos os blocos seguidos.
- Volta a haver notificação se o nível subir (por exemplo, de amarelo para laranja), se o texto do aviso mudar, ou se o mesmo aviso regressar mais de 12 horas depois de ter terminado.

# 3.15.0 — Painel da casa

- No computador e no tablet, «Casa» passa a ser um painel com o estado de cada área: ocorrências por resolver, finanças do mês, revisões e garantias dos próximos 60 dias, equilíbrio da semana, registo de horas e pessoas.
- Cada linha abre o item correspondente; cada cartão tem a ligação para a página completa. «Reportar» e «Registar» ficam à mão no próprio cartão.
- Cada pessoa só vê os cartões das áreas a que tem acesso.
- No telemóvel, «Casa» continua a ser a lista de áreas.

# 3.14.0 — Afinações finais

- Navegação, filtros e etiquetas passam a ter formas diferentes. Mudar de vista usa sempre o trilho com a opção ativa em destaque (agora também nas Finanças e nas Compras). Os filtros ativos ficam verdes com um visto. As etiquetas, como «Urgente», são retângulos pequenos que não parecem botões.
- No telemóvel, o texto secundário (detalhes das tarefas, subtítulos, fontes) sobe para 13 px e os títulos das tarefas para 14,5 px.
- Marcar uma compra: depois da confirmação, o nome fica riscado e a linha recolhe.
- Os grupos das Tarefas (Atrasadas, Hoje, Esta semana…) abrem e fecham a deslizar.
- No tema escuro, a opção ativa das Finanças e das Compras deixa de ser dourada e segue o resto da navegação.

# 3.13.0 — Registo de horas, tendências e duas colunas

- Registo de horas: abre pelo resumo do período (Este mês, Mês anterior ou Tudo) e pelos registos agrupados por dia, com o total de cada dia.
- «Registar trabalho» passa a ser um botão fixo no fundo, que abre o formulário numa janela. Depois de concluir uma tarefa, «Registar tempo» abre a mesma janela já ligada à tarefa.
- Finanças: o Resumo mostra as despesas dos últimos 6 meses (com a média dos meses fechados) e a evolução do património líquido. Tocar numa barra ou passar pela linha mostra o valor; «Ver em tabela» mostra os números.
- Em ecrãs largos, as tarefas aparecem em duas colunas (atrasadas e hoje à esquerda, o resto à direita) e as compras com várias categorias também.

# 3.12.0 — Mais simples e com mais movimento

- Tarefas: só ficam à vista as vistas e Pontuais/Rotinas. Pesquisa, filtros e «Concluídas» estão no botão «Filtros», que mostra um ponto dourado quando há um filtro ativo.
- Hoje: o tempo ocupa uma linha, com o aviso útil por baixo. A previsão de cinco dias abre ao tocar e a escolha fica lembrada.
- Concluir uma tarefa: o círculo enche, o visto desenha-se e a linha recolhe. O aviso «Tarefa concluída» tem o botão «Anular» e mantém o «Registar tempo».
- Os separadores deslizam para a opção escolhida; o anel do dia e as barras de progresso enchem ao abrir a página.
- Casa: sai o Calendário (está em Tarefas › Calendário) e o cartão «Casa em ordem» (está em Hoje e em Divisões). No telemóvel, cada página tem «‹ Casa» para voltar.
- Definições: sai «O teu perfil», que se abre pelo avatar no topo.
- A sugestão de manutenção do mês aparece em Hoje, com ligação para as restantes.
- Nova tarefa: à vista ficam o título, o responsável, a data e a divisão. O resto está em «Mais opções», que resume o que já está preenchido.
- Pessoas: o cartão fica com «Editar» e «Ver tarefas». O perfil de acesso, os dias de acesso e «Desativar conta» estão dentro de «Editar».
- Quem tem «reduzir movimento» ativo no telemóvel não vê as animações.

# 3.11.6 — Afinações visuais

- As iniciais ignoram o que está entre parênteses: «Marta (colaboradora)» passa a «M» em vez de «M(».
- Iniciais legíveis nos cartões das Pessoas e no perfil da barra lateral (claro sobre verde).
- Os cartões das Pessoas ficam com a altura do conteúdo, sem espaço vazio.
- Barra do património com segmentos separados e arredondados; os valores pequenos deixam de ficar cortados.

# 3.11.5 — Novo ícone para Hoje

- O separador Hoje passa a ter um calendário em vez do sol, para não se confundir com a meteorologia.

# 3.11.4 — Registos de trabalho editáveis

- No Registo de horas, tocar num registo abre a edição: data, duração, tarefa, quem fez e descrição. Também se pode eliminar.
- Cada pessoa altera os seus registos; o administrador e os gestores alteram todos.

# 3.11.3 — Fotografias de perfil em grande

- Tocar numa fotografia de perfil (em Pessoas e no perfil) mostra-a em grande; fecha com «Fechar», tocando fora ou com Esc.
- O botão das definições do cartão do tempo passa a ser os três pontos.

# 3.11.2 — Despesas descontam na conta de onde foram pagas

- Uma despesa com «Pago de» desconta automaticamente no valor estimado dessa conta ou depósito (também as despesas fixas com «Débito em»).
- Conta a partir do último valor registado: quando escreves o valor real do banco, a estimativa recomeça daí, sem descontar duas vezes.
- Na janela do item vês quanto foi descontado em despesas.

# 3.11.1 — Divisões das tarefas sempre ligadas à lista

- Ao mudar o nome de uma divisão, as tarefas, equipamentos e ocorrências dessa divisão passam a acompanhar o novo nome.
- Em Definições › A casa, as divisões usadas nas tarefas que não estão na lista (por exemplo «Hall de entrada» e «Hall Entrada») aparecem num aviso, já com a correspondência sugerida: basta guardar para as tarefas passarem para a divisão certa e deixarem de aparecer em «Sem piso».

# 3.11.0 — O tempo em casa no ecrã Hoje

- Novo cartão de meteorologia no ecrã Hoje: temperatura de agora (estação do IPMA mais próxima), estado do céu, chuva, vento e a previsão dos próximos dias.
- Dicas ligadas às tarefas: quando chove, a rega pode esperar e as tarefas de exterior passam para o primeiro dia seco; também avisa do calor e do risco de geada.
- Na roda dentada do cartão: localização, fonte (IPMA ou a previsão do Home Assistant), dicas e avisos de tempo severo do IPMA por notificação. Cada pessoa pode esconder o cartão para si.

# 3.10.3 — Barra de baixo com cor sólida

- A barra de baixo mantém a forma flutuante, mas com cor sólida: verde da app no modo claro e a cor dos cartões no modo escuro.

# 3.10.2 — Compras sem apagar por engano

- A lista de compras deixa de ter o botão × em cada artigo. Para apagar, toca no nome do artigo e usa «Eliminar».

# 3.10.1 — Acertos de espaçamento

- O aviso de nova versão tem mais espaço entre a etiqueta e o título.
- No computador, o avatar fica à mesma distância do sino que o sino do botão de atualizar.

# 3.10.0 — Calendário da app nos campos de data

- No computador, os campos de data abrem o calendário da Daily Casa, com as cores da app, a semana a começar à segunda e atalhos (Hoje, Amanhã, Sábado, Daqui a 1 semana; nas despesas, Ontem; nos vencimentos, 1, 3 e 6 meses e 1 ano).
- A data aparece por extenso no campo, por exemplo «quarta, 11 de novembro».
- Na data de nascimento escolhes o mês e o ano diretamente.
- Funciona só com o teclado (setas, Page Up/Down, Enter, Esc) e no tema escuro. No telemóvel mantém-se o seletor do sistema.

# 3.9.7 — Cartões de pessoas mais limpos

- Debaixo do nome fica só o perfil; o email aparece em baixo, junto do aniversário e do telefone.

# 3.9.6 — Enviar o acesso por email

- Em Pessoas, quem ainda tem a palavra-passe temporária tem o botão «Enviar acesso por email».
- A pessoa recebe um email com uma ligação de uso único, válida durante 7 dias, para escolher a palavra-passe definitiva e entrar logo.
- A palavra-passe temporária nunca vai no email e deixa de valer; o administrador é avisado quando a pessoa entra.

# 3.9.5 — Aniversários por extenso

- Em Pessoas, o aniversário mostra o mês por extenso (ex.: 7 de março).

# 3.9.4 — Nome da app instalada

- A app instalada passa a chamar-se só «Daily Casa» em todas as plataformas (computador, iOS e Android).

# 3.9.3 — Contorno simples nos campos

- Ao escrever num campo, aparece só uma linha de contorno colorida, sem o anel duplo à volta.

# 3.9.2 — Limite de pedidos em todas as rotas

- Todas as rotas da app passam a ter limite de ritmo, por ligação e por sessão, com valores largos para o uso normal.
- Enviar convites, emails e notificações de teste, carregar ficheiros e mexer em cópias de segurança tem um limite mais apertado.
- Quando se passa o limite, a app diz quanto tempo esperar.

# 3.9.1 — Pequena correção nas Finanças

- O imposto sobre juros escrito à mão deixa de ser substituído pela sugestão quando mudas o tipo do item.

# 3.9.0 — Tarefas partilhadas

- Uma tarefa pode ter várias pessoas responsáveis (em «Partilhar com», na edição da tarefa). Aparece em «As minhas» de cada uma e todas são avisadas.
- Basta uma pessoa concluir: a tarefa fica feita para todos e a lista mostra quem a concluiu.
- Só o administrador e os gestores partilham tarefas; não se aplica a tarefas privadas nem a rotinas.

# 3.8.1 — Mais espaço entre o sino e o avatar

- No topo do telemóvel, o sino e a fotografia de perfil ficam mais afastados.

# 3.8.0 — Lista de tarefas arrumada, barra em vidro e ações atualizadas sozinhas

- Tarefas: seletor Pontuais / Rotinas no topo, a lista abre em «As minhas» e os grupos por prazo abrem e fecham (Mais tarde e Sem data começam fechados; a app lembra-se da tua escolha).
- A barra de baixo passa a flutuar, em vidro translúcido e desfocado, com o + dentro dela.
- Património: ações, ETF e cripto com símbolo e quantidade atualizam-se sozinhos todos os dias depois do fecho de Nova Iorque, convertidos para euros ao câmbio do BCE. Com o preço médio de compra, vês o ganho. Há também um botão para atualizar logo.

# 3.7.2 — Unidades cacho e molho

- Novas unidades nas compras: cacho (bananas, uvas) e molho (salsa, coentros, espargos). Também se escrevem diretamente, por exemplo «2 cachos de uvas».

# 3.7.1 — Sugestões de compras sem erros e poupanças que renovam

- Compras habituais: um produto corrigido ou apagado antes de ser comprado deixa de ficar como sugestão; em «Editar» podes esquecer qualquer sugestão.
- Depósitos e poupanças com renovação automática (todos os meses, a cada 3 ou 6 meses, ou todos os anos): continuam a render e mostram a próxima renovação.

# 3.7.0 — Finanças mais completas e correções no telemóvel

- Despesas fixas anuais, semestrais ou nos meses que escolheres (seguros, IMI em maio e novembro…); o «por mês» mostra a média.
- Créditos no património (crédito habitação e outros): o capital em dívida desce sozinho com cada prestação e conta a abater ao património líquido. Novo tipo «Imóvel».
- Depósitos, poupanças e PPR com entregas programadas (ex.: 25 € por mês) e valor estimado todos os dias, com os juros já sem imposto (28% por omissão).
- Compras: tocar no nome abre a edição; só a bolinha marca como comprado, com confirmação.
- A divisão de uma tarefa escolhe-se numa lista organizada por pisos; «Geral» aparece como «Toda a casa».
- O iPhone deixa de ampliar sozinho ao tocar num campo e o ecrã volta sempre à largura normal.
- Convites por email sem o perfil e com instruções para iOS e Android.

# 3.6.2 — Emails com a nova imagem

- Os emails de recuperação, de teste e de convite têm o novo visual da Daily Casa: fundo verde, logótipo, cartão claro e botão dourado.
- O logótipo vai dentro do email, por isso aparece logo, sem ser preciso «mostrar imagens».

# 3.6.1 — Ecrã de entrada com cartão flutuante

- No telemóvel, o cartão do login fica a flutuar sobre o verde, com todos os cantos arredondados e uma margem à volta; cabe no ecrã sem scroll.

# 3.6.0 — Convites e «Ver como»

- Convidar por email: o administrador indica o email e o perfil; a pessoa recebe uma ligação (7 dias) para criar a conta e entrar. Convites por aceitar com «Reenviar» e «Cancelar»; aviso quando é aceite.
- «Ver como» no perfil do administrador: ver a app como gestor, morador ou colaborador, só na interface; etiqueta dourada com «Voltar».
- Ecrã de entrada: o fundo da página passa a verde-escuro (atrás das horas, nas barras do Safari e ao puxar) e desaparece o risco no topo.

# 3.5.0 — Escolher as notificações

- Nova secção «Sobre o que te avisamos» no perfil: cada pessoa escolhe que tipos de notificação recebe no telemóvel (tarefas atribuídas, rotinas, tarefas do dia, concluídas, aprovações, ocorrências, equipamentos, aniversários, calendário da casa).
- Só aparecem os tipos que se aplicam ao perfil de cada pessoa.
- Os avisos de segurança e os códigos de recuperação são sempre enviados; no sino continua a aparecer tudo.

# 3.4.1 — Ecrã de entrada no Safari e avisos diários

- Ecrã de entrada no Safari: as barras do browser em cima e em baixo ficam com a cor do verde e do cartão, sem faixas escuras.
- Os avisos diários (tarefas do dia, aniversários, calendário do mês) só chegam ao telemóvel a partir da hora do resumo diário (por omissão 08:30), nunca de madrugada.
- Documentação: lista de todas as notificações e de quem as recebe.

# 3.4.0 — Zoom elástico e sessão

- Zoom elástico: com dois dedos amplia-se o ecrã e, ao largar, volta suavemente ao tamanho normal.
- Visto «Manter sessão iniciada» no login: com ele a sessão dura 60 dias; sem ele termina ao fechar a app.
- O iPhone passa a propor guardar a palavra-passe no Porta-chaves depois de entrar (também na recuperação da palavra-passe).

# 3.3.0 — Notificações no telemóvel

- Notificações push da própria app: tudo o que chega ao sino aparece também no telemóvel, mesmo com a app fechada.
- Novo interruptor «Notificações neste telemóvel» no perfil, por dispositivo, com notificação de teste ao ligar.
- No iPhone funciona com a app instalada no ecrã principal e aberta pelo endereço seguro (https).
- Ao tocar numa notificação, a app abre no sítio certo (tarefa, ocorrência, equipamento).
- Sem duplicados: quem recebe as notificações da app deixa de as receber também pela app Home Assistant.

# 3.2.0 — Convite para instalar a app

- Ao abrir a Daily Casa no browser aparece um convite para a instalar no ecrã principal, até ser instalada.
- No iPhone e no iPad mostra os passos (Partilhar › Adicionar ao ecrã principal › Adicionar); no Android e no computador tem o botão «Instalar».
- Se a app for aberta pelo IP, sugere instalar a partir do endereço externo, que funciona dentro e fora de casa.
- Não aparece com a app instalada nem dentro do Home Assistant; «Já instalei» deixa de o mostrar nesse browser.

# 3.1.1 — Aviso de nova versão

- A app avisa quando há uma versão nova instalada no Home Assistant, com as principais novidades.
- «Atualizar agora» limpa a cópia guardada no telemóvel e recarrega já com a versão nova.
- «Mais tarde» volta a perguntar da próxima vez que a app for aberta.

# 3.1.0 — Acesso pela Internet em segurança

- **Limite de tentativas de entrada**, por endereço e por conta: 10 falhas do mesmo endereço em 15 minutos bloqueiam-no 15 minutos (o dobro a cada reincidência, até 24 horas); 20 falhas numa conta numa hora bloqueiam-na 30 minutos, venham de onde vierem. Resposta com o tempo de espera, aviso ao administrador no sino e botão «Desbloquear tudo». Também limitados: pedidos de recuperação (5 em 15 minutos) e tokens de integração errados.
- **Reconhece o Cloudflare Tunnel:** os cabeçalhos `CF-Connecting-IP` e `X-Forwarded-Proto` só são aceites vindos da rede interna dos add-ons (`172.30.33.0/24`). A app passa a ver o IP real de quem entra e o cookie de sessão fica `Secure` em HTTPS.
- **Recuperar a palavra-passe por email** (Gmail): nas opções do add-on, email de envio, palavra-passe de aplicação (campo oculto) e nome do remetente («Daily Casa»). O email traz o código e a ligação para a app; continua também a ir para a app Home Assistant do telemóvel, se estiver ligada. Os envios correm em segundo plano para não revelar que emails existem.
- **Nova secção Definições › Acesso e segurança** (administrador): endereço externo (detetado automaticamente ou indicado à mão), diagnóstico da ligação, estado do email com «Enviar email de teste» e lista do que está bloqueado.
- **Sobre a app › Instalar no telemóvel** indica o endereço externo, que funciona dentro e fora de casa, em vez de `http://IP:3000`; texto sobre serviços externos revisto.

# 3.0.0 — Daily Casa em todo o lado

- O add-on passa a chamar-se `daily_casa` e os repositórios `cmsdias/daily-casa` (instalação) e `cmsdias/daily-casa-dev` (desenvolvimento). **É um add-on novo para o Home Assistant:** os dados passam com uma cópia de segurança — ver «Vem da Casa em Dia?» na documentação e `documentacao/MIGRACAO_3.0.md`.
- Sensores renomeados para `sensor.daily_casa_*`; comando para automações `daily_casa_tarefa`; notificações agrupadas como `daily-casa`.
- A exportação descarrega `daily-casa-AAAA-MM-DD.json`.
- Demonstração em `https://cmsdias.github.io/daily-casa/`.

# 2.4.0 — Daily Casa

- **Nova marca: Daily Casa.** O símbolo da casa mantém-se; o nome passa a «daily casa» em minúsculas, na mesma letra da app (Instrument Sans), com o ponto dourado no «i».
- Novo logótipo no arranque, no ecrã de entrada, no cabeçalho e na barra lateral; nova assinatura no ecrã de entrada: «A casa em dia, todos os dias.»
- Nome atualizado no Home Assistant (loja de add-ons e barra lateral), nas notificações, nos nomes dos sensores e na app instalada no iPhone (reinstalar o atalho para ver o novo nome).
- Sem alterações de dados: o identificador do add-on e os identificadores dos sensores (`sensor.casa_em_dia_…`) mantêm-se, para não estragar painéis nem automações.

# 2.3.9 — Barra de estado como nas apps nativas

- Ao deslizar, o conteúdo passa por trás das horas e da bateria e fica esbatido por um véu suave na cor do fundo (mais claro no modo claro, mais escuro no escuro). Sem faixas nem desfoque; parado no topo, o cabeçalho fica nítido.
- As horas e a bateria passam a ficar pretas ou brancas conforme o modo do iPhone. **É preciso remover o atalho do ecrã principal e voltar a adicioná-lo.** Com a app em modo «Automático», as horas acompanham sempre o modo do telemóvel.

# 2.3.8 — Barra de estado discreta e cor do ponto

- Barra de estado no iPhone: deixa de haver uma faixa verde sólida; ao deslizar, o conteúdo desvanece por trás das horas e da bateria, na cor do fundo da página (no modo claro mantém-se verde-escuro para as horas, que são brancas, continuarem legíveis).
- Modo escuro: o logótipo do cabeçalho e do ecrã de entrada usa a versão clara própria, em vez de um filtro de cor; o ponto fica no mesmo dourado do resto da app.

# 2.3.7 — Ver a palavra-passe

- Todos os campos de palavra-passe (entrada, primeira conta, recuperação, perfil, troca obrigatória e nova pessoa) têm um olho para mostrar ou esconder o que se escreveu. Ao submeter, o campo volta a ficar escondido.

# 2.3.6 — Ecrã de entrada ao puxar

- Ao puxar o ecrã de entrada para cima ou para baixo, o espaço que aparece mantém a cor da faixa verde (em cima) e do cartão (em baixo), em modo claro e escuro.

# 2.3.5 — Marca: mais espaço para o ponto

- A parede direita da casa encurta e o ponto dourado ganha folga (versão B). Atualizados o símbolo, o logótipo, o arranque, o favicon, os ícones da app e a imagem do add-on no Home Assistant.
- No iPhone, o novo ícone aparece depois de remover o atalho do ecrã principal e voltar a adicioná-lo.

# 2.3.4 — Efeito elástico de volta

- Volta o efeito elástico ao puxar no topo e no fundo das páginas (retirado na 2.3.3). A faixa da barra de estado continua por cima, por isso o conteúdo não aparece por baixo das horas.

# 2.3.3 — Barra de estado no iPhone (correção) e ecrã de entrada sem scroll

- App instalada no iPhone: se o iOS indicar margem zero para a barra de estado com a app em ecrã inteiro, a app usa a altura da barra do modelo de iPhone — o conteúdo deixa de passar por baixo das horas e da bateria.
- Sem o efeito elástico ao deslizar no topo e no fundo da página.
- Ecrã de entrada cabe no ecrã sem scroll em todos os iPhones a partir do iPhone X/12 mini.

# 2.3.2 — Categorias por ordem alfabética

- As categorias de tarefas ficam sempre por ordem alfabética: ao guardar em Definições › A casa, ao importar e nas listas de escolha. As categorias que já existem são ordenadas ao atualizar.

# 2.3.1 — Barra de estado, divisões por piso, copiar código

- **iPhone (app instalada):** a barra de estado passa a ter uma faixa verde opaca por baixo das horas e da bateria; o conteúdo deixa de passar por baixo dela ao deslizar. *É preciso remover o ícone do ecrã principal e voltar a adicioná-lo*, porque o iPhone só lê esta definição na instalação.
- **Divisões organizadas por piso** e, dentro de cada piso, por ordem alfabética (Definições › A casa e seletores de divisão), com botão para acrescentar uma divisão em cada piso.
- **Assistente de início** no topo de Definições › A casa.
- **Copiar código** (cartão para o painel e configuração do Home Assistant) funciona também pelo endereço IP e dentro do Home Assistant; se o telemóvel bloquear a cópia, o código fica selecionado para copiar com toque longo. Botões com ícone de copiar.
- **Ecrã de entrada no telemóvel:** margens, espaçamentos e alinhamentos acertados; o fundo mantém-se.

# 2.3.0 — Ocorrências

- Nova secção **Ocorrências** (Casa › Ocorrências e «+» › Reportar ocorrência): qualquer pessoa, incluindo colaboradores, regista algo que partiu, avariou, verteu ou falta, com tipo, gravidade, divisão, equipamento (opcional), descrição e até 6 fotografias.
- O administrador e o gestor são avisados no sino (e no telemóvel, se a gravidade for alta). Podem criar a **tarefa de reparação** (a prioridade segue a gravidade) — quando a tarefa é concluída, a ocorrência fica resolvida — ou marcá-la como resolvida com uma nota (ex.: «substituído por um igual»). Quem reportou é avisado.
- Colaboradores veem só as ocorrências que reportaram; os moradores veem todas. Em «Hoje», o administrador e o gestor têm um cartão com as ocorrências por resolver.

# 2.2.2 — Regras da casa e acesso direto

- Regras da casa (Definições › A casa) com interruptores, alinhadas e com a explicação por baixo de cada regra.
- Instruções do acesso direto: usar o endereço IP do Home Assistant (o nome `homeassistant.local` nem sempre funciona no iPhone) e reservar o IP no router.

# 2.2.1 — App instalada no iPhone

- Com a app instalada no ecrã principal, o cabeçalho passa a começar abaixo da barra de estado (hora, rede, bateria) e, ao deslizar, o conteúdo deixa de passar por baixo dela.

# 2.2.0 — Login com email, recuperar acesso, preferências no perfil

- **Login com o email.** O nome de utilizador deixa de aparecer: as contas novas criam-se com nome, email e palavra-passe temporária, e cada pessoa entra com o seu email. Quem ainda não tem email no perfil continua a poder entrar com o utilizador antigo; convém acrescentar o email no perfil.
- **Recuperar a palavra-passe** («Esqueci-me da palavra-passe»): sem serviços externos. É enviado um código de 6 dígitos (válido 15 minutos) para a app Home Assistant do telemóvel da pessoa, se estiver ligado, e o administrador é avisado no sino para repor a palavra-passe se for preciso.
- **Perfil:** a aparência e um novo interruptor **Notificações no telemóvel** ficam logo a seguir à fotografia. Cada pessoa pode desligar as notificações no telemóvel sem depender do administrador (o sino continua a funcionar).
- Ecrã de entrada: logótipo maior e alinhado com o texto; botão «Login» com ícone.

# 2.1.9 — Acesso direto (opcional)

- Nova opção de acesso direto na rede de casa (desligada por omissão), para instalar a Casa em Dia no ecrã principal do iPhone ou do Android sem o cabeçalho do Home Assistant. Liga-se em Definições → Aplicações → Casa em Dia → Configuração → Rede (porta 3000). Ver «Instalar no ecrã principal do telemóvel» na documentação.

# 2.1.8 — Avatar com contorno

- O avatar no cabeçalho e na barra lateral passa a ter uma linha fina à volta, separada por uma pequena folga: verde-escura no modo claro e dourada no modo escuro e na barra lateral. Vê-se tanto com fotografia como só com as iniciais.

# 2.1.7 — Listas de escolha

- Todas as listas de escolha (prioridade, responsável, repetição, categoria, filtros…) passam a mostrar uma seta à direita, também no iPhone e no Android.
- A prioridade aparece só em palavras: Urgente, Importante, Normal, Sem pressa (sem «P1»–«P4»).

# 2.1.6 — Importar a substituir

- Ao importar um ficheiro de tarefas (Definições › Dados e cópias › Importar), o administrador vê o resumo do ficheiro e pode **apagar primeiro as tarefas e rotinas atuais** e, opcionalmente, as compras, os registos de horas e o histórico. Antes de apagar é guardada uma cópia de segurança «Antes de importar», para poder voltar atrás.
- O ficheiro pode trazer também pisos e divisões (`settings.floors`, `settings.rooms`, `settings.roomFloors`), que se acrescentam aos existentes.

# 2.1.5 — Ícone do separador

- O ícone no separador do browser passa a ter os cantos ligeiramente arredondados. Os ícones da app no telemóvel continuam quadrados, porque é o próprio sistema que lhes aplica a forma.

# 2.1.4 — Localização no topo

- No computador, a localização no topo deixa de repetir «Casa /» em todas as páginas. Nas páginas principais mostra só o nome (Hoje, Tarefas, Compras, Casa); nas páginas dentro de Casa mostra o caminho com ligações para voltar (ex.: Casa / Definições / Aparência).

# 2.1.3 — Interruptor de aparência

- A aparência (no perfil e em Definições › Aparência) passa a um interruptor compacto com três símbolos: automático (meio círculo), claro (sol) e escuro (lua). O modo escolhido aparece por extenso ao lado.

# 2.1.2 — Ícone do Equilíbrio da casa

- O Equilíbrio da casa passa a ter um ícone próprio (balança), distinto do de Pessoas.

# 2.1.1 — Animação de abertura

- A animação de abertura deixa de ser cortada a meio: quando aparece, corre até ao fim (símbolo, ponto dourado e nome) e só depois desvanece. Se a app abrir em menos de 0,3 s, continua a não aparecer.

# 2.1.0 — Aprovações e arrumação dos estilos

- **Moradores podem pedir para atribuir tarefas a colaboradores.** A tarefa fica por atribuir, com o pedido à vista, até um administrador ou gestor aprovar; o colaborador só a vê depois de aprovada. Quem pediu pode retirar o pedido e é avisado da decisão.
- **Aprovação do trabalho dos colaboradores (opcional).** Quando ligada, as tarefas que um colaborador conclui ficam «Por aprovar»; o administrador ou o gestor aprova (entra no histórico em nome de quem fez) ou devolve (a tarefa volta à lista do colaborador, com aviso).
- As duas regras ligam-se e desligam-se em **Definições › A casa › Regras da casa**. Ao desligar a aprovação do trabalho, as tarefas pendentes voltam à lista.
- Em «Hoje», o administrador e o gestor têm o cartão **Para aprovar**; na ficha da tarefa aparecem os botões Aprovar / Devolver / Recusar.
- Estilos arrumados (`tidy_css.py`): 368 declarações que nunca chegavam a ser aplicadas foram retiradas e as cores e medidas passaram para um único bloco de tokens no início do ficheiro. Verificado em 84 capturas (claro/escuro, telemóvel/computador): aspeto idêntico.

# 2.0.0 — Nova navegação, «Hoje», equipamentos e documentos

Revisão completa da organização da app, a partir da análise «atual vs proposto».

**Navegação e páginas**
- Barra com quatro destinos: **Hoje · Tarefas · + · Compras · Casa**. O que se usa menos (Calendário, Equilíbrio, Equipamentos, Finanças, Pessoas, Registo de horas, Definições) está em **Casa**, com o estado de cada secção à vista. No computador, a barra lateral mostra o mesmo.
- **Hoje** substitui o Painel: saudação com o progresso do dia, a semana numa tira de sete dias, atrasadas e para hoje (as tuas e as por atribuir, ou toda a casa), compras e os trabalhos sazonais do mês.
- **Plano do dia**: «Tenho 15 min / 30 min / 1 hora» escolhe as tarefas mais urgentes que cabem nesse tempo.
- **Tarefas** numa só página com quatro vistas: Lista, Rotinas, Calendário e Divisões. A lista está agrupada por quando (Atrasadas, Hoje, Esta semana, Mais tarde, Sem data), com filtros rápidos (Minhas, Por atribuir, Urgentes, Até 30 min). A prioridade aparece em palavras (Urgente, Importante) em vez de P1–P4; a estrela do plano semanal deu lugar ao grupo «Esta semana».
- **Estado das divisões**: percentagem «em dia» de cada divisão, calculada a partir das rotinas e das tarefas atrasadas, e a média da casa.
- **Definições** em índice: A casa, Notificações e Home Assistant, Dados e cópias, Aparência, Sobre.
- «Trabalhos realizados» passa a **Registo de horas**.

**Funções novas**
- **Criar por escrita natural**: «Trocar lâmpada amanhã @Ana #Hall !urgente 20 min». A app reconhece datas (hoje, amanhã, sexta, dia 12, 15/11, fim do mês, daqui a 3 dias), pessoas, divisões, prioridade, repetição («todas as semanas», «todas as sextas») e duração, e mostra-as como etiquetas que se podem tirar ou acrescentar. «Mais detalhes» abre o formulário completo já preenchido.
- **Equilíbrio da casa**: tempo estimado de cada pessoa na semana (feito e por fazer), sem pontos nem classificação, com sugestão de reatribuição quando há desequilíbrio.
- **Equipamentos e documentos**: caldeira, AC, eletrodomésticos, rega… com marca, modelo, garantia, técnico e documentos (PDF ou fotografia até 8 MB, guardados no servidor da casa). Trinta dias antes de cada revisão é criada a tarefa «Revisão: …» e o administrador e o gestor são avisados; concluir a tarefa marca a próxima revisão. Avisos de garantias a terminar.
- **Modo loja** nas Compras: lista em letra grande pela ordem dos corredores, com o ecrã sempre ligado.
- **Assistente de início** para instalações novas (tipo de casa, divisões e rotinas sugeridas); também disponível em Definições › A casa.
- **Sem rede**: a app abre com os últimos dados guardados no dispositivo; concluir tarefas e mexer nas compras fica em fila e é enviado quando a ligação voltar.
- **Cartão para o painel do Home Assistant** (Definições › Notificações e Home Assistant) e dois sensores novos: `sensor.casa_em_dia_hoje` e `sensor.casa_em_dia_estado_da_casa`.

**Correções**
- Ler as Finanças já não altera a revisão dos dados (antes, abrir as Finanças fazia todos os dispositivos recarregar).
- Texto secundário com mais contraste (acessibilidade AA).
- A página mantém a posição ao atualizar com alterações de outras pessoas.

# 1.8.4 — Ícone na barra lateral

- Ícone da app na barra lateral do Home Assistant passa a `mdi:home-variant-outline`.

# 1.8.3 — Histórico de notificações

- «Limpar» no sino passa a tirar as notificações do sino sem as apagar. No fundo do sino, «Ver todas» abre a página com as notificações dos últimos 30 dias (incluindo as limpas), agrupadas por dia. As notificações apagam-se sozinhas ao fim de 30 dias.

# 1.8.2 — Avisos e telefone

- Avisos flutuantes («Produto adicionado», «Tarefa concluída»…): no telemóvel aparecem acima da barra de navegação, com folga em relação ao botão «+», e com fundo claro para não se confundirem com a barra.
- Telefone com indicativo do país numa lista com bandeiras (Portugal +351 por omissão), no perfil e na edição de pessoas.

# 1.8.1 — Correção

- Notificações no telemóvel: passam a abrir a Casa em Dia pelo mesmo endereço da entrada na barra lateral do Home Assistant (o endereço anterior podia mostrar «You're disconnected»).

# 1.8.0 — Notificações, perfil completo, modo escuro e animações

- Sino de notificações junto ao avatar, com contador: tarefa atribuída a ti, tarefa que criaste concluída por outra pessoa, «é a tua vez» nas rotações, aniversários (no dia e na véspera), tarefas para hoje e atrasadas (uma vez por dia) e calendário da casa no início de cada mês. Tocar abre a tarefa ou a página; «Marcar todas como lidas» e «Limpar». As tarefas privadas nunca geram avisos para outras pessoas.
- Perfil: nome de utilizador (para entrar) pode ser alterado, data de nascimento, email e telefone. Contactos visíveis só para o próprio, administrador e gestores; os restantes veem apenas o dia e o mês do aniversário. Colaboradores não veem aniversários.
- Calendário passa a vista de mês: tarefas com data (atrasadas a vermelho), próximas ocorrências das rotinas, aniversários e feriados (nacionais, incluindo os móveis, São João no Porto, Carnaval e vésperas de Natal e de Ano Novo), calculados na app. Filtros «Tudo», «Só eu» e por pessoa; tipos de evento ligáveis. Tocar num dia mostra a lista e permite criar uma tarefa nesse dia. Os trabalhos sazonais passam a «Sugestões» do mês, por baixo. Colaboradores veem o calendário com as suas tarefas e os feriados.
- Pessoas: o administrador pode editar fotografia, nome, utilizador, nascimento e contactos de qualquer pessoa; os cartões mostram aniversário, telefone e email (para quem os pode ver).

- Modo escuro: no perfil, «Aparência» com Automático (segue o telemóvel/computador), Claro ou Escuro. A escolha fica guardada em cada dispositivo. As cores escuras são geradas a partir do `style.css` por `build_dark.py` (voltar a correr depois de mudar estilos).
- Perfil num só formulário: fotografia, nome e (opcional) nova palavra-passe, com um único «Cancelar / Guardar». A fotografia escolhida só é gravada ao guardar. Mudar a palavra-passe já não obriga a voltar a entrar.

- Abertura da app: o símbolo da casa desenha-se num só traço e o ponto dourado acende-se. Só aparece se o arranque demorar mais de 0,3 s.
- Páginas a carregar (Finanças, cópias de segurança, Home Assistant, fotografias a enviar): esqueletos com brilho em vez de «A carregar…». Abrir as Finanças já não espera pelos dados para mudar de página.
- Botões a guardar: três pontos dourados e botão bloqueado até terminar (evita toques duplos).
- Linha dourada no topo enquanto a app vai buscar dados em segundo plano.
- Com «reduzir movimento» ativo no telemóvel, as animações ficam paradas.
- Aviso «Tarefa concluída!»: o botão de fechar (×) estava invisível (círculo branco); passa a ver-se e o aviso desaparece sozinho ao fim de 10 segundos.
- Tarefas: «Limpar» passa a «Limpar filtros», para não se confundir com «Limpar concluídas».
# 1.7.2 — Correção

- Notificações no telemóvel: tocar abria um endereço temporário do Home Assistant que dava erro. Passam a abrir a app Casa em Dia no painel do Home Assistant.


# 1.7.1 — Correções

- Fotografia do perfil e fotografias das tarefas: a janela de recorte/redimensionamento não abria na app instalada (a política de segurança bloqueava a pré-visualização da imagem escolhida). Corrigido.
- Tarefas → Concluídas: novo botão «Limpar concluídas» (administrador), com confirmação. Apaga só as tarefas pontuais concluídas; as rotinas e o histórico de conclusões mantêm-se.

# 1.7.0 — Fiabilidade, calendário da casa, Finanças simplificadas e Home Assistant

**Fiabilidade**
- Cópias de segurança automáticas: uma por dia (ficam 14) e outra antes de cada atualização de versão, em `/data/backups`. Em Definições, o administrador cria, descarrega, carrega e restaura cópias; antes de restaurar, o estado atual é guardado.
- Atualização automática entre pessoas: as alterações das outras pessoas aparecem em poucos segundos. Se estiveres a escrever ou com uma janela aberta, a app avisa e espera.

**Novas funcionalidades**
- Calendário da casa: 23 trabalhos sazonais (jardim, terraço, alpendre, manutenção), editáveis, com «Criar tarefa» para o mês. O Painel mostra os do mês atual.
- Compras rápidas: escrever «2 leite, 0,5 kg queijo, detergente» acrescenta vários produtos com quantidade, unidade e categoria automática; compras habituais com um toque; «Limpar comprados».
- Unidades nos produtos (un, kg, g, L, ml, pacote, embalagem, garrafa, lata, caixa, saco, frasco, rolo, dúzia, molho). Tocar na quantidade abre a edição (quantidade com − e +, unidade, nome, categoria, notas); qualquer pessoa pode acertar a quantidade e a unidade.
- Rotinas com rotação entre pessoas, por ordem definida (setas ou arrastar): a 1.ª fica responsável agora e, ao marcar como feita, passa à seguinte. Novas repetições trimestral e anual.
- Fotografias nas tarefas (até 8, antes/depois), com a mesma privacidade da tarefa.

**Finanças (reformuladas)**
- Só para administrador e gestor; moradores e colaboradores deixam de as ver.
- Resumo, Despesas (só as grandes: obras, mobiliário, equipamentos…), Despesas fixas lançadas automaticamente todos os meses, e Património (contas, depósitos, poupança, investimentos, cofre) com total global e evolução.
- Itens do património privados («só eu») ou partilhados; orçamento anual da casa; objetivos de poupança ligados ao património.
- As contas da versão anterior passam automaticamente a itens do património, com o saldo calculado.

**Home Assistant (opcional, desligado por omissão)**
- Notificações para a app de cada pessoa (tarefa atribuída, resumo diário).
- Sensores `sensor.casa_em_dia_*` e criação de tarefas/compras a partir de automações, com token próprio.

**Interface**
- Janelas flutuantes: o conteúdo desliza dentro da janela e o cabeçalho, com o título e o ×, fica fixo, por isso dá sempre para fechar. Tocar fora da janela também fecha (pede confirmação se já houver alterações escritas).
- Secções que abrem e fecham (detalhes da tarefa, permissões, listas recolhidas) usam o mesmo sinal + / −.
- A rotação só aparece nas rotinas; as fotografias só depois de a tarefa ser guardada.

**Técnico**
- Lógica das finanças e calendário partilhada entre servidor e demonstração (`public/finance-core.js`, `public/seasonal-defaults.js`); funcionalidades novas da interface em `public/features.js` e `public/finance-ui.js`.
- Novos testes `test-1.7.js`; `test-finance.js` reescrito.
- Ferramenta `scripts/publicar.sh` para o repositório público de distribuição (ver `documentacao/DISTRIBUICAO_PRIVADA.md`).

# 1.6.0 — Revisão de usabilidade e interface

- Ícones revistos: Painel (casa), Tarefas (lista com pontos), Rotinas (repetição), Compras (carrinho), Trabalhos (caixa de ferramentas); ações Adicionar, Concluir, Editar, Pesquisar, Exportar, Abrir e Prioritárias com novos desenhos. O menu «+» usa os mesmos ícones da navegação.
- Tarefas atrasadas destacadas a vermelho na lista e no painel.
- Datas legíveis em português (ex.: «28 out») nos trabalhos, movimentos e orçamentos; meses por extenso.
- Painel mais curto: removida a secção «Por onde começar?», que repetia as tarefas do topo.
- Rotinas com filtros recolhidos (como em Tarefas) e cartões mais compactos.
- Pessoas: nome, perfil e ações sem texto cortado em desktop e telemóvel.
- Compras: formulário compacto no telemóvel e quantidade destacada em cada produto.
- Botão «+» de criação rápida também disponível no desktop.
- Logótipo no ecrã de entrada do telemóvel.
- Logótipo clicável: regressa ao Painel (telemóvel e computador).
- Ilustrações das divisões (estilo editorial) escolhidas pela divisão e não pela tarefa: novas cenas para Sala, Alpendre (zona pavimentada com mesa de jantar, sofá lounge e guarda-sol), Hall de entrada, Corredor, Quarto Nascente, Quarto Poente, Quarto Principal, WC com duche, Terraço e Garagem.
- Pisos: em Definições, lista de pisos e piso de cada divisão. O Painel ordena as divisões por piso e mostra o piso em cada cartão; os filtros agrupam as divisões por piso. Nomes como «Corredor (Piso 0)» aparecem só como «Corredor» dentro do piso.
- Nova navegação no telemóvel: Painel, Tarefas, «+» central, Compras e «Mais» (Rotinas, Pessoas, Trabalhos, Finanças, Definições e Perfil). O «+» deixa de flutuar por cima das listas.
- Perfil numa janela flutuante com botão de fechar (botão no canto superior direito, que mostra a fotografia quando existe; no computador, também o cartão da barra lateral): fotografia, nome, palavra-passe e terminar sessão.
- Ecrã de entrada no telemóvel com faixa verde, logótipo e mensagem; formulário em cartão por baixo.
- Janelas no telemóvel (perfil, formulários) em cartão flutuante com margem em volta, como o menu do «+»; cabeçalho com o X sempre visível ao percorrer.
- Confirmações curtas (eliminar tarefa, desativar conta, mudar perfil, importar, repor demonstração) numa janela centrada própria, em vez do aviso do browser.
- Fotografia de perfil com janela de recorte: arrastar para posicionar e aproximar com o controlo ou com dois dedos, antes de guardar.
- Segurança: alterar a própria palavra-passe passa a exigir a palavra-passe atual.
- Contas desativáveis: o administrador desativa ou reativa uma pessoa (dois toques para confirmar). A conta deixa de entrar e as sessões terminam. As tarefas por concluir ficam por atribuir e voltam à pessoa se a conta for reativada (exceto as que entretanto foram atribuídas a outra pessoa). O histórico mantém-se.
- Palavra-passe temporária: contas criadas ou repostas pelo administrador obrigam a escolher uma nova palavra-passe na primeira entrada.
- Tarefas privadas passam a ser visíveis apenas para quem as criou, incluindo para o administrador (lista, exportação e histórico).
- Pessoas: tabela «O que cada perfil pode fazer».
- Colaboradores com dias de acesso (ex.: terças e sextas); fora desses dias não conseguem entrar.
- Trabalhos: resumo mensal de horas por pessoa.
- Puxar para atualizar no telemóvel («Puxar para atualizar» → «Largar para atualizar» → «A atualizar…»), em vez do botão no canto superior direito.
- Os formulários rápidos já não abrem o seletor de data automaticamente.
- Letra Instrument Sans incluída na aplicação: sem pedidos ao Google e com aspeto correto mesmo sem Internet.
- Acessibilidade: rótulos nos campos de compras, foco visível no botão «+» e na navegação.
- Marca afinada: cores unificadas (verde #17261E, branco #F8F7F2, dourado #C9A568) nos logótipos, ícones e superfícies escuras da interface; espaço entre «CASA» e «EM DIA»; símbolo reforçado e simplificado para tamanhos pequenos.
- Ícone da app em quadrado cheio: deixa de aparecer um rebordo escuro nos cantos no ecrã inicial do iPhone.
- Imagens da ficha do add-on no Home Assistant atualizadas (ícone e logótipo com nome).
- Sem migração de dados. Criar cópia de segurança do add-on antes da atualização.

# 1.5.1 — Navegação móvel, criação rápida e logótipo vetorial

- Logótipo horizontal em SVG no cabeçalho móvel e no ecrã de login, em vez de lettering recriado em HTML/CSS.
- Barra inferior móvel encostada ao fundo do ecrã, com deslizamento horizontal preservado, espaçamentos uniformes e área segura do iPhone.
- Botão flutuante "+" com menu de criação rápida: tarefa, rotina, produto de compras, trabalho realizado e movimento financeiro (apenas para perfis autorizados).
- Gradientes suaves e microinterações CSS, com respeito por `prefers-reduced-motion`.
- Versão e cache do service worker atualizados.
- Corrigido: um endereço com codificação inválida (ex.: `/%E0%A4%A`) terminava o servidor.
- Datas de prazo e de trabalhos validadas como datas reais; manifesto PWA servido com o tipo correto.
- Login: limite de 8 tentativas falhadas por utilizador em 10 minutos e verificação em tempo constante.
- Paragem limpa do add-on (SIGTERM) e mensagem clara se `casa.json` estiver danificado, sem o sobrescrever.
- CSS da navegação móvel consolidado num único bloco; removidas regras de componentes já inexistentes (78 KB → 61 KB), sem alterações visuais.
- Repositório limpo: documentação atualizada em `documentacao/`, ficheiros e workflows obsoletos removidos, `.gitignore` para dados privados.
- Sem migração de dados. Criar cópia de segurança do add-on antes da atualização.

# 1.5.0 — Experiência integrada e nova identidade visual

- Dashboard com ações prioritárias, atribuídas e próximas do prazo.
- Formulário de tarefa simplificado com mais opções recolhíveis.
- Filtros de tarefas disponíveis a pedido, com limpeza rápida.
- Compras agrupadas por categoria e opção de visualizar apenas pendentes.
- Rotinas ordenadas por próxima ocorrência e resumo das vencidas.
- Ao concluir tarefa pontual, atalho para registar o trabalho realizado.
- Finanças com seleção do mês para consulta do resumo.
- Nova identidade minimalista integrada: logótipo vetorial horizontal, versões clara/escura e ícones PWA/HA.
- Sem migração de dados. Criar cópia de segurança do add-on antes da atualização.

# 1.3.4 — Correção de navegação e formulários no iPhone

- Corrige a direção vertical herdada que mostrava apenas um botão na navegação.
- Define largura fixa dos destinos e deslocamento horizontal dentro da barra.
- Substitui a aparência de foco azul por um foco dourado discreto, mantendo acessibilidade.
- Corrige estilo dos campos de pesquisa e dos formulários sem alterar dados.

# 1.3.3 — Navegação e formulários redesenhados

- Barra inferior deslizável para aceder a todas as funções sem menu Mais.
- Gestão individual de divisões e categorias, com edição, adição e remoção em lista.
- Corrigidos espaçamentos no painel, filtros, contornos de foco, formulários e alinhamentos.
- «Explorar espaços» é agora uma ação que abre a lista de tarefas.
- Dados existentes preservados; sem alteração da base de dados.

# 1.3.2 — Revisão visual e navegação móvel

- Nova navegação expansível na barra inferior preta, sem painel separado.
- A expansão mantém-se entre páginas para evitar cliques repetidos.
- Melhorias de legibilidade, foco, formulários e largura móvel.
- Sem alterações às tarefas e dados guardados.

# 1.3.1 — Ícone e logótipo no Home Assistant

- Usar `mdi:home-outline` na barra lateral do Home Assistant, em substituição de `mdi:home-check`, que não está disponível na coleção de ícones utilizada.
- Adicionar o logótipo da aplicação à página de detalhes no Home Assistant, com o símbolo visual já existente.
- Sem alterações à base de dados ou às funcionalidades da aplicação.

# 1.3.0 — Finanças domésticas

- Primeiro módulo de contas e movimentos em cêntimos, resumo mensal, orçamento e objetivos via API.
- Acesso financeiro negado a colaboradores e contas filtradas no servidor.
- Experimental: não instalar em produção.

# 1.2.0 — Trabalho em desenvolvimento

- Perfis de administrador, gestor, morador e colaborador com controlo de acesso no servidor.
- Tarefas privadas, lista de compras partilhada, registo de trabalhos e auditoria básica.
- Conservação de dados anteriores. Testes e revisão de permissões ainda pendentes.

# 1.1.1 — Correção de atualização da interface

- Corrigida a apresentação de código antigo após atualizações do Home Assistant, causada pela cache do service worker.
- Ficheiros JavaScript e CSS passam a ser revalidados, com versão no URL dos recursos.
- Mantidos dados e configuração persistentes em `/data` sem alterações de esquema.

# 1.1.0 — Candidata a lançamento

- Sugestões automáticas de divisão, prioridade e duração na criação de tarefas.
- Gestão de divisões e categorias nas definições.
- Subtarefas, objetivos semanais, tempos estimados e filtro «Tenho 15 minutos».
- Versão experimental: requer testes funcionais e revisão antes de ser lançada.

# Histórico de versões

## 1.0.1 — Preparação da instalação
- Acesso apenas via Ingress do Home Assistant; removida a porta 3037 publicada.
- Mantém os dados em `/data/casa.json`, separados do código.
- Sem alterações ao formato da base de dados da versão 1.0.0.

## 1.0.0 — 28-10-2026

- Primeira versão publicada para Home Assistant Green, com identidade visual editorial e Instrument Sans.
- Tarefas, rotinas, prioridades, divisões, responsáveis, estados e datas.
- Contas individuais, exportação JSON e **importação inicial privada** de tarefas.
- Persistência em `/data`, Ingress e acesso de rede local opcional.
