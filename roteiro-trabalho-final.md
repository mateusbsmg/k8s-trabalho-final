# Laboratório: Trabalho Final em Dupla – Boas Práticas de Kubernetes

Unidade II · Dia 0 (design), Dia 1 (instalação), Dia 2 (manutenção) · 30 pontos · vence **quinta-feira, 24/12, às 23:59** · meta: entregar **23/12**

> Versão em Markdown gerada a partir de `roteiro-trabalho-final.html` (inclui as adições feitas
> após cruzar o conteúdo com os slides de `02_Orquestração`). O desenho SVG da arquitetura de
> referência (Passo 2) só existe na versão HTML — aqui ele é descrito em texto.

## 0. O que o trabalho pede (e o que o professor reforçou na aula)

Neste trabalho você **não implementa nada**. Você escreve uma **proposta de boas práticas** e a explica em vídeo. O enunciado, resumido:

| Item | Exigência |
|---|---|
| Grupo | O enunciado diz **4 pessoas**, uma entrega por grupo. **Confirmado com o professor: faremos em dupla** |
| Fases | Dia 0 (design), Dia 1 (instalação), Dia 2 (manutenção) |
| Aplicabilidade | Cada recomendação deve indicar se vale para on-premises, cloud ou ambos |
| Temas obrigatórios | Rede · Armazenamento · Disponibilidade · Gestão de permissões · Facilidade de implantação · Manutenibilidade |
| Entrega 1 | PDF com a proposta e **referências bibliográficas verificáveis** |
| Entrega 2 | Vídeo de **15 minutos** (YouTube não listado, Drive etc.), com o **link na primeira página do PDF** |
| Avaliação | organização, profundidade técnica, clareza das recomendações, coerência das decisões, referências verificáveis (no texto e na apresentação) |

### O que o professor disse (anote isto, vale como "critério oculto")

- **Dia 0:** "tudo aquilo que, se você não pensar antes, vai dar problema depois."
- **Dia 1:** "o que você precisa ter preparado para conseguir fazer o deployment."
- **Dia 2:** "o que você precisa para que essa estrutura continue funcionando."
- Kubernetes é pensado para **vários produtos**, então é preciso **padronização**: como padronizo, como coloco, como atualizo.
- **"A coisa mais importante do Kubernetes é como atualizar."** Planejar para atualização afeta todos os níveis.
- "O objetivo é manter **um Kubernetes**, e não manter **um software no Kubernetes**."
- Pode usar a Atividade 2 (Guess Game) como **exemplo**, e o desenho de arquitetura é opcional, mas ilustra. Sem um exemplo, o texto "vira uma lista de coisas importantes" e fica difícil de conectar.

> **Consequência prática:** o jogo é o *exemplo* que ilustra cada recomendação. O assunto do trabalho é o *cluster*. E o **Dia 2, com foco em atualização**, deve ser a parte mais forte do documento e do vídeo.

## Cronograma e divisão da dupla

Este trabalho vence no mesmo dia da Atividade 2. As duas precisam andar em paralelo.

| Dia | Atividade 2 (individual) | Trabalho final (dupla) |
|---|---|---|
| **Sáb 19/12** | — | Passo 1: confirmar com o professor, dividir temas entre A e B, definir cenário |
| **Dom 20/12** | Passos 1 a 3 | Passo 2 e 3: cada pessoa pesquisa seu tema e **abre** as referências |
| **Seg 21/12** | Passos 4 a 7 | Passos 4 a 6: cada uma escreve o rascunho dos seus 3 temas; B começa pelo plano de atualização (Passo 5) |
| **Ter 22/12** | **Entrega da Atividade 2** | Passo 7 e 8: juntar, revisar coerência, gerar PDF |
| **Qua 23/12** | folga | Passos 9 e 10: gravar o vídeo, subir, colocar o link no PDF e **entregar** |
| Qui 24/12 | — | Só se algo der errado (prazo 23:59) |

### Divisão dos temas entre a dupla (Pessoa A e Pessoa B)

**Divisão revisada para eliminar pontos de contato entre as duas pessoas** (a divisão original
cruzava Rede/Armazenamento com Manutenibilidade - a atualização depende de NetworkPolicy não
bloquear o drain e de backup/restore já feito, então a única forma de zerar isso é colocar Rede +
Armazenamento + Manutenibilidade na mesma pessoa). Critério: a pessoa A cuida do **bloco técnico
mais pesado** (inclui a decisão mais valorizada, a estratégia de atualização); a B cuida de um
bloco tecnicamente mais leve, mas assume **toda a logística** do trabalho pra compensar.

| Pessoa | Temas (nas 3 fases) | Também é responsável por | Por que esse bloco combina |
|---|---|---|---|
| **A** | 4.1 Rede · 4.2 Armazenamento · 4.6 Manutenibilidade | nada além dos próprios temas - bloco 100% técnico | A atualização (Dia 2 de Manutenibilidade) depende de rede (drenar nó sem bloquear tráfego) e de dados (backup antes de atualizar) - juntando os três, nenhuma decisão de A depende do que a B escreveu |
| **B** | 4.3 Disponibilidade · 4.4 Gestão de permissões · 4.5 Facilidade de implantação | introdução e premissas (Passo 1), desenho da arquitetura (Passo 2), matriz resumo e estrutura do PDF (Passo 7), consolidação das referências (Passo 6), geração do PDF, **e gravação/upload do vídeo** | Disponibilidade, permissões e implantação não dependem de rede nem de armazenamento pra fazer sentido sozinhas. Em troca de ficar com o bloco tecnicamente mais leve, a B assume toda a logística do trabalho |

Como o trabalho é cruzado (3 fases × 6 temas), cada pessoa escreve **seus 3 temas nas três fases**
e depois cada uma **lê e revisa o que a outra escreveu** (Passo 8) - mas com essa divisão,
**nenhuma decisão de uma pessoa depende de uma escolha da outra**. Isso é diferente da divisão
original por proteção/operação, que cruzava justamente nesses três pontos.

> **Dupla em vez de grupo de 4:** confirmado com o professor (guardar a resposta por escrito como evidência).

- [x] Professor confirmou que a dupla é aceita (guardei a resposta)
- [ ] Divisão de temas entre A e B combinada
- [ ] Pasta compartilhada (Drive) ou repositório criado para o documento
- [ ] Data e horário da gravação do vídeo marcados

