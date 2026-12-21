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

_(inserir aqui a imagem do desenho do Passo 2 do roteiro, se houver uma; o texto abaixo descreve
a mesma arquitetura e pode acompanhar a imagem ou substituí-la)_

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
| Implantação | empacotamento, IaC | GitOps, CI/CD | promoção por PR, rollback |
| Manutenibilidade | versões, nós | observabilidade, quotas | **plano de atualização** |

---

# 4. Dia 0 — Design

## 4.1 Rede
*(responsável: Pessoa B)*

**Conceito**
A rede de um cluster compartilhado por vários produtos parte de um planejamento que não existe
num Compose de host único: os CIDRs de pods e services (blocos de IP internos do cluster)
precisam ser definidos sem sobrepor a rede já usada pela empresa, porque corrigir isso depois de
o cluster existir costuma exigir recriá-lo do zero. O CNI assume o papel que hoje é das duas
redes Docker e do NGINX: isola o tráfego entre produtos via NetworkPolicy e decide como os pods
se enxergam. Na entrada, o ponto único de hoje - um NGINX fazendo proxy e balanceamento ao mesmo
tempo - dá lugar a uma camada de entrada dedicada e compartilhada entre todos os produtos da
plataforma.

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| CNI | Calico | maduro, NetworkPolicy forte | sem eBPF nativo |
| CNI | Cilium | eBPF, observabilidade L3-L7 | curva de aprendizado maior |
| Entrada | Ingress | simples, maduro | só HTTP/HTTPS, annotations não-portáveis |
| Entrada | Gateway API | multi-protocolo, portátil, GA desde 1.28 [1] | exige instalar CRDs próprias |

**Escolha da dupla**: Calico para o CNI - maduro e com NetworkPolicy forte, suficiente para o
modelo default-deny adotado no Dia 1 (seção 5.1), sem a curva de aprendizado extra do eBPF do
Cilium neste momento. Gateway API para a entrada - substitui o NGINX único de hoje por uma camada
padronizada entre fornecedores, multi-protocolo, que já habilita o canary usado no Dia 2.

**Vale para**: ambos

**Exemplo no Guess Game**: no laboratório de Kubernetes (Unidade 2), o NGINX deixou de apontar
para containers fixos (`backend1`, `backend2`) e passou a apontar para o Service
`guess-game-backend`, que o CNI e o kube-proxy resolvem e balanceiam entre quantas réplicas o HPA
mantiver no momento - a entrada passa de um proxy configurado à mão para uma camada de rede
nativa do cluster.

**Referências**: [1], [2]

## 4.2 Armazenamento
*(responsável: Pessoa B)*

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

**Exemplo no Guess Game**: o Postgres roda com StatefulSet (controller que dá identidade e
armazenamento estável a cada réplica, diferente de um Deployment comum) + PVC; no laboratório usa
o `local-path` do k3s, que só serve para estudo, pois amarra o dado a um único nó, sem tolerância
a falha. Em produção, esse mesmo PVC precisaria de uma StorageClass com driver replicado (Longhorn
on-prem ou disco gerenciado em cloud) e de um RPO/RTO definido antes de qualquer upgrade do banco.

**Referências**: [3], [4]

## 4.3 Disponibilidade
*(responsável: Pessoa B)*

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

**Exemplo no Guess Game**: o laboratório da Atividade 2 (Kubernetes/k3d) já expõe esse
raciocínio em miniatura - o backend roda com HPA entre 2 e 6 réplicas justamente para absorver
variação de carga sem depender de um único pod, o mesmo princípio por trás de planejar
capacidade com folga num cluster de produção

**Referências**: [5], [14], [17]

## 4.4 Permissões
*(responsável: Pessoa B)*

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
| Segredos | Secret nativo + criptografia | simples, sem infra adicional | por padrão fica só em base64 no etcd; precisa de criptografia em repouso (KMS) pra não ser texto plano de fato |
| Segredos | Vault / External Secrets / KMS | rotação e auditoria fortes | mais uma peça de infra pra manter e operar |

**Escolha da dupla**: External Secrets Operator sincronizando segredos de um cofre/KMS externo
para dentro de Secrets nativos do cluster - em cloud, o KMS gerenciado do provedor; em on-premises,
um cofre próprio (por exemplo, HashiCorp Vault). O cluster nunca guarda a fonte da verdade do
segredo, só uma cópia sincronizada, o que dá rotação e auditoria centralizadas para todos os
produtos da plataforma, sem depender de disciplina manual de cada equipe.

