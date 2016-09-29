Banco de Dados

Foi criado o servidor online para utilização do banco de dados MySQL na base de dados db4free ([db4free.net](db4free.net)).

Neste banco de dados, foram criadas as tabelas de acordo com o dicionário de dados disponível no link abaixo:

[Dicionário de Dados](https://docs.google.com/spreadsheets/d/1jAC00l-tS4M5OZiGwjJ2_G_loXDT37YZGH52boQe-Ho/edit#gid=0)

O banco de dados é aberto a todos que possuam os dados de login (abaixo), desta forma, faz-se necessário o cuidado de quem for realizar alguma alteração na estrutura do mesmo:

Usuário: chavesufba
Senha: chavesufba


Segue abaixo um exemplo em JAVA de como efetuar o acesso ao banco de dados:

import java.awt.HeadlessException;
import java.sql.*;     
import javax.swing.JOptionPane;  

/**
 * @author Guilherme Araujo
 */
public class ConexaoBanco {

    public Connection conexao;
    
    public ConexaoBanco () throws ClassNotFoundException, SQLException{
        
        try{   
            String nomeDriver = "org.gjt.mm.mysql.Driver";     
            Class.forName(nomeDriver);     
			
	    String nomeServidor = "db4free.net:3306/chavesufba";         
            String url = "jdbc:mysql://" + nomeServidor;    
            String usuarioBanco = "chavesufba";     
            String senha = "chavesufba"; 
			
            conexao = DriverManager.getConnection(url, usuarioBanco, senha);         
        }
        catch (ClassNotFoundException | SQLException | HeadlessException e){
            JOptionPane.showMessageDialog(null,"Deu erro na conexão!! " + e.getMessage(), "Erro", JOptionPane.ERROR_MESSAGE); 
        }
        catch (Exception e){
            JOptionPane.showMessageDialog(null,"Deu erro na classe conexão!! " + e.getMessage(), "Erro", JOptionPane.ERROR_MESSAGE); 
        }
    }   
}