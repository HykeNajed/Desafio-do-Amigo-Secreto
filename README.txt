Jogo do Amigo Secreto

1.  Adicionar nomes:
    -   O usuário deve digitar o nome de um amigo no campo de entrada.

    -   Ao clicar no botão “Adicionar”, o nome é validado e, caso seja
        válido, é adicionado a uma lista visível na tela.

    -   Os nomes ficam armazenados em um array no JavaScript, que é
        atualizado sempre que um novo nome é inserido.

2.  Validação de entrada:
    -   Se o campo de entrada estiver vazio, o programa exibirá um
        alerta com a mensagem: “Por favor, insira um nome.”

    -   Isso garante que apenas nomes válidos sejam adicionados à lista.

3.  Visualização da lista:
    -   Todos os nomes inseridos são exibidos em uma lista abaixo do
        campo de entrada.

    -   A lista é atualizada em tempo real, sem duplicar elementos,
        sempre que um novo nome é adicionado.

4.  Sorteio aleatório:
    -   Após adicionar os nomes, o usuário pode clicar no botão “Sortear
        Amigo”.

    -   O programa verificará se há pelo menos um nome na lista antes de
        realizar o sorteio.

    -   Um índice aleatório é gerado utilizando Math.random() e
        Math.floor().

    -   O nome sorteado é exibido em destaque na área de resultados da
        página.


Uso Correto:

-   Sempre insira nomes válidos e não deixe o campo vazio.
-   Adicione pelo menos um nome antes de tentar realizar o sorteio.
-   Caso não haja nomes na lista, o sistema exibirá um alerta
    solicitando que sejam adicionados nomes.

Exemplo de Fluxo de Uso:

1.  Digite “Maria” no campo de entrada e clique em “Adicionar”.
2.  Digite “João” e clique em “Adicionar”.
3.  Digite “Ana” e clique em “Adicionar”.
4.  A lista mostrará: Maria, João, Ana.
5.  Clique em “Sortear Amigo”.
6.  O sistema exibirá algo como: “O amigo secreto é: João”.
