# Roteiro de gravação: vídeo de 15 minutos

Acompanha `slides_video/index.html` (29 slides). **A** = Pessoa A, **B** = Pessoa B.
Falem com as próprias palavras: o texto é um guia. `[ação]` não é lido.

São cerca de 1980 palavras, cerca de 132 por minuto: um ritmo normal, sem muita folga. Só o ensaio cronometrado confirma a duração. Se passar, cortem frases dos slides 2, 9, 22 e 23.

## Abertura (0:00 a 2:00)

**1 · Capa · B · 0:00–0:30**
> Olá, somos [nome A] e [nome B]. Nossa proposta reúne boas práticas de Kubernetes para o Dia 0, design, o Dia 1, instalação, e o Dia 2, manutenção, em seis temas. Em cada ponto dizemos se vale para on-premises, cloud ou ambos, e usamos o Guess Game como estudo de caso. Organizamos assim porque cada fase tem um tipo diferente de decisão e de risco. Vamos sempre partir de uma pergunta e responder com uma recomendação.

**2 · Guess Game antes · B · 0:30–1:15**
`[aponte o desenho da esquerda para a direita]`
> Este é o Guess Game que fizemos com Docker Compose. Um único host, um NGINX na entrada, três réplicas do backend e um Postgres com volume local. Funciona: só a porta 8080 é publicada, e atualizamos o Postgres de 16 para 16.4 sem perder dados. Mas tem limites: se o host cai, tudo cai; o NGINX e o banco são pontos únicos; o backend não reconecta ao banco recriado; e a senha fica em texto no arquivo .env. Também testamos falhas à mão: alguns containers derrubados não voltaram sozinhos, e depois de recriar o banco foi preciso reiniciar o backend.

**3 · Guess Game depois · B · 1:15–2:00**
`[entrada, cluster, plataforma]`
> E é assim que ele ficaria na proposta. É um desenho, não algo que já implantamos. A entrada passa pela Gateway API. O cluster tem três nós de control plane e workers em três zonas. O Guess Game vive no próprio namespace, ao lado de outros produtos. Ao redor está a plataforma comum: GitOps, registry, métricas, backup e cofre de segredos. Repare que cada etiqueta amarela mostra o que substitui o quê: o NGINX único, o host único, o comando manual e a senha no arquivo. A ideia é que essas peças comuns sirvam a todos os produtos, sem cada equipe montar as suas. Vamos voltar a essa imagem ao longo das três fases.

## Dia 0: design (2:00 a 5:20)

**4 · Abertura do Dia 0 · A · 2:00–2:20**
> Dia 0 é o que se decide antes de o cluster existir, porque mudar depois custa caro, às vezes a recriação do cluster. Vamos pelos seis temas. São eles: rede, armazenamento, manutenibilidade, disponibilidade, permissões e implantação.

**5 · Rede · A · 2:20–2:55**
> Como o tráfego entra e quem pode falar com quem? Hoje são duas redes Docker e um único NGINX. Primeiro planejamos os endereços de pods e services, sem sobrepor a rede da empresa. Recomendamos o Calico, maduro e com NetworkPolicy forte; o Cilium exige mais aprendizado. Na entrada, a Gateway API em vez do Ingress, porque é portável e permite canary. Vale para ambos. Em cloud há um cuidado extra: alguns CNIs consomem endereços da própria rede virtual, então o tamanho da sub-rede precisa ser pensado agora. Fontes: Network Policies e Gateway API.

**6 · Armazenamento · A · 2:55–3:30**
> Quanto dado se pode perder, e onde o banco roda? Hoje é um volume no host, sem backup. Definimos primeiro o RPO e o RTO, por exemplo quinze minutos e uma hora. On-premises: operador no cluster com Longhorn, que dá controle, mas exige operação. Cloud: banco e disco gerenciados, mais simples, com dependência do provedor. RPO é quanto dado se aceita perder, e RTO é quanto tempo se aceita ficar parado. Sem esses dois números não há como escolher a solução. A fonte é a documentação de volumes persistentes.

**7 · Manutenibilidade · A · 3:30–3:55**
> Como trocar nós e versões sem improviso? Ficar em versões suportadas, com calendário e responsável. On-premises, um nó por vez com cordon e drain. Em cloud, node pools, mais rápidos, mas com custo duplicado por um tempo. A base é a política de version skew do Kubernetes, que limita a diferença de versão entre os componentes.

**8 · Disponibilidade · B · 3:55–4:20**
> O que continua no ar se um nó ou uma zona cair? Propomos uma meta de 99,9%, cerca de 43 minutos por mês. Três nós de control plane, workers em duas ou três zonas, folga de um nó e taints para isolar o banco. O custo é ter mais máquinas. O número não é absoluto: cada equipe ajusta conforme a criticidade. Cada nove a mais custa mais caro.

