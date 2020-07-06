#include <stdio.h>
#include <stdlib.h>



#define CHAO 0
#define PAREDE 1
#define VOCE 2
#define CHAVES 3
#define OUTRA_COISA 4

#define OK 1
#define ERRO 2


#define LIMPARTELA "clear"

int    coluna_atual = 9;
   linha_atual = 19;

/* O Mapa */
int mapa[20][20] = { 
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,3,1,
1,0,0,0,0,0,0,1,0,0,0,0,1,0,0,0,0,1,0,1,
1,1,1,1,1,1,0,1,0,1,0,1,1,1,1,1,0,0,0,1, 
1,0,0,0,1,1,0,1,1,1,0,0,0,0,0,0,0,1,1,1, 
1,0,1,0,0,0,0,1,1,1,0,1,1,1,1,1,0,1,0,1, 
1,0,1,1,1,1,1,1,0,0,0,1,0,0,0,1,0,1,0,1, 
1,0,1,0,0,0,0,1,0,1,1,1,1,1,0,1,0,1,0,1, 
1,0,0,0,1,0,1,1,0,0,0,0,1,0,0,0,0,1,0,1,
1,1,1,1,1,1,0,0,0,1,0,0,1,0,1,1,0,0,0,1, 
1,0,0,1,1,1,0,1,1,1,1,0,0,0,0,0,0,1,1,1, 
1,0,1,0,0,0,0,1,1,1,0,1,0,1,1,1,1,1,0,1, 
1,0,1,0,1,1,1,1,0,0,0,1,0,0,0,1,3,0,0,1, 
1,1,1,0,0,0,0,1,0,1,0,1,0,1,0,1,1,1,0,1, 
1,1,1,1,1,1,0,0,0,1,0,1,0,1,0,0,0,0,0,1, 
1,0,0,0,1,1,3,1,1,1,0,1,0,1,1,1,1,1,0,1, 
1,1,1,0,0,0,0,0,0,0,0,1,0,0,0,0,0,1,0,1, 
1,0,1,0,1,0,1,0,1,0,1,0,0,0,1,1,0,1,0,1,
1,0,1,1,1,0,1,0,1,1,1,0,1,1,1,0,1,1,0,1,
1,0,0,0,0,0,1,0,0,0,1,0,0,0,0,0,0,0,0,1,
1,1,1,1,1,1,1,1,1,0,1,1,1,1,1,1,1,1,1,1,
};


int desenhar_mapa()
{
   int linha,coluna;
   for (linha=0;linha<20;linha++) {
      for (coluna=0;coluna<20;coluna++) {
         if ((linha == linha_atual) && (coluna == coluna_atual)) {
            printf("X");
            continue;
         }
         if (mapa[linha][coluna] == CHAO)
            printf(" ");
         if (mapa[linha][coluna] == PAREDE)
            printf("#");
         if (mapa[linha][coluna] == CHAVES)
            printf("$");
         if (mapa[linha][coluna] == OUTRA_COISA)
            printf("+");
      }
      printf("\n");
   }
   return OK;
}

int main()
{
   char movimento;
   while ((movimento != 'x') && (movimento != 'X')) {
      system(LIMPARTELA);
      desenhar_mapa();
      printf("\n\n  (W)\n(A)+(D)\n  (S)\n\n"); 
      if ((scanf("%c",&movimento))==0) {
         printf("mensagem de erro..\n");
         getchar(); getchar();
         return ERRO;
      }
      if ((movimento == 'w') || (movimento == 'W')) {
         linha_atual = linha_atual - 1;
         
         if ((mapa[linha_atual][coluna_atual] != CHAO) && (mapa[linha_atual][coluna_atual] != CHAVES)) {
            linha_atual = linha_atual + 1;
            printf("\n\nERROU CONTINUE\n");
            getchar(); getchar();
         }
      }
      if ((movimento == 's') || (movimento == 'S')) {
         linha_atual = linha_atual + 1;

         if ((mapa[linha_atual][coluna_atual] != CHAO) && (mapa[linha_atual][coluna_atual] != CHAVES)) {
            linha_atual = linha_atual - 1;
            printf("\n\nERROU CONTINUE\n");
            getchar(); getchar();
         }
      }
      if ((movimento == 'd') || (movimento == 'D')) {
         coluna_atual = coluna_atual + 1;
         
         if ((mapa[linha_atual][coluna_atual] != CHAO) && (mapa[linha_atual][coluna_atual] != CHAVES)) {
            coluna_atual = coluna_atual - 1;
            printf("\n\nERROU CONTINUE\n");
            getchar(); getchar();
         }  
      }
      if ((movimento == 'a') || (movimento == 'A')) {
         coluna_atual = coluna_atual - 1;
         
         if ((mapa[linha_atual][coluna_atual] != CHAO) && (mapa[linha_atual][coluna_atual] != CHAVES)) {
            coluna_atual = coluna_atual + 1;
            printf("\n\nERROU CONTINUE\n");
            getchar(); getchar();
         }
      }
   }
}
