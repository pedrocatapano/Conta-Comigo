# Conta Comigo

Jogo educativo de matemática para alunos do ensino fundamental. Neste projeto universitário, o jogador pratica as quatro operações em rodadas de dez perguntas. A cada resposta, o jogo mostra se houve acerto ou erro.

**[Experimentar no navegador](https://pedrocatapano.vercel.app/#projetos/conta-comigo)** · [Ver o código em Python](PCA_VFinal.py)

A demonstração do portfólio é uma recriação para a web. Este repositório contém a versão original para Windows, feita com Python e Pygame.

## Como jogar

1. Clique no botão verde do **Nível 1**. Os níveis bloqueados aparecem em vermelho.
2. Digite a resposta com as teclas numéricas. Use `Backspace` para corrigir e `Enter` para confirmar.
3. Depois das dez perguntas, confira a nota no menu. Nos três primeiros níveis, cinco ou mais acertos liberam o nível seguinte. Você também pode repetir uma rodada.

| Nível | Operação | Exemplo | Resposta |
| --- | --- | --- | --- |
| 1 | Adição | 18 + 7 | 25 |
| 2 | Subtração | 42 − 15 | 27 |
| 3 | Multiplicação | 12 × 4 | 48 |
| 4 | Divisão | 19 ÷ 4 | 5 |

Na divisão, digite o inteiro mais próximo. Em empates, a função `round()` do Python escolhe o inteiro par mais próximo. Assim, 5 ÷ 2 resulta em 2 e 7 ÷ 2 resulta em 4.

## Executar no Windows

O jogo usa Pygame para a interface gráfica e `ctypes.windll` para uma chamada específica do Windows. Use um computador com ambiente gráfico, Git e Python 3 instalado. O exemplo abaixo usa o inicializador `py` com Python 3.12.

No PowerShell, execute os comandos em uma pasta onde queira salvar o projeto.

```powershell
git clone https://github.com/pedrocatapano/Project-Conta-Comigo.git
Set-Location -LiteralPath .\Project-Conta-Comigo
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install pygame
.\.venv\Scripts\python.exe .\PCA_VFinal.py
```

A janela do jogo abre com o título **Jogo Educacional de Matemática**. A imagem de fundo está embutida no próprio arquivo Python. As notas e os níveis liberados ficam em memória até fechar o jogo.

## Regras e implementação

O arquivo [PCA_VFinal.py](PCA_VFinal.py) reúne a interface e as regras do jogo.

| Função | Responsabilidade |
| --- | --- |
| `gerar_pergunta` | Sorteia os operandos e calcula a resposta de acordo com o nível. O primeiro número é sempre maior que o segundo. |
| `exibir_pergunta` | Lê os dígitos e trata as teclas de correção e confirmação. |
| `verificar_resposta` | Compara o texto digitado com a resposta esperada e mostra o resultado. |
| `jogo_educacional` | Controla as rodadas, a nota e a liberação dos níveis. |

### Como conferir a progressão

Em uma partida nova, termine a primeira rodada com quatro acertos. O nível 2 deve continuar bloqueado. Repita a rodada com cinco acertos. O botão do nível 2 deve ficar verde e permitir o início da subtração.

### Limitação conhecida

Na versão em Python, acertar cinco ou mais perguntas no nível 4 provoca um `IndexError`. A rotina tenta liberar um quinto nível antes de exibir a mensagem de conclusão.
