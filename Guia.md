# Instalação

Para fazer o download, basta acessar o [itch.io](https://xandekk.itch.io/typex) ou a página de [releases](https://github.com/XandeKK/TypeX/releases/tag/1.0) no GitHub.

Não é necessário realizar uma instalação, pois é portátil. No entanto, as configurações do aplicativo estão localizadas na pasta do aplicativo no Windows ou em um diretório local no Linux.

| Sistema Operacional | Caminho                                               |
| ------------------- | ----------------------------------------------------- |
| Linux               | `~/.local/share/godot/app_userdata/typex`            |
| Windows             | `%APPDATA%\Godot\app_userdata\typex`                 |

Agora, vamos abrir o aplicativo.

Aqui está o que você verá:

![01](https://github.com/XandeKK/TypeX/assets/80427458/4a10fa23-d77a-49c6-ab88-caa23bcbb8e8)

# Adicionando Fontes

Antes de mais nada, vamos começar adicionando algumas fontes para trabalhar.

Adicionar fontes é simples. Basta ir até a barra de menu, selecionar `Arquivo` e depois clicar em `Fontes`.

Isso abrirá uma janela.

![02](https://github.com/XandeKK/TypeX/assets/80427458/03ee093c-9ba9-4ee2-adbc-e4cf239575b3)

Na primeira aba, você gerenciará os diretórios das fontes. Inicialmente estará vazio, então vamos adicionar alguns diretórios.

Clique nos três pontos para abrir o gerenciador de diretórios e navegue até o local onde suas fontes estão armazenadas.

Se você não sabe onde estão suas fontes. Consulte a tabela abaixo para encontrar o diretório correto.

| Sistema Operacional | Diretório                                             |
| --------------------| ------------------------------------------------------|
| Linux               | `/home/username/.fonts` ou `/usr/share/fonts`         |
| Windows             | `C:\Windows\Fonts` ou `%USERPROFILE%\AppData\Local\Microsoft\Windows\Fonts` |

Com o diretório adicionado, vá para a segunda aba. Aqui, você gerenciará quais fontes serão utilizadas, pois é pouco provável que você use todas as fontes disponíveis.

Visualmente, é óbvio como utilizar essa seção, eu suponho, mas veja a imagem abaixo para saber o propósito de cada elemento.

![03](https://github.com/XandeKK/TypeX/assets/80427458/c5b5c42a-80ce-40d3-b17f-db0b9b68dab0)

1. Este é um campo de entrada para procurar a fonte desejada;
2. Mostra apenas as fontes selecionadas;
3. Exibe exemplos visuais das fontes;
4. Este é um campo de entrada de texto de exemplo;
5. Este é um campo de entrada numérica para o tamanho da fonte de exemplo;
6. Lista de fontes disponíveis;
7. Botões de navegação.

Agora, selecione uma fonte clicando na caixa de seleção ao lado dela, e pronto, você terá essa fonte disponível para uso.

A terceira aba é um tanto irrelevante, mas vamos dar uma olhada para entender seu propósito.

Aqui, ainda está em desenvolvimento. Você pode editar a fonte diretamente no aplicativo, então não precisa se preocupar em alterar a fonte original.

![04](https://github.com/XandeKK/TypeX/assets/80427458/6069ea41-61d8-465b-8585-8920ee4d1143)

1. Este é um campo de entrada para procurar a fonte desejada;
2. Lista de fontes disponíveis;
3. Este é um campo de entrada de texto de exemplo;
4. Este é um campo de entrada numérica para o tamanho da fonte de exemplo;
5. Este é um campo de entrada onde você pode dar um nome à fonte, caso seja difícil de memorizar.

Selecione qualquer fonte nesta lista e você verá uma visualização.

![05](https://github.com/XandeKK/TypeX/assets/80427458/634e6cef-9219-424c-9039-c1639c217cb7)

Não estou muito disposto a explicar o propósito de cada elemento, então sugiro que você teste por si mesmo.

Agora, vamos ajustar algumas configurações antes de começar o typeset. Mas primeiro, vamos dar uma olhada nas configurações.

# Preferências

Para acessar as preferências, vá até a barra de menu, clique em `Arquivo` e em seguida em `Preferências`.

![06](https://github.com/XandeKK/TypeX/assets/80427458/1b8521c7-c440-488c-9102-71adb9d3e61f)

Na primeira aba desta janela, você encontrará as configurações gerais, como o tamanho da fonte do próprio aplicativo e o idioma.

Se a fonte parecer muito pequena, você pode aumentá-la aqui. E se o idioma não estiver definido para o seu idioma nativo, você pode alterá-lo nesta seção.

Agora, passemos para a segunda aba.

Esta seção será bastante útil para você.

![07](https://github.com/XandeKK/TypeX/assets/80427458/403a5e2d-5fba-47a5-ade5-1a17b843ff56)

Você encontrará opções para `Manga`, `Manhwa`, `Manhua` e `Comic`. Mas para que servem essas opções?

Bem, elas podem ser úteis se você estiver fazendo typeset de obras de estilos diferentes, onde você não usaria a mesma fonte para ambas. Aqui, você pode definir a fonte padrão e o tamanho da fonte para cada tipo de obra.

Isso é tudo o que você precisa saber sobre essa seção. Há também opções relacionadas às cores, mas isso fica a seu critério.

Agora, é hora de testar o aplicativo antes de prosseguirmos.

# Testando o Aplicativo

Na área principal, você verá um quadrado branco. Para testar, simplesmente arraste o mouse enquanto pressiona o botão direito sobre essa área.

Esse quadrado branco é sua área de teste.

Agora, vamos criar uma caixa de texto. Para isso, mantenha pressionada a tecla `Ctrl` e arraste com o botão esquerdo do mouse dentro da área branca.

Depois de criar a caixa, você verá um quadrado, conforme mostrado no Vídeo abaixo.

https://github.com/XandeKK/TypeX/assets/80427458/723d4760-1533-440e-9391-0e73697b24bd

Parabéns! Você criou uma caixa de texto. Agora, vamos adicionar texto a ela. Primeiro, clique na caixa e vá para o canto inferior esquerdo, como indicado no Vídeo a seguir, para localizar a área de edição de texto.

Para mover a caixa de texto, mantenha pressionada a tecla `Shift` e arraste com o botão esquerdo do mouse.

Não vou explicar todos os recursos disponíveis para manipular esse texto aqui, então assista ao vídeo abaixo para ver como utilizá-los.

https://github.com/XandeKK/TypeX/assets/80427458/0d724661-80d7-4ee9-9b74-e29752a4df90

Já assistiu ao vídeo? Se sim, então vamos começar a trabalhar em uma obra para fazer o typeset de fato.

# Abrindo uma Obra

Abrir uma obra é simples. Basta ir até o menu `Arquivo` e clicar em `Abrir`.

![08](https://github.com/XandeKK/TypeX/assets/80427458/cad23762-5bc9-452e-9760-269a1fafea67)

Na janela que se abre, você encontrará:

1. O campo "Caminho" é onde você especifica o diretório onde está localizado o capítulo da obra.
2. Você também precisa selecionar o tipo de estilo que a obra possui.

## Observação

É importante seguir a organização dos arquivos conforme mostrado abaixo:

```
capítulo/
├── cleaned
│   ├── 01.jpg
│   ├── 02.jpg
│   ├── 03.jpg
│   ...
├── raw
│   ├── 01.jpg
│   ├── 02.jpg
│   ├── 03.jpg
│   ...
└── text.txt
```

Se precisar de mais instruções, assista ao vídeo abaixo.

https://github.com/XandeKK/TypeX/assets/80427458/a0494404-e7ae-45b6-a7a1-825e5a471a4f

Após selecionar o diretório, clique em "Ok" para abrir.

Agora, você estará visualizando o primeiro capítulo da obra. Mas como mudar de página? É simples, veja a imagem abaixo.

![09](https://github.com/XandeKK/TypeX/assets/80427458/3c488d57-b298-4ab3-8a5f-81cfc90c8abf)

Você verá os botões para avançar ou retroceder as páginas. No entanto, um aviso importante: **Se você fizer alguma alteração e avançar de página, perderá as alterações. Portanto, sempre recomendamos salvar antes de avançar**.

Mas como salvar? Basta pressionar `Ctrl + S` ou ir até o menu `Arquivo` e clicar em `Salvar`. Pronto, suas alterações estão salvas.

Agora, onde esses arquivos são salvos?

Ao acessar o diretório do capítulo, você encontrará dois novos diretórios, `app_files` e `images`. Falarei sobre `app_files` posteriormente, então entre no diretório `images`.

Lá você encontrará as páginas que foram salvas.

Isso é tudo.

Na verdade, tem mais uma coisa. Se seu diretório tiver o `text.txt`, ele vai aparecer em uma lista abaixo da entrada de texto, ali você pode clicar nele para preencher a caixa ou então pressionar ``Ctrl + Barra de espaço`, veja o vídeo abaixo.

https://github.com/XandeKK/TypeX/assets/80427458/a49323de-f6f1-434b-9956-8037936f21da

## Compartilhando com Outro Membro da Equipe

Às vezes, você precisa compartilhar um projeto com outro membro da sua equipe. Para isso, basta enviar o diretório do capítulo. Isso inclui tudo o que está lá, porque o diretório `app_files` apenas contém informações sobre caixas de texto e seus efeitos; ele não armazena as imagens. Portanto, é importante enviar o diretório completo do capítulo.

Com isso, encerro este guia. Se surgir alguma dúvida, sinta-se à vontade para entrar em contato comigo aqui no GitHub, por meio de uma issue, ou no Discord, no usuário `xandekk`.