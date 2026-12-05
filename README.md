# GTConsole — Console Open Source para Execução de Ferramentas

O **GTConsole** é um console open source, leve e personalizável, desenvolvido para facilitar a execução e o gerenciamento de ferramentas diretamente pelo terminal.

O projeto busca oferecer uma experiência simples, rápida e organizada, permitindo centralizar diferentes ferramentas em uma única interface de console.

---
<div align="center">
  <img src="https://raw.githubusercontent.com/dyalncerqueira827-dot/GtConsole-framework/main/demostra%C3%A7%C3%A3o%20GTCONSOLE.PNG" width="700" alt="Captura de tela do GTConsole" />
</div>
---

## 📦 Download e instalação

Baixe a versão desejada do **GTConsole** na página oficial de Releases:

**[GTConsole Releases — Downloads](https://github.com/dyalncerqueira827-dot/GtConsole-framework/releases)**

Após baixar o arquivo, siga as instruções correspondentes ao formato disponibilizado.

### 1. Extração dos arquivos

**GTConsole em `.zip`:**

```bash
unzip GTConsole-*.zip
```

> Se o `unzip` não estiver instalado: `sudo apt install unzip` (Debian/Ubuntu/Kali), `sudo pacman -S unzip` (Arch) ou `sudo dnf install unzip` (Fedora).

**GTConsole 1.14 (.tar.xz):**

```bash
tar -xJf GTConsole-*.tar.xz
```

**GTConsole 1.13 ou versões distribuídas em `.tar.gz`:**

```bash
tar -xzf GTConsole-*.tar.gz
```

### 2. Entre no diretório do projeto

```bash
cd GTConsole-*
```

### 3. Instale o GTConsole

O `install.sh` instala as ferramentas usadas pelo GTConsole (detecta a distro automaticamente) e registra os comandos no sistema.

```bash
chmod +x install.sh
./install.sh
```

### 4. Execute o GTConsole

Abra um novo terminal e use qualquer um dos comandos:

```bash
gtc
GTC
gtconsole
GTconsole
GTCONSOLE
```

---

### ⚡ Instalação rápida

Para versões distribuídas em `.zip`:

```bash
unzip GTConsole-*.zip && cd GTConsole-* && chmod +x install.sh && ./install.sh
```

Para versões distribuídas em `.tar.gz`:

```bash
tar -xzf GTConsole-*.tar.gz && cd GTConsole-* && chmod +x install.sh && ./install.sh
```

---

## 🐧 Distros suportadas

Debian, Ubuntu, Kali, Parrot, Linux Mint, Pop!_OS, Arch, CachyOS, Manjaro, EndeavourOS, Garuda, Fedora, RHEL, CentOS, Rocky, AlmaLinux e NixOS (com instruções declarativas).

---

## 📋 Requisitos

- Python 3
- Um terminal compatível com a execução de aplicações Python
- `sudo` (para instalar as ferramentas pelo `install.sh`)
