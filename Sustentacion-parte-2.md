  **  char letra;**
     /*          
       @24576
     */
  **  int cont =16384;**
     /*
       @16384
     */

**    while(true)**
    /*
     @25
     D;JNE
     @0
     D;JNE
    */  {

    ** scanf("%s",letra);**
        /*          
         @24576
         D=M
       */

   **   while(letra == 'F' && cont < 24576)**
      /*
       @70
       D=D-A
       @0
       D;JNE
       @10
       0;JMP
      */

      {         
      **  // RAM [cont] = -1**
        /*
         @16384
         M=-1
        */
      **  cont ++;**
        /*
         @1
         M=A
         D=M
         @1
         D=M+1
         @1
         M=D
         A=D
         M=-1
        */
       ** scanf("%s",letra); **     
      }

    ** while(letra == 'C' && cont > 16384)**
      /*
       @67
       D=D-A
       @0
       D;JNE
       @35
       0;JMP
     */

      {
       ** // RAM [cont] = 0**
       /*
         @16384 
         M=0
       */
       ** cont --;**
       /*
         @1
         M=A
         D=M
         @1
         D=M+1
         @1
         M=D
         A=D
         M=0
       */
       ** scanf("%s",letra);**
      }
 }