## Passo 1 · Definir o cenário e as premissas

**Por quê:** boas práticas "no vácuo" viram uma lista. As decisões precisam ter um contexto para serem coerentes entre si (um dos critérios de avaliação).

Escrevam em meia página, no início do PDF:

| Premissa | Sugestão (ajustem) |
|---|---|
| Quem usa o cluster | uma organização com **vários produtos** e várias equipes (o jogo é um deles) |
| Tipo de ambiente | vamos tratar **on-premises e cloud**, e marcar cada recomendação |
| Ambientes | desenvolvimento, homologação e produção, separados |
| Criticidade | produção com meta de disponibilidade (ex.: SLO de 99,9%), a justificar |
| Caso ilustrativo | Guess Game: frontend React/NGINX, backend Flask, Postgres (Atividade 2) |

> **Entenda:** "On-premises" significa que vocês operam tudo: hardware, rede, armazenamento, control plane. Em "cloud" a maior parte disso vira serviço gerenciado (EKS, GKE, AKS), mas aparecem outros problemas: custo, limites de IP, dependência do provedor. A diferença entre os dois é justamente o que o enunciado quer que vocês marquem.

**✔ Como conferir**
- Alguém de fora da dupla consegue ler a seção de premissas e dizer, em uma frase, para que cenário a proposta vale?
- Toda recomendação posterior é compatível com essas premissas? (por exemplo, não recomendar autoscaling de nós em on-prem sem explicar a limitação)

## Passo 2 · A arquitetura de referência (o desenho)

O desenho é opcional, mas o professor disse que ajuda. Ele mostra o **cluster** como plataforma que hospeda vários produtos, com o Guess Game como um deles, e marca em que fase cada camada aparece (ver o SVG na versão HTML). Resumo das camadas:

1. **Entrada:** Usuários → LB + Ingress/Gateway (TLS via cert-manager, DNS) — *Dia 1 · Rede*
2. **Control plane (HA):** 3 nós, etcd com quórum ímpar; on-prem você opera, em cloud o provedor gerencia; RBAC, audit log, criptografia de Secrets — *Dia 0 · Design de HA e acesso*
3. **Workers em múltiplas zonas/racks:** Zona A, Zona B, Zona C (crescimento via autoscaler em cloud ou reserva em on-prem), cada uma com CNI/CSI/kubelet — *Dia 0 · Topologia e capacidade*
4. **Namespaces por produto:** `guess-game` (frontend, backend+HPA, Postgres+PVC), `produto-B`, `produto-C`, cada um com quota/limitrange/NetworkPolicy — *Dia 1 · Multi-produto*
5. **Plataforma compartilhada:** GitOps (Argo CD/Flux), registry, CI, observabilidade (Prometheus/Grafana/logs), backup (Velero + backup do etcd)
6. **Ciclo de atualização:** dev → homologação → produção; cluster (1 versão menor por vez), addons, aplicações, dados — *Dia 2 · o centro do trabalho*

### Como ler o desenho

1. **Entrada:** o tráfego passa por um balanceador e um Ingress/Gateway com TLS. É a única porta de entrada.
2. **Control plane em HA:** três nós e etcd com quórum. Em cloud, o provedor opera isso.
3. **Workers em várias zonas:** a falha de uma zona ou rack não derruba o serviço.
4. **Namespaces por produto:** cada produto tem quota, regras de rede e permissões próprias. O Guess Game é um deles, usado como exemplo.
5. **Plataforma compartilhada:** GitOps, observabilidade e backup servem a todos os produtos. É isso que o professor chama de padronização.
6. **Ciclo de atualização:** a base do Dia 2, detalhada no Passo 5.

> **Dica para o vídeo:** mostre esse desenho no começo e volte a ele em cada fase: "agora estamos falando desta camada". Isso conecta as recomendações, como o professor pediu.

**✔ Como conferir**
- Cada camada do desenho aparece depois em pelo menos uma recomendação do documento (e vice-versa)?
- O desenho deixa claro o que muda entre on-prem (você opera o control plane) e cloud (o provedor opera)?

## Passo 3 · Método para escrever cada recomendação

A avaliação cobra "clareza", "coerência" e "profundidade". Isto é o que impede o texto de virar uma lista solta: **toda recomendação segue o mesmo molde.**

| Campo | Pergunta que responde | Exemplo |
|---|---|---|
| Recomendação | O que fazer? | "Aplicar NetworkPolicy `default-deny` em cada namespace" |
| Fase | Dia 0, 1 ou 2? | Dia 1 |
| Vale para | on-prem, cloud ou ambos? | ambos (exige CNI com suporte a NetworkPolicy) |
| Por quê | Que problema evita? | sem isso, qualquer pod fala com qualquer pod, inclusive com o banco de outro produto |
| Trade-off | O que custa ou limita? | mais trabalho para liberar cada fluxo; erro de regra derruba tráfego legítimo |
| Exemplo | Como seria no Guess Game? | só o backend pode abrir conexão na porta 5432 do Postgres |
| Referência | Onde está documentado? | documentação oficial de Network Policies |

> **Regra de ouro:** sem "por quê" e sem "trade-off" é lista de checklist, e não proposta. Se a dupla não souber explicar o trade-off, provavelmente ainda não entendeu a recomendação. Pesquisem mais.

> **Como entender de verdade:** para cada recomendação que vocês não tenham certeza se entenderam, tentem **explicar em voz alta em 30 segundos** sem olhar. O vídeo de 15 minutos vai exigir exatamente isso.

## Passo 4 · Os 6 temas × 3 fases (o miolo do documento)

Abaixo está o esqueleto com recomendações candidatas, já com aplicabilidade e trade-off. **É um ponto de partida**, e não um texto pronto para colar. A dupla deve validar cada linha contra as referências, ajustar, remover o que não entender e escrever com as suas palavras.

Legenda: **ambos** · **on-prem** · **cloud**

### 4.1 Rede (Pessoa A)

