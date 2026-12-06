# 🎮 Primeiro Projeto de Jogo em Flutter

<p align="center">
  <strong>Uma primeira experiência no desenvolvimento de jogos utilizando Flutter e Dart!</strong>
</p>

---

## 📌 Sobre o Projeto

Este projeto representa minha primeira tentativa de desenvolver um jogo utilizando **Flutter** e a linguagem **Dart**.

A ideia foi criar um jogo simples de obstáculos, inspirado na mecânica de jogos de corrida infinita, nos quais o jogador precisa controlar um personagem, desviar de barreiras e tentar alcançar a maior pontuação possível.

O projeto utiliza widgets do Flutter para construir o cenário, posicionar os elementos na tela, controlar os movimentos do personagem e atualizar a pontuação durante a partida.

Apesar de ainda estar incompleto e possuir diversas limitações, ele representa uma boa base de aprendizado e uma primeira experiência com conceitos importantes do desenvolvimento de jogos.

---

## 🕹️ Como funciona o jogo?

A mecânica principal é bastante simples:

1. Ao iniciar o aplicativo, o jogador encontra uma tela de início com o título do jogo.
2. O jogador toca na tela para começar a partida.
3. Uma barreira começa a se movimentar em direção ao personagem.
4. O jogador precisa tocar na tela para fazer o personagem saltar.
5. Cada barreira ultrapassada aumenta a pontuação.
6. Caso o personagem colida com uma barreira, a partida termina.
7. Após o fim da partida, é possível tocar na tela para reiniciar o jogo.

O objetivo é sobreviver pelo maior tempo possível e conseguir a melhor pontuação.

---

## ✨ Funcionalidades Implementadas

### 🏃 Personagem
- Exibição de um personagem utilizando uma imagem.
- Posicionamento controlado por coordenadas.
- Movimentação vertical durante o salto.
- Retorno automático à posição inicial após o salto.

### 🧱 Sistema de Obstáculos
- Criação de barreiras utilizando imagens.
- Posicionamento horizontal e vertical.
- Movimentação automática das barreiras.
- Reinicialização da posição do obstáculo ao sair da tela.

### 🦘 Sistema de Pulo
O salto é controlado por uma simulação matemática simples, utilizando os conceitos de velocidade inicial, gravidade e tempo.

A altura do personagem é calculada através da seguinte equação:

\[h(t) = -\frac{g}{2}t^2 + vt\]

Onde:
- `h(t)`: altura calculada durante o salto.
- `g`: gravidade utilizada na simulação.
- `v`: velocidade inicial do salto.
- `t`: tempo decorrido.

Essa implementação permite criar um movimento semelhante a um salto, sem precisar utilizar uma engine específica de jogos.

### 💥 Detecção de Colisões
O jogo possui uma verificação básica de colisão entre o personagem e a barreira. São consideradas as posições e dimensões dos dois elementos para verificar se existe uma sobreposição.

Quando a colisão é identificada:
- A partida é encerrada.
- O estado de fim de jogo é ativado.
- A pontuação atual é comparada com o recorde.

### 🏆 Sistema de Pontuação
O projeto possui dois indicadores:
- **Score**: representa a pontuação da partida atual.
- **Best Score**: representa a maior pontuação alcançada durante a execução atual do aplicativo.

A pontuação aumenta quando o personagem ultrapassa um obstáculo.

### 🔄 Reiniciar Partida
Após perder, o jogador pode tocar na tela para reiniciar a partida. O sistema redefine:
- A pontuação atual.
- A posição do personagem.
- A posição da barreira.
- O estado de início.
- O estado de fim de jogo.

O melhor recorde é preservado enquanto a aplicação permanece em execução.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Utilização |
| :--- | :--- |
| **Flutter** | Desenvolvimento da interface e estrutura do jogo |
| **Dart** | Linguagem de programação |
| **Material Design** | Construção dos componentes visuais |
| **Timer** | Atualização periódica da movimentação |
| **GestureDetector** | Captura dos toques na tela |
| **StatefulWidget** | Controle dos estados e variáveis do jogo |
| **Stack** | Sobreposição dos elementos do cenário |

