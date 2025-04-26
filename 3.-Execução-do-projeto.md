# ESOS - Fase de modelagem  

## As Is
![image](https://github.com/user-attachments/assets/d1ea1eac-ea0c-4d6c-9cd6-94fb961e0ead)
![image](https://github.com/user-attachments/assets/a2c50e03-f350-4c73-8fad-c71cce047121)
## To be
![image](https://github.com/user-attachments/assets/1d6d5045-0c54-4974-9aee-df64bfe9102c)  

## Detalhamento das tarefas de processo  
![image](https://github.com/user-attachments/assets/bdfe55ba-72c5-46af-846e-70418c5437ff)  

![image](https://github.com/user-attachments/assets/37bbca32-c3f9-4a5c-8202-77a86ad621e2)  

![image](https://github.com/user-attachments/assets/51b5b960-efbf-46f4-b133-5a5458b89f97)

## Diagrama de Casos de Uso  
![image](https://github.com/user-attachments/assets/3c94e856-ed85-4a32-b903-48ba9d206c43)  
![image](https://github.com/user-attachments/assets/6135e8ae-be8d-4a46-93b5-952a9a028a78)  
![image](https://github.com/user-attachments/assets/07a54166-4cbf-4576-a123-3bc46df3960e)  
![image](https://github.com/user-attachments/assets/1bd31f12-77fe-4ca6-9bcb-94c8a46ed8a2)  
![image](https://github.com/user-attachments/assets/78f94f17-27cf-4c42-a866-d74d2b9134c3)  
![image](https://github.com/user-attachments/assets/68913da4-4179-4013-ac2c-390a8483f2ff)  
![image](https://github.com/user-attachments/assets/9541769b-8785-4df2-bdda-87e6f83763bd)  
![image](https://github.com/user-attachments/assets/46988226-c54a-452f-9d0f-491b7f3c4ae3)  
![image](https://github.com/user-attachments/assets/f169092d-a35b-40c9-83d2-12df35255aef)  

## Especificação de Regras de Negócio
RN01 – A busca pelo paciente será realizada somente por médicos autenticados no sistema  
RN02 – O cadastro do paciente será realizado somente por médicos autenticados no sistema  
RN03 – O cadastro do paciente será realizado somente se o paciente não existir na base de dados  
RN04 – O upload de exames na plataforma será realizado somente por médicos autenticados no sistema  
RN05 – A visualização das marcações será realizada somente por médicos autenticados no sistema  
RN06 – A visualização será realizada somente após o processamento do exame do paciente pela rede neural  
RN07 – A visualização de resultados será realizada somente por médicos autenticados no sistema e o exame deverá   ter passado pelo processamento e estar com as marcações necessárias  
RN08 – Para gerar o laudo o médico deverá estar autenticado no sistema   

## Especificação de Requisitos não funcionais  
RNF01 - O sistema deve garantir a autenticação e autorização para acesso as funcionalidades  
RNF02 - O sistema deve criptografar os dados sensíveis do paciente ao armazenar  
RNF03 - Os acessos e ações devem ser registrados por meio de logs  
RNF04 - o sistema deve ter interface intuitiva  
RNF05 - O sistema deve estar disponível 24/7  
RFN06 - O sistema deve ser capaz de analisar múltiplos exames ao mesmo tempo  
RNF07 -  O sistema deve permitir atualizações sem comprometer a disponibilidade    
RNF08 - O processamento de cada exame não pode demorar mais de 5 minutos  
RNF09 - O sistema deve estar em conformidade com a LGPD   

## IC's - Itens de configuração de projeto  


  | Justificativa | Nomeclatura
-- | -- | --
Modelo TO BE | Documentar como será o modelo, incluindo as tarefas que deverão ser atendidas pelo projeto e os casos de uso que compõem o conteúdo do projeto | AIZHEIMER_ModelagemProcessosNegocio_V1.0
Detalhamento de tarefas do processo de negócio TO BE
Diagrama de casos de uso
Documento de riscos | Detalhamento dos riscos para monitoramento e classificação, além dos planos contingência e mitigação para riscos de alta importância. |  
Backlog | Documentar história do usuário |  
Canvas | Detalhar informações iniciais do projeto |  
Especificação Requisitos Não Funcionais | Documentar requisitos de segurança, desempenho, usabilidade, manutenção e disponibilidade |  

 




