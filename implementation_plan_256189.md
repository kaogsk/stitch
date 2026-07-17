# FutGrind -- Game Design Document v4

## Visao Geral

**FutGrind** e um jogo idle de navegador inspirado em Poke Idle e FIFA Ultimate Team. O jogador coleciona cartas de jogadores de futebol reais atraves de packs com RNG pesado, monta composicoes estrategicas em formato 5v5, e farma gold/XP em rotas PvE automaticas contra times reais. O jogo farma recursos mesmo offline, e a experiencia central e a **montagem do melhor setup** -- o jogador volta para abrir packs, ajustar a escalacao, negociar no marketplace, e assistir resultados de partidas.

**Dominio**: futgrind.com
**Publico-alvo**: Jogadores brasileiros fas de futebol, publico RMT, jogadores de idle games
**Plataforma**: Navegador web (desktop e mobile responsivo)
**Modelo**: Free-to-play com VIP + Battle Pass + Diamantes (premium currency)

> REGRA ABSOLUTA: Nenhum emoji no projeto. Todo icone sera sprite/SVG customizado.
> O jogo NUNCA deve ter "cara de IA". Linguagem natural, icones graficos, design proprio.

---

## Arquitetura Tecnica

### Stack

| Camada | Tecnologia | Justificativa |
|--------|-----------|---------------|
| Frontend | HTML + CSS + JavaScript (vanilla) | Leve, sem dependencias |
| Backend | Supabase (PostgreSQL + Auth + Edge Functions + Realtime) | Escala automatica |
| Hosting | Cloudflare Pages | CDN global, deploy gratis |
| Realtime | Supabase Realtime (WebSocket) | Chat global, marketplace |
| Assets | Cloudflare R2 | Sprites, imagens de cartas |
| Cron Jobs | Supabase pg_cron | Processamento offline, rotas |

### Seguranca -- PRIORIDADE MAXIMA

**Toda logica de RNG, abertura de packs, batalhas, drops, economia e progressao DEVE rodar server-side (Edge Functions).** O cliente e apenas um renderizador.

Medidas de seguranca obrigatorias:
- **Rate limiting** em todos os endpoints (max X requests por minuto por usuario)
- **Validacao server-side** de todas as acoes (nao confiar no cliente)
- **Anti-tamper**: Verificar consistencia de inventario, gold e diamantes a cada acao
- **Anti-bot**: Cloudflare Turnstile invisivel no login/registro + desafio comportamental (ver abaixo). NAO usar captcha na abertura de packs -- friccao no momento de dopamina mata a experiencia
- **Audit log**: Registrar toda transacao de gold/diamantes/jogadores para investigacao
- **Limites de economia**: Caps de gold por hora, limites de transacoes por dia
- **Encriptacao**: Toda comunicacao via HTTPS, tokens JWT com expiracao curta
- **Isolamento de dados**: Row Level Security (RLS) no Supabase -- jogador so acessa seus proprios dados

#### RNG Auditavel (commit-reveal) -- CRITICO

"RNG server-side" nao basta. Se houver disputa ("o jogo me roubou"), sem prova nao ha defesa.

- Cada abertura de pack usa um `server_seed` gerado no servidor
- O servidor publica `hash(server_seed)` ANTES da abertura (armazenado em `pack_openings.server_seed_hash`)
- Apos a abertura, o seed e revelado -- jogador (ou auditor) pode verificar que o resultado nao foi manipulado
- Custo: 1 coluna extra + funcao de hash. Enorme valor de confianca para o publico RMT

#### Idempotencia de Transacoes -- CRITICO

Evita double-spend por replay (jogador envia 2x a mesma request em rede lenta, ou exploit deliberado).

- `idempotency_key` (UUID gerado pelo cliente) em TODA mutacao de economia (comprar pack, abrir pack, listar no marketplace)
- Constraint UNIQUE no banco; Edge Function retorna resultado cacheado se a key repetir

#### Transacoes Atomicas de Economia

- Toda operacao gold/diamante/carta em UMA unica transacao PostgreSQL com `SELECT ... FOR UPDATE` no saldo
- NUNCA ler saldo -> validar -> escrever em passos separados (race condition classica)
- Saldo com uma unica fonte de verdade (tabela `wallets`); audit log e derivacao, nunca fonte

#### Deteccao Comportamental de Bots

Turnstile so no auth. Desafio adicional apenas quando heuristica detectar comportamento de bot:
- Aberturas de pack em intervalos constantes
- Ausencia de eventos de mouse/touch
- Sessoes 24/7 sem pausas

#### Anti-Multi-Conta (importante por causa do RMT)

RMT + marketplace P2P = incentivo enorme para farms de contas transferindo gold para conta principal via vendas superfaturadas.

- Fingerprint de dispositivo + IP no registro; limite de contas por fingerprint
- **Preco minimo/maximo por tier no marketplace** -- impede vender Comum por 500k gold (lavagem de gold entre contas)
- Alerta automatico no audit log: transacoes repetidas entre as mesmas 2 contas

#### O que NAO adicionar agora (evitar over-engineering)

WAF dedicado, SIEM, deteccao de fraude por ML, KYC -- desnecessario pre-tracao. Cloudflare Pages ja da protecao DDoS basica. Reavaliar na Fase 3 (quando entrar dinheiro real via gateway).

### Escalabilidade

| Cenario | Plano Supabase | Custo/mes |
|---------|---------------|-----------|
| 0-500 simultaneos | Free | $0 |
| 500-5.000 | Pro | $25 |
| 5.000-20.000 | Pro + Add-ons | $75-150 |
| 20.000+ | Team/Enterprise ou self-hosted | $300+ |

Otimizacoes desde o inicio: PgBouncer (connection pooling), cache client-side, Edge Functions serverless, batch processing para rotas, Realtime seletivo (so chat e marketplace).

---

## Sistema de Cartas -- Dupla Raridade

Cada carta tem **duas dimensoes de raridade independentes**: TIER (qual jogador) e QUALIDADE (quao boa e a carta).

### Dimensao 1: TIER

