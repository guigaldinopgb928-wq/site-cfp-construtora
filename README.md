# CFP Construtora: site institucional de uma construtora

Site da CFP Construtora, empresa de construção e reforma de casas, cliente real. O objetivo é mostrar o trabalho (serviços, obras e depoimentos) e levar o visitante ao pedido de orçamento pelo WhatsApp.

No ar: [cfpconstrutora.com](https://cfpconstrutora.com)

![Topo do site: 'Construímos sonhos'](docs/preview-desktop.jpg)

<img src="docs/preview-celular.jpg" width="260" alt="Topo do site no celular">

## O que o site tem

- **Abertura em tela cheia** com foto de obra, os números da empresa e duas chamadas: serviços e projetos.
- **Serviços**: do projeto à entrega da obra.
- **Portfólio** com projetos executivo residencial, arquitetônico e estrutural, abertos em tela ampliada (lightbox).
- **Vídeo de obra** dentro da página.
- **Depoimentos de clientes** em carrossel.
- **Contato final e botão flutuante do WhatsApp**, com a mensagem de pedido de orçamento já escrita.
- **Cabeçalho que se adapta à rolagem** e menu próprio no celular.

## Decisões técnicas

| Decisão | Motivo |
| --- | --- |
| HTML, CSS e JavaScript sem framework nem dependências | Uma página só, que carrega rápido e roda em qualquer hospedagem estática |
| Links do WhatsApp com mensagem pronta (`wa.me/?text=`) | O pedido de orçamento chega com contexto, sem formulário nem servidor |
| Imagens e vídeo separados em `assets/` neste repositório | A versão publicada é um HTML único com tudo embutido em base64 (cerca de 12 MB). Aqui as mídias foram extraídas para arquivos com nomes legíveis e o HTML caiu para cerca de 112 KB, o que deixa o código legível e versionável |

## Stack

HTML5 · CSS3 · JavaScript (sem framework)

## Como rodar

Abra o `index.html` no navegador ou sirva a pasta:

```bash
npx serve .
```

## Estrutura

```
index.html      Página, estilos e scripts
assets/img/     Foto de abertura, projetos do portfólio e ícone do WhatsApp
assets/video/   Vídeo da obra
docs/           Imagens deste README
```
