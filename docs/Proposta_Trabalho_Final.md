<!--
ESQUELETO DO DOCUMENTO FINAL (vira o PDF da entrega)
Gerado a partir de: roteiro-trabalho-final.md/html, Biblioteca_Referencias.md, e o organograma
"Dia 0,1,2: obrigatório vs. escolha".

Como usar este arquivo:
- Cada seção "## Tema" segue o MESMO padrão (ver legenda abaixo) - não varie a ordem dos campos.
- Texto marcado "_(preencher)_" é o que falta escrever de verdade - é o trabalho da dupla.
- Texto marcado "_(rascunho - ver roteiro)_" veio do roteiro como ponto de partida - validem
  contra a referência antes de aceitar, ajustem para as próprias palavras.
- Os números [n] nas referências batem com a lista final em "Referências".
- Quando estiver pronto, exportem este .md para PDF (Google Docs/Word: colar, formatar, baixar
  como PDF) ou usem um conversor md->pdf. A capa precisa do link do vídeo preenchido.
- Cada subcapítulo de tema tem uma marcação `*(responsável: Pessoa A/B)*` logo abaixo do título -
  isso é só controle interno da dupla (quem escreve o quê). **Apagar essas marcações antes de
  exportar o PDF final** - o professor não precisa ver quem escreveu cada parte.
  Divisão: Pessoa A = Rede, Armazenamento, Manutenibilidade. Pessoa B = Disponibilidade,
  Permissões, Implantação (+ toda a logística: capa, arquitetura, matriz, referências, PDF, vídeo).
-->

# PÁGINA DE TEMA - MOLDE PADRÃO (não entra no PDF, é só a legenda)

Cada um dos 18 temas (6 temas × 3 fases) segue esta estrutura fixa:

```
## <Nome do Tema>

**Conceito**
_(preencher: o que é, em 2-4 frases, com as próprias palavras)_

**Opções e trade-offs** _(só quando há decisão real - ver organograma)_
| Opção | Prós | Contras |
|---|---|---|
| ... | ... | ... |

**Vale para**: on-premises / cloud / ambos

**Exemplo no Guess Game**
_(preencher: como essa prática apareceria no laboratório da Atividade 2)_

**Referências**: [n], [m]
```

---

# CAPA

**Boas Práticas de Kubernetes para Ambientes Multi-Produto: Design, Instalação e Manutenção (Dia 0, 1 e 2)**

Disciplina: K8s - Unidade II
Integrantes: Pessoa A (_preencher nome_), Pessoa B (_preencher nome_)
Data: _(preencher - data de entrega, meta 23/12/2026)_

**Vídeo da apresentação (15 min): _(colar o link aqui, bem visível, antes de exportar o PDF)_**

---

# ÍNDICE

1. Introdução e Premissas
2. Arquitetura de Referência
3. Matriz Resumo
4. Dia 0 — Design
   - 4.1 Rede · 4.2 Armazenamento · 4.3 Disponibilidade · 4.4 Permissões · 4.5 Implantação · 4.6 Manutenibilidade
   - 4.7 Tomada de Decisões — Dia 0
5. Dia 1 — Instalação
   - 5.1 a 5.6 (os 6 temas) · 5.7 Tomada de Decisões — Dia 1
6. Dia 2 — Manutenção
   - 6.1 a 6.6 (os 6 temas, com destaque pro plano de atualização) · 6.7 Tomada de Decisões — Dia 2
7. Exemplo: Guess Game
8. Conclusão
9. Referências
10. Organograma Final (Dia 0 → 1 → 2, decisões e caminhos)

---

# 1. Introdução e Premissas

Toda organização que opera mais de um produto chega, cedo ou tarde, à mesma pergunta: vale a
pena cada equipe manter seu próprio cluster Kubernetes, ou faz mais sentido compartilhar uma
única plataforma entre todos os produtos? Este trabalho parte da segunda opção - um cenário onde
várias equipes dividem a mesma infraestrutura - porque é o cenário mais comum na prática, e
também o mais exigente: qualquer decisão de design passa a afetar não um produto, mas todos ao
mesmo tempo.

O documento segue essa mesma lógica em três momentos: no **Dia 0** ainda não existe cluster -
são as decisões de design que, uma vez tomadas, são caras de reverter depois. No **Dia 1**, o
cluster nasce: é o que efetivamente se instala na primeira subida. No **Dia 2**, o cluster já
está vivo e em produção: é sobre mantê-lo saudável e atualizado ao longo do tempo, sem quebrar o
que já funciona. Vamos apresentar seis temas obrigatórios - Rede, Armazenamento, Disponibilidade,
Permissões, Implantação e Manutenibilidade - atravessando essas três fases, sempre deixando claro
quando uma recomendação vale só para ambiente próprio (on-premises), só para nuvem, ou para os
dois.

Para que essas recomendações não ficassem no abstrato, usamos o Guess Game como exemplo prático
ao longo do texto - a aplicação que acompanhou a disciplina desde a Unidade 1, primeiro
containerizada com Docker Compose, depois reimplementada em Kubernetes. Por já ter sido colocada
pra rodar de verdade nos dois mundos, ela ilustra cada boa prática de forma concreta, em vez de
ficar só na teoria.

Cada tema, em cada uma das três fases, traz um quadro **antes e depois**. O "antes" é o que foi
feito de fato com Docker Compose na Unidade I. O "depois" é como a aplicação fica na estrutura
proposta, e não um relato do que já foi implantado.

Por fim, assumimos uma meta de disponibilidade de 99,9% ao mês (cerca de 43 minutos de
indisponibilidade tolerada) como ponto de partida comum entre os produtos dessa plataforma - não
um número fixo, mas uma referência que cada equipe pode ajustar conforme a criticidade real do
que ela roda, e que serve, ao longo do documento, para justificar escolhas técnicas como
quantidade de réplicas e folga de capacidade.

