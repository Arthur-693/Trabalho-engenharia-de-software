# Padrão de Projeto: Proxy (Estrutural)

Trabalho da disciplina de **Engenharia de Software II** — Faculdades Senac.

---

## 📖 A História: O Bistrô do Chef Augusto

### 1. Personagem e Cenário
O Chef Augusto é dono de um pequeno bistrô muito famoso pela sua receita secreta. No início, o movimento era tranquilo e o próprio Augusto conseguia cuidar das panelas e ir até o salão conversar com cada cliente, tirar dúvidas sobre o cardápio e anotar os pedidos.

### 2. O Problema
Com o passar do tempo, o bistrô ganhou fama e filas enormes começaram a se formar na porta. O problema é que todos os clientes queriam falar diretamente com o Chef Augusto antes mesmo de consumir. Pessoas entravam na cozinha apenas para perguntar o horário de funcionamento, saber se havia mesa livre ou tirar dúvidas sobre ingredientes. O trabalho real do Chef (cozinhar) começou a parar por causa de demandas simples e repetitivas.

### 3. A Tentativa Ingênua (Sem o padrão)
No começo, Augusto tentou dar conta de tudo sozinho: corria do fogão para a porta a cada minuto para atender quem chegava e voltava para as panelas. Essa abordagem não se sustenta conforme o movimento cresce — o Chef fica sobrecarregado, os pratos queimam e o atendimento para todos piora.

### 4. A Virada
Augusto contratou Clara para trabalhar como recepcionista na entrada do restaurante. Clara conhece todo o cardápio, os preços e a disponibilidade das mesas. Para quem chega, falar com ela tem o mesmo efeito de falar com o restaurante: ela responde dúvidas básicas, filtra quem não tem reserva e anota os pedidos. O Chef Augusto só é acionado quando há um pedido real pronto para ser preparado na cozinha.

### 5. A Revelação
Essa dinâmica representa o padrão estrutural **Proxy**. A recepcionista funciona como um substituto (procurador) do objeto real (o Chef), controlando o acesso a ele e executando tarefas antes ou depois de repassar a solicitação.

### 6. A Moral (Uso no Software)
No desenvolvimento de software, o Proxy é usado quando temos um objeto "caro" (que consome muita memória, demora para carregar ou exige regras de segurança) e não queremos acessá-lo diretamente o tempo todo.

* **Exemplos reais:**
  * **Proxy Virtual (Lazy Loading):** Em um sistema de documentos ou galeria, exibir um ícone leve enquanto o arquivo pesado só é carregado na memória quando o usuário realmente clica para abrir.
  * **Proxy de Proteção:** Verificar se um usuário está autenticado e tem permissão de administrador antes de permitir a execução de um serviço crítico.
  * **Proxy de Cache:** Guardar o resultado de uma consulta pesada ao banco de dados para responder requisições repetidas sem precisar acionar o banco novamente.

---

## 🔗 Ligação entre a História e o Padrão

| Elemento na História | Elemento no Padrão Proxy |
| :--- | :--- |
| O atendimento do restaurante (receber pedidos e informar o cardápio) | **Subject (Interface do Serviço):** Define o contrato comum que tanto o objeto real quanto o Proxy seguem. |
| O Chef Augusto (quem realmente prepara o prato) | **RealSubject (Serviço Real):** O objeto pesado ou restrito que executa a lógica principal de negócio. |
| A recepcionista Clara | **Proxy:** Mantém uma referência ao objeto real, controla o acesso a ele e resolve demandas preliminares. |
| Os clientes na fila | **Client (Cliente):** Interage com o Proxy acreditando estar lidando diretamente com o serviço. |
| Checar reserva e responder dúvidas na porta antes de chamar o Chef | **Controle de Acesso / Pré-processamento:** Lógica executada pelo Proxy antes de delegar a chamada ao `RealSubject`. |
| O Chef correr da cozinha para a porta a cada pergunta | **Acoplamento direto sem Proxy:** Sobrecarga do recurso principal sem camada de proteção ou otimização. |

---

## ⚖️ Pontos Fortes e Pontos Fracos

### Pontos Fortes (Quando usar)
* **Controle de acesso e segurança:** Permite validar permissões antes que a requisição chegue ao objeto principal.
* **Otimização de recursos (Performance):** Evita inicializar objetos pesados antes da hora (*Lazy Initialization*) e permite implementar cache facilmente.
* **Princípio Aberto/Fechado (OCP):** É possível introduzir novos proxies (como logs, cache ou segurança) sem alterar o código do objeto real nem do cliente.
* **Transparência:** O Proxy funciona mesmo quando o objeto real ainda não está pronto ou disponível.

### Pontos Fracos (Quando atrapalha)
* **Aumento da complexidade:** Exige a criação de novas classes e interfaces, o que é desnecessário para operações simples e rápidas.
* **Latência adicional:** Como há um intermediário no caminho, a resposta do serviço pode sofrer um pequeno atraso dependendo da lógica executada no Proxy.

---

## 🖼️ Fontes das Imagens

Todas as ilustrações utilizadas nos slides 1 a 9 foram geradas originalmente por Inteligência Artificial por meio do **Google Gemini (Imagen)** especificamente para ilustrar cada etapa da narrativa sem uso de texto embutido:

* **Slide 1:** Ilustração gerada por IA (Google Gemini) — *Chef cozinhando tranquilamente em bistrô pequeno*.
* **Slide 2:** Ilustração gerada por IA (Google Gemini) — *Fila extensa na porta do restaurante*.
* **Slide 3:** Ilustração gerada por IA (Google Gemini) — *Cozinha em caos com excesso de demandas diretas ao chef*.
* **Slide 4:** Ilustração gerada por IA (Google Gemini) — *Chef correndo exausto entre o fogão e a porta*.
* **Slide 5:** Ilustração gerada por IA (Google Gemini) — *Recepcionista na entrada filtrando o atendimento enquanto o chef cozinha*.
* **Slide 6:** Ilustração gerada por IA (Google Gemini) — *Recepcionista controlando o acesso na entrada do salão*.
* **Slide 7:** Ilustração gerada por IA (Google Gemini) — *Apresentação do prato gourmet intermediada pelo serviço*.
* **Slide 8:** Ilustração gerada por IA (Google Gemini) — *Representação visual de controle de acesso, carregamento e servidor*.
* **Slide 9:** Ilustração gerada por IA (Google Gemini) — *Balança representando o equilíbrio entre proteção e complexidade*.

---

## 📚 Referências Bibliográficas
* GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. **Design Patterns: Elements of Reusable Object-Oriented Software**. Addison-Wesley, 1994.
* SHVETS, Alexander. **Refactoring Guru — Padrão Proxy**. Disponível em: https://refactoring.guru/pt-br/design-patterns/proxy.