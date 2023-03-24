| *Número do requisito*  | *Descrição* | *Classificação* | *Dependências* | *Esforço* | *Relevância* | *Risco* |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | Criação do sistema com <br />linguagens de programação.  | RNF | Nenhuma  | Alto  | Alta | Baixo  |
| 2  | Interface para criação de <br />conta de usuários no site.  | RF  | 1, 3  | Médio | Alta | Baixo  |
| 3  | Banco para armazenar <br />tais contas.  | RNF  | 1 | Médio | Alta  | Alto  |
| 4  | Cadastro de hotéis <br />parceiros no site.  | RF | 1  | Médio  | Alta  | Baixo  |
| 5  | Consultas de hotéis <br />pelos usuários.  | RF | 1, 2, 4 | Médio  | Alta | Baixo |
| 6  | Informações sobre o <br />hotel (quartos, local, valores, etc).  | RF  | 4 | Médio  | Alta  | Alto  |
| 7  | Sistema para controlar a ocupação <br />de quartos dos hotéis (reservados ou disponíveis).  | RF | 4, 6 | Alto  | Alta  | Alto  |
| 8  | Alterações de valores, conforme os requerimentos dos hotéis, <br />como por exemplo, valores para altas e baixas temporadas.  | RF  | 4  | Médio  | Alta  | Médio  |
| 9  | Sistema aceita a forma <br />e efetua o pagamento do cliente.  | RF  | 3, 7  | Médio  | Alta | Alto  |
| 10  | Sistema confirma o pagamento <br />e retorna o comprovante.  | RF | 9  | Médio  | Alta  | Médio |
| 11 | Sistema retorna para <br />o hotel a reserva. | RF | 10  | Médio  | Alta  | Médio  |
| 12  | Após efetuado o pagamento, o sistema <br />libera a opção de cancelamento/reagendamento.  | RF  | 10  | Médio  | Alta | Baixo |
| 13  | Se ocorrer problemas, o cliente pode recorrer à <br />uma central de ajuda, com disponibilidade diária. | RF  | Nenhuma | Alto | Alta | Baixo |
| 14  | O sistema oferece segurança, uma vez que armazena informações <br />confidenciais dos usuários, como senhas, informações de cartões, etc.  | RNF  | Nenhuma  | Alto  | Alta | Alto  |
| 15  | O sistema oferece confiabilidade, <br />com backups e recuperação de dados.  | RNF  | Nenhuma  | Médio  | Alta  | Médio  |
| 16  | O sistema oferece eficiência, <br />com respostas rápidas do servidor.  | RNF  | Nenhuma  | Alto | Alta  | Médio  |