| Premissa | Valor adotado |
|---|---|
| Quem usa o cluster | organização com vários produtos/equipes (o Guess Game é um deles) |
| Tipo de ambiente | on-premises e cloud, cada recomendação marcada |
| Ambientes | desenvolvimento, homologação, produção |
| Criticidade | 99,9% de disponibilidade mensal em produção (~43 min de indisponibilidade tolerada por mês) como ponto de partida comum a vários produtos; cada equipe pode apertar ou afrouxar esse número para o seu próprio serviço - o valor serve para guiar decisões técnicas (réplicas, folga de capacidade), não é um alvo absoluto |
| Caso ilustrativo | Guess Game: frontend React/NGINX, backend Flask, Postgres (Atividade 2) |

---

# 2. Arquitetura de Referência

![Arquitetura de referência: usuários entram por um Load Balancer + Gateway API até um cluster
Kubernetes com control plane HA de 3 nós e workers em 3 zonas, cada uma hospedando o namespace
guess-game e namespaces de outros produtos, ao lado de uma plataforma compartilhada de GitOps,
observabilidade, backup e segredos](arquitetura_depois.png)

Na entrada, o tráfego externo passa por um Ingress Controller ou Gateway API (Dia 0/Rede),
que direciona cada requisição para o Service correto - um por produto. O control plane roda em
3 nós (quórum ímpar do etcd) para tolerar a perda de um nó sem indisponibilidade; em nuvem essa
camada costuma já vir gerenciada pelo provedor. Os workers ficam espalhados em pelo menos 2 ou 3
zonas/racks, para que a perda de uma zona não derrube o cluster inteiro.

Cada produto - o Guess Game é um deles - vive isolado no seu próprio namespace, com RBAC,
`ResourceQuota` e `NetworkPolicy` próprios, mas compartilhando a mesma plataforma: o mesmo CNI,
o mesmo driver de armazenamento, o mesmo conjunto de observabilidade (métricas, logs, alertas) e
o mesmo pipeline de GitOps. É essa camada compartilhada que concentra o risco: um erro nela afeta
todos os produtos ao mesmo tempo, enquanto um erro num produto fica contido ao seu namespace.

O ciclo de atualização (detalhado na seção 6.6) percorre essa mesma arquitetura de fora para
dentro: primeiro o control plane, depois os workers (um de cada vez, com `cordon`/`drain`),
depois os addons compartilhados (CNI, CSI, ingress), e só então as aplicações de cada produto -
cada camada só avança depois que a anterior foi validada.

---

# 3. Matriz Resumo

| Tema | Dia 0 (design) | Dia 1 (instalação) | Dia 2 (manutenção) |
|---|---|---|---|
| Rede | CIDRs, CNI, entrada | Ingress/NetworkPolicy | DNS, certificados, CNI |
| Armazenamento | RPO/RTO, banco, CSI | StorageClass, accessMode | restore testado, capacidade |
| Disponibilidade | SLO, HA, taints | réplicas, probes, escala | testes de falha, revisão SLO |
| Permissões | identidade, segredos | RBAC, admissão | auditoria, rotação |
| Implantação | empacotamento, IaC | instalação do cluster, GitOps, CI/CD | promoção por PR, rollback |
| Manutenibilidade | versões, nós | observabilidade, quotas | **plano de atualização** |

---

# 4. Dia 0 — Design

## 4.1 Rede
*(responsável: Pessoa B)*

> **Pergunta:** Como o tráfego entra e quem pode falar com quem?
> **Recomendação:** Gateway API na entrada e Calico com NetworkPolicy, porque isolam os produtos e permitem canary.

**Conceito**
A rede de um cluster compartilhado por vários produtos parte de um planejamento que não existe
num Compose de host único: os CIDRs de pods e services (blocos de IP internos do cluster)
precisam ser definidos sem sobrepor a rede já usada pela empresa, porque corrigir isso depois de
o cluster existir costuma exigir recriá-lo do zero. O CNI, junto com as NetworkPolicies,
assume o papel que hoje é das duas redes Docker: decide como os pods se enxergam e isola o tráfego
entre produtos. Na entrada, o ponto único de hoje - um NGINX fazendo proxy e balanceamento ao
mesmo tempo - dá lugar a uma camada de entrada dedicada (Gateway API), compartilhada entre todos
os produtos da plataforma.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| CNI | Calico | maduro, NetworkPolicy forte | sem eBPF nativo |
| CNI | Cilium | eBPF, observabilidade L3-L7 | curva de aprendizado maior |
| Entrada | Ingress | simples, maduro | só HTTP/HTTPS, annotations não-portáveis |
| Entrada | Gateway API | multi-protocolo, portátil, GA desde 1.28 [2] | exige instalar CRDs próprias; `TCPRoute` e `UDPRoute` ainda experimentais |

**Escolha da dupla**: Calico para o CNI - maduro e com NetworkPolicy forte, suficiente para o
modelo default-deny adotado no Dia 1 (seção 5.1), sem a curva de aprendizado extra do eBPF do
Cilium neste momento. Gateway API para a entrada, com o NGINX Gateway Fabric como implementação [31] -
substitui o NGINX único de hoje por uma camada padronizada entre fornecedores, que já habilita o
canary usado no Dia 2. Hoje o ganho multi-protocolo vale para HTTP, HTTPS, TLS e gRPC; `TCPRoute`
e `UDPRoute` ainda são experimentais.

