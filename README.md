# LISTA-EXERC-CIOS---Luiz-felipe-barros-da-silva
EXERCÍCIO 01 – Ex01Maioridade

package atividadejava;

import java.util.Scanner;

public class Ex01Maioridade {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 01 - Maioridade");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite sua idade: ");
        int idade = scanner.nextInt();
        if (idade >= 18) {
            System.out.println("Você é maior de idade.");
        } else {
            System.out.println("Você é menor de idade.");
        }
        scanner.close();
    }
}

EXERCÍCIO 02 – Ex02NumeroPositivo

package atividadejava;

import java.util.Scanner;

public class Ex02NumeroPositivo {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 02 - NumeroPositivo");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número: ");
        double numero = scanner.nextDouble();
        if (numero > 0) {
            System.out.println("O número é positivo.");
        } else if (numero < 0) {
            System.out.println("O número é negativo.");
        } else {
            System.out.println("O número é zero.");
        }
        scanner.close();
    }
}

EXERCÍCIO 03 – Ex03AprovacaoAluno

package atividadejava;

import java.util.Scanner;

public class Ex03AprovacaoAluno {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 03 - AprovacaoAluno");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite a nota do aluno: ");
        double nota = scanner.nextDouble();
        if (nota >= 7) {
            System.out.println("Aluno aprovado.");
        } else {
            System.out.println("Aluno não aprovado.");
        }
        scanner.close();
    }
}

EXERCÍCIO 04 – Ex04NumeroPar

package atividadejava;

import java.util.Scanner;

public class Ex04NumeroPar {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 04 - NumeroPar");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número inteiro: ");
        int numero = scanner.nextInt();
        if (numero % 2 == 0) {
            System.out.println("O número é par.");
        } else {
            System.out.println("O número é ímpar.");
        }
        scanner.close();
    }
}

EXERCÍCIO 05 – Ex05DireitoVoto

package atividadejava;

import java.util.Scanner;

public class Ex05DireitoVoto {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 05 - DireitoVoto");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite sua idade: ");
        int idade = scanner.nextInt();
        if (idade < 16) {
            System.out.println("Ainda não pode votar.");
        } else if (idade < 18 || idade > 70) {
            System.out.println("O voto é facultativo.");
        } else {
            System.out.println("O voto é obrigatório.");
        }
        scanner.close();
    }
}

EXERCÍCIO 06 – Ex06VerificarSenha

package atividadejava;

import java.util.Scanner;

public class Ex06VerificarSenha {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 06 - VerificarSenha");
        Scanner scanner = new Scanner(System.in);
        String senhaCadastrada = "Java123";
        System.out.print("Digite a senha: ");
        String senha = scanner.nextLine();
        if (senha.equals(senhaCadastrada)) {
            System.out.println("Acesso permitido.");
        } else {
            System.out.println("Senha incorreta.");
        }
        scanner.close();
    }
}

EXERCÍCIO 07 – Ex07DiaSemana

package atividadejava;

import java.util.Scanner;

public class Ex07DiaSemana {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 07 - DiaSemana");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número de 1 a 7: ");
        int dia = scanner.nextInt();
        switch (dia) {
            case 1: System.out.println("Domingo"); break;
            case 2: System.out.println("Segunda-feira"); break;
            case 3: System.out.println("Terça-feira"); break;
            case 4: System.out.println("Quarta-feira"); break;
            case 5: System.out.println("Quinta-feira"); break;
            case 6: System.out.println("Sexta-feira"); break;
            case 7: System.out.println("Sábado"); break;
            default: System.out.println("Número inválido.");
        }
        scanner.close();
    }
}

EXERCÍCIO 08 – Ex08NomeMes

package atividadejava;

import java.util.Scanner;

public class Ex08NomeMes {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 08 - NomeMes");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número de 1 a 12: ");
        int mes = scanner.nextInt();
        switch (mes) {
            case 1: System.out.println("Janeiro"); break;
            case 2: System.out.println("Fevereiro"); break;
            case 3: System.out.println("Março"); break;
            case 4: System.out.println("Abril"); break;
            case 5: System.out.println("Maio"); break;
            case 6: System.out.println("Junho"); break;
            case 7: System.out.println("Julho"); break;
            case 8: System.out.println("Agosto"); break;
            case 9: System.out.println("Setembro"); break;
            case 10: System.out.println("Outubro"); break;
            case 11: System.out.println("Novembro"); break;
            case 12: System.out.println("Dezembro"); break;
            default: System.out.println("Mês inválido.");
        }
        scanner.close();
    }
}

