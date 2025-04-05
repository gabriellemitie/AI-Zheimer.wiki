## Classificação  
Caso de uso | Tipo de interação | Regras de negocio | Entidade | Tipos de manipulação | Total PNAs
-- | -- | -- | -- | -- | --
UC-01 - Buscar paciente | 3 | 1 | 2 | 1 | 7
UC-02 - Cadastrar paciente | 3 | 2 | 2 | 2 | 9
UC-03 - Fazer Upload dos exames | 3 | 3 | 2 | 2 | 10
UC-04 - Visualizar marcações nas imagens | 3 | 3 | 2 | 3 | 11
UC-05 - Visualizar Resultados | 3 | 3 | 2 | 1 | 9
UC-06 - Gerar laudo | 3 | 3 | 3 | 2 | 11  

## Descrição  
Caso de uso | Tipo de interação | Regras de negocio | Entidade | Tipos de manipulação
-- | -- | -- | -- | --
UC01 | Seria complexa pois o medico estaria interagindo com a interface | A única regra disponível é o médico estar autenticado | As entidades envolvidas são médico e paciente portanto média | Só para a visualização de dados então manipulação de complexidade baixa
UC02 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deve estar autenticado no sistema.  R2: O paciente não deve existir na base de dados.  2 regras portanto complexidade média | As entidades envolvidas são médico e paciente portanto média | Criação de um novo cadastro no sistema, então complexidade média
UC03 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deve estar autenticado no sistema.  R2: O paciente deve existir na base de dados.  R3: O médico deve ter as imagens dos exames, 3 regras portanto complexidade complexa. | As entidades envolvidas são paciente e exame portanto complexa | Criação de um novo objeto exame no sistema, complexidade média
UC04 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deverá estar autenticado no sistema.  R2: O exame do paciente já deve ter sido processado pela rede neural. R3: O paciente deve estar cadastrado no sistema, complexidade alta | As entidades envolvidas são exame e paciente portanto média | Criação de marcações nas imagens do exame, complexidade alta
UC05 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deverá estar autenticado no sistema.  R2: O exame do paciente já deve ter sido processado pela rede neural. R3: O paciente deve estar cadastrado no sistema complexidade alta | As entidades envolvidas são exame e paciente portanto média | Visualização dos resultados do exame, complexidade baixa
UC06 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deverá estar autenticado no sistema.  R2: O exame do paciente já deve ter sido processado pela rede neural. R3: O paciente deve estar cadastrado no sistema complexidade alta | As entidades envolvidas são exame, paciente e relatório portanto complexa | Criação de um novo relatório, complexidade média

## Cálculo PUCs
PA | 57 |  
-- | -- | --
PUC | 28,5 |  
DA | 18 |  
coeficiente de complexidade | 1 |  
PUC | 20 |  
Jornada/dia | 8 |  
Valor hora | 70 |  
Equipe | 3 |  
esforço | 570 | horas
prazo | 23,75 | 24 dias
custo | R$ 39.900,00 | reais


