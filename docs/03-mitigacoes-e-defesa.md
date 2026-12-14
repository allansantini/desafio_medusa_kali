# 03 — Recomendações de Mitigação e Defesa em Profundidade

O objetivo principal de estudar técnicas de auditoria de credenciais é **fortalecer a postura defensiva** de sistemas, redes e aplicações. Abaixo estão organizadas as contramedidas recomendadas para cada cenário analisado, bem como diretrizes modernas de detecção.

---

## 1. Mitigações por Cenário

### Cenário 1 — Proteção de Transferência de Arquivos (FTP)
- **Desativar FTP legado:** substituir FTP (porta 21, texto claro) por **SFTP** (sobre SSH) ou **SCP**, garantindo criptografia de credenciais e dados em trânsito.
- **Eliminar credenciais padrão:** alterar ou remover imediatamente contas padrão de instalação e desabilitar login anônimo.
- **Autenticação por chaves:** preferir chaves criptográficas (SSH/SFTP) em vez de senhas simples.
- **Manter serviços atualizados e ocultar banners:** aplicar *patches* regularmente e minimizar informações de versão expostas.
- **Proteção contra tentativas repetidas:** implementar bloqueio temporário por IP (ex.: *Fail2Ban*) e alertas de falhas consecutivas de autenticação.

### Cenário 2 — Proteção de Formulários Web e APIs
- **Tokens anti-CSRF:** exigir tokens únicos por sessão/requisição em formulários críticos (recurso nativo em frameworks modernos como Django, Spring Security e ASP.NET Core).
- **Limitação de taxa (*Rate Limiting*) e *throttling*:** restringir tentativas por IP, conta e sessão, aplicando atrasos progressivos (*exponential backoff*).
- **MFA (*Multi-Factor Authentication*):** tornar a autenticação multifator obrigatória (preferencialmente FIDO2/WebAuthn ou app autenticador), impedindo acesso mesmo quando a senha é comprometida.
- **Desafios comportamentais / CAPTCHA:** acionar verificação adicional após falhas sucessivas ou tráfego automatizado anômalo.
- **Mensagens de erro genéricas:** retornar mensagens uniformes (*"Credenciais inválidas"*) para impedir a enumeração de usuários válidos pelo formulário de login.
- **WAF (*Web Application Firewall*):** filtrar padrões automatizados de requisição e bloquear origens abusivas.

### Cenário 3 — Proteção de Serviços SMB e Redes Corporativas
- **Segmentação de rede:** nunca expor portas SMB (`139`/`445`) à internet ou a segmentos não confiáveis; isolar servidores críticos por VLANs e firewalls internos.
- **Desativar enumeração anônima e protocolos legados:** bloquear *null sessions*, desabilitar SMBv1 e exigir assinatura SMB (*SMB Signing*) e criptografia quando suportado.
- **Política de senhas fortes e bloqueio inteligente:** proibir senhas comuns/vazadas (bloqueio contra listas conhecidas de vazamentos), exigir comprimento adequado (passphrases) e impedir reutilização.
- **Princípio do menor privilégio:** restringir compartilhamentos administrativos (`ADMIN$`, `C$`) e revisar periodicamente permissões (ACLs) de pastas de rede.

---

## 2. Defesa em Profundidade e Monitoramento com IA/ML

Ferramentas clássicas de tentativa e erro operam sem consciência de contexto. Organizações maduras combinam camadas técnicas e analíticas para detectar ataques lentos ou distribuídos (como *password spraying* e *credential stuffing*):

| Camada de Defesa | Controles Recomendados |
| :--- | :--- |
| **Identidade (IAM)** | Autenticação federada (OAuth 2.0 / OIDC / SAML), MFA obrigatório, *Conditional Access* e senhas únicas com gerenciador corporativo. |
| **Aplicação e Borda** | WAF, *rate limiting* adaptativo, tokens anti-CSRF, cookies `HttpOnly`/`Secure`/`SameSite`. |
| **Rede** | Segmentação, *Zero Trust*, bloqueio de portas legadas (FTP/Telnet/SMBv1), VPN para acessos administrativos. |
| **Detecção (SIEM / UEBA + IA)** | Análise comportamental com Machine Learning avaliando **horário de login, geolocalização, dispositivo, velocidade de requisições e múltiplas contas falhando com a mesma origem**. |
| **Governança e Auditoria** | Varreduras periódicas autorizadas (combinando scanners de vulnerabilidades como OpenVAS com auditorias controladas de credenciais) e treinamento contínuo das equipes. |

---

## 3. Checklist Rápido de Hardening

- [ ] Contas padrão removidas ou com senhas fortes exclusivas.
- [ ] MFA habilitado em todos os acessos críticos e administrativos.
- [ ] Serviços em texto claro (FTP, Telnet, HTTP para login) desativados.
- [ ] SMB restrito estritamente à rede interna segmentada e sem enumeração anônima.
- [ ] *Rate limiting*, bloqueio progressivo e anti-CSRF ativos nos endpoints de autenticação.
- [ ] Logs de autenticação centralizados em SIEM com alertas para picos de falhas (*brute force* e *password spraying*).
