UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ -
UNOCHAPECÓ
ESCOLA POLITÉCNICA





NutriLife






Caibi 19/10/2023

<div style="width: 100%; border: 2px solid black; margin: 10px; padding: 10px;">
  <table>
    <tr>
      <td style="vertical-align: top;">
        <img src="https://github.com/ToigoAntigo/ABEXII/blob/3e17b2ca143f9b07fe5c5d5fbf42a0c98bba0969/BRASAO_UNO_AZUL.png" width="70" height="85" />
      </td>
      <td>
        <h2>UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ</h2>
        <p>ESCOLA POLITÉCNICA</p>
      </td>
    </tr>
  </table>
</div>

<table border="1">
  <tr>
    <td>Coluna 1, Linha 1</td>
    <td>Coluna 2, Linha 1</td>
  </tr>
  <tr>
    <td>Coluna 1, Linha 2</td>
    <td>Coluna 2, Linha 2</td>
  </tr>
  <!-- Aqui é onde usamos o atributo colspan -->
  <tr>
    <td colspan="2">Esta célula abrange duas colunas</td>
  </tr>
  <tr>
    <td>Coluna 1, Linha 4</td>
    <td>Coluna 2, Linha 4</td>
  </tr>
</table>

<!-- EM CONSTRUÇÃO -->
<tbody style="width: 25%; border: 2px solid black;">
    <tr>
        <td>
            <img src="https://github.com/ToigoAntigo/ABEXII/blob/3e17b2ca143f9b07fe5c5d5fbf42a0c98bba0969/BRASAO_UNO_AZUL.png" width="70" height="85" />
        </td>
    </tr>
    <tr>
</tbody>

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
# ESCOLA POLITÉCNICA

# Título: _**&quot;NUTRILIFE- SCL&quot;**_
## Equipe (engenheiro e desenvolvedores):
**Pedro, Gabriela, Amanda, Rodrigo, Suziane**

<table border="1">
  <tr>
    <td>Coluna 1, Linha 1</td>
    <td>Coluna 2, Linha 1</td>
  </tr>
  <tr>
    <td>Coluna 1, Linha 2</td>
    <td>Coluna 2, Linha 2</td>
  </tr>
  <!-- Aqui é onde usamos o atributo colspan -->
  <tr>
    <td colspan="2">Esta célula abrange duas colunas</td>
  </tr>
  <tr>
    <td>Coluna 1, Linha 4</td>
    <td>Coluna 2, Linha 4</td>
  </tr>
</table>

<!-- EM CONSTRUÇÃO -->
<table style="width: 25%; border: 2px solid black;">
    <tbody>
        <tr>
            <td>
               <img src="https://github.com/ToigoAntigo/ABEXII/blob/3e17b2ca143f9b07fe5c5d5fbf42a0c98bba0969/BRASAO_UNO_AZUL.png" width="70" height="85" />
            </td>
        </tr>
    </tbody>
</table>

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
# ESCOLA POLITÉCNICA

# Título: _**&quot;NUTRILIFE- SCL&quot;**_
## Equipe (engenheiro e desenvolvedores):
**Pedro, Gabriela, Amanda, Rodrigo, Suziane**


### Chapecó, 09 de outubro de 2023.
***

# 1. Introdução
## 1.1 Resumo do Projeto (Descrição textual)
```diff
- Com um principal objetivo de ajudar as pessoas, NutriLife, procura ajudar todo tipo de corpo humano, para todos ficarem saudáveis 
```

## Principais características dos grupos de usuários esperados:

<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Usuários
        </th>
        <th style="width: 25%; border: 2px solid black;">
            Descrição
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Clientes:
            </td>
            <td style="width: 25%; border: 2px solid black;">
Os principais objetivo da NutriLife é ajudar as pessoas mais desesperadas para ter uma vida saudável
</td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                Atendentes/Cozinheiro/as
            </td>
            <td style="width: 25%; border: 2px solid black;">

<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Diagrama de Casos de Uso
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td colspan="2" class="bold-title">