EXERCÍCIO 09 – Ex09MenuOpcoes

package atividadejava;

import java.util.Scanner;

public class Ex09MenuOpcoes {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 09 - MenuOpcoes");
        Scanner scanner = new Scanner(System.in);
        System.out.println("1 - Cadastrar");
        System.out.println("2 - Consultar");
        System.out.println("3 - Sair");
        System.out.print("Escolha uma opção: ");
        int opcao = scanner.nextInt();
        switch (opcao) {
            case 1: System.out.println("Opção cadastrar selecionada."); break;
            case 2: System.out.println("Opção consultar selecionada."); break;
            case 3: System.out.println("Saindo do programa."); break;
            default: System.out.println("Opção inválida.");
        }
        scanner.close();
    }
}

EXERCÍCIO 10 – Ex10TurnoEstudo

package atividadejava;

import java.util.Scanner;

public class Ex10TurnoEstudo {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 10 - TurnoEstudo");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Informe M para matutino, V para vespertino ou N para noturno: ");
        char turno = scanner.next().toUpperCase().charAt(0);
        switch (turno) {
            case 'M': System.out.println("Matutino"); break;
            case 'V': System.out.println("Vespertino"); break;
            case 'N': System.out.println("Noturno"); break;
            default: System.out.println("Turno inválido.");
        }
        scanner.close();
    }
}

EXERCÍCIO 11 – Ex11OperacaoMatematica

package atividadejava;

import java.util.Scanner;

public class Ex11OperacaoMatematica {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 11 - OperacaoMatematica");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite o primeiro número: ");
        double a = scanner.nextDouble();
        System.out.print("Digite o segundo número: ");
        double b = scanner.nextDouble();
        System.out.print("Escolha +, -, * ou /: ");
        char operacao = scanner.next().charAt(0);
        switch (operacao) {
            case '+': System.out.println("Resultado: " + (a + b)); break;
            case '-': System.out.println("Resultado: " + (a - b)); break;
            case '*': System.out.println("Resultado: " + (a * b)); break;
            case '/':
                if (b != 0) System.out.println("Resultado: " + (a / b));
                else System.out.println("Não é possível dividir por zero.");
                break;
            default: System.out.println("Operação inválida.");
        }
        scanner.close();
    }
}

EXERCÍCIO 12 – Ex12ConceitoEscolar

package atividadejava;

import java.util.Scanner;

public class Ex12ConceitoEscolar {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 12 - ConceitoEscolar");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite uma nota de 0 a 10: ");
        double nota = scanner.nextDouble();
        char conceito;
        if (nota < 0 || nota > 10) {
            System.out.println("Nota inválida.");
        } else {
            if (nota >= 9) conceito = 'A';
            else if (nota >= 7) conceito = 'B';
            else if (nota >= 5) conceito = 'C';
            else conceito = 'D';
            System.out.println("Conceito: " + conceito);
        }
        scanner.close();
    }
}

EXERCÍCIO 13 – Ex13NumerosUmADez

package atividadejava;

public class Ex13NumerosUmADez {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 13 - NumerosUmADez");
        int numero = 1;
        while (numero <= 10) {
            System.out.println(numero);
            numero++;
        }
    }
}

EXERCÍCIO 14 – Ex14ParesDoisAVinte

package atividadejava;

public class Ex14ParesDoisAVinte {

     public static void main(String[] args) {
         System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
         System.out.println("EXERCICIO 14 - ParesDoisAVinte");
         int numero = 2;
         while (numero <= 20) {
             System.out.println(numero);
             numero += 2;
         }
     }
}

EXERCÍCIO 15 – Ex15ContagemRegressivaDez

package atividadejava;

public class Ex15ContagemRegressivaDez {

     public static void main(String[] args) {
         System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
         System.out.println("EXERCICIO 15 - ContagemRegressivaDez");
         int numero = 10;
         while (numero >= 1) {
             System.out.println(numero);
             numero--;
         }
     }
}

EXERCÍCIO 16 – Ex16SomaUmACem

package atividadejava;

public class Ex16SomaUmACem {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 16 - SomaUmACem");
        int numero = 1;
        int soma = 0;
        while (numero <= 100) {
            soma += numero;
            numero++;
        }
        System.out.println("Soma de 1 a 100: " + soma);
    }
}

