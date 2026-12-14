[← Voltar ao README](../README.md) · [02: Cenários e Metodologia →](02-cenarios-e-metodologia.md)

---

# 01 — Preparação do Ambiente de Laboratório Isolado (Windows, macOS e Linux)

Este documento apresenta **três abordagens completas e passo a passo** para montar o laboratório isolado de estudos de cibersegurança em **qualquer sistema operacional (Windows, macOS e Linux)**:

1. **Opção 1 — Oracle VirtualBox** *(multiplataforma: Windows, macOS e Linux)*
2. **Opção 2 — Hipervisor Nativo do Sistema Operacional** *(**Hyper-V** no Windows, **KVM/QEMU** no Linux e **UTM** no macOS)*
3. **Opção 3 — Ambiente Leve sem VM Completa** *(**WSL 2** no Windows, **Docker/Nativo** no Linux e **Docker/Colima + Homebrew** no macOS)*

> [!WARNING]
> **Regra de ouro em laboratório:** máquinas ou containers intencionalmente vulneráveis (como **Metasploitable 2** e **DVWA**) **nunca** devem ser expostos à internet ou conectados em modo *Bridge* à sua rede doméstica/corporativa. Utilize sempre redes privadas e isoladas (*Host-Only*, *Internal/Private Switch*, rede isolada no `libvirt` ou rede Docker `--internal` / `127.0.0.1`).

---

## Matriz Multiplataforma (Windows · macOS · Linux)

Como **Hyper-V** e **WSL 2** são tecnologias exclusivas do Windows, a tabela abaixo mapeia a opção exata e seu equivalente nativo em **macOS** e **Linux**:

| Abordagem | Windows | macOS (Intel e Apple Silicon) | Linux (Ubuntu/Debian, Fedora, Arch) |
| :--- | :--- | :--- | :--- |
| **Opção 1 — Multiplataforma** | **Oracle VirtualBox** (`.exe` / `winget`) | **Oracle VirtualBox** (Intel) ou **UTM** (Apple Silicon para VMs x86) | **Oracle VirtualBox** (`apt` / `dnf` / `pacman`) |
| **Opção 2 — Hipervisor Nativo** | **Microsoft Hyper-V** *(Pro/Enterprise/Education)* | **UTM** *(Apple Virtualization + QEMU)* | **KVM / QEMU + Virt-Manager** *(nativo do Kernel Linux)* |
| **Opção 3 — Ambiente Leve** | **WSL 2** (`kali-linux`) + VM alvo ou Docker | **Docker Desktop / Colima** (`kali-rolling` + DVWA) ou Homebrew | **Ferramentas nativas ou Docker** (`kali-rolling` + DVWA em rede `--internal`) |

---

## Opção 1 — Oracle VirtualBox (Windows, macOS e Linux)

Ideal para replicar fielmente o laboratório do curso com **Kali Linux** e **Metasploitable 2** isolados em rede *Host-Only*.

### Etapa A — Instalação do VirtualBox por Sistema Operacional

