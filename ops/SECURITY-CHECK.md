# Conferência de segurança - antes

Data: 2026-12-16 · Região `us-east-2` · Identidade `user/novapay-agent` · Somente leitura (nada foi mudado).
Regras: `specs/security-rules.md` (regras 1 a 5; a regra 6 ficou de fora). Servidor: `novapay-payouts-legacy` (`<instance-id>`), SG `novapay-legacy-sg` (`<security-group>`).

| Conferência | Regra | BRECHA ou OK | Prova (o comando e a linha de saída, sem segredos) |
|---|---|---|---|
| SSH | 1. Nada de SSH pela internet. Só SSM. | BRECHA | `aws ec2 describe-security-groups --group-ids <security-group>` → `"From": 22, "To": 22, "V4": ["0.0.0.0/0"]`. O SSM responde: `aws ssm describe-instance-information` → `"Ping": "Online"`; Run Command `hostname` → `Success`. |
| Login de root | 2. Nada de login como root. | BRECHA | Via SSM: `sudo sshd -T \| grep -i permitrootlogin` → `permitrootlogin yes`; `grep -ri PermitRootLogin /etc/ssh/sshd_config.d/` → `00-legacy.conf:PermitRootLogin yes`. |
| Página de admin | 3. Nenhuma página de admin nem bucket público aberto pro mundo. | BRECHA | `aws ec2 describe-security-groups --group-ids <security-group>` → `"From": 8081, "To": 8081, "V4": ["0.0.0.0/0"]`; `curl` de fora na porta 8081 → `HTTP 401`. Bucket de recibos: `aws s3api get-public-access-block` → os quatro `true`; HEAD anônimo em `receipts/` → `HTTP 403`. |
| Retenção dos logs | 4. Todo log tem uma retenção. | BRECHA | `aws logs describe-log-groups` → `/aws/lambda/novapay-api	None` (Never expire). `novapay-platform` e `novapay-status`: `14`. |
| Alarme da API | 5. Toda função que o cliente usa tem um alarme de erro. | BRECHA | `aws cloudwatch describe-alarms-for-metric --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api` → `[]`. |

Brechas: 5 de 5.

Notas:
- Bucket de recibos: hoje fechado, mas `aws s3api get-bucket-policy-status` → `"IsPublic": true` (statement `PublicReceipts`, anulado só pelo `RestrictPublicBuckets=true`).
- Não verificado: bloqueio público da conta inteira (`s3control get-public-access-block` → `AccessDenied`) e o login na página de admin (não testamos senhas de propósito).
