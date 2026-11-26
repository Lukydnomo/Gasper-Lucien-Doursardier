DIÁRIO DE GASPAR LUCIEN DOURSARDIER

Windows e celular usam o mesmo arquivo: Diario.html. Extraia o ZIP e abra
esse HTML em um navegador com JavaScript e WebGL. Todo o projeto está dentro
dele, incluindo o cenário, as texturas, as animações e as respostas em português.
A conversa acontece localmente.

Toque ou clique na capa. Escreva na folha direita. Enter envia a pergunta
(no celular, use a tecla de retorno ou envio do teclado). Shift+Enter cria
uma nova linha no computador. Aguarde a tinta da resposta desaparecer antes
de escrever novamente. A contracapa esquerda ou Esc fecham o diário.

Se o celular abrir uma prévia estática, acesse o mesmo HTML pelo Wi-Fi local.
1. Deixe o PC e o celular na mesma rede. No Windows, entre na pasta extraída,
   digite cmd na barra de endereço do Explorador e pressione Enter.
2. Execute ipconfig e localize o IPv4 da conexão em uso.
3. Com o Python 3 instalado, inicie o servidor abaixo substituindo SEU_IPV4:
   py -m http.server 8000 --bind SEU_IPV4
4. No navegador do celular, abra http://SEU_IPV4:8000/Diario.html com o mesmo
   número. Se solicitado, permita a conexão na rede privada. Ctrl+C no PC encerra.

PARA QUEM MESTRA
O clarão encerra a cena e permanece na tela. A sessão fica nesta aba, inclusive se
a página for recarregada (quando o navegador permite guardar a sessão).
Para preparar outra mesa, abra o arquivo em uma sessão nova do navegador.
