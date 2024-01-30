**Antes de começar, é altamente recomendável consultar o tutorial, já que o meu aplicativo pode não ser totalmente intuitivo em algumas áreas.**

## Como Baixar o Aplicativo

1. **Download do Aplicativo:**
   - Acesse [itch.io](https://xandekk.itch.io/typex) para baixar o aplicativo.
   - Encontre a seção de download na parte inferior da página.
   - Baixe a versão correspondente ao seu sistema operacional.

## Iniciando e Explorando o Aplicativo

1. **Abrindo o Aplicativo:**
   - Após o download, abra o aplicativo. Será exibido um quadrado branco, utilizado para testar o aplicativo sem a necessidade de abrir o capítulo da obra.

![Quadrado Branco](https://github.com/XandeKK/TypeX/assets/80427458/3cc9c52b-f464-4c13-8801-5f7705498bfd)

2. **Criando um Box de Texto:**
   - No quadrado branco, segure a tecla **CTRL** e arraste com o **botão esquerdo do mouse** para criar uma box do tamanho desejado.

![Box de Texto](https://github.com/XandeKK/TypeX/assets/80427458/dc7df098-e901-46cd-88eb-36b7c7d533a7)

3. **Adicionando Texto ao Box:**
   - Selecione o Box.
   - Vá para o painel inferior esquerdo e encontre o campo de texto.
   - Digite o texto desejado para preencher o box.

![campo de texto](https://github.com/XandeKK/TypeX/assets/80427458/2b046932-e035-4553-be6d-31573531c748)

4. **Selecionando uma Fonte:**
   - No painel superior esquerdo, localize o campo "Fonte".
   - Insira o nome da fonte que deseja, porém, não verá ele, pois essa fonte não foi adicionado no aplicativo. Adicione suas fontes ao aplicativo seguindo as etapas abaixo.

## Adicionando Fontes ao Aplicativo

1. **Abrindo o Gerenciador de Fontes:**
   - No menu, clique em "Arquivo" e, em seguida, em "Fontes".

![Menu de Fontes](https://github.com/XandeKK/TypeX/assets/80427458/53cb1a9a-f2da-421f-87ce-704e55e0ded9)

2. **Adicionando Diretório de Fontes:**
   - Clique nos três pontos para abrir o gerenciador de arquivos e selecione o diretório das suas fontes.
   - Clique em "+" para adicionar o diretório. Pode haver uma pequena demora se você tiver muitas fontes.

![Adicionar Diretório](https://github.com/XandeKK/TypeX/assets/80427458/6c90b50b-f1bf-46f0-b2ef-2392b2318bf2)

3. **Adicionando Fonte ao Aplicativo:**
   - Vá para a segunda aba, chamada "Fontes".
   - Adicione a fonte ao aplicativo clicando no quadrado correspondente. 

![Adicionar Fonte](https://github.com/XandeKK/TypeX/assets/80427458/241d82da-08a4-4e54-85c4-59310b397218)

4. **Terceira Aba (Opcional):**
   - A terceira aba pode ser explorada se desejar, mas não é essencial para o básico.

Com as fontes adicionadas, agora você pode aplicá-las ao texto no seu box.

# Abrindo uma Obra

Agora, vamos abrir uma obra, pois há um procedimento específico a seguir.

1. **Abrir a Obra:**
   - No menu, clique em "Arquivo" e, em seguida, em "Abrir".

![Abrir Obra](https://github.com/XandeKK/TypeX/assets/80427458/d861d0ea-e20c-47f6-aae7-a81d6834be25)

2. **Configuração do Diretório da Obra:**
   - No campo "Caminho", insira o diretório do capítulo da obra.
   - Dentro dessa pasta, é crucial seguir esta organização:

    ```
    capítulo-x/
    ├── cleaned/ (Obrigatório)
    │   ├── 01.png
    │   ├── 02.png
    │   ├── 03.png
    │   ...
    ├── raw/ (Opcional)
    │   ├── 01.png
    │   ├── 02.png
    │   ├── 03.png
    │   ...
    └── text.txt (Opcional)
    ```

   - Como demonstrado no vídeo abaixo:

https://github.com/XandeKK/TypeX/assets/80427458/bca70d26-8504-4625-86bf-1db600569d37

3. **Selecionar o Tipo de Obra:**
   - No segundo campo, escolha o tipo de obra entre mangá, manhwa, manhua e comic.

![Selecionar Tipo de Obra](https://github.com/XandeKK/TypeX/assets/80427458/5425457e-8dd4-434f-bb28-4833c82664ab)

4. **Confirmação e Visualização:**
   - Clique em "OK" após inserir o diretório da obra e selecionar o tipo.
   - Após clicar em "OK", o quadrado branco inicial desaparecerá, dando lugar à visualização da primeira página da obra.

![Visualização da Obra](https://github.com/XandeKK/TypeX/assets/80427458/5fb7c968-7be1-434d-a438-d481d7d31b38)

# Explorando os Dockers Laterais

Com a adição de fontes e o capítulo aberto, é hora de entender os dockers laterais. Explicarei cada componente no docker esquerdo superior numerando-os na imagem correspondente.

![Docker Esquerdo Superior](https://github.com/XandeKK/TypeX/assets/80427458/fabb80ad-b675-4e0b-a5fe-70a723f3385d)

1. **Campo de Fonte:**
   - Selecione a fonte desejada para o texto.

2. **Tamanho da Fonte:**
   - Ajuste o tamanho da fonte conforme necessário.

3. **Cor da Fonte:**
   - Escolha a cor desejada para o texto.

4. **Negrito (Checkbutton):**
   - Marque para aplicar negrito à fonte.

5. **Itálico (Checkbutton):**
   - Marque para aplicar itálico à fonte.

6. **Leading (Espaçamento entre Linhas):**
   - Ajuste o espaçamento entre as linhas de texto.

7. **Tracking (Espaçamento entre Letras):**
   - Ajuste o espaçamento entre as letras.

8. **Alinhamento do Texto:**
   - Escolha entre alinhamento à esquerda, centro ou à direita.

9. **Rotação do Texto:**
   - Defina o ângulo de rotação do texto.

10. **Padding (Espaçamento ao Redor do Conteúdo):**
    - Controle o espaço ao redor do texto dentro da caixa.
    - 10.1 a 10.4 são para o espaçamento superior, inferior, esquerdo e direito, respectivamente.

O docker esquerdo inferior é destinado ao texto, com dois componentes principais:

![Docker Esquerdo Inferior](https://github.com/XandeKK/TypeX/assets/80427458/2550fd96-fc2d-43d1-b01f-9a6be4ea80c3)

1. **Campo de Texto:**
   - Insira o texto desejado aqui.

2. **Lista de Texto:**
   - Exibe o conteúdo do text.txt, se presente na pasta.
   - Clique em um item para preenchimento automático no texto ou use o atalho ctrl+barra de espaço.

No canto superior direito, há um "docker" para a navegação entre páginas.

![Docker Superior Direito](https://github.com/XandeKK/TypeX/assets/80427458/9563c977-b790-4bcf-8930-6708cdd00a94)

Abaixo desse "docker", encontra-se outro docker com duas abas: "Estilos" e "Grupos de Estilo". Estas funcionalidades mais avançadas serão explicadas posteriormente.

![Docker Superior Direito1](https://github.com/XandeKK/TypeX/assets/80427458/8678e93a-99e8-4242-adb9-fb7b734a1629)

Finalmente, o docker inferior esquerdo apresenta:

![Docker Inferior Direito](https://github.com/XandeKK/TypeX/assets/80427458/398b00d0-1a15-4c95-8f4b-abba19bbdbe6)

1. **CheckButton de Imagem Raw:**
   - Marque para exibir a imagem raw, se disponível.
   
2. **Lista de Camadas de Texto:**
   - Exibe as camadas de texto presentes.

Essas são as principais funcionalidades dos dockers laterais. Para informações mais detalhadas sobre Estilos e Grupos de Estilo, será fornecido em uma etapa posterior.

# Explorando Estilos e Grupos de Estilo

## Aba Estilos

### Perspectiva:

![Perspectiva](https://github.com/XandeKK/TypeX/assets/80427458/a3e03698-8315-418e-8879-7ab7e4d4eb0d)

- **Ativação do Modo de Edição:**
  - CheckButton para ativar o modo de edição, impedindo mudanças de foco.
- **Manipulação de Pontos:**
  - Quatro pontos visíveis durante o modo de edição.
- **Botão de Reset:**
  - Restaura todas as posições para as configurações iniciais.

### Contornos:

![Contornos](https://github.com/XandeKK/TypeX/assets/80427458/a1f9fdc8-53c6-4710-9cb4-f0d5965e6410)

- **Adição de Contornos:**
  - Botão "+" para adicionar contornos, com ajustes de posição, tamanho e cor.
- **Detalhes do Contorno (1 a 5):**
1. Botão para remover o contorno.
2. Posição X do contorno.
3. Posição Y do contorno.
4. Tamanho do contorno.
5. Cor do contorno.

### Tremores:

![Tremores-1](https://github.com/XandeKK/TypeX/assets/80427458/4407688b-acb1-46a5-82e1-7a5e7dfbf62c)
![Tremores-2](https://github.com/XandeKK/TypeX/assets/80427458/99888467-7289-42f4-80e9-8a3ae0c3a748)

- **Adição de Tremores:**
  - Botão "+" para adicionar tremores, com controle de posição, intensidade e transparência.
- **Detalhes do Tremor (1 a 7):**
1. Botão para remover o tremor.
2. CheckButton para habilitar tremor em duas direções.
3. Posição X do tremor.
4. Posição Y do tremor.
5. Intensidade do tremor (multiplicada por X ou Y).
6. Quantidade de tremor.
7. Transparência do tremor.

### Gradiente:

![Gradiente](https://github.com/XandeKK/TypeX/assets/80427458/1de81ee0-1c92-41ce-801f-242111258b69)

- **Ativação e Configuração:**
1. Checkbutton para ativar ou desativar o gradiente.
2. Seleção de forma: linear, radial ou quadrada.
3. Adição e remoção de pontos de cores, com posicionamento ajustável.
4. Campo de color para alterar a cor do ponto.
5. Controle de posição entre dois pontos.

### Máscara:

![Máscara](https://github.com/XandeKK/TypeX/assets/80427458/5b1e1639-3e46-40b1-9279-4a016a698be8)

- **Controle da Máscara:**
1. Checkbutton para ativar a máscara.
2. Seleção de modo: inativo, editar e adicionar.
3. Checkbutton para exibir ou ocultar linhas e pontos.
4. Botão para remover a máscara.

## Aba Grupos de Estilo

![Grupos de Estilo](https://github.com/XandeKK/TypeX/assets/80427458/c04aa0eb-0ed5-4768-9b71-3cff801a2d64)

- **Seleção de Estilo por Parte do Texto:**
1. Visualizador de texto para selecionar uma parte específica.
- **Adição de Estilos:**
2. Botão para adicionar estilo à parte selecionada.
- **Lista de Estilos:**
3. Exibição dos estilos aplicados.

### Edição de Estilos:

![Edição de Estilos1](https://github.com/XandeKK/TypeX/assets/80427458/3d55d5f4-6cf9-4f99-9312-df37c7182c00)
![Edição de Estilos2](https://github.com/XandeKK/TypeX/assets/80427458/155c418c-eb7f-436f-969a-a2ef4b22e6ce)

- **Ajustes no Estilo Selecionado:**
1. Campo para alterar o início do estilo.
2. Campo para alterar o final do estilo.

Não preciso explicar os outros, pois foram, anteriormente, explicados.

Fim do tutorial.