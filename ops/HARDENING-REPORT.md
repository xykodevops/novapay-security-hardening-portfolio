# Relatório de hardening para o Sam

Data: 2026-12-16 · Região `us-east-2` · Regras: `specs/security-rules.md` (1 a 5; a regra 6 é cumprida pelo registro em `ops/CHANGES.md`).
Antes: `ops/SECURITY-CHECK.md` · Mudanças e aprovações: `ops/CHANGES.md` · Depois: conferência só de leitura do security-reviewer, feita depois das mudanças.

| Conferência | Regra | Antes | Mudança | Aprovado por | Depois |
|---|---|---|---|---|---|
| SSH | 1 | BRECHA: SG `novapay-legacy-sg` com tcp/22 de `0.0.0.0/0` | Mudança 1: regra `<sg-rule-id-22>` (tcp/22) removida do SG | eu, OK dado no HQ | OK: o SG não tem regra de entrada; SSM `hostname` = Success |
| Login de root | 2 | BRECHA: `sshd -T` = `permitrootlogin yes` (`00-legacy.conf`) | Mudança 2: `PermitRootLogin no` no `00-legacy.conf`, com cópia de segurança, `sshd -t` e restart | eu, OK dado no HQ | OK: `sshd -T` = `permitrootlogin no` |
| Página de admin | 3 | BRECHA: SG com tcp/8081 de `0.0.0.0/0` | Mudança 3: regra `<sg-rule-id-8081>` (tcp/8081) removida do SG | eu, OK dado no HQ | OK: nenhuma regra de entrada na 8081 |
| Retenção dos logs | 4 | BRECHA: `/aws/lambda/novapay-api` sem retenção (Never expire) | Mudança 4: retenção de 30 dias em `/aws/lambda/novapay-api` | eu, OK dado no HQ | OK: `novapay-api` = 30 dias; nenhum log group sem retenção |
| Alarme da API | 5 | BRECHA: nenhum alarme em AWS/Lambda Errors da `novapay-api` | Mudança 5: alarme `novapay-api-errors` (Errors ≥ 1 em 60 s), testado | eu, OK dado no HQ | OK: alarme em OK; histórico ALARM 22:27:21 → OK 22:27:53 UTC |

Repasses: continuam rodando depois das mudanças (novapay fire payout).
Skill: .claude/skills/harden-server/SKILL.md - segunda execução: Nada mais para mudar.
