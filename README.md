# VivaPay

Página de apresentação do cartão de benefícios VivaPay, para quem quer conhecer as carteiras e se cadastrar no lançamento.

🌐 **Site:** [https://pay-viva-cash.vercel.app/](https://pay-viva-cash.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Vivapay](https://github.com/JorgeRamalho/Vivapay)

## Sobre

O VivaPay apresenta um cartão de benefícios corporativos com várias carteiras em um só lugar: refeição, alimentação, mobilidade, saúde e cultura. A página é voltada a quem quer entender a proposta e garantir cupons de inauguração. Nesta versão, a prévia do aplicativo e o formulário de cadastro ficam na mesma página, e os dados informados são salvos apenas no navegador.

## Funcionalidades

- Seção inicial com a proposta do cartão, números de destaque e atalhos para benefícios, aplicativo e cadastro
- Grade das carteiras: vale-refeição, vale-alimentação, vale café e lanche, mobilidade, saúde e bem-estar, cultura e educação, benefícios flexíveis e vale extra
- Explicação em três passos: cadastro, cartão virtual e gestão dos saldos
- Prévia ilustrada do aplicativo, com saldo total e carteiras
- Menu fixo e menu para telas pequenas, com navegação interna
- Formulário de cadastro com validação de nome, data de nascimento, cidade, telefone, e-mail e endereço, e máscara de telefone
- Registro dos cadastros no `localStorage` do navegador, sem servidor
- Animações ao rolar a página, deslocamento suave do fundo e contagem animada dos números

## Tecnologias

- HTML, CSS e JavaScript
- React 18
- Vite
- Node.js, para instalar dependências e rodar os scripts

## Como executar

É preciso ter Node.js e npm instalados. Não abra o `index.html` direto no navegador: o projeto depende do Vite para carregar os módulos.

```bash
git clone https://github.com/JorgeRamalho/Vivapay.git
cd Vivapay
npm install
npm run dev
```

O site abre em `http://localhost:5173`.

Para ver a versão gerada para publicação:

```bash
npm run build
npm run preview
```

A prévia abre em `http://localhost:4173`.

No Windows, `start.bat` instala as dependências se ainda não existirem e executa `npm run dev`. O comando `npm run live` gera a build e serve a pasta `dist` em `http://localhost:5500`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Aplicação React |
| `src/components/` | Seções da página |
| `style.css` | Estilos visuais |
| `js/app.js` | Animações de rolagem e interações |
| `public/` | Arquivos estáticos, como o ícone do site |
| `vite.config.js` | Configuração do Vite e das portas |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
