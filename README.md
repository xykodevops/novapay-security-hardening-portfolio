![Capa](imagens/capa.png)

# NovaPay — Hardening de Segurança na AWS Guiado por Spec, com Agentes de IA

*Spec-driven security hardening of a payments platform on AWS with AI agents: one-page security spec, approved changes, alarm, log retention and a reusable Claude Code skill.*

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · agentes de IA · skills do Claude Code · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

> Conduzi o hardening de segurança de uma plataforma de pagamentos na AWS dirigindo um time de agentes de IA no Claude Code. Partimos de uma página de regras de segurança, que virou a spec do projeto. Fechamos uma brecha de cada vez, cada mudança com plano, aprovação humana, verificação e registro. No fim, o procedimento virou uma skill reutilizável.

![Arquitetura da solução](imagens/arquitetura.png)

## O problema

Uma plataforma de pagamentos implantada na minha própria conta AWS, num projeto prático baseado em um cenário real de fintech: uma API serverless e um servidor EC2 legado que paga os lojistas todo fim de tarde. Depois de uma avaliação de infraestrutura anterior, o head de segurança respondeu com uma página de regras: *"Quem mudou o quê, e quem aprovou? A partir de agora, as regras são estas."* A plataforma quebrava cinco delas.

## O que eu fiz

- Transformei a página de regras na spec do projeto (`specs/security-rules.md`) e em regras de "sempre" e "nunca" nas instruções dos agentes (`CLAUDE.md`), para que todo pedido fosse conferido contra elas.
- Coloquei um agente `security-reviewer`, **somente leitura**, para conferir a plataforma regra por regra e escrever a tabela do "antes", com o comando e a linha de saída que provam cada brecha.
- Dirigi o hardening **uma mudança de cada vez**: um plano com a conferência e o caminho de volta de cada mudança, a minha aprovação, a mudança, a verificação e uma linha no registro de mudanças.
- Transformei o procedimento numa skill do Claude Code, a `/harden-server`, e provei a skill duas vezes: na segunda execução ela não encontrou nada para mudar e, num trabalho novo (uma sétima regra), encontrou a brecha, planejou, esperou o meu OK e fechou.

## Resultados

| Regra | Antes | Depois |
|---|---|---|
| 1. Servidores acessados só pelo SSM | SSH (22) aberto para a internet | Fechado; o security group ficou sem nenhuma regra de entrada e o SSM continua respondendo |
| 2. Ninguém faz login como root | `permitrootlogin yes`, vindo de um arquivo *drop-in* do `sshd` | `permitrootlogin no`, conferido pelo `sshd -T` no próprio servidor |
| 3. Nada aberto para o mundo | Página de admin (8081) aberta para a internet | Fechada |
| 4. Logs com retenção | Logs da API guardados para sempre | 30 dias, e nenhum log group sem retenção |
| 5. Alarme de erro nas funções voltadas ao cliente | Nenhum alarme na API | Alarme criado e testado: foi para ALARM e voltou sozinho para OK |
| 6. Toda mudança aprovada e registrada | Nenhum registro | `CHANGES.md`: cada mudança, a prova e quem aprovou; `HARDENING-PLAN.md`: os planos aprovados |
| 7. A página de status também tem alarme | (regra acrescentada depois) | Alarme criado pela própria skill, com OK, e testado |

- **5 brechas fechadas com 5 mudanças aprovadas, mais 1 mudança para a regra nova, e nenhuma interrupção:** o SSM foi conferido antes e depois de mexer no security group, e um repasse de teste rodou normalmente depois das mudanças.
- **Conferência final dos "Feito quando" da spec: 7 de 7**, feita pelo `security-reviewer`, só lendo.
- **Uma skill reutilizável:** a segunda execução conferiu cada regra e respondeu *"Nada mais para mudar."*

## Entregáveis

| Arquivo | Conteúdo |
|---|---|
| [`ops/SECURITY-CHECK.md`](ops/SECURITY-CHECK.md) | A conferência do "antes": uma linha por regra, BRECHA ou OK, com o comando e a saída que provam |
| [`ops/HARDENING-PLAN.md`](ops/HARDENING-PLAN.md) | Os planos aprovados, com a conferência e o desfazer de cada mudança, os desvios na execução e os horários |
| [`ops/CHANGES.md`](ops/CHANGES.md) | O registro: uma linha por mudança, com regra, prova e quem aprovou |
| [`ops/HARDENING-REPORT.md`](ops/HARDENING-REPORT.md) | O relatório para o head de segurança: antes, mudança, quem aprovou e depois |
| [`harden-server-SKILL.md`](harden-server-SKILL.md) | A skill: ler as regras → conferir só lendo → planejar → esperar o OK → corrigir uma mudança → verificar → registrar |

