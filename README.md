# 🖨️ Gerenciador de Impressão para Debian

**Sistema completo de gerenciamento de impressão com interface gráfica para Debian Linux.**

![Python](https://img.shields.io/badge/Python-3.6+-blue)
![PyQt5](https://img.shields.io/badge/PyQt5-5.15+-green)
![CUPS](https://img.shields.io/badge/CUPS-2.x-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## ✨ Funcionalidades

### 🖨️ Gerenciamento de Impressoras
- **Listar** todas as impressoras configuradas com status visual
- **Adicionar** impressoras de rede via IP (IPP Everywhere / Socket)
- **Configurar** driver/modelo da impressora
- **Pausar/Retomar** impressoras
- **⭐ Definir impressora padrão**
- **🗑️ Remover** impressoras
- **🔍 Testar conexão** com a impressora antes de configurar

### 📄 Impressão
- **Imprimir** arquivos: PDF, PostScript, imagens (JPG, PNG, GIF, BMP, TIFF), textos
- **Configurar** número de cópias (1-999)
- **Frente e verso** (duplex): borda longa ou curta
- **Orientação**: retrato, paisagem ou automático
- **📥 Arraste e solte** arquivos diretamente na interface
- **📤 Imprimir diretamente da bandeja do sistema**

### 📋 Gerenciamento de Trabalhos
- **Visualizar** todos os trabalhos de impressão (ativos e concluídos)
- **❌ Cancelar** trabalhos em andamento
- **🧹 Limpar** lista de trabalhos

### 📷 Digitalização
- **Digitalizar** documentos usando SANE
- **Configurar** resolução (100-1200 DPI)
- **Modos**: Colorido, Escala de Cinza, Lineart
- **Salvar** em PNG, JPG

### 📝 Histórico
- **Registro automático** de todas as impressões
- **Exportar** histórico para arquivo TXT
- **Visualizar** data, hora e status de cada impressão

### ⚙️ Configurações
- **Status** do CUPS em tempo real
- **Iniciar/Parar/Reiniciar** o serviço CUPS
- **🌐 Acesso direto** à interface web do CUPS (localhost:631)
- **Informações** do sistema e dispositivos disponíveis

### 🎨 Interface Moderna
- **Interface limpa e responsiva** com PyQt5
- **Ícone na bandeja** do sistema para acesso rápido
- **Atualização automática** a cada 10 segundos
- **Cores e status** visuais para cada estado
- **Design** profissional com abas organizadas

---

## 📦 Requisitos

| Componente | Versão |
|------------|--------|
| **Sistema** | Debian 10+ (ou Ubuntu 20.04+, Linux Mint, Kali) |
| **Python** | 3.6+ |
| **PyQt5** | 5.15+ |
| **CUPS** | 2.x |
| **SANE** | 1.x (opcional, para digitalização) |

### Dependências Automáticas
O instalador resolve automaticamente:
- `python3` `python3-pyqt5`
- `cups` `cups-client` `cups-ipp-utils`
- `printer-driver-all`
- `sane-utils` `libsane` (para scanner)

---

## 🚀 Instalação

### Método 1: Instalação Automática (Recomendada)

```bash
# Entre no diretório
cd print-manager

# Execute o instalador (como root)
sudo ./install.sh

# Pronto! Agora é só usar.
```

### Método 2: Execução Direta (sem instalar)

```bash
# Instale as dependências
sudo apt update
sudo apt install python3-pyqt5 cups cups-client

# Execute
python3 print_manager.py
```

---

## 🎯 Como Usar

### Interface Gráfica

```
Aplicativos → Configurações → Gerenciador de Impressão
```

Ou pelo terminal:
```bash
print-manager
```

### Adicionar Impressora de Rede

1. Clique em **"➕ Adicionar Impressora"**
2. Informe um **nome** (ex: "HP_Sala_101")
3. Informe o **endereço IP** (ex: "192.168.1.50")
4. Escolha o **modelo/driver**:
   - `everywhere` → para impressoras compatíveis com IPP Everywhere
   - `raw` → driver genérico via socket (porta 9100)
5. Clique em **"🔍 Testar Conexão"** para verificar
6. Clique em **"Adicionar"**

### Imprimir um Arquivo

1. Clique em **"📄 Imprimir Arquivo"**
2. Selecione o arquivo desejado
3. Configure:
   - **Impressora**: escolha qual usar
   - **Cópias**: quantidade desejada
   - **Duplex**: simples ou frente e verso
   - **Orientação**: retrato/paisagem
4. Clique em **"🖨️ Imprimir"**

### Arraste e Solte

Arraste qualquer arquivo suportado diretamente para a janela principal e o diálogo de impressão será aberto automaticamente.

### Digitalizar

1. Clique em **"📷 Digitalizar"**
2. Selecione o scanner (se houver mais de um)
3. Configure resolução e modo de cor
4. Escolha onde salvar (opcional)
5. Clique em **"Digitalizar"**

### Interface de Linha de Comando (CLI)

```bash
# Ajuda
print-manager-cli help

# Listar impressoras
print-manager-cli list

# Listar trabalhos
print-manager-cli jobs

# Status do sistema
print-manager-cli status

# Pausar impressora
print-manager-cli pause NOME_IMPRESSORA

# Retomar impressora
print-manager-cli resume NOME_IMPRESSORA

# Cancelar trabalho
print-manager-cli cancel ID_TRABALHO

# Definir impressora padrão
print-manager-cli default NOME_IMPRESSORA
```

---

## 🔧 Resolução de Problemas

### ❌ CUPS não está rodando
```bash
sudo systemctl start cups
sudo systemctl enable cups
```

### ❌ "Permissão negada" ao gerenciar impressoras
```bash
# Adicione seu usuário ao grupo lpadmin
sudo usermod -a -G lpadmin $USER

# Faça logout e login novamente
```

### ❌ Impressora não aparece na lista
```bash
# Verificar impressoras configuradas
lpstat -p -d

# Verificar dispositivos disponíveis
lpinfo -v

# Verificar se o CUPS está rodando
systemctl status cups
```

### ❌ Scanner não detectado
```bash
# Instalar sane
sudo apt install sane-utils libsane

# Verificar scanners
scanimage -L
```

### ❌ Erro "PyQt5 não instalado"
```bash
sudo apt install python3-pyqt5
```

---

## 📁 Estrutura do Projeto

```
print-manager/
├── print_manager.py      # Software principal (interface gráfica)
├── install.sh             # Instalador automático
├── README.md              # Este arquivo
└── uninstall.sh           # Desinstalador
```

### Após a instalação:

```
/usr/local/bin/print-manager/         # Diretório do software
/usr/local/bin/print-manager          # Comando principal
/usr/local/bin/print-manager-cli      # Comando CLI
/usr/share/applications/print-manager.desktop  # Entrada no menu
```

---

## 🌐 Interface Web CUPS

O CUPS também oferece uma interface web completa em:
- **http://localhost:631**

Acesse através do botão na aba **⚙️ Configurações** do software.

---

## 🗑️ Desinstalação

```bash
sudo rm -rf /usr/local/bin/print-manager
sudo rm /usr/local/bin/print-manager
sudo rm /usr/local/bin/print-manager-cli
sudo rm /usr/share/applications/print-manager.desktop
sudo rm /usr/local/share/print-manager/print-manager-cli
```

---

## 📝 Licença

MIT License — Livre para usar, modificar e distribuir.

---

## 🤝 Contribuições

Contribuições são bem-vindas! Sinta-se à vontade para:
- Reportar bugs
- Sugerir melhorias
- Enviar pull requests

---

*Feito com ❤️ para a comunidade Debian*
# print-manager