#### Windows
- Baixe o instalador oficial em [virtualbox.org](https://www.virtualbox.org/) **ou** instale via PowerShell:
  ```powershell
  winget install --id Oracle.VirtualBox -e
  ```
- *(Atenção: se você também usa WSL 2 ou Hyper-V no Windows, mantenha o VirtualBox na versão 7.x mais recente para melhor compatibilidade com a Plataforma de Máquina Virtual do Windows.)*

#### macOS
- **Mac com chip Intel (x86_64):** baixe o `.dmg` em [virtualbox.org](https://www.virtualbox.org/) ou execute via [Homebrew](https://brew.sh/):
  ```bash
  brew install --cask virtualbox
  ```
  Caso o macOS solicite autorização da extensão de sistema, libere em **Ajustes do Sistema -> Privacidade e Segurança** e reinicie.
- **Mac com Apple Silicon (M1 / M2 / M3 / M4 — ARM64):** o VirtualBox 7.1+ suporta VMs ARM64 (como o Kali ARM64), porém o **Metasploitable 2 é x86 (32/64 bits)** e não inicializa nativamente em VirtualBox ARM. Nesse caso, utilize a **Opção 2 (UTM com emulação x86_64)** ou a **Opção 3 (Docker/Colima com `--platform linux/amd64`)**.

#### Linux
- **Ubuntu / Debian / Mint:**
  ```bash
  sudo apt update
  sudo apt install -y virtualbox virtualbox-ext-pack
  sudo usermod -aG vboxusers $USER
  ```
- **Fedora:**
  ```bash
  sudo dnf install -y VirtualBox
  sudo usermod -aG vboxusers $USER
  ```
- **Arch Linux / Manjaro:**
  ```bash
  sudo pacman -S virtualbox virtualbox-host-modules-arch
  sudo usermod -aG vboxusers $USER
  ```
- Encerre a sessão e faça login novamente para aplicar o grupo `vboxusers`.

### Etapa B — Configuração das VMs e Rede Isolada (Igual nos 3 SOs)

1. **Baixar as imagens de laboratório:**
   - **Kali Linux (VirtualBox image):** [kali.org](https://www.kali.org/get-kali/#kali-virtual-machines)
   - **Metasploitable 2:** arquivo `.zip` contendo o disco `Metasploitable.vmdk`.
2. **Validar a rede isolada (*Host-Only*):**
   - Abra **Arquivo -> Ferramentas -> Gerenciador de Rede -> Redes Exclusivas de Hospedeiro (*Host-Only*)**.
   - Confirme uma interface (ex.: `vboxnet0` no macOS/Linux ou `VirtualBox Host-Only Ethernet Adapter` no Windows, faixa `192.168.56.0/24`) com **Servidor DHCP habilitado**.
3. **Importar o Kali Linux:**
   - Extraia a imagem baixada -> **Máquina -> Adicionar** -> selecione o arquivo `.vbox`.
   - Em **Configurações -> Rede -> Adaptador 1**, selecione **Placa exclusiva de hospedeiro (*Host-Only Adapter*)**.
4. **Criar a VM do Metasploitable 2:**
   - Extraia o `.zip` do Metasploitable 2 em uma pasta permanente.
   - Clique em **Novo**: **Nome** `Metasploitable2`, **Tipo** `Linux`, **Versão** `Ubuntu (64-bit)`, **RAM** `1024 MB`, **Disco** -> *Utilizar um arquivo de disco rígido virtual existente* -> selecione `Metasploitable.vmdk`.
   - Em **Configurações -> Rede -> Adaptador 1**, conecte à mesma rede **Host-Only**.
5. **Criar Snapshots iniciais:**
   - Selecione `Metasploitable2` -> **Snapshots -> Tirar** -> nomeie `configuracao_inicial`.
6. **Iniciar e validar conectividade:**
   - Faça login no Kali (`kali`/`kali`) e no Metasploitable 2 (`msfadmin`/`msfadmin`).
   - No Metasploitable 2, descubra o IP interno com `ip a` (ex.: `192.168.56.102`).
   - No Kali Linux, confirme o alcance privado:
     ```bash
     ping -c 3 192.168.56.102
     ```

---

## Opção 2 — Hipervisor Nativo do Sistema Operacional

> [!NOTE]
> O **Microsoft Hyper-V** é um hipervisor exclusivo do **Windows (Pro, Enterprise e Education)** — não pode ser instalado em macOS nem Linux. Abaixo está o passo a passo completo do **Hyper-V no Windows** e dos seus **equivalentes nativos diretos** no **Linux (KVM/QEMU)** e no **macOS (UTM)**.

### 2.1 Windows — Microsoft Hyper-V

#### Pré-requisitos
- Windows 10/11 **Pro, Enterprise ou Education** (64 bits) com virtualização (VT-x / AMD-V) ativada na BIOS/UEFI.
- ISO do **Kali Linux** e disco `Metasploitable.vmdk`.

#### Passo a passo
1. **Habilitar o Hyper-V** (PowerShell como Administrador):
   ```powershell
   Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
   ```
   Reinicie o computador e abra o **Gerenciador do Hyper-V**.
2. **Criar Comutador Virtual Isolado (*Internal* ou *Private Switch*):**
   > Não use o `Default Switch` para o Metasploitable 2, pois ele possui NAT com acesso à internet.
   ```powershell
   New-VMSwitch -Name "Lab-Ciber-Isolado" -SwitchType Internal
   ```
   *(Ou graficamente em **Gerenciador de Comutadores Virtuais -> Interno -> Criar Comutador Virtual**.)*
3. **Converter o disco do Metasploitable 2 (`.vmdk` -> `.vhdx`):**
   - Via `qemu-img` (`winget install SoftwareFreedomConservancy.QEMU`):
     ```powershell
     qemu-img convert -f vmdk -O vhdx Metasploitable.vmdk Metasploitable.vhdx
     ```
   - Ou via ferramenta gráfica gratuita **StarWind V2V Converter**.
4. **Criar a VM do Metasploitable 2:**
   - **Novo -> Máquina Virtual** -> Nome: `Metasploitable2` -> **Geração 1** *(obrigatório para o kernel legado)* -> RAM: `1024 MB` (sem memória dinâmica) -> Rede: `Lab-Ciber-Isolado` -> **Usar disco virtual existente** (`Metasploitable.vhdx`).
5. **Criar a VM do Kali Linux:**
   - **Novo -> Máquina Virtual** -> Nome: `Kali-Lab` -> **Geração 2** (desative *Secure Boot* em **Configurações -> Segurança** se necessário) -> RAM: `4096 MB` -> Disco novo `40 GB` -> Anexe a ISO do Kali -> Conecte à rede `Lab-Ciber-Isolado` após atualizar pacotes.
6. **Configurar IPs estáticos na rede isolada** (pois *Internal/Private Switch* não tem DHCP nativo):
   - No **Metasploitable 2**:
     ```bash
     sudo ifconfig eth0 10.10.10.20 netmask 255.255.255.0 up
     ```
   - No **Kali Linux**:
     ```bash
     sudo ip addr add 10.10.10.10/24 dev eth0
     sudo ip link set eth0 up
     ```
7. **Criar Checkpoint e validar:**
   - Botão direito em `Metasploitable2` -> **Ponto de Verificação (*Checkpoint*)**.
   - No Kali Linux: `ping -c 3 10.10.10.20`.

---

### 2.2 Linux — KVM / QEMU + Virt-Manager (Equivalente Nativo ao Hyper-V)

O **KVM** (*Kernel-based Virtual Machine*) já faz parte do Kernel Linux e entrega desempenho nativo comparável ao Hyper-V.

#### Passo a passo
1. **Verificar suporte à virtualização por hardware:**
   ```bash
   egrep -c '(vmx|svm)' /proc/cpuinfo
   ```
   *(Qualquer resultado maior que `0` indica suporte habilitado.)*
2. **Instalar KVM, QEMU, libvirt e Virt-Manager:**
   - **Ubuntu / Debian:**
     ```bash
     sudo apt update
     sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
     ```
   - **Fedora:**
     ```bash
     sudo dnf install -y @virtualization virt-manager
     ```
   - **Arch Linux:**
     ```bash
     sudo pacman -S qemu-full libvirt virt-manager dnsmasq iptables-nft
     ```
3. **Ativar serviço e permissões de usuário:**
   ```bash
   sudo systemctl enable --now libvirtd
   sudo usermod -aG libvirt,kvm $USER
   ```
   Faça logout e login novamente.
4. **Converter o disco do Metasploitable 2 (`.vmdk` -> `.qcow2`):**
   ```bash
   qemu-img convert -f vmdk -O qcow2 Metasploitable.vmdk Metasploitable.qcow2
   ```
5. **Criar rede virtual isolada no Virt-Manager:**
   - Abra o **Virt-Manager** -> **Editar -> Detalhes da Conexão -> Redes Virtuais -> `+`**.
   - Nome: `lab-ciber-isolado` | Modo: **Isolada (*Isolated*, sem encaminhamento para rede física)** | Sub-rede IPv4: `192.168.100.0/24` com DHCP habilitado.
6. **Criar as VMs e Snapshots:**
   - **Metasploitable 2:** *Importar imagem de disco existente* (`Metasploitable.qcow2`), tipo `Generic Linux`, `1024 MB` RAM, rede `lab-ciber-isolado`.
   - **Kali Linux:** *Instalar via ISO* (ou importar imagem QEMU oficial do Kali), `4096 MB` RAM, rede `lab-ciber-isolado`.
   - Crie o **Snapshot** pelo ícone de câmera (*Manage VM snapshots*) antes de iniciar os cenários.
7. **Validar conectividade:** verifique o IP do Metasploitable 2 com `ip a` e teste com `ping -c 3 <IP_ALVO>` a partir do Kali.

---

### 2.3 macOS — UTM (Equivalente Nativo ao Hyper-V — Intel e Apple Silicon)

O **[UTM](https://mac.getutm.app/)** utiliza o *Apple Virtualization Framework* e o **QEMU**, funcionando tanto em **Macs Intel** quanto em **Macs Apple Silicon (M1–M4)** — inclusive permitindo emular o **Metasploitable 2 (x86)** em chips Apple Silicon.

#### Passo a passo
1. **Instalar o UTM:**
   ```bash
   brew install --cask utm
   ```
   *(Ou baixe gratuitamente no site oficial [mac.getutm.app](https://mac.getutm.app/).)*
2. **Criar a VM do Kali Linux:**
   - Baixe a imagem ISO do Kali compatível com sua arquitetura (`ARM64` para Apple Silicon ou `x86_64` para Intel) em [kali.org](https://www.kali.org/get-kali/).
   - No UTM, clique em **`+` -> Virtualize -> Linux** -> selecione a ISO do Kali -> defina `4096 MB` RAM e `40 GB` de disco.
3. **Criar a VM do Metasploitable 2:**
   - No UTM, clique em **`+` -> Emulate** *(em Apple Silicon; ou **Virtualize** em Intel)* -> **Other / Linux**.
   - Selecione arquitetura **x86_64**, `1024 MB` RAM e marque **Skip ISO boot**.
   - Após criar, abra as configurações da VM -> **Drives -> Import** e importe o arquivo `Metasploitable.vmdk` (interface **IDE** para máxima compatibilidade com o kernel legado).
4. **Isolar a rede entre as duas VMs:**
   - Nas configurações de **Network** tanto do **Kali** quanto do **Metasploitable 2**, selecione **Host Only** (ou **Emulated VLAN**), garantindo comunicação apenas entre as VMs sem exposição externa.
   - Caso utilize *Emulated VLAN* sem DHCP, atribua IPs estáticos na sub-rede `10.10.10.0/24` (exatamente como no Passo 6 do Hyper-V).
5. **Backup e validação:** duplique o pacote `.utm` do Metasploitable 2 no Finder como backup inicial, inicie as duas VMs e valide a comunicação com `ping -c 3 <IP_ALVO>`.

---

## Opção 3 — Ambiente Leve sem VM Completa (WSL 2 / Containers)

> [!NOTE]
> O **WSL 2** é um recurso exclusivo do **Windows** para rodar o Kali Linux de forma leve integrado ao sistema. No **Linux** e no **macOS**, o equivalente direto com baixíssimo consumo de RAM é usar o **terminal nativo ou o container oficial do Kali (`kalilinux/kali-rolling`)** em conjunto com alvos de estudo em **rede Docker isolada (`--internal` / `127.0.0.1`)** — ou em modo híbrido apontando para a VM do Metasploitable 2.

### 3.1 Windows — WSL 2 + Kali Linux

#### Passo a passo
1. **Habilitar o WSL 2** (PowerShell como Administrador):
   ```powershell
   wsl --install --no-distribution
   wsl --set-default-version 2
   ```
   *(Reinicie o PC se o recurso ainda não estava ativo.)*
2. **Instalar o Kali Linux no WSL 2:**
   ```powershell
   wsl --install -d kali-linux
   ```
   Defina usuário e senha ao abrir o terminal do Kali.
3. **Atualizar e instalar ferramentas de laboratório dentro do Kali:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y nmap ftp smbclient enum4linux medusa curl iputils-ping
   ```
   *(Opcional — interface gráfica: `sudo apt install -y kali-win-kex` e execute `kex --win -s`.)*
4. **Escolher como executar o alvo isolado:**
   - **Subopção 3A (Híbrida — todos os 3 cenários):** suba apenas a VM do **Metasploitable 2** no VirtualBox (*Host-Only*) ou Hyper-V (*Internal Switch*) e acesse o IP dela diretamente pelo terminal do Kali no WSL 2 (`ping -c 3 192.168.56.102`).
     *(No Hyper-V com Internal Switch, atribua o IP `10.10.10.1/24` ao adaptador `vEthernet (Lab-Ciber-Isolado)` no Windows para o WSL alcançar `10.10.10.20`.)*
   - **Subopção 3B (Containers leves — Cenário Web DVWA):** instale o **Docker Desktop** com integração WSL 2 ativada e suba o DVWA restrito **somente ao `127.0.0.1`**:
     ```bash
     docker run -d --name dvwa-lab -p 127.0.0.1:8080:80 vulnerables/web-dvwa
     ```
     Acesse `http://127.0.0.1:8080` no navegador, clique em **Create / Reset Database** e remova ao concluir (`docker rm -f dvwa-lab`).
5. **Backup equivalente a Snapshot no WSL 2** (PowerShell):
   ```powershell
   wsl --export kali-linux C:\Backups\kali-lab-inicial.tar
   ```

---

### 3.2 Linux — Ambiente Nativo / Container Kali + Docker Isolado (Equivalente ao WSL 2)

No Linux não é necessário WSL, pois o sistema já roda no kernel Linux nativamente.

#### Passo a passo
1. **Instalar o Docker Engine** (exemplo Ubuntu/Debian):
   ```bash
   sudo apt update
   sudo apt install -y docker.io
   sudo systemctl enable --now docker
   sudo usermod -aG docker $USER
   ```
   *(Faça logout/login ou execute `newgrp docker`.)*
2. **Criar uma rede Docker 100% isolada da internet (`--internal`):**
   ```bash
   docker network create --internal lab-ciber-net
   ```
3. **Subir o alvo de treino DVWA na rede isolada** (expondo a interface web apenas em `127.0.0.1` para inspeção no navegador/DevTools):
   ```bash
   docker run -d --name dvwa-lab --network lab-ciber-net -p 127.0.0.1:8080:80 vulnerables/web-dvwa
   ```
4. **Executar o ambiente Kali Linux leve na mesma rede isolada:**
   - **Via container oficial do Kali:**
     ```bash
     docker run -it --rm --name kali-lab --network lab-ciber-net kalilinux/kali-rolling bash
     ```
     Dentro do container (antes de desconectar da rede de pacotes, ou usando imagem previamente preparada):
     *(Dica: para instalar pacotes `apt`, suba o container primeiro com acesso temporário para construir uma imagem local `kali-lab:local` com `nmap`, `medusa`, `smbclient`, `ftp` e depois conecte-o exclusivamente à `lab-ciber-net`.)*
   - **Ou direto no seu Linux host** (para modo híbrido apontando para o Metasploitable 2 no VirtualBox/KVM): instale os utilitários via gerenciador de pacotes da sua distribuição (`nmap`, `smbclient`, `ftp`, `medusa`).
5. **Limpeza ao terminar os estudos:**
   ```bash
   docker rm -f dvwa-lab
   docker network rm lab-ciber-net
   ```

---

### 3.3 macOS — Homebrew / Container Kali + Docker ou Colima (Equivalente ao WSL 2)

No macOS (Intel ou Apple Silicon), o equivalente leve ao WSL 2 combina **Docker Desktop** (ou o runtime open source leve **Colima** / **OrbStack**) com o container oficial do Kali Linux e o DVWA isolado.

#### Passo a passo
1. **Instalar um runtime de containers (escolha uma opção via Homebrew):**
   - **Opção leve open source (Colima + Docker CLI):**
     ```bash
     brew install colima docker
     colima start --cpu 2 --memory 4
     ```
   - **Ou Docker Desktop:**
     ```bash
     brew install --cask docker
     ```
2. **Criar a rede Docker isolada:**
   ```bash
   docker network create --internal lab-ciber-net
   ```
3. **Subir o container de treino DVWA restrito ao `127.0.0.1`:**
   - Em **Mac Intel**:
     ```bash
     docker run -d --name dvwa-lab --network lab-ciber-net -p 127.0.0.1:8080:80 vulnerables/web-dvwa
     ```
   - Em **Mac Apple Silicon (M1–M4)** (adicionando `--platform linux/amd64`):
     ```bash
     docker run -d --platform linux/amd64 --name dvwa-lab --network lab-ciber-net -p 127.0.0.1:8080:80 vulnerables/web-dvwa
     ```
4. **Preparar sua estação de auditoria Kali no macOS:**
   - **Via container Kali** (conectado apenas à rede `lab-ciber-net` após preparar sua imagem com as ferramentas):
     ```bash
     docker run -it --rm --name kali-lab --network lab-ciber-net kalilinux/kali-rolling bash
     ```
   - **Ou via terminal nativo do macOS (modo híbrido com UTM/VirtualBox):** instale utilitários diretamente via Homebrew:
     ```bash
     brew install nmap medusa samba
     ```
5. **Limpeza ao encerrar o estudo:**
   ```bash
   docker rm -f dvwa-lab
   docker network rm lab-ciber-net
   ```

---

## Checklist Final Antes de Iniciar os Cenários (Qualquer SO)

- [ ] Ambiente-alvo completamente isolado da internet (*Host-Only*, *Internal/Private Switch*, rede `libvirt` isolada, *UTM Host-Only/VLAN* ou Docker `--internal` / `127.0.0.1`).
- [ ] Ponto de restauração criado antes dos testes (*Snapshot*, *Checkpoint*, cópia `.utm` ou `wsl --export`).
- [ ] Endereço IP do alvo confirmado (`ip a`) e conectividade privada validada com `ping -c 3 <IP_ALVO>`.
- [ ] Pasta `images/` pronta para salvar capturas de tela e evidências do laboratório.

---

[← Voltar ao README](../README.md) · [02: Cenários e Metodologia →](02-cenarios-e-metodologia.md)
