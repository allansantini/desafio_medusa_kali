# 01 — Preparação do Ambiente de Laboratório Isolado

Este documento descreve a arquitetura e os cuidados necessários para montar um ambiente seguro de estudos no **Oracle VirtualBox**, garantindo que todas as práticas de auditoria ocorram exclusivamente em rede privada local.

---

## 1. Componentes do Laboratório

| Componente | Função no Laboratório | Observações |
| :--- | :--- | :--- |
| **Oracle VirtualBox** | Hipervisor de virtualização local | Permite criar redes isoladas e gerenciar snapshots com facilidade. |
| **Kali Linux (VM 1)** | Estação de auditoria e análise de segurança | Distribuição Linux focada em segurança da informação com ferramentas de diagnóstico pré-instaladas. |
| **Metasploitable 2 (VM 2)** | Ambiente-alvo intencionalmente vulnerável | Sistema Linux didático que hospeda serviços legados (FTP, SMB) e aplicações de treino como o **DVWA**. |

---

## 2. Isolamento de Rede (*Host-Only Adapter*)

> [!IMPORTANT]
> **Regra de ouro em laboratório:** máquinas intencionalmente vulneráveis como o Metasploitable 2 **nunca** devem ser conectadas em modo *Bridge* ou expostas diretamente à rede corporativa/internet.

### Configuração recomendada no VirtualBox
1. Criar ou verificar uma rede em **Arquivo -> Ferramentas -> Gerenciador de Rede -> Redes Exclusivas de Hospedeiro (*Host-Only*)** (faixa típica `192.168.56.0/24` com DHCP habilitado).
2. Configurar o adaptador de rede tanto do **Kali Linux** quanto do **Metasploitable 2** para **Placa exclusiva de hospedeiro (*Host-Only Adapter*)**.
3. Dessa forma, as duas VMs comunicam-se privadamente entre si e com o hospedeiro, mantendo o alvo completamente isolado da internet.

---

## 3. Boas Práticas Antes de Iniciar os Testes

- **Criação de Snapshot:** antes de iniciar qualquer cenário prático, criar um *Snapshot* chamado `configuracao_inicial` na VM do Metasploitable 2 (e opcionalmente no Kali Linux) para permitir restauração imediata caso algum serviço trave ou alguma configuração seja alterada.
- **Identificação de endereçamento local:** verificar o endereço IP atribuído na interface *Host-Only* de cada VM (`ip a`), confirmando que ambas pertencem à mesma sub-rede privada (por exemplo, `192.168.56.x`).
- **Validação de conectividade:** testar o alcance básico entre a VM de auditoria e a VM alvo usando `ping` com contagem limitada de pacotes antes de iniciar o mapeamento de serviços.
- **Registro organizado de evidências:** salvar notas de saída e capturas de tela relevantes na pasta `images/` para compor a documentação técnica do portfólio.
