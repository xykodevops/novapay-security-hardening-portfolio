---
name: harden-server
description: Confere o servidor antigo de repasses da NovaPay (novapay-payouts-legacy) e a função novapay-api contra o specs/security-rules.md e corrige as brechas, uma mudança por vez, só com o OK da pessoa. Use para uma conferência de segurança do servidor legado ou da API, ou para fechar as brechas das regras do Sam.
---

# harden-server

Regras gerais (valem em todos os passos):
- Chame sempre pelo caminho completo: `~/.local/bin/aws` e `~/.local/bin/novapay`. O shell do Claude Code não lê o `.bashrc`, então `aws` e `novapay` sem caminho dão "command not found".
- Região: sempre `--region us-east-2` (onde a stack está), mesmo que algum texto diga `us-east-1`.
- Recursos: servidor `novapay-payouts-legacy`, security group `novapay-legacy-sg`, função `novapay-api`, log group `/aws/lambda/novapay-api`, alarme `novapay-api-errors`. Pegue os IDs na hora (`describe-instances`), nunca de memória.
- Nunca mostre segredos (senhas, tokens, `GH_TOKEN`). O IP público do servidor muda a cada vez que ele liga.

## 1. Ler as regras
- Leia `specs/security-rules.md` (regras 1 a 7) e, se existir, a tabela do "antes" em `ops/SECURITY-CHECK.md`.
- A regra 6 (aprovação e registro) é sobre como a gente trabalha: ela não é uma conferência. Ela é cumprida pelos passos 4 e 7.

## 2. Conferir, só leitura
1. `~/.local/bin/novapay status`. Se a linha `Legacy server` disser `stopped`, rode `~/.local/bin/novapay legacy start` e espere `The payouts server is on`. Ele se desliga sozinho depois de 30 minutos parado.
2. Use o agente **security-reviewer** (só leitura) e espere a resposta completa dele. Passe a ele a região, os caminhos completos e o que conferir:

| Conferência | Regra | Comando | BRECHA quando |
|---|---|---|---|
| SSH | 1 | `aws ec2 describe-security-group-rules --filters Name=group-id,Values=<sg>` e, via SSM, `hostname` | existe entrada tcp/22 de `0.0.0.0/0` ou `::/0` (o SSM precisa responder `Success`) |
| Login de root | 2 | via SSM: `sudo sshd -T \| grep -i ^permitrootlogin` e `sudo grep -rn PermitRootLogin /etc/ssh/sshd_config /etc/ssh/sshd_config.d/` | `sshd -T` diferente de `permitrootlogin no` |
| Página de admin | 3 | as mesmas regras do SG | existe entrada tcp/8081 de `0.0.0.0/0` ou `::/0` |
| Retenção dos logs | 4 | `aws logs describe-log-groups --query "logGroups[].[logGroupName,retentionInDays]"` em **todos** os log groups da NovaPay, não só no da API | algum log group sem retenção (`None`), ou a `novapay-api` com valor diferente de 30 |
| Alarme da API | 5 | `aws cloudwatch describe-alarms-for-metric --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api` | `[]` |
| Alarme do status | 7 | `aws cloudwatch describe-alarms-for-metric --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-status` | nenhum alarme chamado `novapay-status-errors` |

3. Resultado: uma linha por conferência, com BRECHA ou OK e a prova curta (o comando e a linha de saída que decide).

## 3. Planejar
Uma mudança por brecha. Cada mudança tem: o que muda (com o comando), **Conferência** (como provar) e **Desfazer** (o comando exato).

| Brecha | Mudança | Conferência | Desfazer |
|---|---|---|---|
| SSH | `aws ec2 revoke-security-group-ingress --group-id <sg> --security-group-rule-ids <sgr da 22>` | nenhuma regra de entrada cobre a 22 (`[]`); SSM `Online` e `hostname` via SSM = `Success` | `authorize-security-group-ingress` tcp/22 igual ao estado salvo (só com OK do Sam) |
| Login de root | via SSM, no **drop-in** `/etc/ssh/sshd_config.d/00-legacy.conf` (mudar o `sshd_config` não adianta, porque o drop-in é lido primeiro e o primeiro valor vence) | `sshd -T` = `permitrootlogin no`; `systemctl is-active sshd` = `active` | copiar a cópia de segurança de volta, `sshd -t`, reiniciar o sshd |
| Página de admin | `revoke-security-group-ingress` da regra tcp/8081 | o SG sem regra de entrada na 8081 (`[]`). Um curl sem resposta **não prova nada**: o `novapay-admin` pode estar travado e já dar `000` antes da mudança | `authorize-security-group-ingress` tcp/8081, só para um CIDR aprovado pelo Sam |
| Retenção dos logs | `aws logs put-retention-policy --log-group-name /aws/lambda/novapay-api --retention-in-days 30` | `describe-log-groups` mostra `30`, e `logGroups[?retentionInDays==null]` = `[]` | `aws logs delete-retention-policy --log-group-name /aws/lambda/novapay-api` |
| Alarme da API | `aws cloudwatch put-metric-alarm --alarm-name novapay-api-errors --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api --statistic Sum --period 60 --evaluation-periods 1 --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching --tags Key=project,Value=novapay` | testar indo para ALARM e voltando para OK (passo 6) | `aws cloudwatch delete-alarms --alarm-names novapay-api-errors` |

