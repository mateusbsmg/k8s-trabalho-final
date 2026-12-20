# Biblioteca de Referências Verificadas

**Testado por acesso real (não só busca) em 19/12/2026**: cada link abaixo foi de fato aberto
(fetch HTTP) e o conteúdo da página foi conferido contra o tema esperado. **34 de 35 OK**, 1
bloqueado (ver nota no final da seção de Permissões). Mesmo assim, **abram cada um vocês mesmos**
antes de citar no PDF/vídeo - esse teste confirma que a página existe e fala do assunto certo,
mas não substitui vocês lendo a frase exata que vão citar.

## Rede

- ✅ **Network Policies** — https://kubernetes.io/docs/concepts/services-networking/network-policies/
- ✅ **Services, Load Balancing, and Networking** (seção geral) — https://kubernetes.io/docs/concepts/services-networking/
- ✅ **Gateway API** (site oficial do projeto) — https://gateway-api.sigs.k8s.io/
- ✅ **Gateway API GA** (anúncio oficial, "Gateway API v1.0: GA Release", 31/out/2023) — https://kubernetes.io/blog/2023/10/31/gateway-api-ga/
- ✅ **Gateway API v1.5** ("Moving features to Stable") — https://kubernetes.io/blog/2026/04/21/gateway-api-v1-5/

## Armazenamento

- ✅ **Persistent Volumes** — https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- ✅ **Storage Classes** — https://kubernetes.io/docs/concepts/storage/storage-classes/
- ✅ **Volume Snapshots** (GA desde o Kubernetes 1.20) — https://kubernetes.io/docs/concepts/storage/volume-snapshots/
- ✅ **Operating etcd clusters for Kubernetes** (backup/restore) — https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/
- ✅ **Access Modes / ReadWriteOncePod** (estável desde o Kubernetes 1.29) — https://kubernetes.io/docs/tasks/administer-cluster/change-pv-access-mode-readwriteoncepod/

## Disponibilidade

- ✅ **Pod Disruption Budgets** (conceito) — https://kubernetes.io/docs/concepts/workloads/pods/disruptions/
- ✅ **Specifying a Disruption Budget** (tarefa/configuração) — https://kubernetes.io/docs/tasks/run-application/configure-pdb/
- ✅ **Pod Topology Spread Constraints** — https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/
- ✅ **Horizontal Pod Autoscaling** — https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/
- ✅ **Vertical Pod Autoscaling (VPA)** — https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/ (instalação: github.com/kubernetes/autoscaler, pasta `vertical-pod-autoscaler`)
  - Confirmado: **não é recomendado combinar VPA com HPA no mesmo metric de CPU/memória**
- ✅ **Options for Highly Available Topology** (kubeadm, stacked vs external etcd) — https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/ha-topology/
- ✅ **Creating Highly Available Clusters with kubeadm** — https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/
- ✅ **Taints and Tolerations** — https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/

## Gestão de permissões

- ✅ **RBAC Good Practices** — https://kubernetes.io/docs/concepts/security/rbac-good-practices/
- ✅ **Pod Security Standards** — https://kubernetes.io/docs/concepts/security/pod-security-standards/
- ✅ **Pod Security Admission** (como os PSS são aplicados) — https://kubernetes.io/docs/concepts/security/pod-security-admission/
- ✅ **Good practices for Kubernetes Secrets** — https://kubernetes.io/docs/concepts/security/secrets-good-practices/
- ✅ **ConfigMap** — https://kubernetes.io/docs/concepts/configuration/configmap/
- ✅ **Explore Validating and Mutating Admission Policies** (tutorial oficial) — https://kubernetes.io/docs/tutorials/cluster-management/admission-policies/
  - ⚠️ **Nota sobre maturidade**: a página aberta de verdade cobre o Kubernetes 1.38 e diz que o
    MutatingAdmissionPolicy **exige cluster rodando 1.36 ou mais recente** - mas não declara
    explicitamente "alpha/beta/estável" nela mesma. Uma busca anterior tinha achado "beta" numa
    página de conceito diferente (do 1.34). Não afirmem "estável desde 1.36" no texto - digam
    "disponível a partir do 1.36" e confiram o estágio de maturidade na doc da versão exata que
    vocês citarem.
- ⚠️ **NSA/CISA Kubernetes Hardening Guidance v1.2** (PDF oficial, ago/2022) — https://media.defense.gov/2022/Aug/29/2003066362/1/1/0/CTR_KUBERNETES_HARDENING_GUIDANCE_1.2_20220829.PDF
  - **BLOQUEADO no teste automático**: o servidor do governo dos EUA (media.defense.gov) devolveu
    **HTTP 403 Forbidden** pro acesso automatizado - provavelmente bloqueia bots/scripts, não
    necessariamente um link morto. **Testem abrindo esse link num navegador normal antes de
    descartar essa referência** - é bem provável que abra normalmente para uma pessoa.
- ✅ **CIS Kubernetes Benchmark** (página oficial) — https://www.cisecurity.org/benchmark/kubernetes

## Facilidade de implantação

- ✅ **Helm — documentação oficial** (v4.3.3) — https://helm.sh/docs/
- ✅ **Argo CD — documentação oficial** (stable) — https://argo-cd.readthedocs.io/en/stable/
- ✅ **Flux — documentação oficial** (v2.10) — https://fluxcd.io/flux/ (começar por https://fluxcd.io/flux/get-started/)
  - ⚠️ **Correção**: o link original sugerido no roteiro (`fluxcd.io/docs`) era uma página de
    índice desatualizada. Usar `fluxcd.io/flux` em vez disso (já corrigido no roteiro).
- ✅ **AWS EKS Best Practices Guide** (migrou do GitHub Pages pra doc oficial da AWS) — https://docs.aws.amazon.com/eks/latest/best-practices/introduction.html

## Manutenibilidade

- ✅ **Version Skew Policy** — https://kubernetes.io/releases/version-skew-policy/
- ✅ **Upgrading kubeadm clusters** — https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/
- ✅ **Production environment** (boas práticas gerais) — https://kubernetes.io/docs/setup/production-environment/
- ✅ **Velero — documentação oficial** (v1.19, backup de aplicações) — https://velero.io/docs/

## Referências de livro (operação/confiabilidade)

- ✅ **Site Reliability Engineering** (Google, 1ª edição, livro completo gratuito online, preface confirmado) — https://sre.google/sre-book/preface/
  - Observação: existe uma 2ª edição reescrita; não confirmamos se ela está disponível gratuita
    online — usar a 1ª edição (confirmada gratuita) ou verificar a 2ª antes de citá-la como gratuita
- **Kubernetes: Up and Running** (O'Reilly) — autores confirmados: Brendan Burns, Joe Beda, Kelsey
  Hightower (1ª e 2ª edição); Lachlan Evenson entra como 4º autor na 3ª edição. Citar a edição e
  ano da cópia que a dupla efetivamente consultar (é livro, não tem link único pra testar acesso).

## Resumo da verificação

- **35 links testados com fetch real, 34 OK, 1 bloqueado** (NSA/CISA PDF, HTTP 403 - provável
  bloqueio de bot, testar manualmente num navegador)
- 3 correções feitas em cima do que o roteiro sugeria antes: link do Flux, link da AWS (migrou de
  domínio), e a afirmação sobre maturidade do MutatingAdmissionPolicy
- Nenhuma referência desta lista foi inventada - todas foram abertas de verdade
- **Ainda assim, abram cada link vocês mesmos antes de citar** - "testado por mim" não substitui
  "lido por quem vai citar no texto", que é o que o enunciado pede
