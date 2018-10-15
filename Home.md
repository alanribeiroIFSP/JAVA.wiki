package projetocifradecesarpoo;
public class ProjetoCifraDeCesarPOO {
    public static void main(String[] args) {
        GerarCifraDeCesar C=new GerarCifraDeCesar();  
        String mensagem="abcdefg";        
        String mensagem2 = "ywzáéãê"; 
        
        C.cifrarMensagem(mensagem, 23);
        C.decifrarMens(mensagem2, 23);
     }   
}
________________________________________________________________________________
package projetocifradecesarpoo;
public class Alfabeto {
    static int length;
    char[] vetorAlfabeto = {'a','b','c','d','e','f', 'g','h','i','j','k','l'
            ,'m','n','o','p','q','r','s','t','u','v','x','y','w','z','á','é','ã'
            ,'ê','A','Á','Ã','É','B','C','D','E','F','G','H','I','J','L','M','N'
            ,'O','P','Q','R','S','T','U','V','X','Y','W','Z','?','!',' ','.'};
    
    int tamAlfa= vetorAlfabeto.length;   
}
________________________________________________________________________________
package projetocifradecesarpoo;
public class GerarCifraDeCesar extends Alfabeto{       
    private String mensagem;  
    
    void cifrarMensagem(String mensagem, int salto){   
        if(salto > tamAlfa) 
            System.out.println("Chave com Valor invalido!");
             
        else{
            char [] mensagemCifrar = mensagem.toCharArray();          
            for(int i=0; i< mensagemCifrar.length; i++){           
                int aux=0;           
                for(int s=0; s < tamAlfa ;s++){//percorre todo o vetor com os caracteres(alfabeto)
                    if(mensagemCifrar[i]==vetorAlfabeto[aux]){
                        if((aux+salto)>= tamAlfa)//caso os caracteres estoures o limite recomeção da posição
                            mensagemCifrar[i]=vetorAlfabeto[(aux+salto)- tamAlfa];                        
                        else
                            mensagemCifrar[i]=vetorAlfabeto[aux+salto];                             
                         break;
                    }   
                    aux++;
                }           
             }     
             String str = new String(mensagemCifrar);       
             System.out.println(str);            
        } 
    }   
    
    public void decifrarMens(String mensagem, int chave) {
       this.mensagem = mensagem;
       int res=tamAlfa-chave;
       System.out.println("\nDecifrando Mensagem!");
       cifrarMensagem(mensagem, res);
    }   
}    
    
