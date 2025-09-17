# Problema-do-Barbeiro-no-FREERTOS
# Projeto: Sistema de Barbearia com Prioridade VIP em FreeRTOS

Este projeto é uma implementação em FreeRTOS de uma variação do clássico "Problema do Barbeiro Dorminhoco", com a adição de clientes VIP que possuem prioridade sobre clientes regulares. O sistema foi desenvolvido para o Raspberry Pi Pico, utilizando mecanismos de sincronização e comunicação entre tarefas para garantir o funcionamento correto em um ambiente de tempo real.

## Descrição do Problema

O problema original, proposto por Edsger Dijkstra, envolve um barbeiro que atende clientes em uma barbearia com capacidade limitada de espera. Quando não há clientes, o barbeiro dorme. Quando um cliente chega e a barbearia está cheia, ele vai embora. Nesta variação, introduzimos clientes VIP que têm prioridade de atendimento, mas com um limite para evitar que clientes regulares sofram de starvation (inanição).

## Funcionalidades Implementadas

- **Duas filas de espera**: Uma para clientes normais (com 3 cadeiras) e outra exclusiva para clientes VIP (com 1 cadeira)
- **Sistema de prioridades**: Clientes VIP são atendidos primeiro, mas com limite de atendimentos consecutivos
- **Geração de clientes**: Através de botões físicos conectados ao GPIO do Raspberry Pi Pico
- **Estatísticas**: Coleta de dados sobre tempo de espera e clientes atendidos/não atendidos
- **Mecanismos de sincronização**: Uso de semáforos, mutexes e notificações entre tarefas

## Estrutura do Código

O sistema é composto por várias tarefas (threads) que executam concorrentemente:

1. **Tarefa do Barbeiro (vTaskBarbeiro)**: Responsável por atender clientes de ambas as filas, respeitando as prioridades e limites de VIPs consecutivos.

2. **Tarefas de Clientes (vTaskCliente)**: Criadas dinamicamente para cada cliente que chega à barbearia. Cada cliente verifica se há espaço disponível na fila correspondente e age de acordo.

3. **Callbacks de Botões (ButtonCallbackGeradorClienteNormal/VIP)**: Funções chamadas quando os botões são pressionados, responsáveis por criar novos clientes.

## Políticas de Atendimento

- Clientes VIP têm prioridade, mas são limitados a 1 atendimento consecutivo antes de atender um cliente normal
- Clientes normais são atendidos após o limite de VIPs consecutivos ser atingido
- Se não houver espaço disponível na fila correspondente, o cliente vai embora
- Clientes aguardam até 30 segundos para serem atendidos antes de desistir

## Mecanismos de Sincronização

- **Mutex (mutex)**: Protege o acesso às variáveis globais compartilhadas
- **Semáforos binários (sem_atendimento)**: Usados para sinalizar quando um cliente foi atendido
- **Notificações de tarefa**: Utilizadas para acordar o barbeiro quando um cliente chega
- **Filas (fila_normais, fila_vips)**: Armazenam os ponteiros para os clientes aguardando atendimento

## Estatísticas Coletadas

O sistema coleta diversas métricas para análise de desempenho:
- Tempo total de espera para clientes VIP e normais
- Número de clientes atendidos e não atendidos por categoria
- Contagem geral de clientes atendidos

## Compilação e Execução

O código é compilado para o Raspberry Pi Pico usando o SDK do Pico e FreeRTOS. Dois botões devem ser conectados:
- GPIO 0: Gera clientes normais
- GPIO 1: Gera clientes VIP
- GPIO 4: Mostra as Estatisticas

A saída do sistema é visualizada através da interface serial, mostrando o estado do barbeiro, a chegada e saída de clientes, e as estatísticas de atendimento.

Este projeto tem como objetivo demonstrar conceitos importantes de sistemas concorrentes e de tempo real, incluindo sincronização, comunicação entre tarefas, gestão de recursos compartilhados e prevenção de condições de corrida.
