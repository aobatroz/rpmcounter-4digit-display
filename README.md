# rpmcounter-4digit-display
Tacometer counter in Arduino nano and display 4 digits

# Tacômetro e Contador de Voltas para Torno Mecânico com Arduino Nano

Projeto de tacômetro digital e contador de voltas desenvolvido com Arduino Nano, sensor Hall e display LED de 7 segmentos de 4 dígitos. Ideal para monitoramento de velocidade em máquinas operatrizes (como tornos) e para contagem precisa de voltas no enrolamento de bobinas, fios e transformadores.

---

## Funcionalidades

O sistema possui duas funções principais selecionáveis via botão:

- **Modo F001 (Tacômetro / RPM):** Mede a velocidade de rotação do eito/árvore do torno em tempo real (converte RPS para RPM).
- **Modo F002 (Contador de Voltas):** Conta o número total de voltas acumuladas a partir do disparo do sensor Hall. Possui suporte a reset manual.

---

## Componentes Utilizados

- 1x Arduino Nano
- 1x Sensor Hall (detecção de pulso por ímã)
- 1x Display de 7 Segmentos (4 Dígitos, Anodo ou Catodo Comum)
- 2x Push Buttons (Chaves Tácteis)
- Resistores e Jumpers para conexões

---

## Mapeamento de Pinos

| Componente / Função | Pino no Arduino |
|---------------------|-----------------|
| Sensor Hall (Pulsos)| D2 (Interrupção)|
| Botão SET (Modo)    | A4              |
| Botão RESET         | A5              |
| Dígitos do Display  | A0, D3, D4, D5  |
| Segmentos Display   | D6 até D13      |

---

    sevseg.refreshDisplay();
}