| Fase | Recomendação | Vale | Por quê / trade-off |
|---|---|---|---|
| Dia 0 | Planejar os CIDRs de pods e services sem sobrepor com a rede corporativa, a VPC ou outras redes conectadas | ambos | Mudar CIDR depois normalmente exige recriar o cluster. Trade-off: reservar faixa grande desperdiça endereços; pequena limita o crescimento |
| Dia 0 | Escolher um CNI que suporte NetworkPolicy (ex.: Calico, Cilium) e decidir o modo de rede | ambos | O CNI é difícil de trocar depois. Em cloud, o CNI nativo da VPC dá pods com IP da VPC, mas consome IPs da sub-rede |
| Dia 0 | Decidir como o tráfego externo entra: Ingress ou Gateway API, e qual balanceador. Gateway API é GA desde o Kubernetes 1.28, separa responsabilidades em 3 camadas (GatewayClass/administrador, Gateway/plataforma, HTTPRoute/dev) e é portátil entre implementações (sem annotations proprietárias), suportando multi-protocolo (HTTP, TCP, UDP, gRPC) além do que o Ingress cobre | ambos | On-prem não tem LoadBalancer pronto: precisa de solução como MetalLB ou kube-vip. Em cloud, o serviço de LB do provedor tem custo por unidade. Trade-off do Gateway API: exige instalar CRDs próprias (não vem por padrão no cluster) |
| Dia 1 | Instalar Ingress Controller/Gateway e cert-manager para TLS automático | ambos | Centraliza a entrada e evita um LB por aplicação. Trade-off: ponto único a manter e atualizar |
| Dia 1 | Aplicar NetworkPolicy `default-deny` por namespace e liberar só o necessário | ambos | Reduz movimento lateral em caso de invasão. Trade-off: exige mapear os fluxos de cada produto |
| Dia 1 | Expor apenas o frontend; backend e banco ficam como ClusterIP | ambos | Menor superfície de ataque. *Exemplo:* no Guess Game só o Service do frontend é NodePort |
| Dia 2 | Monitorar latência, erros de DNS (CoreDNS) e uso de IPs; renovar certificados automaticamente | ambos | Falhas de DNS e certificado vencido são causas clássicas de incidente. Trade-off: exige observabilidade já instalada |
| Dia 2 | Revisar NetworkPolicies a cada novo produto e atualizar o CNI seguindo a compatibilidade de versão | ambos | O CNI é componente crítico: atualização errada derruba a rede de todo o cluster. Testar antes em ambiente não produtivo |
| Dia 2 | Usar o *traffic splitting* nativo da Gateway API (peso por `backendRefs`, ex.: 90%/10%) como mecanismo concreto de canary deployment na atualização de aplicações | ambos | Recurso nativo sem annotations proprietárias, ao contrário do Ingress. Conecta diretamente com a estratégia de canary do Dia 2 (Passo 5) |

### 4.2 Armazenamento (Pessoa A)

| Fase | Recomendação | Vale | Por quê / trade-off |
|---|---|---|---|
| Dia 0 | Classificar os dados: stateless, stateful recriável e stateful crítico, com RPO e RTO para cada um | ambos | RPO/RTO definem a estratégia de backup e replicação. Sem isso o design é chute |
| Dia 0 | Decidir onde rodam os bancos: no cluster (operador) ou serviço gerenciado/externo | ambos | Banco gerenciado reduz operação, ao custo de dependência. Banco no cluster dá portabilidade, mas exige backup, upgrade e tuning por sua conta |
| Dia 0 | Escolher a solução de armazenamento: on-prem com CSI (ex.: Ceph/Rook, Longhorn, NFS CSI); cloud com CSI de disco gerenciado | on-prem / cloud | Disco local é rápido, mas preso ao nó. Armazenamento distribuído tolera falha de nó, com custo de complexidade e latência |
| Dia 1 | Criar StorageClasses por perfil (rápido/padrão), usar `WaitForFirstConsumer` e `reclaimPolicy: Retain` para dados críticos | ambos | `WaitForFirstConsumer` cria o volume na zona do pod. `Retain` evita apagar o disco ao deletar o PVC. Trade-off: exige limpeza manual |
| Dia 1 | Especificar o `accessMode` de cada PVC (ReadWriteOnce, ReadOnlyMany, ReadWriteMany ou `ReadWriteOncePod`, este último desde o Kubernetes 1.29, para garantir que só um Pod monte o volume mesmo havendo múltiplos nós) | ambos | Escolher o modo errado permite (ou impede) acesso concorrente de forma incompatível com o que a aplicação espera. Todos os drivers de storage *in-tree* foram depreciados: CSI é hoje a única forma suportada |
| Dia 1 | Instalar o driver CSI, VolumeSnapshotClass e a ferramenta de backup (ex.: Velero) | ambos | Snapshot não é backup se estiver no mesmo domínio de falha. Enviar cópias para fora do cluster |
| Dia 1 | *Exemplo:* o Postgres do Guess Game usa StatefulSet com PVC | ambos | No laboratório o k3s usa `local-path`, que prende o dado ao nó. **Serve para estudo, não para produção.** Dizer isso mostra visão crítica |
| Dia 2 | Fazer backup do etcd e dos volumes, e **testar o restore** periodicamente | ambos | Backup que nunca foi restaurado não é backup. Trade-off: o teste consome tempo e ambiente, mas é o que valida o RPO/RTO |
| Dia 2 | Monitorar capacidade e planejar a expansão de volumes | ambos | Volume cheio derruba o banco. Expansão online depende do driver CSI |
| Dia 2 | Atualizações de versão *major* do banco seguem procedimento próprio (dump/restore ou ferramenta de upgrade) | ambos | Trocar a tag da imagem do Postgres entre versões menores é simples, mas entre majors o formato dos dados muda |

### 4.3 Disponibilidade (Pessoa B)

