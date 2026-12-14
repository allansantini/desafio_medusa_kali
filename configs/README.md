# Configurações Defensivas de Referência (*Hardening*)

Esta pasta reúne modelos de configuração voltados à **proteção prática (Blue Team)** contra os três vetores estudados no laboratório:

| Arquivo | Serviço Protegido | Objetivo Defensivo |
| :--- | :--- | :--- |
| [sshd_hardening.conf](sshd_hardening.conf) | SSH / SFTP | Substituir FTP em texto claro por SFTP com chaves criptográficas e limite de tentativas. |
| [fail2ban_jail.local](fail2ban_jail.local) | SSH / Serviços de Autenticação | Bloqueio automático progressivo (*ban* exponencial) de origens com múltiplas falhas de login. |
| [nginx_login_ratelimit.conf](nginx_login_ratelimit.conf) | Formulários Web / APIs | *Rate limiting* (HTTP `429`) no endpoint de login + cabeçalhos de segurança (HSTS, `X-Frame-Options`, `nosniff`). |
| [smb_hardening.conf](smb_hardening.conf) | Samba / SMB | Desabilitar SMBv1, bloquear enumeração anônima (*null sessions*), exigir assinatura e auditar falhas. |

> [!TIP]
> Consulte o guia completo em [docs/03-mitigacoes-e-defesa.md](../docs/03-mitigacoes-e-defesa.md) para entender como cada configuração se conecta aos cenários do desafio e à estratégia de **Defesa em Profundidade**.