EXERCÍCIO 17 – Ex17TabuadaWhile

package atividadejava;

import java.util.Scanner;

public class Ex17TabuadaWhile {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 17 - TabuadaWhile");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número: ");
        int numero = scanner.nextInt();
        int contador = 1;
        while (contador <= 10) {
            System.out.println(numero + " x " + contador + " = " + (numero * contador));
            contador++;
        }
        scanner.close();
    }
}

EXERCÍCIO 18 – Ex18SenhaWhile

package atividadejava;

import java.util.Scanner;

public class Ex18SenhaWhile {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 18 - SenhaWhile");
        Scanner scanner = new Scanner(System.in);
        String senhaCorreta = "java123";
        String senhaDigitada = "";
        while (!senhaDigitada.equals(senhaCorreta)) {
            System.out.print("Digite a senha: ");
            senhaDigitada = scanner.nextLine();
            if (!senhaDigitada.equals(senhaCorreta)) {
                System.out.println("Senha incorreta. Tente novamente.");
            }
        }
        System.out.println("Acesso liberado.");
        scanner.close();
    }
}

EXERCÍCIO 19 – Ex19NumerosUmADezDoWhile

package atividadejava;

public class Ex19NumerosUmADezDoWhile {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 19 - NumerosUmADezDoWhile");
        int numero = 1;
        do {
            System.out.println(numero);
            numero++;
        } while (numero <= 10);
    }
}

EXERCÍCIO 20 – Ex20ImparesUmADezenove

package atividadejava;

public class Ex20ImparesUmADezenove {

     public static void main(String[] args) {
         System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
         System.out.println("EXERCICIO 20 - ImparesUmADezenove");
         int numero = 1;
         do {
             System.out.println(numero);
             numero += 2;
         } while (numero <= 19);
     }
}

EXERCÍCIO 21 – Ex21RegressivaCinco

package atividadejava;

public class Ex21RegressivaCinco {

     public static void main(String[] args) {
         System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
         System.out.println("EXERCICIO 21 - RegressivaCinco");
         int numero = 5;
         do {
             System.out.println(numero);
             numero--;
         } while (numero >= 1);
     }
}

EXERCÍCIO 22 – Ex22TabuadaDoWhile

package atividadejava;

import java.util.Scanner;

public class Ex22TabuadaDoWhile {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 22 - TabuadaDoWhile");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número: ");
        int numero = scanner.nextInt();
        int contador = 1;
        do {
            System.out.println(numero + " x " + contador + " = " + (numero * contador));
            contador++;
        } while (contador <= 10);
        scanner.close();
    }
}

EXERCÍCIO 23 – Ex23MenuDoWhile

package atividadejava;

import java.util.Scanner;

public class Ex23MenuDoWhile {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 23 - MenuDoWhile");
        Scanner scanner = new Scanner(System.in);
        int opcao;
        do {
            System.out.println("1 - Cadastrar");
            System.out.println("2 - Consultar");
            System.out.println("3 - Sair");
            System.out.print("Escolha: ");
            opcao = scanner.nextInt();
            switch (opcao) {
                case 1: System.out.println("Cadastro selecionado."); break;
                case 2: System.out.println("Consulta selecionada."); break;
                case 3: System.out.println("Programa encerrado."); break;
                default: System.out.println("Opção inválida.");
            }
        } while (opcao != 3);
        scanner.close();
    }
}

EXERCÍCIO 24 – Ex24NumeroPositivoDoWhile

package atividadejava;

import java.util.Scanner;

public class Ex24NumeroPositivoDoWhile {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 24 - NumeroPositivoDoWhile");
        Scanner scanner = new Scanner(System.in);
        int numero;
        do {
            System.out.print("Digite um número positivo: ");
            numero = scanner.nextInt();
            if (numero <= 0) System.out.println("Valor inválido. Tente novamente.");
        } while (numero <= 0);
        System.out.println("Número válido: " + numero);
         scanner.close();
     }
}

EXERCÍCIO 25 – Ex25NumerosUmACem

package atividadejava;

public class Ex25NumerosUmACem {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 25 - NumerosUmACem");
        for (int i = 1; i <= 100; i++) {
            System.out.println(i);
        }
    }
}

EXERCÍCIO 26 – Ex26ImparesAteCinquenta

package atividadejava;

public class Ex26ImparesAteCinquenta {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 26 - ImparesAteCinquenta");
        for (int i = 1; i <= 50; i += 2) {
            System.out.println(i);
        }
    }
}

