## Routes 
![Captura de tela 2024-09-19 160406](https://github.com/user-attachments/assets/d2c19ee6-d368-4f00-ac7e-f19bd9ca3ae2)

* define as rotas do aplicativo, que são as telas que podem ser acessadas a partir da tela inicial.

## Atribuição de valor à classe Hotel e InfoHotel
![Captura de tela 2024-09-19 161118](https://github.com/user-attachments/assets/5970022c-b115-47a9-8aa1-9731654b31d2)

Preenche os atributos da classe com os dados passados

## SectionCarouselWidget
![Captura de tela 2024-09-19 161456](https://github.com/user-attachments/assets/a077f9b8-1397-4358-9731-3a82c1fa837f)

É um widget que exibe um carrossel de imagens

A classe SectionCarouselWidget possui os  elementos:
* title: o título do carrossel.
* items: a lista de itens que serão exibidos no carrossel.
* _currentIndex: o índice atual do carrossel.

## Direcionamento para página do hotel
![Captura de tela 2024-09-19 161805](https://github.com/user-attachments/assets/e1f36cfc-7ce8-4427-89b1-9136b11ea59e)

Quando clicar no Hotel que o nome for Catalina Hotel vai apra página do hotel

## Footer
![Captura de tela 2024-09-19 162042](https://github.com/user-attachments/assets/009592fc-9ffc-4fff-80af-f18857ea0f03)

Faz o footer e coloca nele textos, utilizando o Text e utiliza o textdecoration. underline para colocar uma linha embaixo do text

## Icones
![Captura de tela 2024-09-19 162205](https://github.com/user-attachments/assets/53b4503f-5d2b-4ae9-9cff-3ea854332494)

Coloca icones organizados em linha no footer

## _launchURL()
![Captura de tela 2024-09-19 162615](https://github.com/user-attachments/assets/af94ef06-4242-406c-9e5f-dbba6f8ecb68)

* Função para abrir o link do Instagram do hotel usando o pacote url_launcher. 

# CarouselSlider
![Captura de tela 2024-09-19 162657](https://github.com/user-attachments/assets/11e3965e-2bcd-49cc-ac96-31e8032f3b78)

* CarouselSlider: Um carrossel de imagens que exibe as imagens do hotel 
* CarouselOptions: Configurações do carrossel como a altura.
* hotel.imagens.map(): Cria uma lista de Containers com cada imagem de hotel, onde as imagens são exibidas em tamanho completo e ajustadas para cobrir todo o espaço.

# GestureDetector 
![Captura de tela 2024-09-19 162745](https://github.com/user-attachments/assets/55dd7656-6a04-430e-88ad-8891f5431d3a)

GestureDetector e o OnTap: Permitem que ao clicar no texto do Instagram abra a URL correspondente.           _launchUrl: chama a função

# ExpansionTile
![Captura de tela 2024-09-19 162802](https://github.com/user-attachments/assets/d4e3d255-a7ff-4246-8b81-8b268b6803a2)

Um widget que pode ser expandido ou recolhido ao clicar no título. Foi usado para mostrar os detalhes de cada hotel, restaurante ou passeio

# Class Hotel
![Captura de tela 2024-09-19 185742](https://github.com/user-attachments/assets/6bc2096c-4aa5-46e6-a2bd-b0bbfc1c587b)

Cria a classe hotel. nome, local e pathimg são strings. late InfoHotel chama a outra classe criada que possui esse nome e imagens é criada como uma lista. Todas as classes utilizadas no projeto seguem esse mesmo padrão.

# Barra de Pesquisa
![Captura de tela 2024-09-19 190013](https://github.com/user-attachments/assets/110a28b4-d140-4f50-8fca-83200f3bdd98)

# Cards
![Captura de tela 2024-09-19 190135](https://github.com/user-attachments/assets/1f220e04-dc1d-4ec5-8d05-7ce6d978cb55)
Criar os cards do restaurantes que estão organizados em coluna

# ElevatedButton
![Captura de tela 2024-09-19 190238](https://github.com/user-attachments/assets/82f4f2ad-b9e8-4697-a6a5-3bbb4b81d959)

Foi usado elevated button para criar os botões que representam como funcionaria a navegação do aplicativo, podem escolher para qual página gostaria de ir