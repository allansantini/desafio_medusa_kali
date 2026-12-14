# 01 — Preparação do Ambiente de Laboratório Isolado

Este documento apresenta **três opções completas e passo a passo** para montar o laboratório controlado de estudos de cibersegurança no Windows:

1. **Oracle VirtualBox** *(opção recomendada para replicar fielmente o lab das aulas)*
2. **Microsoft Hyper-V** *(hipervisor nativo do Windows Pro/Enterprise/Education)*
3. **WSL 2 (*Windows Subsystem for Linux*)** *(alternativa leve para rodar o Kali Linux integrado ao Windows)*

> [!WARNING]
> **Regra de ouro em laboratório:** máquinas ou containers intencionalmente vulneráveis (como **Metasploitable 2** e **DVWA**) **nunca** devem ser expostos à internet ou conectados em modo *Bridge* à sua rede doméstica/corporativa. Utilize sempre redes isoladas (*Host-Only*, *Private/Internal Switch* ou rede Docker interna/localhost).

---

## Comparativo Rápido das 3 Opções

| Critério | Oracle VirtualBox | Microsoft Hyper-V | WSL 2 |
| :--- | :--- | :--- | :--- |
| **Edição do Windows** | Qualquer edição (Home, Pro, etc.) | Windows Pro, Enterprise ou Education | Windows 10 (2004+) ou Windows 11 (qualquer edição) |
| **Isolamento de rede** | Rede *Host-Only* (com DHCP nativo) | *Private* ou *Internal Switch* (IP estático) | Rede Docker interna / `localhost` ou híbrido com VM |
| **Snapshots / Restauração** | Snapshots nativos | Checkpoints nativos | `wsl --export` / `wsl --import` (ou recriação de container) |
| **Roda Metasploitable 2?** | Sim, nativamente (`.vmdk`) | Sim, convertendo `.vmdk` para `.vhdx` (VM Geração 1) | Não nativamente (usa modo híbrido com VM ou containers como DVWA) |
| **Consumo de recursos** | Médio a alto (2 VMs completas) | Médio (excelente desempenho nativo no Windows) | Baixo (ideal para máquinas com menos RAM) |

> [!TIP]
> **Atenção sobre compatibilidade no Windows:** ativar o **Hyper-V** ou o **WSL 2** habilita a Plataforma de Máquina Virtual do Windows. Em versões antigas do VirtualBox isso causava conflito de desempenho; utilize sempre a versão mais recente do VirtualBox (7.x+) caso queira manter VirtualBox e WSL 2 na mesma máquina.

---

## Opção 1 — Oracle VirtualBox (Passo a Passo)

Ideal para reproduzir integralmente o laboratório do curso com **Kali Linux** e **Metasploitable 2** isolados em rede *Host-Only*.

