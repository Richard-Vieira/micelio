<div align="center">

<img src="media/01-hero.webp" alt="Micélio: cogumelo encontra foco" width="100%">

# Micélio · *cogumelo encontra foco*

**Landing page de produto, com movimento do começo ao fim:** pote em 3D, sequência presa ao scroll, logo que se desenha sozinho e microanimações em cada seção.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111)
![GSAP](https://img.shields.io/badge/GSAP-0AE448?style=for-the-badge&logo=greensock&logoColor=111)
![Three.js](https://img.shields.io/badge/Three.js-111111?style=for-the-badge&logo=threedotjs&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-E87D0D?style=for-the-badge&logo=blender&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

---

## ✦ O projeto

**Micélio** é uma marca conceitual de blend de cogumelos funcionais (juba-de-leão, reishi, cordyceps e chaga) em pó cremoso. O site conta a história do produto rolando a página: cada seção tem a própria coreografia, todas no mesmo ritmo de curvas elásticas, rabiscos à mão e tons de café com leite.

Foi construído **sem framework**: HTML, CSS e JavaScript puros, com GSAP para o movimento, Lenis para a rolagem suave e Three.js para o 3D. O pote foi modelado e renderizado no Blender, e a maior parte das imagens foi gerada com IA e tratada para a web.

<div align="center">

| 8 | 200 | 1 | 0 |
|:-:|:-:|:-:|:-:|
| seções animadas | quadros na sequência do pote | modelo 3D em tempo real | frameworks |

</div>

## ▶ Em movimento

<div align="center">
<img src="media/tour-entrada.webp" alt="Entrada: o logo se desenha, o pote 3D entra girando" width="100%">
<sub>Entrada: o logo se desenha traço a traço, o pote 3D entra girando e o título sobe linha a linha.</sub>
<br><br>
<img src="media/tour-scroll.webp" alt="Scroll: cartões de benefícios e pote girando" width="100%">
<sub>Scroll: o pote gira preso à rolagem enquanto os cartões de benefício sobem por trás dele.</sub>
</div>

## ✦ Destaques

| | |
|---|---|
| 🖋️ **Logo que se escreve** | O wordmark foi vetorizado peça por peça; cada letra tem o próprio traço de caneta e o próprio tempo (DrawSVG + textura granulada em SVG). |
| 🫙 **Pote em 3D de verdade** | Modelo GLB exportado do Blender e renderizado com Three.js: entra girando, se inclina e tem uma foto de reserva caso o WebGL falhe. |
| 🎞️ **Sequência no scroll** | 200 quadros renderizados no Blender e desenhados num `<canvas>`, presos à rolagem. Fios de micélio se desenham atrás dos cartões. |
| ✍️ **Rabiscos à mão** | Setas, laços e checks desenhados em SVG que aparecem na hora certa, junto com os textos em letra cursiva. |
| 💳 **Cartão interativo** | Cada forma de pagamento muda o cartão: bandeira, cor e número rolando; Pix e boleto giram o cartão e mostram o verso. |
| 🌫️ **Esporos no ar** | Partículas em canvas sobem devagar e fogem do mouse. |
| 📱 **Responsivo e acessível** | Layout próprio para celular e respeito ao `prefers-reduced-motion`. |

## ✦ Seção por seção

<table>
<tr>
<td width="50%"><img src="media/02-rituais.webp" alt="Rituais"><br><sub><b>Rituais:</b> cartões de receita entram girando e reagem ao mouse com inércia.</sub></td>
<td width="50%"><img src="media/03-beneficios.webp" alt="Benefícios"><br><sub><b>Benefícios:</b> foco, calma, energia e defesa, com o pote girando no centro.</sub></td>
</tr>
<tr>
<td><img src="media/04-qual-e-o-seu.webp" alt="Qual é o seu?"><br><sub><b>Fim da sequência:</b> o título sobe e o pote encolhe até parar.</sub></td>
<td><img src="media/05-comparativo.webp" alt="Comparativo"><br><sub><b>Comparativo:</b> linhas esticam, os checks se desenham e dão um “boing”.</sub></td>
</tr>
<tr>
<td><img src="media/06-gelado.webp" alt="Gelado. Cremoso."><br><sub><b>Gelado. Cremoso.:</b> o título passa por trás do copo, recortado da própria foto.</sub></td>
<td><img src="media/07-seu-blend.webp" alt="Seu blend"><br><sub><b>Seu blend:</b> os sabores, com pote e sachê.</sub></td>
</tr>
<tr>
<td><img src="media/08-pega-o-seu.webp" alt="Pega o seu"><br><sub><b>Pega o seu:</b> arco de formas de pagamento comandando o cartão animado.</sub></td>
<td><img src="media/09-rodape.webp" alt="Rodapé"><br><sub><b>Rodapé:</b> o logo gigante fecha a página.</sub></td>
</tr>
</table>

## 📱 No celular

<div align="center">
<img src="media/mobile-1.webp" width="30%" alt="Hero no celular">&nbsp;
<img src="media/mobile-2.webp" width="30%" alt="Benefícios no celular">&nbsp;
<img src="media/mobile-3.webp" width="30%" alt="Sabores no celular">
</div>

## ✦ Identidade

<div align="center">

![#F1EBE1](https://img.shields.io/badge/F1EBE1-F1EBE1?style=for-the-badge)
![#D6C2A3](https://img.shields.io/badge/D6C2A3-D6C2A3?style=for-the-badge)
![#B5652E](https://img.shields.io/badge/B5652E-B5652E?style=for-the-badge)
![#5A3A26](https://img.shields.io/badge/5A3A26-5A3A26?style=for-the-badge)
![#3B2418](https://img.shields.io/badge/3B2418-3B2418?style=for-the-badge)

**Barlow Condensed** nos títulos e textos · **Reenie Beanie** nos rabiscos à mão

</div>

## ✦ Como foi feito

```
 IA (imagens)  ──►  recorte e tratamento  ──►  WebP otimizado ─────────────┐
 Blender       ──►  pote modelado + rótulo ──►  GLB (3D) + 200 quadros ────┤──►  HTML · CSS · JS
 Vetorização   ──►  logo peça por peça     ──►  SVG com traços animados ───┘     GSAP · Lenis · Three.js
```

Os scripts em Python e Node que exportam o modelo, renderizam a sequência e montam o logo animado fazem parte do código-fonte.

## 🔒 Código-fonte

Este repositório é só a **vitrine** do projeto. O código-fonte é privado.
Quer saber como algo foi feito, ou tem um projeto parecido em mente? Fale comigo pelo [GitHub](https://github.com/Richard-Vieira).

---

<div align="center">
<sub>© 2026 Richard Vieira · Todos os direitos reservados. Marca “Micélio”, imagens, modelos 3D e código não podem ser reutilizados sem autorização.</sub>
</div>