**Vale para**: ambos

**Exemplo no Guess Game**: no laboratório (Unidade 2, Kubernetes) a senha do Postgres está num
Kubernetes Secret, e a configuração não sensível do NGINX (o `default.conf` que aponta pro
Service do backend) está num ConfigMap separado - exatamente a separação que esta recomendação
pede. O Secret foi criado manualmente e guardado em texto simples, o que é aceitável só porque é
um laboratório de estudo; em produção ele viria do External Secrets Operator, sincronizado a
partir do cofre/KMS, nunca escrito à mão.

**Referências**: [7], [13], [19]

## 4.5 Implantação
*(responsável: Pessoa B)*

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

**Exemplo no Guess Game**: no laboratório de Kubernetes (Unidade 2), a aplicação foi empacotada
como um Helm Chart próprio em `/k8s/helm/guess-game`, com `values.yaml` parametrizando tags de
imagem, réplicas e limites de recursos - trocar uma versão é só mudar um valor, sem editar os
templates

**Referências**: [8]

## 4.6 Manutenibilidade
*(responsável: Pessoa B)*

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
e exigir janela). Em cloud, node pools gerenciados (troca quase instantânea de versão, ao custo de
manter dois pools por um tempo).

**Vale para**: ambos (versões/janelas) / on-prem ou cloud (nós)

**Exemplo no Guess Game**: no laboratório não existe "estratégia de nós" - é um host só. Mas o
princípio de janela e sequência já aparece na prática: foi o mesmo cuidado documentado ao
atualizar o Postgres de 16 para 16.4 no Trabalho de Kubernetes (Unidade 2), onde a ordem da
operação importou tanto quanto importaria num cluster de produção.

**Referências**: [9]

## 4.7 Tomada de Decisões — Dia 0

| Decisão | Escolha da dupla | Por quê |
|---|---|---|
| CNI | Calico | Maduro e com NetworkPolicy forte, suficiente para o modelo default-deny do Dia 1, sem a curva de aprendizado extra do eBPF do Cilium neste momento (ver 4.1) |
| Entrada | Gateway API | Padronizada entre fornecedores, multi-protocolo e já habilita o canary usado no Dia 2 (ver 4.1) |
| Banco de dados | Operador no cluster (on-prem) + gerenciado (cloud) | Não é uma escolha única - o ambiente decide; em on-prem o controle total compensa a operação extra, em cloud a praticidade compensa o custo/dependência (ver 4.2) |
| Driver de storage | Longhorn (on-prem) + disco gerenciado (cloud) | Mesma lógica do banco: controle e replicação on-prem, simplicidade em cloud (ver 4.2) |
| Segredos | External Secrets Operator + cofre/KMS (Vault on-prem, KMS gerenciado em cloud) | Centraliza rotação e auditoria para todos os produtos da plataforma; o cluster nunca guarda a fonte da verdade do segredo (ver 4.4) |
| Empacotamento | Helm | Ecossistema maduro de charts e consistência com o que já foi usado no laboratório prático da disciplina (ver 4.5) |
| Provisionamento | kubeadm/Kubespray (on-prem) + Terraform/gerenciado (cloud) | Não é uma escolha única - o ambiente de cada produto decide qual caminho se aplica (ver 4.5) |
| Estratégia de nós | Rolling drain/imutáveis (on-prem) + node pools gerenciados (cloud) | Não é uma escolha única - em on-prem evita custo extra de infra, em cloud evita o tempo de uma janela de manutenção (ver 4.6) |

---

# 5. Dia 1 — Instalação

## 5.1 Rede
*(responsável: Pessoa A)*

**Conceito**: Ingress Controller/Gateway + cert-manager instalados; NetworkPolicy `default-deny`
por namespace; apenas frontend exposto (backend/banco como ClusterIP)

**Vale para**: ambos

**Exemplo no Guess Game**: só o Service do frontend é NodePort

**Referências**: [1], [2]

## 5.2 Armazenamento
*(responsável: Pessoa A)*

**Conceito**: StorageClasses por perfil, `WaitForFirstConsumer`, `reclaimPolicy: Retain`;
`accessMode` certo por carga (incluindo `ReadWriteOncePod`, estável desde 1.29 [3]); driver CSI,
VolumeSnapshotClass, Velero

**Vale para**: ambos

**Referências**: [3], [4], [10]

## 5.3 Disponibilidade
*(responsável: Pessoa B)*

