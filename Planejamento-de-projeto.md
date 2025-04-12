## Backlog
Backlog: Histórias 
Historia 1.1 
Como médico, eu quero acessar a área de pacientes para cadastrar dados dos pacientes 
- Dado que o paciente não esteja cadastrado
- Quando cadastrar o paciente no sistema
- Então exibir na tela paciente cadastrado

História 1.1:
Como médico, eu quero acessar a área de pacientes para realizar upload de exames 
- Dado que o paciente esteja cadastrado no sistema 
- Quando realizar o upload dos exames no sistema
- Então será exibida a prévia do exame 

História 1.3
Como médico, eu quero acessar a área de pacientes para visualizar a análise dos exames do paciente 
- Dado que exista um paciente com exames analisados
- Quando clicar em “Análise do exame”
- Então exibir na tela análise dos exames 

História 1.4 
Como médico, eu quero acessar a área de pacientes para visualizar as marcações nos exames de imagens 
-Dado que existam exames de imagem analisados
- Quando clicar em “Ver marcações”
- Então mostrar na tela as imagens com as marcações feitas pelo sistema
 
História 1.5
Como médico, eu quero acessar a área de pacientes para gerar o laudo 
- Dado que existam marcações nas imagens e análise dos exames 
- Quando clicar em “Gerar laudo”
- Então exibir laudo na tela e salvar no histórico do paciente


## Histórias
![image](https://github.com/user-attachments/assets/b85e8935-d3df-4025-bc91-9323dcd98a39)

## Classificação  
Caso de uso | Tipo de interação | Regras de negocio | Entidade | Tipos de manipulação | Total PNAs
-- | -- | -- | -- | -- | --
UC-01 - Buscar paciente | 3 | 1 | 2 | 1 | 7
UC-02 - Cadastrar paciente | 3 | 2 | 2 | 2 | 9
UC-03 - Fazer Upload dos exames | 3 | 3 | 2 | 2 | 10
UC-04 - Visualizar marcações nas imagens | 3 | 3 | 2 | 3 | 11
UC-05 - Visualizar Resultados | 3 | 3 | 2 | 1 | 9
UC-06 - Gerar laudo | 3 | 3 | 3 | 2 | 11  
## Cálculo PUCs
Item | Valor | Unidade
-- | -- | -- 
PA | 57 |  
PUC | 28,5 |  
DA | 18 |  
coeficiente de complexidade | 1 |  
Produtividade média | 20 | horas/PUC 
Jornada/dia | 8 | horas
Valor hora | 70 |  reais/hora
Equipe | 3 | pessoas 
esforço | 570 | horas
prazo | 23,75 | 24 dias
custo | 39.900,00 | reais


## Descrição  
Caso de uso | Tipo de interação | Regras de negocio | Entidade | Tipos de manipulação
-- | -- | -- | -- | --
UC01 | Seria complexa pois o medico estaria interagindo com a interface | A única regra disponível é o médico estar autenticado | As entidades envolvidas são médico e paciente portanto média | Só para a visualização de dados então manipulação de complexidade baixa
UC02 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deve estar autenticado no sistema.  R2: O paciente não deve existir na base de dados.  2 regras portanto complexidade média | As entidades envolvidas são médico e paciente portanto média | Criação de um novo cadastro no sistema, então complexidade média
UC03 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deve estar autenticado no sistema.  R2: O paciente deve existir na base de dados.  R3: O médico deve ter as imagens dos exames, 3 regras portanto complexidade complexa. | As entidades envolvidas são paciente e exame portanto complexa | Criação de um novo objeto exame no sistema, complexidade média
UC04 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deverá estar autenticado no sistema.  R2: O exame do paciente já deve ter sido processado pela rede neural. R3: O paciente deve estar cadastrado no sistema, complexidade alta | As entidades envolvidas são exame e paciente portanto média | Criação de marcações nas imagens do exame, complexidade alta
UC05 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deverá estar autenticado no sistema.  R2: O exame do paciente já deve ter sido processado pela rede neural. R3: O paciente deve estar cadastrado no sistema complexidade alta | As entidades envolvidas são exame e paciente portanto média | Visualização dos resultados do exame, complexidade baixa
UC06 | Seria complexa pois o medico estaria interagindo com a interface | R1: O médico deverá estar autenticado no sistema.  R2: O exame do paciente já deve ter sido processado pela rede neural. R3: O paciente deve estar cadastrado no sistema complexidade alta | As entidades envolvidas são exame, paciente e relatório portanto complexa | Criação de um novo relatório, complexidade média



## Identificação de riscos  
ID | Descrição | Fonte | Probabilidade | Impacto | Importância
-- | -- | -- | -- | -- | --
RISK1 | Não aderencia dos médicos a interface | Pessoa - Mercado | Média | Alto | **Alta**
RISK6 | Estourar o orçamento devido a estimativa   incorreta dos custos de infraestrutura | Projeto - Orçamento | Baixa | Médio | Baixa
RISK7 | Atrasar entregas por falta de infraestrutura   para o desenvolvimento | Tecnologia - Hardware | Média | Baixo | Baixa
RISK2 | Atrasos na entrega devido a equipe não ser   suficiente | Pessoa - Equipe | Média | Baixo | Baixa
RISK4 | Retrabalho devido a falta de experiência da   equipe SCRUM e ESOS | Projeto - Processo | Média | Baixo | Baixa
RISK3 | Falta de revisão nas entregas   intermediárias por falta de disponibilidade do cliente | Pessoa - Cliente | Média | Média | **Média**
RISK5 | Retrabalho devido a falta de experiência da   equipe Electron e Tailwind | Projeto - Processo | Média | Médio | **Média**
RISK8 | Retrabalho por falta de experiência da   equipe na integração da rede neural com as ferramentas da IU | Tecnologia - Experiência com tecnologia | Alta | Baixo | **Média**
RISK9 | A rede neural pode errar no resultado do   processamento das imagens | Tecnologia - Software | Baixa | Alto | **Média**


## Plano de mitigação 
ID | Descrição | Plano de   mitigação | Plano de   contingência
-- | -- | -- | --
RISK1 | Não aderencia dos médicos a interface | Feedbacks constantes do cliente na etapa de desenvolvimento | Melhorar estratégias de marketing
RISK3 | Falta de revisão nas entregas   intermediárias por falta de disponibilidade do cliente | N/A |   N/A
RISK5 | Retrabalho devido a falta de experiência da   equipe Electron e Tailwind | Capacitação da equipe com checkpoint semanal de   avanços |   N/A
RISK8 | Retrabalho por falta de experiência da   equipe na integração da rede neural com as ferramentas da IU | Capacitação da equipe com checkpoint   semanal de avanços |   N/A
RISK9 | A rede neural pode errar no resultado do   processamento das imagens | N/A |   N/A

## Cronograma
![image](https://github.com/user-attachments/assets/29615cbe-f864-4c66-b608-84793afdba8f)
## Kanban
![image](https://github.com/user-attachments/assets/c4f430c6-5eff-49f4-8be1-275bc0c3d001)

