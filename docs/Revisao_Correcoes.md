# Revisão da proposta e dos slides: correções propostas

Data: 21/12/2026
Base: commit `7c67de8` (inclui os ajustes do Mateus).
Comparado com: enunciado, as 8 aulas do professor e os laboratórios locais das Unidades I e II.

> **Situação: correções aplicadas em 21/12/2026** em `docs/Proposta_Trabalho_Final.md` e
> `slides_video/index.html`, ainda sem commit. Os itens com [x] foram feitos. Os números de linha
> se referem à versão anterior às correções.

Nas tabelas, "Proposta" é `docs/Proposta_Trabalho_Final.md` e "Slides" é `slides_video/index.html`.

## 1. Grave: exemplos que não batem com o laboratório

Conferido em `atividade_02/trabalho-k8s-guess-game` e no README da Unidade I.
**Antes de corrigir, perguntar ao Mateus** se esses itens existem em um laboratório próprio.
Os textos da coluna "Correção" valem caso não existam.

| Feito | Onde | Está escrito | O que há no laboratório | Correção |
|---|---|---|---|---|
| [x] | Proposta, l. 186 (4.1) | Service `guess-game-backend`, resolvido pelo CNI e kube-proxy | O Service se chama `backend` | "apontar para o Service `backend`, cujo nome o CoreDNS resolve e cujo tráfego o kube-proxy distribui entre os Pods" |
| [x] | Proposta, l. 309 (4.5) | Helm Chart próprio em `/k8s/helm/guess-game` | Só há YAML puro em `k8s/` | "a aplicação foi descrita em manifestos YAML em `k8s/`; o Helm Chart é o próximo passo" (ou criar o chart) |
| [x] | Proposta, l. 405 (5.3) | HPA testado, de 2 para 3 réplicas | `hpa.yaml` existe (2 a 6, CPU 50%), sem registro de teste | "o backend tem HPA configurado entre 2 e 6 réplicas, com alvo de 50% de CPU" (ou rodar o teste e registrar a saída) |
| [x] | Proposta, l. 497 a 507 (6.3) | Testes de Pod morto e de OOM no Kubernetes | Sem registro | Usar os testes de falha do Docker Compose (Unidade I), ou executar os testes no k3d e registrar |
| [x] | Proposta, l. 341 (4.6) | Postgres 16 → 16.4 na Unidade 2 | O teste está no README da Unidade I | Trocar para "no trabalho de Docker Compose (Unidade I)" |
| [x] | Proposta, l. 586 (seção 7) | Mesmo bug de reconexão nos dois laboratórios | Só registrado na Unidade I | "o bug de reconexão encontrado no laboratório de Docker Compose" |
| [x] | Proposta, l. 430 (5.4) | RBAC mínimo já aplicado no laboratório | Não há Role nem RoleBinding em `k8s/` | Citar só o Secret e o ConfigMap |

**Pendente no laboratório** (não alterado): em `k8s/backend.yaml`, `/health` é usado em *liveness*
e em *readiness*, e a aula 8 diz para não usar o mesmo endpoint.

**Confirmar com o Mateus:** se o laboratório dele tem Helm Chart, testes de HPA, Pod e OOM, os
exemplos originais podem voltar.

## 2. Erros técnicos