| Tier | Cor | Drop Rate | OVR Base Range |
|------|-----|-----------|----------------|
| Comum | Cinza | 60% | 20-50 |
| Incomum | Verde | 25% | 35-60 |
| Raro | Azul | 10% | 50-72 |
| Epico | Roxo | 4% | 65-82 |
| Lendario | Dourado | 0.9% | 78-94 |
| Icone | Arco-iris | 0.1% | 88-99 |

> OVR base ranges ajustados para que jogadores de packs iniciais (comuns) tenham OVR baixo (~20-50), criando a curva de progressao desejada.

### Dimensao 2: QUALIDADE

| Qualidade | Visual | Drop Rate | Boost nos Stats |
|-----------|--------|-----------|----------------|
| Normal | Sem efeito | 85% | Stats base (0%) |
| Bronze | Brilho sutil bronze | 10% | +15% todos stats |
| Prata | Brilho prateado | 3.5% | +25% todos stats |
| Ouro | Brilho dourado intenso | 1.3% | +40% todos stats |
| Brilhante | Animacao holografica + particulas | 0.1% | +60% todos stats |

**NAO existe limite de OVR.** Um Pele Icone Brilhante pode passar de 150+.

Quando alguem tira um Brilhante, o jogo inteiro e notificado:
"[BRILHANTE] xNeyFan acabou de tirar um Neymar Brilhante (OVR 141)!"
-- Notificacao com efeito visual na tela de todos os jogadores online, brilho na tela do dono, nome destacado no chat global.

### Probabilidades Combinadas

| Combinacao | Chance por carta |
|------------|-----------------|
| Comum Normal | 51% |
| Raro Normal | 8.5% |
| Epico Bronze | 0.4% |
| Lendario Prata | 0.0315% |
| Icone Ouro | 0.0013% |
| Icone Brilhante | 0.0001% (1 em 1.000.000) |

### Atributos (6 Stats)

| Stat | Descricao | Range Base |
|------|-----------|------------|
| Velocidade (SPD) | Rapidez em campo | 1-99 |
| Chute (SHO) | Finalizacao | 1-99 |
| Passe (PAS) | Precisao de passes | 1-99 |
| Drible (DRI) | Habilidade e controle | 1-99 |
| Defesa (DEF) | Desarme e marcacao | 1-99 |
| Fisico (PHY) | Forca e resistencia | 1-99 |

OVR = Media ponderada por posicao.

### Stats RNG -- Sistema de IVs (cada carta e UNICA)

Assim como os IVs de Pokemon, cada carta tem stats **rolados individualmente** com variacao de +/-15% sobre a base real do jogador. Isso significa que:

- **Dois Neymars NUNCA serao iguais** -- um pode vir com Drible 97 e outro com Drible 82
- Um Neymar "Normal" com rolls perfeitos pode valer MAIS no mercado que um Neymar Bronze com rolls ruins
- O OVR final varia significativamente: um Neymar pode sair OVR 74 ou OVR 86 dependendo dos rolls
- Isso cria mais profundidade no marketplace: jogadores buscam nao so o nome, mas os STATS especificos

```
Exemplo -- Neymar (base: SPD 90, SHO 85, PAS 80, DRI 95, DEF 30, PHY 60)

Roll ruim:    SPD 77, SHO 73, PAS 69, DRI 81, DEF 26, PHY 51 --> OVR 68
Roll medio:   SPD 88, SHO 83, PAS 78, DRI 93, DEF 29, PHY 58 --> OVR 80
Roll perfeito: SPD 99, SHO 97, PAS 92, DRI 99, DEF 34, PHY 69 --> OVR 88

Neymar Brilhante roll perfeito: todos stats x1.6
                SPD 158, SHO 155, PAS 147, DRI 158, DEF 54, PHY 110 --> OVR 141
```

> Imagine o chat: "Cara, meu Neymar saiu com 99 de drible e 99 de speed, alguem quer comprar? Oferta a partir de 50k gold"
> A chance de ter 2 Peles identicos e praticamente ZERO. Cada carta e unica.

---

## Sistema de Packs

### Nomes e Precos (TUDO em Gold)

| Pack | Preco | Jogadores | OVR Limite | Descricao |
|------|-------|-----------|------------|-----------|
| **Pelada** | 500 Gold | 3 | Max 45 | O basico. Jogadores de varzea, os primeiros passos. |
| **Peneira** | 2.500 Gold | 3 | Max 58 | Chance de achar alguem promissor no meio da base. |
| **Convocacao** | 10.000 Gold | 3 | Max 72 | Jogadores de nivel profissional. Chance de Raro. |
| **Craque** | 40.000 Gold | 3 | Max 88 | Os melhores em campo. Chance de Epico. |
| **Ballon d'Or** | 150.000 Gold | 3 | Max 99 | O sonho. Garantido 1 Raro+. Chance de tudo. |
| **Cartola I** | 3.000 Gold | 3 | 0-99 | Pode vir qualquer coisa. Chances base normais. |
| **Cartola II** | 12.000 Gold | 3 | 0-99 | Chances levemente melhores pra Raros+. |
| **Cartola III** | 50.000 Gold | 3 | 0-99 | Chances melhores pra Epicos+. Ainda muito dificil. |
| **Cartola Suprema** | 180.000 Gold | 3 | 0-99 | A melhor chance do jogo. Icone ainda e 1.5%. |

"Cartola" = puxar do chapeu, sorte, magica. Cria a fantasia de "vou tentar a sorte".

### Como escolher seu pack -- O DILEMA

Ao clicar em qualquer pack, o jogo mostra as **porcentagens de drop detalhadas** antes da compra. O jogador analisa e decide.

Exemplo do dilema mais importante do jogo:

| | Ballon d'Or (150k) | Cartola Suprema (180k) |
|-|--------------------|-----------------------|
| Jogadores | 3 | 3 |
| OVR Limite | Max 99 | 0-99 (sem limite) |
| Garantia | 1 Raro+ garantido | Nenhuma garantia |
| Chance Epico | ~4% por carta | **20% por carta** |
| Chance Lendario | ~0.9% por carta | **10% por carta** |
| Chance Icone | ~0.1% por carta | **1.5% por carta** |
| Risco | Baixo (garantia) | Alto (pode vir 3 comuns) |

> O Ballon d'Or e seguro: voce GARANTE pelo menos 1 Raro. A Cartola Suprema e o "cassino": chances MUITO melhores de algo epico, mas pode vir lixo. Essa duvida e o que faz o jogador gastar tempo pensando e voltar pro jogo.

