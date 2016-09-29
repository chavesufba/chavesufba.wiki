### Banco de Dados

Foi criado o servidor online para utilização do banco de dados MySQL na base de dados db4free ([db4free.net](db4free.net)).

Neste banco de dados, foram criadas as tabelas de acordo com o [Dicionário de Dados](https://docs.google.com/spreadsheets/d/1jAC00l-tS4M5OZiGwjJ2_G_loXDT37YZGH52boQe-Ho/edit#gid=0), sendo que, no momento, ainda não foram criadas todas as tabelas contidas no documento.

O banco de dados é aberto a todos que possuam os dados de login (abaixo), desta forma, faz-se necessário o cuidado de quem for realizar alguma alteração na estrutura do mesmo:

Usuário: chavesufba
Senha: chavesufba


Segue abaixo um exemplo em JAVA de como efetuar o acesso ao banco de dados, onde temos que o acesso é feito através do caminho "db4free.net:3306/chavesufba", informando o usuário e senha descritos acima:
```
import java.awt.HeadlessException;
import java.sql.*;     
import javax.swing.JOptionPane;  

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
```
Segue abaixo um código de exemplo de acesso a uma tabela do banco de dados em JAVA, onde está sendo acessado o campo "MATRICULA" da tabela "ALUNO" e exibida a informação numa caixa de diálogo:
```
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.swing.JOptionPane;

public class teste {
    public static void main(String args[]) {
        ConexaoBanco conexao;
        Statement statement;
        ResultSet result;   
        
        try {
            conexao = new ConexaoBanco();
            statement = conexao.conexao.createStatement();            
            result = statement.executeQuery("select * from ALUNO");
            
            if (result.next()){
                String teste = result.getString("MATRICULA");
                JOptionPane.showMessageDialog(null, teste, "Deu certo!", JOptionPane.INFORMATION_MESSAGE);
            }
      
        } catch (SQLException ex) {
            Logger.getLogger(teste.class.getName()).log(Level.SEVERE, null, ex);
        } catch (ClassNotFoundException ex) {
            Logger.getLogger(teste.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
}
```

Lembrando que para o funcionamento dos códigos acima, é necessário adicionar ao projeto a biblioteca JDBC do MySQL.