# Gasto Diário

App de uma página só que responde: **"quanto posso gastar por dia até o próximo recebimento?"**

```
limite por dia    = (entradas − gastos) ÷ dias até o próximo recebimento
limite por semana = limite por dia × 7
```

Exemplo: R$ 1.500 de entradas − R$ 700 de gastos = R$ 800. Do dia 15/06 até 05/07 são 20 dias, então R$ 40 por dia (R$ 280 por semana).
Cada gasto novo recalcula tudo na hora.

## Estrutura

Um único arquivo, sem build, sem dependências, sem backend:

```
index.html   HTML + CSS + JavaScript (tudo junto)
README.md    este arquivo
```

Dentro do `index.html`, o JavaScript está dividido em blocos:

| Bloco | O que faz |
|---|---|
| `state` / `save` | Guarda entradas, gastos e configurações no `localStorage` do navegador |
| `getCycle` | Descobre o ciclo atual: do último dia 05 até o próximo dia 05 |
| `compute` | Motor de cálculo (função pura): saldo, limite diário e semanal, séries dos gráficos |
| `lineChart` / `barChart` | Gráficos em SVG puro |
| `render` | Desenha a tela a partir do resultado de `compute` |

O ciclo é derivado da data de hoje. Quando passa o dia 05, um ciclo novo começa sozinho, sem nenhuma ação sua.

## Como o adiantamento do dia 20 é tratado

Em Configurações, informe o dia e o valor do adiantamento. Quando o dia chega, o app soma esse valor como entrada do ciclo.
Antes disso, ele aparece só como aviso ("cai em X dias") e **não entra no cálculo**, para você não gastar um dinheiro que ainda não chegou.
Se preferir controlar tudo na mão, desmarque "Somar adiantamento automaticamente" e lance o valor como entrada comum.

## Como usar no ciclo novo

No dia 05, adicione o salário em **Entradas do ciclo**. Se sobrou dinheiro do ciclo anterior, adicione a sobra como outra entrada.

## Publicar na Vercel (grátis)

**Opção A, pelo GitHub (mais fácil de atualizar depois)**
1. Crie um repositório no GitHub e envie o `index.html` e o `README.md`.
2. Em [vercel.com](https://vercel.com), faça login, clique em **Add New → Project** e importe o repositório.
3. Em *Framework Preset*, deixe **Other**. Não precisa de build command nem output directory.
4. Clique em **Deploy**. Você ganha um link `seu-projeto.vercel.app`.

**Opção B, pela linha de comando**
```bash
npm i -g vercel
cd pasta-do-projeto
vercel --prod
```

## Colocar na tela inicial do celular

- **iPhone (Safari):** Compartilhar → Adicionar à Tela de Início.
- **Android (Chrome):** menu ⋮ → Adicionar à tela inicial.

## Observações

- Os dados ficam **só no aparelho** em que você usa o app. Se abrir em outro celular ou navegador, começa vazio. Limpar os dados do navegador também apaga tudo.
- Pensado para o dia de recebimento entre 1 e 28. Em dias 29 a 31, meses mais curtos usam o último dia do mês.
- Para mudar as cores, edite as variáveis no começo do `<style>` (`--c1`, `--c2`, `--c3`).
