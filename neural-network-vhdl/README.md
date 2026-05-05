# Parametrizable VHDL Neural Network (MLP) for FPGA

Este repositório contém o código-fonte de uma arquitetura flexível e parametrizável para Redes Neurais do tipo **Multi-Layer Perceptron (MLP)**, desenvolvida em VHDL para aceleradores de hardware em FPGAs.

O projeto foi desenvolvido com foco em contornar a limitação de topologias estáticas comuns em implementações de IA em hardware. Através do uso de `generics` e instruções `generate` do VHDL, o sistema permite a geração procedural de diferentes arquiteturas de rede (camadas e neurônios) em tempo de síntese, sem a necessidade de reescrever o código RTL.


## Principais Características

- **Geração Procedural (Instanciação Dinâmica):** A topologia da rede (tamanho do input, número de camadas, neurônios por camada) é definida puramente por parâmetros genéricos.
- **Aritmética de Ponto Fixo (Q16.16):** Utiliza a biblioteca `ieee_proposed.fixed_pkg` para representar pesos e ativações de forma eficiente no hardware, mantendo alta precisão.
- **Treinamento Offline:** Acompanha um script em Python (PyTorch) para treinar o modelo, realizar a quantização dos pesos para o formato Q16.16 e gerar o array de constantes pronto para o VHDL.
- **Controle via FSM (Máquina de Estados):** Cada neurônio implementa uma FSM interna para multiplexar e reaproveitar os multiplicadores na operação de *Multiply-Accumulate* (MAC), otimizando recursos físicos.
- **Validação Bit-Perfect:** Resultados do hardware (simulados via ModelSim) batem perfeitamente com os resultados do modelo inferido em software.

## Estrutura

### Hardware (VHDL)

| `types.vhd` | Definição dos pacotes, tipos de dados e funções de conversão para o formato Q16.16 (`int: 16`, `frac: 16`). |
| `act_func.vhd` | Implementação das funções de ativação (Threshold para a camada de saída e ReLU para camadas ocultas). |
| `neuron.vhd` | Arquitetura individual do neurônio, com FSM responsável pelas operações MAC de todas as entradas e do bias. |
| `network.vhd` | Entidade principal que gera proceduralmente a rede conectando múltiplos `neuron.vhd` em cascata, com base no vetor de `generics`. |
| `network_top.vhd` | Wrapper *top-level* utilizado para fixar os parâmetros da rede visando a síntese no Quartus. |
| `network_tb*.vhd` | Testbenches para validação comportamental e de tempo da rede, com simulação de casos de teste como o problema XOR. |

# Software (Python)

| `weightTreiner.py` | Treina uma rede neural equivalente usando PyTorch, aplica quantização Q16.16 aos parâmetros (pesos e biases) e gera a constante `WEIGHTS_C` formatada para uso direto no VHDL. |

---

## Workflow

### 1. Treinamento e Quantização

Execute o script Python. Ele treinará o modelo (ex: Porta XOR) e iterará até garantir 100% de precisão após a quantização.

```bash
python weightTreiner.py
```

O output no terminal gerará as constantes `NEURONS_PER_LAYER_C` e `WEIGHTS_C`.

### 2. Parametrização do Hardware

Copie as constantes geradas pelo Python e cole no arquivo `network_top.vhd` (para síntese) ou `network_tb.vhd` (para simulação).

### 3. Simulação

Compile os arquivos VHDL na ordem correta (iniciando por `types.vhd`) em uma ferramenta como o ModelSim. Execute o `network_tb_sim.vhd` para garantir que as saídas do RTL correspondem às do PyTorch.

### 4. Síntese

Utilize o Intel Quartus Prime (ou similar) para sintetizar o projeto a partir do arquivo `network_top.vhd`.