---

## 📂 Estrutura do Projeto

```text
📁 TesteIncompletoJogoFlutter/
│
├── 📁 lib/
│   ├── 📄 main.dart
│   ├── 📄 inicio.dart
│   ├── 📄 jogo.dart
│   ├── 📄 barreira.dart
│   ├── 📄 barreira2.dart
│   ├── 📄 click_to_start.dart
│   ├── 📄 dino.dart
│   ├── 📄 game_has_over.dart
│   └── 📄 score.dart
│
├── 📁 asset/
│   └── 📁 image/
│       ├── 🖼️ image.png
│       ├── 🖼️ homi.png
│       ├── 🖼️ score.png
│       └── 🖼️ record.png
│
├── 📁 android/
├── 📁 ios/
├── 📁 test/
│
├── 📄 pubspec.yaml
└── 📄 README.md
```

> **Observação:** a estrutura acima representa a organização lógica dos arquivos apresentados. A disposição exata das pastas pode variar conforme o repositório.

---

## 📄 Explicação dos Arquivos

### 1. `main.dart`
É o ponto de entrada da aplicação. Responsável por executar o aplicativo e definir a orientação da tela.

O projeto utiliza a orientação horizontal:

```dart
SystemChrome.setPreferredOrientations([
  DeviceOrientation.landscapeLeft,
]);
```

Isso permite que o jogo seja apresentado em formato paisagem, proporcionando uma área horizontal maior para movimentação.

### 2. `inicio.dart`
Responsável pela configuração inicial da aplicação. Cria o `MaterialApp`, define o título do aplicativo e direciona o usuário para o widget principal do jogo.

### 3. `jogo.dart`
É o principal arquivo do projeto e contém praticamente toda a lógica da partida. Nele estão implementados:

- Controle do início da partida.
- Controle do fim de jogo.
- Variáveis de posição do personagem.
- Variáveis de posição dos obstáculos.
- Gravidade e velocidade do salto.
- Sistema de pontuação.
- Detecção de colisões.
- Reinicialização da partida.

Também utiliza `GestureDetector` para identificar os toques do jogador. O jogo é atualizado através de um `Timer.periodic`, responsável por executar repetidamente as operações de movimentação e verificação.

### 4. `barreira.dart`
Responsável pela representação visual do obstáculo. Recebe informações como:

- Posição horizontal.
- Posição vertical.
- Largura.
- Altura.

Essas informações são utilizadas para posicionar e dimensionar a imagem da barreira na tela.

### 5. `barreira2.dart`
Possui uma implementação semelhante à classe `barreira.dart`. Foi criada como uma segunda versão do componente de obstáculos, permitindo trabalhar com outra instância de barreira.

### 6. `dino.dart`
Responsável pela representação visual do personagem. Recebe suas coordenadas e dimensões, utilizando uma imagem para exibir o personagem na tela. Sua posição vertical é atualizada durante o salto.

### 7. `click_to_start.dart`
Responsável pela interface apresentada antes do início da partida. Exibe:

- O título do jogo.
- A indicação de início.

Quando a partida começa, esses elementos deixam de ser apresentados.

### 8. `game_has_over.dart`
Responsável pela mensagem apresentada quando o jogador perde. Quando a variável `gamehasover` é verdadeira, exibe a mensagem de fim de jogo.

### 9. `score.dart`
Responsável pela apresentação visual da pontuação. Exibe dois indicadores:

- Pontuação atual.
- Melhor pontuação.

Também utiliza imagens para representar visualmente os indicadores.

---

## 🧠 Conceitos de Programação Aplicados

Um dos principais objetivos deste projeto foi experimentar conceitos que vão além da construção tradicional de interfaces.

