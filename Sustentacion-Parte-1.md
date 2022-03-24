    char letra;
    int cont =16384;
    while(true)
    {
        scanf("%s",letra);
    
      while(letra == 'F' && cont < 24576)
      {
        // RAM [cont] = -1
        cont ++;
        scanf("%s",letra);
        
      }
     while(letra == 'C' && cont > 16384)
      {
        // RAM [cont] = 0
        cont --;
        scanf("%s",letra);
      }
    }