**9 · Permissões · B · 4:20–4:50**
> Quem acessa o cluster, e onde ficam os segredos? Hoje quem acessa o host controla tudo. Recomendamos login corporativo, um namespace por produto e o External Secrets lendo de um cofre. Atenção: namespace não isola a rede; quem isola é a NetworkPolicy. A fonte é a documentação oficial de boas práticas de RBAC. A alternativa era usar o Secret nativo, que é mais simples, mas sem criptografia em repouso fica apenas codificado em base64.

**10 · Implantação · B · 4:50–5:20**
> Como criar o cluster e empacotar os produtos do mesmo jeito? Helm, por ter templates e charts prontos; o Kustomize é mais simples, porém menos flexível. O cluster é criado como código: kubeadm on-premises, Terraform com serviço gerenciado em cloud. Assim o ambiente pode ser recriado e revisado, e ninguém configura o cluster à mão. Separamos desenvolvimento, homologação e produção.

## Dia 1: instalação (5:20 a 8:15)

**11 · Abertura do Dia 1 · B · 5:20–5:35**
> No Dia 1 o cluster nasce: é o que precisa estar pronto para a primeira aplicação subir. Aqui definimos o que instalar e em que ordem, nos mesmos seis temas.

**12 · Rede · A · 5:35–6:00**
> Para expor com segurança, instalamos o Gateway com certificados automáticos pelo cert-manager. Aplicamos default-deny e liberamos só o caminho necessário até o banco, além do DNS. Backend e banco ficam internos. Vale para ambos. Lembrando que as políticas valem para entrada e saída. O trade-off é o trabalho de mapear os fluxos de cada produto.

**13 · Armazenamento · A · 6:00–6:25**
> O Postgres vira um StatefulSet com volume persistente, que só um Pod pode montar. A política Retain evita apagar o disco por engano. E usamos o Velero para backup fora do cluster, porque snapshot no mesmo local não é backup. O volume só é criado na zona onde o Pod vai rodar. A fonte é a documentação de Persistent Volumes e Volume Snapshots.

**14 · Manutenibilidade · A · 6:25–6:45**
> Métricas, logs e alertas entram desde o primeiro deploy. Quotas por namespace impedem um produto de consumir os recursos dos outros. Sem métricas não há como saber se uma atualização deu certo. A fonte é a documentação de Resource Quotas e Limit Ranges.

**15 · Disponibilidade · B · 6:45–7:15**
> Como o cluster sabe se a aplicação está saudável? Com três probes, sem usar o mesmo endpoint em liveness e readiness. Para escalar, HPA de duas a seis réplicas; o VPA fica só recomendando valores. PDB e distribuição entre zonas protegem na manutenção. A readiness tira o Pod do tráfego, a liveness reinicia o container e a startup protege a inicialização. Estourar o limite de CPU deixa o processo lento; estourar o de memória encerra o container.

**16 · Permissões · B · 7:15–7:45**
> Cada pessoa e cada Pod só faz o necessário: RBAC sem cluster-admin, ServiceAccount própria e Pod Security Standards. Para admissão, recomendamos as políticas nativas com CEL, que dispensam o webhook do Kyverno ou Gatekeeper. Também protegemos o API Server, o etcd e o kubelet, e validamos a configuração com o CIS Benchmark. O custo das políticas nativas é aprender a linguagem CEL.

**17 · Implantação · B · 7:45–8:15**
> Como uma versão chega ao cluster? Pelo Git. A esteira publica a imagem com tag fixa e o Argo CD sincroniza. Escolhemos o Argo pela interface, que ajuda várias equipes; o Flux é mais leve. A instalação segue uma ordem: cluster, rede, armazenamento, gateway, observabilidade e aplicações. Assim fica registrado quem mudou o quê, e o que está no cluster é o que está no repositório.

## Dia 2: manutenção (8:15 a 13:40)

**18 · Abertura do Dia 2 · A · 8:15–8:30**
> O Dia 2 é manter tudo funcionando. É o bloco a que dedicamos mais tempo, principalmente à atualização. Seguimos os mesmos temas, começando por rede e armazenamento.

**19 · Rede · A · 8:30–8:50**
> Alertamos falhas de DNS e certificados perto de vencer, revisamos as NetworkPolicies e atualizamos o CNI primeiro em homologação. Como a rede é compartilhada, um erro aqui afeta todos os produtos ao mesmo tempo.

**20 · Armazenamento · A · 8:50–9:15**
> O backup só vale se o restore for testado. Ensaiamos periodicamente, acompanhamos o espaço do volume e tratamos upgrade major do Postgres com dump e restore ou pelo operador. Inclui também o etcd, nos ambientes on-premises, onde o control plane é nosso.