### Pré-requisitos
- Baixar e instalar o [Oracle VirtualBox](https://www.virtualbox.org/).
- Baixar a imagem pronta do **Kali Linux para VirtualBox** em [kali.org](https://www.kali.org/get-kali/#kali-virtual-machines).
- Baixar a imagem do **Metasploitable 2** (arquivo `.zip` contendo o disco `.vmdk`).

### Passo a passo

#### 1. Criar e verificar a rede isolada (*Host-Only*)
1. Abra o **Oracle VirtualBox**.
2. Acesse **Arquivo -> Ferramentas -> Gerenciador de Rede** (ou **Rede** no menu lateral).
3. Na aba **Redes Exclusivas de Hospedeiro (*Host-Only Networks*)**, confirme a existência de uma interface (ex.: `VirtualBox Host-Only Ethernet Adapter`, faixa padrão `192.168.56.0/24`).
4. Clique na aba **Servidor DHCP** dessa interface e verifique se **Habilitar Servidor** está marcado (isso distribuirá IPs automaticamente entre as VMs sem expô-las à internet).

#### 2. Importar a VM do Kali Linux
1. Extraia o arquivo compactado baixado do Kali Linux.
2. No VirtualBox, clique em **Máquina -> Adicionar** e selecione o arquivo `.vbox` extraído (ou dê duplo clique nele).
3. Selecione a VM do Kali Linux -> **Configurações -> Rede**:
   - **Adaptador 1:** conectado a **Placa exclusiva de hospedeiro (*Host-Only Adapter*)**.
   - *(Opcional: deixe o Adaptador 1 em NAT apenas durante a atualização inicial `sudo apt update`, e depois mude para Host-Only durante as práticas.)*

#### 3. Criar a VM do Metasploitable 2
1. Extraia o `.zip` do Metasploitable 2 em uma pasta permanente do seu disco.
2. No VirtualBox, clique em **Novo**:
   - **Nome:** `Metasploitable2`
   - **Tipo:** `Linux` | **Subtipo/Versão:** `Ubuntu (64-bit)` (ou `Linux 2.6 / 3.x / 4.x`)
   - **Memória RAM:** `1024 MB` (1 GB é suficiente) | **CPU:** `1` ou `2` núcleos
   - **Disco rígido:** selecione **Utilizar um arquivo de disco rígido virtual existente** e aponte para `Metasploitable.vmdk`.
3. Abra **Configurações -> Rede** da VM `Metasploitable2`:
   - **Adaptador 1:** conectado a **Placa exclusiva de hospedeiro (*Host-Only Adapter*)** (mesma interface do Kali).

#### 4. Criar Snapshots de segurança
1. Antes de iniciar os exercícios, selecione a VM `Metasploitable2` -> menu **Snapshots** -> **Tirar** -> nomeie como `configuracao_inicial`.
2. Faça o mesmo no **Kali Linux** se desejar restaurar o estado limpo após os testes.

#### 5. Iniciar e validar a conectividade
1. Inicie as duas VMs e faça login no ambiente de laboratório:
   - **Kali Linux:** credenciais padrão da imagem (`kali` / `kali` — altere após o primeiro login se desejar).
   - **Metasploitable 2:** credenciais didáticas da imagem (`msfadmin` / `msfadmin`).
2. No terminal do **Metasploitable 2**, descubra o IP atribuído na rede *Host-Only*:
   ```bash
   ip a
   ```
   Anote o endereço da interface local (exemplo: `192.168.56.102`).
3. No terminal do **Kali Linux**, valide a comunicação privada entre as duas máquinas:
   ```bash
   ping -c 3 192.168.56.102
   ```
   Se houver resposta dos 3 pacotes, o laboratório no VirtualBox está pronto e isolado.

---

## Opção 2 — Microsoft Hyper-V (Passo a Passo)

Excelente opção para quem utiliza **Windows 10/11 Pro, Enterprise ou Education**, oferecendo virtualização nativa com ótimo desempenho e gerenciamento via **Checkpoints**.

### Pré-requisitos
- Windows 10/11 **Pro, Enterprise ou Education** (64 bits) com virtualização (VT-x / AMD-V) habilitada na BIOS/UEFI.
- Imagem ISO do **Kali Linux** ([kali.org](https://www.kali.org/get-kali/#kali-installer-images)).
- Imagem do **Metasploitable 2** (`.vmdk`) + ferramenta gratuita para conversão de disco `.vmdk` -> `.vhdx` (como **StarWind V2V Converter** ou `qemu-img`).

### Passo a passo

#### 1. Habilitar o Hyper-V no Windows
1. Abra o **PowerShell como Administrador** e execute:
   ```powershell
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
   ```
2. Reinicie o computador quando solicitado.
3. Após reiniciar, abra o **Gerenciador do Hyper-V** pelo Menu Iniciar.

#### 2. Criar um Comutador Virtual Isolado (*Private* ou *Internal Switch*)
> [!IMPORTANT]
> Não utilize o **Default Switch** para o Metasploitable 2, pois ele fornece NAT com acesso à internet. Crie um comutador **Privado** (comunicação apenas entre VMs) ou **Interno** (comunicação entre VMs e o host Windows, sem internet).

1. No Gerenciador do Hyper-V, clique em **Gerenciador de Comutadores Virtuais** (painel direito).
2. Selecione **Interno** (ou **Privado**) -> clique em **Criar Comutador Virtual**.
3. Nomeie como `Lab-Ciber-Isolado` e clique em **OK**.
   *(Via PowerShell como Administrador: `New-VMSwitch -Name "Lab-Ciber-Isolado" -SwitchType Internal`)*

#### 3. Converter o disco do Metasploitable 2 (`.vmdk` -> `.vhdx`)
O Hyper-V trabalha nativamente com discos `.vhd`/`.vhdx`. Converta o arquivo `Metasploitable.vmdk` usando uma das opções:
- **Via `qemu-img`:**
  ```powershell
  qemu-img convert -f vmdk -O vhdx Metasploitable.vmdk Metasploitable.vhdx
  ```
- **Via interface gráfica:** utilize o **StarWind V2V Converter** selecionando *Local file -> Metasploitable.vmdk -> Local file -> VHD/VHDX (Microsoft Hyper-V)*.

#### 4. Criar a VM do Metasploitable 2 no Hyper-V
1. Clique em **Novo -> Máquina Virtual**:
   - **Nome:** `Metasploitable2`
   - **Geração:** **Geração 1** *(obrigatório para compatibilidade com o kernel legado do Metasploitable 2)*
   - **Memória:** `1024 MB` (desmarque Memória Dinâmica para maior estabilidade)
   - **Rede:** selecione `Lab-Ciber-Isolado`
   - **Disco Rígido Virtual:** selecione **Usar um disco rígido virtual existente** e aponte para `Metasploitable.vhdx`.
2. Finalize o assistente.

#### 5. Criar a VM do Kali Linux no Hyper-V
1. Clique em **Novo -> Máquina Virtual**:
   - **Nome:** `Kali-Lab`
   - **Geração:** **Geração 2** (desative *Inicialização Segura / Secure Boot* em **Configurações -> Segurança** caso o instalador exija)
   - **Memória:** `4096 MB` (4 GB recomendados) | **CPU:** `2` núcleos
   - **Rede:** durante a instalação de pacotes você pode usar temporariamente o `Default Switch`; depois, troque para `Lab-Ciber-Isolado` (ou adicione um segundo adaptador de rede ligado a `Lab-Ciber-Isolado`).
   - **Disco:** crie um novo `.vhdx` (ex.: `40 GB`) e anexe a ISO do Kali Linux em **Opções de Instalação**.
2. Conclua a instalação do Kali Linux.

#### 6. Configurar IPs estáticos na rede isolada
Como o comutador **Interno/Privado** do Hyper-V não inclui servidor DHCP automático, atribua IPs na mesma sub-rede privada (ex.: `10.10.10.0/24`):
- **No Metasploitable 2** (após login `msfadmin`/`msfadmin`):
  ```bash
  sudo ifconfig eth0 10.10.10.20 netmask 255.255.255.0 up
  ```
- **No Kali Linux** (ajuste o nome da interface conforme `ip a`, ex.: `eth0`):
  ```bash
  sudo ip addr add 10.10.10.10/24 dev eth0
  sudo ip link set eth0 up
  ```

#### 7. Criar Checkpoints e validar conectividade
1. No Gerenciador do Hyper-V, clique com o botão direito em `Metasploitable2` -> **Ponto de Verificação (*Checkpoint*)** para salvar o estado inicial limpo.
2. No terminal do **Kali Linux**, valide a comunicação com o alvo:
   ```bash
   ping -c 3 10.10.10.20
   ```
   Com respostas confirmadas, o laboratório isolado no Hyper-V está pronto.

---

## Opção 3 — WSL 2 (*Windows Subsystem for Linux*) (Passo a Passo)

Alternativa leve e rápida para executar o **Kali Linux** diretamente no Windows sem o peso de uma máquina virtual completa para a estação de auditoria.

> [!NOTE]
> **Entendendo o papel do WSL 2 neste laboratório:** o WSL 2 executa distribuições Linux compartilhando o kernel gerenciado pelo Windows, portanto **não inicializa diretamente discos de VM legados como o Metasploitable 2 (`.vmdk`)**. Para montar o laboratório completo com WSL 2, você instala o **Kali Linux no WSL 2** e combina-o com um dos dois cenários de alvo isolado descritos no Passo 4 abaixo:
> - **Modo Híbrido (3A):** Kali no WSL 2 + Metasploitable 2 em rede isolada no VirtualBox ou Hyper-V; ou
> - **Modo Containers Locais (3B):** Kali no WSL 2 + aplicação vulnerável **DVWA** rodando em container isolado (`localhost` / rede Docker interna).

### Passo a passo

#### 1. Instalar o WSL 2 no Windows
1. Abra o **PowerShell como Administrador** e execute:
   ```powershell
   wsl --install --no-distribution
   ```
2. Reinicie o computador caso o WSL ainda não estivesse habilitado.
3. Confirme que a versão padrão é o **WSL 2**:
   ```powershell
   wsl --set-default-version 2
   ```

#### 2. Instalar o Kali Linux no WSL 2
1. No PowerShell, instale a distribuição oficial do Kali Linux:
   ```powershell
   wsl --install -d kali-linux
   ```
2. Ao abrir o terminal do Kali pela primeira vez, defina seu **usuário** e **senha** locais do ambiente WSL.

#### 3. Atualizar o sistema e instalar as ferramentas essenciais
A imagem inicial do Kali no WSL é minimalista. Dentro do terminal do Kali Linux, atualize os pacotes e instale os utilitários de laboratório:
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nmap ftp smbclient enum4linux medusa curl iputils-ping
```
*(Opcional — interface gráfica no WSL 2: se desejar usar o desktop completo do Kali e o Firefox dentro do WSL, instale o **Win-KeX** com `sudo apt install -y kali-win-kex` e inicie com `kex --win -s`.)*

#### 4. Configurar o ambiente-alvo isolado (escolha 3A ou 3B)

##### Subopção 3A — Modo Híbrido (WSL 2 + Metasploitable 2 no VirtualBox ou Hyper-V)
1. Suba apenas a VM do **Metasploitable 2** seguindo os passos da **Opção 1 (VirtualBox — Host-Only)** ou **Opção 2 (Hyper-V — Internal Switch)**.
2. Como o adaptador *Host-Only* (VirtualBox) e o *Internal Switch* (Hyper-V) criam uma interface virtual acessível pelo host Windows, valide a partir do **Kali no WSL 2** se o IP do alvo está acessível:
   ```bash
   ping -c 3 192.168.56.102
   ```
   *(No Hyper-V com Internal Switch, atribua também um IP da sub-rede `10.10.10.1/24` ao adaptador `vEthernet (Lab-Ciber-Isolado)` no Windows para que o host e o WSL alcancem `10.10.10.20`.)*

##### Subopção 3B — Modo Leve com Containers (WSL 2 + DVWA local)
Ideal para estudar o **Cenário 2 (Formulário Web DVWA)** com baixo consumo de RAM, sem precisar de VM do Metasploitable 2:
1. Instale o **Docker Desktop for Windows** com integração ao **WSL 2** habilitada (ou instale `docker.io` diretamente no WSL 2).
2. Inicie o container de treinamento do **DVWA** vinculado **exclusivamente ao endereço de loopback (`127.0.0.1`)**, garantindo que não fique exposto à sua rede local:
   ```bash
   docker run -d --name dvwa-lab -p 127.0.0.1:8080:80 vulnerables/web-dvwa
   ```
3. Acesse `http://127.0.0.1:8080` no navegador do Windows para inspecionar o formulário no *DevTools -> Network* e inicialize o banco didático clicando em **Create / Reset Database**.
4. Ao finalizar os estudos, pare e remova o container de treino:
   ```bash
   docker rm -f dvwa-lab
   ```

#### 5. Backup (equivalente ao Snapshot) no WSL 2
Antes de alterações grandes no seu ambiente Kali no WSL 2, você pode exportar uma cópia limpa a partir do PowerShell:
```powershell
wsl --export kali-linux C:\Backups\kali-lab-inicial.tar
```
Para restaurar futuramente, utilize `wsl --import`.

---

## Checklist Final Antes de Iniciar os Cenários

- [ ] Ambiente-alvo completamente isolado da internet (*Host-Only*, *Internal/Private Switch* ou `127.0.0.1`).
- [ ] Snapshot / Checkpoint / backup inicial criado antes dos testes.
- [ ] Endereço IP do alvo confirmado e conectividade validada com `ping`.
- [ ] Pasta `images/` pronta para salvar evidências e capturas de tela dos exercícios.
