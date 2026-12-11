# Grand Slam Feminino — Pontuações

Página única (`index.html`) que mostra a **classificação** e as **jornadas** da liga, com dados lidos de um Google Sheet.

Não tem build nem dependências locais: basta abrir `index.html` num browser ou publicá-lo num alojamento estático.

> Estas regras são para seguir **sempre** em qualquer alteração ao projeto.
> Se uma alteração precisar de quebrar uma regra, atualiza primeiro este README.

---

## 1. Regras de negócio

### 1.1 Fonte de dados

- Os dados vêm do Google Sheet (`GOOGLE_SHEET_ID` em `index.html`), exportado em CSV.
- A primeira linha é o cabeçalho e é ignorada.
- Colunas, por ordem:

  | Coluna | Conteúdo | Formato |
  |---|---|---|
  | A | Datas da jornada | `DD/MM a DD/MM` (ex.: `01/12 a 20/12`) |
  | B | Número da jornada | inteiro |
  | C | Jogadora casa | `Clube - Nome` |
  | D | Jogos da jogadora casa | número, vazio ou `*` |
  | E | Jogadora visitante | `Clube - Nome` |
  | F | Jogos da jogadora visitante | número, vazio ou `*` |

- Linhas com menos de 6 colunas, ou sem nenhuma jogadora, são ignoradas.
- As jornadas são ordenadas pelo número.
- Se a ligação falhar, há 3 tentativas (espera de 1 s e depois 2 s) antes de mostrar o ecrã de erro.
- Com a página visível e online, os dados são atualizados automaticamente a cada 5 minutos.

### 1.2 Época e datas

- A época vai de **outubro a agosto**.
- As datas não têm ano: meses de outubro a dezembro pertencem ao ano em que a época começa, e meses de janeiro a setembro ao ano seguinte.
- A data final de uma jornada conta como dia da jornada (inclusive).

### 1.3 Folgas

- Um jogo é **folga** quando o nome de uma das jogadoras contém `Folga`.
- As folgas **nunca contam**: não dão pontos, não geram atrasos e não contam para saber se a jornada está completa.

### 1.4 Pontuação por jogo

Os pontos são calculados comparando os jogos de cada jogadora:

| Situação | Pontos |
|---|---|
| Ganhou o set (mais jogos que a adversária) | **3** |
| Perdeu o set (menos jogos) | **1** |
| Empate, ou jogo sem resultado | **0** |
| Perdeu o jogo por atraso | **0** (a adversária recebe **3**) |

- Um valor vazio ou `*` conta como 0 jogos na comparação.
- `*` marca uma falta da jogadora e aparece destacado a vermelho.

### 1.5 Jogos em atraso e perdidos por atraso

- Um jogo está **em atraso** quando não é folga, não tem resultado em nenhuma das colunas, e a data final da jornada já passou.
- Para cada jogadora, os jogos em atraso são ordenados pela data final. **Todos menos o mais recente** passam a **perdidos por atraso** para essa jogadora. Ou seja, quando acumula 2 atrasos, o mais antigo passa a perdido.
- Num jogo perdido por atraso:
  - a jogadora que o perdeu recebe 0 pontos e a adversária recebe 3;
  - se as duas o perderam, ambas recebem 0 pontos.
- A coluna **Atrasos** da classificação conta todos os jogos em atraso da jogadora, incluindo os que já passaram a perdidos. Com **2 ou mais**, o número aparece em destaque vermelho.

### 1.6 Classificação

- O total de cada jogadora é a soma dos pontos de todos os seus jogos.
- A ordem é por pontos, do maior para o menor.
- Os 3 primeiros lugares têm destaque visual.

### 1.7 Estado da jornada

| Estado | Regra |
|---|---|
| **A Decorrer** | Depende **apenas da data de hoje**: hoje está entre a data inicial e a data final da jornada (inclusive). Não importa quantos jogos já têm resultado. |
| **Completa** | Fora do período das datas, e todos os jogos que não são folga têm resultado nas duas colunas. Uma jornada só com folgas também é completa. |
| *(sem etiqueta)* | Todos os outros casos: a jornada ainda não começou, ou já terminou com jogos sem resultado. |

O estado **A Decorrer** tem prioridade sobre **Completa**.

### 1.8 Idioma

- Todo o texto visível está em **português de Portugal**.

---

## 2. Regras de design

Inspiração: app de ténis com cartões brancos arredondados, botões em pílula e barras de estatísticas em duas cores.

### 2.1 Paleta

Usa sempre as variáveis CSS de `:root`. **Nunca escrevas cores diretamente** no HTML ou no JavaScript: usa classes.

