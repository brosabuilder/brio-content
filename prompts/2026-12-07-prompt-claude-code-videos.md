# Prompt para o Claude Code — preparar os vídeos do Brio (09–20 dez 2026)

Copie e cole este prompt no Claude Code, com os dois repositórios clonados localmente:
`brosabuilder/Concursos` (app) e `brosabuilder/brio-content` (social / produção).

---

Você vai preparar os vídeos do Instagram @brioconcursos (Brio Concursos) para o concurso Soldado PM SP, seguindo a grade que já está no `brio-content`.

## Contexto do produto (não invente nada fora disso)

- Brio é o "Duolingo para Concursos Públicos". Mascote: arara-azul que fala com o candidato em primeira pessoa.
- Cores: azul das penas, amarelo do rosto, azul-céu de fundo, azul-marinho da boina. O Brio se veste para o concurso em foco (boina com estrela para a PM SP). Nunca usar brasão ou insígnia oficial.
- Tom: acessível, inteligente, visual, acolhedor e consistente. Falar como o Brio, em primeira pessoa. Evitar estética de cursinho tradicional.
- Instagram: @brioconcursos. Bio: "Soldado PM SP: 1 lição por dia, 5 minutos / Questões no estilo do edital / Ranking diário e competições / Faça a lição de hoje grátis". Link da bio: https://www.brioconcursos.com.br/hoje
- Edital em vigor — Soldado PM SP: 2.000 vagas, salário inicial R$ 5.482,51, inscrições 9 nov a 22 dez, taxa R$ 110, prova 28 fev 2027, 60 questões + redação, banca VUNESP. Pesos: Português 20, Matemática 15, Conhecimentos Gerais 15, Informática 5, Administração Pública 5.
- Elegibilidade: 17 a 30 anos (conta na inscrição); CNH categoria B a E e ensino médio completo só são exigidos na posse, não na inscrição; prova em 51 cidades, incluindo 14 capitais fora de SP.

## Repositórios e arquivos de referência (leia todos antes de começar)

No `brio-content`:
- `README.md` — visão, edital e estrutura
- `pautas/2026-12-07-pautas-pm-sp.md` — 10 pautas: 4 vídeos de questão + 6 animados de dúvida
- `cronograma/2026-12-09-a-2026-12-11-cronograma.md` — 5 vídeos/dia, qua a sex desta semana
- `cronograma/2026-12-14-a-2026-12-20-cronograma.md` — 5 vídeos/dia, seg a dom da semana que vem

No `Concursos` (app):
- `src/data/daily-pins.ts` — `DAILY_PINS`: a lição fixada do dia. O Reel do dia e a lição de `/hoje` tratam do MESMO assunto. Qualquer mudança de pin precisa manter essa regra.
- `src/data/curriculum.ts` — `dailyOrder` (60 lições, ordem e rotação por disciplina) e o mapa do edital
- `src/data/lessons.ts` e `src/data/lesson-bank/` — lições (título, objetivo, contexto do edital)
- `src/data/questions.ts` e `src/data/question-bank/` — questões. É DAQUI que saem os enunciados dos vídeos de questão.

## Regra de publicação (atualizada 07/12, vale desde qua 09/12)

5 vídeos por dia, todos os dias, vertical 9:16:
- 06h00 — questão: a lição do dia (pin)
- 09h00 — questão
- 12h00 — dúvida geral (animado, 30–45s)
- 15h00 — questão
- 18h00 — ranking do dia

Na prática: 3 questões + 1 dúvida + 1 ranking por dia. Sempre com CTA para a lição de hoje no link da bio.

## Tarefa 1 — alterar a grade já

