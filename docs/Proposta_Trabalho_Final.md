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

_(preencher, ~meia página, baseado no Passo 1 do roteiro)_

| Premissa | Valor adotado |
|---|---|
| Quem usa o cluster | organização com vários produtos/equipes (o Guess Game é um deles) |
| Tipo de ambiente | on-premises e cloud, cada recomendação marcada |
| Ambientes | desenvolvimento, homologação, produção |
| Criticidade | _(preencher: SLO de produção, ex. 99,9%, e por quê)_ |
| Caso ilustrativo | Guess Game: frontend React/NGINX, backend Flask, Postgres (Atividade 2) |

---

# 2. Arquitetura de Referência

_(inserir aqui a imagem do desenho do Passo 2 do roteiro, ou descrever em texto: entrada, control
plane HA, workers multi-zona, namespaces por produto, plataforma compartilhada, ciclo de
atualização)_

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
*(responsável: Pessoa A)*

**Conceito**
_(preencher: CIDRs, CNI, estratégia de entrada)_

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| CNI | Calico | maduro, NetworkPolicy forte | sem eBPF nativo |
| CNI | Cilium | eBPF, observabilidade L3-L7 | curva de aprendizado maior |
| Entrada | Ingress | simples, maduro | só HTTP/HTTPS, annotations não-portáveis |
| Entrada | Gateway API | multi-protocolo, portátil, GA desde 1.28 [1] | exige instalar CRDs próprias |

**Vale para**: ambos

**Exemplo no Guess Game**: _(preencher)_

**Referências**: [1], [2]

## 4.2 Armazenamento
*(responsável: Pessoa A)*

**Conceito**
_(preencher: classificação de dados, onde roda o banco, driver de storage)_

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Banco | No cluster (operador) | portável, mesmo ambiente dev/prod | você cuida de backup/upgrade/tuning |
| Banco | Gerenciado | menos operação | dependência do provedor, custo |
| Driver CSI | Ceph/Rook/Longhorn/NFS (on-prem) | controle total | você opera a complexidade |
| Driver CSI | Disco gerenciado (cloud) | simples, confiável | vendor lock-in |

**Vale para**: ambos (banco) / on-prem ou cloud (driver)

**Exemplo no Guess Game**: Postgres com StatefulSet+PVC; no laboratório usa `local-path` do k3s,
que só serve para estudo _(preencher: completar o raciocínio)_

**Referências**: [3], [4]

## 4.3 Disponibilidade
*(responsável: Pessoa B)*

**Conceito**
_(preencher: SLOs, HA do control plane, capacidade com folga, taints/tolerations)_

**Vale para**: ambos (SLO/HA) / on-prem+cloud (topologia)

**Exemplo no Guess Game**: _(preencher)_

**Referências**: [5], [6]

## 4.4 Permissões
*(responsável: Pessoa B)*

**Conceito**
_(preencher: modelo de identidade, tenancy, gestão de segredos, ConfigMap para config não-sensível)_

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Segredos | Secret nativo + criptografia | simples | criptografia em repouso não é padrão sem KMS |
| Segredos | Vault / External Secrets / KMS | rotação e auditoria fortes | mais peça de infra pra manter |

**Vale para**: ambos

**Exemplo no Guess Game**: senha do banco está em YAML no laboratório - didático, não produção

**Referências**: [7]

## 4.5 Implantação
*(responsável: Pessoa B)*

**Conceito**
_(preencher: padronização de empacotamento, provisionamento como código, Git como fonte da verdade)_

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Empacotamento | Helm | templating, ecossistema de charts | sintaxe Go template pode confundir |
| Empacotamento | Kustomize | nativo no kubectl, sem "mágica" | menos flexível pra parametrizar |
| Provisionamento | kubeadm/Kubespray (on-prem) | controle total | mais trabalho manual |
| Provisionamento | Terraform + gerenciado (cloud) | rápido | vendor lock-in |

**Vale para**: ambos (empacotamento) / on-prem ou cloud (provisionamento)

**Exemplo no Guess Game**: manifestos + chart Helm bônus em `/k8s`

**Referências**: [8]

## 4.6 Manutenibilidade
*(responsável: Pessoa A)*