**Vale para**: ambos

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Duas redes Docker (`frontend-net`, `backend-net`) | CIDRs de pods e services planejados; CNI Calico com NetworkPolicy |
| Um NGINX único faz proxy e balanceamento; só a porta 8080 é publicada | Gateway API compartilhada; Services distribuem o tráfego entre os Pods |

**Referências**: [1], [2], [31]

## 4.2 Armazenamento
*(responsável: Pessoa B)*

> **Pergunta:** Quanto dado se pode perder e onde o banco roda?
> **Recomendação:** Define-se RPO/RTO primeiro; operador com Longhorn on-prem e banco gerenciado em cloud.

**Conceito**
Armazenamento numa plataforma multi-produto começa pela classificação do dado: quanto tempo de
perda é aceitável (RPO) e quanto tempo de indisponibilidade para restaurar (RTO) - só depois
dessas duas respostas faz sentido escolher onde o banco roda e qual driver replica os dados. Isso
substitui o volume local único que o Postgres usa hoje no Compose, sem backup e sem replicação,
onde um upgrade major só funciona via dump e restore manual.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Banco | No cluster (operador) | portável, mesmo ambiente dev/prod | você cuida de backup/upgrade/tuning |
| Banco | Gerenciado | menos operação | dependência do provedor, custo |
| Driver CSI | Ceph/Rook/Longhorn/NFS (on-prem) | controle total | você opera a complexidade |
| Driver CSI | Disco gerenciado (cloud) | simples, confiável | vendor lock-in |

**Escolha da dupla**: não é uma escolha única - o ambiente decide. Em on-premises, operador no
cluster + Longhorn como driver CSI (controle total, replicação entre nós, sem depender de um
provedor externo). Em cloud, banco gerenciado + disco gerenciado (menos operação, ao custo do
vendor lock-in).

**Vale para**: ambos (banco) / on-prem ou cloud (driver)

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Postgres com volume `pgdata` no próprio host, sem backup | RPO/RTO definidos; StatefulSet com volume CSI replicado (on-prem) ou banco gerenciado (cloud) |

**Referências**: [3], [4]

## 4.3 Disponibilidade
*(responsável: Pessoa B)*

> **Pergunta:** O que continua no ar se um nó ou uma zona cair?
> **Recomendação:** Três nós de control plane, workers em 2 ou 3 zonas e folga de um nó, para cumprir o SLO.

**Conceito**
Disponibilidade começa antes de existir cluster: define-se o SLO desejado (quanto o produto
pode ficar fora do ar) e deriva-se o design a partir dele - cada "9" extra custa mais caro, então
o número precisa ser explícito, não assumido. O control plane roda em 3 nós (quórum ímpar do
etcd) e os workers ficam espalhados em pelo menos 2 ou 3 zonas/racks, para que perder um nó ou
uma zona não derrube o cluster. A capacidade é planejada com folga, justamente para absorver essa
perda - inclusive durante uma manutenção planejada, que é quando "sobrar nó" realmente importa.
Taints e tolerations isolam cargas sensíveis (como um banco de dados) em nós dedicados, evitando
que um pod comum seja agendado ali por engano.

**Vale para**: ambos (SLO/HA) / on-prem e cloud (topologia de zonas; em nuvem o control plane
costuma já vir gerenciado, mas os workers ainda precisam ser espalhados por zona)

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Um único host com 1 NGINX, 3 backends e 1 Postgres: se o host cai, tudo cai | SLO de 99,9%; control plane com 3 nós, workers em 2 ou 3 zonas e folga de um nó |

**Referências**: [5], [14], [17]

## 4.4 Permissões
*(responsável: Pessoa B)*

> **Pergunta:** Quem acessa o cluster e onde ficam os segredos?
> **Recomendação:** SSO, um namespace por produto e segredos num cofre, para revogar e rotacionar em um só lugar.

**Conceito**
A autenticação deve passar por OIDC/SSO corporativo, nunca por usuários e certificados estáticos
espalhados - isso centraliza a entrada e a saída de pessoas da organização. O modelo de tenancy
adotado é um namespace por produto/equipe, com papéis padronizados entre eles (o Guess Game vive
no seu próprio namespace, isolado dos demais produtos). Para configuração, a regra é simples:
tudo que não é sensível vai em **ConfigMap**; qualquer credencial ou chave vai em **Secret**.
Misturar os dois dentro de um Secret só por comodidade dificulta a auditoria depois.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Segredos | Secret nativo + criptografia | simples, sem infra adicional | por padrão fica só em base64 no etcd; precisa de criptografia em repouso configurada (de preferência com KMS) pra não ser texto plano de fato |
| Segredos | External Secrets + cofre de segredos | rotação e auditoria fortes | mais uma peça de infra pra manter e operar |

**Escolha da dupla**: External Secrets Operator sincronizando segredos de um cofre externo
para dentro de Secrets nativos do cluster - em cloud, o cofre gerenciado do provedor (por exemplo,
AWS Secrets Manager); em on-premises,
um cofre próprio (por exemplo, HashiCorp Vault). O cluster nunca guarda a fonte da verdade do
segredo, só uma cópia sincronizada, o que dá rotação e auditoria centralizadas para todos os
produtos da plataforma, sem depender de disciplina manual de cada equipe.

**Vale para**: ambos

Namespaces isolam nomes, permissões e quotas, mas **não** isolam o tráfego de rede nem a
descoberta de serviços: o isolamento de rede exige NetworkPolicy. ConfigMap não oferece nenhuma
proteção, e base64 em Secret é codificação, não criptografia.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Senha do Postgres em texto no `.env`; quem acessa o host controla tudo | Identidade por SSO, namespace `guess-game` e segredo vindo de um cofre via External Secrets |

**Referências**: [7], [13], [19]

