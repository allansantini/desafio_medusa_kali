[← Voltar ao README](../README.md) · [← 02: Cenários e Metodologia](02-cenarios-e-metodologia.md)

---

# 03 — Recomendações de Mitigação, Hardening e Detecção (Blue Team)

O objetivo principal de estudar técnicas de auditoria de credenciais é **fortalecer a postura defensiva** de sistemas, redes e aplicações. Este guia reúne contramedidas práticas por cenário, exemplos de configuração defensiva (também disponíveis em [configs/](../configs/README.md)), indicadores de detecção em logs e um checklist objetivo de *hardening*.

---

## 1. Mitigações Práticas por Cenário

### Cenário 1 — Proteção de Transferência de Arquivos (FTP -> SFTP)
- **Desativar FTP legado:** substituir FTP (porta 21, texto claro) por **SFTP** (sobre SSH, porta 22) ou **SCP**, garantindo criptografia de credenciais e dados em trânsito.
- **Eliminar credenciais padrão:** alterar ou remover contas padrão de instalação e desabilitar login anônimo.
- **Autenticação por chaves SSH:** priorizar chaves criptográficas (`ed25519`) em vez de senhas simples — modelo completo em [configs/sshd_hardening.conf](../configs/sshd_hardening.conf).
- **Manter serviços atualizados e reduzir banners:** aplicar *patches* regularmente e evitar exposição desnecessária de versões exatas.
- **Bloqueio automático de origens abusivas:** configurar **Fail2Ban** com incremento exponencial de tempo de bloqueio — modelo em [configs/fail2ban_jail.local](../configs/fail2ban_jail.local).

### Cenário 2 — Proteção de Formulários Web e APIs
- **Tokens anti-CSRF:** exigir tokens únicos por sessão/requisição em formulários críticos (recurso nativo em frameworks como Django, Spring Security e ASP.NET Core).
- **Limitação de taxa (*Rate Limiting*) e *throttling*:** restringir tentativas por IP, conta e sessão retornando HTTP `429 Too Many Requests` — modelo prático de proxy reverso em [configs/nginx_login_ratelimit.conf](../configs/nginx_login_ratelimit.conf).
- **Armazenamento seguro de senhas:** utilizar algoritmos resistentes a GPU e com *salt* único, como **Argon2id**, **bcrypt** ou **scrypt** (nunca MD5/SHA-1 puro).
- **MFA (*Multi-Factor Authentication*):** tornar a autenticação multifator obrigatória (preferencialmente FIDO2/WebAuthn ou app autenticador), neutralizando o uso isolado de senhas comprometidas.
- **Cookies endurecidos e mensagens genéricas:** definir flags `HttpOnly`, `Secure` e `SameSite` nos cookies de sessão e retornar mensagens uniformes (*"Credenciais inválidas"*) para impedir a enumeração de usuários válidos.
- **WAF (*Web Application Firewall*) e desafios comportamentais:** filtrar requisições automatizadas e acionar CAPTCHA apenas sob comportamento suspeito.

### Cenário 3 — Proteção de Serviços SMB e Redes Corporativas
- **Segmentação de rede:** nunca expor portas SMB (`139`/`445`) à internet ou a redes não confiáveis; restringir acesso por firewall/VLANs internas:
  ```bash
  # Exemplo defensivo com UFW: permitir SMB apenas da sub-rede corporativa interna
  sudo ufw allow from 10.10.10.0/24 to any port 445 proto tcp
  sudo ufw deny 445/tcp
  sudo ufw deny 139/tcp
  ```
- **Desativar SMBv1 e enumeração anônima:** bloquear *null sessions*, exigir SMB2/SMB3 e assinatura obrigatória (*SMB Signing*) — modelo completo em [configs/smb_hardening.conf](../configs/smb_hardening.conf).
- **Política de senhas alinhada ao NIST SP 800-63B:** priorizar comprimento (passphrases), bloquear senhas presentes em listas conhecidas de vazamentos e impedir reutilização.
- **Princípio do menor privilégio:** restringir compartilhamentos administrativos (`ADMIN$`, `C$`) e revisar periodicamente permissões (ACLs).

