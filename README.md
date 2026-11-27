# Calculadora de Creme

Calcula quantos litros de creme retirar do leite do balão para chegar à gordura desejada (padronização). É um app web (PWA) que roda no celular pelo link e funciona offline.

- **App publicado:** https://appsvncs-cmyk.github.io/calculadora-creme/
- **Versão atual:** v1.6 (cache do service worker: `creme-calc-v7`)
- **Planilha equivalente:** [`planilha/Calculo_do_Creme.xlsx`](planilha/Calculo_do_Creme.xlsx), aba "Extraçao creme"

---

## 1. Fórmulas (validadas pelo responsável)

### Creme a retirar
"Produção" é o **volume final** de leite padronizado que se precisa (não o volume que entra na padronizadora).

```
Creme (L) = Produção × (Gordura do balão − Gordura desejada) ÷ (Gordura do creme − Gordura do balão)
Peso do creme (kg) = Creme (L) × Peso de 1 L de creme (g) ÷ 1000
```

Balanço de gordura: a padronizadora recebe `Produção + Creme` litros do balão e devolve `Produção` litros na gordura desejada + `Creme` litros de creme.

### Gordura do creme pelo peso de 1 L
Parâmetros medidos (peso de 1 L de creme → gordura):

| Peso de 1 L | Gordura |
|---|---|
| 804 g | 64% |
| 826 g | 59% |
| 852 g | 57% |

Entre os pontos a gordura varia em linha reta (duas retas), e o resultado é **arredondado para o % inteiro mais próximo** (de 0,5 para cima sobe, abaixo desce):

- até 826 g: `64% − (peso − 804) × 5/22`  (4,4 g = 1%)
- acima de 826 g: `59% − (peso − 826) × 2/26`  (13 g = 1%)

Fórmula na planilha (célula D8; D10 = peso, aceita g ou kg):
```
=SE(D10="";"";ARRED(SE(SE(D10<10;D10*1000;D10)<=826;
   0,64-(SE(D10<10;D10*1000;D10)-804)*(0,05/22);
   0,59-(SE(D10<10;D10*1000;D10)-826)*(0,02/26));2))
```

### Peso de 1 L pela gordura (conta inversa, usada no app)
- gordura ≥ 59%: `peso = 804 + (64% − gordura) × 22/0,05`
- gordura < 59%: `peso = 826 + (59% − gordura) × 26/0,02`

### Valor de referência (teste)
Produção 5.400 L · balão 3,41% · desejada 2,80% · peso 852 g → gordura 57% → **61,47 L de creme (52,4 kg)**.
Outros: 804 g → 54,37 L · 826 g → 59,26 L · 840 g (58%) → 60,34 L.

---

## 2. Como o app funciona

- Campos: Produção desejada (L), Gordura do balão (%), Gordura desejada (%).
- Creme: duas **caixas de seleção à esquerda**, uma OU outra:
  - **Peso de 1 L** marcado → digita o peso; a gordura é calculada e travada.
  - **Gordura do creme** marcada → digita a gordura; o peso é calculado e travado (e usado no kg).
- Resultado: litros de creme a retirar + peso do creme em kg.
- Validações: produção > 0; gordura desejada menor que a do balão; gordura do creme maior que a do balão.
- Guarda os últimos valores digitados no celular (localStorage). **Não tem** botão de restaurar referência (decisão do usuário).
- Só tema claro. Paleta neutra: sálvia `#C0C3A2`, creme `#F4ECE0`, pêssego `#DBB8A0`, musgo `#6A7662`, menta `#E1EBE3`.
- Aceita vírgula decimal (padrão brasileiro).

## 3. Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | App inteiro (HTML + CSS + JS em um arquivo) |
| `sw.js` | Service worker: guarda o app para uso offline |
| `manifest.webmanifest` | Permite "Instalar app" / "Adicionar à tela inicial" |
| `icons/` | Ícones do app |
| `planilha/Calculo_do_Creme.xlsx` | Planilha com a mesma fórmula |
| `docs/guia-de-lancamento.md` | Guia de publicação e validação |

Não há servidor, banco de dados, senhas, tokens ou chaves neste projeto. Mantenha assim — o repositório é público.

## 4. Como atualizar

1. Edite `index.html` (fórmula na função `gorduraPeloPeso` e `pesoPelaGordura`).
2. **Aumente a versão do cache em `sw.js`** (`creme-calc-v7` → `creme-calc-v8`), senão os celulares continuam com a versão antiga.
3. Atualize o número da versão no rodapé do `index.html` e neste README.
4. Se mudar a fórmula, mude também a planilha e confira o valor de referência.
5. Faça commit na branch `main`. O GitHub Pages publica sozinho em 1–2 minutos.

## 5. Histórico de decisões

- A fórmula original de extração usava o volume de entrada; corrigido para **Produção = volume final** (divisor `G. creme − G. balão`).
- Tentou-se uma reta única `(1085,6 − peso) ÷ 440` com arredondamento para cima, mas ela dá 54% para 852 g. Escolhidas as **duas retas** que batem os três parâmetros, com **arredondamento normal**.
- Removidos do app: modo escuro, botão de restaurar valores, "leite total a passar" e aviso de extrapolação.
- A chave "Digitar gordura" foi trocada por caixas de seleção excludentes (peso ↔ gordura).

## 6. Pendências / ideias

- Confirmar com mais análises no butirômetro (cremes entre 830 e 880 g) a inclinação da segunda reta, que hoje vem de um só ponto (852 g = 57%).
- As outras abas da planilha original (Doce, Tira a prova, Queijomatic) ainda não estão no app.