## 4.5 Implantação
*(responsável: Pessoa B)*

> **Pergunta:** Como criar o cluster e empacotar os produtos do mesmo jeito?
> **Recomendação:** Cluster como código e Helm, porque o ambiente fica repetível e auditável.

**Conceito**
Com vários produtos na mesma plataforma, cada um não pode virar um caso especial: padroniza-se o
empacotamento (um só formato de chart/manifesto, convenções de labels, estrutura de repositório
comum), e o próprio cluster é provisionado como código, nunca configurado manualmente à mão. O Git
é a fonte da verdade única - o estado real do cluster é o que está commitado, com ambientes de
dev, homologação e produção claramente separados, para permitir auditoria e rollback confiável.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Empacotamento | Helm | templating, ecossistema de charts prontos | sintaxe Go template pode confundir quem não conhece |
| Empacotamento | Kustomize | nativo no kubectl, sem "mágica" de template | menos flexível pra parametrizar entre ambientes |
| Provisionamento | kubeadm/Kubespray (on-prem) | controle total da infraestrutura | mais trabalho manual de manter |
| Provisionamento | Terraform + serviço gerenciado (cloud) | cluster pronto rapidamente | vendor lock-in no provedor |

**Escolha da dupla**: Helm para o empacotamento - além do ecossistema de charts prontos, é
exatamente o que já usamos no laboratório prático (ver exemplo abaixo), o que mantém consistência
entre o que foi estudado e o que está sendo recomendado aqui. Para provisionamento, a recomendação
não é uma escolha única: on-premises usa kubeadm/Kubespray, cloud usa Terraform + serviço
gerenciado - o ambiente é que decide, não uma preferência da dupla.

**Vale para**: ambos (empacotamento) / on-prem ou cloud (provisionamento)

Os manifestos são declarativos (descrevem o estado desejado), e a API do Kubernetes pode ser
estendida com CRDs, como as usadas pela Gateway API.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| `docker-compose.yml` e `.env`, com build local das imagens | Chart Helm padronizado, cluster criado como código e Git como fonte da verdade |

**Referências**: [8]

## 4.6 Manutenibilidade
*(responsável: Pessoa B)*

> **Pergunta:** Como trocar nós e versões sem improviso?
> **Recomendação:** Versões suportadas, janelas com responsável e cordon/drain ou node pools.

**Conceito**
Manter um cluster compartilhado por vários produtos exige decidir, antes de ele existir, como os
nós são substituídos - um de cada vez, com `cordon` (bloqueia novos pods no nó) e `drain` (retira
com cuidado os pods que já estavam lá), ou por troca de um node pool (grupo de nós gerenciado como
unidade) inteiro - quais versões do Kubernetes a plataforma se compromete a manter, e quem aprova
e comunica as janelas de manutenção. Nada disso existe hoje, onde atualizar é editar o `.env` e
rodar o comando na hora que der.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Estratégia de nós | Rolling drain/imutáveis (on-prem) | sem custo extra de infra | mais lento, janela de manutenção |
| Estratégia de nós | Node pools gerenciados (cloud) | troca quase instantânea | custo de 2 pools temporário |

**Escolha da dupla**: não é uma escolha única - o ambiente decide. On-premises usa rolling
drain/imutáveis (`cordon` + `drain`, sem custo extra de infraestrutura, ao custo de ser mais lento
e exigir janela) [26]. Em cloud, node pools gerenciados (troca quase instantânea de versão, ao custo de
manter dois pools por um tempo).

**Vale para**: ambos (versões/janelas) / on-prem ou cloud (nós)

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Atualizar é editar o `.env` e rodar o comando, sem calendário | Política de versões, janelas com responsável e troca de nós com `cordon`/`drain` ou node pools |

**Referências**: [9], [26]

## 4.7 Tomada de Decisões — Dia 0

| Decisão | Escolha da dupla | Por quê |
|---|---|---|
| CNI | Calico | Maduro e com NetworkPolicy forte, suficiente para o modelo default-deny do Dia 1, sem a curva de aprendizado extra do eBPF do Cilium neste momento (ver 4.1) |
| Entrada | Gateway API | Padronizada entre fornecedores, implementada com NGINX Gateway Fabric, e já habilita o canary usado no Dia 2 (ver 4.1) |
| Banco de dados | Operador no cluster (on-prem) + gerenciado (cloud) | Não é uma escolha única - o ambiente decide; em on-prem o controle total compensa a operação extra, em cloud a praticidade compensa o custo/dependência (ver 4.2) |
| Driver de storage | Longhorn (on-prem) + disco gerenciado (cloud) | Mesma lógica do banco: controle e replicação on-prem, simplicidade em cloud (ver 4.2) |
| Segredos | External Secrets Operator + cofre de segredos (Vault on-prem, cofre gerenciado em cloud) | Centraliza rotação e auditoria para todos os produtos da plataforma; o cluster nunca guarda a fonte da verdade do segredo (ver 4.4) |
| Empacotamento | Helm | Ecossistema maduro de charts e consistência com o que já foi usado no laboratório prático da disciplina (ver 4.5) |
| Provisionamento | kubeadm/Kubespray (on-prem) + Terraform/gerenciado (cloud) | Não é uma escolha única - o ambiente de cada produto decide qual caminho se aplica (ver 4.5) |
| Estratégia de nós | Rolling drain/imutáveis (on-prem) + node pools gerenciados (cloud) | Não é uma escolha única - em on-prem evita custo extra de infra, em cloud evita o tempo de uma janela de manutenção (ver 4.6) |

---

# 5. Dia 1 — Instalação

## 5.1 Rede
*(responsável: Pessoa A)*

