**TODO:**
- [X] acesso ao app
    - [X] print da página toda em um navegador desktop
    - [X] como rodar localmente se o site não estiver disponível
- [ ] definições regulares
    - [ ] print de um exemplo da interface de projeto
    - [ ] explicar formato de regex (e as limitações)
    - [ ] `fragmento` vs `token` vs `separador`
    - [ ] mencionar limitação de edição de fragmentos
- [ ] execução do lexer
    - [ ] print de exemplo da interface de execucao
    - [ ] exemplificar prioridade dos tokens
    - [ ] erros na tabela de símbolos
- [ ] persistência de projetos

![www.formallysharp.codes](https://user-images.githubusercontent.com/27034173/129140042-eeba5460-0aa3-4b1c-9a58-8b948beccafe.png)

# Acesso ao App
1. Através do site http://www.formallysharp.codes/
2. Caso o site esteja indisponível ou você queira subir localmente seguir os seguintes passos:  
> 1. Baixar os arquivos do respositório https://github.com/baioc/FormallySharp  
> `git clone https://github.com/baioc/FormallySharp.git`  
> 2. Instalar as seguintes dependências:
> * [.NET Core SDK](https://www.microsoft.com/net/download) 5.0 or higher
> * [ASP.NET Core Runtime](https://dotnet.microsoft.com/apps/aspnet)
> * [Node LTS](https://nodejs.org/en/download/), including NPM
> 3. Na pasta raiz do projeto rodar os seguintes comandos  
> `dotnet tool restore`  
> `dotnet run`  
> E pronto, o App estará rodando no http://localhost:8080
# Exemplo da Aplicação rodando
![www.formallysharp.codes](https://user-images.githubusercontent.com/27034173/129140042-eeba5460-0aa3-4b1c-9a58-8b948beccafe.png)
# Link do vídeo explicando o uso
* Link: 
# Sintaxe para cadastro de Regex
> Para a inclusão da operação | é necessário que o mesmo esteja incluido dentro de parênteses, como por exemplo:  
> `(a|b)`  
> `(([0-9]|ab)|[A-Z])`  
> Assim como para o operador fecho de Kleene, o mesmo deve estar logo após o fechamento dos parênteses, como por exemplo:  
> `(a)*`  
> `(([0-9]|ab)|[A-Z])*`  
> O cadastro de fragmento são Regex intermediários que serão utilizados na construção de tokens, e estes deverão ser incluídos dentro de colchetes. Supondo A e B fragmentos, temos o exemplo:  
> `({A}|{B})`  