    Eu como Professor
    Quero preencher os dados do questionário sobre a minha turma
    A fim de submeter dados de avaliação da minha turma

## 📝 Table of Contents
- [Escopo](#escopo)
- [Developers](#developers)
- [Issues](#issues)
- [Responsabilidades](#responsabilidades)

## Escopo ✅ <a name = "escopo" ></a>
    Desenvolver formulário que permite avaliar qualidade de ensino de determinada turma como docente (professor)


## Developers 💻 <a name = "developers" ></a>

- Gustavo Pereira Chaves - Matrícula: 19/0014113 - Product Owner
- David Gonçalves Mendes - 19/0056967 - Scrum Master
- Matheus Braga Tourinho - 19/0018046

## Issues 📝 <a name = "issues" ></a>
 <h3>Issue 1: Criar Model Survey</h3>
 
 Model para armazenar questionário
  - Campos:
     - name (string)
     - description (text)
     - semester (string)

     **has_many survey_questions**
     
     **has_many survey_answers**

 <h3>Issue 2: Criar Model SurveyQuestion</h3>
 Model para armazenar questões de um questionário
 
  - Campos:
    - type (string)
      - Escala
      - Caixa de selecao
      - Texto
    - question (text)
    - optional (boolean)

  **belongs_to survey**
  
  **has_many answers**
  
  <h3>Issue 3: Criar Model Discipline</h3>
  Model para armazenar turmas de um professor
  
  - Já implementada na model Cclass

  <h3>Issue 4: Criar Model Teacher</h3>
  Model para armazenar professor
  
  - Já implementada na model Member

  <h3>Issue 5: Criar Model Answer</h3>
  Model para armazenar respostas as perguntas
  
  - Campos: 
    - content (text)

  **belongs_to SurveyQuestion**
  
  **belongs_to SurverAnswer**
  
  **has_many SelectedOptions**
  
  <h3>Issue 6: Criar Model Option</h3>
  Model para armazenar questões do tipo caixa de seleção
  
  - Campo:
    - option (text)

    **belongs_to question**
    
    **has_many selected_options**
    
    <h3>Issue 7: Criar Model SurveyAnswer</h3>
    Model para armazenar respostas de um questionário para determinada turma por um professor
    
    **belongs_to survey**
    
    **belongs_to teacher**
    
    **belongs_to discipline**
    
    **has_many answers**
    
    <h3>Issue 8: Criar Model SelectedOption</h3>
    Criar model para as opções selecionadas no caso de a pergunta ser campo de seleção (várias opções)

    - Campos: 
     - custom_option (string)

    **belongs_to option (pode ser nil se custom_option não for nill)**
    
    **belongs_to answer**
    
    <h3>Issue 9: Criar Controller para Surveys, SurveyQuestions e Options</h3>
    
    Controller de Survey: Método show
    Demais controllers: Método index
    
    <h3>Issue 10: Controller SurveyAnswers</h3>
    
    - Método create
      - Criar as respostas
        - Criar as selected_options caso o tipo da questão seja de seleção

    <h3>Issue 11: Testes Rspec Models</h3>
     - Criar testes Rspec com 1 happy path e 1 sad path para todas as models

    <h3>Issue 12: Testes Rspec Controller</h3>
    Criar os testes RSpec para os métodos das controlers:
    
    - [ ] Surveys
    - [ ] SurveyQuestions
    - [ ] Options
    - [ ] SurveyAnswers

    <h3>Issue 13: Criação da View para preenchimento de Questionário</h3>
    
     Referência: https://docs.google.com/forms/d/e/1FAIpQLSeOxlp8IRafYHTFRuCRP27LzxzxWCD0bjahvDaMTwFWgwdFig/viewform

      View com os campos:
       - Select com as turmas do professor
       - Questões do tipo escala
       - Questões do tipo caixa de seleção
       - Campo de Sugestão
       - Botão para enviar respostas

      Obs: Apresentar mensagens de erro caso algo seja preenchido incorretamente/não preenchido.

## Responsabilidades ☝️ <a name = "responsabilidades" ></a>

    Gustavo - Issues: 1, 2, 5, 7, 11
    Matheus - Issues: 6, 8, 11, 13
    David - Issues: 9, 10, 12, 13
 



