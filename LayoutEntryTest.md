Este teste foi feito para a matéria de Testes de Software da Universidade de Brasília. O método escolhido para testar foi o ParseMethodCalls da classe [LayoutEntry](https://github.com/giovannabbottino/jabref/blob/update-layoutEntryTest/src/main/java/org/jabref/logic/layout/LayoutEntry.java). Esse método já havia sido testado com a função testParseMethodCalls() na classe [LayoutEntryTest](https://github.com/giovannabbottino/jabref/blob/update-layoutEntryTest/src/test/java/org/jabref/logic/layout/LayoutEntryTest.java). No entanto, os testes não estavam completos por isso foram adicionados novos casos. 

Segue a seguir a tabela de Cobertura de múltiplas condições.

| D  | Condição                               | Situação para True     | Situação para False      |
|----|----------------------------------------|------------------------|--------------------------|
| 1  |  Character.isJavaIdentifierStart(c[i]) | O primeiro caractere ser letra, numero, símbolo monetário, ou um caractere de pontuação de conexão (como '_').                    | Todas as outras          |
| 2  |  c[i] == '('                           | Vai pular o carácter   | c[i] != '('              |
| 2  |  i < c.length                          | Vai pular o carácter   | i = c.length             |
| 3  |  i < c.length                          | i < c.length           | Abertura de '(' invalida |
| 4  |  c[i] == '"'                           | c[i] == '"'            | Procura por '(' ou ')'   |
| 5  |  c[i] == '\\'                          | escaped = !escaped     | Depende do caractere     |
| 5  |  c[i] == '('                           | bracelevel++           | Depende do caractere     |
| 5  |  c[i] == ')'                           | bracelevel--           | escaped = false          |
| 6  |  c[i] == '('                           | bracelevel++           | c[i] != ')'              |
| 6  |  c[i] == ')'                           | bracelevel--           | c[i] != ')'              |

A seguir os casos de teste

|Test Case| Input                               | Expected Output                                                      |
|---------|-------------------------------------|----------------------------------------------------------------------|
| 1       | calls = ""                          | result.size() = 0                                                    | 
| 2       | calls = "6"                         | result.size() = 0                                                    | 
| 3       | calls = "_"                         | result.size() = 1 e result = \[\["_"\]\]                                 | 
| 4       | calls = "(" ou "()" ou "((("        | result.size() = 0                                                    |
| 5       | calls = '("")' ou '(")'             | result.size() = 0                                                    |
| 6       | calls = '("\\")'                    | result.size() = 0                                                    |
| 7       | calls = "bla"                       | result.size() = 1 e result = [["bla"]]                               |
| 8       | calls = "bla,"                      | result.size() = 1 e result = [["bla"]]                               |
| 9       | calls = "_bla.bla.blub,"            | result.size() = 1 e result = [["_bla.bla.blub"]]                     |
| 10      | calls = "bla,foo"                   | result.size() = 2 e result = [["bla"], ["foo"]]                      |
| 11      | calls = 'bla("test"),foo("fark")'   | result.size() = 2 e result = [["bla", "test"], ["foo", "fark"]]      |
| 12      | calls = 'bla("test"),foo("fark")'   | result.size() = 2 e result = [["bla", "test"], ["foo", "fark"]]      |
  