| Fase | Recomendação | Vale | Por quê / trade-off |
|---|---|---|---|
| Dia 0 | Definir SLOs (ex.: disponibilidade e latência) e derivar o design deles | ambos | Cada "9" a mais de disponibilidade custa mais caro. O objetivo precisa ser explícito |
| Dia 0 | Control plane com 3 nós (etcd com quórum ímpar) e workers em pelo menos 2 ou 3 zonas/racks | on-prem / cloud | Em cloud, o control plane gerenciado já é HA, mas é preciso distribuir os workers. Trade-off: mais nós, mais custo |
| Dia 0 | Planejar capacidade com folga para absorver a perda de um nó ou zona durante manutenção | ambos | Sem folga, drenar um nó para atualizar derruba serviço. É o que liga disponibilidade a manutenção |
| Dia 0 | Usar taints e tolerations, combinados com node pools, para isolar cargas sensíveis em nós dedicados | ambos | Evita que um pod comum seja agendado num nó reservado (ex.: para o banco). Trade-off: mais um mecanismo de política para manter consistente entre produtos |
| Dia 1 | Aplicações com mais de uma réplica, readiness/liveness probes e `requests/limits` definidos | ambos | Probes tiram pods doentes do tráfego. `requests` é pré-requisito para o HPA e para o agendador. *Exemplo:* backend com 2 a 6 réplicas. Atenção à consequência de cada limite: estourar o limite de **CPU** causa *throttle* (desempenho degradado); estourar o limite de **memória** causa **OOM kill** do container (e possível eviction do nó) - vimos isso de verdade na Atividade 2, forçando um estouro de memória controlado no backend e no Postgres |
| Dia 1 | PodDisruptionBudget e `topologySpreadConstraints` (ou anti-affinity) | ambos | O PDB limita quantos pods saem ao mesmo tempo em manutenção. O spread evita todas as réplicas no mesmo nó. Trade-off: PDB muito restritivo pode travar um `drain` |
| Dia 1 | HPA para cargas variáveis; autoscaler de nós em cloud, capacidade reservada em on-prem; avaliar também o **VPA (Vertical Pod Autoscaler)**, que redimensiona o próprio Pod (requests/limits) em vez da contagem de réplicas | ambos (nós: cloud) | HPA escala pods, mas se não há nós, os pods ficam Pending. Em on-prem não há nós "infinitos". VPA e HPA por CPU/memória não devem ser combinados no mesmo recurso sem cuidado, pois podem conflitar entre si |
| Dia 1 | Configurar também a **StartupProbe**, ao lado de Liveness e Readiness, para dar tempo de o container iniciar antes das outras sondas começarem | ambos | Reduz a necessidade de `initialDelaySeconds` alto. Alerta do professor: **"não utilize o Liveness e o Readiness como o mesmo endpoint! Isso leva ao comportamento de 'cabeça na trincheira'"** |
| Dia 2 | Testar falhas de forma controlada (derrubar pod, nó, zona) e validar o comportamento | ambos | Prova que a HA existe de verdade. Fazer primeiro em homologação |
| Dia 2 | Revisar capacidade e SLOs periodicamente; alertar sobre sintomas (erro, latência) e não só sobre recursos | ambos | Alertas baseados em causa geram ruído. Alertas baseados no que o usuário sente geram ação |

### 4.4 Gestão de permissões (Pessoa B)

| Fase | Recomendação | Vale | Por quê / trade-off |
|---|---|---|---|
| Dia 0 | Definir o modelo de identidade: autenticação via OIDC/SSO corporativo, e não usuários e certificados estáticos | ambos | Centraliza entrada e saída de pessoas. Em cloud, integra com o IAM do provedor |
| Dia 0 | Desenhar o modelo de tenancy: um namespace (ou mais) por produto/equipe, com papéis padronizados | ambos | É a base da padronização. Trade-off: namespaces isolam por política, não por hardware |
| Dia 0 | Decidir a gestão de segredos: Secret nativo com criptografia em repouso, ou integração com cofre/KMS (Vault, External Secrets, KMS do provedor). Usar **ConfigMap** para toda configuração não sensível (o mecanismo padrão de desacoplamento ao lado do Secret) | ambos | Por padrão, Secrets ficam apenas em base64 no etcd, sem criptografia. *No laboratório a senha está em YAML, o que é só didático*. Misturar configuração comum dentro de Secret dificulta auditoria |
| Dia 1 | RBAC com menor privilégio: `Role` por namespace, evitar `cluster-admin` e wildcards | ambos | Limita o estrago de uma credencial vazada. Trade-off: mais papéis para manter |
| Dia 1 | ServiceAccount dedicada por aplicação; desabilitar o token automático quando não for necessário | ambos | Evita que um pod comprometido tenha acesso à API do Kubernetes sem precisar |
| Dia 1 | Aplicar Pod Security Standards (nível *baseline* ou *restricted*) e políticas de admissão (Kyverno ou Gatekeeper, ou nativamente **ValidatingAdmissionPolicy** - GA desde o Kubernetes 1.30 - e **MutatingAdmissionPolicy** - Stable desde o 1.36 -, baseadas em CEL) | ambos | Impede contêiner privilegiado. Trade-off: algumas imagens precisam ser ajustadas. As políticas nativas via CEL evitam a latência e a dependência de um webhook externo (Kyverno/Gatekeeper), ao custo de uma linguagem de expressão menos familiar |
| Dia 2 | Auditar RBAC periodicamente, habilitar audit logs e revogar acesso de quem saiu da equipe | ambos | Permissões acumulam com o tempo. Auditoria evita acesso esquecido |
| Dia 2 | Rotacionar segredos e certificados; escanear imagens por vulnerabilidades no pipeline; preferir pin de imagem por **digest SHA** em vez de só tag semântica | ambos | Segredo que nunca muda é um risco permanente. Certificados do cluster expiram e precisam de rotina. Tag pode ser sobrescrita; digest é imutável por definição |

### 4.5 Facilidade de implantação (Pessoa B)

| Fase | Recomendação | Vale | Por quê / trade-off |
|---|---|---|---|
| Dia 0 | Padronizar o empacotamento (Helm ou Kustomize), convenções de labels e a estrutura do repositório | ambos | Sem padrão, cada produto vira um caso especial. *Exemplo:* o Guess Game tem manifestos e, como bônus, um chart Helm em `/k8s` |
| Dia 0 | Provisionar o cluster como código: on-prem com kubeadm/Kubespray/Cluster API; cloud com Terraform e serviço gerenciado | on-prem / cloud | Cluster reproduzível permite recriar em caso de desastre e testar upgrades em cópias |
| Dia 0 | Git como fonte da verdade e separação de ambientes (dev, homologação, produção) | ambos | Base para auditoria e rollback |
| Dia 1 | Adotar GitOps (Argo CD ou Flux) e um registry de imagens; usar tags imutáveis (nunca `latest`) | ambos | O estado do cluster passa a ser o do Git. Tag imutável garante saber o que está em execução. Trade-off: curva de aprendizado |
| Dia 1 | Pipeline de CI que constrói, testa, escaneia e publica imagens; CD faz a promoção entre ambientes | ambos | *Exemplo:* exigência da Atividade 2, que as imagens estejam no Docker Hub, sem precisar de rebuild |
| Dia 2 | Promover versões por pull request e reverter por `git revert` | ambos | Rollback rastreável e revisado. Trade-off: exige disciplina de não alterar o cluster à mão |
| Dia 2 | Manter catálogo de versões e dono (owner) de cada produto e componente | ambos | Quando algo quebra, é preciso saber de quem é e em que versão está |

