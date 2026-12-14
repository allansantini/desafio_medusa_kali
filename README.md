# Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

![DIO](https://img.shields.io/badge/DIO-Bootcamp_Santander_Ciberseguran%C3%A7a-red?style=for-the-badge)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-Laborat%C3%B3rio_Controlado-557C94?style=for-the-badge&logo=kalilinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Host--Only-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-Internal_Switch-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![WSL 2](https://img.shields.io/badge/WSL_2-Kali_Linux-4E9A06?style=for-the-badge&logo=linux&logoColor=white)
![Foco](https://img.shields.io/badge/Foco-Auditoria_%C3%89tica_%26_Defesa-2E7D32?style=for-the-badge)
![Licença](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue?style=for-the-badge)

Repositório desenvolvido como entrega do **Desafio de Projeto** do **Módulo 4 — Pentest e Análise de Vulnerabilidades** do **Bootcamp Santander — Cibersegurança do Zero à Prática** na [DIO](https://www.dio.me/).

> [!WARNING]
> **Aviso Ético e Legal:** Todo o conteúdo, arquitetura de laboratório, configurações defensivas e listas didáticas deste repositório destinam-se **exclusivamente a fins educacionais e de auditoria defensiva em ambiente 100% isolado** (máquinas virtuais ou containers locais em rede privada). Nunca execute testes de segurança contra sistemas sem autorização formal e explícita.

---

## 🧭 Sumário

- [Objetivos de Aprendizagem](#-objetivos-de-aprendizagem)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Arquitetura do Laboratório Controlado](#-arquitetura-do-laboratório-controlado)
- [Fundamentos Estudados](#-fundamentos-estudados)
- [Resumo dos Cenários Documentados](#-resumo-dos-cenários-documentados)
- [Limitações Atuais e Defesa em Profundidade](#-limitações-atuais-e-defesa-em-profundidade)
- [Referências Oficiais](#-referências-oficiais)

---

## 🎯 Objetivos de Aprendizagem

- Compreender como diferentes modelos de autenticação (*Stateless*, *Stateful* e *Federada*) influenciam a exposição a testes automatizados de credenciais.
- Diferenciar técnicas de auditoria de senhas: **Dicionário**, **Força Bruta Pura (Permutação)**, **Ataque Híbrido**, ***Password Spraying*** e ***Credential Stuffing***.
- Configurar um laboratório seguro e isolado em **Windows, macOS ou Linux**, escolhendo entre **Oracle VirtualBox**, **hipervisor nativo** (**Hyper-V** / **KVM** / **UTM**) ou **ambiente leve** (**WSL 2** / **Docker**).
- Analisar três cenários clássicos de exposição de credenciais (**FTP**, **Formulário Web DVWA** e **Enumeração SMB + Password Spraying**).
- Reconhecer limitações de ferramentas clássicas diante de controles modernos e propor **medidas práticas de mitigação e defesa em profundidade**.

---

## 📁 Estrutura do Repositório

```text
desafio_medusa_kali/
├── README.md                          # Visão geral do projeto, arquitetura, cenários e conclusões
├── LICENSE                            # Licença MIT
├── .gitignore                         # Exclusão de arquivos temporários e logs locais
├── docs/
│   ├── 01-ambiente-laboratorio.md     # Passo a passo multiplataforma (Windows/macOS/Linux): VirtualBox, Hyper-V/KVM/UTM e WSL 2/Docker
│   ├── 02-cenarios-e-metodologia.md   # Metodologia dos 3 cenários, mapeamento MITRE ATT&CK/OWASP/CWE e tabela de evidências
│   └── 03-mitigacoes-e-defesa.md      # Guia de Hardening, Detecção em Logs (Blue Team) e Defesa em Profundidade
├── configs/
│   ├── README.md                      # Índice dos modelos de configuração defensiva
│   ├── sshd_hardening.conf            # Hardening de SSH/SFTP (substituindo FTP legado)
│   ├── fail2ban_jail.local            # Bloqueio progressivo de tentativas abusivas (Fail2Ban)
│   ├── nginx_login_ratelimit.conf     # Rate limiting (HTTP 429) e cabeçalhos de segurança para login web
│   └── smb_hardening.conf             # Hardening de Samba/SMB (sem SMBv1 e sem enumeração anônima)
├── wordlists/
│   ├── README.md                      # Notas éticas e critérios de criação das listas didáticas
│   ├── lab_users.txt                  # Usuários didáticos de laboratório (Metasploitable 2 / DVWA)
│   ├── lab_passwords.txt              # Senhas didáticas de laboratório (padrões fracos/conhecidos)
│   └── lab_smb_spray.txt              # Lista reduzida de laboratório para estudo de Password Spraying
└── images/
    └── .gitkeep                       # Diretório reservado para evidências e capturas de tela do lab
```

---

## 🏗️ Arquitetura do Laboratório Controlado

O ambiente de estudos pode ser montado em **Windows, macOS ou Linux** por meio de **três abordagens de virtualização/execução**, sempre mantendo o alvo vulnerável isolado da internet e protegido por pontos de restauração:

- **Opção 1 — Oracle VirtualBox (Windows, macOS e Linux):** duas VMs (**Kali Linux** + **Metasploitable 2**) em **Placa Exclusiva de Hospedeiro (*Host-Only Adapter*)** com DHCP interno e *Snapshots*.
- **Opção 2 — Hipervisor Nativo (Hyper-V no Windows · KVM/QEMU no Linux · UTM no macOS):** virtualização nativa em rede privada/interna isolada com *Checkpoints* / *Snapshots*.
- **Opção 3 — Ambiente Leve (WSL 2 no Windows · Docker/Nativo no Linux · Docker/Colima + Homebrew no macOS):** estação **Kali Linux** leve combinada com o **Metasploitable 2** em VM isolada (modo híbrido) ou **DVWA** em container restrito a `127.0.0.1` / rede Docker `--internal`.

```mermaid
flowchart LR
    subgraph Host["Computador Hospedeiro (Windows · macOS · Linux)"]
        subgraph Net["Rede Privada e Isolada (Host-Only / Internal Switch / KVM Isolated / Docker --internal)"]
            KALI["Estação de Auditoria\nKali Linux (VM · WSL 2 · Container)"]
            META["Alvo Intencionalmente Vulnerável\nMetasploitable 2 / DVWA"]
            KALI <-->|"Comunicação privada\n(FTP 21 · HTTP 80 · SMB 139/445)"| META
        end
    end
```

Para o **passo a passo completo das 3 opções em Windows, macOS e Linux** e a matriz comparativa, consulte [docs/01-ambiente-laboratorio.md](docs/01-ambiente-laboratorio.md).

---

## 📚 Fundamentos Estudados

### 1. Modelos de Autenticação e Superfície de Exposição

| Modelo | Funcionamento | Exposição e Foco de Defesa |
| :--- | :--- | :--- |
| **Stateless** | Envia credenciais a cada requisição (ex.: HTTP Basic Auth), sem manter sessão no servidor. | Maior exposição a tentativas repetidas e maior custo computacional no servidor. |
| **Stateful** | Login único que emite *cookie* ou token de sessão para requisições subsequentes. | Proteção concentrada no endpoint de login (*rate limiting*, CAPTCHA, bloqueio progressivo, MFA). |
| **Federada** | Delega autenticação a provedores de identidade externos via **OAuth 2.0** ou **SAML**. | Reduz a superfície local ao herdar controles maduros de detecção e MFA do provedor. |

### 2. Técnicas Contra Credenciais

1. **Ataque de Dicionário:** testa listas prontas (*wordlists*) com senhas comuns, padrões culturais ou vazamentos públicos.
2. **Força Bruta Pura (Permutação):** testa combinações exaustivas de caracteres; torna-se inviável exponencialmente com senhas longas e complexas.
3. **Ataque Híbrido:** combina dicionários com regras de mutação (*mangling rules*, ex.: substituições de letras por símbolos/números) ou concatenação de listas (ex.: nomes + anos).
4. ***Password Spraying*:** testa **poucas senhas muito comuns contra muitos usuários** com intervalos entre rodadas, buscando evadir políticas simples de bloqueio por conta.
5. ***Credential Stuffing*:** reutilização automatizada de pares e-mail/senha vazados em um serviço contra outros serviços onde usuários repetiram credenciais.

### 3. Panorama de Ferramentas no Kali Linux

| Ferramenta | Natureza | Pontos Fortes | Limitações Principais |
| :--- | :--- | :--- | :--- |
| **THC-Hydra** | Online (rede) | Suporte a mais de 50 protocolos (SSH, FTP, HTTP/S, SMB, bancos de dados) e paralelismo. | Não indicada para auditoria offline de hashes. |
| **Ncrack** | Online (rede) | Desenvolvida pela equipe do Nmap; boa gestão de latência e modo discreto (*stealth*). | Menor flexibilidade para formulários web complexos. |
| **John the Ripper** | **Offline** (hashes/arquivos) | Auditoria offline de hashes (SO, MD5, SHA) e arquivos (ZIP, PDF, Office), com suporte a GPU/OpenCL. | Não atua diretamente contra serviços ativos em rede. |
| **WPScan** | Especializada (WordPress) | Enumeração de usuários, verificação de plugins/temas vulneráveis e auditoria de login WordPress. | Restrita ao ecossistema WordPress. |
| **Patator** | Online (modular) | Controle granular de cabeçalhos HTTP, parâmetros, atrasos e análise de respostas. | Curva de aprendizado mais elevada. |
| **Medusa** | Online (foco do desafio) | Alta velocidade, execução paralela por *threads*, saída organizada para auditoria e múltiplos protocolos. | Limitações frente a formulários modernos com anti-CSRF, cookies dinâmicos e JavaScript complexo. |

---

## 🧪 Resumo dos Cenários Documentados

A metodologia detalhada de cada cenário encontra-se em [docs/02-cenarios-e-metodologia.md](docs/02-cenarios-e-metodologia.md):

| Cenário | Serviço / Alvo no Lab | Etapa de Reconhecimento & Análise | Principal Lição de Segurança |
| :---: | :--- | :--- | :--- |
| **1** | **FTP (Porta 21)** — Metasploitable 2 | Validação de conectividade, varredura de portas e *banner grabbing* (exposição de daemon legado `vsftpd`). | Eliminar FTP em texto claro (migrar para **SFTP/SCP**), remover credenciais padrão e ocultar versões desnecessárias. |
| **2** | **Formulário Web (HTTP 80)** — DVWA | Inspeção da requisição `POST` e respostas de falha via *DevTools -> Network*; validação manual contra **falsos positivos**. | Implementar **tokens anti-CSRF**, cookies de sessão obrigatórios, **CAPTCHA**, *rate limiting* e **MFA**. |
| **3** | **SMB (Portas 139/445)** — Metasploitable 2 | Fluxo em cadeia: enumeração prévia de contas/compartilhamentos, *password spraying* controlado e validação de exposição. | **Nunca expor SMB** fora de redes segmentadas; aplicar senhas fortes, bloqueio inteligente e monitoramento de logs. |

---

## 🛡️ Limitações Atuais e Defesa em Profundidade

Uma conclusão central do projeto é que **a maioria dos incidentes reais decorre da negligência de controles básicos** (credenciais padrão ou reutilizadas, serviços internos expostos e ausência de MFA), e não de falhas inéditas.

Ao mesmo tempo, em ambientes modernos de produção, ferramentas clássicas como o Medusa enfrentam barreiras significativas:
- **WAFs (*Web Application Firewalls*)** e ***Rate Limiting*** adaptativo por IP/sessão;
- **Tokens anti-CSRF**, desafios comportamentais e **MFA resistente a phishing**;
- **Análise comportamental com IA/ML**, que avalia horário de acesso, geolocalização, dispositivo e padrão de uso para bloquear anomalias mesmo diante de credenciais válidas.

O guia completo de contramedidas, análise de logs (*Blue Team*) e *hardening* está disponível em [docs/03-mitigacoes-e-defesa.md](docs/03-mitigacoes-e-defesa.md), acompanhado de modelos práticos de configuração defensiva em [configs/](configs/README.md).

---

## 📎 Referências Oficiais

- [Kali Linux — Documentação Oficial](https://www.kali.org/)
- [Medusa — Documentação](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap — Manual Oficial](https://nmap.org/book/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MITRE ATT&CK — Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)
- [NIST SP 800-63B — Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [DIO — Bootcamp Santander Cibersegurança do Zero à Prática](https://www.dio.me/)

---

## 👤 Autor

Desenvolvido por **Allan Santini** durante o **Bootcamp Santander — Cibersegurança do Zero à Prática (DIO)**.
