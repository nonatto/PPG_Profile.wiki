# Regras da tela de cadastro de Curso

O campo "Departamento" deve ser o primeiro campo dessa tela. Não permitir continuar o cadastro sem a seleção do Departamento

## Departamento 
Radiobutton com duas opções: campo seletor a partir de dados existentes; botão para a criação de novo Departamento, que abre a tela de cadastro de Departamento e depois de salvar, retorna para a tela de cadastro de Curso
 testar:
- seleção de um valor existente
- valor default "Selecione", mas não é considerado um valor válido
- valores possíveis: dados obtidos da tabela Departamento.
- tratar situação de dados nulos na tabela de Departamento

## Nome
 testar:
- tamanho máximo do campo (maxlengh = tamanho do banco)
- preenchimento além do tamanho máximo (maxlengh = tamanho do banco)
- o não preenchimento do campo (em branco) (html 5.0 required)
- Verificar a unicidade do campo na hora de salvar

## Regras em banco de dados:
- unicidade de dados através da tupla lógica (Departamento.idDepartamento, Curso.idCurso)

[<< Voltar](https://github.com/nonatto/PPG_Profile/wiki)