### 4.6 Manutenibilidade (Pessoa A)

| Fase | Recomendação | Vale | Por quê / trade-off |
|---|---|---|---|
| Dia 0 | Definir a política de versões: manter-se dentro das versões suportadas do Kubernetes e planejar o calendário de upgrades | ambos | O projeto só dá suporte às versões mais recentes. Conferir a regra vigente em kubernetes.io/releases. Ficar parado vira dívida técnica e risco de segurança |
| Dia 0 | Definir janelas de manutenção, responsáveis, plano de rollback e runbooks | ambos | Manutenção sem dono e sem plano de volta é a que gera incidente |
| Dia 0 | Escolher a estratégia de nós: on-prem com atualização em rolling (drain/cordon) ou nós imutáveis; cloud com node pools gerenciados | on-prem / cloud | Nós imutáveis reduzem divergência de configuração. Trade-off: exigem automação de imagem |
| Dia 1 | Instalar observabilidade desde o início: métricas (Prometheus/Grafana), logs centralizados, alertas | ambos | Sem isso, não dá para saber se o upgrade deu certo. Trade-off: consome recursos do cluster |
| Dia 1 | Definir ResourceQuota e LimitRange por namespace | ambos | Impede que um produto consuma o cluster inteiro. Essencial em ambiente multi-produto |
| Dia 2 | **Seguir o plano de atualização em camadas (Passo 5)** | ambos | É o coração do trabalho segundo o professor |
| Dia 2 | Detectar APIs depreciadas antes do upgrade (ex.: ferramentas como Pluto ou kubent) | ambos | Manifestos com APIs removidas quebram após o upgrade. Verificar antes |
| Dia 2 | Revisar custos, limpar recursos órfãos e documentar incidentes (post-mortem sem culpa) | ambos | Aprendizado contínuo e controle de custo, em especial em cloud |

> **Antes de aceitar qualquer linha acima:** estas recomendações foram montadas a partir de práticas amplamente conhecidas, mas o trabalho exige referência verificável. Para cada linha, o responsável deve **achar o trecho da documentação que a sustenta** (Passo 6) e conferir se a afirmação é verdadeira para a versão atual. Se não achar a fonte, remova ou reformule.

**✔ Como conferir**
- Cada tema tem recomendações nas **três** fases?
- Toda linha tem "Vale para" preenchido e uma justificativa?
- Há pelo menos um trade-off real por tema (algo que a recomendação custa)?
- O Guess Game aparece como exemplo em cada tema, sem dominar o texto?

## Passo 5 · Dia 2 em profundidade: o plano de atualização

O professor foi direto: "a coisa mais importante do Kubernetes é como atualizar". Esta seção deve ser a mais densa do PDF e a maior do vídeo (cerca de 5 minutos).

### 5.1 O que precisa ser atualizado: quatro camadas

| Camada | Exemplos | Risco principal | Como o laboratório ilustra |
|---|---|---|---|
| **1. Cluster** | control plane, kubelet dos nós, versão do Kubernetes | incompatibilidade de versão, APIs removidas | (fora do escopo do lab; mencionar o conceito) |
| **2. Addons** | CNI, CSI, ingress controller, CoreDNS, metrics-server, cert-manager | quebra de rede ou de volumes de todo o cluster | o metrics-server do k3s alimenta o HPA |
| **3. Aplicações** | backend, frontend (tags de imagem) | regressão de funcionalidade | `kubectl set image`, `rollout undo`, `helm upgrade --set tag=` |
| **4. Dados** | Postgres, esquemas, formato de dados entre versões *major* | perda ou corrupção de dados (irreversível) | troca de `postgres:16` para `16.4` do StatefulSet |

### 5.2 Sequência recomendada de um upgrade de cluster

1. **Preparar:** ler as notas de versão e a lista de depreciações; rodar a verificação de APIs obsoletas; conferir compatibilidade dos addons com a nova versão.
2. **Proteger:** backup do etcd e dos volumes; confirmar que o restore já foi testado; anunciar a janela de manutenção.
3. **Testar fora de produção:** repetir todo o processo no ambiente de desenvolvimento e homologação (idealmente, um cluster recriado a partir do código).
4. **Atualizar o control plane** antes dos workers. Em cloud, é uma operação do provedor; em on-prem, siga o procedimento da ferramenta (ex.: `kubeadm upgrade`).
5. **Atualizar os workers aos poucos:** `cordon` + `drain` de um nó (ou de um grupo) por vez, respeitando PDB, atualizar, devolver ao serviço, validar.
6. **Atualizar os addons** na ordem recomendada pela documentação de cada um.
7. **Validar:** métricas, alertas, testes de fumaça das aplicações, SLOs.
8. **Registrar:** o que foi feito, o que deu errado, o que mudar na próxima vez.

> **Regra de versão (verificar na doc):** a política de *version skew* do Kubernetes limita a diferença entre control plane e kubelet, e o upgrade com kubeadm acontece **uma versão menor por vez**. Não se pula de uma versão menor para duas à frente. Conferir os números exatos na documentação da versão em uso, pois eles mudam entre releases.

### 5.3 Estratégias de atualização de aplicação

| Estratégia | Como funciona | Vantagem | Trade-off |
|---|---|---|---|
| Recreate (nativa) | para todos os pods da versão antiga, só depois sobe a versão nova | simples, sem convivência de versões | causa downtime - só serve quando a aplicação não tolera duas versões rodando juntas |
| Rolling update (padrão) | troca pods aos poucos, mantendo alguns antigos até os novos ficarem Ready | sem downtime, simples, nativo | duas versões convivem por um tempo; exige compatibilidade entre elas |
| Blue/Green | sobe a versão nova inteira ao lado e troca o tráfego | rollback instantâneo | dobra os recursos temporariamente |
| Canary | envia uma pequena parte do tráfego para a versão nova (na prática, via peso nativo da Gateway API - ver 4.1) | detecta problemas com impacto pequeno | exige mecanismo de roteamento e métricas boas |

