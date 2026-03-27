# una-ihcux-lista04
Entrega da lista 04 do prof. Daniel. 27/03/26  

## .☘︎ ݁˖ Evidências de uso do sistema

⟡ ݁₊ . Print 01: códigos utilizados para criar e acessar os diretórios e arquivos   
![](https://github.com/marzfly/una-ihcux-lista04/blob/main/print01.png)

⟡ ݁₊ . Print 02: mensagem de sucesso  
![](https://github.com/marzfly/una-ihcux-lista04/blob/main/print02.png)

⟡ ݁₊ . Print 03: mensagem de erro  
![](https://github.com/marzfly/una-ihcux-lista04/blob/main/print03.png)

## .☘︎ ݁˖ Try-catch e a quinta heurística de Nielsen

### O que é try-catch?
Try-catch é uma estrutura de tratamento de exceções (eventos inesperados que podem ocorrer durante a execução do software) onde há uma tentativa (try) de executar um código propenso a erros. Caso haja um erro, desvia o fluxo para um bloco de tratamento (catch).  
```
try {
  //codigo
} catch {
  //codigo
}
``` 

### BÔNUS: FormatException
É um erro onde o programa tenta converter um dado de um tipo x (ex.: String contendo letras) para um tipo y (ex.: Int) quando o formato de entrada é inválido (exemplo: quando você quer converter uma `String` para `int` mas o usuário digita letras no campo de entrada).

### Quinta heurística de Nielsen
A quinta heurística de Nielsen visa a Prevenção de Erros. Ou seja, não basta somente haver mensagens de erro bonitinhas. É crucial também que sejam eliminadas as condições para erros e a ocorrência de problemas.

## .☘︎ ݁˖ Checklist de sucesso
*[✓] O repositório una-ihcux-lista04 está público?  
[✓] O código captura o erro de digitação sem fechar o terminal de forma abrupta?  
[✓] As mensagens de erro usam cores (ConsoleColor) para destacar o problema?*  

## .☘︎ ݁˖ Pergunta de reflexão
**P:** *"Quando o programa 'crasha' e fecha sozinho por um erro de digitação, qual é o sentimento do usuário? Como o tratamento de erros (mensagens amigáveis) ajuda na confiança que o usuário tem no software?"*  
**R:** O ato de 'fechar sozinho' é um agente de piora na Experiência de Usuário. Isso porque o usuário fica sem saber como proceder e qual foi o erro que conduziu a este resultado. O tratamento de erros aumenta a retenção e a facilidade de uso por explicar e tornar viáveis o entendimento e a aprendibilidade por parte do usuário.