**Conceito**: réplicas >1, probes (readiness/liveness/**startup**), `requests/limits`; PDB +
`topologySpreadConstraints`; HPA e/ou VPA (cuidado ao combinar no mesmo metric [6])

**Opções e trade-offs**
| Decisão | Opção | Nota |
|---|---|---|
| Escala | HPA | escala réplicas |
| Escala | VPA | redimensiona o próprio Pod; não combinar com HPA no mesmo metric |

**Escolha da dupla**: HPA como padrão (escala por réplicas, mais simples de operar e de prever
capacidade). VPA fica reservado para cargas que não escalam bem horizontalmente (ex. um único
processo que não pode ser replicado) - e nunca combinado com o HPA no mesmo recurso.

**Vale para**: ambos

**Exemplo no Guess Game**: o backend roda com HPA configurado entre 2 e 6 réplicas, alvo de 50%
de uso de CPU - testado com carga real no laboratório (Unidade 2), escalando de 2 para 3 réplicas
em poucos segundos quando a CPU passou do alvo

**Referências**: [5], [6], [16]

## 5.4 Permissões
*(responsável: Pessoa B)*

**Conceito**: RBAC com menor privilégio, ServiceAccount dedicada, Pod Security Standards +
admissão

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

**Exemplo no Guess Game**: nenhuma política de admissão foi configurada no laboratório (fora do
escopo da atividade prática) - mas o RBAC mínimo e o isolamento Secret/ConfigMap já aplicados lá
(ver 4.4) são a base sobre a qual uma política de admissão atuaria em produção

**Referências**: [7], [11], [18]

## 5.5 Implantação
*(responsável: Pessoa B)*

**Conceito**: GitOps, registry de imagens, tags imutáveis, pipeline CI/CD

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| GitOps | Argo CD | UI rica, maduro | mais recursos pra operar |
| GitOps | Flux | mais leve, modular | sem UI nativa |

**Escolha da dupla**: Argo CD - num cenário multi-produto, a UI própria ajuda cada equipe a
acompanhar o estado do seu produto sem precisar aprender `kubectl`/CLI do zero, o que compensa o
custo extra de recursos frente ao Flux.

**Vale para**: ambos

**Exemplo no Guess Game**: nenhum GitOps foi configurado no laboratório prático (fora do escopo),
mas a exigência de que as imagens já estejam publicadas no Docker Hub, sem precisar de rebuild,
segue o mesmo princípio: o que roda no cluster é uma versão imutável e rastreável, não um build
feito na hora

**Referências**: [8], [12], [23]

## 5.6 Manutenibilidade
*(responsável: Pessoa A)*

**Conceito**: observabilidade desde o início (métricas/logs/alertas), ResourceQuota/LimitRange

**Vale para**: ambos

**Referências**: [9]

## 5.7 Tomada de Decisões — Dia 1
*(preencher junto - cada linha pertence a quem decidiu, ver Passo 9 do roteiro)*

| Decisão | Escolha da dupla | Por quê (preencher) |
|---|---|---|
| Escala (HPA/VPA) | HPA como padrão | Mais simples de operar e prever capacidade; VPA só para cargas que não escalam horizontalmente (ver 5.3) |
| Admissão | ValidatingAdmissionPolicy/MutatingAdmissionPolicy nativas (CEL) | Elimina webhook externo e a latência que ele adiciona (ver 5.4) |
| GitOps | Argo CD | UI própria ajuda cada equipe a acompanhar seu produto sem depender de CLI (ver 5.5) |

---

# 6. Dia 2 — Manutenção

## 6.1 Rede
*(responsável: Pessoa A)*

**Conceito**: monitorar DNS/certificados, revisar NetworkPolicies, atualizar CNI; usar o *traffic
splitting* nativo da Gateway API como mecanismo de canary (ver 6.6)

**Referências**: [1], [2]

## 6.2 Armazenamento
*(responsável: Pessoa A)*

**Conceito**: backup do etcd e volumes com **restore testado**; monitorar capacidade; upgrades
*major* de banco com procedimento próprio

**Referências**: [3], [4], [10]

## 6.3 Disponibilidade
*(responsável: Pessoa B)*

**Conceito**: testes de falha controlados (derrubar pod, nó, zona) para provar que a HA existe de
verdade, sempre primeiro em homologação; revisão periódica de SLOs e capacidade; alertas baseados
no sintoma que o usuário sente (erro, latência), não só em uso de recurso

**Exemplo no Guess Game**: o laboratório reproduziu esse teste de verdade - matar um Pod do
backend e do Postgres propositalmente mostrou o self-healing do Kubernetes recriando o Pod
sozinho, e matar o container por estouro de memória (OOM) mostrou a diferença entre *throttle*
de CPU (desempenho degradado) e *OOM kill* de memória (container morre), citada na tabela de 5.3

**Referências**: [5]

## 6.4 Permissões
*(responsável: Pessoa B)*

**Conceito**: auditoria periódica de RBAC (permissões acumulam com o tempo, revogar acesso de
quem saiu da equipe), rotação de segredos/certificados, e preferir pin de imagem por **digest
SHA** em vez de só tag semântica, já que uma tag pode ser sobrescrita e um digest é imutável por
definição

**Referências**: [7], [20], [21]

## 6.5 Implantação
*(responsável: Pessoa B)*

**Conceito**: promoção de versão entre ambientes por pull request, nunca por alteração manual no
cluster; rollback rastreável por `git revert`; manter catálogo de versões e um responsável (owner)
por produto e por componente da plataforma, para saber rapidamente de quem é o quê quando algo
quebra

**Referências**: [8]

## 6.6 Manutenibilidade — o plano de atualização (seção mais forte do documento)
*(responsável: Pessoa A)*

**As 4 camadas**

| Camada | Risco principal |
|---|---|
| Cluster | incompatibilidade de versão, APIs removidas |
| Addons | quebra de rede/volumes de todo o cluster |
| Aplicações | regressão de funcionalidade |
| Dados | perda/corrupção irreversível |

**Sequência**: preparar → proteger (backup) → testar fora de produção → control plane → workers
(cordon/drain) → addons → validar → registrar. Regra de version skew: uma versão menor por vez [9].

**Opções e trade-offs - Estratégia de deploy (★ a decisão principal do trabalho)**

| Opção | Prós | Contras |
|---|---|---|
| Recreate | simples, sem convivência de versões | causa downtime |
| Rolling update | sem downtime, nativo | duas versões convivem |
| Blue/Green | rollback instantâneo | dobra recursos temporariamente |
| Canary (via Gateway API) | risco mínimo, detecta cedo | exige roteamento/métricas |

**Vale para**: ambos

**Exemplo no Guess Game**: rolling update do backend, `rollout undo` para rollback

**Referências**: [1], [9]

## 6.7 Tomada de Decisões — Dia 2
*(preencher junto - cada linha pertence a quem decidiu, ver Passo 9 do roteiro)*

| Decisão | Escolha da dupla | Por quê (preencher) |
|---|---|---|
| **Estratégia de deploy (★)** | _(preencher)_ | _(se escolherem Canary, confirmar que o Dia 0/Rede escolheu Gateway API)_ |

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

É também o exemplo mais concreto do ponto central deste documento: o mesmo bug de reconexão ao
banco encontrado nos dois laboratórios (o backend não reabre sozinho a conexão após o Postgres
reiniciar) é exatamente o tipo de coisa que um plano de atualização bem feito (6.6) precisa
antecipar - não corrigindo o código da aplicação, mas sabendo, antes de atualizar o banco, que o
backend também vai precisar de um reinício controlado depois.

---

# 8. Conclusão

Se só pudéssemos fazer 3 coisas desta lista inteira, seriam, em ordem:

1. **Ter um plano de atualização em camadas, com backup testado antes de precisar dele** (6.6) -
   foi a própria recomendação do professor ("a coisa mais importante do Kubernetes é como
   atualizar"), e um backup que nunca foi restaurado não é um backup de verdade.
2. **Probes corretas desde o Dia 1** - `startupProbe` separada de liveness/readiness, e
   `requests/limits` definidos em todo Pod (5.3). Sem isso, nem o HPA funciona direito, nem o
   cluster sabe quando um Pod está de fato saudável - é a base sobre a qual tudo mais (escala,
   atualização sem downtime, isolamento de recursos) depende.
3. **Git como única fonte da verdade, com tags de imagem imutáveis** (4.5/5.5) - sem isso, não
   existe rollback confiável, nem auditoria de quem mudou o quê, nem forma de saber com certeza o
   que está rodando em produção agora.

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
    Acesso em: dd/mm/2026.
[2] THE KUBERNETES AUTHORS. Gateway API. gateway-api.sigs.k8s.io.
    Disponível em: https://gateway-api.sigs.k8s.io/
    Acesso em: dd/mm/2026.
[3] THE KUBERNETES AUTHORS. Persistent Volumes. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/storage/persistent-volumes/
    Acesso em: dd/mm/2026.
[4] THE KUBERNETES AUTHORS. Storage Classes. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/storage/storage-classes/
    Acesso em: dd/mm/2026.
[5] THE KUBERNETES AUTHORS. Pod Disruption Budgets. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/tasks/run-application/configure-pdb/
    Acesso em: dd/mm/2026.
[6] THE KUBERNETES AUTHORS. Vertical Pod Autoscaling. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/
    Acesso em: dd/mm/2026.
[7] THE KUBERNETES AUTHORS. RBAC Good Practices. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/security/rbac-good-practices/
    Acesso em: dd/mm/2026.
[8] HELM AUTHORS. Helm Documentation.
    Disponível em: https://helm.sh/docs/
    Acesso em: dd/mm/2026.
[9] THE KUBERNETES AUTHORS. Version Skew Policy. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/releases/version-skew-policy/
    Acesso em: dd/mm/2026.
[10] THE KUBERNETES AUTHORS. Change the Access Mode of a PersistentVolume to ReadWriteOncePod.
    Disponível em: https://kubernetes.io/docs/tasks/administer-cluster/change-pv-access-mode-readwriteoncepod/
    Acesso em: dd/mm/2026.
[11] THE KUBERNETES AUTHORS. Explore Validating and Mutating Admission Policies.
    Disponível em: https://kubernetes.io/docs/tutorials/cluster-management/admission-policies/
    Acesso em: dd/mm/2026.
[12] ARGOPROJ. Argo CD Documentation.
    Disponível em: https://argo-cd.readthedocs.io/en/stable/
    Acesso em: dd/mm/2026.
[13] THE KUBERNETES AUTHORS. ConfigMap. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/configuration/configmap/
    Acesso em: dd/mm/2026.
[14] THE KUBERNETES AUTHORS. Taints and Tolerations. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
    Acesso em: dd/mm/2026.
[15] THE KUBERNETES AUTHORS. Pod Topology Spread Constraints. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/
    Acesso em: dd/mm/2026.
[16] THE KUBERNETES AUTHORS. Horizontal Pod Autoscaling. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
    Acesso em: dd/mm/2026.
[17] THE KUBERNETES AUTHORS. Options for Highly Available Topology. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/
    Acesso em: dd/mm/2026.
[18] THE KUBERNETES AUTHORS. Pod Security Standards. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/security/pod-security-standards/
    Acesso em: dd/mm/2026.
[19] THE KUBERNETES AUTHORS. Good practices for Kubernetes Secrets. Kubernetes Documentation.
    Disponível em: https://kubernetes.io/docs/concepts/security/secrets-good-practices/
    Acesso em: dd/mm/2026.
[20] CENTER FOR INTERNET SECURITY. CIS Kubernetes Benchmark.
    Disponível em: https://www.cisecurity.org/benchmark/kubernetes
    Acesso em: dd/mm/2026.
[21] NATIONAL SECURITY AGENCY; CYBERSECURITY AND INFRASTRUCTURE SECURITY AGENCY. Kubernetes
    Hardening Guidance v1.2, ago/2022.
    Disponível em: https://media.defense.gov/2022/Aug/29/2003066362/1/1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF
    Acesso em: dd/mm/2026. (abrir num navegador comum - bloqueia acesso automatizado)
[22] VMWARE TANZU / VELERO AUTHORS. Velero Documentation.
    Disponível em: https://velero.io/docs/
    Acesso em: dd/mm/2026.
[23] THE FLUX PROJECT. Flux Documentation.
    Disponível em: https://fluxcd.io/flux/
    Acesso em: dd/mm/2026.
[24] AMAZON WEB SERVICES. EKS Best Practices Guide.
    Disponível em: https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html
    Acesso em: dd/mm/2026.
[25] BEYER, B.; JONES, C.; PETOFF, J.; MURPHY, N. R. Site Reliability Engineering. Google /
    O'Reilly Media, 2016.
    Disponível em: https://sre.google/sre-book/preface/
    Acesso em: dd/mm/2026.
[26] BURNS, B.; BEDA, J.; HIGHTOWER, K.; EVENSON, L. Kubernetes: Up and Running. O'Reilly
    Media (citar edição e ano da cópia consultada pela dupla).
```

---

# 10. Organograma Final

_(inserir aqui a versão final/completa do organograma "Dia 0,1,2: obrigatório vs. escolha" -
artefato já publicado em: https://claude.ai/artifact/RmJGEGmEyPZZFWH4cQ6DFK - exportar como
imagem e colar nesta página, ou pedir pra gerar uma versão estática pro PDF)_
