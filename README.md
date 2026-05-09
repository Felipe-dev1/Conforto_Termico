# Conforto_Termico
# Sistema Baseado em Regras para Classificação de Conforto Térmico

## Descrição

Este projeto apresenta um sistema simples de Inteligência Artificial simbólica utilizando regras para classificar condições de conforto térmico com base em valores de temperatura e umidade.

O objetivo principal é demonstrar como sistemas baseados em regras funcionam e compará-los com abordagens de Machine Learning.

---

# Objetivos do Projeto

* Implementar um sistema especialista simples.
* Aplicar regras lógicas para tomada de decisão.
* Classificar condições ambientais.
* Demonstrar conceitos de IA simbólica.
* Explorar vantagens e limitações de sistemas baseados em regras.

---

# Tecnologias Utilizadas

* Python 3
* Pandas
* Dataclasses
* Jupyter Notebook

---

# Estrutura do Projeto

```bash
.
├── Ia_aula3.ipynb
└── README.md
```

---

# Funcionamento do Sistema

O sistema analisa:

* Temperatura
* Umidade

Com base nesses valores, ele aplica regras condicionais previamente definidas para determinar o nível de conforto térmico.

---

# Regras Utilizadas

## Primeira Versão

| Condição             | Classificação |
| -------------------- | ------------- |
| Temperatura < 10°C   | Muito Frio    |
| Temperatura > 35°C   | Muito Quente  |
| Umidade < 30%        | Muito Seco    |
| Umidade > 80%        | Muito Úmido   |
| Região intermediária | Confortável   |

---

## Versão Aprimorada

O sistema foi refinado utilizando uma interpretação mais detalhada da zona de conforto térmico.

### Classificações

| Faixa              | Resultado                      |
| ------------------ | ------------------------------ |
| Temperatura ≤ 5°C  | Muito Frio                     |
| Temperatura ≥ 35°C | Muito Quente                   |
| Umidade ≤ 30%      | Muito Seco                     |
| Umidade ≥ 80%      | Muito Úmido                    |
| 10°C a 20°C        | Precisa de Sol para Conforto   |
| 20°C a 25°C        | Confortável                    |
| 30°C a 35°C        | Precisa de Vento para Conforto |

---

# Exemplo de Dataset

```python
data = pd.DataFrame({
    'temperatura': [3, 15, 23, 29, 38, 25],
    'umidade': [50, 50, 50, 50, 60, 85]
})
```

---

# Exemplo de Resultado

| Temperatura | Umidade | Classificação                |
| ----------- | ------- | ---------------------------- |
| 3           | 50      | Muito Frio                   |
| 15          | 50      | Precisa de Sol para Conforto |
| 23          | 50      | Confortável                  |
| 29          | 50      | Confortável                  |
| 38          | 60      | Muito Quente                 |
| 25          | 85      | Muito Úmido                  |

---

# Conceitos Demonstrados

## IA Simbólica

A IA simbólica utiliza regras explícitas criadas por humanos para representar conhecimento e tomar decisões.

Exemplo:

```python
if temperatura > 35:
    return 'Muito Quente'
```

---

# Vantagens do Sistema

* Fácil de entender
* Transparente
* Baixo custo computacional
* Simples de implementar
* Ótimo para sistemas pequenos e controlados

---

# Limitações

* Não aprende automaticamente
* Difícil de escalar
* Manutenção complexa em sistemas grandes
* Dependência total das regras criadas manualmente

---

# Comparação com Machine Learning

| Sistema Baseado em Regras    | Machine Learning                 |
| ---------------------------- | -------------------------------- |
| Regras definidas manualmente | Aprende com dados                |
| Transparente                 | Pode ser menos interpretável     |
| Fácil de explicar            | Pode exigir treinamento complexo |
| Não aprende sozinho          | Aprende padrões automaticamente  |

---

# Como Executar

## 1. Instalar Dependências

```bash
pip install pandas
```

## 2. Executar o Notebook

Abra o arquivo:

```bash
Ia_aula3.ipynb
```

Utilize:

* Jupyter Notebook
* VS Code
* Google Colab

---

# Aplicações Reais

Esse tipo de sistema pode ser utilizado em:

* Automação residencial
* Controle climático
* Sistemas HVAC
* Agricultura inteligente
* Monitoramento ambiental
* Sistemas industriais

---

# Autor

Projeto desenvolvido para estudo de Inteligência Artificial e Sistemas Baseados em Regras.