### Gerenciamento de Estado
O projeto utiliza `StatefulWidget` e `setState()` para atualizar a interface conforme os acontecimentos da partida. Por exemplo, quando o personagem pula, sua posição é alterada e a interface é reconstruída.

### Programação Assíncrona
O `Timer.periodic` permite executar operações repetidamente sem bloquear diretamente a execução principal da aplicação. Ele é utilizado para controlar a movimentação dos obstáculos e a evolução do salto.

### Matemática Aplicada
Foram utilizados conceitos matemáticos para simular:
- Gravidade.
- Velocidade.
- Altura do salto.
- Coordenadas dos elementos.
- Detecção de colisões.

### Componentização
Os elementos do jogo foram separados em arquivos e classes independentes. Isso facilita a organização e permite modificar partes específicas sem precisar concentrar toda a interface em um único arquivo.

---

## ▶️ Como Executar o Projeto

### Pré-requisitos
- Flutter SDK instalado.
- Dart SDK.
- Android Studio ou Visual Studio Code.
- Emulador Android ou dispositivo compatível.

### 1. Clonar o repositório

```bash
git clone https://github.com/Raulnss/TesteIncompletoJogoFlutter.git
```

### 2. Acessar a pasta

```bash
cd TesteIncompletoJogoFlutter
```

### 3. Instalar as dependências

```bash
flutter pub get
```

### 4. Executar o aplicativo

```bash
flutter run
```

> **Importante:** o projeto utiliza imagens locais. Certifique-se de que os arquivos de imagem estejam presentes e corretamente declarados no `pubspec.yaml`.

---

## ⚠️ Limitações Conhecidas

Este projeto ainda está em desenvolvimento experimental e possui pontos que precisam ser melhorados.

Algumas limitações da implementação atual:

- O sistema de colisão é bastante simples e utiliza verificações de coordenadas.
- O movimento dos obstáculos utiliza valores fixos.
- O controle do tempo pode apresentar problemas de desempenho devido ao intervalo extremamente curto utilizado no temporizador principal.
- O recorde não é salvo permanentemente, sendo perdido quando a aplicação é encerrada.
- A lógica do salto e da gravidade ainda pode ser aprimorada.
- Não existe um sistema completo de fases ou progressão de dificuldade.
- O projeto possui componentes que poderiam ser melhor organizados e reutilizados.

Essas limitações fazem parte do caráter experimental desta primeira tentativa de desenvolvimento de um jogo.

---

## 🚧 Possíveis Melhorias Futuras

Existem diversas possibilidades para transformar essa base em um jogo mais completo:

- Melhorar a movimentação do personagem.
- Aprimorar a detecção de colisões.
- Implementar animações para o personagem.
- Adicionar diferentes tipos de obstáculos.
- Criar um sistema de dificuldade progressiva.
- Adicionar efeitos sonoros.
- Criar uma tela de menu mais elaborada.
- Implementar um botão específico para reiniciar a partida.
- Salvar o recorde utilizando armazenamento local.
- Melhorar a organização e reutilização dos componentes.
- Ajustar o sistema de atualização para utilizar um ciclo de jogo mais eficiente.

---

## 🎯 Objetivo do Projeto

O principal objetivo foi dar os primeiros passos no desenvolvimento de jogos utilizando Flutter.

Durante a construção, foram explorados conceitos como movimentação de objetos, controle de tempo, colisões, gravidade, interação com o jogador e atualização dinâmica da interface.

Embora o resultado ainda não seja um jogo completo ou otimizado, o projeto representa uma etapa importante de aprendizado e serve como uma base para experimentações e futuros projetos mais elaborados.

---

## 👨‍💻 Autor

**Raul Nunes Santos de Sousa (Raulnss)**

🔗 **GitHub:** [https://github.com/Raulnss](https://github.com/Raulnss)

<br/>

<p align="center">
  🎮 <strong>Primeiros passos no desenvolvimento de jogos com Flutter!</strong>
  <br/>
  <em>Todo grande projeto começa com uma primeira tentativa.</em>
</p>