### Drop Rates por Pack Cartola

| Tier | Cartola I | Cartola II | Cartola III | Cartola Suprema |
|------|-----------|------------|-------------|-----------------|
| Comum | 65% | 50% | 30% | 15% |
| Incomum | 22% | 28% | 30% | 25% |
| Raro | 9% | 14% | 22% | 28% |
| Epico | 3% | 6% | 12% | 20% |
| Lendario | 0.8% | 1.5% | 5% | 10% |
| Icone | 0.08% | 0.2% | 0.5% | 1.5% |

### Experiencia de Abertura de Packs -- EXPERIENCIA DE CASSINO

A abertura de packs e o momento mais importante do jogo. Tem que ser **imersiva, emocional e viciante**.

**Fluxo de abertura:**
1. Jogador seleciona o pack na tela de packs
2. Pack aparece na tela com visual tematico (envelope lacrado com selo do tipo)
3. Jogador "corta" o pack arrastando o dedo/mouse (sensacao tatil)
4. As cartas caem na mesa **viradas de costas** (so ve a borda da cor do tier)
5. Jogador **escolhe qual carta virar primeiro** (clica em cada uma na ordem que quiser)
6. Ao clicar, a carta gira com animacao e revela o jogador + stats + qualidade
7. Se vier Brilhante: tela inteira brilha, efeito de particulas douradas, som especial
8. Se vier Icone: efeito de raios, tela treme, animacao epica
9. Se vier Icone Brilhante: TUDO acima + notificacao global pra todo o servidor

### Sistema Psicologico de Abertura

Principio central: **reforco intermitente de razao variavel** (o mesmo do caca-niquel) -- a recompensa imprevisivel e o que vicia, nao a recompensa em si. Cada mecanica abaixo lista o gatilho psicologico que explora.

**Base (mecanicas fundamentais):**
- O jogador ESCOLHE a ordem de revelacao -- cria ilusao de controle ("vou abrir o da direita primeiro, sempre vem melhor")
- Borda da carta de costas mostra a COR do tier (cinza, verde, azul, roxo, dourado, arco-iris) -- gera antecipacao antes de virar
- Animacao de giro e lenta (0.8s) -- tensao
- Sons: rasgar pack, carta batendo na mesa, revelacao com pitch crescente conforme OVR
- Se tiver algo raro+: efeitos luminosos de fundo antes mesmo de virar (o jogador sente que "tem algo bom ali")

**Near-miss engineering (o "quase"):**
- Quando o pack contem 3 comuns, ~15% das vezes a ULTIMA carta ganha aura visual de "raro chegando" (brilho azul fraco) antes de revelar comum
- Gatilho: near-miss ativa o mesmo circuito de recompensa que a vitoria (efeito documentado em slots). O jogador sente "quase veio" -> abre outro
- REGRA: o efeito nunca mente sobre a carta em si -- a borda do tier continua correta. A aura e ambiente, nao informacao falsa de drop

**Pity system VISIVEL (nao oculto):**
- Contador publico: "Garantia: Epico ou melhor em no maximo 40 packs" com barra de progresso visivel na tela de packs
- Gatilho: **loss aversion + goal gradient** -- quanto mais perto da garantia, mais o jogador sente que "desperdica progresso" se parar. A barra enchendo acelera compras no fim do ciclo
- Visivel e deliberado: mais eficaz (o jogador VE o objetivo se aproximando) e compliance-friendly (Genshin/Hoyoverse usam exatamente isso)

**Revelacao em duas etapas na carta boa:**
- Cartas Raro+ nao reveladas de uma vez: primeiro vira mostrando SO o tier + posicao (ex: "EPICO -- Atacante"), pausa de 1.2s, depois desce o nome/foto/stats
- Gatilho: estende o pico de antecipacao (dopamina e maior na antecipacao que na recompensa). O jogador especula ("Epico atacante... sera Gabigol?") no intervalo

**Reveal dos stats com "rolagem":**
- Como cada carta tem IVs, os stats aparecem rolando (slot machine numerico) e travando um a um: SPD... 88! SHO... 91!
- Se um stat travar acima da base do jogador: flash verde + som agudo. Roll perfeito (top 5%) = selo "ROLL PERFEITO" na carta
- Gatilho: transforma UMA recompensa (a carta) em SETE micro-eventos de RNG (carta + 6 stats). Multiplica os momentos de tensao por pack sem custar nada de economia

**Saciamento pos-abertura (o "afterglow"):**
- Apos revelar tudo, tela de resumo: cartas lado a lado, delta de OVR do time ("Seu time pode subir para 47 OVR -- escalar agora?"), valor estimado de mercado das cartas
- Gatilho: fecha o loop com **senso de ganho concreto** mesmo em packs medianos -- o jogador nunca sai da abertura sentindo "nao ganhei nada". Botao "escalar agora" converte a dopamina em acao de retencao (mexer no time) em vez de churn
- Se o pack foi ruim de verdade: mostrar progresso do pity ("+3 no contador de garantia") como consolacao. Perda vira progresso

**Streaks e o "mais um":**
- "Pack do dia": 1 Pack Pelada gratis diario, com streak -- 7 dias seguidos = 1 Cartola I
- Streak quebra se faltar, com 1 "protecao de streak" compravel com GOLD (nao diamante -- nao ser predatorio com dinheiro real)
- Gatilho: **aversao a perda do streak** > atracao da recompensa. E o mecanismo do Duolingo/Snapchat

**Notificacoes sociais como isca:**
- Broadcast expandido: alem de Brilhantes, anunciar Lendarios+ e rolls perfeitos de Epico+ no chat global
- Frequencia maior de "fulano tirou X" = prova social constante de que "esta dropando"
- Gatilho: **disponibilidade heuristica** -- o jogador ve outros ganhando e superestima a propria chance. Todo anuncio tem botao "Abrir packs" inline

**Ritmo para veteranos:**
- Se todas as cartas forem comuns: animacao simples e rapida (nao gastar tempo do jogador), EXCETO quando near-miss ativo
- Botao "Revelar tudo" aparece a partir do 20o pack aberto na conta -- veteranos abrindo em massa nao podem ser punidos com lentidao (frustracao > tensao nesse caso). A animacao lenta e para o pack marginal, nao para o bulk