## Evidências

Prints do trabalho real, com número de conta, IDs de recursos, IP público, endereço da plataforma e caminho do workspace cobertos.

| O que mostra | Print |
|---|---|
| A tabela do "antes", regra por regra | ![Antes](imagens/01-before-table.png) |
| O plano e a minha aprovação | ![Plano e aprovação](imagens/02-plan-and-approval.png) |
| O status de segurança verde | ![Status](imagens/03-security-green.png) |
| O alarme da API disparando no teste | ![Alarme](imagens/04-alarm-test.png) |
| A segunda execução da skill: *"Nada mais para mudar."* | ![Skill](imagens/05-skill-second-run.png) |
| O relatório de antes e depois | ![Relatório](imagens/06-hardening-report.png) |

## Como funciona

1. As regras ficam num arquivo de spec e nas instruções dos agentes.
2. Um agente somente leitura confere, regra por regra, com prova.
3. O agente que corrige propõe uma mudança de cada vez; nada muda sem a minha aprovação.
4. Cada mudança é verificada e registrada; a skill repete o procedimento inteiro quando for preciso.

## O que a supervisão pegou

- **Uma prova que não provava nada.** O plano previa provar o fechamento da porta 8081 com um `curl` de fora sem resposta. O agente avisou que o serviço de admin já estava travado e não respondia nem dentro do servidor, então o `curl` dava timeout antes da mudança também. A prova passou a ser o security group sem regra de entrada.
- **A regra mudada no lugar errado não resolveria.** O login de root vinha de um arquivo *drop-in* (`sshd_config.d/00-legacy.conf`), que tem precedência sobre o `sshd_config` principal. A correção foi feita nele, com cópia de segurança e `sshd -t` antes de reiniciar o serviço.
- **Um teste que mexe em dinheiro.** Antes de disparar o repasse de teste, o agente parou: o servidor ainda tem um problema conhecido de pagamento em dobro, e pela política repasses têm outro aprovador. Eu aprovei o teste sabendo disso, sem mexer no problema, que ficou com o dono certo.
- **Um registro fiel, não um registro bonito.** A primeira conferência dos "Feito quando" deu 6 de 7: o registro não dizia quem fez, por quê, nem quem aprovou pelo nome. Ao corrigir, o agente recusou quatro vezes textos que eu mesmo tinha escrito com detalhes errados (quem executou cada mudança, onde estava a cópia de segurança, uma consulta "que não deu para fazer" quando na verdade não tinha sido feita). O registro só fechou 7 de 7 com os fatos certos.
- **Scripts de instalação lidos antes de rodar.** Os agentes leram o `install.sh` e o `setup.sh` antes de executá-los, mostraram o que cada um gravaria fora do repositório e pararam para eu decidir.

## O que eu aprendi

- Uma regra só serve para um agente quando tem um "feito quando" que dá para conferir com um comando. A página de regras virou spec justamente por isso.
- Uma mudança por aprovação parece lenta, mas é o que permite dizer, a qualquer momento, o que mudou, por quê e quem aprovou. A velocidade dos agentes está na execução; a aprovação continua sendo trabalho do engenheiro.
- Uma skill fica provada quando faz um trabalho **novo** do mesmo jeito. A segunda execução, sem nada para mudar, mostra que ela confere; a regra 7 mostra que ela trabalha.

## Stack

AWS (EC2, Systems Manager, Lambda, CloudWatch Logs e Alarms, S3, IAM, CloudTrail) · Claude Code com subagentes e skills · Git/GitHub (token fine-grained, escopo de 1 repositório, passado por `GIT_ASKPASS`) · Linux (`sshd`)

## Próximos passos

Levar a retenção de logs para o código da stack, para que um *reset* não a desfaça; ligar os alarmes a um tópico SNS; e tratar os riscos fora das regras que a revisão apontou, como a política do bucket de recibos que só não está pública por causa do bloqueio de acesso público.

---

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).

**Portfólio completo:** [Cloud, DevOps e Agentes de IA](https://medium.com/@xyko/portf%C3%B3lio-cloud-devops-e-agentes-de-ia-5ae8948780c5) — todos os projetos, com artigos e repositórios.

**Francisco Corrêa (Xyko)** · [LinkedIn](https://www.linkedin.com/in/francisco-corr%C3%AAa) · [Medium](https://medium.com/@xyko) · [GitHub](https://github.com/xykodevops)