> **Pergunta:** O que precisa estar de pé para expor a aplicação com segurança?
> **Recomendação:** Gateway, TLS automático e default-deny, liberando só os fluxos necessários.

**Conceito**: instalar o Gateway (NGINX Gateway Fabric) e o cert-manager para TLS automático;
aplicar NetworkPolicy `default-deny` por namespace e liberar só os fluxos necessários
(frontend → backend → Postgres, além do DNS); manter backend e banco como ClusterIP. O trade-off é
o trabalho de mapear os fluxos de cada produto. O acesso ao API Server fica restrito por firewall
ou VPN, e o acesso ao etcd, somente autenticado [30].

**Vale para**: ambos

Cada aplicação é acessada por um Service, resolvido pelo nome no CoreDNS. As políticas cobrem
**Ingress e Egress**: uma conexão só acontece se a saída da origem e a entrada do destino
estiverem liberadas.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| NGINX sem TLS na 8080; isolamento pelas duas redes Docker | Gateway com TLS do cert-manager; `default-deny` liberando só Gateway → frontend → backend → Postgres e o DNS |

**Referências**: [1], [2], [30], [31]

## 5.2 Armazenamento
*(responsável: Pessoa A)*

> **Pergunta:** Onde o dado fica e como é protegido?
> **Recomendação:** Em volume CSI, com backup fora do cluster, porque snapshot no mesmo local não basta.

**Conceito**: StorageClasses por perfil; `WaitForFirstConsumer` cria o volume na zona do Pod, e
`reclaimPolicy: Retain` evita apagar o disco junto com o PVC (ao custo de limpeza manual);
`accessMode` certo por carga (incluindo `ReadWriteOncePod`, estável desde 1.29 [3]); driver CSI,
VolumeSnapshotClass e Velero. Snapshot no mesmo domínio de falha não é backup: a cópia precisa
sair do cluster.

**Vale para**: ambos

Os drivers *in-tree* foram depreciados, por isso o armazenamento é sempre instalado como driver
CSI. Volumes efêmeros (`emptyDir`) servem apenas para dados descartáveis.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Volume nomeado `pgdata`, sem snapshot nem cópia externa | StorageClass, PVC `ReadWriteOncePod`, VolumeSnapshotClass e Velero com cópia fora do cluster |

**Referências**: [3], [4], [10], [22]

## 5.3 Disponibilidade
*(responsável: Pessoa B)*

> **Pergunta:** Como o cluster sabe que a aplicação está saudável e precisa crescer?
> **Recomendação:** Probes, requests/limits, PDB e HPA.

**Conceito**: réplicas >1; `requests/limits`; `startupProbe`, readiness e liveness, sem usar o
mesmo endpoint para liveness e readiness; PDB e `topologySpreadConstraints` para sobreviver a
`drain` e queda de zona; HPA para réplicas. Em cloud, o Cluster Autoscaler adiciona nós quando há
Pods pendentes por falta de recursos [29]; em on-premises, a folga de capacidade é reservada antes.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Escala | HPA | escala réplicas, simples de operar | sem nós livres, os Pods ficam Pending |
| Escala | VPA | ajusta `requests/limits` do Pod | não combinar com HPA na mesma métrica |

**Escolha da dupla**: HPA como padrão, por ser mais simples de operar e de prever capacidade. O VPA
fica em modo recomendação, para ajustar `requests/limits` sem conflitar com o HPA.

**Vale para**: ambos (Cluster Autoscaler: cloud)

Na instalação, o control plane sobe com 3 nós e etcd com quórum (consenso RAFT), e o
metrics-server é instalado, pois o HPA depende dele. Estourar o limite de CPU causa *throttle*;
estourar o de memória encerra o container, e a falta de memória no nó causa *eviction*.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| 3 réplicas fixas do backend e um healthcheck | HPA de 2 a 6 réplicas, três probes, `requests/limits`, PDB e spread entre zonas |

**Referências**: [5], [6], [15], [16], [29]

## 5.4 Permissões
*(responsável: Pessoa B)*

> **Pergunta:** O que cada pessoa e cada Pod pode fazer?
> **Recomendação:** Só o necessário: RBAC, ServiceAccount própria e regras de admissão.

**Conceito**: RBAC com menor privilégio (sem `cluster-admin` nem wildcards), ServiceAccount
dedicada por aplicação, Pod Security Standards e políticas de admissão

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Admissão | Kyverno/Gatekeeper | maduro, YAML/Rego | webhook externo, mais latência |
| Admissão | ValidatingAdmissionPolicy/MutatingAdmissionPolicy nativas (CEL) | sem webhook, mais rápido | CEL menos familiar; conferir estágio de maturidade exato na doc da versão usada [11] |

**Escolha da dupla**: políticas nativas (ValidatingAdmissionPolicy/MutatingAdmissionPolicy via
CEL) como padrão - elimina o webhook externo e a latência que ele adiciona a cada criação de
pod. Kyverno/Gatekeeper ficam como alternativa para equipes que precisem de uma política mais
complexa do que CEL expressa com conforto, ou que já tenham esse webhook maduro em produção.

**Vale para**: ambos

Pessoas autenticam por OIDC; certificados x509 ficam para os componentes e para acesso de
emergência. O token da ServiceAccount é desativado quando a aplicação não usa a API. O acesso ao
kubelet exige autenticação e autorização, e a configuração é validada com o CIS Benchmark ou o
kube-hunter [20].

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Sem usuários, papéis ou regras de admissão | RBAC por namespace, ServiceAccount por aplicação, Pod Security Standards e políticas de admissão |

**Referências**: [7], [11], [18]

## 5.5 Implantação
*(responsável: Pessoa B)*

> **Pergunta:** Como uma versão chega ao cluster?
> **Recomendação:** Pelo Git: a CI publica a imagem e o Argo CD sincroniza.

