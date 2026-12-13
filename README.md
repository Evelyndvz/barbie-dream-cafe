# 💖 Barbie Dream Café & Bistro

> **Onde o charme retrô de Malibu encontra a gastronomia moderna.**  
> Landing page desenvolvida para a Situação de Aprendizagem (SA1) da unidade curricular de **Linguagem de Marcação — SENAI**.

---

## ✨ Sobre o Projeto

O **Barbie Dream Café & Bistro** é um restaurante temático fictício criado com o objetivo de fortalecer sua presença digital por meio de uma landing page moderna, envolvente e responsiva. A página apresenta o conceito da marca, destaca os principais itens do cardápio e facilita o acesso dos clientes às informações do estabelecimento e reservas.

O projeto abrangeu desde a concepção da identidade visual e prototipação no **Figma** até a implementação completa com **HTML5** e **CSS3**, garantindo fidelidade visual ao protótipo, semântica e experiência fluida em diferentes tamanhos de tela.

---

## 🎨 Planejamento Visual & Identidade (Figma)

Antes do desenvolvimento em código, toda a interface foi planejada no Figma seguindo três etapas estruturais:

* **Style Guide:** Definição da paleta de cores temática (tons vibrantes de rosa Barbie, rosa pastel, branco e contrastes escuros para legibilidade), tipografia combinando **Montserrat** (títulos e destaques) e **Inter** (textos e descrições), além de botões e componentes padronizados.
* **Wireframe:** Estruturação da arquitetura de informação e hierarquia visual das seções.
* **Protótipo de Alta Fidelidade:** Composição visual completa com imagens reais, espaçamentos, estados de botões e layout final.

---

## 🧩 Estrutura da Landing Page

A página foi estruturada com tags semânticas do HTML5 e navegação interna fluida entre as seções:

1. **Cabeçalho (`<header>` / `<nav>`):** Logotipo *Barbie Dream café & bistro*, links de navegação interna (*Barbie Dream*, *Cardápio*, *Sobre*, *Avaliações*, *Reservas*) e botão de destaque *Reservar Mesa*.
2. **Seção Principal — Hero:** Título de impacto, texto de boas-vindas, chamada para ação (CTA) e imagem principal de destaque.
3. **Cardápio em Destaque:** Vitrine gastronômica com 6 opções exclusivas ilustradas com fotos, nomes, descrições e preços:
   * *Malibu Pink Burger*
   * *Combo Dream Barbie*
   * *Drinks Rosas Duplos*
   * *Sunset Malibu Punch*
   * *Pink Donut Milkshake*
   * *Bolo Dream de Morango*
4. **Sobre o Restaurante:** Apresentação da proposta gastronômica, ambiente instagramável e diferenciais da experiência no café & bistrô, acompanhada de foto do interior.
5. **Avaliações & Reservas / Rodapé (`<footer>`):** Depoimentos de clientes, formulário/chamada para reserva, informações de contato, endereço fictício e redes sociais.

---

## 📁 Organização dos Arquivos

```text
barbie-dream-cafe/
├── index.html          # Estrutura semântica da landing page
├── style.css           # Estilização, tipografia, cores e responsividade
├── README.md           # Documentação completa do projeto
└── img/                # Pasta de recursos visuais otimizados
    ├── hero.png
    ├── burger-malibu.png
    ├── combo-barbie.png
    ├── drink-duplo.png
    ├── sunset-punch.png
    ├── pink-shake.png
    ├── bolo-morango.png
    └── sobre-cafe.png