*Exemplo do laboratório:* a atualização do backend do Guess Game usa rolling update. O Deployment mantém pods antigos até os novos passarem na readinessProbe, e `rollout undo` faz o rollback.

### 5.4 Padronização para vários produtos

- Um **modelo único** de chart/manifesto, com campos que cada produto personaliza (imagem, réplicas, recursos).
- **Mesmas probes, labels e políticas** exigidas por política de admissão: o que não cumpre o padrão não entra.
- **Calendário de upgrade comunicado** às equipes, com ambiente de teste disponível para elas validarem seus produtos antes.
- **Responsável identificado** por produto e por componente da plataforma.

**✔ Como conferir**
- Alguém lendo só esta seção consegue responder: "o que atualizar, em que ordem, como testar e como voltar atrás?"
- As quatro camadas aparecem com o risco de cada uma?
- Há uma frase explícita sobre **o plano de rollback**, incluindo o caso dos dados, que normalmente não voltam?
- O texto distingue on-prem (você faz o upgrade do control plane) de cloud (o provedor faz, mas você faz os nós e os addons)?

## Passo 6 · Referências verificáveis

**Por quê:** "uso de referências verificáveis" está nos critérios, no texto e na apresentação. Verificável significa que o professor consegue abrir e encontrar a afirmação.

> **Importante: confira você mesma(o).** A lista abaixo são fontes reais e conhecidas, para vocês começarem. Mas **ninguém abriu cada link ainda** (nem quem escreveu o roteiro, nem a IA que ajudou a revisar - sem acesso a internet nesta revisão), e endereços mudam. Antes de citar, abram cada URL, confirmem que a página existe, que diz o que vocês afirmam, e anotem a **data de acesso**. Se algum link falhar, procurem o mesmo título no site da organização.

| Tema | Fonte para procurar | Onde está (verificar) |
|---|---|---|
| Geral / produção | Kubernetes Documentation: "Production environment" | kubernetes.io/docs/setup/production-environment/ |
| Versões e upgrade | Kubernetes: "Version Skew Policy"; "Upgrading kubeadm clusters"; "Releases" | kubernetes.io/releases/version-skew-policy/ · kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/ |
| Rede | Kubernetes: "Network Policies"; "Services, Load Balancing and Networking"; "Gateway API" | kubernetes.io/docs/concepts/services-networking/ |
| Armazenamento | Kubernetes: "Persistent Volumes", "Storage Classes", "Volume Snapshots" | kubernetes.io/docs/concepts/storage/ |
| Backup do etcd | Kubernetes: "Operating etcd clusters for Kubernetes" | kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/ |
| Disponibilidade | Kubernetes: "Pod Disruption Budgets", "Pod Topology Spread Constraints", "Horizontal Pod Autoscaling", "Highly Available Topology" | kubernetes.io/docs/tasks/run-application/configure-pdb/ · kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/ |
| Permissões | Kubernetes: "RBAC Good Practices", "Pod Security Standards", "Good practices for Kubernetes Secrets" | kubernetes.io/docs/concepts/security/ |
| Segurança (guias) | NSA/CISA: *Kubernetes Hardening Guide*; CIS: *CIS Kubernetes Benchmark* | buscar pelo título nos sites da NSA/CISA e do Center for Internet Security |
| Cloud | AWS: *EKS Best Practices Guide*; guias equivalentes do GKE e do AKS | aws.github.io/aws-eks-best-practices/ · documentação do provedor |
| Implantação / GitOps | Documentação do Helm, do Argo CD e do Flux | helm.sh/docs · argo-cd.readthedocs.io · fluxcd.io/docs |
| Backup de aplicações | Documentação do Velero | velero.io/docs |
| Operação / confiabilidade | Beyer et al., *Site Reliability Engineering*, O'Reilly, 2016 (SLOs, alertas, post-mortem) | livro; o texto completo é publicado pelo Google em sre.google/books |
| Livro de apoio | Burns, Beda, Hightower, Evenson, *Kubernetes: Up and Running*, O'Reilly (edição que vocês tiverem acesso) | livro; citar edição e ano da cópia consultada |

> **Referências novas**, necessárias por causa dos itens incorporados após cruzar com os slides
> (Gateway API, VPA, ValidatingAdmissionPolicy/MutatingAdmissionPolicy, AccessModes/ReadWriteOncePod,
> taints/tolerations, ConfigMap) ainda não têm fonte sugerida nesta tabela - procurar e adicionar
> na documentação oficial do Kubernetes antes de citar.

### Como citar (formato simples e consistente)

```
[1] THE KUBERNETES AUTHORS. Network Policies. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/services-networking/network-policies/
    Acesso em: dd/mm/2026.
[2] BEYER, B. et al. Site Reliability Engineering. O'Reilly Media, 2016.
```

- No texto, marque a fonte com `[1]`, `[2]` logo depois da afirmação, e não só no fim.
- No vídeo, **diga ou mostre a fonte** quando citar algo importante (o enunciado cobra isso na apresentação).
- Copiem o link da página **específica**, e não só da home do site.

**✔ Como conferir**
- Cada pessoa abriu todos os links que citou, no mesmo dia em que fechou o texto.
- Toda afirmação técnica forte (números, versões, "padrão do Kubernetes é...") tem referência próxima.
- Nenhuma referência foi inventada, adaptada de memória ou copiada sem abrir. Uma referência falsa pesa mais que uma ausente.
- Há pelo menos uma referência por tema e por fase.

## Passo 7 · Estrutura do PDF

| Parte | Conteúdo | Tamanho sugerido |
|---|---|---|
| **Capa (1ª página)** | título, nomes da dupla, disciplina, data e **o link do vídeo**, bem visível | 1 página |
| 1. Introdução e premissas | objetivo, cenário (Passo 1), como ler o documento | 1 página |
| 2. Arquitetura de referência | o desenho do Passo 2 e a leitura dele | 1 página |
| 3. Matriz resumo | tabela 3 fases × 6 temas com as decisões principais e a aplicabilidade | 1 página |
| 4. Dia 0 | os 6 temas, no molde do Passo 3 | 2 a 3 páginas |
| 5. Dia 1 | os 6 temas | 2 a 3 páginas |
| 6. Dia 2 | os 6 temas, com o plano de atualização em destaque (Passo 5) | 3 a 4 páginas |
| 7. Exemplo: Guess Game | como o caso da Atividade 2 ilustra as recomendações (um quadro, não a repetição do README) | 1 página |
| 8. Conclusão | principais decisões e prioridades; o que fazer primeiro | meia página |
| Referências | lista numerada, com data de acesso | 1 página |

