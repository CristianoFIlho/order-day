# 💌 Order Day — Cardápio do Amor

Um site pessoal e romântico feito com carinho: um "cardápio" de receitas favoritas com páginas especiais de mensagens, vídeos e um pedido surpresa.

🔗 **Demo:** [order-day.vercel.app](https://order-day.vercel.app/)

---

## ✨ Páginas

| Página | Arquivo | Descrição |
| --- | --- | --- |
| **Receitas com Amor ❤️** | `index.html` | Cardápio com 5 receitas: panqueca, arroz temperado, purê de batata, suco de maracujá e torta de limão. Cada uma traz ingredientes, modo de preparo e links úteis (YouTube e sites de receitas). |
| **Que seu dia seja único! 🌻** | `girassol.html` | Página especial com uma mensagem de carinho e vídeos incorporados do YouTube. |
| **Pedido! 💍** | `pedido.html` | Página do pedido, com mensagem e a "nossa música" incorporada do YouTube. |
| **10 meses 🌻** | `dez-meses.html` | Página dos 10 meses de namoro (8 de janeiro), com mensagem, fotos e vídeos do casal. |

A navegação é feita por uma barra fixa no topo, com âncoras para cada receita e botões para as páginas especiais.

## 🛠️ Tecnologias

- **HTML5** e **CSS3** puros (variáveis CSS, Grid, Flexbox, animações)
- **Google Fonts**: Playfair Display e DM Sans
- **YouTube embeds** (`iframe`) nas páginas especiais
- **Fotos e vídeos locais** (`assets/`) na página dos 10 meses
- Design responsivo (mobile-first), sem JavaScript e sem dependências
- Deploy na **[Vercel](https://vercel.com)**

## 📁 Estrutura

```
order-day/
├── index.html      # Cardápio de receitas (página inicial)
├── girassol.html   # Página de mensagem especial
├── pedido.html     # Página do pedido
├── dez-meses.html  # Página dos 10 meses de namoro
├── assets/
│   └── dez-meses/  # Fotos e vídeos da página
└── .gitignore
```

## 🚀 Como rodar localmente

Não há etapa de build. Basta clonar e abrir:

```bash
git clone https://github.com/CristianoFIlho/order-day.git
cd order-day

# opção 1: abrir direto no navegador
open index.html            # macOS (Linux: xdg-open | Windows: start)

# opção 2: servidor local
npx serve .
# ou
python3 -m http.server 3000
```

Depois acesse `http://localhost:3000` (ou a porta indicada pelo `serve`).

## ☁️ Deploy

O projeto é um site estático, então o deploy na Vercel não exige configuração:

1. Importe o repositório em [vercel.com/new](https://vercel.com/new).
2. Mantenha o preset **Other** (sem comando de build e sem diretório de saída).
3. Clique em **Deploy**. Cada `push` na branch principal gera um novo deploy automaticamente.

Ou, pela CLI:

```bash
npm i -g vercel
vercel --prod
```

Produção: **https://order-day.vercel.app/**

## 👤 Autor

**Cristiano Filho**

- GitHub: [@CristianoFIlho](https://github.com/CristianoFIlho)
- Portfólio: [crisfilho.vercel.app](https://crisfilho.vercel.app)

---

Feito com ❤️ em Salvador, Bahia.
