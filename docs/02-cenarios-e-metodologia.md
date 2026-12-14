# 02 — Cenários de Estudo e Metodologia de Auditoria

Este documento consolida a metodologia aplicada nos três cenários do desafio em laboratório controlado, destacando o fluxo lógico de reconhecimento, análise de exposição, validação manual de resultados e controle de falsos positivos.

---

## Fluxo Geral de Auditoria Controlada

```mermaid
flowchart TD
    A["1. Isolamento e Conectividade\n(Rede Host-Only + Snapshot)"] --> B["2. Reconhecimento de Serviços\n(Mapeamento de portas e versões)"]
    B --> C["3. Preparação de Listas Didáticas\n(wordlists/ de laboratório)"]
    C --> D["4. Avaliação Controlada por Cenário\n(FTP · DVWA Web · SMB)"]
    D --> E["5. Validação Manual e Triagem\n(Descarte de falsos positivos)"]
    E --> F["6. Relatório e Mitigações\n(docs/03-mitigacoes-e-defesa.md)"]
```

---

## Cenário 1 — Auditoria de Credenciais em Serviço FTP (Porta 21)

### Contexto
O protocolo **FTP** (*File Transfer Protocol*) é um serviço legado que transmite credenciais e dados **sem criptografia**. Quando mantido ativo com versões antigas e senhas padrão, torna-se um ponto de entrada trivial.

### Etapas Metodológicas
1. **Reconhecimento inicial:** mapeamento das portas abertas (`21`, `22`, `80`, `139`, `445`) e identificação de versões de serviços (*banner grabbing*), evidenciando a exposição de daemons legados (como `vsftpd` e `OpenSSH` desatualizados).
2. **Análise de risco de exposição de banners:** versões exatas publicadas nos banners permitem correlacionar rapidamente o serviço com vulnerabilidades conhecidas (CVEs).
3. **Teste controlado em laboratório:** utilização de listas reduzidas e estritamente didáticas ([lab_users.txt](../wordlists/lab_users.txt) e [lab_passwords.txt](../wordlists/lab_passwords.txt)) para demonstrar o impacto de manter credenciais padrão ativas no alvo isolado.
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
2. **Configuração de critério de falha:** ferramentas de auditoria HTTP utilizam a presença ou ausência de uma string indicadora de falha para inferir se uma tentativa foi rejeitada.
3. **Cuidados técnicos e falsos positivos:**
   - Após uma autenticação bem-sucedida ou mudança de estado de sessão/cookie, respostas subsequentes podem gerar **falsos positivos**;
   - Por isso, **toda ocorrência reportada por ferramentas automatizadas deve ser validada manualmente** e analisada com senso crítico.
4. **Limitações frente a aplicações web modernas:** formulários reais costumam empregar **tokens anti-CSRF** por requisição (como nativamente em frameworks como Django), cookies obrigatórios, CAPTCHA e renderização dinâmica em JavaScript — mecanismos que bloqueiam ferramentas tradicionais de tentativa e erro.

---

## Cenário 3 — Fluxo em Cadeia: Enumeração SMB e *Password Spraying* (Portas 139/445)

### Contexto
O protocolo **SMB** (*Server Message Block*) é amplamente empregado em redes corporativas Windows e Samba para compartilhamento de arquivos, impressoras e autenticação. Quando mal configurado ou exposto indevidamente, figura entre os vetores mais frequentes em incidentes de movimentação lateral e ransomware.

### Etapas Metodológicas
1. **Enumeração prévia:** coleta controlada de informações expostas pelo serviço SMB no alvo isolado (grupos de trabalho, compartilhamentos disponíveis, políticas de senha e nomes de contas locais/RIDs), ilustrando por que o vazamento de nomes de usuário reduz drasticamente o esforço de um atacante.
2. **Seleção criteriosa de lista para *Password Spraying*:** diferentemente da força bruta tradicional (muitas senhas contra um único usuário, que aciona rapidamente o bloqueio de conta), o *password spraying* testa **poucas senhas corporativas/comuns** ([lab_smb_spray.txt](../wordlists/lab_smb_spray.txt)) contra **múltiplas contas enumeradas**, com concorrência reduzida e intervalos entre rodadas.
3. **Validação de impacto:** verificação controlada dos compartilhamentos acessíveis via cliente SMB (`smbclient`) para demonstrar o grau de exposição de recursos internos caso uma conta válida seja comprometida.

### Principais Achados
- A combinação de **enumeração anônima habilitada** + **senhas fracas/padrão** + **ausência de segmentação** cria um caminho direto de comprometimento interno.
- Políticas de bloqueio baseadas apenas em tentativas por conta individual não bastam sozinhas contra *password spraying* — é indispensável correlacionar tentativas distribuídas em logs centralizados.