A ordem sugerida é **por fase** (Dia 0, 1, 2), cada uma percorrendo os 6 temas, e não por tema, porque é assim que o professor explicou e é mais fácil de acompanhar no vídeo. Se a dupla preferir por tema, a matriz resumo cobre a visão cruzada.

### Matriz resumo (modelo para a página 3)

| Tema | Dia 0 (design) | Dia 1 (instalação) | Dia 2 (manutenção) |
|---|---|---|---|
| Rede | CIDRs, CNI, entrada | Ingress, TLS, default-deny | DNS, certificados, atualizar CNI |
| Armazenamento | RPO/RTO, onde ficam os bancos, CSI | StorageClass, snapshots, Velero | restore testado, capacidade |
| Disponibilidade | SLO, HA, capacidade | réplicas, probes, PDB, HPA | testes de falha, revisão de SLO |
| Permissões | OIDC, tenancy, segredos | RBAC, PSS, admissão | auditoria, rotação |
| Implantação | Helm/Kustomize, IaC, Git | GitOps, CI/CD, tags imutáveis | promoção por PR, rollback |
| Manutenibilidade | política de versões, janelas | observabilidade, quotas | **plano de atualização em camadas** |

> **Dica de PDF:** escrevam em um Google Docs ou Word compartilhado e exportem para PDF no final (Arquivo → Baixar → PDF). Depois de exportar, abram o PDF e **cliquem no link do vídeo** para garantir que ele funciona.

**✔ Como conferir**
- O link do vídeo está na **primeira página** e abre sem pedir login ou permissão (abra em janela anônima).
- O sumário e a numeração de seções estão consistentes.
- O PDF abre bem em outro computador (fontes, tabelas e imagem do desenho legíveis).

## Passo 8 · Revisão final de coerência

"Coerência das decisões propostas" é critério de nota. Em dupla, cada pessoa lê o texto inteiro que a **outra** escreveu, procurando contradições.

| Procure por... | Exemplo de incoerência |
|---|---|
| Decisão que depende de outra não tomada | "usar autoscaling de nós" sem falar de requests/limits ou capacidade em on-prem |
| Recomendação sem aplicabilidade | citar uma ferramenta que só existe em cloud como se valesse para on-prem |
| Dia 1 que contradiz o Dia 0 | Dia 0 escolhe Calico; Dia 1 instala outro CNI |
| Dia 2 que não conecta com Dia 0 | Dia 0 define janelas de manutenção e Dia 2 nunca as menciona |
| Termos diferentes para a mesma coisa | alternar "worker", "nó" e "node" sem padrão |
| Afirmações sem fonte | números e versões sem referência |

- [ ] Cada pessoa revisou os temas da outra, buscando contradições
- [ ] Todos os 6 temas estão nas 3 fases
- [ ] O Dia 2 é a parte mais robusta e destaca a atualização
- [ ] Linguagem uniforme: o texto parece de um só autor, e não de dois

## Passo 9 · Roteiro do vídeo de 15 minutos

O vídeo é avaliado nos mesmos critérios do documento e **também cobra referências**. Com 15 minutos e duas pessoas, cada uma fala cerca de 7 minutos.

> **Formato de cada bloco de decisão (12 ao todo, do Dia 0 ao Dia 2):** sempre que chegar num ponto
> onde existem opções equivalentes (ex.: CNI, GitOps, estratégia de deploy), narrem em 3 passos:
> **1)** apresentem as opções, **2)** um resumo rápido de prós e contras de cada uma, **3)** anunciem
> qual a dupla escolheu e por quê, pro cenário de vocês. Depois seguem pro próximo ponto. É esse
> padrão - opções → prós/contras → escolha - que estrutura o roteiro abaixo.

| Tempo | Quem | Conteúdo | Tela |
|---|---|---|---|
| 0:00 – 1:00 | B | Apresenta a dupla, o objetivo e as premissas (on-prem + cloud, vários produtos). Explica a ideia de Dia 0/1/2 como o professor definiu | capa + premissas |
| 1:00 – 1:45 | B | Mostra a arquitetura de referência e como o Guess Game entra como exemplo | o desenho (Passo 2) |
| 1:45 – 4:00 | A | **Dia 0 (Rede, Armazenamento, Manutenibilidade).** 5 decisões no formato opções→prós/contras→escolha: **CNI** (Calico x Cilium), **Entrada** (Ingress x Gateway API), **Banco** (no cluster x gerenciado), **Driver de storage/CSI** (Ceph/Rook/Longhorn/NFS x disco gerenciado), **Estratégia de nós** (rolling x node pools) | tabelas 4.1, 4.2, 4.6 |
| 4:00 – 5:15 | B | **Dia 0 (Disponibilidade, Permissões, Implantação).** 3 decisões: **Segredos** (Secret+cripto x Vault/KMS), **Empacotamento** (Helm x Kustomize), **Provisionamento** (kubeadm x Terraform). Resto do tema (SLO, HA, taints) é descritivo, sem escolha | tabelas 4.3, 4.4, 4.5 |
| 5:15 – 6:00 | A | **Dia 1** dos seus temas (descritivo, sem decisão nova): NetworkPolicy/Ingress instalado, StorageClass+accessMode, observabilidade+quotas | tabelas + trecho do lab |
| 6:00 – 7:30 | B | **Dia 1.** 3 decisões: **Escala** (HPA x VPA, ou os dois com cuidado), **Admissão** (Kyverno/Gatekeeper x AdmissionPolicy nativa), **GitOps** (Argo CD x Flux). Mostra o Guess Game como exemplo | tabelas + trecho do lab |
| 7:30 – 12:30 | A | **Dia 2 (o bloco principal, ~5min como o professor pediu): o plano de atualização.** Rápido: monitorar DNS/CNI (Rede), backup/restore testado (Armazenamento). Depois as 4 camadas, a sequência do upgrade, rollback, padronização. **Decisão principal do trabalho:** estratégia de deploy (Recreate x Rolling x Blue/Green x Canary) - prós/contras das 4 e qual a dupla recomenda como padrão. Demonstra `rollout`/`helm upgrade` no lab, se houver tempo | Passo 5 + demo curta |
| 12:30 – 14:00 | B | **Dia 2** dos seus temas (descritivo, sem decisão nova): testes de falha/revisão de SLO, auditoria de RBAC/rotação, promoção por PR/catálogo de versões | tabelas 4.3, 4.4, 4.5 |
| 14:00 – 15:00 | B | Conclusão: prioridades ("se só puder fazer 3 coisas") e menção às referências principais | conclusão + lista de referências |

