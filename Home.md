# Oberon C Code Generator

## Grupo 02
* Gabriel Lucas França do Nascimento - 190107111
* Lucas de Melo Rodrigues de Barros - 180022539

## Do projeto
O nosso grupo ficou responsável pelo estudo, identificação e revisão da implementação atual da tradução de módulos Oberon para C.

## Implementação atual
A tradução de módulos Oberon para C atualmente está em estágio bem avançado, suportando a maioria dos nossos testes. Atualmente encontram-se implementadas as features de Procedures (funções com e sem retorno), estruturas de repetição e controle (while e if), incremento e decremento de variáveis, tipagem de variáveis (Int, Float, Boolean, Char e Char*), Arrays, Structs, Constantes, além de funções matemáticas como soma, subtração, mod, entre outras.

## Potenciais aprimoramentos

TO DO
- mainHeader permitir o uso da biblioteca math.h e stdlib.h
- Permitir o uso de mais de 2 variáveis em uma instrução (pode ser problemática a criação de "pseudoinstruções" na tradução de C para Oberon).

Ex. de código não traduzido corretamente: 


    while (n <= N) { 

        pa = a1 + (n -1) * d;
        printf("%d\n", pa);
        n += 1;
    }

Ex. do mesmo código corrigido com base na implementação atual:


    while (true) {

        n = n - 1;
        an = an + n;
        pa = an * d;
        printf("%d\n", pa);
        n = n + 1;
        if (n <= z) {
            break;

        }
    }
 

- Switch Case.
- For.
- Operadores ternários.
- Enumeradores.

## Adaptações para garantir o funcionamento

Para garantir que ambos os códigos fossem executáveis, ao utilizar testes com as funções POW, SQR 

## Testes

Para geração dos testes, nos baseamos em problemas clássicos da física e matemática, permitindo verificar mais facilmente o correto funcionamento da tradução, além de permitir flexibilidade em relação ao uso de tipagem de variáveis, estrutura de desvio (if) e estrutura de repetição (while).

- Teste de OR, AND e negação lógica.
- Teste condicional (if e elsif).
- Teste de estruturas de repetição (While).
- Testes aritméticos (Soma, multiplicação, subtração e divisão).