1. Leia os dois cronogramas do `brio-content` e o `DAILY_PINS` atual do `Concursos` (pins 07–11/12 já fixados, não mexa neles).
2. Aplique os pins propostos para 14–18/12 no `DAILY_PINS` do `Concursos`:
   - seg 14/12: `les-pt-concordancia-verbal`
   - ter 15/12: `les-mat-media-tabelas`
   - qua 16/12: `les-cg-natureza-brasileira`
   - qui 17/12: `les-adm-limpe-art144`
   - sex 18/12: `les-mat-tabelas-graficos`
3. Valide cada pin: a lição precisa existir no `dailyOrder` do concurso (o teste do repo confere isso). Se algum pin não existir ou conflitar, PARE e me avise qual, não invente um substituto.
4. Rode os testes do repo `Concursos` relacionados a `daily-pins` / currículo e só considere a grade alterada se passarem.
5. Se algum dia do cronograma conflitar com o pin (assunto diferente entre Reel e lição de `/hoje`), ajuste o cronograma no `brio-content` para casar com o pin — o pin manda.

## Tarefa 2 — preparar os vídeos

Comece por esta semana (09–11/12, 15 vídeos) e depois siga para 14–20/12 (35 vídeos). Para cada vídeo, prepare:

1. Roteiro completo em português: gancho (primeiros 3 segundos), fala do Brio, texto na tela (só o essencial — o padrão é sem texto na tela, salvo a questão em si), e CTA final.
2. Questão (quando for vídeo de questão): enunciado, alternativas e gabarito com explicação, copiados do banco de questões do `Concursos` (`questions.ts` / `question-bank/`), com a referência da lição e do item do edital. NÃO invente enunciado, alternativa, gabarito ou dado do edital. Se não achar uma questão adequada para aquele assunto no banco, marque o vídeo como "sem questão no banco — precisa de revisão" e proponha a lição mais próxima, sem criar a questão.
3. Dúvida (quando for animado de dúvida): resposta direta, em 30–45s, com a fonte (edital, post oficial @pmesp ou reel @seguranca_ssp) citada no roteiro.
4. Ranking: estrutura do vídeo (o que mostrar: ranking do dia, quem fez a lição, contagem regressiva quando houver) e CTA.
5. Checklist de produção por vídeo: assets necessários, duração alvo, e o que falta (ex.: questão pendente de revisão).

Entregue os roteiros em arquivos no `brio-content`, um por dia, por exemplo `roteiros/2026-12-09.md`, `roteiros/2026-12-10.md`, etc., com status por vídeo (pronto / pendente de revisão / sem questão no banco).

## Estilos de animação — NÃO escolha por mim

Os vídeos de dúvidas e os vídeos de ranking devem usar estilos de animação DIFERENTES entre si.

- Antes de renderizar/animar qualquer vídeo de dúvida ou de ranking, apresente 3 opções de estilo de animação para dúvidas e 3 opções para ranking (descreva cada uma em 2–3 linhas: movimento, tipografia, ritmo, quando funciona melhor), com exemplo de como ficaria o vídeo das 12h de quarta (dúvida CNH) e o ranking das 18h de quarta.
- PARE e espere eu escolher o estilo de cada tipo. Não anime nada de dúvida ou ranking antes da minha escolha.
- Os vídeos de questão seguem o estilo já usado nos Reels da lição do dia — não mude esse estilo sem me perguntar.

## O que NÃO fazer

- Não mudar os pins de 07–11/12.
- Não inventar dados do edital, datas, salários, vagas ou regras de elegibilidade.
- Não copiar questões de bancos, apostilas ou cursos sem checar direitos — priorize o banco próprio do `Concursos`.
- Não publicar nada no Instagram nem commitar nada sem me mostrar o resumo do que mudou e eu aprovar.
- Não tratar hipótese como decisão: se algo não estiver no repo ou no edital, marque como pendente.

## Entrega final desta sessão

1. Resumo curto: o que mudou no `DAILY_PINS`, quais testes rodaram e o resultado.
2. Lista dos roteiros prontos por dia, com status de cada vídeo.
3. As 3 + 3 opções de estilo de animação (dúvida e ranking), aguardando minha escolha.