### Salvaguardas e Compliance

Loot boxes com psicologia agressiva estao sob debate regulatorio no Brasil. Salvaguardas obrigatorias:

- **Verificacao de idade**: autodeclaracao 18+ no registro (MVP); reavaliar verificacao forte quando entrar pagamento real
- **Drop rates publicos e exatos**: mostrados antes de toda compra (ja e o design). Principal exigencia regulatoria global (China, Apple/Google) e provavelmente da regulacao BR
- **Recibo de abertura**: historico de packs abertos com resultados acessivel ao jogador (tambem serve ao commit-reveal do RNG)
- **Sem near-miss mentiroso**: efeitos de antecipacao NUNCA contradizem a informacao real (borda do tier sempre verdadeira)
- **Sem compra direta de packs com dinheiro real**: packs so com gold (ja e o design) -- manter como pilar, e a melhor defesa legal ("gold e farmavel, dinheiro so compra conveniencia")
- **Limite de gasto diario opcional** (self-set): custo baixo de implementar, forte sinal de boa-fe regulatoria

---

## Onboarding -- RAPIDO E DIRETO

A pessoa tem que viciar nos primeiros 2 minutos. Zero tutoriais forcados.

**Fluxo:**
1. Tela de login (Google ou Email) -- limpa, sem distracao
2. Escolhe username
3. IMEDIATAMENTE recebe 2 Packs Pelada (VIP recebe 4)
4. Ja abre o primeiro pack (experiencia de cassino descrita acima) -- 3 cartas por pack
5. Apos abrir os 2 packs (6 cartas total), o jogo mostra "Monte seu time" com as cartas que tirou
6. Se faltar posicao (ex: nenhum goleiro saiu) --> auto-fill com "Reserva" (jogador generico OVR 15-20, sem nome, motivacao pra trocar rapido)
7. Time montado --> seleciona primeira rota automaticamente (sugestao: mais facil que o time aguenta)
8. Pronto. Esta jogando. A rota ja comeca a farmar.

**O time inicial tera OVR medio de ~25.** Com 6 cartas de Pack Pelada (max OVR 45, maioria comuns OVR 20-40):
- Os packs Pelada (max 45) nao dao nada absurdo
- O jogador comeca fraco e sente a evolucao
- Rapido sobe pra OVR 50 (2-3 dias), depois desacelera

---

## Sistema de Level do Treinador

XP ganha em rotas (vitorias) e eventos sobe o level do treinador. **Funcionalidades core desbloqueiam rapido** (primeiros levels). Levels altos sao para recompensas, titulos e status.

### Desbloqueios (rapidos -- jogador acessa tudo cedo)

| Level | Desbloqueia |
|-------|--------------|
| 1 | Packs, Rotas, Loja de Diamantes (VIP/compras), Marketplace |
| 3 | Sintese, Colecao de jogadores |
| 5 | Chat Global, Campeonatos (Eventos), Rankings |
| 7 | Battle Pass |

> Ate o level 7, o jogador ja tem acesso a TUDO no jogo. Isso e alcancavel em poucas horas de jogo. Ninguem fica travado esperando pra comprar VIP ou entrar num campeonato.

### Recompensas por Level (a vida toda)

| Level | XP necessario | Recompensa |
|-------|--------------|------------|
| 2 | 200 | 300 Gold |
| 3 | 500 | 500 Gold |
| 5 | 1.500 | 1.000 Gold |
| 7 | 3.000 | 1 Pack Pelada |
| 10 | 6.000 | 2.000 Gold + 1 Pack Peneira |
| 15 | 15.000 | 5.000 Gold |
| 20 | 30.000 | 1 Pack Convocacao |
| 25 | 50.000 | 10.000 Gold |
| 30 | 80.000 | 1 Pack Craque |
| 40 | 150.000 | 1 Pack Ballon d'Or |
| 50 | 250.000 | 20.000 Gold + titulo "Veterano" |
| 75 | 500.000 | 50.000 Gold + titulo "Lenda" |
| 100 | 1.000.000 | 100.000 Gold + titulo "O Mestre" |

Todos os levels intermediarios dao Gold crescente (100-5.000 por level). O jogador SEMPRE ganha algo ao subir de level.

---

## Curva de Progressao do Time

| Faixa de OVR | Tempo medio | Sensacao do jogador |
|-------------|-------------|---------------------|
| 20-35 (inicio) | Horas | "Estou evoluindo rapido!" |
| 35-50 | 2-3 dias | "Ja consigo enfrentar times legais" |
| 50-60 | ~1 semana | "Preciso de packs melhores agora" |
| 60-70 | ~3 semanas | "Que grind... mas estou chegando la" |
| 70-80 | ~2 meses | "Preciso de jogadores especificos" |
| 80-90 | ~6 meses | "Cada upgrade conta muito" |
| 90+ | Meses/anos | "Elite. Cada ponto e uma conquista" |

---

## Sintese (Fusao) com Retrocesso

Combinar **9 jogadores** do mesmo tier. Chance de sucesso, ficar no mesmo, ou **RETROCEDER** um tier.

| Receita | Sucesso (sobe) | Fica no mesmo | Retrocede |
|---------|---------------|---------------|-----------|
| 9x Comum | 80% Incomum | 20% Comum | -- (nao tem abaixo) |
| 9x Incomum | 40% Raro | 55% Incomum | 5% Comum |
| 9x Raro | 10% Epico | 55% Raro | 35% Incomum |
| 9x Epico | **0.5% Lendario** | 50% Epico | **49.5% Raro** |
| 9x Lendario | **0.05% Icone** | 50% Lendario | **49.95% Epico** |

> Pra fazer 1 Icone por sintese (na media): 9 Lendarios / 0.05% = ~18.000 Lendarios necessarios. E MAIS DIFICIL QUE GANHAR NA MEGA SENA. Icones vem principalmente de packs com MUITA sorte, ou de eventos especiais.

O jogador resultante e aleatorio dentro do tier de destino. Qualidade re-rolada normalmente.

---

## Estilos de Jogo (Sinergia)

Cada carta tem um Estilo de Jogo primario:

| Estilo | Descricao | Bonus de Time |
|--------|-----------|---------------|
| Posse | Toque de bola, controle | +PAS, +DRI |
| Contra-Ataque | Velocidade, transicoes | +SPD, +SHO |
| Pressao Alta | Marcacao intensa | +DEF, +PHY |
| Jogo Aereo | Cruzamentos, forca | +PHY, +SHO |
| Ginga | Dribles, imprevisibilidade | +DRI, +SPD |

| Jogadores mesmo estilo | Bonus |
|-----------------------|-------|
| 2/5 | +2 |
| 3/5 | +5 |
| 4/5 | +8 |
| 5/5 (FULL) | +12 + efeito visual |

### Formacoes (5v5)

| Formacao | Posicoes |
|----------|----------|
| 1-2-1-1 | GK - DEF DEF - MID - FWD |
| 1-1-2-1 | GK - DEF - MID MID - FWD |
| 1-1-1-2 | GK - DEF - MID - FWD FWD |
| 1-2-2 | GK - DEF DEF - MID FWD |
| 1-1-3 | GK - DEF - MID FWD FWD |

---

## Sistema de Rotas (PvE Idle)

O jogador seleciona uma rota (time real) e seu time enfrenta automaticamente, farmando Gold, XP e drops.

### Regras Fundamentais

- **Sem empate**: Se empatar, penaltis. Sempre vitoria ou derrota.
- **Vitoria = Gold + XP + chance de drop de itens E jogadores**
- **Derrota = NADA. Zero gold, zero XP, zero drops.**
- **Partida a cada 1-2 minutos** (todas as rotas, sem excecao)
- **Trocar de rota: a qualquer momento, sem cooldown**
- **Requisito minimo**: Time precisa de pelo menos 60% do OVR da rota
- **RNG controlado**: OVR muito maior = win rate ~90-95%. OVR similar = ~50-60%
- **OFFLINE: so farma Gold e XP. ZERO drops (itens e jogadores). Drops so com o jogo aberto.**
- Limite de acumulo offline: 6 horas (Free) / 12 horas (VIP)

### Tabela de Rotas (45+ rotas, exemplos por faixa)

**Varzea e Amador (OVR 20-45) -- 11 rotas**

| Rota | OVR | Gold/vitoria | XP/vitoria |
|------|-----|-------------|-----------|
| Varzea do Bairro | 20 | 80 | 15 |
| Peladeiros FC | 23 | 95 | 18 |
| Amigos do Ze | 25 | 110 | 20 |
| Cruzeiro de Arapiraca | 28 | 130 | 24 |
| Inter de Limeira | 30 | 150 | 28 |
| Democrata-GV | 33 | 175 | 32 |
| Madureira | 35 | 200 | 36 |
| Portuguesa-RJ | 38 | 230 | 40 |
| Sao Caetano | 40 | 260 | 45 |
| Juventus-SP | 43 | 300 | 50 |
| Rio Branco-ES | 45 | 340 | 55 |

**Serie D e C (OVR 48-65) -- 9 rotas**

| Rota | OVR | Gold/vitoria | XP/vitoria |
|------|-----|-------------|-----------|
| Aparecidense | 48 | 400 | 65 |
| Botafogo-SP | 50 | 450 | 72 |
| Ferroviario | 52 | 500 | 80 |
| Remo | 54 | 560 | 88 |
| ABC | 56 | 620 | 96 |
| Tombense | 58 | 700 | 105 |
| Figueirense | 60 | 780 | 115 |
| Londrina | 62 | 870 | 125 |
| Sampaio Correa | 64 | 960 | 135 |

**Serie B (OVR 66-76) -- 6 rotas**

| Rota | OVR | Gold/vitoria | XP/vitoria |
|------|-----|-------------|-----------|
| Avai | 66 | 1.100 | 150 |
| Chapecoense | 68 | 1.250 | 168 |
| Sport Recife | 70 | 1.450 | 185 |
| Guarani | 72 | 1.650 | 205 |
| Ponte Preta | 74 | 1.900 | 225 |
| Ceara | 76 | 2.150 | 250 |

**Serie A Brasileira (OVR 77-88) -- 9 rotas**

| Rota | OVR | Gold/vitoria | XP/vitoria |
|------|-----|-------------|-----------|
| Cuiaba | 77 | 2.500 | 280 |
| Juventude | 78 | 2.800 | 310 |
| Fortaleza | 80 | 3.200 | 350 |
| Vasco | 81 | 3.500 | 380 |
| Sao Paulo | 83 | 4.000 | 420 |
| Corinthians | 84 | 4.400 | 460 |
| Palmeiras | 85 | 4.800 | 500 |
| Flamengo | 86 | 5.300 | 550 |
| Atletico-MG | 87 | 5.800 | 600 |

**Ligas Europeias e Selecoes (OVR 88-97) -- 10 rotas**

| Rota | OVR | Gold/vitoria | XP/vitoria |
|------|-----|-------------|-----------|
| Barcelona | 88 | 6.500 | 680 |
| Manchester City | 89 | 7.200 | 750 |
| Real Madrid | 90 | 8.000 | 830 |
| Bayern de Munique | 91 | 8.800 | 920 |
| PSG | 92 | 9.700 | 1.000 |
| Selecao Brasil | 93 | 10.800 | 1.100 |
| Selecao Argentina | 94 | 12.000 | 1.200 |
| Selecao Franca | 95 | 13.500 | 1.350 |
| All-Stars Europa | 96 | 15.000 | 1.500 |
| Selecao dos Sonhos | 97 | 18.000 | 1.800 |

Cada rota mostra a escalacao completa do time adversario com nomes e OVR individual dos jogadores.

### Drops de Itens (por VITORIA, so online)

| Item | Drop Chance | Efeito |
|------|------------|--------|
| Bolsa de Gold | 0.3-0.8% | +500 a +5.000 Gold instantaneo |
| Boost de XP (1h) | 0.1-0.3% | 1.5x XP |
| Boost de Gold (1h) | 0.08-0.2% | 1.5x Gold |
| Boost Duplo (30min) | 0.03-0.08% | 2x Gold + 2x XP |
| Fragmento de Pack | 0.05-0.15% | 10 fragmentos = 1 Pack Cartola I |
| Fragmento de Diamante | 0.005-0.01% | 20 fragmentos = 1 Diamante |
| Ticket de Sintese | 0.003-0.01% | +10% chance na proxima sintese |