**Conceito**: GitOps com o Git como fonte da verdade; pipeline de CI que constrói, escaneia e
publica as imagens num registry com acesso controlado; tags imutáveis, nunca `latest`

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| GitOps | Argo CD | UI rica, maduro | mais recursos pra operar |
| GitOps | Flux | mais leve, modular | sem UI nativa |

**Escolha da dupla**: Argo CD - num cenário multi-produto, a UI própria ajuda cada equipe a
acompanhar o estado do seu produto sem precisar aprender `kubectl`/CLI do zero, o que compensa o
custo extra de recursos frente ao Flux.

**Vale para**: ambos

A instalação segue uma ordem: (1) criar o cluster como código, com kubeadm/Kubespray (on-prem)
ou Terraform (cloud); (2) instalar o CNI; (3) o driver CSI; (4) Gateway e cert-manager;
(5) metrics-server e observabilidade; (6) External Secrets e Argo CD; (7) as aplicações, por Helm,
a partir de um registry privado.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| `docker compose up -d --build` rodado à mão na máquina | CI publica imagens com tag imutável; o Argo CD sincroniza o cluster a partir do Git |

**Referências**: [8], [12], [23]

## 5.6 Manutenibilidade
*(responsável: Pessoa A)*

> **Pergunta:** Como saber se está tudo bem e quem consome o quê?
> **Recomendação:** Métricas, logs, alertas e quotas desde o primeiro deploy.

**Conceito**: observabilidade desde o primeiro deploy (métricas, logs e alertas), porque sem ela
não há como saber se uma atualização deu certo; ResourceQuota e LimitRange por namespace, para um
produto não consumir o cluster dos outros. O trade-off é operar a própria pilha de observabilidade
e calibrar os limites de cada produto.

**Vale para**: ambos

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Apenas healthcheck e logs dos containers | Métricas, logs e alertas; ResourceQuota e LimitRange no namespace |

**Referências**: [27], [28]

## 5.7 Tomada de Decisões — Dia 1

| Decisão | Escolha da dupla | Por quê |
|---|---|---|
| Escala (HPA/VPA) | HPA como padrão | Mais simples de operar e prever capacidade; VPA só em modo recomendação (ver 5.3) |
| Admissão | ValidatingAdmissionPolicy/MutatingAdmissionPolicy nativas (CEL) | Elimina webhook externo e a latência que ele adiciona (ver 5.4) |
| GitOps | Argo CD | UI própria ajuda cada equipe a acompanhar seu produto sem depender de CLI (ver 5.5) |

---

# 6. Dia 2 — Manutenção

## 6.1 Rede
*(responsável: Pessoa A)*

> **Pergunta:** Como perceber falhas de rede antes do usuário?
> **Recomendação:** Alertas de DNS e certificados e revisão das NetworkPolicies.

**Conceito**: alertar erros de DNS (CoreDNS) e expiração de certificados antes de virarem
incidente; revisar NetworkPolicies a cada novo fluxo; atualizar CNI e Gateway primeiro em
homologação, porque uma falha neles afeta todos os produtos; usar o *traffic splitting* nativo da
Gateway API como mecanismo de canary (ver 6.6)

**Vale para**: ambos

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| O upstream do NGINX guarda o IP antigo até o `web` ser reiniciado | O Service dá um endereço estável; alertas de DNS e de certificado; NetworkPolicies revisadas |

**Referências**: [1], [2]

## 6.2 Armazenamento
*(responsável: Pessoa A)*

> **Pergunta:** O backup realmente restaura?
> **Recomendação:** Só se for testado: restore ensaiado antes de qualquer upgrade.

**Conceito**: backup do etcd e dos volumes com **restore testado** periodicamente em homologação;
monitorar capacidade e expandir o PVC antes de encher; upgrades *major* de banco com procedimento
próprio (dump/restore ou operador). Testar o restore consome tempo e ambiente, mas é o que valida
o RPO/RTO.

**Vale para**: ambos (backup do etcd: on-prem; em cloud o provedor cuida do control plane)

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| A troca do Postgres 16 → 16.4 preservou os dados, mas não há backup nem restore testado | Restore ensaiado antes de qualquer upgrade; capacidade do PVC monitorada |

**Referências**: [3], [4], [10], [22]

## 6.3 Disponibilidade
*(responsável: Pessoa B)*

> **Pergunta:** A alta disponibilidade funciona de verdade?
> **Recomendação:** Provando com testes de falha e acompanhando erro e latência.

**Conceito**: testes de falha controlados (derrubar pod, nó, zona) para provar que a HA existe de
verdade, sempre primeiro em homologação; revisão periódica de SLOs e capacidade; alertas baseados
no sintoma que o usuário sente (erro, latência), não só em uso de recurso

**Vale para**: ambos

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Testes de falha manuais mostraram que nem tudo volta sozinho | Testes periódicos de queda de Pod, nó e zona; alertas por erro e latência |

**Referências**: [5]

## 6.4 Permissões
*(responsável: Pessoa B)*

> **Pergunta:** Os acessos e segredos de hoje ainda fazem sentido?
> **Recomendação:** Auditoria de RBAC, rotação de segredos e imagens escaneadas.

**Conceito**: auditoria periódica de RBAC com audit logs (permissões acumulam com o tempo, revogar
acesso de quem saiu da equipe), rotação de segredos/certificados, escaneamento contínuo das imagens
e, ao corrigir uma vulnerabilidade, rebuild e novo deploy; preferir pin de imagem por **digest
SHA** em vez de só tag semântica, já que uma tag pode ser sobrescrita e um digest é imutável por
definição

**Vale para**: ambos

