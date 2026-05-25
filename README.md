# Colônia Aurora Siger

Este projeto representa um sistema inteligente desenvolvido em Python para auxiliar no funcionamento da colônia Aurora Siger em Marte.
O sistema organiza dados da colônia, analisa o consumo de energia, toma decisões automáticas e realiza previsões simples de geração energética utilizando regressão linear.

# Funcionalidades

- Organização de dados utilizando listas e dicionários;
- Estrutura hierárquica dos sistemas da colônia;
- Análise de geração e consumo de energia;
- Regras automáticas de decisão;
- Priorização de sistemas essenciais;
- Previsão de energia eólica baseada na velocidade do vento.

# Funcionamento do Sistema
O sistema recebe informações sobre:

- Energia solar;
- Energia eólica;
- Reserva energética;
- Consumo dos módulos;
- Condições climáticas.

A partir desses dados, o sistema analisa a situação energética da colônia e gera respostas automáticas.

# Exemplo de Entrada

```python
geracao = 40
consumo = 70
```

# Exemplo de Saída

```python
ALERTA: consumo maior que geração
```

# Objetivo do Projeto
O objetivo do projeto é aplicar conceitos de programação, estruturas de dados e modelagem matemática no desenvolvimento de um sistema integrado capaz de melhorar o gerenciamento energético da colônia Aurora Siger.
