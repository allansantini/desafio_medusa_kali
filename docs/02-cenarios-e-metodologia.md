[← Voltar ao README](../README.md) · [← 01: Ambiente de Laboratório](01-ambiente-laboratorio.md) · [03: Mitigações e Defesa →](03-mitigacoes-e-defesa.md)

---

# 02 — Cenários de Estudo, Mapeamento de Riscos e Metodologia

Este documento consolida a metodologia analítica aplicada nos três cenários do desafio em laboratório controlado, relacionando cada cenário aos principais referenciais da indústria (**MITRE ATT&CK**, **OWASP** e **CWE**), aos cuidados contra falsos positivos e a um modelo estruturado para registro das evidências do seu laboratório.

---

## Fluxo Geral de Auditoria Controlada

```mermaid
flowchart TD
    A["1. Isolamento e Conectividade\n(Rede Isolada + Snapshot/Checkpoint)"] --> B["2. Reconhecimento de Serviços\n(Mapeamento de portas e versões)"]
    B --> C["3. Preparação de Listas Didáticas\n(wordlists/ de laboratório)"]
    C --> D["4. Avaliação Controlada por Cenário\n(FTP · DVWA Web · SMB)"]
    D --> E["5. Validação Manual e Triagem\n(Descarte de falsos positivos)"]
    E --> F["6. Relatório, Logs e Hardening\n(docs/03-mitigacoes-e-defesa.md)"]
```

---

## Mapeamento de Riscos (MITRE ATT&CK · OWASP · CWE)

| Cenário | Vetor Analisado | MITRE ATT&CK | Classificação OWASP / CWE | Impacto Potencial |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **FTP (Porta 21)** — Credenciais padrão em texto claro | `T1110.001` (*Password Guessing*) | **CWE-319** (*Cleartext Transmission*) · **CWE-521** (*Weak Password*) | Acesso a arquivos do servidor e exposição de credenciais em rede. |
| **2** | **Formulário Web (HTTP 80)** — Automação de login sem controles | `T1110` (*Brute Force*) | **OWASP A07:2021** (*Identification & Auth Failures*) · **CWE-307** | Comprometimento de contas administrativas e dados da aplicação. |
| **3** | **SMB (Portas 139/445)** — Enumeração + *Password Spraying* | `T1087` (*Account Discovery*) · `T1110.003` (*Password Spraying*) | **CWE-200** (*Exposure of Sensitive Info*) · **CWE-307** | Acesso a compartilhamentos corporativos e vetor para movimentação lateral. |

---

## Cenário 1 — Auditoria de Credenciais em Serviço FTP (Porta 21)

### Contexto
O protocolo **FTP** (*File Transfer Protocol*) é um serviço legado que transmite credenciais e dados **sem criptografia**. Quando mantido ativo com versões antigas e senhas padrão, torna-se um ponto de entrada trivial.

### Etapas Metodológicas
1. **Reconhecimento inicial:** mapeamento das portas abertas (`21`, `22`, `80`, `139`, `445`) e identificação de versões de serviços (*banner grabbing*), evidenciando a exposição de daemons legados (como `vsftpd` e `OpenSSH` desatualizados).
2. **Análise de risco de exposição de banners:** versões exatas publicadas nos banners permitem correlacionar rapidamente o serviço com vulnerabilidades conhecidas (CVEs).
3. **Avaliação controlada em laboratório:** utilização de listas reduzidas e estritamente didáticas ([lab_users.txt](../wordlists/lab_users.txt) e [lab_passwords.txt](../wordlists/lab_passwords.txt)) para demonstrar o impacto de manter credenciais padrão ativas no alvo isolado.
4. **Validação manual:** confirmação controlada do acesso autenticado para comprovar o achado e registrar a evidência para o relatório de correção.

### Principais Achados
- Credenciais padrão iguais para usuário e senha continuam sendo uma das falhas mais exploradas em ambientes mal administrados.
- A ausência de criptografia em trânsito e de bloqueio após tentativas inválidas agrava drasticamente o risco.

---

## Cenário 2 — Análise de Formulários de Login Web no DVWA (Porta 80)

### Contexto
Aplicações web com autenticação baseada em formulário (*Stateful*) exigem análise prévia do protocolo HTTP antes de qualquer auditoria automatizada.

