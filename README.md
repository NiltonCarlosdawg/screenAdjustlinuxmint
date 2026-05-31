# Correção de Overscan - Linux Mint

Aplicação web em um único arquivo HTML para ajudar a ajustar overscan/zoom de tela no Linux Mint.

Ela simula uma TV com bordas cortadas, permite testar ajustes de escala e posição e gera um comando `xrandr` pronto para uso no terminal.

## O que a aplicação faz

- Simula visualmente o problema de overscan.
- Permite ajustar:
  - escala da imagem
  - posição horizontal
  - posição vertical
- Oferece presets rápidos de correção.
- Gera automaticamente um comando `xrandr` com a configuração atual.
- Copia o comando principal para a área de transferência.

## Como usar

1. Abra o arquivo [`screenAdjustlinuxmint.html`](./screenAdjustlinuxmint.html) em um navegador.
2. Ajuste a escala até a imagem caber corretamente na tela.
3. Se necessário, use os controles de posição horizontal e vertical.
4. Escolha um preset ou clique em **Gerar Comando de Correção**.
5. Cole o comando no terminal e pressione Enter.

## Comando gerado

A aplicação gera um comando neste formato:

```bash
xrandr --output HDMI1 --mode 1920x1080 --transform ...
```

Também mostra:

- uma alternativa com `--scale`
- um comando para tornar a configuração permanente no `~/.profile`

## Observações

- O nome da saída de vídeo usado no comando é `HDMI1`.
- A resolução usada no exemplo é `1920x1080`.
- Se o seu monitor usar outro nome de saída, ajuste o comando manualmente.

## Requisitos

- Navegador moderno com suporte a JavaScript.
- Linux Mint ou outra distribuição Linux com `xrandr` instalado.

## Estrutura do projeto

```text
screenAdjustlinuxmint.html
README.md
```

## Licença

Sem licença definida no repositório.
