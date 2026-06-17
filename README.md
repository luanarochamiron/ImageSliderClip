# Image Slider with Clip Animation

Um componente de galeria de imagens deslizante (Image Slider) moderno, imersivo e totalmente responsivo desenvolvido exclusivamente com HTML5 e CSS3. O grande diferencial deste projeto é a aplicação de transições visuais avançadas baseadas em máscaras de corte, criando um efeito de revelação geométrica fluida a cada mudança de mídia sem depender de JavaScript.

## Tecnologias Utilizadas

* HTML5: Estruturação semântica do contêiner da galeria, das tags de imagem e dos inputs ocultos do tipo radio (`<input type="radio">`) para controle de estado.
* CSS3: Estilização completa, uso de máscaras de corte complexas e gerenciamento da paginação flutuante.
* Animações em CSS: Utilização da propriedade `clip-path` combinada com transições (`transition`) suavizadas para gerar os efeitos de revelação animada.

## Funcionalidades e Técnicas Aplicadas

* Animação Avançada com Clip-Path: Em vez do tradicional efeito de esmaecimento (*fade*) ou deslocamento lateral (*slide*), as imagens se revelam através de transições geométricas baseadas em coordenadas de corte CSS, conferindo um visual premium à transição.
* Navegação Interativa em CSS Puro: Uso da técnica de inputs de rádio e seletores de irmãos (`~`) associados à pseudo-classe `:checked` para alternar os estados ativos e disparar as animações automaticamente ao clique.
* Barra de Paginação Estilizada: Indicadores circulares minimalistas flutuando de forma centralizada na base inferior da mídia. A página ativa ganha destaque imediato através de uma pílula preenchida em azul-claro vibrante.
* Apresentação Limpa de Mídia: O contêiner de imagem principal é exibido de forma retangular sólida com excelente nitidez, montado perfeitamente com Flexbox sobre um plano de fundo com gradiente linear suave em tons pastéis (azul e lilás).

## Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone 
