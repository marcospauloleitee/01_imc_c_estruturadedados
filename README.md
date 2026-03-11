# 01_imc_c_estruturadedados
#include <stdio.h> 

int main () { 
    
float peso ;
float altura ;
float imc ;

printf("Qual seu peso (kg)? \n") ; 
scanf("%f", &peso) ;

printf("Qual sua altura (m)\n") ; 
scanf("%f", &altura) ;

imc= peso / (altura*altura) ;

printf("Seu IMC é: %.2f\n", imc) ;

if (imc >= 25)  {
 printf ("Você ta fudido(a), vá procurar um exercicio fisico\n") ; 
 } else { 
 printf("Ta de boa, mas pegue sua visão") ;
 }


    return 0 ;
}
