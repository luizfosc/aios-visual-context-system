# AIOS Visual Context System v2.0

Sistema completo de statusline e integração de terminal para Claude Code com suporte a contexto AIOS.

## 🎯 O que é?

Um statusline rico e informativo para Claude Code que mostra:
- 🤖 Modelo de IA em uso
- 📊 Progress bar visual de uso de contexto
- 💰 Custo da sessão
- ⏱️ Tempo decorrido
- 🎨 **Contexto AIOS customizável com emoji temático** (NOVO v2.0!)
- 📁 Diretório e branch git
- 💻 CPU e RAM do sistema
- 📅 Data e hora

## ✨ Novidades v2.0

### 🎨 Emoji Temático no Título
Agora você pode adicionar um emoji que simboliza o tema do seu trabalho!

```bash
npx aios-core context set-title "Design System" --emoji 🎨
npx aios-core context set-title "Backend API" --emoji ⚙️
npx aios-core context set-title "Mind Cloning" --emoji 🧠
```

### 📐 Formato de 2 Linhas
Statusline otimizado em 2 linhas curtas para não comprimir a área de input:
- **Linha 1**: Métricas da sessão Claude + contexto AIOS
- **Linha 2**: Sistema e localização

## 📦 Conteúdo

```
aios-visual-context-system/
├── statusline.sh                    # Script principal do statusline
├── terminal-integration/            # Integração com terminal
│   ├── update-tab-title.sh         # Atualiza título da aba
│   ├── zsh-integration.sh          # Hooks do zsh
│   └── prompt-injector.sh          # Injeta no prompt
├── cli-commands/                    # Comandos CLI
│   └── set-title.js                # Comando set-title
├── docs/                            # Documentação
│   ├── INSTALL.md                  # Guia de instalação
│   ├── QUICK-START.md              # Início rápido
│   ├── CUSTOMIZATION.md            # Customização
│   └── CHANGELOG.md                # Histórico de mudanças
└── examples/                        # Exemplos
    └── session.json                # Exemplo de configuração
```

## 🚀 Instalação Rápida

```bash
# 1. Copiar statusline.sh
cp statusline.sh ~/.claude/

# 2. Configurar Claude Code settings.json
# Adicionar em ~/.claude/settings.json:
{
  "statusLine": {
    "type": "command",
    "command": "/Users/SEU_USUARIO/.claude/statusline.sh"
  }
}

# 3. Reiniciar Claude Code
```

Ver [INSTALL.md](docs/INSTALL.md) para instalação completa.

## 📖 Documentação

- [INSTALL.md](docs/INSTALL.md) - Guia completo de instalação
- [QUICK-START.md](docs/QUICK-START.md) - Começar rapidamente
- [CUSTOMIZATION.md](docs/CUSTOMIZATION.md) - Personalização avançada
- [CHANGELOG.md](docs/CHANGELOG.md) - Histórico de versões

## 🎨 Exemplos de Uso

### Definir título com emoji temático

```bash
# Design
npx aios-core context set-title "Design System" --emoji 🎨

# Desenvolvimento
npx aios-core context set-title "Backend API" --emoji ⚙️

# Mind Cloning
npx aios-core context set-title "Alex Hormozi Clone" --emoji 🧠

# Marketing
npx aios-core context set-title "Campaign Launch" --emoji 📢
```

### Definir progresso

```bash
npx aios-core context set "aios-core" --progress "5/10"
```

### Limpar título

```bash
npx aios-core context set-title --clear
```

## 🔧 Requisitos

- Claude Code 2.0+
- macOS, Linux ou Windows (WSL)
- `jq` instalado (para parsing JSON)
- Shell: zsh, bash ou fish

## 📄 Licença

MIT License - Use livremente!

## 🤝 Créditos

Desenvolvido para o AIOS Framework (Synkra AI Operating System)
- Website: https://synkra.ai
- GitHub: https://github.com/SynkraAI/aios-core

---

**AIOS Visual Context System v2.0** - Desenvolvido com ❤️ por Luiz Fosc
