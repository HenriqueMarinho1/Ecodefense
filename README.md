# 🌱 EcoDefensor – Jogo 2D Educativo de Ação

**EcoDefensor** é um jogo 2D de ação desenvolvido em **C usando Allegro**, com foco em **educação ambiental**. O jogador enfrenta criaturas formadas pela poluição enquanto coleta e separa corretamente resíduos recicláveis para salvar o planeta.

---

## 🕹 Sobre o Jogo
- Plataforma 2D com movimentação, combate e coleta de itens
- Inimigos inspirados em problemas ambientais (smog, petróleo, lixo tóxico)
- Mecânica educativa de **reciclagem por cores**
- Mini-quizzes que garantem bônus
- Fases em cidades, florestas e rios poluídos

---

## 🎯 Objetivo
Derrotar criaturas poluidoras, limpar ambientes e restaurar o equilíbrio natural mostrando que pequenas ações sustentáveis fazem diferença.

---

## 📚 O que o jogador aprende
| Conteúdo | Aprendizado |
|----------|-------------|
| Separar lixo corretamente | Reciclagem e sustentabilidade |
| Impacto da poluição | Responsabilidade ambiental |
| Ações ecológicas | Benefícios reais para o planeta |

---

## 🛠 Tecnologias Utilizadas
- **Linguagem:** C
- **Framework / Biblioteca:** Allegro 5
- **Ferramenta de compilação:** GCC / MinGW / Code::Blocks / Dev-C++ *(personalize)*
- **Plataforma:** Windows / Linux

---

## 🚧 Status do Projeto
**Em Desenvolvimento** ⏳

Funcionalidades atuais:
- Protótipo de movimentação do personagem
- Renderização de sprites e cenário
- Sistema básico de coleta de itens

Próximas features:
- Sistema de pontuação por reciclagem
- Inimigos e IA simples
- Interface HUD e barras de energia
- Mini-quiz para bônus

---

## 📦 Como Executar

### Pré-requisitos
- Allegro 5 instalado
- Compilador compatível com C

### Compilação (Exemplo GCC)
```bash
gcc main.c -o EcoDefensor -lallegro -lallegro_image -lallegro_primitives -lallegro_font -lallegro_ttf -lallegro_audio -lallegro_acodec
./EcoDefensor
