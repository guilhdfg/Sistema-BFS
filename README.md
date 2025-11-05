# 🧩 Sistema de Fusão de Itens (Unity)

Projeto criado para demonstrar um **sistema de inventário com fusão de itens** usando **BFS (Busca em Largura)** para destacar combinações possíveis.

---

## ⚙️ Funcionalidades

- **Inventário em Grid (4x4)** com slots de bordas arredondadas.  
- **Seleção inteligente:**
  - Clique no primeiro item → ele fica **azul** (selecionado).
  - Itens compatíveis são destacados em **verde**.
  - Clique duas vezes no mesmo item → desseleciona.
- **Combinações**:
  - Se dois itens podem se combinar → cria um **novo item** no lugar do primeiro e o segundo some.
  - Se não podem → aparece um popup com “Combinação Inválida”.
- **Persistência durante execução** — ao fechar e reabrir o inventário, os itens continuam nas mesmas posições.
- **Botão Reset** — restaura o inventário inicial.
- **Botão Sair** — fecha o inventário.
- **Botão Inventário** — abre/fecha o painel.
- Sistema de **BFS** usado para encontrar vizinhos diretos de combinação (itens compatíveis).

---

## 🏗️ Estrutura do Projeto

```
Assets/
├── Prefabs/
│   ├── SlotPrefab.prefab
│   └── PopupPrefab.prefab
├── Scripts/
│   ├── InventoryManager.cs
│   ├── ItemSlot.cs
│   ├── ItemDefinition.cs
│   └── ItemTypes.cs
└── Sprites/
    ├── graveto.png
    ├── corda.png
    ├── pedra.png
    ├── ferro.png
    ├── penas.png
    └── (demais sprites de combinações)
```

---

## 🪄 Como Configurar no Unity

### 1️⃣ Criar Canvas e Inventário
1. Crie um **Canvas** (`Screen Space - Overlay`).
2. Dentro dele, adicione um `Panel` chamado **InventoryPanel** (700x700, fundo cinza escuro).
3. Dentro do `InventoryPanel`, adicione um objeto vazio chamado **Grid** com `GridLayoutGroup`:
   - Cell Size: `110x110`
   - Spacing: `10x10`
   - Constraint: `Fixed Column Count = 4`

### 2️⃣ Criar SlotPrefab
1. Crie um `UI → Button` → remova o `Text` → renomeie para **SlotPrefabTemp**.
2. Adicione um filho `UI → Image` chamado **ItemImage**.
3. Adicione o script `ItemSlot.cs`.
4. Arraste o root `Image` para `backgroundImage` e o filho `ItemImage` para `itemImage`.
5. Transforme em prefab → `Assets/Prefabs/SlotPrefab.prefab`.

### 3️⃣ Criar PopupPrefab
1. Crie um `UI → Panel` com `Text` dentro.
2. Fundo preto translúcido (`Alpha 0.6`).
3. Texto branco, centralizado.
4. Transforme em prefab → `Assets/Prefabs/PopupPrefab.prefab`.

### 4️⃣ Criar Gerenciador
1. Crie um `Empty GameObject` → nomeie **InventoryManager**.
2. Adicione o script `InventoryManager.cs`.
3. Arraste referências:
   - Slot Prefab → `SlotPrefab`
   - Grid Parent → `Grid`
   - Inventory Panel → `InventoryPanel`
   - Popup Prefab → `PopupPrefab`
4. No campo **Item Definitions**, adicione os itens:

| Item Base | Resultado de Combinações |
|------------|---------------------------|
| Graveto    | + Corda = Arco |
| Graveto    | + Pedra = Lança |
| Graveto    | + Ferro = Machado |
| Graveto    | + Penas = Flecha |
| Pedra      | + Ferro = Espada |
| Ferro      | + Corda = Escudo |
| Pedra      | + Corda = Funda |
| Corda      | + Penas = Asa |

---

## 🧠 Como Funciona o BFS

O BFS (Breadth-First Search) é usado para **buscar as combinações possíveis** a partir do item selecionado.  
No contexto desse inventário:

- Cada **item é um nó do grafo**.  
- Cada **receita é uma aresta bidirecional** entre dois nós.  
- Ao clicar em um item, o BFS encontra os **vizinhos diretos** (profundidade 1).  
- Esses vizinhos são destacados em **verde**, indicando combinações válidas.

Isso garante que o sistema possa ser **escalado facilmente** — basta adicionar novas receitas e o BFS atualiza as relações automaticamente.

---

## 🎮 Controles

| Ação | Efeito |
|------|--------|
| Clicar em item | Seleciona e mostra combinações possíveis |
| Clicar duas vezes no mesmo item | Deseleciona |
| Clicar em item compatível | Faz a fusão e cria novo item |
| Clicar em item incompatível | Mostra “Combinação Inválida” |
| Botão “Inventário” | Abre/fecha o painel |
| Botão “Sair” | Fecha o painel |
| Botão “Reset” | Restaura o inventário inicial |

---

## 💡 Personalização

- Você pode adicionar novos **itens** no `enum ItemType`.
- E criar novas **combinações** no método `SetupRecipes()` do `InventoryManager`.
- Para adicionar animações ao popup, basta adicionar um `CanvasGroup` e alterar `alpha` por script.

---

## 🧰 Tecnologias Utilizadas
- **Unity 2021+**
- **C#**
- **UI Toolkit / Unity UI (Canvas)**
- **BFS (Graph Search)** para encontrar combinações possíveis.

---

## 📜 Créditos
Feito por **Guilherme Cabello Soraggi** com apoio do **ChatGPT (GPT-5)**.  
Licença livre para uso educacional e pessoal.

---

## 🧩 Preview (Fluxo Simplificado)

```
[Graveto] --- [Corda] ---> Arco
   │             │
   │             └── [Penas] ---> Asa
   ├── [Pedra] ---> Lança
   ├── [Ferro] ---> Machado
   └── [Penas] ---> Flecha
[Pedra] --- [Ferro] ---> Espada
[Pedra] --- [Corda] ---> Funda
[Ferro] --- [Corda] ---> Escudo
```

---

> 💬 **Dica:**  
> O sistema é modular — basta duplicar o prefab de slot, adicionar novos tipos de item no enum e configurar novas receitas.  
> O BFS automaticamente detecta as novas conexões.