Certificados do cluster expiram e precisam de rotina de renovação.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| A senha só muda editando o `.env` e recriando os containers | Rotação pelo cofre, auditoria de RBAC e imagens escaneadas e fixadas por digest |

**Referências**: [7], [20], [21]

## 6.5 Implantação
*(responsável: Pessoa B)*

> **Pergunta:** Como promover e desfazer uma mudança?
> **Recomendação:** Promoção por pull request e rollback com git revert.

**Conceito**: promoção de versão entre ambientes por pull request, nunca por alteração manual no
cluster; rollback rastreável por `git revert`; manter catálogo de versões e um responsável (owner)
por produto e por componente da plataforma, para saber rapidamente de quem é o quê quando algo
quebra

**Vale para**: ambos

O Helm mantém o histórico de cada release; com GitOps, o rollback é feito revertendo o commit,
para o Git continuar sendo a fonte da verdade.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Ninguém registra quem mudou o quê | Nova versão por pull request; rollback por `git revert` |

**Referências**: [8], [12]

## 6.6 Manutenibilidade — o plano de atualização (seção mais forte do documento)
*(responsável: Pessoa A)*

> **Pergunta:** Como atualizar sem derrubar o serviço?
> **Recomendação:** Por camadas, uma versão por vez, com rolling update e rollback definido.

**As 4 camadas**

| Camada | Risco principal |
|---|---|
| Cluster | incompatibilidade de versão, APIs removidas |
| Addons | quebra de rede/volumes de todo o cluster |
| Aplicações | regressão de funcionalidade |
| Dados | perda/corrupção irreversível |

**Sequência**: preparar → proteger (backup) → testar fora de produção → control plane → workers
(cordon/drain [26]) → addons → validar → registrar. Regra de version skew: uma versão menor por vez [9].

**Opções e trade-offs - Estratégia de deploy (★ a decisão principal do trabalho)**

| Opção | Prós | Contras |
|---|---|---|
| Recreate | simples, sem convivência de versões | causa downtime |
| Rolling update | sem downtime, nativo | duas versões convivem |
| Blue/Green | rollback instantâneo | dobra recursos temporariamente |
| Canary (via Gateway API) | risco mínimo, detecta cedo | exige roteamento/métricas |

**Vale para**: ambos

**Escolha da dupla**: Rolling update como padrão, por não ter downtime e ser nativo; Canary via
Gateway API nos produtos críticos. Blue/Green só quando o rollback instantâneo justificar o custo
dobrado.

**Guess Game — antes e depois**

| Antes (Docker Compose) | Depois (Kubernetes, nesta proposta) |
|---|---|
| Componentes atualizados um a um no `.env`; o backend precisou de `restart` após o banco | Upgrade em 4 camadas, rolling update por padrão e canary nos produtos críticos |

**Referências**: [1], [2], [9], [26]

## 6.7 Tomada de Decisões — Dia 2

| Decisão | Escolha da dupla | Por quê |
|---|---|---|
| **Estratégia de deploy (★)** | Rolling como padrão; Canary nos produtos críticos | Rolling não tem downtime e é nativo; Canary reduz o impacto de uma versão ruim e usa a Gateway API escolhida no Dia 0 (ver 6.6) |

---

# 7. Exemplo: Guess Game

O Guess Game acompanhou este trabalho em dois momentos da disciplina: primeiro containerizado com
Docker Compose (Unidade 1), depois reimplementado em Kubernetes com k3d (Unidade 2) - os dois
servindo de exemplo concreto para boa parte das recomendações acima, sem repetir aqui o conteúdo
dos READMEs de cada entrega.

Pensando nele como "um produto entre vários" na plataforma compartilhada descrita na seção 2: ele
ocuparia o seu próprio namespace, com RBAC e ConfigMap/Secret isolados dos demais produtos (4.4),
rodando atrás do mesmo Ingress/Gateway da plataforma (4.1), com o backend escalando sozinho via
HPA conforme a demanda (5.3) e o Postgres com seu próprio volume persistente e rotina de backup
(4.2/6.2). As decisões "de produto" (como ele empacota e expõe a si mesmo) ficam no seu próprio
Helm Chart (4.5); as decisões "de plataforma" (CNI, controle de acesso, ciclo de atualização)
são compartilhadas com todos os outros produtos e não são dele para escolher.

É também o exemplo mais concreto do ponto central deste documento: o bug de reconexão ao
banco encontrado no laboratório de Docker Compose (o backend não reabre sozinho a conexão após o Postgres
reiniciar) é exatamente o tipo de coisa que um plano de atualização bem feito (6.6) precisa
antecipar - não corrigindo o código da aplicação, mas sabendo, antes de atualizar o banco, que o
backend também vai precisar de um reinício controlado depois.

---

# 8. Conclusão

Se só pudéssemos fazer 3 coisas desta lista inteira, seriam, em ordem:

1. **Backup com restore testado**, de dados e etcd (6.2) - um backup que nunca foi restaurado não
   é um backup de verdade, e sem ele nenhum upgrade é seguro.
