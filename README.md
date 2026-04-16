````markdown
# ⚡ Roblox Aura System — 2x Win Multiplier

Sistema de **Aura com multiplicador 2x por vitória** desenvolvido em Lua para Roblox Studio.

---

## 📋 Descrição

Sempre que um jogador vence uma rodada, ele recebe **2x de Aura** automaticamente.
O valor é exibido no placar (`leaderstats`) e pode ser configurado facilmente.

---

## 📁 Estrutura

```
scripts/
├── AuraSystem.lua       → Script principal (ServerScriptService)
└── TriggerWin.lua       → Aciona a vitória (LocalScript)
```

---

## ⚙️ Configuração

No topo do `AuraSystem.lua` você pode ajustar:

```lua
local AURA_POR_VITORIA = 100  -- Aura base por vitória
local MULTIPLICADOR = 2        -- Multiplicador (padrão: 2x)
```

---

## 🚀 Como usar

1. Coloque `AuraSystem.lua` dentro de `ServerScriptService`
2. Use `TriggerWin.lua` em qualquer `LocalScript` para acionar a vitória:
```lua
playerWon:FireServer()
```

---

## 🛠️ Tecnologias

- Lua / Luau
- Roblox Studio
- RemoteEvents (ReplicatedStorage)

---

## 📄 Licença

MIT License — livre para usar e modificar.
````

 