### Drops de JOGADORES (por VITORIA, so online)

Chance minuscula de dropar cartas de jogadores ao vencer rotas. Quanto maior o OVR da rota, melhores os drops possiveis.

| Faixa OVR da Rota | Comum | Incomum | Raro | Epico | Lendario | Icone |
|--------------------|-------|---------|------|-------|----------|-------|
| 20-45 | 0.1% | -- | -- | -- | -- | -- |
| 46-55 | 0.2% | 0.05% | -- | -- | -- | -- |
| 56-65 | 0.3% | 0.1% | 0.01% | -- | -- | -- |
| 66-76 | 0.3% | 0.15% | 0.03% | 0.005% | -- | -- |
| 77-88 | 0.3% | 0.2% | 0.05% | 0.01% | 0.001% | -- |
| 89-97 | 0.3% | 0.2% | 0.08% | 0.02% | 0.003% | 0.00001% |

> Um jogador na rota Selecao dos Sonhos (OVR 97), ganhando ~30 vitorias/hora, tem chance de dropar 1 Comum a cada ~11 horas. Um Lendario a cada ~33.000 horas (3.7 ANOS). Um Icone a cada 3.3 MILHOES de horas. E tipo ganhar na mega sena mesmo.

---

## Campeonatos (Eventos)

Campeonatos sao eventos especiais com alto risco e alta recompensa. O jogador pensa: "Gasto 300k pra entrar, ou compro packs com esse gold?"

### Regras

1. Cada campeonato tem **OVR Bracket (min + max)** -- impede stomping
2. **Taxa de entrada em Gold** (gold sink)
3. **Minimo 32 times** -- se nao encher, completa com bots do OVR do campeonato
4. **Formato**: Fase de grupos, top 32 em mata-mata
5. Partidas com **horario agendado** -- jogador pode assistir ao vivo
6. **Premiacao para os top 5% dos colocados** (flexivel conforme numero de inscritos)
7. Se tiver 500 inscritos, top 5% = 25 jogadores ganham algo

### Tabela de Campeonatos

| Campeonato | OVR Bracket | Taxa de Entrada |
|------------|-------------|-----------------|
| Torneio Amador | 30-55 | 5.000 Gold |
| Copa Regional | 45-70 | 20.000 Gold |
| Serie D | 55-75 | 50.000 Gold |
| Serie C | 65-80 | 100.000 Gold |
| Serie B | 72-88 | 200.000 Gold |
| Serie A | 80-95 | 400.000 Gold |
| Champions League | 85-99 | 600.000 Gold |
| La Liga Cup | 82-97 | 500.000 Gold |
| Copa do Mundo | 90+ (sem max) | 1.000.000 Gold |

### Premiacao Dinamica

A premiacao escala com o nivel do campeonato. Alem de Gold, inclui packs e itens.

**Exemplo: Torneio Amador (100 inscritos)**

| Posicao | Gold | Pack | Extra |
|---------|------|------|-------|
| 1o | 50.000 + 8x inscritos | 1 Convocacao | 1 Ticket de Sintese |
| 2o | 30.000 | 1 Peneira | -- |
| 3o-4o | 15.000 | 1 Peneira | -- |
| Top 5% | -- | 1 Pelada | -- |
| Resto | -- | -- | -- |

**Exemplo: Copa do Mundo (200 inscritos)**

| Posicao | Gold | Pack | Extra |
|---------|------|------|-------|
| 1o | 10M + 50x inscritos | 3 Ballon d'Or | Badge "Campeao Mundial" + 2 Tickets Sintese |
| 2o | 40% do 1o | 2 Craque | 1 Ticket Sintese |
| 3o | 20% do 1o | 1 Craque | -- |
| 4o | 10% do 1o | 1 Convocacao | -- |
| Top 5% | -- | 1 Peneira | -- |
| Resto | -- | -- | Perdeu o gold da taxa |

> O campeao da Copa do Mundo vira lenda do server. O jogador que ficou em 33o perdeu 1M de Gold e nao ganhou nada -- vai querer melhorar o time pra tentar de novo. O evento faz a economia girar.

---

## PvP Assincrono -- EM DESENVOLVIMENTO

> Esta funcionalidade esta planejada para uma versao futura. No jogo, aparecera como uma opcao com o texto "Em Desenvolvimento" e um icone de cadeado. Sera implementada apos a estabilizacao da economia e do sistema de rotas.

Quando implementado:
- Matchmaking por OVR/Elo
- Simulacao assincrona (ataca time de jogador offline)
- Animacao 2D da partida
- Sistema de Elo, limites diarios, recompensas em Gold

---

## Economia e Monetizacao

### Moedas

| Moeda | Como conseguir | Uso |
|-------|----------------|-----|
| Gold | Rotas PvE, campeonatos, venda de jogadores, marketplace | TUDO gameplay: packs, campeonatos, marketplace |
| Diamantes | EXCLUSIVAMENTE comprando com dinheiro real (Pix/cartao) OU vendendo jogadores no marketplace por diamantes | VIP, Battle Pass, speed-ups, cosmeticos, itens premium |

> Regra de ouro: Todo conteudo gameplay e acessivel com Gold. Diamantes compram velocidade, conveniencia e cosmeticos. Um player free pode vender um Neymar Brilhante por 2.000 diamantes no marketplace e comprar VIP + Battle Pass + cosmeticos por meses.

### Diamonds -- Unica forma de compra real

Pix/cartao compra SOMENTE diamantes. Tudo no jogo se compra com diamantes ou gold.

| Pacote | Preco (R$) | Diamantes | Bonus |
|--------|-----------|-----------|-------|
| Punhado | R$ 4,90 | 50 | -- |
| Saco | R$ 9,90 | 100 | -- |
| Bau | R$ 24,90 | 280 | +12% |
| Tesouro | R$ 49,90 | 600 | +20% |
| Cofre | R$ 99,90 | 1.300 | +30% |
| Cofre Real | R$ 199,90 | 2.800 | +40% |

### Tabela de Precos em Diamantes (calibrada em R$)