2. **Atualizar em camadas, uma versão por vez** (6.6), com ensaio em homologação e rollback
   definido por camada - foi a própria recomendação do professor ("a coisa mais importante do
   Kubernetes é como atualizar").
3. **Padronizar e automatizar** (4.5, 5.1, 5.4 e 5.5): chart-modelo, GitOps com tags imutáveis,
   políticas de admissão e `default-deny`.

As outras recomendações deste documento continuam valendo, mas estas três sustentam todas as
demais: sem elas, mesmo um cluster bem desenhado em Rede, Armazenamento e Permissões fica frágil
na hora em que mais importa, que é precisar mudar alguma coisa.

---

# 9. Referências

_(numerar conforme forem usando no texto acima; lista de partida com base na Biblioteca_Referencias.md -
conferir cada uma antes de citar, ver aquele arquivo para notas de verificação)_

```
[1] THE KUBERNETES AUTHORS. Network Policies. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/services-networking/network-policies/
    Acesso em: 23/12/2026.
[2] THE KUBERNETES AUTHORS. Gateway API. gateway-api.sigs.k8s.io.
    Disponível em: https://gateway-api.sigs.k8s.io/docs
    Acesso em: 23/12/2026.
[3] THE KUBERNETES AUTHORS. Persistent Volumes. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
    Acesso em: 23/12/2026.
[4] THE KUBERNETES AUTHORS. Storage Classes. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/storage/storage-classes/
    Acesso em: 23/12/2026.
[5] THE KUBERNETES AUTHORS. Pod Disruption Budgets. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/tasks/run-application/configure-pdb/
    Acesso em: 23/12/2026.
[6] THE KUBERNETES AUTHORS. Vertical Pod Autoscaling. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/
    Acesso em: 23/12/2026.
[7] THE KUBERNETES AUTHORS. RBAC Good Practices. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/security/rbac-good-practices/
    Acesso em: 23/12/2026.
[8] HELM AUTHORS. Helm Documentation.
    Disponível em: https://helm.sh/docs/
    Acesso em: 23/12/2026.
[9] THE KUBERNETES AUTHORS. Version Skew Policy. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/releases/version-skew-policy/
    Acesso em: 23/12/2026.
[10] THE KUBERNETES AUTHORS. Change the Access Mode of a PersistentVolume to ReadWriteOncePod.
    Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/change-pv-access-mode-readwriteoncepod/
    Acesso em: 23/12/2026.
[11] THE KUBERNETES AUTHORS. Explore Validating and Mutating Admission Policies.
    Disponível em: https://kubernetes.io/docs/tutorials/cluster-management/admission-policies/
    Acesso em: 23/12/2026.
[12] ARGOPROJ. Argo CD Documentation.
    Disponível em: https://argo-cd.readthedocs.io/en/stable/
    Acesso em: 23/12/2026.
[13] THE KUBERNETES AUTHORS. ConfigMap. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/configuration/configmap/
    Acesso em: 23/12/2026.
[14] THE KUBERNETES AUTHORS. Taints and Tolerations. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
    Acesso em: 23/12/2026.
[15] THE KUBERNETES AUTHORS. Pod Topology Spread Constraints. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/
    Acesso em: 23/12/2026.
[16] THE KUBERNETES AUTHORS. Horizontal Pod Autoscaling. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
    Acesso em: 23/12/2026.
[17] THE KUBERNETES AUTHORS. Options for Highly Available Topology. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/
    Acesso em: 23/12/2026.
[18] THE KUBERNETES AUTHORS. Pod Security Standards. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/security/pod-security-standards/
    Acesso em: 23/12/2026.
[19] THE KUBERNETES AUTHORS. Good practices for Kubernetes Secrets. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
    Acesso em: 23/12/2026.
[20] CENTER FOR INTERNET SECURITY. CIS Kubernetes Benchmark.
    Disponível em: https://www.cisecurity.org/benchmark/kubernetes
    Acesso em: 23/12/2026.
[21] NATIONAL SECURITY AGENCY; CYBERSECURITY AND INFRASTRUCTURE SECURITY AGENCY. Kubernetes
    Hardening Guidance v1.2, ago/2022.
    Disponível em: https://media.defense.gov/2022/Aug/29/2003066362/1/1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF
    Acesso em: 23/12/2026. (aberta manualmente no navegador - bloqueia acesso automatizado)
[22] VMWARE TANZU / VELERO AUTHORS. Velero Documentation.
    Disponível em: https://velero.io/docs/
    Acesso em: 23/12/2026.
[23] THE FLUX PROJECT. Flux Documentation.
    Disponível em: https://fluxcd.io/flux/
    Acesso em: 23/12/2026.
[24] AMAZON WEB SERVICES. EKS Best Practices Guide.
    Disponível em: https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html
    Acesso em: 23/12/2026.
[25] BEYER, B.; JONES, C.; PETOFF, J.; MURPHY, N. R. Site Reliability Engineering. Google /
    O'Reilly Media, 2016.
    Disponível em: https://sre.google/sre-book/preface/
    Acesso em: 23/12/2026.
[26] THE KUBERNETES AUTHORS. Safely Drain a Node. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/
    Acesso em: 23/12/2026.
[27] THE KUBERNETES AUTHORS. Resource Quotas. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/policy/resource-quotas/
    Acesso em: 23/12/2026.
[28] THE KUBERNETES AUTHORS. Limit Ranges. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/policy/limit-range/
    Acesso em: 23/12/2026.
[29] THE KUBERNETES AUTHORS. Node Autoscaling. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/
    Acesso em: 23/12/2026.
[30] THE KUBERNETES AUTHORS. Securing a Cluster. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/
    Acesso em: 23/12/2026.
[31] F5 NGINX. NGINX Gateway Fabric Documentation.
    Disponível em: https://docs.f5.com/nginx-gateway-fabric/2/ (documentação migrada de
    docs.nginx.com para docs.f5.com após a aquisição da NGINX pela F5)
    Acesso em: 23/12/2026.
```

---

# 10. Organograma Final

_(inserir aqui a versão final/completa do organograma "Dia 0,1,2: obrigatório vs. escolha" -
artefato já publicado em: https://claude.ai/artifact/RmJGEGmEyPZZFWH4cQ6DFK - exportar como
imagem e colar nesta página, ou pedir pra gerar uma versão estática pro PDF)_