| Feito | Onde | Problema | Correção |
|---|---|---|---|
| [x] | Proposta, l. 263, 265, 266, 278, 354 (4.4 e 4.7); Slides, l. 283 | KMS gerencia chaves; não é o cofre de onde o External Secrets lê os segredos | "cofre gerenciado do provedor (ex.: AWS Secrets Manager)" em cloud; Vault on-premises |
| [x] | Proposta, l. 262 (4.4) | Dá a entender que criptografia em repouso exige KMS | "precisa de criptografia em repouso configurada (de preferência com KMS)" |
| [x] | Proposta, seção 4.1, "Conceito" | O CNI não assume o papel do NGINX | CNI e NetworkPolicy substituem as duas redes Docker; Gateway API substitui o NGINX |
| [x] | Proposta, l. 175, 180, 351; Slides, l. 235 | "Multi-protocolo" sem ressalva | Acrescentar que `TCPRoute` e `UDPRoute` ainda são experimentais (aula 8) |
| [x] | Proposta, l. 175 (4.1) | Gateway API citada como [1] (Network Policies) | Trocar por [2] |
| [x] | Proposta, l. 344 e 466 (4.6 e 5.6) | [9] (*version skew*) não sustenta estratégia de nós, observabilidade nem quotas | 4.6: [9] só para versões, mais uma fonte sobre `drain`; 5.6: fontes de Resource Quotas e Limit Ranges |
| [x] | Proposta, l. 506 e 507 (6.3) | OOM não demonstra *throttle* de CPU, e a tabela de 5.3 não fala disso | Remover a comparação e a menção à tabela |

## 3. Coerência e enunciado

| Feito | Onde | Problema | Correção |
|---|---|---|---|
| [x] | Proposta, seção 8; Slides, l. 500 | As "3 prioridades" são diferentes | Usar a mesma lista nos dois: backup testado, atualização em camadas, padronização e automação |
| [x] | Proposta, l. 399 e 473; Slides, l. 350 | VPA com dois papéis diferentes | Escolher um. Sugestão: HPA como padrão e VPA em modo recomendação |
| [x] | Proposta, 6.1 a 6.5 | Falta "Vale para" (on-premises, cloud ou ambos), pedido no enunciado | Acrescentar em cada subseção |
| [x] | Proposta, l. 566 (6.7) | Estratégia de deploy vazia, mas o slide já recomenda | "Rolling como padrão e Canary nos produtos críticos, via Gateway API" |
| [x] | Proposta, 4.1 e 4.7 | Falta a implementação do Gateway | Escolher uma, como NGINX Gateway Fabric ou Envoy Gateway |
| [x] | Proposta, Dias 1 e 2 | Temas das aulas ausentes | Incluir *Cluster Autoscaler*, escaneamento de imagens, proteção do API Server e do etcd, e endpoints diferentes para *liveness* e *readiness* |
| [x] | Proposta, Dias 1 e 2 | Tópicos muito mais rasos que o Dia 0 | Desenvolver conceito, trade-off e exemplo |
| [ ] | Entrega | O enunciado pede grupos de quatro pessoas | Confirmar a dupla com o professor |

## Escolhas feitas na correção (confirmar em dupla)

- Implementação do Gateway: NGINX Gateway Fabric.
- VPA apenas em modo recomendação.
- Deploy: Rolling como padrão e Canary nos produtos críticos, como o slide já dizia.
- Referências novas: [27] a [32].

## Segunda revisão (aulas e enunciado)

- [x] Quadro "antes e depois" do Guess Game nas 18 combinações de dia e tema. O "depois" é a arquitetura proposta, não algo já implantado.
- [x] Pontos das aulas incluídos: namespace não isola rede, ConfigMap sem proteção, CoreDNS e Services, Ingress e Egress, drivers *in-tree* depreciados, ordem de instalação, RAFT, metrics-server, proteção de kubelet, API e etcd, CIS Benchmark, rollback com Helm.
- [x] Slides com layout claro, escala 16:9 e rótulos "Antes" e "Depois". Sem estouro em 1920x1080, 1280x720 e 1366x900.
- [ ] Exportação dos slides para PDF não testada.
- [ ] Ensaio cronometrado: os slides ganharam alguns tópicos.

## Ainda pendente

- Confirmar a dupla com o professor.
- Nomes, data, link do vídeo, imagem da arquitetura, organograma e datas de acesso.

## Observações

- As referências responderam ao teste de acesso, menos a da NSA/CISA, que bloqueia acesso
  automatizado. Abrir no navegador.
- O teste de acesso não confirma que cada fonte sustenta a frase citada.
- A pasta `aulas/` está fora do Git. Não incluir no commit, pois é material do professor.