| Item | Diamantes | Equivale a (R$) | Categoria |
|------|-----------|-----------------|-----------|
| VIP Mensal | 50 | ~R$ 4,90 | Assinatura |
| Battle Pass | 100 | ~R$ 9,90 | Assinatura |
| Reset Battle Pass | 50 | ~R$ 4,90 | Utilidade |
| Speed-up Rota 2x (1h) | 30 | ~R$ 2,94 | Speed-up |
| Boost Mega Gold 3x (30min) | 40 | ~R$ 3,92 | Boost |
| Boost Mega XP 3x (30min) | 40 | ~R$ 3,92 | Boost |
| Slot Extra Marketplace (+1 permanente) | 100 | ~R$ 9,90 | Utilidade |
| Reroll de Sintese | 80 | ~R$ 7,84 | Utilidade |
| Badge Customizada | 150 | ~R$ 14,70 | Cosmetico |
| Efeito de Gol especial | 200 | ~R$ 19,60 | Cosmetico |
| Moldura de Perfil | 200 | ~R$ 19,60 | Cosmetico |
| Uniforme Personalizado | 300 | ~R$ 29,40 | Cosmetico |
| Skin de Campo: Maracana | 500 | ~R$ 49,00 | Cosmetico |
| Skin de Campo: Bernabeu | 500 | ~R$ 49,00 | Cosmetico |
| Skin de Campo: Old Trafford | 500 | ~R$ 49,00 | Cosmetico |

### Marketplace (Player-to-Player)

- Listar jogador para venda em **Gold OU Diamantes** (escolha do vendedor)
- **Players free PODEM vender por Diamantes** --> motor do RMT
- Taxa de 10% sobre vendas (sink de economia)
- Listagens expiram em 48 horas
- Slots: 5 (Free) / 10 (VIP) -- slots extras compraveis com diamantes (100 por slot)

### VIP (50 Diamantes/mes = ~R$ 4,90)

| Beneficio | Free | VIP |
|-----------|------|-----|
| Gold em rotas/PvP | 1x | 2x |
| XP ganho | 1x | 2x |
| Packs iniciais | 2 Pelada | 4 Pelada |
| Acumulo offline | 6h | 12h |
| Slots marketplace | 5 | 10 |
| Badge no chat | -- | Icone VIP visivel em tudo |

### Battle Pass (100 Diamantes/mes = ~R$ 9,90)

- **50 niveis** com recompensas (reset todo dia 5 de cada mes, com contador visivel)
- Track gratis (todos tem): Gold pequeno + packs basicos
- Track premium: TUDO do gratis + mais packs + mais Gold + cosmeticos exclusivos
- **Track premium SEMPRE tem mais que o gratis** -- forcar a compra
- **Todos os 50 niveis tem algo** -- jogador sempre sente progresso
- Reset do Battle Pass: 50 Diamantes (~R$ 4,90) -- jogador pode refazer e ganhar tudo de novo

| Nivel | Track Gratis | Track Premium (adicional) |
|-------|-------------|---------------------------|
| 1-4 | 200-500 Gold cada | +500-1.000 Gold cada |
| 5 | 2.000 Gold | +5.000 Gold |
| 6-9 | 300-800 Gold cada | +800-1.500 Gold cada |
| 10 | 1 Pack Pelada | +4 Pack Pelada |
| 11-14 | 500-1.200 Gold | +1.000-2.000 Gold |
| 15 | 5.000 Gold | +10.000 Gold + Badge "Dedicado" |
| 16-19 | 800-1.500 Gold | +1.500-3.000 Gold |
| 20 | 1 Pack Peneira | +3 Pack Peneira |
| 21-24 | 1.000-2.000 Gold | +2.000-4.000 Gold |
| 25 | Boost de XP (2h) | +Boost Duplo (1h) + 8.000 Gold |
| 26-29 | 1.200-2.500 Gold | +2.500-5.000 Gold |
| 30 | 1 Pack Convocacao | +3 Pack Convocacao + Skin de Campo |
| 31-34 | 1.500-3.000 Gold | +3.000-6.000 Gold |
| 35 | 10.000 Gold | +20.000 Gold |
| 36-39 | 2.000-4.000 Gold | +4.000-8.000 Gold |
| 40 | 1 Pack Craque | +3 Pack Craque + Uniforme Exclusivo |
| 41-44 | 3.000-5.000 Gold | +5.000-10.000 Gold |
| 45 | 15.000 Gold | +30.000 Gold + Badge "Elite" |
| 46-49 | 4.000-7.000 Gold | +7.000-12.000 Gold |
| 50 | 1 Pack Ballon d'Or | +4 Pack Ballon d'Or + Badge "Lenda do Passe" |

---

## Base de Jogadores (Seed)

### Volume: 2.000+ jogadores reais

A base precisa ser grande o suficiente para suportar a curva de progressao. Muitos jogadores de OVR baixo para popular packs Pelada/Peneira.

| Liga/Regiao | Qtd | OVR medio | Exemplo |
|-------------|-----|-----------|---------|
| Brasil Serie C/D + amadores | ~400 | 25-50 | Jogadores de times menores |
| Brasil Serie B | ~250 | 50-65 | Jogadores da Serie B |
| Brasil Serie A | ~350 | 65-85 | Neymar, Gabigol, Arrascaeta, Hulk |
| Premier League | ~150 | 70-90 | Haaland, Salah, Saka |
| La Liga | ~120 | 70-90 | Vini Jr, Bellingham, Yamal |
| Serie A Italiana | ~100 | 68-88 | Lautaro, Leao |
| Bundesliga | ~100 | 68-88 | Musiala, Wirtz, Kane |
| Ligue 1 | ~80 | 68-85 | Mbappe, Dembele |
| Selecoes (Copa do Mundo) | ~150 | 75-92 | Messi, Modric |
| Icones/Lendas | ~100 | 85-99 | Pele, Maradona, Zidane, R9, Ronaldinho, Garrincha |
| Outros (MLS, Liga MX, etc.) | ~200 | 40-70 | Variados |

A geracao da seed sera feita com IA baseada em stats reais, com revisao manual dos ~200 jogadores mais conhecidos.

---

## Plano de Implementacao (Fases)

### Fase 1 -- MVP Core
> Objetivo: Loop jogavel -- abrir packs, montar time, farmar em rota