</td>
        </tr>

        <tr>
            <td style="width: 25%; border: 2px solid black;">
                <img src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/usecase.png?raw=true align=middle>
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              @startuml <br>
                   !theme cloudscape-design <br>
                   top to bottom direction <br>
                   !define BACKGROUND_COLOR white <br>
                   skinparam backgroundColor BACKGROUND_COLOR <br>
                   actor Atendente as Atend <br>
                   actor Caixa as Caixa <br>
                   actor Cliente as Cli <br>
                   actor Cozinheiro as Cozin <br>
                   Atend <|-- Caixa #orange;line:orange;line.bold;text:orange <br>
                   rectangle "SISTEMA DE COMPRA DE MATERIA PRIMA - SCMP" as Sistema #white;line:black;line.bold;text:black; { <br>
                       usecase "Atender Cliente" as At      <br>
                       usecase "Consultar Cardápio" as Card    <br>
                       usecase "Solicitar Lanche" as Sol      <br>
                       usecase "Aguardar Entrega" as Ag     <br>
                       usecase "Enviar Pedido\n à Cozinha" as Env  <br>
                       usecase "Preparar Lanche" as Prep       <br>
                      usecase "Entregar Lanche" as Ent      <br>
                   } <br>
                   Cli  -right-  Sol                             #blue;line:blue;line.bold;text:blue <br>
                   Cli -right- Card                              #blue;line:blue;line.bold;text:blue <br> 
                   Cli  -right- Pag                              #blue;line:blue;line.bold;text:blue <br>
                   Cli  -right-  Ent                             #blue;line:blue;line.bold;text:blue <br>
                   Cli  -right- Ag                               #blue;line:blue;line.bold;text:blue <br>
                   (At) <|-- (Ent)                               #orange;line:orange;line.bold;text:orange <br> 
                   Atend -- At                                   #blue;line:blue;line.bold;text:blue <br>
                   Caixa -- Pag                                  #blue;line:blue;line.bold;text:blue <br>
                   Caixa -- Env                                  #blue;line:blue;line.bold;text:blue <br>
                   Cozin -left- Prep                             #blue;line:blue;line.bold;text:blue <br>
                   Cozin -left- Ent                              #blue;line:blue;line.bold;text:blue <br>
                   Env ..> Pag                                   #red;line:red;text:red : <<include>> <br>
                   Prep ..> Env                                  #red;line:red;text:red : <<include>> <br>
                   Ent ..> Prep                                  #red;line:red;text:red : <<include>> <br>
                   Card ..> Sol                                  #red;line:red;text:red : <<extend>> <br>
              @enduml <br>
          </td>
    </tr>
  </tbody>
</table>


<thead style="width: 25%; border: 2px solid black;">
  <th style="width: 25%; border: 2px solid black;">
    Caso de Uso: Solicitar Lanche <br>
    Atores: Cliente <br>
    Propósito: Registrar um pedido de alimento e/ou bebida. <br>
    Descrição: O Cliente chega ao balcão de atendimento e solicita um pedido do cardápio e efetua o pagamento. <br>
    Tipo: Primário, essencial. <br>
    Referência (as funções básicas):  R1.1, R1.2, R1.3, R1.6, R1.8, R1.10, R1.11, R1.12
    <br> 
    <br>
    Sequências Típicas de Eventos:
  </th>
  </thead>
  <table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
      <thead style="width: 25%; border: 2px solid black;">
          <th style="width: 25%; border: 2px solid black;">
              Ação do Ator
          </th>
          <th style="width: 25%; border: 2px solid black;">
              Resposta do Sistema
          </th>
      </thead>
      <tbody style="width: 25%; border: 2px solid black;">
          <tr>
              <td style="width: 25%; border: 2px solid black;">
                  1 - Chegar no balcão para atendimento
              </td>
              <td style="width: 25%; border: 2px solid black;">
              _                             
              </td>
          </tr>
          <tr>
            <td style="width: 25%; border: 2px solid black;">
              2 - Solicitar lanche do cardápio e, ou bebida
            </td>
            <td style="width: 25%; border: 2px solid black;">
              3 - Informar valor do pedido
            </td>
         </tr>
         <tr>
            <td style="width: 25%; border: 2px solid black;">
              4 - Pagar o pedido
            </td>
            <td style="width: 25%; border: 2px solid black;">
              5 - Fornecer recibo
            </td>
        </tr>
        <tr>
            <td colspan="2" class="bold-title">
              Exceções:
            </td>
        </tr>
        <tr>
              <td style="width: 25%; border: 2px solid black;">
                  6 - No passo 2 e 4 o cliente desiste do pedido.
              </td>
              <td style="width: 25%; border: 2px solid black;">
              _                             
              </td>
          </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              7 - No passo 4 não consegue pagar
            </td>
            <td style="width: 25%; border: 2px solid black;">
              _                             
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              8 - No passo 2 não tem o lanche
            </td>
            <td style="width: 25%; border: 2px solid black;">
              _                             
            </td>
        </tr>
      </tbody>
  </table>

<table style="border-collapse: collapse; width: 100%; color: #000080;"> <!-- Aplicando Azul Marinho em todo o conteúdo da tabela -->
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Diagrama de Atividades - UML
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td style="width: 25%; border: 2px solid black;">
                <img src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/AtividadesSelecionarLanche.png?raw=true align=middle>
            </td>
        </tr>
        <tr>
            <td style="width: 25%; border: 2px solid black;">
              @startuml <br>
               !theme cloudscape-design <br>
               <style>  <br>
               activityDiagram {  <br>
                    FontName arial  <br>         
                    FontSize 18 <br>
               diamond {   <br>
                    BackgroundColor #007FFF <br>
                    FontColor White <br>
                    FontName arial      <br>      
                    FontSize 25      <br>         
                } <br>
                arrow { <br>
                    FontColor #FF0000     <br>    
                    FontName arial      <br>      
                    FontSize 15        <br>       
                } <br>
                partition { <br>
                    FontSize 25       <br>   
                    RoundCorner 10 <br>
                    BackgroundColor #F8F8FF <br>
                } <br>
                note { <br>
                    FontColor #000000      <br>  
                    LineColor #20B2AA       <br>  
                    BackgroundColor transparent <br>
                } <br>
               } <br>
               document { <br>
                    LineColor #000000 <br>
                    RoundCorner 30 <br>
               } <br>
               </style> <br>


