# 📃 Lista-de-comandos
| Oque faz | Comando |
| :--- | :--- |
| **Construindo a Estrutura** | CREATE TABLE alunos ( matricula INT, nome VARCHAR(50),  cpf VARCHAR(11) ); |
| **Inserindo Dados** | INSERT INTO alunos ( matricula, nome, cpf ) VALUES (1, 'Rafaela Souza', '12345678900' ); |
| **Consultar TODOS os dados** | SELECT * FROM alunos; |
| **Consultar oque deseja dos dados** | SELECT nome FROM alunos WHERE matricula = 1; |
| **Corrigindo Erros** | UPDATE alunos SET responsavel = 'Regina Souza' WHERE matricula = 4; |
| **Nunca Usar sem o ``WHERE``** | UPDATE alunos SET responsavel = 'Regina Souza'; |
| **Remove Dados** | DELETE FROM alunos WHERE matricula = 1; |