- Setup do projeto (repositorio, Supabase, Cloudflare Pages)
- Auth (Google + Email/Senha) + verificacao de idade (autodeclaracao 18+)
- Banco de dados (schema completo + seed inicial de ~300 jogadores -- suficiente para validar o MVP; escala para 2.000+ depois via geracao por IA)
- Sistema de packs (RNG server-side com commit-reveal, idempotency key, tiers, qualidades, animacao de cassino, pity system visivel)
- Experiencia de abertura completa (near-miss, revelacao em 2 etapas, rolagem de stats, afterglow, "revelar tudo" para veteranos)
- Pack do dia + streak (protecao de streak compravel com gold)
- Montagem de time (escalacao, formacoes, sinergia)
- Sistema de rotas PvE (45+ rotas, simulacao, drops de itens e jogadores, offline)
- Sistema de batalha (simulacao server-side, animacao 2D Canvas, resultado)
- Level do treinador (XP, desbloqueios progressivos)
- UI base (dashboard, navegacao, design premium sem emojis, responsivo)
- Seguranca (rate limiting, RLS, validacao server-side, anti-tamper, transacoes atomicas, Turnstile no auth, fingerprint de dispositivo)

**Entregavel**: Cria conta, abre packs, monta time, seleciona rota, farma, compra mais packs, loop

### Fase 2 -- Progressao e Social
- Sintese com retrocesso
- Rankings (top OVR, top level)
- Colecao de jogadores (filtros, estatisticas)
- Chat global (Supabase Realtime, notificacoes de Brilhantes, badge VIP)
- Marketplace (Gold e Diamantes, filtros, taxa 10%)

### Fase 3 -- Monetizacao
- Loja de Diamantes (gateway Stripe/Mercado Pago)
- VIP (todos beneficios)
- Battle Pass (50 niveis, reset dia 5, packs como recompensas)
- Diamond Shop (speed-ups, boosts, cosmeticos)

### Fase 4 -- Eventos e Polish
- Campeonatos (inscricao, OVR bracket, bots, horarios, premiacao dinamica)
- Cosmeticos (skins de campo, uniformes, badges, efeitos de gol)
- Login diario (recompensas em Gold)
- Polish visual (animacoes de UI, efeitos sonoros, particulas nas cartas)
- PvP Assincrono (quando economia estiver estavel)

---

## Estrutura de Pastas

```
futgrind/
  index.html
  css/
    main.css
    cards.css
    battle.css
    routes.css
    ui.css
    responsive.css
  js/
    app.js
    auth.js
    api.js
    state.js
    screens/
      dashboard.js
      team.js
      packs.js
      battle.js
      routes.js
      marketplace.js
      synthesis.js
      events.js
      ranking.js
      profile.js
      shop.js
      battlepass.js
    engine/
      battle-renderer.js
      pack-animation.js
      card-renderer.js
    utils/
      constants.js
      helpers.js
      sounds.js
  assets/
    icons/ (SVGs customizados, NADA de emoji)
    sprites/
    cards/
    field/
    ui/
    sounds/
  supabase/
    migrations/
    functions/
      open-pack/
      simulate-battle/
      process-routes/
      marketplace/
      synthesis/
      offline-calc/
      event-register/
    seed/
      players_brazil_serie_a.sql
      players_brazil_serie_b.sql
      players_brazil_serie_cd.sql
      players_premier_league.sql
      players_la_liga.sql
      players_serie_a_ita.sql
      players_bundesliga.sql
      players_ligue1.sql
      players_international.sql
      players_icons.sql
      players_others.sql
      routes_teams.sql
  README.md
```

---

## Verificacao (MVP - Fase 1)

- Criar conta e login (Google/Email) sem fricao
- Abrir 2 packs iniciais com experiencia de cassino (cortar, virar cartas, animacoes)
- Ver cartas com Tier + Qualidade corretos, sem emojis
- Posicao vazia preenchida com Reserva (OVR 15-20)
- Time inicial ~25 OVR medio
- Selecionar rota e ver simulacao de partidas acumulando Gold/XP
- Verificar que derrota = 0 reward
- Verificar drops de jogadores funcionando (chances corretas)
- Sair, voltar, ver gold/XP offline (ate 6h), sem drops offline
- Comprar pack com Gold farmado
- Subir de level e ver funcoes desbloqueando
- RNG 100% server-side (inspecionar Network nao revela nada)
- Verificar commit-reveal: hash do seed publicado antes da abertura, seed revelado depois, hash confere
- Teste de idempotencia: enviar 2x a mesma request de compra/abertura com a mesma key -- so 1 transacao efetivada
- Teste estatistico do RNG: 100k aberturas simuladas, distribuicao de tiers/qualidades dentro da margem esperada vs tabela de drops
- Pity system: garantia dispara exatamente no limite; contador visivel e correto
- Near-miss: aura nunca contradiz o tier real da carta
- Rate limiting funcionando
- Testar mobile (responsivo)
- Zero emojis em todo o projeto

---

## Open Questions

> IMPORTANTE: Lei 15.211/2025 (ECA Digital / "Lei Felca") -- EM VIGOR desde marco/2026
> Proibe oferta de loot boxes para menores de 18 anos. A redacao cobre caixas compradas com dinheiro real OU moeda do proprio jogo -- atinge os packs comprados com gold. Autodeclaracao 18+ pode nao bastar: a lei exige mecanismos confiaveis de verificacao de idade. Tratar verificacao de idade como requisito de MVP e consultar advogado antes do lancamento publico.

> IMPORTANTE: Modelo de pagamento
> Usar "doacao" para evitar impostos e risco fiscal. Plataformas reportam transacoes. Consultar contador antes de definir modelo. Para o MVP, implementar gateway normalmente.

> IMPORTANTE: Jogadores Reais - Licenciamento
> Usar nomes reais sem licenca e risco legal. Arquitetura permite trocar nomes rapidamente via "switch de parodia" no banco. Se escalar, ativar parodia.

> IMPORTANTE: Seed de 2.000+ jogadores
> Volume significativo. Recomendacao: geracao por IA baseada em stats reais do FIFA, com revisao manual dos ~200 mais conhecidos. Pode usar APIs publicas (API-Football) como referencia.
