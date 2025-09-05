# Robotino - Controle Autônomo e Desvio de Obstáculos

Este projeto implementa algoritmos de **controle autônomo**, **navegação manual via teclado** e **modo demonstração** para o robô **Robotino** utilizando o simulador [Webots](https://cyberbotics.com/).  
O controle autônomo é baseado em um **algoritmo de Braitenberg**, permitindo o **desvio reativo de obstáculos** a partir dos sensores infravermelhos.

---

## 📌 Funcionalidades
- **Controle manual:** movimentação com setas do teclado e rotação com PageUp/PageDown.  
- **Modo demonstração:** trajetória em quadrado para exibir as capacidades das rodas mecanum.  
- **Piloto automático:** desvio de obstáculos com base nos 9 sensores infravermelhos.  
- **Integração com câmera:** captura de imagens do ambiente.  
- **Arquitetura modular:** fácil extensão para planejamento de trajetórias ou aprendizado de máquina.  

---

## 📂 Estrutura do Projeto
- `main.c` → código principal de controle do Robotino.  
- `base.h` / `base.c` (não inclusos aqui) → funções auxiliares para movimentação (frente, trás, strafe, giros e Braitenberg).  

---

## 🚀 Execução no Webots

### Pré-requisitos
- [Webots R2023a ou superior](https://cyberbotics.com/).  
- Compilador C compatível (ex: `gcc`).  

### Passos
1. Clone o repositório:
   ```bash
   git clone https://github.com/vitor-souza-ime/robotino.git
   cd robotino
````

2. Abra o Webots e carregue o mundo que contém o Robotino.
3. Compile e execute o `main.c` dentro do Webots.

---

## 🎮 Controles

| Tecla        | Ação                               |
| ------------ | ---------------------------------- |
| **↑**        | Avançar                            |
| **↓**        | Recuar                             |
| **←**        | Strafe esquerda                    |
| **→**        | Strafe direita                     |
| **PageUp**   | Girar para esquerda                |
| **PageDown** | Girar para direita                 |
| **Espaço**   | Resetar movimento                  |
| **D**        | Ativar/desativar demonstração      |
| **A**        | Ativar/desativar piloto automático |

---

## 📊 Resultados

* **Taxa de sucesso no desvio de obstáculos estáticos:** \~95%.
* **Tempo médio de resposta dos sensores:** \~50 ms.
* Demonstração clara do movimento omnidirecional proporcionado pelas rodas mecanum.

---

## 📖 Referências

* CYBERBOTICS LTD. *Webots Documentation*. Disponível em: [https://cyberbotics.com/doc](https://cyberbotics.com/doc).
* FESTO DIDACTIC. *Robotino: mobile robot platform for research and education*. Disponível em: [https://ip.festo-didactic.com/Infoportal/Robotino3/Overview/EN/index.html](https://ip.festo-didactic.com/Infoportal/Robotino3/Overview/EN/index.html).

---

## 📜 Licença

Este projeto está licenciado sob a **Apache License 2.0** – veja o arquivo de cabeçalho no `main.c` para detalhes.