| Variável | Cor | Uso |
|---|---|---|
| `--teal-900` / `--teal-800` | `#08403c` / `#0b524c` | Títulos, texto forte, fundo do cabeçalho |
| `--teal-700` / `--teal-600` / `--teal-500` | `#0f6b63` / `#148378` / `#1f9e8f` | Cabeçalhos de tabelas, vencedores, estados, foco |
| `--mint-300` → `--mint-50` | `#a8e2d1` → `#f2fbf7` | Fundos suaves, bordas, chips, fundo da página |
| `--ball` | `#d8ee3b` | Amarelo de bola de ténis: botão principal, 1.º lugar, destaques |
| `--ball-soft` | `#f4fac9` | Fundo do vencedor, trilho das barras |
| `--ball-dark` | `#8a9a12` | Ícone de troféu |
| `--white` | `#ffffff` | Cartões |
| `--ink` / `--muted` | `#123432` / `#5f7d79` | Texto normal / texto secundário |
| `--alert` | `#e5484d` | **Só** para alertas (2 ou mais atrasos) |

- A base é **teal, branco e menta**. O amarelo de bola de ténis é um **toque de destaque**, não a cor dominante.
- Não uses rosa, azul-marinho, nem dourado, prateado ou bronze.

### 2.2 Tipografia

- Fonte: **Outfit** (Google Fonts), pesos 400, 500, 600 e 700, com "Segoe UI" como alternativa.
- Títulos de secção a 700. Etiquetas de tabelas em maiúsculas pequenas com espaçamento largo entre letras.
- Os números (pontos, resultados, posições) usam algarismos de largura fixa (`tabular-nums`).

### 2.3 Forma e superfícies

- Os cartões são brancos, com cantos muito arredondados (`--radius-lg: 28px`) e sombra suave em tom teal (`--shadow`, `--shadow-sm`).
- Os botões, chips, seletores e etiquetas de estado são sempre **pílulas** (`border-radius: 999px`).
- O fundo da página é menta claro, com toques suaves de menta e amarelo nos cantos.

### 2.4 Componentes

- **Cabeçalho:** painel teal com linhas de campo brancas, uma bola de ténis e as riscas amarelas `//`.
  - O título é **texto, não um logótipo**: "GRAND SLAM" em branco e grande, e "FEMININO" numa pílula amarela.
  - Por baixo está a linha "Classificação & Jornadas".
- **Botões:**
  - O principal é amarelo `--ball` com texto teal escuro.
  - O secundário é branco com texto teal e borda menta.
- **Títulos de secção:** têm uma pequena bola amarela antes do texto.
- **Classificação:**
  - As posições são círculos: 1.º amarelo, 2.º teal, 3.º menta, e os restantes brancos com borda menta.
  - A linha do 1.º lugar tem um fundo amarelo suave.
  - Os pontos têm o número e uma barra amarela e teal, proporcional ao líder.
  - Os atrasos aparecem numa pílula menta, que fica vermelha com 2 ou mais.
- **Jornadas:**
  - Cada jornada é um cartão branco.
  - As datas aparecem num chip menta.
  - Estados: **Completa** em teal com texto branco, **A Decorrer** em amarelo com texto teal escuro.
  - Os resultados aparecem em quadrados arredondados; o do vencedor é teal cheio. Sem resultado, mostra-se "–" com borda tracejada.
  - O vencedor aparece numa pílula amarela suave com ícone de troféu.
- **Ícones:** usa ícones **Font Awesome**, não emojis.
- **Carregamento:** uma bola de ténis a saltitar.
  - Cai com aceleração, achata ao tocar no chão e sobe a abrandar, a rodar sobre si própria.
  - Tem uma sombra no chão que cresce quando a bola se aproxima.

### 2.5 Responsivo e acessibilidade

- O ponto de quebra para telemóvel é `max-width: 768px`. Nesse tamanho:
  - os botões ficam empilhados;
  - a coluna "Vencedor" e o "VS" escondem-se;
  - o estado de atraso aparece por baixo do nome da jogadora;
  - a bola do cabeçalho vai para o canto superior direito.
- Testa sempre as alterações em desktop (≈1280px) e em telemóvel (≈390px).
- Respeita `prefers-reduced-motion`: sem animações.
- Mantém o foco visível nos botões e no seletor (contorno teal).

---

## 3. Regras técnicas

- Tudo fica num único ficheiro, `index.html` (HTML, CSS e JavaScript), sem build.
- Bibliotecas externas apenas por CDN: Font Awesome, Google Fonts (Outfit) e SheetJS.
- Não alteres a lógica de pontuação, atrasos ou estados sem atualizar a secção 1 deste README.
