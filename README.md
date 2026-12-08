# Barbearia Estilo

Site estático de apresentação de uma barbearia, feito com HTML, CSS e JavaScript. O agendamento é combinado diretamente com o proprietário pelo WhatsApp; o site não envia nem armazena dados de clientes.

## Rodar localmente

Na raiz do projeto, inicie um servidor estático:

```powershell
py -m http.server 5500
```

Abra `http://127.0.0.1:5500` no navegador. Não é necessário iniciar uma API, banco de dados ou painel administrativo.

## Contato pelo WhatsApp

O botão de agendamento abre uma conversa com uma mensagem inicial. Para alterar o contato, atualize o número no link `https://wa.me/` e o telefone exibido na seção de contato em `index.html`. O número do link deve conter apenas código do país, DDD e número.

As imagens da galeria carregam do Unsplash e precisam de conexão com a internet.