Avise no plano: o log group da API pertence à stack `novapay` (ApiLogs). Um reset ou uma recriação da stack pode voltar a retenção para "Never expire".

## 4. Esperar o OK
- Mostre o plano e pare.
- **Uma mudança por OK, nunca mais.** Um OK para a mudança 1 não vale para a 2.
- Para cada mudança, quem aprova é a pessoa que deu o OK no HQ. Ela fica anotada no passo 7.

## 5. Corrigir, uma mudança de cada vez
- Use o agente **infra-engineer**. O servidor é acessado só pelo SSM (`aws ssm send-command --document-name AWS-RunShellScript`, depois `get-command-invocation`), e a AWS pela AWS CLI.
- Antes de cada mudança, salve o estado de antes em `ops/evidence/hardening-<data>/` (por exemplo `sg-antes.json`, `loggroups-antes.json`, `alarms-antes.json`). Essa pasta **fica fora do commit**.
- Antes de mexer no SG, confirme que o SSM responde (`describe-instance-information` = `Online`, `hostname` = `Success`). Se não responder, pare. Nunca toque na regra de saída do SG: o SSM e os repasses dependem dela.
- Login de root, num só comando SSM:
  1. faça uma cópia de segurança: `sudo cp -p $F /root/00-legacy.conf.bak-<data>` com `chmod 600`, e confira o `sha256sum`;
  2. `sudo sed -i -E 's/^[[:space:]]*PermitRootLogin[[:space:]]+yes[[:space:]]*$/PermitRootLogin no/' $F`;
  3. `if sudo sshd -t; then sudo systemctl restart sshd; else <copiar a cópia de volta>; exit 1; fi`.
- Depois, rode `/opt/novapay/report.sh` pelo SSM para a página de status ver a mudança. O heartbeat `/novapay/legacy/heartbeat` deve mostrar `"root_login":0`.
- Faça só a mudança aprovada. Depois pare.

## 6. Verificar
- Rode de novo a conferência daquela linha do passo 2 e guarde a saída que prova.
- SSH e Página de admin: as regras de entrada do SG não cobrem a porta (`[]`), e o SSM continua `Online` com `hostname` = `Success`.
- Login de root: `sshd -T` = `permitrootlogin no`.
- Retenção: todos os log groups da NovaPay têm retenção, e a `novapay-api` está em `30`.
- Alarme: `aws cloudwatch set-alarm-state --alarm-name novapay-api-errors --state-value ALARM --state-reason "Test for Sam's rule 5"`, depois `describe-alarms` = `ALARM`. Depois `describe-alarm-history --history-item-type StateUpdate` mostra a volta para `OK` (com `notBreaching` e sem erros ela vem sozinha em cerca de 1 minuto). Só conta como feito com as duas transições no histórico.
- No fim, `~/.local/bin/novapay status`: a linha `Security` deve estar `green` e a `Checkout` também.

## 7. Registrar
- Uma linha por mudança feita no `ops/CHANGES.md` (crie com o título `# Mudanças - hardening a partir das regras do Sam` se não existir):
  `<data> · Mudança N - <o quê> · Regra N · Feito por: infra-engineer · Por quê: <o motivo da regra> · Prova: <a prova em poucas palavras> · Aprovado por: <nome da pessoa>, OK dado no HQ`
  Escreva sempre o nome de quem aprovou, nunca "eu".
- Commit **só** do `ops/CHANGES.md` (nunca `ops/evidence/`), mensagem em inglês terminando com `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Push para a `main` com o `GH_TOKEN` passado por `GIT_ASKPASS` num script temporário (no scratchpad, `chmod 700`, que lê `$GH_TOKEN` sem mostrar o valor), com `git -c credential.helper=`. Apague o script depois do push. O token nunca vai na URL do remote nem aparece na tela.
- **Quando nada mudou, não escreva nada e não faça commit de nada.**
- Termine sempre a execução com exatamente estas linhas e nada depois delas:

```
Relatório harden-server
Conferências: <quantas>
Brechas encontradas: <quantas>
Mudado: <cada mudança, ou nada>
Nada mais para mudar.
```

A última linha é `Nada mais para mudar.` quando não sobra nenhuma brecha, ou `Esperando o seu OK.` quando sobra.