**21 · Camadas de atualização · A · 9:15–10:00**
`[percorra a tabela linha a linha]`
> Atualizar não é uma coisa só. São quatro camadas. O cluster, onde o risco é uma API removida. Os addons, como CNI e CSI, que se quebrarem afetam todos os produtos. As aplicações, onde o risco é regressão. E os dados, onde a perda pode ser irreversível. Cada camada tem seu próprio plano de volta. No Guess Game, as camadas de cluster e de addons são novas, porque no Compose elas não existiam. Já as camadas de aplicação e de dados são as que atualizávamos pelo arquivo .env. Separar em camadas permite saber o que testar, o que pode quebrar e como voltar em cada caso.

**22 · Sequência do upgrade · A · 10:00–10:50**
`[aponte os oito passos]`
> A ordem importa. Preparar, lendo as notas de versão. Proteger, com backup. Testar em desenvolvimento e homologação. Atualizar o control plane antes dos workers. Nos workers, um nó por vez, com cordon e drain. Depois os addons, a validação com métricas e o registro do que aprendemos. E sempre uma versão menor por vez, como diz a política de version skew do Kubernetes. Foi o que sentimos no Compose: ao recriar o banco, o backend passou a devolver erro até ser reiniciado. No Kubernetes, as sondas de readiness e o PodDisruptionBudget ajudam a não derrubar o serviço no meio do processo, desde que estejam bem configurados. Se a validação falhar, o upgrade para ali, e não avançamos para o próximo ambiente. Em cloud, o provedor cuida do control plane.

**23 · Estratégia de deploy · A · 10:50–11:50**
`[esta é a principal decisão: falem com calma]`
> Como atualizar sem derrubar o serviço? Comparamos quatro estratégias. Recreate é simples, mas tem indisponibilidade; é o que acontece hoje no Compose. Rolling update troca os Pods aos poucos e é nativo. Blue/Green permite voltar na hora, mas dobra os recursos. Canary manda uma fatia do tráfego, por exemplo dez por cento, para a versão nova. Recomendamos Rolling como padrão e Canary nos produtos críticos, usando a Gateway API escolhida no Dia 0. No Rolling update, os Pods antigos só saem quando os novos ficam prontos, mas as duas versões convivem por um tempo, então precisam ser compatíveis. Para voltar, usamos o rollout undo. No Canary, a Gateway API divide o tráfego por peso, sem anotações proprietárias: começamos com pouco, observamos erros e latência e só então aumentamos. Ele exige boas métricas, e por isso a observabilidade foi instalada no Dia 1. Blue/Green fica para quando o retorno imediato justificar o custo. Fontes: Deployments e Gateway API.

**24 · Rollback e padronização · A · 11:50–12:25**
> Se der errado, como voltar? Na aplicação, rollout undo ou git revert. Nos addons, a versão anterior do chart, já testada. O cluster normalmente não volta, e dados também não: dependemos do backup. Com um chart-modelo, todos os produtos seguem o mesmo processo. Por isso, antes de um upgrade, o restore precisa ter sido testado. Também anunciamos o calendário e definimos um responsável por componente.

**25 · Disponibilidade · B · 12:25–12:50**
> Alta disponibilidade se prova testando: derrubar Pod, nó e zona, primeiro em homologação. Revisamos o SLO e alertamos por erro e latência. Matar um Pod do backend, por exemplo, deve fazer o ReplicaSet criar outro sozinho. No Compose, fizemos esse tipo de teste uma vez; aqui ele passa a ser rotina.

**26 · Permissões · B · 12:50–13:15**
> Acessos se acumulam. Por isso auditamos o RBAC, rotacionamos segredos no cofre, escaneamos imagens e fixamos a versão pelo digest. Quem sai da equipe perde o acesso, e certificados são renovados antes de vencer. No Compose, trocar a senha significava editar o arquivo e recriar os containers.

**27 · Implantação · B · 13:15–13:40**
> Cada mudança é um pull request, de desenvolvimento até produção. Para voltar, git revert. E cada componente tem um responsável. Um catálogo de versões mostra o que está rodando em cada produto. Assim, quando algo quebra, sabemos o que mudou e quem chamar.

## Fechamento (13:40 a 15:00)

**28 · Três prioridades · B · 13:40–14:30**
> Se só pudéssemos fazer três coisas: primeiro, backup com restore testado, porque sem ele nenhum upgrade é seguro. Segundo, atualizar em camadas, uma versão por vez, ensaiando em homologação. Terceiro, padronizar e automatizar, com chart-modelo, GitOps, admissão e default-deny. No Guess Game, isso troca um processo manual em um único host por um processo repetível e reversível. Essas três sustentam as demais. Mesmo um cluster bem desenhado em rede, armazenamento e permissões fica frágil se não for possível mudá-lo com segurança.

**29 · Fontes · B · 14:30–15:00**
> Usamos principalmente a documentação oficial do Kubernetes, sobre NetworkPolicy, volumes, permissões e política de versões, além da Gateway API, do Helm e do Argo CD. A lista completa está na tela e no PDF. Obrigado por acompanharem a nossa proposta.
