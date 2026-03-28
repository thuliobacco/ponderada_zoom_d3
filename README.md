# Simulador de Alocação Logística com D3.js

## Objetivo do Projeto

Este projeto implementa um visualizador interativo de um algoritmo de alocação logística que coordena o fluxo de recursos entre rastreadores, modais de transporte (Avião, Caminhão, Brigadista) e unidades de produção. 

O objetivo é comunicar visualmente como um sistema de alocação distribui recursos em etapas sequenciais (varredura de rede, estabelecimento de fluxos e finalização), traduzindo uma lógica abstrata em narrativa visual clara e controlável pelo usuário.

## Requisitos Implementados

### 1. Conjunto de Dados Conectado

### 1. Conjunto de Dados Conectado

A visualização trabalha com uma estrutura de dados dinâmica que mantém estado persistente:

```javascript
const nodes = [];
const links = [];

const config = {
    rastreadores: 3,
    logistica: ["Avião", "Caminhão", "Brigadista"],
    ups: 4  // Unidades de Produção
};
```

A estrutura de dados organiza-se em:

Nós (nodes): Rastreadores, Modais Logísticos e Unidades de Produção
- Cada nó armazena: id, type, x (posição horizontal), y (posição vertical)
- Tipos definidos: rasreador, logistica, up

Links (links): Conexões direcionadas entre nós
- Fase 1: Rastreador para Logística (classificação r-l)
- Fase 2: Logística para Unidade de Produção (classificação l-u)

Os links são gerados automaticamente aplicando regras de negócio: Brigadista conecta-se a todas as unidades de produção; Avião e Caminhão estabelecem conexões com probabilidade de 60%.

---

### 2. Animações com .transition()

### 2. Animações com .transition()

A visualização implementa múltiplas transições que descrevem o fluxo do algoritmo em tempo real:

Fase 1: Varredura de Rede (aproximadamente 5 segundos)

Simula a exploração e varredura através de piscadas temporárias:

```javascript
for(let i=0; i<20; i++) {
    const l = links[Math.floor(Math.random()*links.length)];
    const el = linkElements.filter(d => d === l);
    el.classed("active", true); 
    await wait(150);
    el.classed("active", false);
    await wait(100);
}
```

Links acendem aleatoriamente em branco brilhante com efeito de luminescência, representando a busca ativa na rede.

Fase 2: Alocação Sequencial (aproximadamente 9 segundos)

Transições suaves que visualizam o fluxo definitivo:

```javascript
linkElements.filter(d => d === brigLinkRL)
    .transition()
    .duration(1500)
    .style("stroke-width", "3px")
    .on("start", function() { 
        d3.select(this).classed("final-flow", true); 
    });
```

Links selecionados ganham cor (cyan e rosa) e efeito de luminescência, indicando alocação confirmada.

Classes de transição:

