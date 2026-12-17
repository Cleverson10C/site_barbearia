# 💈 Barbearia Estilo

<p align="center">
  <a href="docs/images/pagina-inicial.webp"><img src="docs/images/pagina-inicial.webp" alt="Página inicial da Barbearia Estilo com logotipo, menu e seção de abertura" width="100%"></a>
</p>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## 📋 Sobre o projeto

O **Barbearia Estilo** é um site estático para que alguém possa conhecer a barbearia, consultar serviços e combinar o próximo atendimento pelo celular.

### Como funciona na prática

1. A página apresenta opções como corte masculino, barba e o combo, além de uma galeria e informações de contato.
2. Ao tocar no botão de agendamento, o visitante abre uma conversa no WhatsApp com uma mensagem pronta. O horário é combinado diretamente com a barbearia.

### Como o projeto é construído

A página usa HTML, CSS e JavaScript, e o agendamento acontece fora do site, na conversa pelo WhatsApp.

## ✨ Funcionalidades

- Apresentação da barbearia e galeria de imagens.
- Botão de agendamento que abre uma conversa no WhatsApp com mensagem inicial.

## 🗂️ Estrutura do projeto

```text
site_barbearia/
├── index.html                   # Página inicial com serviços, galeria e agendamento via WhatsApp
├── css/                         # Estilos do site
│   └── style.css                # Layout, identidade visual e adaptação para telas menores
├── images/                      # Arquivos de imagem da barbearia
│   ├── logo.png                 # Logotipo exibido no cabeçalho
│   └── favicon.ico              # Ícone do site
├── docs/                        # Arquivos de apoio à documentação
│   └── images/                  # Imagens usadas no README
│       └── pagina-inicial.webp  # Captura da página inicial com o cabeçalho
├── about.html                   # Redireciona para a seção sobre a barbearia
├── form.html                    # Redireciona para a seção de agendamento
├── formAction.html              # Atalho legado para o agendamento
└── README.md                    # Documentação do projeto
```

## 🚀 Como executar

Na raiz do projeto, inicie um servidor estático:

```powershell
py -m http.server 5500
```

Abra `http://127.0.0.1:5500` no navegador. Não é necessário iniciar uma API, banco de dados ou painel administrativo.

## 🔗 Contato pelo WhatsApp

O botão de agendamento abre uma conversa com uma mensagem inicial. Para alterar o contato, atualize o número no link `https://wa.me/` e o telefone exibido na seção de contato em `index.html`. O número do link deve conter apenas código do país, DDD e número.

As imagens da galeria carregam do Unsplash e precisam de conexão com a internet.

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