### Etapas Metodológicas
1. **Inspeção via DevTools (`Network`):** envio de uma tentativa de login inválida no formulário do **DVWA** para observar:
   - o método HTTP (`POST`) e o endpoint de destino (`/dvwa/login.php`);
   - os nomes exatos dos campos submetidos no corpo da requisição (`username`, `password`, `Login`);
   - a mensagem de retorno apresentada pela aplicação em caso de falha (`Login failed`).
2. **Critério de diferenciação de resposta:** ferramentas de auditoria HTTP dependem da comparação entre respostas de erro e sucesso (código HTTP, redirecionamento ou texto do corpo) para classificar cada tentativa.
3. **Cuidados técnicos e triagem de falsos positivos:**
   - Após uma autenticação bem-sucedida, redirecionamento ou alteração de estado de sessão/cookie, respostas subsequentes podem gerar **falsos positivos**;
   - Por isso, **toda ocorrência reportada por ferramentas automatizadas deve ser validada manualmente** e analisada com senso crítico.
4. **Limitações frente a aplicações web modernas:** formulários reais costumam empregar **tokens anti-CSRF** por requisição (como nativamente em frameworks como Django), cookies obrigatórios, CAPTCHA e renderização dinâmica em JavaScript — mecanismos que bloqueiam ferramentas tradicionais de tentativa e erro.

---

## Cenário 3 — Fluxo em Cadeia: Enumeração SMB e *Password Spraying* (Portas 139/445)

### Contexto
O protocolo **SMB** (*Server Message Block*) é amplamente empregado em redes corporativas Windows e Samba para compartilhamento de arquivos, impressoras e autenticação. Quando mal configurado ou exposto indevidamente, figura entre os vetores mais frequentes em incidentes de movimentação lateral e ransomware.

### Etapas Metodológicas
1. **Enumeração prévia:** coleta controlada de informações expostas pelo serviço SMB no alvo isolado (grupos de trabalho, compartilhamentos disponíveis, políticas de senha e nomes de contas locais/RIDs), ilustrando por que o vazamento de nomes de usuário reduz drasticamente o esforço de um atacante.
2. **Critério do *Password Spraying*:** diferentemente da força bruta tradicional (muitas senhas contra um único usuário, que aciona rapidamente o bloqueio de conta), o *password spraying* testa **poucas senhas corporativas/comuns** ([lab_smb_spray.txt](../wordlists/lab_smb_spray.txt)) contra **múltiplas contas enumeradas**, com concorrência reduzida e intervalos entre rodadas.
3. **Validação de impacto:** verificação controlada dos compartilhamentos acessíveis para demonstrar o grau de exposição de recursos internos caso uma conta válida seja comprometida.

### Principais Achados
- A combinação de **enumeração anônima habilitada** + **senhas fracas/padrão** + **ausência de segmentação** cria um caminho direto de comprometimento interno.
- Políticas de bloqueio baseadas apenas em tentativas por conta individual não bastam sozinhas contra *password spraying* — é indispensável correlacionar tentativas distribuídas em logs centralizados.

---

## Quadro de Registro de Evidências do Laboratório

Use a tabela abaixo para documentar os resultados obtidos no seu ambiente próprio e vincular capturas de tela salvas na pasta `images/`:

| Cenário | Ambiente Utilizado | Evidência / Print (`images/`) | Validação Manual | Mitigação Recomendada |
| :---: | :--- | :--- | :---: | :--- |
| **1 — FTP** | *(ex.: VirtualBox / Hyper-V)* | `images/cenario1-ftp.png` | `[ ]` Confirmado | Migrar para SFTP + chaves SSH ([sshd_hardening.conf](../configs/sshd_hardening.conf)) |
| **2 — DVWA Web** | *(ex.: VirtualBox / WSL 2 + Docker)* | `images/cenario2-dvwa.png` | `[ ]` Confirmado | Anti-CSRF + Rate Limiting ([nginx_login_ratelimit.conf](../configs/nginx_login_ratelimit.conf)) + MFA |
| **3 — SMB** | *(ex.: VirtualBox / Hyper-V)* | `images/cenario3-smb.png` | `[ ]` Confirmado | Segmentação + bloquear SMBv1 e anônimo ([smb_hardening.conf](../configs/smb_hardening.conf)) |

---

[← Voltar ao README](../README.md) · [← 01: Ambiente de Laboratório](01-ambiente-laboratorio.md) · [03: Mitigações e Defesa →](03-mitigacoes-e-defesa.md)