EXERCÍCIO 27 – Ex27RegressivaVinte

package atividadejava;

public class Ex27RegressivaVinte {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 27 - RegressivaVinte");
        for (int i = 20; i >= 0; i--) {
            System.out.println(i);
        }
    }
}

EXERCÍCIO 28 – Ex28TabuadaFor

package atividadejava;

import java.util.Scanner;

public class Ex28TabuadaFor {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 28 - TabuadaFor");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um número: ");
        int numero = scanner.nextInt();
        for (int i = 1; i <= 10; i++) {
            System.out.println(numero + " x " + i + " = " + (numero * i));
        }
        scanner.close();
    }
}

EXERCÍCIO 29 – Ex29Fatorial

package atividadejava;

import java.util.Scanner;

public class Ex29Fatorial {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 29 - Fatorial");
        Scanner scanner = new Scanner(System.in);
        System.out.print("Digite um inteiro não negativo: ");
        int numero = scanner.nextInt();
        if (numero < 0) {
            System.out.println("Valor inválido.");
        } else {
            long fatorial = 1;
            for (int i = 1; i <= numero; i++) {
                 fatorial *= i;
            }
            System.out.println("Fatorial de " + numero + ": " + fatorial);
        }
        scanner.close();
    }
}

EXERCÍCIO 30 – Ex30SomaPares

package atividadejava;

public class Ex30SomaPares {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 30 - SomaPares");
        int soma = 0;
        for (int i = 2; i <= 100; i += 2) {
            soma += i;
        }
        System.out.println("Soma dos pares de 1 a 100: " + soma);
    }
}

EXERCÍCIO 31 – Ex31ArrayNumeros

package atividadejava;

public class Ex31ArrayNumeros {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 31 - ArrayNumeros");
        int[] numeros = {10, 20, 30, 40, 50};
        for (int i = 0; i < numeros.length; i++) {
            System.out.println("Posição " + i + ": " + numeros[i]);
        }
    }
}

EXERCÍCIO 32 – Ex32ArrayNomes

package atividadejava;

public class Ex32ArrayNomes {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 32 - ArrayNomes");
        String[] nomes = {"Ana", "Bruno", "Carlos", "Daniela", "Eduardo"};
        for (int i = 0; i < nomes.length; i++) {
            System.out.println(nomes[i]);
        }
    }
}

EXERCÍCIO 33 – Ex33MediaNotas

package atividadejava;

public class Ex33MediaNotas {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 33 - MediaNotas");
        double[] notas = {8.0, 7.5, 9.0, 6.5, 8.5, 10.0};
        double soma = 0;
        for (int i = 0; i < notas.length; i++) {
            soma += notas[i];
        }
        double media = soma / notas.length;
        System.out.println("Média das notas: " + media);
    }
}

EXERCÍCIO 34 – Ex34MaiorArray

package atividadejava;

public class Ex34MaiorArray {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 34 - MaiorArray");
        int[] numeros = {12, 45, 7, 89, 23};
        int maior = numeros[0];
        for (int i = 1; i < numeros.length; i++) {
            if (numeros[i] > maior) {
                maior = numeros[i];
            }
        }
        System.out.println("Maior elemento: " + maior);
    }
}

EXERCÍCIO 35 – Ex35ContarParesArray

package atividadejava;

public class Ex35ContarParesArray {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 35 - ContarParesArray");
        int[] numeros = {2, 5, 8, 11, 14, 17, 20, 23, 26, 29};
        int quantidadePares = 0;
        for (int i = 0; i < numeros.length; i++) {
            if (numeros[i] % 2 == 0) {
                quantidadePares++;
            }
        }
        System.out.println("Quantidade de números pares: " + quantidadePares);
    }
}

EXERCÍCIO 36 – Ex36AlterarArray

package atividadejava;

public class Ex36AlterarArray {

    public static void main(String[] args) {
        System.out.println("ALUNO: Luiz Felipe Barros da Silva - RA: 0027765");
        System.out.println("EXERCICIO 36 - AlterarArray");
        int[] numeros = {10, 20, 30, 40, 50};
        System.out.println("Array original:");
        for (int numero : numeros) System.out.print(numero + " ");
        numeros[2] = 99; // Altera o elemento da posição 2
        System.out.println("\nArray atualizado:");
        for (int numero : numeros) System.out.print(numero + " ");
    }
}