---

## 2. Detecção e Monitoramento de Logs (Blue Team / SIEM)

Conhecer o rastro deixado nos logs permite diferenciar rapidamente um erro esporádico de usuário de uma tentativa automatizada:

| Serviço | Logs Típicos (Linux) | Padrão de *Brute Force* Clássico | Padrão de *Password Spraying* |
| :--- | :--- | :--- | :--- |
| **SSH / SFTP** | `/var/log/auth.log` ou `journalctl -u ssh` | Dezenas/centenas de `Failed password` para **1 usuário** em poucos segundos. | 1 a 2 falhas distribuídas em **muitos usuários distintos** a partir do mesmo IP/sub-rede. |
| **FTP (`vsftpd`)** | `/var/log/vsftpd.log` | Alta frequência de `FAIL LOGIN` repetidos no mesmo host/conta. | `FAIL LOGIN` espaçados percorrendo diversas contas válidas do sistema. |
| **Web (Nginx/Apache)** | `/var/log/nginx/access.log` · `/var/log/apache2/access.log` | Rajadas de `POST /login` com mesmo *User-Agent* e respostas uniformes de falha. | Requisições `POST /login` de baixa frequência ou distribuídas com múltiplos usuários. |
| **SMB (Samba / Windows)** | `/var/log/samba/log.*` · Windows Event ID `4625` | Múltiplos eventos `4625` (*Logon Failure*) em sequência para a mesma conta. | Eventos `4625` em múltiplas contas diferentes vindos da mesma estação/IP + consultas prévias de enumeração. |

---

## 3. Defesa em Profundidade e Monitoramento com IA/ML

Ferramentas clássicas de tentativa e erro operam sem consciência de contexto. Organizações maduras combinam camadas técnicas e analíticas para barrar ataques lentos ou distribuídos (*password spraying* e *credential stuffing*):

| Camada de Defesa | Controles Recomendados |
| :--- | :--- |
| **Identidade (IAM)** | Autenticação federada (OAuth 2.0 / OIDC / SAML), MFA obrigatório, *Conditional Access* e senhas únicas via gerenciador corporativo. |
| **Aplicação e Borda** | WAF, *rate limiting* adaptativo, tokens anti-CSRF, cookies `HttpOnly`/`Secure`/`SameSite`, hash Argon2id. |
| **Rede** | Segmentação por VLAN, *Zero Trust*, bloqueio de portas legadas (FTP/Telnet/SMBv1), VPN para acessos administrativos. |
| **Detecção (SIEM / UEBA + IA)** | Análise comportamental com Machine Learning avaliando **horário de login, geolocalização (*impossible travel*), dispositivo, velocidade de requisições e correlação multi-conta**. |
| **Governança e Auditoria** | Varreduras periódicas autorizadas (combinando scanners de vulnerabilidades como OpenVAS com auditorias controladas de credenciais) e conscientização contínua. |

---

## 4. Checklist Rápido de Hardening

- [ ] Contas padrão removidas ou substituídas por credenciais fortes e exclusivas.
- [ ] MFA habilitado em todos os acessos críticos e administrativos.
- [ ] Serviços em texto claro (FTP, Telnet, HTTP sem TLS para login) desativados.
- [ ] SSH endurecido (`PermitRootLogin no`, autenticação por chave) e protegido por Fail2Ban.
- [ ] SMB restrito estritamente à rede interna segmentada, sem SMBv1 e sem enumeração anônima.
- [ ] *Rate limiting* (HTTP `429`), bloqueio progressivo e anti-CSRF ativos nos endpoints de autenticação.
- [ ] Logs de autenticação centralizados em SIEM com regras de alerta tanto para *brute force* quanto para *password spraying*.

---

[← Voltar ao README](../README.md) · [← 02: Cenários e Metodologia](02-cenarios-e-metodologia.md)