### Os 12 pontos de decisão (opções → prós/contras → escolha)

Cada decisão pertence ao tema de quem a escreveu - **A decide sozinha as dela, B decide sozinha as
dela**. Com essa divisão, **nenhuma decisão depende de uma escolha da outra pessoa**.

| Fase | Decisão | Opções | Quem decide |
|---|---|---|---|
| Dia 0 | CNI | Calico (maduro, NetworkPolicy forte) x Cilium (eBPF, mais moderno, mais complexo) | A (Rede) |
| Dia 0 | Entrada | Ingress (simples, maduro) x Gateway API (portátil, multi-protocolo, mais novo) | A (Rede) - *se quiserem recomendar Canary no Dia 2, essa escolha precisa ser Gateway API - mas isso é combinado pela própria A com ela mesma, já que ela também decide a estratégia de deploy* |
| Dia 0 | Banco de dados | No cluster/operador (portável, mais operação) x gerenciado (menos operação, dependência) | A (Armazenamento) |
| Dia 0 | Driver de storage/CSI | Ceph/Rook/Longhorn/NFS on-prem (controle total) x disco gerenciado cloud (simples, vendor lock-in) | A (Armazenamento) |
| Dia 0 | Estratégia de nós | Rolling drain/imutáveis on-prem x node pools gerenciados cloud | A (Manutenibilidade) |
| Dia 0 | Segredos | Secret nativo+cripto (simples) x Vault/KMS (rotação/auditoria forte, mais peça de infra) | B (Permissões) |
| Dia 0 | Empacotamento | Helm (templating, ecossistema) x Kustomize (nativo, menos flexível) | B (Implantação) |
| Dia 0 | Provisionamento | kubeadm/Kubespray on-prem (controle) x Terraform+gerenciado cloud (rápido, lock-in) | B (Implantação) |
| Dia 1 | Escala | HPA (réplicas) e/ou VPA (redimensiona o pod) - combinar com cuidado | B (Disponibilidade) |
| Dia 1 | Admissão | Kyverno/Gatekeeper (maduro, webhook) x AdmissionPolicy nativa/CEL (sem webhook, mais novo) | B (Permissões) |
| Dia 1 | GitOps | Argo CD (UI rica) x Flux (mais leve) | B (Implantação) |
| Dia 2 | **Estratégia de deploy (★ a principal)** | Recreate (simples, downtime) x Rolling (padrão, sem downtime) x Blue/Green (rollback instantâneo, custo duplo) x Canary (risco mínimo, via Gateway API) | A (Manutenibilidade) - *a mesma pessoa que decidiu a Entrada no Dia 0, então não há dependência entre pessoas diferentes* |

> **Zero pontos de contato entre A e B:** com essa divisão (A: Rede+Armazenamento+Manutenibilidade;
> B: Disponibilidade+Permissões+Implantação), as únicas ligações que existiam (Entrada↔Canary,
> NetworkPolicy↔drain, backup/restore↔plano de atualização) ficam todas dentro do trabalho da
> mesma pessoa. O Passo 8 (revisão de coerência) continua existindo, mas agora é só revisão de
> estilo/linguagem, não de dependência técnica entre os dois blocos.

### Regras para o vídeo

- **Cite as fontes falando**: "segundo a documentação oficial do Kubernetes sobre Network Policies...". Mostre a referência na tela.
- Cada pessoa deve **explicar com suas palavras**, sem ler o documento, inclusive as partes que a outra escreveu.
- Não passe de 15 minutos, mas também não fique muito abaixo. Faça um ensaio cronometrado.
- Não gaste tempo mostrando comandos. A demonstração é para ilustrar e deve ter no máximo 1 ou 2 minutos.
- Teste áudio e compartilhamento de tela antes. Gravar pelo Meet/Teams/Zoom costuma funcionar bem para duas pessoas.

> **Pergunta que vocês devem saber responder:** "Por que vocês fizeram esta recomendação e o que ela custa?" Se cada uma souber responder isso para os seus temas, a apresentação sai sólida.

**✔ Como conferir**
- Ensaio completo cronometrado terminou entre 14 e 15 minutos.
- Foram citadas pelo menos 4 ou 5 fontes durante a fala.
- O Dia 2 ocupa a maior parte do tempo e inclui a ideia de atualização em camadas.
- Depois de subir o vídeo, vocês abriram o link em janela anônima e ele reproduz.

## Passo 10 · Entrega e checklist final

- [ ] PDF final gerado, revisado e com o **link do vídeo na primeira página**
- [ ] Vídeo com 15 minutos, em YouTube não listado ou Drive com acesso por link
- [ ] Link do vídeo testado em janela anônima
- [ ] Dia 0, Dia 1 e Dia 2 cobertos, cada um com os 6 temas
- [ ] Cada recomendação indica on-prem, cloud ou ambos
- [ ] Dia 2 destaca a atualização (cluster, addons, aplicações, dados)
- [ ] Referências verificáveis, abertas e com data de acesso
- [ ] Entrega feita no portal por **uma** pessoa da dupla (o tipo é "upload de arquivo")
- [ ] A outra pessoa da dupla conferiu que a entrega aparece no portal

> **Atenção ao prazo:** o vencimento é quinta-feira, 24/12, às 23:59, véspera de Natal, e o mesmo dia da Atividade 2. Entregar em 23/12 deixa uma margem para imprevistos de internet ou de upload do vídeo.

## Como vamos trabalhar juntos

- Diga em qual passo vocês estão para aprofundar cada tema.
- Qualquer recomendação pode ser explicada até dar pra dizer com as próprias palavras (o importante para o vídeo).
- Quando houver rascunho, dá pra revisar **coerência, clareza e lacunas**, e apontar afirmações que precisam de referência.
- Dá pra ajudar a ensaiar o vídeo, fazendo perguntas como se fosse o professor.
- O que não se faz é inventar referência: quando a dupla achar a fonte, basta passar o trecho para ajudar a citar e verificar se ele sustenta o que o texto afirma.