**Conceito**
_(preencher: política de versões, janelas de manutenção, estratégia de nós)_

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Estratégia de nós | Rolling drain/imutáveis (on-prem) | sem custo extra de infra | mais lento, janela de manutenção |
| Estratégia de nós | Node pools gerenciados (cloud) | troca quase instantânea | custo de 2 pools temporário |

**Vale para**: ambos (versões/janelas) / on-prem ou cloud (nós)

**Referências**: [9]

## 4.7 Tomada de Decisões — Dia 0
*(preencher junto - cada linha pertence a quem decidiu, ver Passo 9 do roteiro)*

| Decisão | Escolha da dupla | Por quê (preencher) |
|---|---|---|
| CNI | _(preencher)_ | |
| Entrada | _(preencher)_ | |
| Banco de dados | _(preencher)_ | |
| Driver de storage | _(preencher)_ | |
| Segredos | _(preencher)_ | |
| Empacotamento | _(preencher)_ | |
| Provisionamento | _(preencher)_ | |
| Estratégia de nós | _(preencher)_ | |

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

**Vale para**: ambos

**Referências**: [5], [6]

## 5.4 Permissões
*(responsável: Pessoa B)*

**Conceito**: RBAC com menor privilégio, ServiceAccount dedicada, Pod Security Standards +
admissão

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| Admissão | Kyverno/Gatekeeper | maduro, YAML/Rego | webhook externo, mais latência |
| Admissão | ValidatingAdmissionPolicy/MutatingAdmissionPolicy nativas (CEL) | sem webhook, mais rápido | CEL menos familiar; conferir estágio de maturidade exato na doc da versão usada [11] |

**Vale para**: ambos

**Referências**: [7], [11]

## 5.5 Implantação
*(responsável: Pessoa B)*

**Conceito**: GitOps, registry de imagens, tags imutáveis, pipeline CI/CD

**Opções e trade-offs**
| Decisão | Opção | Prós | Contras |
|---|---|---|---|
| GitOps | Argo CD | UI rica, maduro | mais recursos pra operar |
| GitOps | Flux | mais leve, modular | sem UI nativa |

**Vale para**: ambos

**Exemplo no Guess Game**: exigência de imagens no Docker Hub sem precisar de rebuild

**Referências**: [8], [12]

## 5.6 Manutenibilidade
*(responsável: Pessoa A)*

**Conceito**: observabilidade desde o início (métricas/logs/alertas), ResourceQuota/LimitRange

**Vale para**: ambos

**Referências**: [9]

## 5.7 Tomada de Decisões — Dia 1
*(preencher junto - cada linha pertence a quem decidiu, ver Passo 9 do roteiro)*

| Decisão | Escolha da dupla | Por quê (preencher) |
|---|---|---|
| Escala (HPA/VPA) | _(preencher)_ | |
| Admissão | _(preencher)_ | |
| GitOps | _(preencher)_ | |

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

**Conceito**: testes de falha controlados; revisão periódica de SLOs; alertas por sintoma

**Referências**: [5]

## 6.4 Permissões
*(responsável: Pessoa B)*

**Conceito**: auditoria de RBAC, rotação de segredos/certificados, pin de imagem por digest SHA

**Referências**: [7]

## 6.5 Implantação
*(responsável: Pessoa B)*

**Conceito**: promoção por pull request, rollback por `git revert`, catálogo de versões e owners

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

_(preencher: meio quadro conectando as 18 células acima ao caso prático - não repetir o README
da Atividade 2, só um resumo de como o cluster hospeda o jogo como um produto entre vários)_

---

# 8. Conclusão

_(preencher: prioridades - "se só pudéssemos fazer 3 coisas, seriam...")_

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
```

_(adicionar: CNI (Calico/Cilium), ConfigMap, taints/tolerations, etcd, topology spread, HA
topology, Velero, Flux, AWS EKS, CIS Benchmark, NSA/CISA, SRE book, Kubernetes Up and Running -
ver Biblioteca_Referencias.md para a lista completa com todos os links já testados)_

---

# 10. Organograma Final

_(inserir aqui a versão final/completa do organograma "Dia 0,1,2: obrigatório vs. escolha" -
artefato já publicado em: https://claude.ai/artifact/RmJGEGmEyPZZFWH4cQ6DFK - exportar como
imagem e colar nesta página, ou pedir pra gerar uma versão estática pro PDF)_