.active: Fase de busca (branco com opacidade 0.8)
.final-flow: Fluxo confirmado (cyan #00ffcc ou rosa #ff3366 com opacidade 1.0 e efeito glow)

---

### 3. Interação com o Usuário (Brush e Drag)

```javascript
const brush = d3.brush()
    .on("brush", function(event) {
        const selection = event.selection;
        nodeElements.classed("selected", d => {
            return selection && 
                d.x >= selection[0][0] && d.x <= selection[1][0] &&
                d.y >= selection[0][1] && d.y <= selection[1][1];
        });
    });
```

**Funcionalidade:**
- Clique e arraste para desenhar uma caixa de seleção
- Nós dentro da caixa ganham **destaque** (laranja brilhante)
- Nós fora da caixa **atenuam** (opacidade 0.3)
- Permite focar em um subconjunto específico do fluxo

**Visual:** Caixa com linha tracejada laranja, preenchimento semi-transparente.

#### **b) Drag - Reorganização Vertical de Nós**
Permite ao usuário **deslocar verticalmente** os nós para melhor visualização:

```javascript
const drag = d3.drag()
    .on("start", function(event, d) { d.fx = d.x; d.fy = d.y; })
    .on("drag", function(event, d) {
        d.fy = event.y;
        nodeElements.attr("transform", n => `translate(${n.fx},${n.fy})`);
    })
    .on("end", function(d) { d.fy = null; });
```

**Funcionalidade:**
- Arraste **verticalicalmente** cada nó para cima ou para baixo
- Links se **adaptam em tempo real** (não há linhas quebradas)
- Útil para desambiguar nós sobrepostos ou reorganizar para melhor leitura
- Cursor muda para `ns-resize` (north-south) indicar a ação disponível

---

### 4. 🔍 Zoom e Pan com `d3.zoom()`

Implementação de zoom interativo para inspeção de detalhes:

```javascript
const zoom = d3.zoom()
    .scaleExtent([0.5, 3])
    .on("zoom", function(event) {
        svg.attr("transform", event.transform);
    });

svg.call(zoom);
```

**Funcionalidade:**
- **Scroll do mouse:** Zoom in/out (escala de 0.5x a 3x)
- **Drag com espaço:** Pan (movimento livre)
- **Preserva contexto:** A estrutura de colunas permanece visível mesmo em zoom
- **Double-click:** Reset para posição original

**Casos de uso:**
- Inspecionar labels de nós pequenos
- Focar em uma seção específica do fluxo
- Explorar conexões complexas sem perder a visão geral

---

### 5. Objetivo Claro e Legenda Explicativa

#### **Objetivo Comunicado:**
A visualização **não é abstrata**. Ela comunica:
1. **"Como funciona?"** - A alocação acontece em etapas visíveis
2. **"O quê está acontecendo?"** - Rastreadores → Logística → Produção
3. **"Por quê?"** - Recursos são alocados conforme necessário

#### **Legenda Integrada:**
```html
<div class="legend">
    <strong>Controles do Algoritmo:</strong><br><br>
    1. <strong>Brush (Caixa de Seleção):</strong> Selecione um Lote de Rastreadores ou Modais.<br>
    2. <strong>Arraste Vertical:</strong> Altere a ordem dos nós.<br>
    3. <strong>Zoom:</strong> Inspecione métricas dos nós.
</div>
```

**Contexto visual incorporado:**
- **Cores de código:** Azul (rastreador), Cyan (logística), Rosa (produção)
- **Títulos de coluna:** "RASTREADOR", "LOGÍSTICA", "UNIDADE DE PRODUÇÃO"
- **Status em tempo real:** "INICIANDO VARREDURA...", "ALOCANDO...", "CONCLUÍDO"
- **Botão de ação:** "INICIAR ALOCAÇÃO" / "REINICIAR SIMULAÇÃO"

**Experiência narrativa:**
O usuário não só **vê** o algoritmo, mas **interage** com ele:
- Seleciona combinações de recursos (brush)
- Reorganiza a visualização para compreender (drag)
- Inspeciona detalhes (zoom)
- Acompanha transições suaves que mostram **causa e efeito**

---

## Fluxo da Visualização

### Timeline da Simulação (15 segundos)

```
0s ──┬─── 5s (VARREDURA)
     │    Fase 1: Piscas aleatórias exploram conexões
     │
     5s ──┬─── 14s (ALOCAÇÃO)
          │    Fase 2: Fluxos definitivos são "pintados"
          │    - Aloca BRIGADISTA (prioritário)
          │    - Aloca Modal Secundário (Avião ou Caminhão)
          │    - Transições suaves (1500ms cada)
          │
          14s ─── 15s
               Status: "PROCESSO FINALIZADO"
```

---

## Stack Tecnológico

| Tecnologia | Versão | Propósito |
|---|---|---|
| **D3.js** | v7 | Visualização, animações, interação |
| **SVG** | - | Renderização dos nós e links |
| **JavaScript ES6+** | - | Lógica, controle de estado |
| **HTML5 + CSS3** | - | Estrutura e estilo |

---

## Estrutura de Arquivos

```
ponderada_zoom_d3/
├── index.html          # Visualização principal (HTML, CSS, JS)
├── README.md           # Este arquivo
└── assets/             # (Opcional) Dados ou recursos adicionais
```

---

## Como Rodar

### Opção 1: Servidor HTTP (Recomendado)
```bash
http-server -p 8000
```
Acesse: `http://localhost:8000`

### Opção 2: Python
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

### Opção 3: Abrir Direto
Duplo-clique em `index.html` no File Explorer.

---

## Justificativa de Design

### Por que cada requisito melhora a experiência?

| Requisito | Problema Resolvido | Benefício |
|---|---|---|
| **Brush** | Usuário não conseguia focar em um subset | Permite exploração seletiva |
| **Drag** | Nós sobrepostos dificultavam leitura | Reorganização flexível sem perder fluxo |
| **Zoom** | Detalhes pequenos eram ilegíveis | Inspeção precisa sem perder contexto |
| **Transições** | Algoritmo era instantâneo (não narrativo) | Torna lógica abstrata em **história visual** |
| **Legenda** | Usuário não entendia o que via | Comunica propósito e controles |
| **Dados** | Visualização era fake/estática | Fluxo real reflete lógica de negócio |

---

## Referências

- [D3.js v7 Documentation](https://d3js.org)
- [Brush Selection](https://github.com/d3/d3-brush)
- [Zoom Behavior](https://github.com/d3/d3-zoom)
- [Transitions](https://github.com/d3/d3-transition)

---

## Autoria

Desenvolvido como continuação da atividade anterior de **visualização de alocação logística**, com foco em interatividade, animação e comunicação visual clara.

**Tema:** Comunicar um algoritmo complexo através de interação intuitiva e narrativa visual.