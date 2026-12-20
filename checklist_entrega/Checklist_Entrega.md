# Checklist de Entrega: Trabalho em Grupo Unidade II (Kubernetes)

Critérios do enunciado (`atividade_final`): 30 pontos, avaliados em **organização, profundidade técnica, clareza das recomendações, coerência das decisões e referências verificáveis (no texto e na apresentação)**.

**Entrega (uma por grupo):** 1 PDF + 1 vídeo de 15 min, com o link do vídeo na **primeira página do PDF**.
**Prazo:** quinta-feira, 23:59. Conferir a data exata no Canvas (a próxima quinta é 24/12/2026; a meta interna do grupo é 23/12).

> Atenção: o enunciado diz "grupos de quatro pessoas", mas os materiais estão divididos entre Pessoa A e Pessoa B. Confirmar com o professor ou grupo se serão só duas pessoas e, se forem quatro, redistribuir os temas e as falas.

---

## 1. Conformidade com o enunciado

- [ ] As 3 fases estão presentes: Dia 0 (design), Dia 1 (instalação), Dia 2 (manutenção)
- [ ] Os 6 temas aparecem **em cada fase** (18 células): Rede, Armazenamento, Disponibilidade, Permissões, Facilidade de implantação, Manutenibilidade
- [ ] Cada recomendação diz se vale para **on-premises, cloud ou ambos**
- [ ] Vídeo com duração próxima de 15 min (alvo 14:30 a 15:00; não ultrapassar)
- [ ] Vídeo e PDF tratam das **mesmas 12 decisões** e citam as mesmas fontes

## 2. Antes de gravar: conteúdo a confirmar (placeholders do deck)

- [ ] Preencher nomes e data na capa (slide 1)
- [ ] Confirmar e justificar o **SLO** (slide Disponibilidade · Dia 0, ex.: 99,9% ≈ 43 min/mês)
- [ ] Confirmar o **RPO/RTO** do Postgres (slide Armazenamento · Dia 0, valores sugeridos: 15 min / 1 h)
- [ ] Definir o cofre de segredos em on-prem (slide Permissões · Dia 0)
- [ ] Definir a faixa do HPA do backend (slide Disponibilidade · Dia 1, sugestão 2 a 6)
- [ ] Confirmar as 12 escolhas: CNI (Calico), entrada (Gateway API), banco, CSI, nós, segredos, empacotamento (Helm), provisionamento, escala (HPA), admissão (VAP nativa), GitOps (Argo CD), deploy (Rolling + Canary)
- [ ] Conferir se o "Hoje" de cada slide bate com o README do `trabalho-docker-guess-game` (slides 2 e 3 resumem o antes e o depois)
- [ ] Abrir cada link da `Biblioteca_Referencias.md` e conferir a frase exata que será dita no vídeo:
  - [ ] Secret em base64 sem KMS (slide Permissões · Dia 0)
  - [ ] Estágio de maturidade da Admission Policy na versão usada (slide Permissões · Dia 1)
  - [ ] `ReadWriteOncePod` estável desde 1.29 (slide Armazenamento · Dia 1)
  - [ ] Version skew: não falar números de cabeça (slide Manutenibilidade · sequência de upgrade)
- [ ] Preencher a data de acesso (`dd/mm/2026`) no último slide (Fontes)

## 3. Gravação do vídeo

- [ ] Dividir as falas conforme o campo "Fala" de cada slide (A e B)
- [ ] Ensaio **cronometrado** completo: Dia 0 ~3:30, Dia 1 ~3:00, Dia 2 ~5:30
- [ ] Preparar 1 demonstração curta do lab (YAML do Service/PVC ou `kubectl rollout undo`/`get hpa`), máx. 1 a 2 min
- [ ] Apertar `H` (remove destaque amarelo) e `F` (tela cheia) antes de gravar; `N` mostra notas de fala só no ensaio
- [ ] Testar áudio e legibilidade do texto na resolução do vídeo
- [ ] Gravar, revisar o vídeo inteiro e conferir a duração final
- [ ] Subir (YouTube não listado, Drive etc.)
- [ ] Abrir o link em **janela anônima** e confirmar que reproduz sem login
- [ ] Anotar o link para colar no PDF

## 4. Documento PDF (a partir de `Proposta_Trabalho_Final.md`)

- [ ] **Link do vídeo na primeira página**, bem visível
- [ ] Capa com título, disciplina, integrantes e data
- [ ] Preencher todos os campos `_(preencher)_` do esqueleto (incluindo as tabelas de "Tomada de Decisões" dos 3 dias)
- [ ] Padrão de cada tema respeitado: conceito, opções/trade-offs (quando há decisão), vale para, exemplo no Guess Game, referências
- [ ] Apagar as marcações internas `*(responsável: Pessoa A/B)*`
- [ ] Inserir a arquitetura de referência e o organograma final (exportar `Organograma_Dia0_1_2.html` como imagem)
- [ ] Referências no formato completo (autor, título, URL, data de acesso), numeradas e batendo com as citações [n] do texto
- [ ] Incluir no PDF as fontes extras citadas no vídeo (Velero, Flux, Calico/Cilium, CIS Benchmark, se forem faladas)
- [ ] Revisar ortografia e coerência das decisões entre os 3 dias (ex.: Canary no Dia 2 exige Gateway API no Dia 0)
- [ ] Exportar para PDF e abrir o arquivo final para conferir formatação, links clicáveis e imagens

## 5. Envio

- [ ] Um responsável faz o upload (uma entrega por grupo)
- [ ] Anexar **somente** o PDF (o vídeo vai por link)
- [ ] Reabrir o PDF enviado e clicar no link do vídeo
- [ ] Enviar antes do prazo, com folga de pelo menos algumas horas
- [ ] Guardar cópia do PDF, do vídeo e dos slides (`slides_video/index.html`)
