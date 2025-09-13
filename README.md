# Frontend Mentor - Huddle landing page with single introductory section

Esta es mi solución al reto [Huddle landing page with single introductory section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/huddle-landing-page-with-a-single-introductory-section-B_2Wvxgi0). Este reto me ayudó a mejorar mis habilidades en maquetación responsive y estilos modernos con SCSS.

## Tabla de contenidos
- [Vista general](#vista-general)
  - [El reto](#el-reto)
  - [Captura de pantalla](#captura-de-pantalla)
  - [Enlaces](#enlaces)
- [Mi proceso](#mi-proceso)
  - [Construido con](#construido-con)
  - [Qué aprendí](#que-aprendi)
  - [Desarrollo futuro](#desarrollo-futuro)
  - [Recursos útiles](#recursos-utiles)
- [Autor](#autor)

## Vista general

### El reto

Los usuarios deben poder:
- Ver el layout óptimo para la página según el tamaño de pantalla de su dispositivo
- Ver los estados hover en todos los elementos interactivos

### Captura de pantalla

Vista Mobile
![Vista previa del proyecto mobile](./design/solution-mobile.png)

Vista Desktop
![Vista previa del proyecto desktop](./design/solution-desktop.png)

### Enlaces

- Solución: [GitHub](https://github.com/marco-moya/Huddle-landing-page-with-a-single-introductory-section)
- Sitio en vivo: [GitHub Page](https://marco-moya.github.io/Huddle-landing-page-with-a-single-introductory-section)

## Mi proceso

### Construido con

- HTML5 semántico
- SCSS (Sass)
- Flexbox
- CSS Grid
- Mobile-first workflow

### Qué aprendí

- Cómo usar SCSS para organizar y reutilizar estilos con mixins y variables.
- Implementar un diseño responsive usando media queries y breakpoints.
- Aplicar efectos hover personalizados en botones y enlaces sociales.
- Utilizar fuentes personalizadas de Google Fonts y FontAwesome para iconos.

Ejemplo de código SCSS para centrar contenido:

```scss
@mixin content-center($direction: column, $justify: center, $align: center) {
  display: flex;
  flex-direction: $direction;
  justify-content: $justify;
  align-items: $align;
}
```

### Desarrollo futuro

- Mejorar la accesibilidad (etiquetas ARIA, contraste de colores, navegación por teclado).
- Añadir animaciones sutiles a los elementos interactivos.
- Explorar la integración con frameworks JS para componentes reutilizables.

### Recursos útiles

- [Guía de Flexbox CSS Tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Guía de Grid CSS Tricks](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Documentación oficial de Sass](https://sass-lang.com/documentation/)

## Autor
- Nombre: Marco Moya
- Frontend Mentor: [@marco-moya](https://www.frontendmentor.io/profile/marco-moya)

## Agradecimientos
Gracias a la comunidad de Frontend Mentor por los recursos y feedback. Inspiración visual tomada del diseño original del reto.
