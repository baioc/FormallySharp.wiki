
- [ ] persistência de projetos

![www.formallysharp.codes](https://user-images.githubusercontent.com/27034173/129140042-eeba5460-0aa3-4b1c-9a58-8b948beccafe.png)

# Acesso ao App
1. Através do site http://www.formallysharp.codes/
2. Caso o site esteja indisponível ou você queira subir localmente seguir os seguintes passos:  
> 1. Baixar os arquivos do respositório https://github.com/baioc/FormallySharp  
> `git clone https://github.com/baioc/FormallySharp.git`  
> 2. Instalar as seguintes dependências:
> * [.NET Core SDK](https://www.microsoft.com/net/download) 5.0 ou superior
> * [ASP.NET Core Runtime](https://dotnet.microsoft.com/apps/aspnet)
> * [Node LTS](https://nodejs.org/en/download/), incluindo o NPM
> 3. Na pasta raiz do projeto rodar os seguintes comandos  
> `dotnet tool restore`  
> `dotnet run`  
> E pronto, o App estará rodando no http://localhost:8080
# Exemplo da Aplicação rodando
![www.formallysharp.codes](https://user-images.githubusercontent.com/27034173/129140042-eeba5460-0aa3-4b1c-9a58-8b948beccafe.png)
# Link do vídeo explicando o uso
* Link: 
# Sintaxe para cadastro de Tokens, Fragmentos e Separadores
> Para a inclusão da operação | é necessário que o mesmo esteja incluido dentro de parênteses, como por exemplo:  
> `(a|b)`  
> `(([0-9]|ab)|[A-Z])`  
> Assim como para o operador fecho de Kleene, o mesmo deve estar logo após o fechamento dos parênteses, como por exemplo:  
> `(a)*`  
> `(([0-9]|ab)|[A-Z])*`  
# Tipos de Regex (Token, Fragmento e Separado)  
> O cadastro de Token pode ser realizado inserindo diretamente uma regra Regex ou através da inclusão de Fragmentos, o qual deverão estar dentro de colchetes. Supondo A e B fragmentos, temos o exemplo:  
> `({A}|{B})`  
> O cadastro de Fragmento são Regex intermediários que serão utilizados na construção de tokens, podendo usar as regras normais de Regex.  
> O cadastro de separador são Regex que irão identificar padrões a serem ignorados, como quebra de linha, espaço em branco, comentários. Como por exemplo para quebra de linha:  
> `(\n|\r\n)`  
> Após a inserção basta clicar em adicionar.  
> Para atualizar algum regex já incluído basta digitar o nome atribuído a ele e alterar a sua regex (o botão de adicionar passará a ser de edição), como pode ser visto na imagem a seguir.  
![editar](https://user-images.githubusercontent.com/42824191/129277167-4871b3e9-303c-4d73-a12f-0f792f2c42b2.png)  
> Para que os Fragmentos, Tokens e Separadores tenham efeito no Lexer é necessário clicar no "Gerar Analisador Léxico".  
> **OBS:** Quando inserido um Fragmento dentro de um Token, e este Fragmento for editado o Token não irá ser atualizado. Por tanto será necessário apagar o Token e inserir ele novamente.  
# Execução do Lexer
> Para verificar a execução do Lexer basta inserir um código, exemplo ou qualquer string que você deseja analisar lexicamente. Como o exemplo a seguir:  
![lexer](https://user-images.githubusercontent.com/42824191/129277689-ab361e8a-a31b-4e9a-8e8b-0c57c34bc8bd.png)  
> Onde será gerado a tabela indicando o Token, Lexema e a posição do mesmo. Assim como indicar os erros léxicos.
# Persistência
> É possível salvar as Especificações Léxicas, através dos botões "abrir" e "salvar" da parte superior direita da aplicação.  
> Se você acessar pelo link existe um exemplo com nome "Poly" para ser acessado, como pode ser visto a seguir:  
![persistencia](https://user-images.githubusercontent.com/42824191/129278039-abe6ea13-0cc4-4431-9f0b-4d67a401287a.png)