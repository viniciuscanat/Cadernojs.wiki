#Passo 1. 
Será necessário algum aplicativo para programar o código exemplo: visual code

#passo 2. 
Dentro do visual code crie um novo arquivo com o nome de index.html e salve em uma pasta com o mesmo nome

#passo 3.
Escreva html:5 e aperte o botão Enter e irá formar esse código simples

     <!DOCTYPE html>
     <html lang="en">
     <head>
         <meta charset="UTF-8">
         <meta name="viewport" content="width=device-width, initial-scale=1.0">
         <title>Document</title>
     </head>
     <body>
    
     </body>
     </html>


#Passo 4 mude o

     <html lang="en">

Para

     <html lang="pt-br">


#Passo 5.
Dentro das tags body


     <button type="button" id="time">texto do botão</button> 


     <p id="demo">Texto do paragrafo</p> 


#passo 6. adicionar uma função chamada onclick para que quando o botão seja clicado ele exibe a data e a hora
esse é o código apenas com html

#Passo 1. será necessário fazer as mesmas coisas até o passo 4 do código passado

#Passo 2. Dentro do body será necessário colocar o código

     <button type="button" id="time" onclick="time()">texto do botão</button> 

     <p id="demo">Texto do paragrafo</p>


#Passo 3. No final do do body antes de fechar a tag coloque o código 
     <script src="java.js"></script>

Para linkar o java script com o html

#Passo 4 dentro do java script coloque o código
 
     function time() {

     document.getElementById("new").innerHTML = Date();

     }


A diferença desse código com o anterior é que esse é feito em 2 arquivos ao invés de 1